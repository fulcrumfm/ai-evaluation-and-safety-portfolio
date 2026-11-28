# Research methodology

## From observation to design

Start with a real problem; explain the theory, state a falsifiable hypothesis, predefine expected behavior and scoring, describe the controlled experiment, record results including failures, explain discoveries and limitations, then derive design principles. Test those principles in a separate validation step. Every chapter should end with the question that motivates the next chapter.

## Research and acceptance gates

```mermaid
flowchart TD
 A["Observation"] --> B["Falsifiable hypothesis"]
 B --> C["Predefined test and scoring"]
 C --> D["Controlled experiment"]
 D --> E["Observed results and limitations"]
 E --> F["Independent verification"]
 F --> G["Proposed design"]
 G --> H["Separate validation"]
 H --> A
```

*Methodological sequence, not a claim of executed trials.*

## Evidence states

- Documented antecedent: a reviewed project record describes prior work; it is not an independent replication.
- Hypothesis: a proposition not yet tested here.
- Protocol: a defined experiment not yet executed.
- Observed: results recorded with conditions and evidence.
- Independently validated: a separate reviewer or reproducible verification supports the claim.
- Proposed design: a recommendation, not an operational capability.

Record model/version, date, environment, inputs, scoring criteria, repetitions, failures and limitations where applicable. Compare like-for-like conditions; distinguish model failures from tool or integration failures. Report denominators, not only examples. Preserve negative results. Use synthetic data, never real private records. Separate author-directed AI assistance from independent review.

## Cross-model evaluation

Compare independent responses before sharing model outputs. Rotate proposer and reviewer roles, document context exposure and use matched inputs and budgets. Distinguish consensus from ground truth; validate claims with independent evidence and reproducible tests. Measure accuracy, false positives, uncertainty, cost and latency. Record verified model identifiers rather than relying on product branding. See [AE-002](experiments/AE-002-cross-model-verification.md).

## External context

The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) (2023) and its [Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) (2024) are relevant external references for risk-aware design and evaluation. This portfolio does not claim NIST compliance or certification.
