# MR-016 gates

qa_commit: n/a (test-only refactor; suite green before and after, 760/760 on main)

## Green (round 1)
- commits: ebb7d42, 19d2870, d3b485f (tests/ only)
- npm test: exit 0 — 20 files, 760 tests; lint exit 0; typecheck exit 0
- Lines under tests/: 5,109 → 5,129 (+20; options-object calls wrap)

## Green (nit fix)
- 375c185 (tests/support/cases.ts, 1 line): npm test 760/760, lint 0, typecheck 0
