# Interruption Testing, Simulation, and Cost Accounting

Every measurement below is labeled `REAL AWS`, `MOCKED INTERRUPTION`, or `SIMULATED` and carries its run ID, sample size (`N`), and spread (`min, median, max`).

## Stage 2: Checkpoint Write Latency and Corruption Fallback (REAL AWS)

### Write Latency Across Three State Sizes (`N = 10` writes per size, run from local WSL2 client to `us-east-1` S3)
*Note: This benchmark was executed from the local WSL2 client over public internet rather than inside EC2, which accounts for higher median and tail RTTs compared to the `60.31-66.90 ms` in-region EC2-to-S3 emergency flushes measured in Stages 4 and 6.*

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
All four runs executed on `t3.micro` Spot (`us-east-1a`, `$0.0025/hr`) for `100,000` chunks (`10,000` rounds/chunk) with one injected FIS Spot interruption (`durationBeforeInterruption=PT2M`, `N = 1` per cell).

| Strategy | Run ID | Notice / Kill Elapsed | Resumed Chunk | Wasted Chunks | Checkpoints | Checkpoint Overhead | Total Instance-Sec | End-to-End Wall-Clock | Checksum |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A: None** | `stage6-A-none-163037` | `165.00 s` kill* | 0 | 62,876 | 0 | `0.00 ms` | `427.42 s` | `441.06 s` | PASS |
| **B: Notice-only** | `stage6-B-notice-only-164121` | `66.06 s` notice | 25,603 | 0 | 1 | `66.90 ms` | `261.63 s` | `324.60 s` | PASS |
| **C: Periodic (15k)** | `stage6-C-periodic-165042` | `165.00 s` kill* | 60,000 | 5,683 | 3 | `249.61 ms` | `270.58 s` | `284.22 s` | PASS |
| **D: Periodic + notice** | `stage6-D-periodic-plus-notice-165857` | `88.12 s` notice | 33,640 | 0 | 8 | `632.09 ms` | `263.40 s` | `303.29 s` | PASS |

*\*In A and C, `W1` did not flush an event log before hard Spot termination (`165.00 s` active runtime and `13.64 s` ASG reclaim gap are calibrated from the Stage 3/4 Spot reclaim measurements). In B and D, `W1` flushed its event log and called `shutdown -h now` inside `userdata.sh.tftpl`.*

### Replacement Gap Decomposition in Strategies B and D (`REAL AWS`, from `boot_script_started_at` and `worker_launch_at`)
| Replacement Phase | Strategy B (`stage6-B-notice-only-164121`) | Strategy D (`stage6-D-periodic-plus-notice-165857`) | Notes |
| :--- | :---: | :---: | :--- |
| OS Shutdown + ASG Health Check + EC2 Launch + OS Boot | `61.46 s` (`16:43:19.164Z` to `16:44:20.625Z`) | `38.44 s` (`17:01:14.560Z` to `17:01:53.001Z`) | `23.02 s` variance comes from periodic ASG `EC2` health-check polling after `shutdown -h now` |
| User-Data Init (IMDSv2 + S3 binary download) | `1.39 s` (`16:44:20.625Z` to `16:44:22.010Z`) | `1.32 s` (`17:01:53.001Z` to `17:01:54.320Z`) | Consistent across runs |
| Worker Init + Lease Acquire + S3 Checkpoint Load | `0.14 s` (`16:44:22.010Z` to `16:44:22.153Z`) | `0.13 s` (`17:01:54.320Z` to `17:01:54.452Z`) | Consistent across runs |
| **Total Replacement Gap (`W1` exit to `W2` resume)** | **`62.99 s`** | **`39.89 s`** | Slower than `13.64 s` Spot reclaim |

## Stage 7: Simulator Validation and Sweep (`SIMULATED`)

### Validation Gate Against Real AWS Runs (`+/- 5.0%` Pre-Declared Tolerance, Compute-Seconds)
*Note: The simulator validates total compute-seconds using the fixed `13.64 s` Spot-reclaim replacement gap (`RestartOverheadSec`); wall-clock predictions from the sweep do not model the `39.89-62.97 s` OS self-shutdown gap. `Stage1-OnDemand-Baseline` (`263.31 s`) is in-sample by construction.*

| Configuration | Reference Run ID | Real Compute (`REAL AWS`) | Simulated Compute (`SIMULATED`) | Relative Error | Gate |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Stage 1 On-Demand Baseline (in-sample) | `od-base-1..3` (mean) | `263.31 s` | `263.31 s` | `0.00%` | PASS |
| Strategy A (`none`) | `stage6-A-none-163037` | `427.42 s` | `428.31 s` | `+0.21%` | PASS |
| Strategy B (`notice-only`) | `stage6-B-notice-only-164121` | `261.63 s` | `263.46 s` | `+0.70%` | PASS |
| Strategy C (`periodic-15k`) | `stage6-C-periodic-165042` | `270.58 s` | `270.47 s` | `-0.04%` | PASS |
| Strategy D (`periodic+notice`) | `stage6-D-periodic-plus-notice-165857` | `263.40 s` | `263.94 s` | `+0.21%` | PASS |

### Monte Carlo Sweep Across Notice Capture Assumptions and Eviction Rates (`SIMULATED`, `N = 1,000` trials/cell, `BaseComputeSec = 263.31 s`)
*Model parameters in `internal/sim/simulator.go`: `BaseComputeSec = 263.31 s`, `CheckpointWriteSec = 0.080 s` (mean periodic S3 PUT latency from Stages 6C/6D: `79-83 ms`), `RestartOverheadSec = 13.64 s`, `NoticeFlushSec = 0.067 s`, `SpotPerHour = $0.0031/hr`, `OnDemandPerHour = $0.0104/hr`, `S3PutPerThousand = $0.005`, `DDBWritePerMillion = $1.25`. Real AWS runs caught `3 of 3` (`100%`) of injected notices; `0%`, `50%`, `95%`, and `100%` notice capture probabilities below are sensitivity assumptions. Best and second-best wall-clock intervals differ by `0.01 s` to `0.84 s` across `N = 1,000` trials, so flat regions around the optimum lie within Monte Carlo sampling noise.*

| Notice Capture Assumption | Evictions/hr | MTBI (s) | Young-Daly `sqrt(2*0.080*MTBI)` | Sim Best Wall (vs 2nd Best) | Min Mean Wall (`SIMULATED`) | Sim Best Cost (vs 2nd Best) | Min Spot Total (`SIMULATED`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0%` (`CRASH_STOP_NO_NOTICE`) | 0.25 | 14,400 s | `48.0 s` | `30 s` (`60 s`, `+0.10 s`) | `264.57 s` | `0 s` (`300 s`, `+$0.000007`) | `$0.000297` |
| `0%` (`CRASH_STOP_NO_NOTICE`) | 0.50 | 7,200 s | `33.9 s` | `60 s` (`45 s`, `+0.06 s`) | `264.80 s` | `0 s` (`600 s`, `+$0.000007`) | `$0.000298` |
| `0%` (`CRASH_STOP_NO_NOTICE`) | 1.00 | 3,600 s | `24.0 s` | `30 s` (`15 s`, `+0.40 s`) | `265.76 s` | `0 s` (`300 s`, `+$0.000005`) | `$0.000306` |
| `0%` (`CRASH_STOP_NO_NOTICE`) | 2.00 | 1,800 s | `17.0 s` | `15 s` (`20 s`, `+0.04 s`) | `267.92 s` | `0 s` (`300 s`, `+$0.000003`) | `$0.000318` |
| `0%` (`CRASH_STOP_NO_NOTICE`) | 4.00 | 900 s | `12.0 s` | `20 s` (`10 s`, `+0.84 s`) | `270.59 s` | `120 s` (`60 s`, `+$0.000005`) | `$0.000331` |
| `0%` (`CRASH_STOP_NO_NOTICE`) | 8.00 | 450 s | `8.5 s` | `10 s` (`5 s`, `+0.52 s`) | `276.48 s` | `60 s` (`45 s`, `+$0.000001`) | `$0.000347` |
| `50%` (`IMDSV2_NOTICE_50PCT`) | 0.50 | 7,200 s | `33.9 s` | `60 s` (`45 s`, `+0.02 s`) | `264.63 s` | `0 s` (`300 s`, `+$0.000008`) | `$0.000298` |
| `50%` (`IMDSV2_NOTICE_50PCT`) | 2.00 | 1,800 s | `17.0 s` | `20 s` (`15 s`, `+0.44 s`) | `267.11 s` | `0 s` (`300 s`, `+$0.000005`) | `$0.000305` |
| `50%` (`IMDSV2_NOTICE_50PCT`) | 8.00 | 450 s | `8.5 s` | `10 s` (`15 s`, `+0.81 s`) | `274.49 s` | `120 s` (`0 s`, `+$0.000006`) | `$0.000332` |
| `95%` (`IMDSV2_NOTICE_95PCT`) | 0.50 | 7,200 s | `33.9 s` | `0 s` (`300 s`, `+0.08 s`) | `263.86 s` | `0 s` (`300 s`, `+$0.000008`) | `$0.000294` |
| `95%` (`IMDSV2_NOTICE_95PCT`) | 2.00 | 1,800 s | `17.0 s` | `45 s` (`0 s`, `+0.06 s`) | `265.84 s` | `0 s` (`600 s`, `+$0.000007`) | `$0.000296` |
| `95%` (`IMDSV2_NOTICE_95PCT`) | 8.00 | 450 s | `8.5 s` | `45 s` (`60 s`, `+0.43 s`) | `272.02 s` | `0 s` (`300 s`, `+$0.000008`) | `$0.000302` |
| `100%` (`IMDSV2_NOTICE_100PCT`) | 0.50 | 7,200 s | `33.9 s` | `0 s` (`300 s`, `+0.04 s`) | `263.75 s` | `0 s` (`300 s`, `+$0.000008`) | `$0.000294` |
| `100%` (`IMDSV2_NOTICE_100PCT`) | 2.00 | 1,800 s | `17.0 s` | `0 s` (`60 s`, `+0.24 s`) | `265.26 s` | `0 s` (`300 s`, `+$0.000008`) | `$0.000295` |
| `100%` (`IMDSV2_NOTICE_100PCT`) | 8.00 | 450 s | `8.5 s` | `0 s` (`120 s`, `+0.26 s`) | `271.15 s` | `0 s` (`300 s`, `+$0.000008`) | `$0.000299` |

## Stage 8: Computed vs. Billed Cost Accounting

### Per-Run Marginal Resource Cost (`REAL AWS`, `100,000` chunks, `us-east-1a`, Aligned Compute + S3 + DynamoDB Basis)
- `t3.micro` On-Demand rate: `$0.0104/hr` (`$0.0000028889/s`); `t3.micro` Spot rate during Stage 6 runs (`DescribeSpotPriceHistory`): `$0.0025/hr` (`$0.0000006944/s`, `76.0%` nominal rate discount).
- S3 Standard PUT: `$0.005 / 1,000` (`$0.000005/PUT`); DynamoDB On-Demand WRU: `$1.25 / 1,000,000` (`$0.00000125/WRU` across lease acquires, `5 s` heartbeats, and pre-checkpoint ownership checks).

| Strategy (`REAL AWS`) | Compute Cost | S3 API Cost | DynamoDB Lease WRUs (Cost) | Total Marginal Run Cost | Net Saving vs On-Demand |
| :--- | :---: | :---: | :---: | :---: | :---: |
| On-Demand Baseline (`od-base-1..3` mean) | `$0.000761` | `$0.000000` | `53 WRUs` (`$0.000066`) | `$0.000827` | Baseline |
| Strategy A: None (`stage6-A-none-163037`) | `$0.000297` | `$0.000000` | `87 WRUs` (`$0.000109`) | `$0.000406` | `50.9%` |
| Strategy B: Notice-only (`stage6-B-notice-only-164121`) | `$0.000182` | `$0.000010` | `55 WRUs` (`$0.000069`) | `$0.000261` | `68.4%` |
| Strategy C: Periodic (`stage6-C-periodic-165042`) | `$0.000188` | `$0.000040` | `63 WRUs` (`$0.000079`) | `$0.000307` | `62.9%` |
| Strategy D: Periodic + notice (`stage6-D-periodic-plus-notice-165857`) | `$0.000183` | `$0.000045` | `62 WRUs` (`$0.000078`) | `$0.000306` | `63.0%` |

### Where Net Saving Turns Negative
1. **Including FIS fault-injection fees:** Each 2-minute AWS FIS interruption experiment bills `2 action-minutes * $0.10 = $0.200000`, which exceeds the `$0.000827` On-Demand run cost by `242x` (FIS is a synthetic test-harness cost only).
2. **Hyper-frequent S3 checkpointing on `t3.micro`:** On our `263.31 s` job (`$0.000761` On-Demand compute, `$0.000183` Spot compute at `$0.0025/hr`), Spot compute plus S3 PUTs (`$0.000005/PUT`) exceeds the `$0.000761` On-Demand cost once S3 PUTs exceed `115` calls (`< 2.3 s` checkpoint interval), and S3 PUTs alone exceed `$0.000761` above `152` calls (`< 1.7 s` checkpoint interval).
3. **Extreme eviction churn (`> 243 evictions/hr` in `SIMULATED` model):** Once average time between interruptions approaches the `13.64 s` ASG replacement boot overhead, no forward progress occurs.

### Gross Usage vs. Net Billed Cost in Cost Explorer (`2026-11-22` to `2026-11-29`)
- **Gross Usage Cost (`RECORD_TYPE=Usage`, excluding Credits):** **`$0.3451 USD`** (`Amazon Elastic Compute Cloud - Compute: $0.1814`, `Amazon Virtual Private Cloud: $0.0905`, `EC2 - Other: $0.0467`, `AWS Cost Explorer: $0.0200`, `Amazon Simple Storage Service: $0.0062`, `Amazon DynamoDB: $0.0003`).
- **Net Billed Cost (including Credits / Free Tier):** **`-$0.00 USD`** across all 12 active services. AWS Free Tier and promotional credits netted out both the `$0.3451` resource usage and the `~$1.20` expected gross FIS experiment charges across the 6+ injected interruption runs.
