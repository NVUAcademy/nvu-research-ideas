# RI-01A — Dependency-aware repair of structured AI outputs

**Status: proposed protocol; not executed.** An extension of RI-01 and RI-04, intended to measure useful work per unit of compute.

## Research question

When an AI-generated structured document violates a small number of known constraints, can a bounded, dependency-aware patch workflow reduce cost without reducing accepted quality compared with regenerating the entire document?

## Experimental design

Generate a new, reproducible set of fictional documents with independently computable truth: lesson schedules, anonymized fictitious inventory reports, and project checklists. Use separate development and untouched held-out sets; publish the generator specification and seeds only for training and development. The evaluator may use gold only after generation or repair, never in a model prompt unless a derived value is legitimately available to the production workflow.

- **A — Baseline:** regenerate the whole document from the original specification and list of failing checks, within a fixed retry budget.
- **B — Local repair:** repair computable inconsistencies deterministically; request a patch only for unresolved fields, with exact field identifiers, a bounded output schema and the same model/retry budget as A.
- **C — Dependency-aware repair:** B plus a declared dependency graph, automatic revalidation of affected references, rollback on new violations, and abstention where required.

Use the same starting defective document for all arms. Balance the order of comparisons and hold the evaluator fixed. Record actual model identifier and parameters, but do not claim cross-provider generalization from a single provider or model.

## Example synthetic fixture

A fictional training agenda has three blocks lasting 10, 20 and 15 minutes. The reported total is deliberately 40 minutes rather than 45. A separate summary states the number of blocks. Test both independent arithmetic errors and dependent cross-reference errors. Include cases with a missing field, invalid patch key, an ambiguous editorial change, and an otherwise-correct document.

## Measurements

Report per-document correctness against an independent rule oracle; remaining pre-existing violations; newly introduced violations; untouched-field preservation; abstention and review workload; wall-clock time including revalidation; input and output tokens; and total cost per accepted document. Record attempted requests and failed/retried runs separately. Human reviewers should assess meaning preservation on a blinded subset before claims about semantic quality.

## Decision gate

Freeze thresholds before revealing held-out labels. Require no material decrease in acceptance quality or meaning preservation, no forbidden mutations, and a positive cost or latency improvement with uncertainty estimates. If the patch approach creates more review work, report that cost rather than ignoring it. Include subgroup and negative results. Fall back to the original document or the existing baseline on any failed gate.

## Resource and disclosure boundaries

Use fictional data, permitted tools, bounded usage, and no external publication of private artifacts. No claim of model capability or realized savings is made until the evaluation has been run and independently checked.
