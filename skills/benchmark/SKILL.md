---
name: "benchmark"
description: "Read CI's Criterion system benchmark run and record results to docs/performance.md"
---
## Steps

1. **Get the benchmark run**: CI runs `system_bench` on every pull request (`.github/workflows/bench.yml`). Open the run for the commit and wait for it to finish. Never run the benchmarks on this PC.

2. **Read results**: Read the run's log and extract the timing data for each system at each entity count.

3. **Read docs/performance.md**: Find the `## Benchmark History` section.

4. **Append new entry**: Add a new dated entry to the Benchmark History section with a markdown table showing all system timings. Format:

```
### YYYY-MM-DD - <commit hash (short)>

| System | 1K | 50K |
|--------|-----|-----|
| decision | Xus | Xus |
| damage | Xus | Xus |
| healing | Xus | Xus |
| attack | Xus | Xus |

Combined 50K: X.Xms (X.X% of 16ms budget)
```

5. **Summarize**: Print a short analysis comparing to the previous entry (if any). Which systems improved, regressed, or stayed the same. Include the Factorio-style budget math.

## Rules

- Compare only runs from the same kind of machine; note when an older entry was measured on this PC
- Round timings to nearest whole us in the table
- Use the median value (middle of the `[low median high]` range) from Criterion output
- If a previous benchmark entry exists, note regressions >5% or improvements >5%
- Don't modify anything in performance.md outside the Benchmark History section
- If $ARGUMENTS names systems (e.g. `decision`), record only those
