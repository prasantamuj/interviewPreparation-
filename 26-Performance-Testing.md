# 26. Performance Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Performance" category). Covers load/stress/soak/spike testing, key metrics, tooling (JMeter/k6/Gatling), bottleneck analysis, and performance testing in CI.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What is performance testing and what are its main sub-types?

**Answer:** Performance testing evaluates how a system behaves under expected and extreme conditions — speed, scalability, and stability. Sub-types:
- **Load testing** — expected/normal traffic levels, verifying the system meets SLAs under realistic usage.
- **Stress testing** — pushing beyond expected capacity to find the breaking point and how the system fails (gracefully vs catastrophically).
- **Spike testing** — sudden, sharp traffic increase (e.g. a flash sale) to verify the system handles rapid scaling, not just gradual ramps.
- **Soak/endurance testing** — sustained load over an extended period (hours/days) to catch issues that only appear over time (memory leaks, connection pool exhaustion, log/disk fill-up).
- **Scalability testing** — measuring how performance changes as resources (servers, instances) are added, to validate horizontal/vertical scaling actually helps.

---

### 2. What are the key metrics you'd measure in a performance test?

**Answer:**
- **Response time / latency** — often reported as percentiles (p50/median, p95, p99), not just average, since averages hide tail latency that affects a meaningful fraction of real users.
- **Throughput** — requests/transactions processed per second/minute.
- **Error rate** — percentage of failed requests under load.
- **Concurrency/active users** — how many simultaneous users/connections the system is handling at a given point.
- **Resource utilization** — CPU, memory, disk I/O, network on the server side, correlated against the above to explain *why* a bottleneck occurs, not just that it did.
- **Apdex score** (optional) — a single composite satisfaction metric bucketing response times into satisfied/tolerating/frustrated ranges.

---

### 3. Why measure p95/p99 latency instead of average response time?

**Answer:** Average can look fine while a meaningful share of real users have a bad experience — e.g. an average of 200ms could hide a distribution where 90% of requests are 100ms but 5% take 3 seconds; the average masks this entirely. p95 (95th percentile) tells you "95% of requests were faster than this value" — directly answering "how bad is the tail experience," which matters because slow outliers often correlate with specific problematic conditions (a cold cache, a particular query path, a specific server under load) worth investigating rather than being averaged away and ignored.

---

### 4. What tools have you used for performance testing?

**Answer:** **JMeter** — mature, GUI + scriptable, broad protocol support (HTTP, JDBC, JMS, etc.), Java-based, can be heavy on resources for very high load without careful non-GUI/distributed configuration. **k6** — modern, JavaScript-based scripting, developer/CI-friendly, lightweight, good cloud-native/CI integration. **Gatling** — Scala-based DSL, high-performance async engine, strong reporting, popular for teams already in the JVM ecosystem. **Locust** — Python-based, code-first test definition, good for teams preferring Python. Choice often comes down to team language preference, CI integration needs, and required protocol support beyond plain HTTP.

---

### 5. What is the difference between a virtual user and a thread in a load testing tool?

**Answer:** A **virtual user (VU)** simulates one real user's behavior — following a realistic sequence of requests (login, browse, checkout) with think-time between steps, mirroring an actual user session. A **thread** is the underlying execution mechanism the tool uses to run VUs concurrently (in JMeter specifically, "threads" and "virtual users" are used almost intercheangeably in the UI). The key conceptual point: a good load test models realistic user *behavior* (varied paths, think-time, session persistence) rather than just blasting the same single request as fast as possible, since the latter measures raw server throughput but not realistic production-like load patterns.

---

### 6. What is "think time" and why include it in a load test script?

**Answer:** Think time simulates the pause a real user takes between actions (reading a page, filling a form) rather than firing requests as fast as technically possible. Omitting think time produces an unrealistically aggressive load profile that doesn't represent real traffic patterns and can produce misleading results — either underestimating how many real concurrent users the system can actually support (since real users generate much lower request rate per user than a think-time-less script), or focusing load in a way that doesn't match production's actual request distribution across endpoints.

---

### 7. What is a baseline in performance testing and why establish one?

**Answer:** A baseline is a recorded set of performance metrics from a known-good/current state, used as the reference point for detecting regressions in future test runs (or comparing before/after an optimization). Without a baseline, "is 450ms p95 good or bad?" has no answer — a baseline turns performance testing from a one-off snapshot into an ongoing regression-detection practice, since each new run is compared against it rather than judged on an assumed absolute threshold. Baselines should be refreshed deliberately (e.g. after an intentional architecture change) rather than silently drifting, or regression detection loses its meaning.

---

## MEDIUM

### 8. Write a basic k6 load test script and explain its structure.

**Answer:**
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
    stages: [
        { duration: '2m', target: 50 },   // ramp up to 50 VUs
        { duration: '5m', target: 50 },   // hold at 50 VUs
        { duration: '2m', target: 0 },    // ramp down
    ],
    thresholds: {
        http_req_duration: ['p(95)<500'],  // fail the test if p95 > 500ms
        http_req_failed: ['rate<0.01'],    // fail if error rate > 1%
    },
};

export default function () {
    const res = http.get('https://api.example.com/products');
    check(res, { 'status is 200': (r) => r.status === 200 });
    sleep(1); // think time
}
```
Structure: `options` defines the load profile (ramp-up/hold/ramp-down stages) and **thresholds** — pass/fail criteria baked directly into the script, so a k6 run exits non-zero automatically if SLAs are violated, making it CI-gateable without extra glue code. The default-exported function is what each virtual user executes repeatedly for the test's duration.

---

### 9. How do you design a realistic load test scenario rather than just hammering one endpoint?

**Answer:**
- **Model real user journeys**, not isolated endpoint calls — a realistic scenario chains requests the way an actual user session would (browse → search → view product → add to cart → checkout), with appropriate think-time between steps, using tools' session/scenario features (k6 scenarios, JMeter Thread Groups with Transaction Controllers).
- **Weight scenarios by real traffic proportion** — if analytics show 70% of traffic is browsing and 10% is checkout, the load test's virtual user mix should reflect that ratio, not treat every user journey as equally likely, since testing only the checkout flow at 100% concurrency doesn't represent real production load distribution.
- **Realistic test data variety** — use varied product IDs/search terms/user accounts across virtual users rather than every VU hitting the exact same record, which can produce artificially good (single-record caching) or artificially bad (lock contention on one row) results that don't represent real distributed load.
- **Ramp-up patterns matching real traffic** — a gradual ramp for typical daily traffic growth vs a sharp spike for flash-sale/marketing-event scenarios (Q1's spike testing) — the ramp shape itself is a meaningful test parameter, not just the final target concurrency.

---

### 10. How do you identify the bottleneck when a load test shows degraded response times — what's your triage approach?

**Answer:**
1. **Correlate client-side timing with server-side resource metrics** at the same timestamp — CPU, memory, disk I/O, DB connection pool utilization, GC pause frequency/duration (for JVM-based services) — a spike in response time lining up with CPU saturation points to compute-bound bottleneck; lining up with DB connection pool exhaustion points elsewhere entirely.
2. **Check for a single dependent-service bottleneck vs a systemic one** — if only requests touching a specific downstream dependency degrade (e.g. a third-party payment gateway call) while others stay fast, the bottleneck is localized, not a general capacity issue.
3. **Distinguish queueing/contention from raw compute** — response time increasing non-linearly as concurrency rises (rather than staying flat until a cliff) often indicates queueing/lock contention (e.g. a connection pool too small for the concurrency level) rather than the underlying work itself getting slower.
4. **APM/distributed tracing** — for a multi-service architecture, tracing (e.g. via OpenTelemetry, Datadog APM) pinpoints which specific service/call in a request's chain is consuming the time, rather than guessing from aggregate metrics alone.
5. **Reproduce at smaller scale with profiling enabled** — full production-scale load tests often can't run with heavy profiling overhead; reproduce the specific slow path at lower load with a profiler attached to get fine-grained (function/query-level) attribution once the broad bottleneck area is narrowed down.

---

### 11. How do you performance-test an API that depends on third-party services you don't control?

**Answer:**
- **Isolate your own system's performance from the third party's** by stubbing/mocking the third-party call with a configurable simulated latency (matching its typical real-world response time) during your load test, so your results measure your own system's behavior under load, not the third party's variable availability.
- **Separately test your system's resilience to third-party slowness/failure** — inject deliberately slow or failing responses from the stub and verify your system's timeout/circuit-breaker/fallback behavior holds up under load (does a slow third-party call correctly time out and free the connection/thread, or does it cause requests to pile up and exhaust your own resource pool — a classic cascading failure pattern).
- **Respect the third party's own rate limits/ToS during any testing that does hit their real endpoint** — never load-test a real third-party production API without their explicit sandbox/test environment and permission, since that's effectively an unauthorized load/stress test against someone else's system.

---

### 12. How do you integrate performance testing into CI/CD without every PR needing a full-scale load test?

**Answer:**
- **Lightweight performance smoke checks per PR** — a short, low-concurrency run asserting no gross regression against the established baseline (Q7) on a small set of critical endpoints, fast enough to run per-commit.
- **Full-scale load/stress/soak tests on a scheduled cadence** (nightly or pre-release), not per-PR, since realistic-scale load tests take significant time and infrastructure cost that doesn't fit a fast per-commit gate (mirrors the CI/CD guide's general fast-gate vs scheduled-full-suite split, Q5 there).
- **Trend tracking over time, not just pass/fail per run** — store historical results and alert on a gradually worsening trend (e.g. p95 creeping up 5% per week) even if each individual run still passes its absolute threshold, since gradual regressions can silently compound past a real user-facing threshold if only judged run-by-run against a static bar.
- **Environment consistency for comparable results** — performance test results are only meaningful compared against a consistent environment (same instance sizing, same data volume); running against inconsistent/shared, noisy-neighbor CI infrastructure produces results too noisy to trust for regression detection, so a dedicated, isolated performance test environment is usually a worthwhile investment once this becomes a serious practice.

---

## HARD

### 13. Design a soak (endurance) test and describe specific failure modes it's meant to catch that a short load test wouldn't.

**Answer:** Run sustained moderate load (not peak stress) for an extended duration (many hours to multiple days), specifically watching for:
- **Memory leaks** — gradually increasing memory usage that a short test wouldn't show (a leak of a few KB per request is invisible over 10 minutes but catastrophic over 48 hours) — track memory usage trend over the full soak duration, not just a snapshot.
- **Connection/resource pool exhaustion from leaked connections** — a code path that occasionally fails to release a DB connection/file handle back to its pool accumulates slowly; a soak test surfaces the eventual pool exhaustion that a short test's smaller total request count never reaches.
- **Log/disk fill-up** — verbose logging or temp file accumulation that fills disk over time, eventually causing failures unrelated to the actual application logic under test but very real in production.
- **Performance degradation from data growth during the test itself** — if the test also writes data (not purely read-only), growing table sizes over the soak duration can reveal query performance that degrades as data volume grows within the test window itself, not just a fixed pre-seeded dataset.
- **Certificate/token expiry during long-running connections** — a long-lived session/connection whose auth token expires mid-soak should be handled (refreshed) gracefully; a short test would never run long enough to hit this at all.
- **Garbage collection pattern changes over time** (for GC'd runtimes) — a young-generation-heavy workload can shift into more frequent/longer full GC pauses as fragmentation accumulates over a long run, degrading tail latency progressively rather than immediately.

---

### 14. How would you performance-test a system with caching layers (CDN, application cache, DB query cache) to get meaningful, representative results?

**Answer:**
- **Explicitly test both cold and warm cache states as separate scenarios** — a cold-cache load test (first requests, cache empty) represents worst-case/post-deploy behavior; a warm-cache test represents steady-state; reporting only one without labeling which produces a misleading picture (e.g. reporting only warm-cache numbers as "the" performance profile hides a potentially bad cold-start experience after every deploy).
- **Realistic cache hit-rate modeling in the test's data access pattern** — if real traffic has an 80/20 access pattern (a small hot set of records accessed frequently, most all cache hits, versus a long tail of rarely-accessed records mostly cache misses), the load test's request distribution across test data should mirror this, not use perfectly uniform random access which produces an artificially low, unrepresentative hit rate.
- **Cache invalidation storms** — deliberately test the scenario where a cache is invalidated/expires for many keys simultaneously (e.g. a scheduled cache-wide TTL expiry, or a deploy that flushes cache) under concurrent load, verifying the resulting "thundering herd" of cache-miss requests hitting the backend simultaneously doesn't overwhelm the origin (a well-designed system uses request coalescing/locking so only one request repopulates a given cache key while concurrent requests for the same key wait, rather than all of them hitting the DB redundantly).
- **CDN-layer testing separately from origin** — test cache-hit responses served entirely from CDN edge nodes (measuring edge latency, testing from geographically distributed load-generation points if the user base is global) distinctly from origin-server load testing, since these represent genuinely different infrastructure and bottleneck profiles.

---

## EXPERT

### 15. Your production system passed all load/stress/soak tests pre-launch, but experienced a severe outage under real Black-Friday-scale traffic that was within the tested capacity numbers. How do you investigate the gap between test results and reality, and redesign the testing approach?

**Answer:**
- **Audit the load test's traffic *pattern* fidelity, not just its peak number** — a common gap is that pre-launch tests validate a target *concurrency number* but not the *shape* of real event traffic (a Black Friday spike often isn't a smooth ramp to peak — it can be a sudden, coordinated spike as a marketing email/notification goes out to millions simultaneously) — re-examine whether the test's ramp profile actually matched the real spike shape, since a system that handles a 10-minute ramp to X concurrent users can behave very differently facing the same X arriving in 30 seconds.
- **Check for untested cross-cutting real-world factors** — real traffic includes bot/scraper load, retry storms from client-side timeouts under load (a slow response triggers client retries, compounding the load exactly when the system is already struggling — a feedback loop rarely modeled in a synthetic test script), and geographically distributed traffic hitting CDN/regional infrastructure unevenly, none of which a single synthetic load-generation profile necessarily captures.
- **Investigate dependency-level bottlenecks invisible in isolated testing** — pre-launch load tests often run against the target system somewhat in isolation; verify whether a shared downstream dependency (a shared DB, a third-party payment processor, a shared rate-limited internal API) became the actual bottleneck at real scale in a way that wasn't exercised because the pre-launch test's downstream dependencies were stubbed/lighter-weight or simply not under the same simultaneous real-world load from *other* systems competing for the same shared resource.
- **Re-examine whether tested capacity included realistic safety margin** — "passed at exactly the target number" leaves zero headroom for any estimation error in the target itself; redesign future capacity testing to validate meaningfully above the projected peak (with a defined safety margin, e.g. 1.5-2x projected peak) specifically because event-driven traffic projections carry real forecasting uncertainty that a testing plan should explicitly buffer against, not treat the projected number as exact.
- **Build in a real production canary/gradual-exposure safety net for predictable high-traffic events**, not relying purely on pre-event synthetic testing as the sole confidence source — e.g. staged marketing send-out timing (not blasting a notification to 100% of users simultaneously), feature flags to shed non-critical load automatically under detected strain (graceful degradation — disable a recommendation engine call, serve a simpler cached page — rather than an all-or-nothing collapse), and real-time monitoring-driven auto-scaling validated specifically for its reaction *speed* under a sudden spike (auto-scaling that takes 5 minutes to provision new capacity doesn't help against a 30-second spike, a mismatch a pre-launch load test with a gradual ramp would never surface as a problem at all).
- **Institutionalize the finding** — feed this specific gap explicitly back into the load testing playbook/checklist for all future high-traffic-event preparation, per the general principle (echoed across this guide) that production incidents are the most valuable input for evolving what a test suite actually covers, not just a one-time postmortem action item that fades from institutional memory.