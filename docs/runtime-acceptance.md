# AST-102 runtime acceptance contract

Status: proposed; no provisioning, release or runtime validation performed by this document.

## Infrastructure

| Item | Candidate specification | Required verification |
|---|---|---|
| Operating system | Ubuntu Server 24.04 LTS clean disposable VM | Exact image identifier, update level, user permissions |
| Asterisk | 22.12.0 LTS candidate; 24 LTS compatibility matrix | Current advisory review, signed/provenance-verified source and SHA-256, build log and version |
| Compute | 4 vCPU, 4–8 GiB RAM, 25 GiB disk | Measure build duration and CPU/RAM across two clean runs |
| Clients | Three synthetic softphone profiles; G.711 mu-law | Confirm independent accounts, no external provisioning, bidirectional media |
| Network | Dedicated private IPv4 sandbox per learner | No public IP, Internet or trunk at runtime; verify cross-learner denial and IPv6 enforcement |
| Network policy | UDP 5060, 10000–10100 restricted to assigned lab clients; corresponding client media and return flow; controlled management path | Verify listener state, firewall and deny tests; no unauthorised interfaces |
| Identity | Non-root Asterisk, distinct random per-run endpoint credentials | No default/shared secrets; private generated files; no credentials in evidence |
| Management | HTTP, AMI and ARI disabled | Check configuration and observed listeners |
| Reset | Destroy/revert VM and clients; discard secrets and synthetic state | Verify no process or persistent account remains |

Build inputs may be acquired only in a controlled preparation phase. Pin exact artifact and authenticated manifest; stage OS packages and bundled pjproject dependencies. Do not start Asterisk until egress is removed. No automatic service enablement or host networking. If source build cannot complete, stop and remediate; prebuilt instructor image is not proof of learner installation.

## Acceptance tests (all pending live execution)

1. Verify artifact, version, module and non-root process; inspect listener list.
2. Prove no public ingress, cross-learner reachability or runtime Internet egress using only authorised synthetic checks.
3. Generate unique credentials and internal PJSIP configuration using the canonical AST-102 generator; verify no credentials enter version control.
4. Register 1000/1001/1002; call all three directed pairs; verify two-way audio and channel cleanup.
5. Reject unknown and unsupported-length numbers, reject wrong credentials, handle unreachable destination and no-answer; verify contact restoration.
6. Inject an instructor fault and perform targeted recovery and regression.
7. Tear down and repeat on a second fresh VM; separately test approved 24 LTS candidate, documenting changes if any.
8. Review private evidence workflow, learner timing, accessibility and instructor scoring; approve before any production publication.

## Responsibility and release

The Academy lab guide is the source of truth for setup and scoring. Runtime owners provide evidence; instructional owners approve objectives and rubric; platform owners review the Academy navigation/theme and routes. Static validation is not a live test. Keep AST-102 draft until all required evidence and approvals exist. No provider selection, cloud resource creation or production publication is authorised here.
