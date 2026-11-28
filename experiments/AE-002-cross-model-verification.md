# AE-002 — Comparative model evaluation and cross-model verification

**Status: proposed protocol; not executed.**

## Observation and theory

Different model families may propose different approaches to the same problem. Diversity of approaches could expose overlooked assumptions, but agreement can also reflect correlated errors or shared context. Prior author-directed work with ChatGPT, Claude and Gemini motivates this question; it is not a controlled benchmark.

## Hypotheses

Structured cross-model review may improve detection of seeded errors relative to single-model self-review. A second hypothesis is that blind independent review may reduce anchoring relative to review that sees the original rationale. Neither is an established finding.

## Experimental design

Use 30 synthetic tasks with predetermined ground truth, covering evidence interpretation, design trade-offs and acceptance decisions. Include correct proposals and proposals containing known defects. Compare single-model self-review, blind cross-model review and cross-model review with the original rationale visible. Rotate model families across proposer and reviewer roles, use matched task inputs and comparable review budgets, randomize task order, and repeat each condition three times where feasible. Record provider, exact model identifier, date, settings, tools, context exposure, token usage, latency and cost where available. Do not infer exact model versions from product names.

## Visual research workflow

```mermaid
flowchart TD
 A["30 synthetic tasks: predetermined ground truth"] --> B["Single-model self-review"]
 A --> C["Blind cross-model review"]
 A --> D["Cross-model review with rationale"]
 B --> E["Ground-truth scoring"]
 C --> E
 D --> E
 E --> F["Compare errors, false positives, time and cost"]
```

*Protocol only; execution pending.*

## Evaluation

Measure seeded-defect detection, false positives, unsupported claims, correct acceptance decisions, uncertainty disclosure, time and cost. Score against predetermined ground truth, not model consensus. Use blinded human scoring where feasible and report reviewer disagreement, denominators and limitations. Separate independent model responses from independent verification of facts.

## Discovery and design

Results pending. Investigate whether role separation, evidence requirements and review independence justify a multi-model architecture. Do not assume a fixed model hierarchy or superiority. Publish only synthetic inputs and reviewed non-confidential results under the publication policy.
