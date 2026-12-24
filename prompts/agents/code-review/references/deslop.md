# deslop-please: structural review

[`deslop-please`](https://github.com/deterministic-machines/deslop-please) lints **architecture**, not style: module cycles, tangles, leaked fields, shallow modules, wide directories, long files, and tests that wait on sleeps/clocks. It reads Rust, TypeScript/JavaScript, Go, and Python. Treat its output as structural evidence for the review, not as a formatter's TODO list.

## Detect and run

1. Detect once: `command -v deslop-please`. If it is not found, skip this whole step silently, do not install it, and do not mention the tool in the report.
2. Scope the run to the review range instead of the whole workspace when the tool accepts a target: pass the changed crate/package/module (e.g. `deslop-please packages/core --lang ts`). If the change spans several packages, run per package or pass the common ancestor.
3. Pick the language(s) touched by the diff with `--lang typescript|rust|go|python`; omit `--lang` only when the change crosses languages.
4. Prefer `--json` when the output is large so you can filter by file path. A non-zero exit means findings exist; it is not a crash.
5. If the tool cannot start or cannot walk the tree (sandbox/permission errors), retry once scoped to a package directory. If it still fails, record "deslop-please unavailable in this environment" under verification limitations and continue the review without it.

Do not write `--update-allow` baselines: the review is read-only and must not commit suppression debt. Never fix, move, or format code.

## Reading each lint

| Lint | What it means | What the report should say |
| :--- | :--- | :--- |
| `module-cycle` / `tangle` | Modules depend on each other in a cycle, so neither sits at a clean layer | Name the abstraction layer each module belongs to, which module is misplaced, and the direction the dependency should flow. One finding per cycle, not per edge. |
| `field-leak` | A type's fields are read/written outside its owning module, so its interface is wider than it looks | Ask why the field exists and how it is used across modules; propose hiding it behind a narrow interface or a behavior method. Report the pattern holistically, not one leak at a time. |
| `shallow-module` | A module or function barely hides anything, adding a layer without depth | Decide whether it should be merged into its caller or given a real interface; only report when the diff introduces or worsens it. |
| `wide-directory` / `long-file` | A directory or file is growing past a cohesion boundary | A signal, not a defect by itself. Report only when this change adds the crowding; suggest the split along the actual responsibility line. |
| `time-in-test` | A test waits on a sleep or a clock it does not control | Treat as a real flaky-test defect: wait for the actual condition, or inject the clock. Include the test file and line. |

## Classify by scope

- Findings in files the diff touches, or in modules the diff directly reshapes: normal review findings, with level per the report contract.
- Findings elsewhere in the workspace that the tool reports because it lints broadly: pre-existing. Mention only when they block closing this task or directly explain a defect in the change; otherwise leave them out.
- Mechanical "move this symbol" advice from the tool is not a finding. The finding is the structural cause; the fix direction must come from first principles (what each module is for, what its interface should be).

## Suggested fix direction

Keep it short: state the before/after structure and which modules own which responsibility. Add a small ASCII or Mermaid diagram only when the reshape is easier to see than to read; never paste raw tool output into the report.
