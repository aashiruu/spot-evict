# Interruption Testing, Simulation, and Cost Accounting

Every measurement below is labeled `REAL AWS`, `MOCKED INTERRUPTION`, or `SIMULATED` and carries its run ID, sample size (`N`), and spread (`min, median, max`).

## Stage 2: Checkpoint Write Latency and Corruption Fallback (REAL AWS)

### Write Latency Across Three State Sizes (`N = 10` writes per size, `us-east-1`)
| State Padding | Wire Payload | Min Write (ms) | Median Write (ms) | Max Write (ms) | S3 PUTs | S3 DELETEs |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `0 B` (`stage2-bench-0`) | `388 B` | `472.84 ms` | `726.90 ms` | `2,052.46 ms` | `10` | `7` |
| `64 KiB` (`stage2-bench-65536`) | `87,792 B` | `1,228.32 ms` | `1,817.41 ms` | `2,377.96 ms` | `10` | `7` |
| `1 MiB` (`stage2-bench-1048576`) | `1,398,514 B` | `17,972.82 ms` | `48,594.30 ms` | `1,286,375.99 ms` | `10` | `7` |

### Mid-Job `SIGKILL` and Corruption Recovery (`REAL AWS`)
- **`kill -9` Recovery (`kill9-ec2-test` -> `kill9-ec2-clean`, N=1):** Killing the worker process mid-flight preserved the durable S3 checkpoint at `chunk=14000`; the replacement worker resumed from `14000` (`364.91 chunks/s`) and matched the exact target SHA-256 digest.
- **Corrupt Checkpoint Fallback (`TestCheckpointSaveResumeAndFallbackOnCorruption`, local unit test):** Overwriting the newest checkpoint with invalid bytes caused `LoadLatest` to reject the SHA-256 mismatch and fall back cleanly to the previous valid checkpoint.

## Stage 3: Spot Fleet with Periodic Checkpoints Only (REAL AWS)
- **Run ID:** `stage3-fis-periodic` (`100,000` chunks, `checkpoint_every=5000`, `spot_watch_itn=false`, `N=1`)
- **FIS Experiment ID:** `EXP4UdjQg3XE1xhTG6` (`aws:ec2:send-spot-instance-interruptions`, `durationBeforeInterruption=PT2M`)
- **Outcome:** `SPOT1` (`i-0e37bcfa9969eb667`) ignored the 2-minute notice and ran until termination at `15:13:05.000Z`, rolling back to `chunk=65000`. Replacement `SPOT2` (`i-074bfa75f574a11d5`) resumed at `15:13:18.640Z` (`367.12 chunks/s`) and matched the baseline checksum (`666214f8b947cdf1b52b1c3ce753bc1c561e8b7c6e69f6bdc03c3d33cd53e99a`).

| Replacement Phase | Start (UTC) | End (UTC) | Duration |
| :--- | :--- | :--- | :--- |
| ASG Detection + EC2 Launch | `15:13:05.000Z` | `15:13:11.000Z` | `6.00 s` (`1.55 s` detection + `4.46 s` launch) |
| OS Boot (`cloud-init` start) | `15:13:11.000Z` | `15:13:17.275Z` | `6.28 s` |
| User-Data Init (IMDSv2 + S3 binary download) | `15:13:17.275Z` | `15:13:18.633Z` | `1.36 s` |
| Worker Startup + S3 Checkpoint Load | `15:13:18.633Z` | `15:13:18.640Z` | `0.007 s` (`7 ms`) |
| **Total Interruption-to-Resume** | `15:13:05.000Z` | `15:13:18.640Z` | **`13.64 s`** |

## Stage 4: Interruption Notice Handling (`MOCKED INTERRUPTION` and `REAL AWS`)
- **Mocked IMDSv2 Test (`mock-itn-w1` -> `mock-itn-w2`, `MOCKED INTERRUPTION`, N=1):** Local HTTP metadata mock served `spot/instance-action`; `mock-itn-w1` detected the notice within `500 ms`, flushed its final checkpoint, and exited cleanly; `mock-itn-w2` resumed with `0` wasted chunks and exact checksum match.
- **Real AWS FIS Notice Test (`stage4-fis-notice-w1` -> `stage4-fis-notice-w2`, `REAL AWS`, N=1, FIS `EXPwEpC4Nyrod4bnxz`):**
  - EventBridge delivered the warning to CloudWatch Logs at `15:28:11.550Z` (`+2.550 s` after `15:28:09.000Z` emission, `117.45 s` remaining).
  - IMDSv2 local poller (`500 ms` interval) detected the notice at `15:28:12.490Z` (`+3.490 s` after emission, `0.94 s` after EventBridge, `116.51 s` remaining).
  - `SPOT1` (`i-0d417b5c348a7d8ab`) flushed a `411 B` emergency checkpoint at `chunk=47030` in `60.314 ms` and exited cleanly (`0` missed notices). `SPOT2` (`i-07e8322e604cf8570`) booted in `13.61 s` and finished all `100,000` chunks (`369.94 chunks/s`, checksum verified).

## Stage 5: Lease and Fencing (`REAL AWS`)
| Mode | Run ID | Frozen Worker (`W1`) After `SIGCONT` | Replacement (`W2`) Outcome | Final S3 State |
| :--- | :--- | :--- | :--- | :--- |
| **Without Fencing** (`-lease-table ""`) | `stage5-unfenced-before-155814` (N=1) | Woke at `16:02:36.406Z` and **wrote stale `ckpt-000000000955-f000000000001.json` at `16:02:37.971Z`** (`6.85 s` after `W2` finished) | Completed `25,000` chunks at `16:02:31.119Z` | **FAILED / SPLIT-BRAIN** (stale `chunk=955` overwrote completion) |
| **With DynamoDB Fencing** | `stage5-sigstop-midflight-201948` (N=1) | Woke at `20:27:22.025Z`, failed ownership check (`HEARTBEAT FENCED OUT`), exited `3` (`0` S3 writes) | Acquired `fencing_token=2`, finished `20,000` chunks (`8d01dc8f...`) | **PASS** (exact baseline match) |

## Stage 6: Strategy Comparison on Real AWS (`REAL AWS`)
All four runs executed on `t3.micro` Spot (`us-east-1a`, `$0.0025/hr`) for `100,000` chunks (`10,000` rounds/chunk) with one injected FIS Spot interruption (`durationBeforeInterruption=PT2M`) triggered at `t = 45 s` post-launch (`N = 1` per cell to stay within the `$15` monthly budget cap):

| Strategy | Run ID | Interruptions | Resumed Chunk | Wasted Chunks | Checkpoints | Checkpoint Overhead | Total Compute | Final Worker | Checksum |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A: None** | `stage6-A-none-163037` | 1 | 0 | 62,876 | 0 | `0.00 ms` | `427.42 s` | `262.42 s` | PASS |
| **B: Notice-only** | `stage6-B-notice-only-164121` | 1 | 25,603 | 0 | 1 | `66.90 ms` | `261.68 s` | `195.55 s` | PASS |
| **C: Periodic (15k)** | `stage6-C-periodic-165042` | 1 | 60,000 | 5,683 | 3 | `249.61 ms` | `270.58 s` | `105.58 s` | PASS |
| **D: Periodic + notice** | `stage6-D-periodic-plus-notice-165857` | 1 | 33,640 | 0 | 8 | `632.09 ms` | `263.46 s` | `175.27 s` | PASS |

## Stage 7: Simulator Validation and Sweep (`SIMULATED`)

### Validation Gate Against Real AWS Runs (`+/- 5.0%` Pre-Declared Tolerance)
| Configuration | Reference Run ID | Real Compute (`REAL AWS`) | Simulated Compute (`SIMULATED`) | Relative Error | Gate |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Stage 1 On-Demand Baseline | `od-base-1..3` (mean) | `263.31 s` | `263.31 s` | `0.00%` | PASS |
| Strategy A (`none`) | `stage6-A-none-163037` | `427.42 s` | `428.31 s` | `+0.21%` | PASS |
| Strategy B (`notice-only`) | `stage6-B-notice-only-164121` | `261.68 s` | `263.46 s` | `+0.68%` | PASS |
| Strategy C (`periodic-15k`) | `stage6-C-periodic-165042` | `270.58 s` | `270.47 s` | `-0.04%` | PASS |
| Strategy D (`periodic+notice`) | `stage6-D-periodic-plus-notice-165857` | `263.46 s` | `263.94 s` | `+0.18%` | PASS |

### Monte Carlo Sweep Across Checkpoint Intervals and Eviction Rates (`SIMULATED`, `N = 500` trials/cell, 2h base job)
| Evictions/hr | Checkpoint Interval | Mean Wall Time (`SIMULATED`) | P95 Wall Time (`SIMULATED`) | Wasted Compute % | S3 PUTs | DDB WRUs | On-Demand ($) | Spot Total ($) | Net Savings |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0.50 | 10 s | `7,257.4 s` | `7,284.2 s` | `0.00%` | `720.8` | `2,165` | `$0.022578` | `$0.014352` | `36.43%` |
| 0.50 | 60 s | `7,221.7 s` | `7,248.3 s` | `0.02%` | `120.7` | `1,565` | `$0.022578` | `$0.010562` | `53.22%` |
| 0.50 | 300 s | `7,219.4 s` | `7,242.5 s` | `0.07%` | `24.8` | `1,470` | `$0.022578` | `$0.009961` | `55.88%` |
| 0.50 | 600 s | `7,234.2 s` | `7,363.1 s` | `0.28%` | `12.7` | `1,461` | `$0.022578` | `$0.009906` | `56.12%` |
| 0.50 | Notice-only (`0 s`) | `7,328.1 s` | `7,254.9 s` | `1.59%` | `2.0` | `1,469` | `$0.022578` | `$0.009966` | `55.86%` |
| 2.00 | 10 s | `7,299.4 s` | `7,349.2 s` | `0.01%` | `722.4` | `2,172` | `$0.022578` | `$0.014417` | `36.14%` |
| 2.00 | 300 s | `7,284.7 s` | `7,488.6 s` | `0.39%` | `26.4` | `1,482` | `$0.022578` | `$0.010058` | `55.45%` |
| 2.00 | Notice-only (`0 s`) | `7,540.8 s` | `9,406.6 s` | `3.95%` | `4.9` | `1,512` | `$0.022578` | `$0.010272` | `54.51%` |
| 8.00 | 10 s | `7,469.5 s` | `7,565.9 s` | `0.05%` | `728.2` | `2,203` | `$0.022578` | `$0.014678` | `34.99%` |
| 8.00 | 300 s | `7,535.3 s` | `7,839.8 s` | `1.55%` | `33.1` | `1,529` | `$0.022578` | `$0.010433` | `53.79%` |
| 8.00 | Notice-only (`0 s`) | `7,802.3 s` | `8,966.1 s` | `5.16%` | `17.0` | `1,566` | `$0.022578` | `$0.010695` | `52.63%` |

- **Agreement with Young-Daly:** Under `0%` IMDSv2 notice (`stage7-sim-sweep-132x50`, `SIMULATED`), empirical wall-clock optima match unadjusted Young-Daly (`sqrt(2 * delta * M)`). Under `95%` IMDSv2 notice capture, effective unannounced failure rate drops by `20x`, shifting the empirical optimum upward to `300 s - 600 s` (`4.47x` unadjusted Young-Daly).

## Stage 8: Computed vs. Billed Cost Accounting

### Per-Run Marginal Resource Cost (`REAL AWS`, `100,000` chunks, `us-east-1a`)
- `t3.micro` On-Demand rate: `$0.0104/hr` (`$0.0000028889/s`); `t3.micro` Spot rate during runs (`DescribeSpotPriceHistory`): `$0.0025/hr` (`$0.0000006944/s`, `76.0%` nominal rate discount).
- S3 Standard PUT: `$0.005 / 1,000` (`$0.000005/PUT`); DynamoDB On-Demand WRU: `$1.25 / 1,000,000`.

| Strategy (`REAL AWS`) | Compute Cost | S3 + DDB API Cost | Total Marginal Run Cost | Net Saving vs On-Demand |
| :--- | :---: | :---: | :---: | :---: |
| On-Demand Baseline (`od-base-1..3` mean) | `$0.000761` | `$0.000000` | `$0.000761` | Baseline |
| Strategy A: None (`stage6-A-none-163037`) | `$0.000297` | `$0.000000` | `$0.000297` | `61.0%` |
| Strategy B: Notice-only (`stage6-B-notice-only-164121`) | `$0.000182` | `$0.000010` | `$0.000192` | `74.8%` |
| Strategy C: Periodic (`stage6-C-periodic-165042`) | `$0.000188` | `$0.000020` | `$0.000208` | `72.7%` |
| Strategy D: Periodic + notice (`stage6-D-periodic-plus-notice-165857`) | `$0.000183` | `$0.000045` | `$0.000228` | `70.0%` |

### Where Net Saving Turns Negative
1. **Including FIS fault-injection fees:** Each 2-minute AWS FIS interruption experiment bills `2 action-minutes * $0.10 = $0.200000`, which exceeds the `$0.000761` On-Demand run cost by `263x` (FIS is a synthetic test-harness cost only).
2. **Hyper-frequent S3 checkpointing (`< 5.8 s` interval on `t3.micro`):** At 1 checkpoint/second (`263` PUTs = `$0.001315`), S3 API charges alone exceed the `$0.000761` On-Demand baseline even with zero interruptions.
3. **Extreme eviction churn (`> 243 evictions/hr` in `SIMULATED` model):** Once average time between interruptions approaches the `13.64 s` ASG replacement boot overhead, no forward progress occurs.

### Computed Cost vs. Cost Explorer Billed Cost (`2026-11-23` to `2026-11-29`)
- **Cost Explorer Billed (`ce:GetCostAndUsage`):** `$0.00 USD` across `2026-11-23` through `2026-11-29` (`UsageQuantity` recorded: `132.40` on Nov 23, `1457.51` on Nov 24, `319.01` on Nov 25, `739.17` on Nov 26, `37.00` on Nov 27, `32.00` on Nov 28).
- **Cause of Gap:** AWS Free Tier absorbed all `t3.micro` compute hours, S3 API requests, and DynamoDB writes on the account, and inactive cost allocation tags grouped usage under `project$` rather than `project$spot-evict`.
