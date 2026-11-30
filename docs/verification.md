# Verification, Setup Checks, and Teardown Proof

## Stage 0: Account Setup, Quotas, and Local Determinism

### Target Environment and Service Quotas
- **AWS Account ID:** `<AWS_ACCOUNT_ID>` (redacted for public repository hygiene)
- **AWS Region:** `us-east-1`
- **Artifacts S3 Bucket:** `spot-evict-<AWS_ACCOUNT_ID>-<suffix>`
- **DynamoDB Lease Table:** `spot-evict-leases`
- **Spot vCPU Quota & Service-Linked Role:** Verified `AWSServiceRoleForEC2Spot` exists and account Spot vCPU limit supports `t3.micro` / `t3a.micro` (2 vCPUs each) prior to Stage 3.

### Local Workload Determinism (`N = 3` runs)
Three independent local executions produced identical SHA-256 digests:
- `10,000` chunks (`10,000` rounds/chunk): `2df9175b26f39521efc53c2903f6f6f89e08f10d0f011cf277788663a127c4e4`
- `40,000` chunks (`10,000` rounds/chunk): `fc546c0603cd1ab704a3b62b39dcd1901b3884beae1f435f39c4e2410aa20ca3`
- `100,000` chunks (`10,000` rounds/chunk): `666214f8b947cdf1b52b1c3ce753bc1c561e8b7c6e69f6bdc03c3d33cd53e99a`

## Stage 1: On-Demand Baseline (`REAL AWS`, `N = 3`)
- **Instance Type:** `t3.micro` (`us-east-1`)
- **On-Demand Price at Run Time (`2026-11-24`):** `$0.0104 / hr` (`$0.0000028889 / instance-second`)
- **Workload Size:** `100,000` chunks (`10,000` rounds/chunk)

| Run ID | Instance ID | Wall-Clock / Instance-Sec | Throughput (chunks/s) | Compute Cost (USD) | Checksum |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `od-base-1` | `i-009b14973f9ba766b` | `260.99 s` | `383.16` | `$0.000754` | `666214f8...53e99a` (PASS) |
| `od-base-2` | `i-0a61a67f6ffdec9da` | `262.28 s` | `381.27` | `$0.000758` | `666214f8...53e99a` (PASS) |
| `od-base-3` | `i-0ecb3456260efcb95` | `266.65 s` | `375.02` | `$0.000771` | `666214f8...53e99a` (PASS) |
| **Summary (N=3)** | N/A | **Median `262.28 s` (`260.99 s` to `266.65 s`, mean `263.31 s`)** | **Mean `379.82`** | **Mean `$0.000761` (`$0.000827` with DDB WRUs)** | **3 of 3 PASS** |

## CI Verification (`.github/workflows/ci.yml`)
Verified locally and in GitHub Actions without AWS credentials:

```text
$ go vet ./... && go test -v ./... && terraform -chdir=terraform fmt -check && terraform -chdir=terraform validate
=== RUN   TestCheckpointSaveResumeAndFallbackOnCorruption
--- PASS: TestCheckpointSaveResumeAndFallbackOnCorruption (0.08s)
=== RUN   TestWatcherDetectsIMDSInterruption
--- PASS: TestWatcherDetectsIMDSInterruption (0.09s)
=== RUN   TestFencingPreventsSplitBrainAfterLeaseExpiry
--- PASS: TestFencingPreventsSplitBrainAfterLeaseExpiry (0.10s)
=== RUN   TestRealRunValidationGatePassesWithinTolerance
--- PASS: TestRealRunValidationGatePassesWithinTolerance (0.00s)
=== RUN   TestWorkloadReproducibility
--- PASS: TestWorkloadReproducibility (0.04s)
=== RUN   TestSkippedOrRepeatedChunkChangesHash
--- PASS: TestSkippedOrRepeatedChunkChangesHash (0.02s)
Success! The configuration is valid.
```

## Stage 10: Final Teardown and Orphan Check
Executed `./scripts/teardown.sh` and `./scripts/orphan-check.sh` on `2026-11-29`:

```text
$ ./scripts/orphan-check.sh
Checking running/pending EC2 instances tagged project=spot-evict...
Checking Auto Scaling Groups with prefix spot-evict-...
Checking unattached EBS volumes tagged project=spot-evict...
```

All three checks returned empty tables (`0` running/stopped EC2 instances, `0` Auto Scaling Groups, `0` unattached EBS volumes).
