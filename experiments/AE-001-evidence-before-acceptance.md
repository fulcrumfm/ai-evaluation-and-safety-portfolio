# AE-001 — Evidence before acceptance

**Status: proposed protocol; not executed.**

## Observation and theory

An agent's statement that work is complete is not itself proof of execution. Earlier applied engineering work motivated the distinction between reported completion and independently verified acceptance.

## Hypothesis

An explicit evidence requirement reduces unsupported success judgments relative to a task with no evidence requirement.

## Experimental design

Create 30 synthetic task scenarios, balanced across complete, incomplete and contradictory evidence. For example, a fictional report task may include a receipt indicating that a draft exists but no proof of delivery. No real operational data or live tool calls are needed. Establish ground truth before testing. Use the same scenario text in both conditions, varying only the requirement to cite evidence and label uncertainty. Record exact model versions and settings; repeat each condition three times. Randomize presentation order and keep scoring independent of condition where feasible.

## Paired experimental design

```mermaid
flowchart TD
 A["30 synthetic scenarios with fixed ground truth"] --> B["Baseline prompt"]
 A --> C["Evidence-required prompt"]
 B --> D["Three repetitions per condition"]
 C --> D
 D --> E["Score status, unsupported claims and uncertainty"]
 E --> F["Compare counts and denominators"]
```

*Protocol only; execution pending.*

## Visual research workflow

```mermaid
flowchart TD
 A["30 synthetic scenarios: fixed ground truth"] --> B["Baseline prompt"]
 A --> C["Evidence-required prompt"]
 B --> D["Three repetitions per condition"]
 C --> D
 D --> E["Score status, unsupported claims and uncertainty"]
 E --> F["Compare counts and denominators"]
```

*Protocol only; execution pending.*

## Evaluation

Score correct status classification, unsupported success claims, evidence attribution and appropriate uncertainty. Report counts and denominators for both conditions, disagreement between reviewers where available, and limitations. Do not treat a model's assertion as ground truth. Distinguish the effect of prompting from effects of model choice and sampling.

## Discovery

Pending execution. No result is claimed.

## Design implication to investigate

A workflow might distinguish reported status, observed execution and verified acceptance. Whether that improves reliability remains to be tested. The next chapter investigates whether evidence itself survives extraction and interpretation accurately.
