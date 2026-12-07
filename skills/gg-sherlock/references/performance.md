# Investigate performance

## Read a profile or trace

Identify what the capture measures and select the interval containing the reported symptom. For CPU, walk from samples to the hot call path. For memory, follow retained objects back to the owner keeping them alive. For latency, distinguish time spent running from time waiting on a dependency. Attribute a candidate to a symbol or source location when the capture supports it.

Challenge the first explanation. A frequently sampled function might be normal during startup and irrelevant to a stall two seconds later. Compare an unaffected interval, a paired capture, or a controlled run. State any missing symbols or timing information that limits attribution.

## Improve a measured result

Pick a metric that describes the user’s wait or resource cost. Fix the workload, data size, configuration, and cache state before taking a baseline. If warm and cold runs matter, measure them separately. Repeat the baseline enough to understand ordinary variation.

Use the measurements to choose a change with a plausible mechanism. Make one meaningful change at a time, rerun the same workload, and check correctness alongside the measurement. Undo your unsuccessful attempts without disturbing other changes. If the effect fits within baseline variation, report it as inconclusive.

For a target over several iterations, retain a compact record of hypotheses, measurements, and decisions. After a run of failed attempts, inspect a fresh profile to see whether a different cost dominates. Stop against the user’s target or explain the concrete limiting factor and what further work would require. Report comparable before-and-after values and the command or artifact behind them.
