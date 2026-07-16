# 28. Cloud Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Cloud" category). Covers testing cloud-native/containerized apps, IaC validation, multi-region/availability testing, chaos engineering, and cloud cost-aware testing.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What is cloud testing and how does it differ from testing a traditional on-prem application?

**Answer:** Cloud testing validates applications built for and deployed on cloud infrastructure (AWS/Azure/GCP), which introduces testing concerns beyond traditional on-prem apps: **elasticity/auto-scaling** (does the app actually scale out/in correctly under load), **multi-tenancy** (is one customer's data/performance properly isolated from another's on shared infrastructure), **managed service dependency behavior** (a managed DB/queue's specific failure modes and SLAs), **geographic distribution** (multi-region latency/failover), and **infrastructure-as-code correctness** (the environment itself is defined in code and can have bugs, unlike a traditional statically-provisioned on-prem server).

---

### 2. What is a container and how does testing differ for containerized vs traditional deployments?

**Answer:** A container packages an application with its dependencies into a portable, isolated runtime unit (Docker being the dominant implementation) that runs consistently across environments. Testing implications: **environment parity** — since the same container image runs in dev/test/prod, "works on my machine" discrepancies from environment drift are largely eliminated, which itself becomes a testable property (verify the exact same image is promoted through environments, not rebuilt per-stage). Testing also needs to cover **container-specific concerns**: image build correctness, resource limits (does the app behave correctly when it hits its configured CPU/memory limit rather than assuming unlimited host resources), and startup/health-check behavior (does the container correctly report readiness/liveness for orchestration to route traffic to it only when actually ready).

---

### 3. What is Infrastructure as Code (IaC) and why would you test it?

**Answer:** IaC (Terraform, CloudFormation, Pulumi, ARM/Bicep) defines infrastructure (servers, networking, permissions) as version-controlled code rather than manual console clicks. It's tested because it's still code that can have bugs: a misconfigured security group opening an unintended port, an IAM policy granting broader permissions than intended, a resource dependency ordering bug. Testing approaches: **plan/dry-run review** (Terraform `plan` reviewed before `apply`, showing exactly what will change), **policy-as-code scanning** (tools like Checkov, tfsec, Open Policy Agent scanning IaC definitions for known misconfiguration patterns before deploy), and **post-apply validation** (confirming the actually-provisioned infrastructure matches the intended state, catching configuration drift from manual out-of-band changes).

---

### 4. What are the main cloud service models and how does testing scope change across them?

**Answer:**
- **IaaS** (Infrastructure as a Service — raw VMs/networking, e.g. EC2) — you're responsible for testing everything above the hardware layer: OS, runtime, app.
- **PaaS** (Platform as a Service — e.g. Elastic Beanstalk, App Engine, Heroku) — the platform manages the runtime/OS; testing focuses on app-level behavior and platform-specific configuration (scaling rules, environment variables) rather than infrastructure.
- **SaaS** (Software as a Service — a fully managed application, e.g. Salesforce) — testing is typically limited to configuration/customization and integration points, since you don't control the underlying app code at all.
- **FaaS/Serverless** (Lambda, Cloud Functions) — testing focuses on function-level behavior, cold-start latency, and event-trigger correctness (see Q10), since there's no traditional server/container lifecycle to test at all.
Understanding this spectrum matters for scoping what's actually testable/your responsibility vs the cloud provider's, per the shared responsibility model (Q6).

---

### 5. What is auto-scaling and what would you test about it?

**Answer:** Auto-scaling automatically adds/removes compute capacity based on defined metrics (CPU utilization, request count, custom metrics). Testing:
- **Scale-out triggers correctly** under load — generate sustained load crossing the configured threshold and verify new instances are provisioned and correctly begin receiving traffic (health-checked and added to the load balancer, not just spun up but unreachable).
- **Scale-out speed vs actual need** — measure how long it takes from threshold breach to new capacity actually serving traffic, since a slow scale-out (per Performance Testing guide Q15) can mean the system still suffers degraded performance during the provisioning lag even though scaling "worked" eventually.
- **Scale-in doesn't drop in-flight requests** — verify graceful connection draining when an instance is terminated during scale-in, rather than abruptly killing connections mid-request.
- **Scale-in doesn't happen too aggressively/flappingly** — verify cooldown periods prevent rapid scale-out/scale-in oscillation under a metric hovering right at the threshold.

---

### 6. What is the "shared responsibility model" and why does it matter for cloud security testing?

**Answer:** Cloud providers are responsible for security *of* the cloud (physical infrastructure, hypervisor, managed service internals); customers are responsible for security *in* the cloud (their own configuration, IAM policies, application code, data). This directly scopes what a testing team should actually be validating — e.g. you don't test AWS's own data center physical security, but you absolutely should test your own S3 bucket permissions, IAM role scoping, and security group rules, since misconfiguration on the customer side (not a provider vulnerability) is the overwhelmingly dominant cause of real-world cloud security incidents.

---

## MEDIUM

### 7. How do you test container health checks and readiness/liveness probes (e.g. in Kubernetes)?

**Answer:** **Liveness probe** — determines if a container is still alive; failing it causes the orchestrator to restart the container. **Readiness probe** — determines if a container is ready to receive traffic; failing it removes the pod from load-balancer routing without restarting it. Testing:
- Verify the readiness endpoint correctly returns not-ready during actual startup (e.g. while a cache is warming or a DB connection pool is initializing) — a common bug is a readiness probe that returns 200 immediately on process start, before the app can actually serve real requests correctly, causing traffic to route to a not-actually-ready pod.
- Simulate a genuine unhealthy state (kill a critical dependency connection) and verify the liveness/readiness probe correctly reflects it, triggering the orchestrator's expected remediation (restart or traffic removal) rather than the probe naively returning healthy regardless of actual internal state.
- Test probe timing/threshold tuning — too aggressive (a probe failing on a momentary GC pause, causing unnecessary restarts) vs too lax (a genuinely stuck container not detected for too long) — both are real, testable misconfigurations.

---

### 8. How do you test multi-region deployments and failover?

**Answer:**
- **Regional failover testing** — simulate a full region becoming unavailable (via DNS/traffic manager configuration, or an actual controlled failover drill) and verify traffic correctly reroutes to a healthy region within an acceptable RTO (Recovery Time Objective), and that failed-over traffic behaves correctly (not just "responds," but has access to correctly-replicated data — ties to Database Testing guide Q17 on replication/consistency).
- **Data residency/compliance testing** — for regions with data residency requirements (e.g. EU data must stay in EU regions), verify data is actually stored/processed only in the compliant region, not just configured to be — an audit-style verification, not just a functional one.
- **Latency-based routing correctness** — verify users are actually routed to their geographically nearest/lowest-latency healthy region under normal conditions, not just during failover.
- **Split-brain/partial-failure scenarios** — test a degraded-but-not-fully-down region (e.g. one AZ down within a region) separately from full-region failure, since partial failures often have subtler, harder-to-detect failure modes than a clean full outage.

---

### 9. How do you approach testing cloud cost/resource efficiency as part of a QA practice — is that a testing concern?

**Answer:** Yes, increasingly considered a legitimate testing/engineering concern ("FinOps" as a discipline) alongside pure functional correctness:
- **Resource right-sizing validation** — verify auto-scaling/instance-sizing configuration doesn't provision meaningfully more capacity than actually needed under realistic load (over-provisioning is a correctness-adjacent cost bug, not just a finance concern).
- **Idle/orphaned resource detection** — test/environment provisioning (especially ephemeral per-PR environments, CI/CD guide Q8) should have reliable teardown; a testing practice that spins up cloud resources per test run but has unreliable cleanup silently accumulates real ongoing cost — worth an explicit automated audit/cleanup job, not just trust that teardown scripts always succeed.
- **Cost regression testing** — for cost-sensitive architectures, track infrastructure cost trends the same way you'd track performance metric trends (Performance Testing guide Q12), flagging an unexpected cost jump correlated with a specific deploy as worth investigating, similar in spirit to a performance regression.

---

## HARD

### 10. How do you test serverless (FaaS) functions, and what unique challenges does the serverless execution model introduce?

**Answer:**
- **Cold start testing** — serverless functions can have significant latency on a "cold" invocation (no warm instance available) vs a "warm" one; test and report both distinctly, since a p95 latency number blending cold and warm invocations misrepresents the real user-facing tail latency, especially for infrequently-invoked functions where cold starts are proportionally more common.
- **Event-trigger correctness per trigger type** — a function triggered by an HTTP API Gateway request behaves differently from one triggered by a queue message or a storage event; each trigger type has its own event payload shape and retry/failure semantics that need dedicated tests (e.g. does the function handle a malformed/unexpected event payload shape gracefully, given that event sources are sometimes outside your direct control).
- **Idempotency under at-least-once delivery** — many event sources (SQS, EventBridge) guarantee at-least-once, not exactly-once, delivery; test that duplicate event delivery doesn't cause duplicate side effects (ties directly to the idempotency-key testing pattern from API Testing guide Q33).
- **Timeout and resource-limit behavior** — verify the function's behavior when it approaches its configured timeout/memory limit (does it fail cleanly with a clear error, or get killed mid-operation leaving partial/inconsistent state) — test deliberately at the boundary, not just under normal fast execution.
- **Local emulation gaps vs real cloud behavior** — tools like AWS SAM Local/LocalStack enable fast local testing without deploying, but don't perfectly replicate real cloud networking, IAM permission enforcement, or true cold-start behavior; a mature strategy uses local emulation for fast iteration but validates final behavior against a real (non-production) cloud environment before release, rather than trusting local emulation as fully equivalent.

---

### 11. What is chaos engineering and how would you introduce it into a testing strategy responsibly?

**Answer:** Chaos engineering deliberately injects real failures (killing an instance, adding network latency, exhausting a resource) into a system — ideally in production or a production-like environment — to verify the system's actual resilience matches its assumed/designed resilience, rather than trusting untested failure-handling code paths. Responsible introduction:
- **Start in non-production, then graduate deliberately** — begin chaos experiments in staging/pre-prod to validate the experiment tooling itself and build confidence before ever running against production, where a genuine chaos experiment mistake has real user impact.
- **Small, reversible blast radius first** — target a single instance/small percentage of traffic, with an immediate, tested "abort" mechanism, before ever considering wider-blast-radius experiments.
- **Have a clear hypothesis per experiment** — "if we kill this instance, traffic should reroute within 30 seconds with zero failed requests" — a chaos experiment without a specific, falsifiable hypothesis is just random destruction, not a test; the goal is validating (or disproving) a specific resilience assumption.
- **Schedule and communicate experiments to relevant teams** (especially early on) so a chaos-induced incident isn't mistaken for and responded to as a real unplanned outage, wasting on-call effort — as the practice matures, some organizations do move toward genuinely unannounced game-day exercises, but that's an advanced/later stage, not a starting point.
- **Feed findings back into actual fixes** — the point of chaos engineering is discovering real gaps between assumed and actual resilience; an experiment that surfaces a gap (auto-scaling too slow, retry logic causing a cascading failure) should result in a tracked fix, not just a one-off interesting finding that's never acted on.

---

## EXPERT

### 12. Design a resilience/reliability testing strategy for a multi-cloud or hybrid-cloud architecture (e.g. primary workload on AWS with DR on Azure, or workloads deliberately split across providers to avoid vendor lock-in) — what unique testing challenges does spanning providers introduce?

**Answer:**
- **Cross-provider failover testing is fundamentally harder to rehearse realistically than same-provider multi-region failover** (Q8) — different providers have different networking models, IAM/identity systems, and managed service behaviors, so a failover isn't just "redirect traffic," it often means the failed-over workload is running against genuinely different infrastructure primitives; test the *actual* cross-provider failover path end-to-end (not just assume that if each side works independently, failover between them works), including whether data replicated cross-provider is actually consistent and available at failover time.
- **Configuration drift between environments is a much larger risk multi-cloud** — IaC (Q3) written for one provider doesn't directly translate to another; if the DR environment's IaC is maintained separately (common, since each provider has its own IaC idioms), it can silently drift out of parity with the primary environment's actual configuration over time; a periodic automated parity-check comparing effective configuration (not just IaC source, which can itself have provider-specific structural differences) between primary and DR environments is necessary to catch this drift before an actual failover is needed and fails due to unnoticed divergence.
- **Identity and access model differences** — testing must explicitly validate that failed-over workloads have correctly equivalent (not just "present") permissions in the secondary provider's entirely different IAM system, since a subtle permission gap discovered only during a real failover (rather than a rehearsed one) turns a resilience event into a compounding incident.
- **Network latency/data-transfer cost realities in testing itself** — realistic chaos/failover testing across providers incurs real cross-cloud data transfer costs and latency characteristics that same-provider multi-region testing doesn't; budget and design the testing cadence accordingly (full-scale cross-provider failover drills are expensive enough to warrant scheduled, less-frequent execution — e.g. quarterly game days — rather than being casually re-run per release).
- **Vendor-specific behavior under failure is genuinely different, not just cosmetically different** — e.g. each provider's managed database service has its own specific replication lag characteristics, failover time SLAs, and consistency guarantees; a resilience test plan needs distinct, provider-specific hypotheses and success criteria per leg of the architecture, not a single generic "does failover work" test applied uniformly, since genuinely different failure/recovery behavior per provider is the whole point of testing this scenario rather than assuming symmetry.
- **Organizational/on-call readiness testing, not just technical** — a real cross-provider failover event requires on-call staff comfortable operating in both providers' consoles/tooling under pressure; a full resilience testing strategy at this scale includes game-day exercises validating the *human* response process (runbooks, escalation, tooling access) alongside the technical failover mechanics, since a technically successful automated failover that no one on-call knows how to verify/operate in the unfamiliar provider's environment isn't actually a fully tested resilience story.