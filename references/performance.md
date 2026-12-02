# Measure a migration slice

Use this guide when the user requests performance measurement. Start with an operational question. For an order read, measure successful responses per second, errors, and p95 latency at the expected arrival rate. For an import worker, measure completed records per second, queue delay, and peak memory at a representative batch size. Take acceptance limits from the service SLO or the user's decision. Without a budget, report the difference and uncertainty.

| Question | Tool and use |
| --- | --- |
| Can the HTTP endpoint sustain the expected load? | Run the same [k6](https://grafana.com/docs/k6/latest/using-k6/thresholds/) scenario against isolated PHP and Rust deployments. Assert response correctness and configure thresholds for latency and errors. Record dropped iterations and achieved load. |
| Did a Rust computation regress? | Use [Criterion.rs](https://bheisler.github.io/criterion.rs/book/) with representative inputs and an optimized benchmark build. Compare repeated measurements against a saved Rust baseline. Keep fixture construction outside the timed region unless it is part of the operation. |
| Where does CPU time go under load? | Profile the optimized Rust workload with symbols using [cargo-flamegraph](https://github.com/flamegraph-rs/flamegraph). If latency rises while CPU stays low, inspect database query timing, pool waits, queue lag, and downstream spans before changing Rust code. |

Use equivalent hardware limits, database contents, indexes, cache state, worker counts, and production-like runtime settings. Warm both services, repeat runs, and separate cold-start results where relevant. For requests that write, reset fixtures between trials and isolate external side effects. Include the revisions, commands, dataset, duration, offered load, achieved throughput, latency distribution, failures, and run-to-run spread. Compare resource use at equivalent successful throughput. After changing one suspected bottleneck, rerun both parity tests and the original workload. Report a noisy or incomplete comparison as inconclusive.
