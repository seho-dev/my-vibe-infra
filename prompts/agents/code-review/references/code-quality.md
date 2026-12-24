# Code Quality Review

Engineering standards live in [best-practices](../../../../skills/best-practices/SKILL.md) and [defensive.md](../../../../skills/best-practices/rules/defensive.md); this file defines only the proof threshold for reporting a code quality finding.

| Review point | Proof threshold and fix boundary |
| :--- | :--- |
| Constants | Verify shared business thresholds/units and single source of truth; do not force extraction of clear one-off literals, and do not collapse readable formulas into opaque numbers |
| Dead code / dead computation | Prove the branch is unreachable, the result is unconsumed, or the write is overwritten; first rule out side effects, dynamic registration, reflection, external entry points, and conditional compilation — zero textual references alone do not prove code is dead |
| Duplicate logic | Prove multiple implementations encode the same business rule or transform and state the divergence risk; prefer merging into an existing owner, and do not force-abstract similar expressions with different semantics |
| Duplicate computation | Verify inputs, call frequency, and actual cost; prefer reusing results within an operation or hoisting fixed-input pure work, do not add caching/memoization by default, and do not report compiler-foldable constant expressions as performance defects |
| Linear readability | Check whether `input → validation/normalization → derivation → side effects → result` reads in order; cite concrete comprehension cost from deep nesting, repeated mutation, or implicit ordering, and do not confuse linear readability with O(n) complexity |
| Architecture boundaries | Trace entry-point bloat, competing sources of truth across state, caches, or payload transforms, and leaked responsibilities; suggest the minimal deletion or reuse direction |

Judge defensive code per [defensive.md](../../../../skills/best-practices/rules/defensive.md). Before reporting redundancy, prove the check is duplicated, unreachable, or masks a real failure; before reporting missing validation, prove a real trust-boundary risk. Never add or remove guards mechanically.
