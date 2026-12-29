# NVU Research Ideas

**Research directions at the intersection of AI, educational technology, and reproducible engineering.**

Led by **Lê Viết Hoài Nam** (NVU Academy). Research planning and documentation are AI-assisted by Migi. This is a public research-proposal repository, not a claim of deployed products or completed experiments.

## Research roadmap

Every proposal has a falsifiable question, a baseline, a small first experiment, and a decision gate. No private datasets, student records, credentials, or proprietary code are included.

| ID | Research question | Proposed experiment | Success criterion |
|---|---|---|---|
| RI-01 | Can resource-aware AI routing lower the cost of reliable work? | Compare deterministic tools, lightweight language models, and stronger models on the same held-out tasks. | Lower cost per correct result, with comparable quality and reported latency. |
| RI-02 | Can delta-only agent coordination prevent duplicate work? | Simulate interleaved checkpoints and repeated tasks with revision identifiers and explicit stop signals. | No duplicate execution, reproducible event history, and stop/revocation compliance. |
| RI-03 | Can structured evidence passports make model evaluations auditable? | Test valid, malformed, duplicate, and incomplete synthetic experiment receipts. | Reject invalid records; maintain separate counts for configurations, fits, gradient updates, and inference. |
| RI-04 | Can claim-to-evidence checking improve technical portfolio accuracy? | Build a fictional product inventory with citations, revisions, assets, and test coverage. | Trace every numeric claim to an evidence record; flag missing or inaccessible evidence. |
| RI-05 | Can teacher-in-the-loop automation reduce preparation effort without losing quality? | Compare teacher-reviewed fictional lesson plans, rubrics, and feedback with a manual baseline. | Measure time, agreement, corrections, and errors with no learner records. |
| RI-06 | Can a release-readiness matrix identify blockers before public deployment? | Use a synthetic repository with varied asset provenance, tests, access controls, and documentation. | Hold unverified releases; distinguish static inspection from runtime verification. |
| RI-07 | Can adaptive experiment allocation improve learning efficiency under resource constraints? | Run disjoint configurations on a small licensed dataset; record validation, holdout, resource consumption and rollback. | Show a reproducible improvement over the baseline or retain the baseline. |
| RI-08 | Can accessible demo QA improve the reliability of educational product demonstrations? | Build a fictional web interaction with keyboard navigation, captions, responsive layout and print output. | Identify broken assets, focus issues, answer leakage, and untested environments. |

## Evidence and status

All eight entries are **research proposals**. No performance result, production deployment, or educational efficacy is asserted here. When work is completed, a revision-specific report should document:

- Research question, source and data permissions;
- Baseline, exact split, configuration, seed and metrics;
- Independent checks, failure cases, and limitations;
- Reproduction instructions and artifact integrity;
- Decision: retain, revise or roll back.

## Priority

Start with agent coordination and evidence integrity, then cost-aware routing and claim verification. Before scaling a promising result, rerun against an independent held-out set and report uncertainty.

## Collaboration

Research feedback and well-scoped reproducibility suggestions are welcome. Public visibility does not itself grant an open-source license; any future code or datasets will state applicable rights and permissions.

Maintained by NVU Academy · Research planning, December 2026.
