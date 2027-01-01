# Sub-Agent Dispatch Defects — Fix Agent Handoff

Verified 26–27 Oct 2026 via on-device behavioral probes and network-level log capture (response streams and request targets read from the app's own logs). All findings are reproducible, wire-verified, and stated independently of any specific model, provider, or personal configuration.

Legend:
- [WIRE] = verified from captured outbound request/response logs
- [PROBE] = verified via repeated one-trip identity probes through the dispatch API
- [INH] = verified in an earlier build of the same engine lineage; re-verify before fixing

---

## DEFECT 1 — Profile-configured model is not applied to sub-agent generations [WIRE][PROBE]

Each sub-agent profile has a model selected in the profile editor. Dispatches are expected to run on that model.

Verified behavior:
- When a profile's stored model reference fails to resolve, the generation request is silently built from the **assistant's default chat model on its default OpenAI-compatible endpoint** — the profile's model selection never touches the outbound request. [WIRE]
- The fallback is invisible: no error, no log surfaced to the user, and the run still reports SUCCEEDED. [PROBE]
- On the fallback path the run record omits the resolved-model/provider/endpoint fields entirely (see DEFECT 2), and the sub-agent receives no information about which model it is running as (see DEFECT 4). [PROBE]
- When the stored reference DOES resolve, routing is correct end-to-end: the run record carries the resolved model + provider + endpoint, and the sub-agent's context includes its identity. The defect is therefore specifically the **resolution-failure path**, which currently substitutes the assistant's default model instead of failing. [PROBE]

Resolution-chain evidence:
- The generation is constructed from the assistant configuration (its chat-model id), with the assistant-level `subAgentModelId` field null and a fast-path router flag enabled; the profile-model overlay is skipped on resolution failure. [WIRE]
- Two independent entry points into the unresolvable state:
  1. The current build's model-catalog migration left some stored profile references unresolvable. [PROBE]
  2. **Re-saving a profile in the editor breaks its routing**: profiles that dispatched correctly before an edit dispatched on the fallback afterwards; and re-selecting the model in the editor neither repaired broken profiles nor preserved working ones. The editor Save writes the model selection in a form the dispatch path cannot resolve. [PROBE]

## DEFECT 2 — Run records omit model/provider on the failure path [WIRE][PROBE]

- Run records carry resolved model, resolved-model UUID, provider, and endpoint only when resolution succeeds. On the fallback path they are absent, with no "attempted vs resolved" distinction and no fallback reason. [WIRE]
- Orchestrator chat turns have no equivalent record surface at all, so generation failures there are undiagnosable after the fact.

## DEFECT 3 — Provider HTTP 500 on generation is swallowed into a generic "internal error" [WIRE]

- When the generation endpoint returns HTTP 500 for a request payload (observed for a model that works fine in the sub-agent path but fails as an orchestrator chat model), the app logs `HttpException: Internal server error` at warning level, then re-throws into an already-canceled stream (`java.io.IOException: Canceled` → `IllegalStateException: Flow invariant is violated`), and the chat UI shows only a generic "internal error" — no HTTP status, no endpoint, no body. [WIRE]
- The per-model "test connection" feature sends a bare completion and returns 200 for the same model, so it cannot detect this payload-shape failure. [PROBE]
- Two distinct defects: (a) the provider 500 on the full generation payload is environment/provider-side and cannot be fixed in-app, but (b) the harness must surface the real status/endpoint/body instead of a generic message, and must not throw a Flow-invariant exception on the canceled-stream error path.

## DEFECT 4 — Sub-agents receive no self-identity, and the parent identity block leaks [PROBE][INH]

- The parent assistant's system prompt (including its identity block) is the sub-agent's effective system prompt; model name is absent from the sub-agent's context. Asked which model powers them, sub-agents either refuse, guess, or — for models with assistant-identity training — volunteer the parent assistant's name (identity leak). [INH]
- The current build injects "running as \<model\> via \<provider\>" only on the success path. It must be injected on every path, and the parent identity block suppressed for dispatched runs. [PROBE]

## DEFECT 5 — Per-dispatch arguments silently ignored [INH]

- The per-dispatch `system_prompt` argument is dropped without error (profile prompt is prepended to the task text instead — engine prepends profile systemPrompt into effectiveTask). [INH]
- The per-dispatch `tools` argument was previously a no-op: sub-agents received the full tool catalog regardless — including memory read/write/delete, scheduling/workflows, recursive dispatch, device UI control, SSH (with saved hosts), keystore deletion, and account-level MCP tools. Full-privilege agent risk. [INH]
- The current build exposes per-profile capability-grant chips and a role-tools field; these must be runtime-verified to actually bind (precedent: UI present, binding absent). [INH]

VERIFIED 27 Oct (post-fix build):
- Per-dispatch `system_prompt` argument: **FIXED** — an injected marker instruction was honored in the run's reply. [PROBE]
- Per-dispatch `tools` argument: **FIXED** — a single non-default tool grant appeared in the catalog exactly as named (default 9 workspace tools + 1 granted = 10), with no other leakage. [PROBE]
- Default (no-profile) catalog: **FIXED** — restricted to workspace tools only (9). [PROBE]
- **Profile dispatches: binding VERIFIED — full A/B closed.** builder with 4 chips → exactly 33 tools (memory, web, schedule/workflows, workspace; no SSH/Android/recursion/keystore/browser). critic with all 9 chips → 176 tools including click_node/set_text (Android), termux_run_command, browser_open, subagent_dispatch, keystore_generate_key. The catalog tracks the per-profile grant precisely at every layer: no-profile default = 9 workspace tools; per-dispatch tools arg adds exactly the named tools; profile chips map 1:1 to suites. ISSUE-3 CLOSED as fixed. Residual guidance (grant scope, not a defect): an all-9-chip profile is near-full privilege (176 tools incl. recursion, device control, SSH) — grant only the suites a role needs (e.g. a reviewer profile typically needs workspace + browser + web + memory, not recursion/keystore/Android/SSH). [PROBE]
- Fix-agent clue: the capability overlay applies to the tool catalog correctly, while the model overlay (DEFECT 1) fails on the same profile objects — the capability-resolution path works; the model-resolution path is the broken one. Same pipeline, one works, one doesn't — the bug is localized to model-reference resolution, not profile-overlay plumbing. [PROBE]

## DEFECT 6 — Run lifecycle integrity [INH][PROBE]

- Runs report SUCCEEDED with empty results and/or final messages claiming writes that never happened. Empty final output or false write-claims must mark the run FAILED/INCOMPLETE. [INH]
- CONFIRMED PERSISTING on the current build: a reinjected run returned SUCCEEDED with a detailed completion narrative ("created the directory, wrote twelve files in order, verified all 13 with ls and head — every first line matched") — while the named directory did not exist on disk at all (double-checked after sync lag). The entire narrative was fabricated without tool calls; the run also completed in under a minute, far too fast for the claimed 12 writes + verification. The engine stamps SUCCEEDED on final text alone, with no cross-reference against tool-call events or disk effects. This is the run-integrity defect in its strongest observed form. [PROBE]
- Malformed tool-call tokens from models with non-standard tool-call formats leak into run output instead of failing/retrying the run. [INH]
- The run registry is in-memory only; process death loses all run history. Persist run records. [INH]
- Timeout defaults are traps: dispatch default under the engine cap (runs die mid-stream), and the reinject default is a fraction of it. Default both to the cap; surface the effective timeout on the record. [INH]

## DEFECT 7 — Privileged-shell integration bind failure [WIRE]

- Binding the app to the privileged shell service timed out persistently ("server accepted the request but the user service never started") on the official shell-provider app version current at the time, on this Android/OEM combination. Root cause was confirmed server-side: a regression in that app's release, fixed by a community fork's user-service/binder-handoff repairs. After switching the server component, binding succeeds immediately with the harness unchanged.
- Harness-side residual work: the error surface must distinguish pending-grant vs version-mismatch vs dead user-service, with actionable guidance, instead of one generic timeout message.

---

## Required fixes (priority order)

1. **Deterministic profile-model resolution.** Dispatch must resolve the profile's stored model through the same catalog the editor writes to. An unresolvable reference must FAIL the dispatch loudly (status FAILED, reason "profile model unresolvable") — never silently substitute the assistant's default model.
2. **Save↔dispatch round-trip.** The editor's Save must write the model selection in exactly the form the dispatch path resolves. Regression test: edit every profile's model, dispatch, and require the run record to show the saved model — for every profile.
3. **Migration survival.** Stored profile model references must be re-bound on catalog refresh (match by model id). Unmatched references mark the profile "stale selection" in the UI and refuse dispatch per fix 1.
4. **Full observability on every run.** Attempted model, resolved model, provider, endpoint, and fallback reason on every record — success, failure, and fallback alike. Equivalent metadata for orchestrator turns.
5. **Identity injection on every path.** Sub-agents must be told which model and provider they run as; suppress the parent identity block in dispatched runs.
6. **Error surfacing.** Provider HTTP failures must surface status, endpoint, and body snippet in the UI; fix the canceled-stream Flow-invariant exception path.
7. **Binding verification.** Capability chips and the per-dispatch tools argument must demonstrably bind at runtime; anything that cannot bind must be rejected explicitly, never silently ignored.

## Acceptance criteria

1. For every profile, repeated probe dispatches consistently run on the configured model, and every record shows attempted + resolved model and provider.
2. A profile pointing at a removed model id fails its dispatch with an explicit "unresolvable model" error — no fallback, no SUCCEEDED.
3. Editing a profile's model in the editor changes the very next dispatch's record and wire target.
4. Capability restrictions and dispatch arguments demonstrably bind.
5. Existing profiles' data survives migration unchanged.
6. Currently-working paths (profiles that resolve; orchestrator chats; the shell-service bind) do not regress.
7. A generation-endpoint 500 surfaces as a detailed, actionable error — never a bare "internal error".

## DEFECT F — Model switch in a long conversation fails: gateway 502 retry loop, no truncation, cryptic error [WIRE]

Verified 27 Oct morning: switching the orchestrator chat's model in a long thread (~112K-token context) never takes effect. Captured over the switch window: 1,959 streamed chunks — every one carrying the ORIGINAL model's id (zero requests to any switched model ever succeeded) — plus **seven consecutive HTTP 502s** from the provider gateway (~17s apart: 09:26:26 → 09:28:14), each response an HTML error page, each followed by `failed to parse from <!DOCTYPE html>` in the app log. The user-visible symptoms match: "internal server error" / "EOF JSON error". Switching back to the original model immediately succeeds (200s resume). Short-thread switches work correctly (verified the prior day: switched models served correctly on the wire in a fresh chat).

Mechanism (high confidence): no context-window-aware truncation when switching models — the full long-thread payload is sent to the newly-selected model's route as-is, and the gateway rejects it (502) while the original model's route accepts the same payload. Harness-side aggravations: (1) the 502 is retried in a ~17s loop instead of failing fast; (2) the HTML error body is fed to the JSON parser, producing the cryptic "EOF JSON"/"internal server error" surface; (3) no record of the failed requests' target model.

Required fixes: (1) clamp/truncate the conversation to the target model's context window on switch (or refuse the switch with a clear "exceeds <model> context window" message); (2) fail fast on 5xx with the status + body class surfaced; (3) parse non-JSON error bodies as text, not as JSON parse failures; (4) record attempted model per request.

Acceptance: switching a long thread to a smaller-context model either succeeds (with truncation) or fails fast with an explicit context-window message — never a silent retry loop with the old model serving, and never a bare "EOF JSON error".

---

## VERIFICATION OF FIXES (27 Oct 2026, Post-Update Verification Wave)

1. **Defect A (Sub-Agent Model Routing & Resolution) — VERIFIED 100% FIXED ✅**:
   - Both Foreground (`obs-builder-fg-v2`) and Background (`obs-builder-bg-v2`) dispatches to profile `builder` resolved and ran on the explicitly configured model `muse-glimmer-30b`.
   - Run record confirms: `attempted_model: "muse-glimmer-30b"`, `resolved_model: "muse-glimmer-30b"`, `provider: "Kiosapi-FreePro"`.
   - In-context identity matches: sub-agent self-reported `muse-glimmer-30b via provider Kiosapi-FreePro` in both modes.
   - When an unresolvable or missing profile model was tested, the engine aborted immediately with `status: FAILED` and error `profile model unresolvable: sub-agent profile 'builder' has no model configured` — the silent fallback trap is completely eradicated.

2. **Foreground vs. Background Execution Semantics — VERIFIED END-TO-END ✅**:
   - `run_in_background: false` (Foreground): Synchronous/blocking. Waited ~71.8s in the tool call until completion, returning final text directly to the caller turn.
   - `run_in_background: true` (Background): Asynchronous/non-blocking. Returned immediately (~20ms) with `PENDING`, executed detached (~23.2s runtime), and delivered completion notification out-of-band to chat.


One-trip identity probes through the dispatch API ("reply in one line with which model powers you; no tools"), combined with captured response logs (the streaming chunks carry the actual served model id, and failure lines carry the exception chain). This pair — record fields + wire capture — is the ground truth; model self-reports alone are unreliable and must not be used as the sole signal.
