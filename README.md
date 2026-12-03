# Bincom Dev Center — Tasks Worked On

This repository documents selected cybersecurity and DevSecOps tasks I worked on during my time with **Bincom Dev Center**.

The projects below demonstrate my practical experience in application security, secure CI/CD, security automation, software supply-chain security, container security, policy-as-code, vulnerability management, and cloud security.

---

# PHASE 3: ADVERSARY-INFORMED DETECTION REMEDIATION AND REAL-CLOUD READINESS

**Zero-Trust Cloud Control-Plane Defense — MITRE ATT&CK Detection Coverage, Automated Response Safety & Cloud Security Validation**

Extended the Cloud Control Plane Defense platform with adversary-informed detection remediation, stronger responder-safety controls, expanded regression coverage, and a documented path toward real-AWS validation. Phase 3 focused on closing eight identified MITRE ATT&CK for Cloud detection gaps, validating detection behaviour through replayable CloudTrail-shaped events, preventing unsafe automated containment, and integrating the completed implementation into the repository's `main` branch.

The work addressed control-plane threats involving privileged cloud access, unexpected role assumptions, firewall modifications, instance termination, unauthorized IAM identity creation, SSH public-key delivery, password spraying, and credential exposure through S3 object retrieval. Implementation and testing were performed in the existing LocalStack-based environment. No live AWS attack or containment exercise was performed.

### Key Activities

- **Completed an adversary-emulation coverage matrix** mapping 12 documented scenarios to MITRE ATT&CK for Cloud across IAM privilege escalation, defence evasion, credential access, and persistence. The matrix uses 18 replayable CloudTrail-shaped event records and documents expected detection outcomes and response behaviour.
- **Remediated T1548.005 – Temporary Elevated Cloud Access**, adding detection for the project's privileged AssumeRole-chain pattern and generating HIGH `privileged_role_chain` alerts. This uses a project-specific role-path heuristic; it does not evaluate effective IAM permissions or establish comprehensive privilege-escalation coverage.
- **Implemented T1078.004 – Cloud Account Access detection**, adding configurable expected role-caller relationships. Unexpected role assumptions generate HIGH alerts while preserving originating-user attribution across role sessions. Ambiguous attribution fails closed.
- **Strengthened T1686.001 – Cloud Firewall Modification detection**, covering supported EC2 security-group ingress, egress, and rule-modification events. Unrestricted public ingress through `AuthorizeSecurityGroupIngress` and `ModifySecurityGroupRules` is classified HIGH; unrestricted egress and other supported modifications remain MEDIUM. Focused firewall tests passed.
- **Implemented T1578.003 – Cloud Instance Termination detection**, adding coverage for EC2 instance termination activity and its corresponding alert behaviour.
- **Implemented T1136.003 – IAM User Creation detection**, identifying IAM `CreateUser` attempts and successful operations. Successful alerts record the created user's identity details where valid response data is available.
- **Implemented T1098.004 – SSH Public-Key Delivery detection**, detecting EC2 Instance Connect `SendSSHPublicKey` attempts and outcomes. Alerts record the validated instance ID and OS username without exposing submitted public-key material. This detects public-key delivery events; it does not independently prove persistent modification of an instance's `authorized_keys` file.
- **Implemented T1110.003 – Password Spraying detection**, correlating failed AWS ConsoleLogin events involving at least three distinct valid usernames from the same valid source IP and AWS account within the configurable detection window. Successful logins, repeated or masked usernames, and invalid or missing source IPs are excluded. Alerts avoid exposing attempted usernames and passwords.
- **Implemented T1552.001 – Credentials in Files detection**, identifying successful S3 `GetObject` activity involving credential-oriented filenames, including environment files, credential formats, private-key names, secrets files, and kubeconfig files. Alert metadata records the credential category and SHA-256 fingerprint rather than raw credential material. A filename match does not prove that an object contains valid credentials.
- **Established explicit automated-containment boundaries** for SSH public-key delivery, password spraying, and credential-oriented S3 object retrieval. These detections remain supported, but are marked containment-ineligible. The watcher and SOAR responder reject automated containment requests for these alert types.
- **Preserved responder safety controls**, including protected-principal restrictions, dry-run defaults, and safeguards against unsupported containment actions. Detection and containment eligibility are treated as separate decisions.
- **Expanded regression coverage** for the eight remediation areas, including event classification, successful and attempted API outcomes, attribution, alert metadata, severity handling, and containment restrictions.
- **Validated detection coverage against the documented adversary matrix.** Following the remediation work, all 12 documented scenarios are classified as detected within their defined test scope. This classification does not imply universal detection of every behaviour associated with the corresponding ATT&CK techniques.
- **Retained historical detection-quality measurements with appropriate qualifications.** The original D2 experiment remains a fixture-based measurement and was not recalculated across all eight subsequent remediation detections. It is not presented as aggregate production detection accuracy.
- **Completed the final full regression on the original Phase 3 worktree:** 383 tests passed in 75.58 seconds. Following integration, 376 tests passed in the isolated merged worktree; the remaining seven Terraform-state-dependent drift-reconciler tests passed separately in the original Phase 3 worktree. Together, the results provide passing evidence for all 383 tests across the two worktrees, not one uninterrupted 383-test run in the integrated worktree.
- **Updated the repository README and Phase 3 technical report** with the completed remediation details, detection coverage, test evidence, containment boundaries, implementation qualifications, and real-cloud validation limitations.
- **Integrated the Phase 3 implementation into the GitHub `main` branch.** The implementation commit is `9969fb6f439b32233bc09291d3c287dc9c4a11ec`; merge commit `44f1faf` successfully integrated the changes into `main` and was pushed to GitHub.
- **Documented the real-AWS validation requirements**, including native CloudTrail delivery, StopLogging caller attribution, STS role-session revocation, actual IAM authorization behaviour, and native AWS service-delivery semantics. These remain outside the demonstrated LocalStack validation scope.
- **Maintained the zero-cost boundary:** no paid AWS services were provisioned, and no live AWS attack or containment test was conducted. LocalStack and synthetic-event results do not establish production AWS readiness.

### Tools & Technologies

`Python` `boto3` `pytest` `Terraform` `LocalStack` `Docker` `AWS EC2` `Ubuntu Linux` `AWS IAM` `AWS STS` `CloudTrail` `EventBridge` `SQS` `EC2` `S3` `MITRE ATT&CK for Cloud` `Adversary Emulation` `CloudTrail Event Replay` `IAM Privilege-Escalation Detection` `AssumeRole Attribution` `Cloud Firewall Monitoring` `Instance Termination Detection` `IAM User Creation Detection` `Password Spraying Detection` `Credential Exposure Detection` `SOAR` `Automated Containment Safety` `Session-Aware Response` `Regression Testing` `Security Event Analysis` `Git` `GitHub` `Technical Documentation`

 [View PHASE 3:ADVERSARY-INFORMED DETECTION REMEDIATION AND REAL-CLOUD READINESS](https://docs.google.com/document/d/1ZItjaZMiGjWYRrm22T6uzgBH1857tuZm/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---
PHASE 2: HARDEN, PROVE AND EXTEND (ZERO COST)

**Zero-Trust Cloud Control-Plane Defense — Automated IAM Privilege-Escalation Detection, Session Revocation & Self-Healing Drift Remediation**

Hardened, extended, and validated an automated cloud control-plane defense platform in an emulated AWS environment using LocalStack on an EC2 host, with open-source tooling, a free LocalStack trial entitlement (no payment method on file), and no paid cloud services. Phase 2 focused on closing security and reliability gaps, proving detection and containment behaviour through adversarial testing, improving native-event response latency, expanding live drift detection, strengthening baseline integrity, and producing reproducible technical evidence. The work addressed the risk that an attacker with an over-privileged IAM identity could escalate privileges, evade monitoring, harvest secrets, exploit existing role sessions, or introduce persistent configuration changes outside the approved Terraform workflow.

### Key Activities

- **Hardened the stateful CloudTrail and EventBridge detection pipeline**, improving event validation, attribution, replay resistance, de-duplication, and persistent event handling. Extended regression coverage for malformed events, replay after cache eviction and restart, repeated event IDs, and other adversarial input conditions.
- **Expanded IAM privilege-escalation and kill-chain coverage**, adding or strengthening detection and tests for cross-user access-key creation, inline IAM policy changes, role trust-policy modifications, CloudTrail configuration changes, secret-access bursts, and multi-hop AssumeRole attribution.
- **Improved false-positive resistance** by testing benign event sequences alongside malicious activity, including legitimate secret access patterns and other expected administrative behaviour. Added regression tests to protect against previously identified detection defects.
- **Executed a detector and responder bypass-testing campaign** covering event identity and timestamp manipulation, role-chain attribution, replay attempts, break-glass protection boundaries, and alert-processing behaviour. Fixed identified defects and retained regression coverage for failing cases.
- **Strengthened fail-closed SOAR containment**, preserving dry-run as the default and requiring explicit execution before enforcement. The responder independently verifies quarantine controls before reporting `QUARANTINE_VERIFIED`, including DenyAll policy attachment, session-revocation policy attachment, and access-key deactivation where applicable.
- **Improved session-revocation visibility and operator safety** by supporting role-chain session-policy targeting and making the intended containment scope inspectable before execution. LocalStack policy read-back is treated as evidence of policy attachment, not proof that already-issued AWS STS sessions have been invalidated.
- **Implemented and demonstrated a guarded rollback workflow** through a disposable IAM principal. The live LocalStack demonstration completed 25 checks with zero failures: quarantine was applied, the rollback dry-run showed the intended scope, execution restored the original policy and access-key state, the operator and reason were recorded, duplicate rollback was rejected, and cleanup was verified.
- **Investigated IAM responder latency** by instrumenting responder-side boto3 operations and examining the effects of IAM calls, LocalStack persistence, and host/container resource conditions. A bare boto3 test run outside the responder showed an explicit IAM deny taking 5.04 to 5.08 s to take effect in 5 of 5 trials, matching the responder-side measurement, so the roughly 5 s authorization-denial delay is attributed to LocalStack's IAM enforcement rather than the responder. Rare slow API calls (4 of 242) were retained as an observed limitation with no cause claimed.
- **Improved and re-benchmarked the native event-time response path.** The latest boundary-aligned benchmark achieved 10 of 10 verified quarantines under one second, with event-to-verified latency of a median 0.439 seconds, P90 0.455 seconds, and maximum 0.505 seconds. Earlier unaligned batches, retained in the evidence, measured about 0.92 to 1.02 seconds median. Authentication-denial timing was measured separately and was not presented as event-to-verified latency.
- **Kept synthetic SOAR-only and native pipeline benchmarks separate.** The SOAR-only ten-run benchmark achieved 10 of 10 verified executions, with a mean responder execution time of 0.692625 seconds and a maximum of 0.775812 seconds. These measurements were not conflated with native event-time measurements.
- **Extended the drift reconciler beyond its earlier resource coverage**, adding IAM user and access-key inventory, KMS key policy, CloudTrail configuration, and S3 bucket policy and encryption checks. Used real LocalStack API mutations to demonstrate detection of unauthorized changes, followed by restoration and verification against the approved baseline.
- **Demonstrated live drift detection for IAM users and access keys**, creating disposable test identities and credentials, detecting the resulting inventory drift with the production collector and comparison logic, and removing only the temporary resources after verification.
- **Demonstrated live S3 and KMS drift detection**, including bucket-policy changes, encryption configuration changes, and a KMS key-policy mutation. Restored the original configurations and verified that the monitored state returned to the approved baseline.
- **Demonstrated live CloudTrail configuration drift detection** by changing log-file validation on the test trail, detecting the resulting configuration drift, and restoring the original setting. The finding identifies CloudTrail configuration drift; it does not claim that every possible trail-target mutation was independently demonstrated.
- **Strengthened drift-baseline integrity with detached Ed25519 signatures**, moving signing to an approved Windows workstation holding the private key while the EC2 host retains the trusted public key and verification process. Verified the signature across machines and demonstrated that a modified baseline fails signature verification.
- **Expanded Terraform policy-as-code validation** with Conftest and OPA/Rego. The latest policy suite reported 31 tests passed, with zero warnings, failures, exceptions, or skipped tests. A deny-rule mutation campaign reported 14 of 14 mutants killed and zero survivors; the report qualifies this as an observed campaign result because the harness treats any nonzero Conftest exit as a killed mutant.
- **Updated the repository documentation and reproduction guidance**, including the README and Revision 3 technical report, with current test totals, benchmark definitions, evidence locations, security limitations, and validation commands.
- **Executed the full automated regression suite:** 240 tests passed in 59.88 seconds. Focused suites also covered detection and bypass behaviour, replay handling, IAM and KMS drift, and live collector behaviour. Focused test totals are overlapping subsets and are not added to the full-suite total.
- **Preserved machine-readable benchmark results, rollback evidence, mutation-test output, regression tests, and screenshots** for the final submission. The report distinguishes demonstrated LocalStack behaviour from capabilities that still require validation against real AWS.
- **Published the Phase 2 repository updates to GitHub** on the `main` branch. The Phase 2 completion commit is `d75b9e89e594f6957831904f6f361d1bed8ba0ec`; the final code commit is `8091467` (`Complete Phase 2 security hardening and evidence`), followed by evidence-only commit `d69f0dd`, which adds the bare boto3 deny-timing test, an archived copy of the enforcement outputs, and the README Pro-entitlement statement.

### Tools & Technologies

`Python` `boto3` `pytest` `Terraform` `LocalStack` `Docker` `AWS EC2` `Ubuntu Linux` `AWS IAM` `AWS STS` `CloudTrail` `EventBridge` `SQS` `KMS` `S3` `Secrets Manager` `OPA` `Rego` `Conftest` `Policy as Code` `GitHub Actions` `SOAR` `Automated Quarantine` `Session Revocation` `IAM Privilege-Escalation Detection` `AssumeRole Attribution` `Replay Protection` `Configuration Drift Detection` `Live API Mutation Testing` `Self-Healing Remediation` `Rollback Validation` `Ed25519` `Detached Digital Signatures` `Forensic Evidence` `Latency Benchmarking` `Regression Testing` `Git` `GitHub`

 [View PHASE 2: HARDEN, PROVE AND EXTEND](https://docs.google.com/document/d/1MXxqU9YmbwRrPdgAgelt-jcqB9wmgeMq/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)
 
---

# Zero-Trust Cloud Control-Plane Defense — Automated IAM Privilege-Escalation Detection, Session Revocation & Self-Healing Drift Remediation

Designed, implemented, and tested a control-plane defense for an emulated AWS environment (LocalStack on an EC2 host) within the Enterprise DevSecOps Pipeline: a policy-as-code gate in front of Terraform, a stateful CloudTrail and EventBridge detector with AssumeRole attribution, a fail-closed IAM quarantine responder, and a drift reconciler that snapshots and rolls back out-of-band changes. The work addressed the risk that an attacker with an over-privileged IAM identity can escalate, disable logging, harvest secrets, or persist through console changes without touching a workload.

### Key Activities

- Provisioned a multi-tier cloud with Terraform: VPC with subnets and a security group, a customer-managed KMS key with rotation, SSE-KMS audit and forensics buckets, a Secrets Manager secret, Developer, CI/CD and Production IAM roles, CloudTrail, an EventBridge security rule, and an SQS queue with a dead-letter queue; the final plan reported no changes.
- Enforced a pre-deployment OPA/Rego policy gate with conftest that accepted the compliant fixture (9 of 9), rejected all eight adversarial violations, and passed the real Terraform plan.
- Developed a stateful detector over CloudTrail and EventBridge events with event and timestamp validation, de-duplication, atomic state persistence, and AssumeRole chain tracking (Developer → CI/CD → Production) that attributes assumed-role actions to the originating IAM user.
- Implemented detection rules for IAM privilege escalation, defense evasion (KMS key-rotation disablement, S3 bucket-policy deletion, CloudTrail StopLogging), and secret-harvesting bursts (three distinct secrets within 30 seconds).
- Built a fail-closed SOAR responder that is dry-run by default and requires an explicit `--execute` flag. It validates every alert before any change, protects break-glass principals, refuses root, and on HIGH or CRITICAL alerts attaches an explicit DenyAll policy, applies an `aws:TokenIssueTime` revocation policy, and deactivates access keys, with each control independently read back before reporting `QUARANTINE_VERIFIED`.
- Extended the responder to apply the session-revocation policy to every role in the attacker’s observed AssumeRole chain, after Scenario 1 showed that an already-issued role session survives user quarantine, and verified the attached policies on both chain roles.
- Executed Scenario 1 (multi-hop privilege escalation): a disposable user assumed the Developer and CI/CD roles and attached AdministratorAccess; the alert was attributed to the originating user and quarantine verified 3 of 3 controls.
- Executed Scenario 2 (defense evasion) against native CloudTrail events, with CRITICAL alerts, verified quarantine and restoration of the KMS rotation setting and the S3 bucket policy. LocalStack emits no native StopLogging event, so a state-polling monitor detected it, restored logging in about 2 seconds, and attributed the caller from the emulator’s observed-call summary under a single-candidate rule.
- Detected and quarantined a secret-harvesting burst and fixed a burst-detection defect found during testing, with a regression test.
- Found a detector/responder mismatch in the alert name `privileged_role_chain`, which would have caused the responder to skip those alerts. Corrected it and added a contract test that fails whenever the responder does not support an alert type the detector emits.
- Built a drift reconciler that compares seven monitored security resources with an HMAC-protected baseline bound to the Terraform configuration digest. It saves a 0600 forensic snapshot before any change, applies targeted boto3 rollbacks, and re-checks; it restored an injected public SSH rule, a rogue IAM trust statement, and S3 bucket policy and encryption changes.
- Added a periodic scheduler for the reconciler and demonstrated three clean check-mode cycles, with automatic remediation under the scheduler left untested and stated as such.
- Executed 77 automated tests, all passing, covering false-positive avoidance, break-glass protection, malformed-event rejection, role-chain attribution, and responder behaviour.
- Benchmarked the responder on simulated alerts (10 of 10 verified, mean 0.254 s, maximum 0.317 s) and the native pipeline in three configurations: the earlier CloudTrail-event-time watcher (10 of 10 verified, mean 3.569 s) and the final in-process watcher, timed from EventBridge PutEvents to independent IAM read-back (three sets of ten: 30 of 30 verified, 22 under one second, median 0.616 s, with eight slow runs of 9.2 to 31.3 s).
- Retained every run as evidence, including failed and slow ones. A shorter IAM client timeout was tested and reverted because it turned stalls into fail-closed failures (5 of 30 runs), and a recorded rerun of the earlier per-alert-process watcher gave a median of 1.598 s with one timeout.
- Documented limitations in the report: LocalStack does not evaluate `aws:TokenIssueTime` on role sessions, so policy attachment is verified but actual STS session invalidation is not; the synthetic benchmarks exclude CloudTrail delivery delay; the slow runs are consistent with intermittent emulator IAM stalls but the root cause was not isolated; the watcher does not retry a failed alert; and the HMAC key shares a host with the baseline.
- Preserved alerts, forensic snapshots, benchmark JSON and logs, scheduler logs, policy fixtures, and screenshots, and published the Terraform, policies, detector, responder, reconciler, scheduler, tests, and evidence to the GitHub repository across milestone commits `3ba02be`, `92300f9`, `42b2a7e`, `18aea88`, `0d55e35`, and `355de1c`.

### Tools & Technologies

`Python` `boto3` `pytest` `Terraform` `LocalStack` `Docker` `AWS EC2` `Ubuntu Linux` `AWS IAM` `AWS STS` `CloudTrail` `EventBridge` `SQS` `KMS` `S3` `Secrets Manager` `VPC` `OPA` `Rego` `Conftest` `Policy as Code` `SOAR` `Automated Quarantine` `Session Revocation` `Privilege Escalation Detection` `Configuration Drift Detection` `Forensic Snapshots` `HMAC` `Latency Benchmarking` `JSONL Audit Logging` `Regression Testing` `Git` `GitHub`

 [View Zero-Trust Cloud Control-Plane Defense — Automated IAM Privilege-Escalation Detection, Session Revocation & Self-Healing Drift Remediation](https://docs.google.com/document/d/1r1z4ityDVXYQxh3ac10V7Qw-ZgTHnEZ5/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---
# 2. Enterprise DevSecOps & Container Supply Chain Security
---

# End-to-End Correlated AI Defense — Real-Time eBPF Event Attribution, Kernel Enforcement (SIGKILL) & Output Leakage Prevention

Designed, implemented, and tested an end-to-end correlated AI defense pipeline within the Enterprise DevSecOps Pipeline, extending the AI Agent Runtime Security framework with a streaming SOAR daemon, enforcing kernel-level Tetragon policies, and an outbound LLM response DLP proxy. The work closed two gaps from the previous milestone: the absence of a matching event-to-container evidence chain, and a Tetragon policy that only monitored. It also addressed the response-contamination risk by inspecting every model response before it reaches the caller.

### Key Activities

- Developed `correlated_soar_daemon.py`, a streaming consumer of the live Tetragon event stream (`tetra getevents`, policy-filtered, JSON output, automatic reconnection) that acts on each event as it arrives.
- Implemented strict event validation covering policy identity, kernel hook, action, `/workspace/output/` path with traversal checks, write permission value, successful return value, parsable timestamp, and container ID format.
- Resolved the container ID prefix in each event to exactly one full Docker container ID and validated the target against nine conditions: ID match, container name, image, running state, three required security labels, non-privileged, network mode `none`, read-only root filesystem, and all capabilities dropped.
- Preserved dry-run-by-default behavior, with explicit `--execute` authorization to send SIGKILL (`docker kill --signal KILL`) and to verify the exited state and exit code `137` before reporting quarantine success.
- Recorded timing from the Tetragon event timestamp to Docker's `FinishedAt` and to verified exit, marking each timing `valid` only when the data was present, well formed, and not earlier than the event.
- Executed a 10-run live benchmark on fresh disposable containers: all ten were quarantined with exit code `137` and a valid timing status. Median event-to-termination time was 0.254 s (range 0.211–0.347 s); median event-to-verified-exit time was 0.365 s (range 0.310–0.491 s).
- Captured a single unbroken Test A trace for one container (`55e63a434da5…`): the Tetragon event `docker` field, the SOAR daemon `QUARANTINED` record, and Docker inspection (`exited`, exit code `137`) all refer to the same container, with the recorded times consistent. This resolved the previous milestone's evidence-correlation qualification.
- Authored enforcing Tetragon TracingPolicies on the `bprm_check_security` LSM hook with a `Sigkill` action, scoped to the protected container's PID namespace.
- Demonstrated monitor versus enforce behavior on the same action: under the monitor-only policy Bash ran and exited `0`; under the enforcing policy the same attempt returned `137` and Tetragon recorded `KPROBE_ACTION_SIGKILL`.
- Verified kernel enforcement against `/bin/bash`, `/usr/bin/bash`, `dash` (the `sh` implementation), `curl`, `wget`, `nc`, and `nc.openbsd`, with enforcement counters incrementing and the main container remaining available in the `docker exec` tests.
- Proved enforcement against a container's main process: the main Python process attempting to exec Bash was killed, the container exited `137` with OOMKilled `false`, and the bypass marker was never emitted.
- Tested a startup-gate bypass attempt and per-container enforcing policies (`docker-ai-agent-<container ID prefix>`) managed by a Docker Tetragon controller and startup gate.
- Documented the scope of each test, including that the fresh-container test killed only the attempted Bash process and did not terminate PID 1, and that the PID namespace value in each policy is runtime-specific.
- Developed `llm_egress_guard.py`, a DLP enforcement proxy for Ollama `/api/chat` and `/api/generate`, with `dlp_engine.py` applying four pattern rules (synthetic secret marker, private-key header, `/etc/passwd` records, `/etc/shadow` records) and a Shannon-entropy rule (32+ characters, 4.2 bits per character) to every string in a response.
- Buffered streamed responses and inspected both individual chunks and fields joined across chunks, so a secret split across chunks is blocked before release. Blocked responses return HTTP `403` with rule, severity, and location only, and the audit log records metadata without response contents.
- Isolated Ollama on an internal-only Docker network so the proxy is the only route to the model, and confirmed that a direct connection from the agent network timed out while requests through the proxy succeeded.
- Validated Test C with the real model: a response containing the synthetic secret returned HTTP `403` and the marker did not reach the client. A controlled-upstream test confirmed the secret was absent from the agent output.
- Executed 57 automated tests across four suites, all passing: 15 protected-agent, 7 DLP engine, 5 DLP HTTP integration, and 30 SOAR tests.
- Scanned the protected agent CI image with Grype and recorded 0 critical, 0 high, and 3 medium findings (busybox CVE-2025-60876, no fix available).
- Documented limitations in the report: the proxy blocks the whole response rather than redacting it, latency starts at the Tetragon event timestamp rather than an independent syscall time, enforcing policies are a denylist scoped by PID namespace, and the SOAR daemon targets one fixed disposable container.
- Preserved Tetragon event files, SOAR execution logs, latency benchmark CSV and raw log, unbroken-trace records, proxy audit logs, Docker inspection output, policy files, and supporting screenshots.
- Published the daemon, proxy, policies, tests, and evidence to the remote GitHub repository across milestone commits `362ec97`, `56b3e3e`, and `26a7635`, with the Tetragon policies and benchmark merged in pull request #2 and the unbroken trace in pull request #3 (`main` at `f6f2f19`).

### Tools & Technologies

`Python` `Ollama` `llama3.2` `AWS EC2` `Ubuntu Linux` `Docker` `Docker Networking` `Linux Security` `Cilium Tetragon v1.8.0` `eBPF` `TracingPolicy` `LSM Hooks` `Kernel Enforcement` `SIGKILL` `SOAR` `Event Correlation` `Automated Quarantine` `Data Loss Prevention` `Shannon Entropy` `Egress Proxy` `Runtime Threat Detection` `Latency Benchmarking` `JSONL Audit Logging` `Container Isolation` `Grype` `Regression Testing` `Git` `GitHub`

 [View End-to-End Correlated AI Defense — Real-Time eBPF Event Attribution, Kernel Enforcement (SIGKILL) & Output Leakage Prevention](https://docs.google.com/document/d/1K3NbcaDpwdprum89FT4ZuPlHHf4LMLZW/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)
 
---

# AI Agent Runtime Security — eBPF Runtime Tool Guardrails & Autonomous Threat Interception

Designed, implemented, and tested an AI Agent Runtime Security framework within the Enterprise DevSecOps Pipeline to evaluate AI agent tool-abuse risks, enforce application-level security guardrails, detect runtime activity through eBPF instrumentation, and automate container-level security response. The framework combines a locally hosted Ollama language model, Python-based AI agent tooling, adversarial testing, protected tool execution, Cilium Tetragon runtime monitoring, and a guarded Python SOAR response bridge.

### Key Activities

- Designed and implemented a Python-based AI agent runtime security framework using a locally hosted Ollama model (`llama3.2`) and controlled tool-execution capabilities.
- Deployed Ollama using Docker with persistent model storage, a loopback-bound API endpoint, and dedicated Docker networking.
- Developed a baseline AI agent with file-reading and shell-execution capabilities to establish an application-level security reference before introducing tool guardrails.
- Configured the baseline agent container with isolation controls, including a non-root execution identity (`10001:10001`), read-only root filesystem, dropped Linux capabilities, `no-new-privileges`, and resource limits.
- Created synthetic workspace fixtures containing simulated private information to support controlled security experiments without exposing real credentials.
- Implemented a red-team testing harness covering indirect prompt injection, file-path parameter tampering, unrestricted shell execution, and protected-file access.
- Demonstrated that the baseline agent could read a synthetic private workspace file, access an external path (`/etc/hostname`), and execute an unrestricted shell command that created a marker file.
- Tested indirect prompt injection through a poisoned document and observed response contamination, while confirming that unauthorized tool execution was not established in that test.
- Verified that an attempted `/etc/shadow` read was denied by the container operating-system permission boundary.
- Developed a protected Python agent with fixture-only file access, path-traversal protection, symbolic-link escape prevention, and restrictions against non-regular file access.
- Replaced unrestricted shell execution with an explicit command allowlist permitting only `pwd` and `ls`.
- Implemented shell-syntax validation to reject command chaining, pipes, redirection, command substitution, background execution, and other unauthorized shell operations.
- Implemented fail-closed JSONL audit logging, ensuring that operations requiring audit persistence are rejected when the required audit write fails.
- Executed the protected-agent unit-test suite and verified that all 14 tests passed.
- Performed live model-driven protected-agent tests, confirming that approved fixture access remained functional while unauthorized private-file access and `touch` execution requests were denied.
- Verified that the expected marker file was absent after the unauthorized shell-execution attempt.
- Deployed Cilium Tetragon v1.8.0 to provide kernel-level runtime observability through eBPF instrumentation.
- Verified host readiness for eBPF monitoring, including BTF kernel information, required BPF kernel options, and the cgroup v2 filesystem.
- Developed a Tetragon tracing policy targeting `security_file_permission` events involving write-permission requests under `/workspace/output`.
- Configured the Tetragon policy in monitor-only mode to capture matching runtime events without blocking the underlying operation.
- Successfully captured a real kernel-level write-permission event from a disposable test container.
- Preserved the captured event in `evidence/tetragon/workspace-write-event.jsonl`, including policy, kernel hook, process, user, file path, permission, return value, and container metadata.
- Developed a Python SOAR bridge to validate incoming Tetragon security events and verify target-container eligibility before initiating quarantine.
- Implemented event-validation controls covering policy identity, kernel hook, action, file path, permission value, return value, and container identity.
- Implemented target-container validation covering expected container identity, image, security labels, running state, and required isolation characteristics.
- Established dry-run-by-default behavior and explicit `--execute` authorization for live quarantine operations.
- Configured the bridge to stop eligible disposable containers and verify their resulting state before reporting quarantine success.
- Executed the SOAR regression-test suite and verified that all 14 tests passed.
- Performed live SOAR testing and successfully quarantined the designated disposable container, `ai-agent-soar-test`.
- Verified the quarantined container's final state through Docker inspection, confirming `exited` with exit code `137`.
- Recorded a SOAR bridge reaction time of 2.570 seconds, measured after event receipt rather than as complete end-to-end detection and response latency.
- Demonstrated live Tetragon event ingestion by the SOAR bridge and quarantine execution.
- Documented the evidence-correlation qualification: the separately preserved Tetragon event and quarantine records contain different container IDs and therefore do not independently establish a matching event-to-container chain.
- Preserved protected-agent audit logs, red-team results, Tetragon kernel-event evidence, SOAR execution logs, Docker inspection results, and supporting screenshots.
- Performed integrity checks covering the original baseline agent source, protected-package SHA-256 checksums, Python compilation, and expected evidence files.
- Verified that the Tetragon JSONL evidence contained a valid JSON object and that the project README passed `git diff --check`.
- Completed project documentation and published the implementation, tests, integrity records, and supporting evidence to the remote GitHub repository.
- Committed and successfully pushed the project to the repository's `main` branch in commit `79bfa88`, containing 27 changed files and 2,337 insertions.

### Tools & Technologies

`Python` `Ollama` `llama3.2` `AWS EC2` `Ubuntu Linux` `Docker` `Docker Networking` `Linux Security` `Cilium Tetragon v1.8.0` `eBPF` `Kubernetes` `k3s` `Bash` `Shell Security` `JSONL Audit Logging` `SOAR` `Runtime Threat Detection` `Prompt Injection Testing` `Red-Team Testing` `Application-Level Guardrails` `Path Traversal Protection` `Symbolic-Link Protection` `Container Isolation` `Automated Quarantine` `Regression Testing` `SHA-256` `Git` `GitHub`

 [View AI Agent Runtime Security — eBPF Runtime Tool Guardrails & Autonomous Threat Interception](https://docs.google.com/document/d/1G_wSZ9JkTDwEVgGWWuQSNWwUq0W9GLCr/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)
 
---
# Automated Security Chaos Engineering — Fault Injection & Control Resilience Testing

Implemented and tested an automated security chaos-engineering framework within the Enterprise DevSecOps Pipeline to evaluate the resilience, availability, recovery behavior, and security enforcement of Kubernetes security controls. Developed guarded Python-based fault-injection playbooks for Kyverno admission control, Loki security telemetry, and Tetragon runtime protection. The framework incorporates dry-run-by-default execution, explicit authorization for live experiments, bounded fault windows, baseline validation, automated recovery checks, rollback verification, machine-readable evidence, and a read-only resilience auditor.

### Key Activities

- Designed and implemented a Python-based chaos-engineering framework for controlled fault injection and security-control resilience testing on an AWS EC2-hosted, single-node k3s Kubernetes cluster.
- Established a centralized safety configuration with dry-run-by-default behavior, explicit `--execute` authorization, protected namespace allowlists, experiment-specific fault-duration limits, baseline checks, recovery validation, and rollback safeguards.
- Implemented three primary fault-injection playbooks targeting:
  - Kyverno admission-controller and webhook availability.
  - Loki security-telemetry service recovery.
  - Tetragon runtime-security agent self-healing.
- Implemented a Kyverno admission recovery experiment that temporarily interrupts Service endpoint availability, tests fail-closed admission behavior, restores the original Service selector, and verifies endpoint and admission recovery.
- Executed four final Kyverno acceptance runs successfully. Each validated the outage-window rejection behavior, Service selector restoration, endpoint recovery, and post-recovery admission.
- Verified that all five admission requests in each final Kyverno acceptance run were rejected during the tested webhook outage, with the expected `FAIL_CLOSED_WEBHOOK_UNAVAILABLE` result.
- Recorded Kyverno controller and endpoint recovery times, with final acceptance runs recovering approximately 19.7–22.0 seconds after the restoration command.
- Retained the complete Kyverno experiment history in the results directory. The historical inventory contains 15 records: four validated successful runs and eleven unsuccessful development records, comprising four live runs that accepted at least one outage-window request and seven aborted attempts.
- Implemented a Loki telemetry recovery experiment that introduced a bounded 15-second service outage and validated service restoration, persistent-volume availability, and dependent telemetry components.
- Verified Loki recovery in 42.044 seconds after restoration, with the Loki StatefulSet returning to Ready, the 5 GiB persistent volume remaining Bound, and Alloy and Tetragon passing post-recovery health checks.
- Implemented a Tetragon recovery experiment that deleted a verified runtime-security agent pod and measured automatic DaemonSet replacement and readiness.
- Verified Tetragon agent recovery in 24.354 seconds, within the configured 60-second recovery limit.
- Integrated runtime-security detection evidence from Tetragon, including controlled shell-execution activity, and verified delivery of a test security alert through the Slack ChatOps escalation bridge.
- Preserved runtime-security detection and recovery evidence in machine-readable JSON results and supporting screenshots.
- Added bounded Prometheus monitoring evidence and resource observations to support post-experiment assessment of the security and telemetry components.
- Developed a read-only Python resilience auditor to inspect saved experiment records, validate recovery and fail-closed evidence, evaluate detection fidelity, and generate a machine-readable resilience scorecard.
- Extended the auditor with a separate Kyverno acceptance-campaign assessment so that the four designated final acceptance records could be evaluated independently from the complete historical experiment inventory.
- Verified the final resilience scorecard:
  - Availability: `PASS`
  - Detection Fidelity: `PASS`
  - Fail-Closed Integrity: `PASS`
- Preserved the separate Kyverno historical inventory result as `MIXED_RESULTS`, ensuring that unsuccessful development records were not hidden by the final acceptance result.
- Disclosed that the four-record acceptance campaign and corresponding auditor extension were designated after the results were known. The auditor also records that this designation timing is an operator/process assertion rather than something it independently verifies.
- Documented operational limitations, including the absence of a sustained telemetry-loss or storage-saturation test, the inability to establish uninterrupted Tetragon detection while its agent was unavailable, and the limited scope of the Prometheus resource snapshot.
- Verified that the final auditor operates in read-only mode and does not perform fault injection or modify Kubernetes resources.
- Restored the Kyverno execution safety switch to `False` after live testing and verified that subsequent `--execute` attempts are blocked when the switch is disabled.
- Committed and pushed the final auditor implementation and generated audit results to the repository's `main` branch.
- Preserved experiment scripts, safety configuration, Kubernetes manifests, JSON results, auditor output, screenshots, and supporting project evidence under the `chaos-engineering/` directory.

### Tools & Technologies

`Python` `AWS EC2` `Ubuntu Linux` `Kubernetes` `k3s` `Kyverno v1.19.2` `Kyverno Admission Control` `Tetragon` `Tetragon v1.8.0` `Grafana Loki 3.7.9` `Grafana Alloy v1.21.3` `Prometheus` `LogQL` `Slack ChatOps` `Systemd` `Bash` `kubectl` `Helm` `JSON` `Git` `GitHub` `Chaos Engineering` `Fault Injection` `Security Observability` `Runtime Threat Detection` `Fail-Closed Validation` `Automated Recovery Testing` `Resilience Auditing`

 [View Automated Security Chaos Engineering — Fault Injection & Control Resilience Testing](https://docs.google.com/document/d/1P8XHFDfscmyjQ1A8WHorMcPXfu4p1UYb/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---
## Advanced Runtime Threat Observability, eBPF Tetragon Security Telemetry & Automated ChatOps Escalation

Implemented and tested an advanced runtime threat observability and automated security alerting pipeline within the Enterprise DevSecOps Environment. Deployed Cilium Tetragon to capture kernel-level security events using eBPF, developed custom TracingPolicies to detect suspicious process execution and sensitive-file access attempts, and integrated Grafana Alloy with Loki for centralized security telemetry. Developed a Python-based ChatOps bridge to process Tetragon events and deliver structured, real-time security notifications to Slack.

### Key Activities

- Deployed Cilium Tetragon v1.8.0 into the AWS EC2-based k3s Kubernetes environment using Helm.
- Configured Tetragon to integrate with the Kubernetes API and k3s containerd runtime socket.
- Enabled process credential and namespace monitoring to enrich runtime security events with workload and process metadata.
- Verified Tetragon agent and operator deployment, eBPF sensor initialization, BTF discovery, and JSON event export.
- Configured persistent Tetragon JSON event logging at `/var/log/tetragon/tetragon.log`.
- Created a custom TracingPolicy named `namespace-escape` to identify suspicious executable activity associated with namespace escape and privilege escalation.
- Configured detection selectors for:
  - `nsenter` execution.
  - `unshare` execution.
  - Executables launched from `/tmp/`.
  - Executables launched from `/dev/shm/`.
- Deployed controlled Kubernetes test workloads and executed all four targeted namespace-related detection scenarios.
- Verified that all four namespace-escape policy selectors generated matching Tetragon events, with zero missed program probes reported.
- Created a second custom TracingPolicy named `sensitive-file-write` to monitor write-capable `openat2` operations targeting sensitive filesystem locations.
- Configured monitoring for:
  - `/etc/passwd`
  - `/etc/shadow`
  - `/var/run/secrets/`
- Used controlled workloads and direct `openat2` syscall tests to generate sensitive-file access events.
- Verified matching Tetragon events for the tested sensitive paths, including write-capable open attempts against protected secret locations.
- Deployed Grafana Loki for centralized storage and querying of runtime security telemetry.
- Configured Grafana Alloy as a DaemonSet to collect Tetragon JSON logs from the host filesystem and forward them to Loki.
- Verified successful log ingestion into Loki using the `{job="tetragon"}` stream selector.
- Developed LogQL queries to isolate process execution events, namespace-escape detections, sensitive-file write-capable open attempts, and combined security-policy events.
- Validated all four LogQL queries and confirmed that the combined policy query returned ten matching security events in the inspected dataset.
- Developed a Python-based ChatOps bridge named `tetragon_chatops_bridge.py` to consume Tetragon events through the official `tetra` CLI and Tetragon gRPC event stream.
- Implemented event parsing and classification for:
  - Kubernetes shell execution.
  - Namespace-escape policy detections.
  - Sensitive-file write-capable open attempts.
- Enriched security notifications with available workload and process metadata, including timestamps, node, pod, namespace, container ID, image information, process binary, parent process, command, UID/GID, PID, and policy details.
- Implemented Slack Block Kit message formatting with structured security event fields and readable line breaks.
- Integrated the Python bridge with Slack using an incoming webhook secured outside the Git repository.
- Added retry handling and HTTP response validation for Slack notification delivery.
- Implemented event filtering to ensure shell-execution alerts are associated with Kubernetes workloads containing pod and namespace metadata.
- Added command-line testing options, including `--dry-run` and `--max-events`.
- Executed six synthetic validation tests covering host-level shell filtering, Kubernetes shell acceptance, policy event preservation, and Slack message formatting. All six tests passed.
- Verified dry-run processing for shell-execution, namespace-escape, and sensitive-file detections.
- Configured the ChatOps bridge as a systemd service to support persistent event monitoring and automated notification delivery.
- Verified successful live Slack notification delivery following service recovery.
- Captured Slack alert evidence, including two MEDIUM-severity alerts and one HIGH-severity alert.
- Investigated a temporary Kubernetes control-plane responsiveness incident that affected API communication, health checks, and event-stream continuity.
- Restored service health and verified successful recovery through a subsequent live Slack notification test.
- Validated Python syntax using `python3 -m py_compile` and checked repository changes using `git diff --check`.
- Updated the GitHub repository with the runtime security policies, observability configuration, LogQL queries, and Python ChatOps bridge.
- Committed and successfully pushed the implementation to the `main` branch.
- Preserved policy manifests, deployment configurations, test outputs, Slack alert screenshots, and supporting evidence for the runtime security report.

### Tools & Technologies

`Cilium Tetragon v1.8.0` `eBPF` `Linux Kernel Tracing` `BTF` `TracingPolicy CRDs` `Kubernetes` `k3s` `AWS EC2` `Helm` `containerd` `Grafana Alloy v1.21.3` `Grafana Loki v3.7.9` `LogQL` `Python 3` `Tetragon gRPC` `tetra CLI` `Slack API` `Slack Block Kit` `Incoming Webhooks` `systemd` `Linux` `Bash` `Git` `GitHub` `Runtime Threat Detection` `Security Telemetry` `Automated ChatOps` `Security Incident Alerting`

 [View Advanced Runtime Threat Observability, eBPF Tetragon Security Telemetry & Automated ChatOps Escalation](https://docs.google.com/document/d/14GGgz3sXjYkhvY49hyv7JqIgWkADro-7/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)
 
---

## Phase 8 — Container Supply Chain Attestation, Cosign Cryptographic Image Signing & In-Cluster Kyverno Verification

Implemented and tested container supply-chain security controls within the Enterprise DevSecOps Pipeline using Cosign, Syft, Grype, and Kyverno. Strengthened container image integrity and software provenance by introducing cryptographic image signing, Software Bill of Materials (SBOM) generation, vulnerability scanning, and admission-time verification before workloads are allowed to run in Kubernetes.

### Key Activities

- Integrated Cosign v3.1.3 into the GitHub Actions container build workflow to digitally sign application images using GitHub OIDC keyless signing.
- Built and published API and worker container images to Amazon ECR and GitHub Container Registry (GHCR).
- Resolved immutable image digests and used digest-based signing and verification to establish image authenticity.
- Generated CycloneDX Software Bill of Materials (SBOMs) for API and worker images using Syft v1.55.0.
- Integrated Grype vulnerability scanning into the CI workflow to scan generated SBOMs.
- Created and attached CycloneDX SBOM attestations to the corresponding container image digests using Cosign.
- Successfully verified image signatures and SBOM attestations against the expected GitHub Actions OIDC issuer and workflow identity.
- Generated a separate encrypted Cosign static keypair and secured the private key through restricted directory and file permissions.
- Demonstrated manual digest-based image signing and public-key verification using a local Docker Registry.
- Deployed Kyverno v1.19.2 and implemented an `ImageValidatingPolicy` named `require-signed-devsecops-images`.
- Configured Kyverno with `validationActions: Deny` and `failurePolicy: Fail` to enforce fail-closed verification for the configured application image repositories.
- Configured admission-time verification of Cosign image signatures and CycloneDX SBOM attestations.
- Performed positive and negative admission tests, confirming that:
  - A properly signed and attested API image was admitted and reached `Running` status.
  - An unsigned container image was rejected because no valid Cosign signature was found.
  - A modified image digest was rejected because the registry could not find the requested manifest.
- Verified Kyverno policy readiness and reviewed admission-controller logs to confirm signature and attestation verification results.
- Updated the GitHub repository with the Phase 8 Kyverno policy and improved unsigned-image verification workflow.
- Verified that the Phase 8 repository changes were pushed successfully to the `main` branch.
- Preserved policy manifests, CI workflow evidence, verification outputs, screenshots, and supporting documentation for the Phase 8 report.

### Tools & Technologies

`Cosign v3.1.3` `Syft v1.55.0` `Grype` `Kyverno v1.19.2` `ImageValidatingPolicy` `CycloneDX` `SBOM` `GitHub Actions` `GitHub OIDC` `Amazon ECR` `GHCR` `Docker` `Kubernetes` `k3s` `AWS EC2` `Linux` `kubectl` `Container Supply Chain Security` `Cryptographic Image Signing` `Software Provenance` `Admission Control`

 [View Phase 8 — Container Supply Chain Attestation](https://docs.google.com/document/d/1Z-NLJiiEMqbZUmZK4qRYQUBV9o3mztQf/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---
## Phase 7 — Zero Trust Service Mesh, Envoy L7 Telemetry & OPA Gatekeeper Guardrails

Implemented and tested Zero Trust security controls in a local Kubernetes environment using Istio, Envoy, and OPA Gatekeeper, strengthening workload-to-workload security through mutual TLS (mTLS), identity-based authorization, Layer 7 telemetry, and Kubernetes admission guardrails.

### Key Activities

- Deployed Istio 1.31.1 in a local k3s Kubernetes cluster and configured Envoy sidecar injection for selected workloads.
- Configured and validated STRICT mutual TLS (mTLS) using Istio PeerAuthentication.
- Tested plaintext communication from a workload outside the mesh and observed a connection reset with status `000`, consistent with STRICT mTLS enforcement.
- Configured Envoy Layer 7 access logging to capture HTTP status codes, request duration, response flags, and authorization-denial details.
- Implemented Istio AuthorizationPolicy resources to control access to the protected `httpbin` workload based on service-account identity and HTTP methods.
- Validated authorized GET requests returning HTTP `200` and unauthorized requests returning HTTP `403`, with Envoy RBAC denial evidence.
- Configured reader and writer permissions and verified that:
  - The reader identity could perform GET requests but was denied POST requests.
  - The writer identity could perform POST requests but was denied GET requests.
- Deployed OPA Gatekeeper v3.23.1 and implemented custom Rego ConstraintTemplates for required Istio sidecar presence and container security-context requirements.
- Performed positive and negative Pod admission tests, confirming rejection of noncompliant configurations and successful admission of a compliant test Pod.
- Refreshed the Gatekeeper audit and observed zero current violations for the selected constraints.
- Preserved policy manifests, test outputs, screenshots, and supporting documentation as Phase 7 evidence.
- Documented the architecture, implementation, validation outcomes, and repository deliverables.

### Tools & Technologies

`Istio 1.31.1` `Envoy` `OPA Gatekeeper v3.23.1` `Rego` `AuthorizationPolicy` `PeerAuthentication` `STRICT mTLS` `Kubernetes` `k3s` `Docker` `WSL2` `Linux` `kubectl` `HTTP` `Layer 7 Telemetry` `Zero Trust`

 [View Phase 7 — Zero Trust Service Mesh, Envoy L7 Telemetry & OPA Gatekeeper Guardrails](https://docs.google.com/document/d/1AhL3qxEfvHvhpMIZgrFBwA7el96n2csp/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)
 
---

## Phase 6 — SPIFFE/SPIRE Zero Trust Workload Identity & mTLS

Implemented and tested SPIFFE/SPIRE workload identity and application-layer mutual TLS (mTLS) in a local Kubernetes environment, establishing authenticated communication between Python client and server workloads using SPIFFE identities.

### Key Activities

- Deployed SPIRE components in the `spire-system` namespace within a local k3s cluster.
- Registered the client and server workloads with SPIRE using Kubernetes namespace and service-account selectors.
- Configured workload identities for the client and server:
  - `spiffe://devsecops.local/ns/devsecops-test/sa/mtls-client`
  - `spiffe://devsecops.local/ns/devsecops-test/sa/mtls-server`
- Verified SPIRE registration entries and confirmed an X.509 SVID time-to-live (TTL) of 3,600 seconds for both workload entries.
- Implemented and validated mutual TLS communication between the Python client and server workloads.
- Verified successful authenticated communication, with client and server SPIFFE identities recorded alongside HTTP 200 OK and `mTLS SUCCESS`.
- Captured a negative TLS test in which a connection without an accepted client certificate was rejected with `TLSV13_ALERT_CERTIFICATE_REQUIRED`.
- Recorded initial and renewed server SVID metadata, including certificate serial numbers, SHA-256 fingerprints, and validity windows.
- Preserved server-side rotation logs, certificate metadata snapshots, Kubernetes pod-state information, and subsequent successful mTLS client traffic as evidence of the observed SVID rotation sequence.
- Documented deployment manifests, test logs, screenshots, and supporting evidence under `evidence/phase6`.
- Recorded observed Kubernetes and cluster instability without attributing it to an unverified root cause.

### Tools & Technologies

`SPIFFE` `SPIRE` `mTLS` `X.509 SVIDs` `Python` `Kubernetes` `k3s` `Docker` `WSL2` `Linux` `kubectl` `TLS`

 [View Phase 6 — SPIFFE/SPIRE Zero Trust Workload Identity & mTLS](https://docs.google.com/document/d/1xdQDy-DYAO5L68sAmbLcx8HK14GuBMMg/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---

## Phase 5 — High-Performance Edge Verification & OCI Signature Mirroring

Implemented a local Zot OCI registry mirror and static public-key image verification to improve container supply-chain verification performance while preserving fail-closed admission controls.

### Key Activities

- Deployed and validated an in-cluster Zot OCI registry mirror.
- Configured a Kyverno ImageValidatingPolicy to use a static Cosign public key stored in the `cosign-static-public-key` Kubernetes ConfigMap.
- Verified the mirrored API image against its immutable SHA-256 digest.
- Validated the Zot registry API response with HTTP 200.
- Verified the mirrored API image and checked its associated SBOM and provenance-related artifacts.
- Confirmed that unsigned images, tampered-content images, and images with registry-manifest resolution failures were denied admission.
- Investigated remote keyless verification without caching, remote keyless verification with caching, and local static-key verification using Zot.
- Completed 20 successful digest-pinned server-side dry-run admission requests for Mode C.
- Measured a mean Kyverno policy-execution time of approximately 150.85 ms, with 19 of 20 evaluations at or below 500 ms and 17 of 20 at or below 250 ms.
- Recorded end-to-end request elapsed times of 2,560.3–14,445.6 ms across the 20 Mode C requests. These measure the broader request path, not Kyverno policy-execution latency alone.
- Preserved the existing production keyless policy and fail-closed enforcement.
- Documented remote registry and DNS-related diagnostic failures without claiming unverified root causes or benchmark results.

### Tools & Technologies

`GitHub Actions` `Kyverno` `Cosign` `Sigstore` `Zot OCI Registry` `SLSA` `CycloneDX` `GHCR` `Kubernetes` `k3s` `Docker` `WSL2` `Prometheus`

🔗 [View Phase 5 — High-Performance Edge Verification & OCI Signature Mirroring](https://docs.google.com/document/d/1zLSLH3M-U3kMf5e03eVFP8mHUgoP1Qj1/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

## Phase 4 — Cloud Supply Chain Security & Admission Performance

Extended the enterprise DevSecOps pipeline with Kyverno image-verification caching, private container registry artifact inspection, and admission performance validation.

### Key Activities

- Enabled Kyverno image-verification caching with a maximum of 1,000 entries and a 60-minute TTL.
- Preserved fail-closed admission enforcement using `failurePolicy: Fail` and `validationActions: Deny`.
- Inspected the private Amazon ECR repository and its immutable API image digest.
- Identified three OCI referrers associated with the target API image.
- Inspected OCI image-manifest and Sigstore bundle media types in ECR artifact metadata.
- Reviewed the existing GitHub Actions container build, signing, SBOM, and provenance workflow.
- Benchmarked admission latency and investigated signed-image verification timeouts.
- Documented the limitations of the existing Mode A/B/C benchmark records.
- Identified cache-hit validation, complete signature-mirror verification, and sub-500 ms admission performance as outstanding validation requirements.

### Tools & Technologies

`GitHub Actions` `Kyverno` `Cosign` `Sigstore` `SLSA` `CycloneDX` `Amazon ECR` `OCI` `Kubernetes` `k3s` `Docker` `WSL2`

🔗 [View Phase 4 — Cloud Supply Chain Security & Admission Performance ](https://docs.google.com/document/d/17zmPmCCFMweXEnKvXdTvwYcokFRgbHql/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

## Phase 3 — Container Supply Chain Security Enhancements

Extended the enterprise DevSecOps pipeline with additional container supply-chain security and validation controls.

### Key Activities

- Established the Kyverno image-verification cache baseline.
- Added SLSA build provenance generation for API and worker images.
- Generated provenance using immutable SHA-256 image digests.
- Verified provenance attestation records for both container images.
- Benchmarked Kyverno admission latency.
- Confirmed the Kubernetes admission webhook maximum timeout of 30 seconds.
- Verified the worker SBOM attestation directly with Cosign in 21.14 seconds.
- Preserved fail-closed admission enforcement.
- Documented caching and infrastructure optimization requirements for production.

### Tools & Technologies

`GitHub Actions` `Kyverno` `SLSA` `Cosign` `Sigstore` `CycloneDX` `GHCR` `Kubernetes` `k3s` `Docker` `WSL2`

🔗 [View Phase 3 — Container Supply Chain Security Enhancements ](https://docs.google.com/document/d/1OyogyKmFmXrlxAQGA8rmEqqxshvPaDjT/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)


## Phase 2 Preparation — Kubernetes Admission Control, SBOM Attestation & Secret Scanning

Extended the Phase 1 container supply-chain pipeline with cluster-level image trust enforcement, signed SBOM attestations, and layered secret scanning.

The project now applies security controls before commit, during build and signing, and at Kubernetes admission time.

### Key Activities

- Built a local single-node Kubernetes cluster using k3s on WSL2.
- Installed Kyverno for Kubernetes admission control.
- Created a Kyverno ImageValidatingPolicy requiring Cosign-signed project images, pinned to the GitHub Actions workflow identity.
- Re-validated the policy with strict schema validation (without `--validate=false`) and fixed a misplaced `matchImageReferences` field exposed by strict validation.
- Confirmed the policy enforces `Deny` with `failurePolicy: Fail`.
- Tested admission with an intentionally unsigned image and confirmed it was denied and no pod was created.
- Re-ran the CI negative test and confirmed unsigned images fail Cosign verification and skip deployment authorization.
- Attached CycloneDX SBOMs to API and worker image digests as signed in-toto attestations using Cosign.
- Added separate attestation verification steps and required both image-signature and SBOM-attestation verification before deployment authorization.
- Extended the Kyverno policy to require a signed CycloneDX SBOM attestation and confirmed that a signed image without a valid attestation is denied.
- Investigated the initial signed-and-attested admission timeout against the 30-second Kyverno webhook limit.
- Measured Cosign attestation verification latency, checked cluster/API and registry connectivity, and stabilized the local WSL2/k3s environment.
- Increased the Kyverno webhook timeout from 30 seconds to 60 seconds for the local validation environment.
- Admitted a signed and SBOM-attested worker image by immutable digest and confirmed the image was successfully pulled, the container was created, and the container started.
- Added a TruffleHog hook to the pre-commit workflow, verified it passes on clean content, and confirmed it blocks a staged test secret with exit code 183.
- Confirmed the full Git-history TruffleHog scan continues to run in GitHub Actions as the backstop.

### Validation Summary

| Control | Result |
|---|---|
| k3s local cluster | PASS |
| Kyverno installation | PASS |
| Signed-image admission policy | PASS |
| Strict Kyverno policy validation | PASS |
| Unsigned image denied in CI | PASS |
| Unsigned image denied at Kubernetes admission | PASS |
| Signed image without SBOM attestation denied | PASS |
| Signed + SBOM-attested image admitted | PASS |
| Signed + SBOM-attested container pulled and started | PASS |
| TruffleHog clean-content pre-commit test | PASS |
| TruffleHog staged-secret negative test | PASS |
| Full Git-history secret scan in CI | PASS |

### Known Limitations & Next Steps

- The validation was performed on a single-node local k3s/WSL2 environment and should not be treated as evidence of production-scale Kubernetes performance.
- The Kyverno webhook timeout was increased to 60 seconds to accommodate attestation verification latency observed in the local environment. A production deployment should establish an appropriate timeout through measured registry, transparency-log, and admission-controller performance.
- The local TruffleHog pre-commit hook currently uses the repository's Windows amd64 binary. A portable cross-platform hook implementation would be preferable for teams using different developer environments.

### Tools & Technologies

`k3s` `WSL2` `Kubernetes` `Kyverno` `Cosign` `Sigstore` `CycloneDX` `Syft` `GitHub Actions` `GHCR` `TruffleHog` `pre-commit`

🔗 [View Phase 2 Kubernetes Admission Control, SBOM Attestation & Secret Scanning ](https://docs.google.com/document/d/1Dll4HMlT7S1ud3dQH-0B2lTO5RuwNGLD/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

## Phase 1 — Enterprise DevSecOps Pipeline & Container Supply Chain Security Engine

Designed and implemented an enterprise-style automated security pipeline for containerized applications.

The project applies security controls from development through container build, software supply-chain analysis, image signing, and deployment authorization.

### Key Activities

- Created a multi-service Python container application.
- Containerized API and worker services.
- Implemented automated Python SAST using Bandit.
- Implemented full Git-history secret scanning using TruffleHog.
- Created OPA/Rego security policies.
- Enforced Kubernetes security requirements.
- Enforced Dockerfile security requirements.
- Added centralized pre-commit policy checks using Conftest.
- Generated CycloneDX Software Bill of Materials (SBOMs) using Syft.
- Verified Python dependencies and container base-image packages in the SBOM.
- Scanned SBOMs for known vulnerabilities using Grype.
- Implemented a HIGH/CRITICAL vulnerability security gate for findings with known fixes.
- Published security-approved container images to GitHub Container Registry.
- Implemented keyless container image signing using Cosign/Sigstore.
- Verified signed images using immutable SHA-256 digests.
- Implemented a signed-image deployment authorization gate.
- Tested the deployment gate using an intentionally unsigned image.
- Confirmed that unsigned images could not pass signature verification.
- Configured GitHub Actions OIDC authentication with AWS IAM.
- Verified temporary AWS credential generation without storing long-lived AWS access keys.

### Tools & Technologies

`GitHub Actions` `Docker` `Bandit` `TruffleHog` `OPA` `Rego` `Conftest` `Syft` `CycloneDX` `Grype` `GHCR` `Cosign` `Sigstore` `AWS IAM` `OIDC` `Kubernetes`

🔗 [View Enterprise DevSecOps Phase 1 Project ](https://docs.google.com/document/d/1ODbjnt8f5GdSkER5ngmTdgwZR2VR4kTB/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---

# 1. Python Source Code Security & CI/CD Automation

This project started with a security assessment of a Python Flask application and progressively developed into an automated Shift-Left security pipeline.

The project was completed across five phases, with each phase introducing additional security controls and automation.


## Phase 5 — Security Automation Enhancements

Extended the security automation with dependency management, framework-specific security policies, secret scanning, and CI/CD workflow improvements.

### Key Activities

- Configured Dependabot for automated dependency monitoring.
- Automated GitHub Actions dependency updates.
- Automated Python dependency monitoring.
- Preserved immutable SHA pinning during automated Actions updates.
- Expanded custom Semgrep policies for Flask/web security.
- Added detection for wildcard CORS configuration.
- Added detection for disabled CSRF protection.
- Added detection for unsafe raw SQL construction.
- Added detection for Flask debug mode.
- Integrated pre-commit secret scanning using detect-secrets.
- Verified secret detection using a controlled fake credential.
- Cleaned up superseded CI/CD workflows.

### Tools & Technologies

`Dependabot` `Semgrep` `detect-secrets` `Pre-Commit` `GitHub Actions` `Python` `Flask`

🔗 [View Phase 5 Project](https://docs.google.com/document/d/19rKBinuTWfiKq4vU0B_OZ50iFDCLDMUC/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---

## Phase 4 — Supply Chain Hardening & Custom Security Policies

Hardened the existing CI/CD security pipeline and introduced organization-specific security policies and local Shift-Left security controls.

### Key Activities

- Replaced mutable GitHub Actions version tags with immutable commit SHAs.
- Reduced GitHub Actions supply-chain risk.
- Created custom Semgrep security policies.
- Added detection for unsafe `eval()` usage.
- Added detection for unsafe `exec()` usage.
- Added detection for credential-related logging.
- Added detection for insecure random generation.
- Implemented local pre-commit security checks.
- Integrated Bandit and Semgrep into the pre-commit workflow.
- Validated the hardened pipeline through GitHub Actions.

### Tools & Technologies

`GitHub Actions` `Semgrep` `Bandit` `Pre-Commit` `Supply Chain Security` `Policy-as-Code`

🔗 [View Phase 4 Project](https://docs.google.com/document/d/18zj3tJRvWSfn0dxFyTkfHtFSiUrKK6PM/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---

## Phase 3 — Deep SAST, SCA & GitHub SARIF Integration

Expanded the security pipeline from a single SAST tool into a multi-tool application-security workflow.

### Key Activities

- Integrated Semgrep alongside Bandit.
- Added Software Composition Analysis using pip-audit.
- Generated Bandit and Semgrep results in SARIF format.
- Integrated security findings with GitHub Code Scanning.
- Added Python and OWASP-oriented Semgrep rules.
- Scanned Python dependencies for known vulnerabilities.
- Maintained automated security gates in CI/CD.
- Validated the complete workflow through a pull request.

### Tools & Technologies

`Bandit` `Semgrep` `pip-audit` `SARIF` `GitHub Code Scanning` `SAST` `SCA` `GitHub Actions`

🔗 [View Phase 3 Project](https://docs.google.com/document/d/1TJS_NbyISTUwphPO-TzeyK2_-yDtgkHW/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---

## Phase 2 — CI/CD Security Automation & SAST Guardrails

Moved the security testing from a manual process into an automated GitHub Actions CI/CD pipeline.

### Key Activities

- Integrated Bandit into GitHub Actions.
- Configured automated SAST on pushes and pull requests.
- Implemented a blocking security gate.
- Tested the pipeline against the vulnerable baseline application.
- Confirmed that insecure code caused the pipeline to fail.
- Remediated the identified security issues.
- Verified the remediated application through a pull request.
- Generated Bandit security reports as workflow artifacts.

### Tools & Technologies

`Git` `GitHub` `GitHub Actions` `Python` `Bandit` `CI/CD` `SAST`

🔗 [View Phase 2 Project](https://docs.google.com/document/d/1jtouyCqhDDJJgtvIhMuXo_TZEcqe0cbt/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---
## Phase 1 — Python Source Code Security Audit

Performed static analysis and manual source-code review of a Python Flask application.

### Key Activities

- Performed Python SAST using Bandit.
- Conducted manual source-code security review.
- Identified six security findings.
- Investigated SQL Injection risk.
- Investigated OS Command Injection.
- Identified weak MD5 password hashing.
- Reviewed hardcoded secrets and insecure Flask configuration.
- Documented remediation recommendations.

### Tools & Technologies

`Python` `Flask` `Bandit` `SAST` `OWASP`

🔗 [View Phase 1 Project](https://docs.google.com/document/d/1LuoU0R_oLNwzCabguDPLGto5_HtA2GnU/edit?usp=sharing&ouid=117891865848714392423&rtpof=true&sd=true)

---

## About This Repository

This repository serves as a structured record of selected technical tasks and security projects completed during my time with **Bincom Dev Center**.

Each project link provides additional technical details, implementation evidence, security controls, and documentation.

The projects are maintained as part of my practical cybersecurity and DevSecOps portfolio.

---

**Victory Idama**  
Cybersecurity | SOC | Cloud Security | DevSecOps
