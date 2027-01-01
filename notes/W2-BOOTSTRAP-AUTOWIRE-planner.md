# W2-BOOTSTRAP-AUTOWIRE — planner status

- Status: PLAN COMMITTED.
- Plan: tasks/20261201-equityscout-tdd-replication/W2-PLAN.md @ commit ebd27d4 on main.
- What the plan covers: detection rules (pytest/dev-deps/mypy for Python; node test/typecheck for
  Node) with priority-ordered signals and fail-closed echo messages; files to change
  (bootstrap-tdd.sh detection fns wired into fill_common, README docs, three fixture
  extensions); RED/Green matrix; gates (1,5,8,15) cited to knowledge/code-quality.md.
- Key correction vs the user's original framing: the script has NO "SKELETON placeholders"
  or emit_stage — it is a sed-substitution generator over @VAR@ template slots
  (fill_common), so the plan correctly names the slots and the fail-closed echoes it emits.
- Verified against script: fill_common@610, GENERATED_CHECK/GENERATED_DSN heredocs,
  python_db_stages@350-525 (uv run --no-sync + python3 fallback, pg_isready/psql checks),
  detect_existing_pg, named-db mode.
- Gaps left for the builder (noted in the plan, no code written yet):
  1. detection functions are new; builder must keep the existing scratch symlink guard
     (detect_existing_pg) and named-db DSN resolution untouched.
  2. tsconfig.json may be missing on a plain node repo -> typecheck not wired (plan: honest).
  3. gate 15 tsc may be absent (plan already fail-closes that; builder must not add a
     fabricated tsc step).
  4. fixtures must be extended BEFORE the script changes (RED first), per the user's TDD framing.
- No push to any remote. Next: builder implements per the plan; critic blind-reviews.
