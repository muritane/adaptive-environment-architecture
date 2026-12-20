# Acceptance tests

These are proposed checks for an implementation. The worked example can be inspected by hand.

| Setup and action | Expected result |
|---|---|
| Deliver r-9 while run 23 is active | Open run 17 alongside run 23. The active revision stays unchanged. |
| Deliver r-9 twice | Display one result and one notification. |
| Send r-9 with the wrong attempt ID | Reject the mismatch before displaying it. |
| Request thinking time | Preserve arrival time and withhold the hint until reveal. |
| Compare the recorded and current reads | Compute 4 and 2 respectively. Leave the cause of overshoot unresolved. |
| Remove read identifiers | Mark the historical read unknown. Offer an instrumented new trial. |
| Change the active revision during comparison | Require a fresh comparison before applying edits. |
| Receive a reply after the decision closes | Preserve it for permitted review without applying changes. |
| Delete the attempt before a reply arrives | Reject the late write and do not recreate the attempt. |
| Disconnect the evaluator | Keep local branching available and show pending work. |

## Evaluation

Measure submission to arrival, arrival to voluntary reveal, reveal to correct reconstruction and reconstruction to verified action. Report unsuccessful and abandoned attempts alongside timing distributions. Count how often users apply advice to the wrong revision.

Compare a screenshot-only condition with checkpoint recovery at several delays using the [companion protocol](https://github.com/muritane/feedback-latency-principle/blob/main/09-experiments.md). If restoration becomes faster while errors increase, inspect whether the comparison view encourages premature conclusions.

[Overview](README.md)
