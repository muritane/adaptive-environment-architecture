# Worked replay — the missing sample

Use the [example record](records.md). Assume the controller computes a command as twice the difference between the target and the position it reads. Run 23 is now active and uses a different gain.

## Reconstruct the decision

At tick 41 the current position is 9. The target is 10. The learner expects a command of 2. But the recorded read points to tick 40, where the position was 8. The command implied by the rule is 4.

| Trial | Position used | Computed command |
|---|---:|---:|
| Original read at tick 41 | 8 | 4 |
| Same state with current sample | 9 | 2 |

This establishes a discrepancy in the input and a difference in the computed command. The trace alone cannot establish that the discrepancy caused the overshoot. That requires observing the subsequent dynamics.

## Try a correction

Fork run 17 into a new trial. Keep the gain, initial conditions and input sequence fixed. Change only the sample selection. Compare the maximum excursion above the target over the same interval. Keep run 23 intact. If the full starting state is missing, label the trial a new experiment.

## Remove one field

Hide both read_tick values and repeat the exercise. The same position history admits both sample choices. The correct answer about the historical read is now **unknown**. Instrument the next run to record the missing identifiers. This is the difference between recovering an event and learning how to investigate its recurrence.

## Check the time budget

The teacher's reply arrives after seven minutes. The participant opens it 30 seconds later. With a 12-minute deadline, 4.5 minutes remain. One minute to reconstruct and two to apply leaves 1.5 minutes. Four minutes to reconstruct would miss the deadline by 1.5 minutes.

[Acceptance tests](acceptance.md) · [Overview](README.md)
