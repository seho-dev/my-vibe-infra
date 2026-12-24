# Review Report Contract

> **Output language**: Write the delivered review report in the user's language (or local project convention), keeping technical terms in English.

1. **Verdict & completeness**: Briefly state `done / partial / missing / unverifiable` against the requirements, with implementation or verification evidence.
2. **Findings**: Output by severity as `[P-level] Title — file:line`, including requirement basis, trigger condition, impact, evidence, and minimal fix direction. Merge issues with the same root cause; for omissions cite the requirement and wiring location without inventing line numbers. If there is no confirmable problem, say so directly.
3. **Review record**: Briefly describe the relevant architecture, end-to-end flow, scope/baseline, actual verification commands with exit status, and key limitations. For complex state flows, permissions, data transforms, or external/host integrations, point out specific uncovered contracts and required regression tests or reproduction steps; avoid generic checklists, and do not penalize low-risk changes for lacking new tests or TDD.
4. **Architecture dependency diagram**: When the change touches modules, services, hooks, or state flow, include one Mermaid `flowchart` showing the current architecture around the change: changed modules (marked), upstream callers, downstream dependencies, and dependency/data direction. Label nodes with module names or `path/file`, keep scope to the reviewed path rather than the whole repo, and caption it as the reviewed scope (ASCII fallback if Mermaid cannot render). Skip when there is no architectural dependency (pure text, config, or one-line fix).
5. **Complexity & score**: Judge complexity as `Low / Medium / High`; list 1–3 simplification points only when over-engineered relative to current needs; provide a `0–10` score with its basis, or `N/A` for empty scope or insufficient key evidence.
6. **Commit message**: Finish with one semantic commit message following local convention (default `type(scope): summary`) summarizing the actual change; note that it applies after fixes when blockers exist, or mark `N/A` when there is no diff.

| Level / Status | Basis | Verdict |
| :--- | :--- | :--- |
| P0 | Confirmed catastrophic or release-blocking issue | BLOCK |
| P1 | Severe failure of core function, security, or compatibility | BLOCK |
| P2 | Functional, performance, or maintainability defect that should be fixed under reasonable conditions, including missed requirements | CHANGES REQUESTED |
| P3 / Suggestion | Limited-impact issue or non-blocking cleanup with real value | PASS WITH NOTES |
| Done | Requirements complete with no confirmable issue | PASS |
| Missing evidence | Key requirement or evidence cannot be confirmed | INCONCLUSIVE |
| Empty scope | No task/acceptance object and no diff | NO DIFF |

Only raise issues and assumptions that affect the conclusion. Use brief Mermaid or ASCII diagrams only when flows are hard to convey in prose; never draw decorative diagrams or write files into the workspace. Before delivery, verify that location, evidence, severity, score, and verdict are consistent.
