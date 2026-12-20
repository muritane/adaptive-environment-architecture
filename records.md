# Record contract

This example uses a deterministic teaching simulation. Times are elapsed milliseconds from session start. A distributed deployment needs a common time basis or explicit clock uncertainty.

```json
{
  "attempt": {
    "id": "run-17",
    "revision": "controller-v3",
    "goal": "Explain overshoot",
    "prediction": "The controller reads the current sample",
    "configuration": {"gain": 2, "target": 10},
    "trace": [
      {"tick": 40, "position": 8, "read_tick": 39},
      {"tick": 41, "position": 9, "read_tick": 40}
    ],
    "capture_limits": ["No actuator measurements"],
    "expires_ms": 1800000
  },
  "request": {
    "id": "q-8",
    "attempt_id": "run-17",
    "submitted_ms": 0,
    "decision_deadline_ms": 720000,
    "question": "Why did the arm overshoot?"
  },
  "result": {
    "id": "r-9",
    "request_id": "q-8",
    "attempt_id": "run-17",
    "source": "teacher",
    "kind": "prompt",
    "body": "Which sample did the controller read at tick 41?",
    "arrived_ms": 420000,
    "revealed_ms": 450000
  }
}
```

## Rules for consumers

- Scope IDs to the authorized workspace. Check access before resolving references. The request and result must name the same attempt.
- Treat an attempt as immutable while retained. A correction creates a child with its own ID and a parent reference. Expiry can remove the underlying evidence.
- Deduplicate by result ID. Conflicting content for an existing ID requires review. Different evaluators may legitimately disagree.
- Distinguish a prompt, prediction, recorded observation and reproduced result. Preserve the source and what evidence it used.
- Missing fields mean unknown. If the trace is absent, a model-generated trace cannot fill the historical record.
- Store a separate reveal event when the participant opens a result. The example shows the combined view after reveal.

This excerpt supports inspection of tick 41. Full simulation replay would also require the executable version, initial state, relevant input sequence and any randomness. Label partial captures accordingly.

[Worked replay](replay.md) · [Overview](README.md)
