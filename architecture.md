# Components and lifecycle

The participant owns the working branch. An evaluator can append evidence to a request. Only an explicit participant decision can apply a proposed change to current work.

| Component | Responsibility | Failure behavior |
|---|---|---|
| Workspace | Record goal, prediction and current revision | Allow local work while evaluation is unavailable |
| Checkpoint store | Save selected artifacts and capture limits | Show missing fields and expiry before submission |
| Dispatcher | Route a question to a test, simulation, model or person | Expose pending status, timeout and cancellation |
| Result store | Bind evidence to its request and original attempt | Reject mismatched identifiers and deduplicate retries |
| Comparison view | Show original and current state side by side | Mark unavailable evidence explicitly |
| Branch manager | Create isolated trials and compare outcomes | Refuse to overwrite a newer revision |

## Three independent states

1. **Request** moves from pending to answered, failed or cancelled. A timeout warns the learner while allowing a late answer. A retry gets a new request ID linked to the earlier one.
2. **Evidence** may be available, partial or expired. A successful answer can reference evidence that has since disappeared.
3. **Decision** may be open, applied or closed. A late reply to a closed decision is available for review if retention permits. It cannot reopen the decision automatically.

## Routing

Run the cheapest authorized check that can actually resolve the question. A recorded sample ID can settle which input was read. A simulation can estimate what changing it would do. A teacher can challenge the learner's interpretation. A model can propose a test. Keep these sources distinct in the comparison view.

If the participant requests thinking time, hold the hint until release. Record delivery and reveal separately. If a branch changes while a reply is in flight, attach the result to the original and display a comparison. Never silently retarget a reply.

## Capture boundaries

Default to project data selected for this attempt. Exclude credentials, unrelated activity and private conversations. Show the participant what leaves the workspace before external evaluation. Use short, visible retention periods for raw traces and let the participant pin a permitted trace.

Deletion removes retained artifacts and derived copies under the system's control. Cancel pending jobs and reject late writes for deleted attempts. Explain any limits on deletion at external providers before sending data.

[Record contract](records.md) · [Overview](README.md)
