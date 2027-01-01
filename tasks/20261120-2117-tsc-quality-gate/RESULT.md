# TypeScript quality gate update

## Specification

User request: add tsc checks to the quality gates.
Scope: workspace-wide policy, wave verification, role prompt sources and IDE package.
No retroactive machine-config edits to skipped/archived projects.

## Verification

Used existing repo-local TypeScript 5.9.3; no packages installed.

- PASS: Empty solution-root project check is a no-op; `tsc --project tsconfig.json --noEmit --pretty false`; exit 0 (expected green).
- PASS: Reference build detects broken child; `tsc -b tsconfig.json --force --pretty false`; exit 1 (expected red).
- PASS: Explicit single-project check detects broken source; `tsc --project app/tsconfig.json --noEmit --pretty false`; exit 1 (expected red).
- PASS: Corrected reference graph is green; `tsc -b tsconfig.json --force --pretty false`; exit 0 (expected green).
- PASS: Corrected single-project check is green; `tsc --project app/tsconfig.json --noEmit --pretty false`; exit 0 (expected green).
- PASS: Unreferenced tooling is not covered by app solution; `tsc -b tsconfig.json --force --pretty false`; exit 0 (expected green).
- PASS: Separate tooling config catches its own diagnostic; `tsc --project tooling/tsconfig.json --noEmit --pretty false`; exit 2 (expected red).
- PASS: Corrected independent tooling config is green; `tsc --project tooling/tsconfig.json --noEmit --pretty false`; exit 0 (expected green).
- PASS: Leaf input-list coverage includes real application source; `tsc --project app/tsconfig.json --listFilesOnly --pretty false`; exit 0 (expected green).

- PASS: canonical/IDE quality policy, wave rules, critic and planner sources are byte-identical.
- PASS: builder prompt bodies match; pre-existing differing model/deployment headers preserved.
- PASS: gate 15 appears in all three prompt sources and both repository entrypoints/indexes.
- PASS: git diff --check in both repositories.
- Real-project typecheck: N/A for documentation-only policy repositories; compiler behavior was verified using isolated disposable fixtures, not claimed as an application QA pass.

## Result

PASS (local policy/source update). Gate 15 requires an explicit project-aware TypeScript compiler check with zero errors, actual source coverage and command/config/exit-status evidence. Empty-root no-ops, skipped checks and compiler errors block completion; non-TypeScript/docs-only work can be explicitly N/A. Single configs use project mode with noEmit; reference graphs use build mode with force, plus independent configs.

Canonical and IDE files updated locally. No commit or push performed. No live RikkaHub profile editor writes performed; the three updated source prompts still need live-profile redeployment if their saved app copies do not read the canonical policy dynamically. QA/CI machine wiring is required on the next relevant config touch, not claimed already retrofitted across applications.

The pre-existing untracked rikkahub-agentx-issues-20261026.md was not touched. No existing application source/configuration changed.
