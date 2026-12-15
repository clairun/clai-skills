---
name: "Performance"
description: "Use to profile a bottleneck, compare implementations or report a change in speed or capacity."
---
# Performance

## Define the comparison

Write the claim, metric, unit and user-visible path before measuring. Inspect what the harness times.
Capture a baseline before changing anything. Use realistic inputs, production builds and settings for both sides.
Match versions except for the intended change. Record differences in tuning and starting state.

## Verify the work

- Check outputs or side effects to prove the intended work ran inside the timed interval.
- Count failures, retries, timeouts and partial results separately. Check for skipped work.
- Profile separately to identify the limiter, including CPU, contention, disk, network, dependencies or the load generator.
- Compare the claimed saving with the changed step's share of total time. Measure the end-to-end path too.

## Repeat and report

Alternate candidates under comparable load and reset relevant state. Report run count and spread for each.
One run gives a labeled estimate only. Treat overlapping results as inconclusive.
Withhold a winner if work was unconfirmed or one side was untuned.

Give workload, versions, settings, metric and units, error counts, bottleneck and user-visible effect.
Recommend an optimization only where the measured limit supports it.
