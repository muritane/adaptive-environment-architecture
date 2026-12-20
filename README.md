# Adaptive Environment Architecture

*A reference design for feedback, branching and recovery in learning and work*

A learner asks why a simulated arm overshot its target in run 17. While waiting, they change the controller and reach run 23. A teacher replies, “Check which sample the controller read.”

What should open when the learner clicks that reply?

**Open run 17 beside run 23.** Show the original prediction, the recorded samples and the changes since submission. Let the learner try a correction on a new branch. If the samples are missing, say which question can no longer be answered.

This repository specifies that behavior. It is a design document with worked examples and acceptance tests. No running service is included.

## Design goals

- Let the participant control when to request, reveal and apply help.
- Preserve the connection between a result and the exact attempt that produced it.
- Offer an immediate, reversible experiment when a definitive answer takes longer.
- Make missing evidence visible and keep unrelated work intact.

The companion [Feedback Latency Principle](https://github.com/muritane/feedback-latency-principle) explains why delivery, reconstruction and application all consume the time available for a decision.

## How a request moves through the system

```mermaid
flowchart TD
    A[Record prediction and attempt] --> B[Save permitted evidence]
    B --> C[Request evaluation]
    B --> D[Continue on another branch]
    C --> E[Attach result to original attempt]
    E --> F[Compare with current work]
    D --> F
    F --> G{Enough evidence?}
    G -->|Yes| H[Test correction on a branch]
    G -->|No| I[Identify gaps or rerun]
    I --> H
```

## Reading guide

| Document | Decision it supports |
|---|---|
| [Components and lifecycle](architecture.md) | Who owns each transition? |
| [Record contract](records.md) | Which facts must survive an interruption? |
| [Worked replay](replay.md) | Can the learner distinguish two explanations? |
| [Education and work](applications.md) | Which decisions can be delegated? |
| [Acceptance tests](acceptance.md) | What would demonstrate that recovery works? |

## Smallest useful implementation

Start with a local simulation, a versioned attempt record and a delayed result queue. Expose **Save attempt**, **Compare**, **Fork** and **Discard**. Run the [replay exercise](replay.md) with and without sample identifiers. Add a tutor or model only after the system can associate a late result with the correct attempt.

[CC BY 4.0](LICENSE)
