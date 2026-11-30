# spot-evict

A checkpointable Go worker fleet on AWS EC2 Spot that survives instance interruptions and measures how much of the Spot discount remains after rework, checkpoint overhead, lease writes, and replacement time.

> **Disclaimer:** This is a personal learning project. All interruptions in this repository were injected manually (via AWS Fault Injection Service or a local metadata mock), not natural AWS capacity reclaims. Nothing here is a claim about real-world Spot availability or interruption frequency. All costs and timings come from one AWS account (`<AWS_ACCOUNT_ID>`) in `us-east-1`.

## The Question

Renting spare cloud servers (EC2 Spot) was 76.0 percent cheaper per hour than standard On-Demand servers during these runs (`$0.0025/hr` vs `$0.0104/hr`), with one catch: the provider can take the server back at any time after a two-minute warning, like renting a conference room on the condition that you vacate within two minutes if a full-price booking arrives. When a long batch job gets interrupted partway through, you pay for the work lost since the last saved checkpoint, the time spent saving checkpoints and renewing leases, and the time spent booting a replacement server. Which checkpoint strategy finishes the exact same work at the lowest net cost?

## Results at a Glance

| Strategy | Interruptions injected | End-to-end wall-clock (median, min to max) | Total instance-seconds (billed compute) | Wasted work | Total marginal cost (compute + S3 + DDB) vs On-Demand | Checksum matched (n of N) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| On-Demand baseline (`od-base-1..3`, REAL AWS) | 0 | 262.28 s (260.99 s to 266.65 s) | 263.31 s mean | 0 chunks | $0.000827 (baseline) | 3 of 3 |
| A: None (`stage6-A-none-163037`, REAL AWS) | 1 | 441.06 s (N=1) | 427.42 s | 62,876 chunks | $0.000406 (-50.9%) | 1 of 1 |
| B: Notice-only (`stage6-B-notice-only-164121`, REAL AWS) | 1 | 324.60 s (N=1) | 261.63 s | 0 chunks | $0.000261 (-68.4%) | 1 of 1 |
| C: Periodic 15k (`stage6-C-periodic-165042`, REAL AWS) | 1 | 284.22 s (N=1) | 270.58 s | 5,683 chunks | $0.000307 (-62.9%) | 1 of 1 |
| D: Periodic + notice (`stage6-D-periodic-plus-notice-165857`, REAL AWS) | 1 | 303.29 s (N=1) | 263.40 s | 0 chunks | $0.000306 (-63.0%) | 1 of 1 |

*Sample size and methodology note: N=3 for the On-Demand baseline (`100,000` chunks, `10,000` SHA-256 rounds per chunk); N=1 per strategy cell in the real AWS FIS matrix (`100,000` chunks) to stay inside the $15 monthly budget cap. Both On-Demand and Spot rows include DynamoDB lease write units (`$1.25 / 1,000,000` WRUs) so real runs and the simulator use the exact same cost basis. End-to-end wall-clock includes the replacement gap between Worker 1 exit and Worker 2 start (`13.64 s` from Stage 3/4 ASG reclaim in A and C; `62.97 s` in B and `39.89 s` in D due to OS self-shutdown via `shutdown -h now`). Because FIS was triggered relative to ASG launch rather than worker start, notice arrival elapsed times differed (`165.00 s` hard kill in A/C, `66.06 s` in B, `88.12 s` in D).*

## What I Found

- **Notice-only recovery (`Strategy B`) achieved 0 wasted chunks and the lowest total marginal cost (`$0.000261`, 68.4% below On-Demand) in `stage6-B-notice-only-164121`, at the trade-off of slower wall-clock recovery (`324.60 s` vs `284.22 s` for Strategy C):** flushing a `421 B` S3 checkpoint in `66.90 ms` and calling `shutdown -h now` avoided ~2 minutes of idle post-notice compute billing (`~$0.00008`), but OS self-shutdown delayed ASG replacement detection (`62.97 s` gap vs `13.64 s` on Spot reclaim) ([Strategy Comparison](docs/interruption-testing.md#stage-6-strategy-comparison-on-real-aws-real-aws)).
- **Running without fencing (`stage5-unfenced-before-155814`) caused silent split-brain corruption**, where a frozen worker resumed after `SIGCONT` and overwrote S3 with a stale `chunk=955` checkpoint 6.85 seconds after its replacement had already completed all `25,000` chunks ([Lease and Fencing](docs/interruption-testing.md#stage-5-lease-and-fencing-real-aws)).
- **EventBridge delivered the interruption warning to CloudWatch Logs `0.94 s` faster than local IMDSv2 polling (`+2.55 s` vs `+3.49 s` after emission in `stage4-fis-notice`)**, making EventBridge useful for control-plane pre-warming while IMDSv2 keeps worker shutdown self-contained ([Interruption Notice Handling](docs/interruption-testing.md#stage-4-interruption-notice-handling-mocked-interruption-and-real-aws)).
- **On `t3.micro` Spot (`$0.0025/hr`), one S3 PUT (`$0.000005`) costs the same as `7.2 seconds` of Spot compute (`5.8 s` at `$0.0031/hr`)**, so frequent periodic checkpoints erode Spot savings on cheap instances, turning net savings negative on our `263.31 s` job once total Spot compute plus S3 PUTs exceeds `$0.000761` (below `~2.3 s` checkpoint intervals at `$0.0025/hr`, or `< 1.7 s` from S3 PUTs alone) ([Simulator Validation and Sweep](docs/interruption-testing.md#stage-7-simulator-validation-and-sweep-simulated)).

## Architecture

```mermaid
flowchart LR
    FIS["AWS FIS experiment"] -->|"triggers interruption"| SPOT["EC2 Spot service"]
    SPOT -->|"warning event"| EB["EventBridge rule"] --> CW["CloudWatch Logs"]
    SPOT -->|"notice, 2 min"| IMDS["IMDSv2 instance-action"]
    subgraph ASG["Auto Scaling group, max 1, Spot"]
        W["Worker"]
    end
    W -->|"polls every 500 ms"| IMDS
    W <-->|"lease and fencing token"| DDB["DynamoDB leases"]
    W <-->|"checkpoint write and load"| S3["S3 checkpoints"]
```

```mermaid
sequenceDiagram
    participant FIS as AWS FIS
    participant EC2 as EC2 Spot service
    participant W1 as Worker 1
    participant DDB as DynamoDB lease
    participant S3 as S3 checkpoints
    participant ASG as Auto Scaling group
    participant W2 as Worker 2

    FIS->>EC2: Start interruption
    EC2-->>W1: Notice via IMDS, 2 min
    W1->>W1: Poller sees notice, stop compute
    W1->>DDB: Check lease and fencing token
    W1->>S3: Final checkpoint
    W1->>W1: Worker exits and shuts down OS
    EC2-->>ASG: Instance terminated
    ASG->>W2: Launch replacement
    W2->>DDB: Acquire lease, token +1
    W2->>S3: Load latest valid checkpoint
    W2->>S3: Finish remaining chunks
```

## How It Works

- **Workload and checksum (`internal/workload`):** The worker processes `N` fixed chunks (`100,000` in full runs), running `10,000` SHA-256 rounds per chunk folded into a running chain digest (`666214f8b947cdf1b52b1c3ce753bc1c561e8b7c6e69f6bdc03c3d33cd53e99a` at `100,000` chunks). Skipping, duplicating, or reordering any chunk alters the final hash.
- **Checkpoint format (`internal/checkpoint`):** Each checkpoint is an atomic single-object JSON PUT (`411 B` to `432 B` on EC2) to S3 containing `next_chunk`, `running_hash_hex`, `fencing_token`, and an embedded `state_sha256` digest, keeping the last 3 checkpoints. On startup, `LoadLatest` validates `state_sha256` and falls back to the prior object if the newest object is corrupt.
- **Lease and fencing (`internal/lease`):** Before starting or committing any checkpoint, the worker executes a conditional DynamoDB `UpdateItem` on `spot-evict-leases` (`15 s` TTL, `5 s` renewal) that increments a monotonic `fencing_token`. Every S3 checkpoint write checks ownership and embeds `fencing_token` so a paused zombie worker cannot overwrite newer progress.
- **Interruption handling (`internal/imds`):** A background goroutine polls IMDSv2 (`http://169.254.169.254/latest/meta-data/spot/instance-action`) every `500 ms` using a session token. On receiving a notice, it cancels the compute loop, flushes an emergency checkpoint to S3 (`60.31 ms` to `66.90 ms`), exits cleanly, and triggers `shutdown -h now` via the `userdata.sh.tftpl` EXIT trap.

## Real vs Simulated

| Headline Result | Source Label | Run ID(s) | Value |
| :--- | :---: | :--- | :--- |
| On-Demand baseline completion time (`100k` chunks) | REAL AWS | `od-base-1`, `od-base-2`, `od-base-3` | `262.28 s` median (`260.99 s` to `266.65 s`, N=3) |
| Replacement gap on Spot reclaim (no self-shutdown) | REAL AWS | `stage3-fis-periodic`, `stage4-fis-notice` | `13.64 s` (`stage3`) and `13.61 s` (`stage4`, N=2) |
| Replacement gap with OS self-shutdown (`shutdown -h now`) | REAL AWS | `stage6-B-notice-only-164121`, `stage6-D` | `62.97 s` (`B`) and `39.89 s` (`D`, N=2) |
| Emergency checkpoint flush inside 120s notice (`411-430 B`) | REAL AWS | `stage4-fis-notice-w1`, `stage6-B`, `stage6-D` | `60.31 ms`, `66.90 ms`, `65.90 ms` (`0` wasted chunks, N=3) |
| Split-brain write rejection after `SIGSTOP` | REAL AWS | `stage5-sigstop-midflight-201948` | Stale worker fenced out (`exit 3`, `0` S3 writes, N=1) |
| Strategy B total marginal cost vs On-Demand | REAL AWS | `stage6-B-notice-only-164121` | `$0.000261` vs `$0.000827` (`68.4%` lower, N=1) |
| Simulator validation error on compute-seconds (in-sample) | SIMULATED | `stage7-sim-validation` | `0.00%` baseline, `0.04%` to `0.70%` across A-D (`+/- 5.0%` gate) |
| Optimal periodic interval (0%, 50%, 95%, 100% notice capture) | SIMULATED | `stage7-sim-sweep-44x1000` | `10-60 s` wall-opt at 0% notice; `0 s` (notice-only) cost-opt (N=1,000/cell) |

## Cost

- **Gross usage cost before credits in AWS Cost Explorer (`2026-11-22` to `2026-11-29`, `RECORD_TYPE=Usage`):** `$0.3451 USD` across all services (`EC2 Compute $0.1814`, `VPC $0.0905`, `EC2-Other $0.0467`, `Cost Explorer API $0.0200`, `S3 $0.0062`, `DynamoDB $0.0003`).
- **Net billed cost after Free Tier and credits (`2026-11-22` to `2026-11-29`):** `-$0.00 USD` across all 12 active services (`scripts/cost_accounting.sh` and AWS Billing Cost Explorer).
- **Expected vs. billed AWS FIS test-harness cost:** At least 6 FIS interruption experiments were executed across Stages 3, 4, and 6 (`~$0.20` per 2-minute experiment = `~$1.20` expected gross FIS usage), which netted to `$0.00` under account promotional credits in Cost Explorer. FIS is a synthetic test-harness cost only and does not occur in normal Spot operation.
- **Pricing basis note:** Real AWS Stage 6 runs paid `$0.0025/hr` for `t3.micro` Spot in `us-east-1a` (`$0.0104/hr` On-Demand), whereas the simulator (`internal/sim/simulator.go`) prices Spot conservatively at `$0.0031/hr`.
- **Guardrails used:** AWS Budget (`spot-evict-monthly-cap` at `$15/month`), mandatory `project=spot-evict` Terraform default tags, ASG `max_size=1` restricted to `t3.micro`/`t3a.micro`, worker `maxAllowedChunks=100000`, FIS tag targeting with CloudWatch stop condition, `scripts/teardown.sh`, and `scripts/orphan-check.sh`.

![AWS Cost Explorer service breakdown for November 2026 showing all 12 services at $0.00 net cost](docs/assets/cost-explorer.png)
*Cost Explorer net cost breakdown covering `2026-11-22` to `2026-11-29` (`-$0.00` net after credits; `$0.3451` gross usage before credits).*

## Replay

![Timeline replay of real AWS Spot interruption run stage6-D-periodic-plus-notice-165857](docs/assets/stage6-D-replay.gif)
*Generated directly from the structured JSONL event log of real AWS run `stage6-D-periodic-plus-notice-165857` using `cmd/replay/main.go`.*

## Reproduce

1. **Prerequisites:** Non-production AWS account (`us-east-1`), EC2 Spot vCPU quota `>= 2` vCPUs, EC2 Spot service-linked role (`AWSServiceRoleForEC2Spot`), Go `1.22+`, and Terraform `1.6+`.
2. **Verify locally (`$0.00` AWS cost):**
   ```bash
   go vet ./... && go test -v ./...
   go run ./cmd/worker -run-id local-check -chunks 10000 -rounds 10000 -local-dir /tmp/spot-evict-local
   ```
3. **Provision base guardrails and run the 4-strategy Spot interruption matrix (`~$0.80` gross FIS across 4 runs + `<$0.002` EC2/S3/DDB):**
   ```bash
   terraform -chdir=terraform init
   terraform -chdir=terraform apply -var="alert_email=you@example.com"
   ./scripts/run_stage6_matrix.sh
   ```
4. **Generate offline HTML5 Canvas replay from event log (`$0.00`):**
   ```bash
   go run ./cmd/replay -in results/stage6-D-periodic-plus-notice-165857.jsonl -out results/stage6-D-replay.html
   ```
5. **Tear down active compute and verify zero orphans:**
   ```bash
   ./scripts/teardown.sh
   ./scripts/orphan-check.sh
   ```

## Repository Layout

```text
.
├── .github/workflows/ci.yml      # Runs go vet, unit tests, terraform fmt, and terraform validate
├── cmd/
│   ├── replay/main.go            # Builds standalone HTML5 Canvas timeline replay from JSONL logs
│   ├── sim/main.go               # Runs simulator validation gate and Monte Carlo parameter sweeps
│   └── worker/main.go            # Spot worker binary with checkpointing, IMDSv2, and lease fencing
├── docs/
│   ├── assets/                   # Cost Explorer breakdown screenshot and timeline replay GIF/MP4
│   ├── interruption-testing.md   # All measured interruption, fencing, simulation, and cost results
│   ├── tradeoffs.md              # Design decisions across storage, leases, notices, and simulation
│   └── verification.md           # Setup checks, baselines, CI verification, and teardown logs
├── internal/
│   ├── checkpoint/               # Atomic S3 JSON checkpoint writer, SHA-256 verifier, and fallback
│   ├── eventlog/                 # Structured JSONL event logger shared by replay and analysis
│   ├── imds/                     # IMDSv2 token client and 500 ms spot/instance-action poller
│   ├── lease/                    # DynamoDB conditional lease manager and fencing token verifier
│   ├── sim/                      # Calibrated discrete-event fleet simulator
│   └── workload/                 # Deterministic chained SHA-256 chunk processor
├── scripts/                      # Experiment runners, cost accounting, teardown, and orphan checks
└── terraform/                    # VPC, ASG mixed-instances Spot fleet, S3, DynamoDB, FIS, and Budget
```

## Limits

- **Injected interruptions only:** All interruptions were triggered by AWS FIS or a local HTTP mock; results do not measure natural AWS Spot reclamation rates.
- **Short job duration and single interruption schedule:** Real runs lasted `~4.4 minutes` (`100,000` chunks) with one injected interruption per run; multi-hour jobs with repeated Poisson interruptions are explored only via simulation (`SIMULATED`).
- **Simulator wall-clock scope:** The simulator models a fixed `13.64 s` Spot-reclaim restart gap (`RestartOverheadSec`); runs that trigger OS self-shutdown (`shutdown -h now`) experience longer ASG replacement gaps (`39.89 s` to `62.97 s`).
- **Single region and two micro instance types:** Tested only on `t3.micro` and `t3a.micro` in `us-east-1`; larger GPU or memory-optimized instances have different Spot-to-S3 cost ratios and boot times.
- **Single-worker fleet (`max_size=1`):** Tests sequential failover and split-brain fencing between a dying worker and its replacement, not multi-worker sharded scheduling.
- **Small sample size (`N=1` to `N=3`) and staggered notice arrival in Stage 6:** Kept small to respect the $15 budget cap; notice elapsed times differed across B (`66.06 s`) and D (`88.12 s`), so per-strategy comparison is illustrative rather than statistically powered.
- **Deterministic CPU-bound workload:** Assumes work can be partitioned into fixed chunks with compact (`< 1 KiB`) state; workloads with multi-gigabyte state cannot flush inside a 2-minute warning over standard links.

## Docs Index

- [docs/tradeoffs.md](docs/tradeoffs.md): Design trade-offs for checkpoint storage, DynamoDB lease fencing, IMDSv2 vs EventBridge, instance sizing, and simulator assumptions.
- [docs/interruption-testing.md](docs/interruption-testing.md): Measured results for fault injection, split-brain fencing, strategy comparison, simulator validation, and cost accounting.
- [docs/verification.md](docs/verification.md): Account guardrails, local determinism checks, On-Demand baselines, CI checks, and teardown/orphan verification logs.

## References

- [Amazon EC2 Spot Instance Interruption Notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html)
- [EC2 Instance Metadata Service (IMDSv2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [AWS Fault Injection Service Spot Interruption Action (`aws:ec2:send-spot-instance-interruptions`)](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html#send-spot-instance-interruptions)
- [Amazon S3 Strong Read-After-Write Consistency](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)
- [Amazon DynamoDB Conditional Writes (`UpdateItem`)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html#WorkingWithItems.ConditionalUpdate)
