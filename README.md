# spot-evict

A checkpointable Go worker fleet on AWS EC2 Spot that survives instance interruptions and measures how much of the Spot discount remains after rework, checkpoint overhead, and replacement time.

> **Disclaimer:** This is a personal learning project. All interruptions in this repository were injected manually (via AWS Fault Injection Service or a local metadata mock), not natural AWS capacity reclaims. Nothing here is a claim about real-world Spot availability or interruption frequency. All costs and timings come from one AWS account (`529088258981`) in `us-east-1`.

## The Question

Renting spare cloud servers (EC2 Spot) is roughly 70 to 76 percent cheaper per hour than standard On-Demand servers, with one catch: the provider can take the server back at any time after a two-minute warning, like renting a conference room on the condition that you vacate within two minutes if a full-price booking arrives. When a long batch job gets interrupted partway through, you pay for the work lost since the last saved checkpoint, the time spent saving checkpoints, and the time spent booting a replacement server. Which checkpoint strategy finishes the exact same work at the lowest net cost?

## Results at a Glance

| Strategy | Interruptions injected | Completion time (median, min to max) | Wasted work | Net cost vs On-Demand baseline | Checksum matched (n of N) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| On-Demand baseline (`od-base-1..3`, REAL AWS) | 0 | 262.28 s (260.99 s to 266.65 s) | 0 chunks | $0.000761 (baseline) | 3 of 3 |
| A: None (`stage6-A-none-163037`, REAL AWS) | 1 | 427.42 s (N=1) | 62,876 chunks | $0.000297 (-61.0% compute) | 1 of 1 |
| B: Notice-only (`stage6-B-notice-only-164121`, REAL AWS) | 1 | 261.68 s (N=1) | 0 chunks | $0.000192 (-74.8% compute+API) | 1 of 1 |
| C: Periodic 15k (`stage6-C-periodic-165042`, REAL AWS) | 1 | 270.58 s (N=1) | 5,683 chunks | $0.000208 (-72.7% compute+API) | 1 of 1 |
| D: Periodic + notice (`stage6-D-periodic-plus-notice-165857`, REAL AWS) | 1 | 263.46 s (N=1) | 0 chunks | $0.000228 (-70.0% compute+API) | 1 of 1 |

*Sample size: N=3 for the On-Demand baseline (`100,000` chunks, `10,000` SHA-256 rounds per chunk); N=1 per strategy cell in the real AWS FIS matrix (`100,000` chunks) to stay inside the $15 monthly budget cap.*

## What I Found

- **Notice-only recovery (`Strategy B`) achieved 0 wasted chunks and a 74.8% net compute-plus-API cost reduction (`$0.000192` vs `$0.000761` On-Demand) in `stage6-B-notice-only-164121`**, because a `430 B` S3 checkpoint flushes in `66.9 ms` inside the 120-second warning window ([Strategy Comparison](docs/interruption-testing.md#stage-6-strategy-comparison-on-real-aws-real-aws)).
- **Running without fencing (`stage5-unfenced-before-155814`) caused silent split-brain corruption**, where a frozen worker resumed after `SIGCONT` and overwrote S3 with a stale `chunk=955` checkpoint 6.85 seconds after its replacement had already completed all `25,000` chunks ([Lease and Fencing](docs/interruption-testing.md#stage-5-lease-and-fencing-real-aws)).
- **EventBridge delivered the interruption warning to CloudWatch Logs `0.94 s` faster than local IMDSv2 polling (`+2.55 s` vs `+3.49 s` after emission in `stage4-fis-notice`)**, making EventBridge useful for control-plane pre-warming while IMDSv2 keeps worker shutdown self-contained ([Interruption Notice Handling](docs/interruption-testing.md#stage-4-interruption-notice-handling-mocked-interruption-and-real-aws)).
- **On `t3.micro` Spot (`$0.0025/hr`), one S3 PUT (`$0.000005`) costs the same as `5.8 seconds` of compute**, so checkpointing every 10 seconds erodes net savings from `56.1%` down to `36.4%` in simulation (`stage7-sim-sweep-132x50`) and can turn savings negative if checkpoint frequency exceeds 1 PUT per 5.8 seconds ([Simulator Validation and Sweep](docs/interruption-testing.md#stage-7-simulator-validation-and-sweep-simulated)).

## Architecture

```mermaid
flowchart LR
    FIS["AWS FIS\n(Injected Interruption)"] -->|2-min warning| EC2["ASG Spot Worker\n(t3.micro / t3a.micro)"]
    EC2 -->|500 ms poll| IMDS["IMDSv2\nspot/instance-action"]
    FIS -->|Event| EB["EventBridge Rule"] --> CW["CloudWatch Logs"]
    EC2 <-->|Conditional Lease +\nFencing Token| DDB["DynamoDB\nspot-evict-leases"]
    EC2 <-->|Atomic PUT +\nSHA-256 Checksum| S3["Amazon S3\nCheckpoints & Logs"]
```

```mermaid
sequenceDiagram
    participant FIS as AWS FIS
    participant W1 as Spot Worker 1
    participant DDB as DynamoDB Lease
    participant S3 as S3 Checkpoints
    participant ASG as Auto Scaling Group
    participant W2 as Spot Worker 2

    FIS->>W1: Send Spot interruption notice (T-120s)
    W1->>W1: IMDSv2 poller detects instance-action
    W1->>DDB: Verify fencing_token=1 ownership
    W1->>S3: Write emergency checkpoint (chunk 33,640)
    W1->>W1: Clean exit before termination
    ASG->>W2: Launch replacement Spot instance (~13.6s)
    W2->>DDB: Acquire lease (fencing_token=2)
    W2->>S3: Load & verify latest checkpoint (chunk 33,640)
    W2->>S3: Complete remaining chunks to 100,000
```

## How It Works

- **Workload and checksum (`internal/workload`):** The worker processes `N` fixed chunks (`100,000` in full runs), running `10,000` SHA-256 rounds per chunk folded into a running chain digest (`666214f8b947cdf1b52b1c3ce753bc1c561e8b7c6e69f6bdc03c3d33cd53e99a` at `100,000` chunks). Skipping, duplicating, or reordering any chunk alters the final hash.
- **Checkpoint format (`internal/checkpoint`):** Each checkpoint is an atomic single-object JSON PUT (`~430 B`) to S3 containing `next_chunk`, `running_hash_hex`, `fencing_token`, and an embedded `state_sha256` digest, keeping the last 3 checkpoints. On startup, `LoadLatest` validates `state_sha256` and falls back to the prior object if the newest object is corrupt.
- **Lease and fencing (`internal/lease`):** Before starting or committing any checkpoint, the worker executes a conditional DynamoDB `UpdateItem` on `spot-evict-leases` (`15 s` TTL, `5 s` renewal) that increments a monotonic `fencing_token`. Every S3 checkpoint write checks ownership and embeds `fencing_token` so a paused zombie worker cannot overwrite newer progress.
- **Interruption handling (`internal/imds`):** A background goroutine polls IMDSv2 (`http://169.254.169.254/latest/meta-data/spot/instance-action`) every `500 ms` using a session token. On receiving a notice, it cancels the compute loop, flushes an emergency checkpoint to S3 (`~60-67 ms`), and exits cleanly.

## Real vs Simulated

| Headline Result | Source Label | Run ID(s) | Value |
| :--- | :---: | :--- | :--- |
| On-Demand baseline completion time (`100k` chunks) | REAL AWS | `od-base-1`, `od-base-2`, `od-base-3` | `262.28 s` median (`260.99 s` to `266.65 s`, N=3) |
| Interruption-to-replacement resume time | REAL AWS | `stage3-fis-periodic`, `stage4-fis-notice` | `13.64 s` (`6.00 s` launch, `6.28 s` boot, `1.36 s` user-data, `0.007 s` load) |
| Emergency checkpoint flush inside 120s notice | REAL AWS | `stage4-fis-notice-w1`, `stage6-B-notice-only-164121` | `60.31 ms` to `66.90 ms` (`0` wasted chunks) |
| Split-brain write rejection after `SIGSTOP` | REAL AWS | `stage5-sigstop-midflight-201948` | Stale worker fenced out (`exit 3`, `0` S3 writes) |
| Strategy B net compute+API cost vs On-Demand | REAL AWS | `stage6-B-notice-only-164121` | `$0.000192` vs `$0.000761` (`74.8%` lower) |
| Simulator validation error vs real AWS runs | SIMULATED | `stage7-sim-validation` | `< 0.7%` across all 5 real configurations (`+/- 5.0%` gate) |
| Optimal periodic cadence under 95% notice capture | SIMULATED | `stage7-sim-sweep-132x50` | `300 s` to `600 s` (`55.6%` to `56.1%` net savings on 2h job, N=50/cell) |

## Cost

- **Total billed cost in AWS Cost Explorer (`2026-11-22` to `2026-11-28`):** `-$0.00 USD` (`scripts/cost_accounting.sh` and AWS Billing Cost Explorer). AWS Free Tier absorbed the `t3.micro` compute hours, S3 requests, and DynamoDB on-demand writes, while AWS FIS experiments (`$0.10` per action-minute) dominated marginal test-harness cost (`~$0.20` per 2-minute interruption experiment).
- **Computed marginal resource cost across all real EC2 runs (`Stage 1` through `Stage 6`):** `< $0.01 USD` total compute, S3, and DynamoDB (`t3.micro` Spot paid `$0.0025/hr` in `us-east-1a` vs `$0.0104/hr` On-Demand).
- **Guardrails used:** AWS Budget (`spot-evict-monthly-cap` at `$15/month`), mandatory `project=spot-evict` Terraform default tags, ASG `max_size=1` restricted to `t3.micro`/`t3a.micro`, worker `maxAllowedChunks=100000`, FIS tag targeting with CloudWatch stop condition, `scripts/teardown.sh`, and `scripts/orphan-check.sh`.

![AWS Cost Explorer daily spend and usage view for account 529088258981 from 2026-11-22 to 2026-11-28](docs/assets/cost-explorer.png)
*Cost Explorer overview covering `2026-11-22` to `2026-11-28` across 9 active services (total billed cost `-$0.00`).*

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
3. **Provision base guardrails and run one Spot interruption test (`~$0.20` FIS + `<$0.001` EC2/S3/DDB):**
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
│   ├── assets/                   # Cost Explorer screenshot and timeline replay clip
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
- **Single region and two micro instance types:** Tested only on `t3.micro` and `t3a.micro` in `us-east-1`; larger GPU or memory-optimized instances have different Spot-to-S3 cost ratios and boot times.
- **Single-worker fleet (`max_size=1`):** Tests sequential failover and split-brain fencing between a dying worker and its replacement, not multi-worker sharded scheduling.
- **Small sample size (`N=1` to `N=3`) on real AWS runs:** Kept small to respect the $15 budget cap; tail latency variance across hundreds of real evictions is explored only via simulation (`SIMULATED`).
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
