# 44. Performance Testing with JMeter & k6 — Interview Guide & Demonstration



---

# Part 1 — JMeter: Fundamentals & Interview Q&A

### 1. What is Apache JMeter, and what protocols does it support?

**Answer:** JMeter is a free, open-source, Java-based load testing tool from the Apache Software Foundation, originally built for testing web applications but extended (via plugins/samplers) to support HTTP/HTTPS, SOAP/REST, FTP, JDBC (database), JMS, LDAP, TCP, and more. It's GUI-driven for test *design* but explicitly recommended to run in **non-GUI/CLI mode** for actual load generation (Q9) — the GUI itself consumes significant resources that skew results if used during a real load run.

---

### 2. What is a Thread Group, and what do its three core settings mean?

**Answer:** The Thread Group is the root container defining *how many virtual users* to simulate and *how they ramp up* — every sampler/logic inside it is what each simulated user executes.
- **Number of Threads (users)** — how many concurrent virtual users to simulate.
- **Ramp-up Period (seconds)** — how long JMeter takes to start *all* threads — e.g. 50 threads over a 100-second ramp-up starts one new thread every 2 seconds, avoiding an unrealistic instant spike (directly relevant to Performance Testing guide file 26 Q1's spike-vs-gradual-ramp distinction).
- **Loop Count** — how many times each thread repeats its set of requests (or `Infinite`, typically combined with a separate duration-based scheduler for a fixed-duration run rather than a fixed-iteration-count run).

---

### 3. What is a Sampler, and what's the most commonly used one?

**Answer:** A Sampler sends an actual request to the server under test and captures the response — the "action" a virtual user performs. The **HTTP Request** sampler (method, path, parameters, body) is the most commonly used, since most performance testing in interviews/practice targets web/API endpoints; other samplers exist for JDBC, FTP, TCP, etc.

---

### 4. What are Listeners, and why are they discouraged during an actual load test run?

**Answer:** Listeners collect and display results — **View Results Tree** (full request/response detail per sample, invaluable for *debugging* a test plan), **Summary Report** and **Aggregate Report** (tabular stats — average/min/max/throughput/error % per sampler), and graphical listeners (Response Time Graph). The **View Results Tree** specifically should be **disabled during a real load run** (it stores every single request/response body in memory, which at high concurrency/volume causes JMeter itself to run out of memory and produce misleading results) — the standard practice is to use it only while building/debugging the test plan with a handful of threads, then disable/remove it before running the real load test in non-GUI mode (Q9).

---

### 5. What are Assertions, and give an example of a Response Assertion?

**Answer:** Assertions validate that a response actually meets expected criteria — turning JMeter from a pure load *generator* into an actual functional-correctness-under-load *test*. Common assertions: **Response Assertion** (check the response body/headers for expected text, or check the response code), **Duration Assertion** (fail if response time exceeds a threshold — this is what makes an SLA check a defined, first-class pass/fail criterion in the test plan itself, not just something to eyeball in the report afterward), **JSON Assertion** (validate a JSON response's structure).
```
Response Assertion configuration:
  Field to test: Response Code
  Pattern to test: 200
  -> Fails the sample if the actual response code is anything other than 200
```

---

### 6. What is a Timer, and why include "think time" in a JMeter test plan?

**Answer:** A Timer inserts a pause between requests within a thread — the **Constant Timer** (fixed delay) and **Uniform/Gaussian Random Timer** (variable, more realistic delay) are the most common. This directly implements the "think time" concept from Performance Testing guide file 26 Q6 — without a timer, JMeter fires requests as fast as technically possible, which doesn't represent real user behavior (a real user reads a page before clicking the next thing) and can produce a misleadingly aggressive, unrealistic load profile.

---

### 7. What is Correlation, and why is it essential for testing an application with dynamic session tokens?

**Answer:** Correlation extracts a **dynamic value from one response** (a session ID, a CSRF token, an auth token returned by a login call) and **feeds it into a subsequent request** — essential because a hardcoded/recorded token from an earlier test-plan-recording session will be stale/invalid by the time the load test actually runs. JMeter's extractors: **Regular Expression Extractor** (pattern-match a value out of the response body/headers), **JSON Extractor** (JSONPath-based, cleaner for JSON APIs), **XPath Extractor** (for XML responses), **Boundary Extractor** (simpler left/right-boundary-string based extraction).
```
Login response body: {"token": "abc123xyz", "userId": 42}

JSON Extractor configuration:
  Variable name: authToken
  JSONPath: $.token
  -> ${authToken} now holds "abc123xyz" and can be used in the next request's Authorization header
```

---

### 8. What is CSV Data Set Config, and how does it enable data-driven load testing?

**Answer:** Reads rows from a CSV file, one row consumed per thread iteration, letting different virtual users use different test data (different usernames, different search terms) rather than every simulated user hammering the exact same input — a more realistic load pattern (Performance Testing guide file 26 Q9's data-variety point) and necessary when testing something like login, where every thread using the exact same account could itself trigger unrelated issues (account lockout, Security Testing guide file 42 Q20).
```
users.csv:
username,password
user1,pass1
user2,pass2
user3,pass3

CSV Data Set Config:
  Filename: users.csv
  Variable Names: username,password
  Sharing mode: All threads
  -> Reference in the HTTP Request body as ${username} / ${password}
```

---

### 9. Why must JMeter be run in non-GUI mode for a real load test, and what's the command?

**Answer:** The GUI itself (rendering, listener widgets) consumes CPU/memory that competes with JMeter's own load-generation work, meaning **GUI mode results are not trustworthy for real performance numbers** — this is one of the most commonly tested "gotcha" interview questions, since it's a real, easy-to-make mistake.
```bash
jmeter -n -t test_plan.jmx -l results.jtl -e -o /path/to/html-report
```
- `-n` — non-GUI mode.
- `-t` — the test plan file.
- `-l` — output results log file (`.jtl`).
- `-e -o` — generate an HTML dashboard report from the results after the run completes.

---

### 10. What is distributed/master-slave testing in JMeter, and when is it needed?

**Answer:** A single JMeter instance on one machine can only generate so much load before the load-generating machine itself becomes the bottleneck (CPU/network-saturated), producing misleading results that reflect the load generator's limits, not the system under test's actual capacity. Distributed testing runs multiple JMeter **slave/worker** instances (each generating load) coordinated by one **master** instance that aggregates all results into one combined report — needed when the target load (e.g. 10,000 concurrent users) exceeds what one machine can realistically generate.

---

# Part 2 — JMeter: Step-by-Step Demonstration

## Building a Test Plan for a REST API GET Request

**Goal:** simulate 20 users, ramped up over 10 seconds, each calling `GET /api/products` twice, asserting a `200` response and response time under 500ms.

**Step 1 — Test Plan structure (as it appears in the JMeter GUI tree):**
```
Test Plan
└── Thread Group (Users: 20, Ramp-up: 10s, Loop Count: 2)
    ├── HTTP Request Defaults (Config Element)
    │     Server Name: api.example.com   Protocol: https
    ├── HTTP Header Manager (Config Element)
    │     Content-Type: application/json
    ├── HTTP Request (Sampler)
    │     Method: GET   Path: /api/products
    │     ├── Response Assertion — Response Code = 200
    │     └── Duration Assertion — Duration <= 500 (ms)
    ├── Constant Timer (Timer) — 1000 ms think time between iterations
    ├── View Results Tree (Listener — for debugging only, disable before real run)
    └── Summary Report (Listener)
```

**Step 2 — The underlying `.jmx` file (JMeter test plans are just XML)** — a simplified excerpt showing the HTTP Request sampler:
```xml
<HTTPSamplerProxy guiclass="HttpTestSampleGui" testname="Get Products">
  <stringProp name="HTTPSampler.domain">api.example.com</stringProp>
  <stringProp name="HTTPSampler.path">/api/products</stringProp>
  <stringProp name="HTTPSampler.method">GET</stringProp>
</HTTPSamplerProxy>
```
Knowing that `.jmx` is plain XML matters practically — it's what makes JMeter test plans diffable/reviewable in a Git-based CI/CD workflow (CI/CD guide file 21), unlike a black-box binary test artifact.

**Step 3 — Run it in non-GUI mode (Q9):**
```bash
jmeter -n -t product_load_test.jmx -l results.jtl -e -o report/
```

**Step 4 — Reading the Summary Report output:**
| Label | # Samples | Average (ms) | Min | Max | Error % | Throughput |
|---|---|---|---|---|---|---|
| Get Products | 40 | 245 | 180 | 490 | 0.00% | 8.2/sec |

**Interpretation:**
- `# Samples` = 40 → confirms 20 users × 2 loop iterations each executed correctly.
- `Average` (245ms) is well under the 500ms Duration Assertion threshold — no assertion failures.
- `Error %` = 0.00% → every Response Assertion (status 200) passed.
- `Throughput` (8.2 requests/sec) is the actual measured load the target endpoint sustained under this specific 20-user/10s-ramp-up profile — the core metric to compare against a defined SLA (Performance Testing guide file 26 Q2).

---

# Part 3 — k6: Fundamentals & Interview Q&A

### 1. What is k6, and how does its scripting model differ from JMeter's?

**Answer:** k6 (Grafana Labs) is an open-source, developer-centric load testing tool where test scripts are written in **JavaScript** (executed by a Go-based runtime, not a browser or Node.js) rather than configured through a GUI-built XML test plan. This makes k6 tests **code-first, version-controllable, and CI/CD-native** by default — a k6 script is just a `.js` file reviewable in a normal PR, whereas a JMeter `.jmx` file, while technically diffable XML, is far less human-readable in a code review. This is the single most commonly cited practical differentiator in interviews comparing the two tools.

---

### 2. What are Virtual Users (VUs) and iterations in k6?

**Answer:** A **VU** is one simulated concurrent user, running the exported default function repeatedly. An **iteration** is one complete execution of that default function by one VU. `options.vus` sets concurrency; `options.iterations` (or a time-based `duration`) controls how long/how many times the script runs.

---

### 3. What is the difference between a `check` and a `threshold` in k6?

**Answer:** A **`check`** validates a condition **per individual request/response** (like a JMeter Response Assertion) — it records pass/fail per check but does **not**, on its own, fail the overall test run. A **`threshold`** is a **pass/fail criterion for the whole test run**, evaluated against aggregated metrics (e.g. "p95 response time must be under 500ms across the entire run," "error rate must stay under 1%") — thresholds are what actually make a k6 run exit with a non-zero code (failing a CI gate) if violated, which is the mechanism that makes k6 directly CI-gateable (Performance Testing guide file 26 Q12) without any extra glue code.
```javascript
import { check } from 'k6';
import http from 'k6/http';

export default function () {
    const res = http.get('https://api.example.com/products');
    check(res, { 'status is 200': (r) => r.status === 200 }); // per-request check
}
export const options = {
    thresholds: { http_req_duration: ['p(95)<500'] }, // whole-run pass/fail gate
};
```

---

### 4. What are k6 "scenarios," and name a few executor types.

**Answer:** Scenarios let one script define multiple, independently-configured load patterns running in the same test — useful for modeling a realistic mixed traffic profile in a single run rather than several separate scripts. Common executors: **`constant-vus`** (fixed VU count for a fixed duration — a simple sustained load test), **`ramping-vus`** (VU count changes over defined stages — the direct k6 equivalent of JMeter's ramp-up/hold/ramp-down pattern), **`constant-arrival-rate`** (fixed number of iterations *started* per time unit, regardless of how long each takes — useful for testing a specific target request rate independent of response time variability), **`per-vu-iterations`** (each VU runs a fixed number of iterations, similar to JMeter's Loop Count).

---

### 5. What built-in metrics does k6 report, and what do the key ones mean?

**Answer:** `http_req_duration` (total request time), `http_req_waiting` (time-to-first-byte — the server processing time specifically, excluding connection/transfer overhead), `http_req_failed` (rate of failed requests, based on status code/network error), `vus`/`vus_max` (current/peak virtual users), `iterations` (total completed iterations), `data_sent`/`data_received`. k6 automatically reports these as a statistical summary (avg, min, med, max, p90, p95) at the end of every run without any extra configuration — contrast with JMeter, where generating an equivalent percentile-based report requires the separate Aggregate Report listener/HTML dashboard step (Part 2 Step 3).

---

### 6. How do you handle authentication/correlation in k6 (the equivalent of JMeter's extractors)?

**Answer:** Since k6 scripts are plain JavaScript, correlation is just... reading a JS object property from the parsed response — no special "extractor" component needed, which is a frequently-cited k6 ergonomics advantage over JMeter's more GUI-configuration-heavy approach.
```javascript
import http from 'k6/http';
import { check } from 'k6';

export default function () {
    const loginRes = http.post('https://api.example.com/login', JSON.stringify({
        username: 'testuser', password: 'pass123',
    }), { headers: { 'Content-Type': 'application/json' } });

    const token = loginRes.json('token'); // direct property extraction — no separate extractor step

    const profileRes = http.get('https://api.example.com/profile', {
        headers: { Authorization: `Bearer ${token}` },
    });
    check(profileRes, { 'profile fetched': (r) => r.status === 200 });
}
```

---

### 7. How do you parameterize a k6 test with external data (the equivalent of JMeter's CSV Data Set Config)?

**Answer:** `SharedArray` loads a dataset once (shared efficiently across all VUs, rather than each VU loading its own copy — important for memory efficiency at high VU counts) and each iteration can pick a different entry:
```javascript
import { SharedArray } from 'k6/data';
import http from 'k6/http';

const users = new SharedArray('users', function () {
    return JSON.parse(open('./users.json')); // [{ "username": "user1", "password": "pass1" }, ...]
});

export default function () {
    const user = users[Math.floor(Math.random() * users.length)];
    http.post('https://api.example.com/login', JSON.stringify(user));
}
```

---

### 8. What is the k6 command to run a script, and how do you interpret the summary output?

**Answer:**
```bash
k6 run --vus 20 --duration 30s load_test.js
```
**Sample output:**
```
     ✓ status is 200

     checks.........................: 100.00% ✓ 600      ✗ 0
     data_received..................: 1.2 MB  40 kB/s
     http_req_duration..............: avg=245ms min=180ms med=240ms max=490ms p(90)=310ms p(95)=340ms
     http_req_failed.................: 0.00%   ✓ 0        ✗ 600
     http_reqs......................: 600     20/s
     vus.............................: 20      min=20 max=20
```
**Interpretation:** `checks` at 100% confirms every response passed the `status is 200` check; `http_req_failed` at 0.00% confirms no network-level/status-code failures; `http_req_duration`'s `p(95)=340ms` is the key SLA metric (Performance Testing guide file 26 Q3's percentile-over-average point) — if a threshold like `p(95)<500` had been configured (Q3 above) and violated, k6 would print a clear `THRESHOLDS` failure section and exit with a non-zero code.

---

# Part 4 — k6: Step-by-Step Demonstration

## A Realistic Ramping Load Test with Thresholds

**Goal:** ramp from 0 to 50 users over 30s, hold at 50 for 1 minute, ramp down to 0 over 15s — verifying p95 latency stays under 500ms and error rate stays under 1%.

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
    stages: [
        { duration: '30s', target: 50 },  // ramp-up
        { duration: '60s', target: 50 },  // hold (steady state)
        { duration: '15s', target: 0 },   // ramp-down
    ],
    thresholds: {
        http_req_duration: ['p(95)<500'],
        http_req_failed: ['rate<0.01'],
    },
};

export default function () {
    const res = http.get('https://api.example.com/products');
    check(res, {
        'status is 200': (r) => r.status === 200,
        'body has products': (r) => JSON.parse(r.body).length > 0,
    });
    sleep(1); // think time — Performance Testing guide file 26 Q6
}
```

**Run it:**
```bash
k6 run product_ramp_test.js
```

**Sample output (abbreviated):**
```
running (1m45.0s), 00/50 VUs, 4230 complete and 0 interrupted iterations

     ✓ status is 200
     ✓ body has products

     checks.........................: 100.00% ✓ 8460    ✗ 0
     http_req_duration..............: avg=210ms p(95)=410ms
     http_req_failed.................: 0.00%   ✓ 0       ✗ 4230

     THRESHOLDS
     http_req_duration
     ✓ 'p(95)<500' p(95)=410ms
     http_req_failed
     ✓ 'rate<0.01' rate=0.00%
```
**Interpretation:** the explicit `THRESHOLDS` section with two green checkmarks confirms this run **passed** its defined SLA gates — exactly what a CI pipeline step checks (via k6's exit code) to decide whether to fail a build on a performance regression (CI/CD guide file 21, Performance Testing guide file 26 Q12), with zero additional scripting needed beyond the `thresholds` block already in the `options` config.

---

# Part 5 — JMeter vs k6: Comparison & When to Choose Which

| | JMeter | k6 |
|---|---|---|
| Test authoring | GUI-driven, XML (`.jmx`) under the hood | Code-first, plain JavaScript |
| Learning curve | GUI is approachable for non-developers | Requires comfort writing JS |
| Version control / code review | Technically diffable XML, but noisy | Clean, natural PR diffs |
| Resource efficiency | JVM-based, heavier per-thread | Go-based runtime, lighter, higher achievable load per machine |
| CI/CD integration | Requires non-GUI mode + external reporting setup | Native — thresholds directly produce pass/fail exit codes |
| Protocol support | Very broad (HTTP, JDBC, JMS, FTP, TCP, LDAP...) | Primarily HTTP/WebSocket/gRPC-focused (extensible via xk6) |
| Distributed load generation | Master-slave setup (Part 1 Q10) | k6 Cloud (commercial) or manual sharding across machines |
| Correlation/extraction | Dedicated GUI components (Regex/JSON/XPath Extractors) | Plain JS — just read the parsed response object |
| Ecosystem/plugins | Very mature, large third-party plugin ecosystem (JMeter Plugins Manager) | Growing, extensible via `xk6` custom builds |

**Practical guidance:** teams with existing GUI-comfortable manual/QA testers and a need for very broad protocol coverage often lean JMeter; teams with strong engineering/CI culture wanting load tests to live as reviewable code alongside the application often lean k6. Many organizations use **both** — JMeter for broad legacy/protocol coverage, k6 for new, CI-integrated HTTP/API-focused performance gates — and being able to articulate this nuanced "it depends on the team and use case" answer, rather than declaring one tool universally superior, is what a strong interview answer on this specific comparison question looks like.

---

# Part 6 — Additional Interview Q&A (Mixed / Advanced)

### Q1. How would you identify a bottleneck using JMeter or k6 results alone, without server-side access?

**Answer:** Correlate the **shape** of the response-time trend against the **load** trend over the test's duration (both tools' time-series output/graphs support this): if response time stays flat as concurrent users ramp up, the system is handling load well within this tested range; if response time grows **linearly** with load, the system is likely CPU/resource-constrained but still functioning; if response time grows **exponentially** or error rate spikes sharply past a specific concurrency threshold, that threshold is a strong signal of a resource limit being hit (a connection pool exhausting, a thread pool saturating) — pinpointing the *specific* bottleneck still requires server-side APM/monitoring (Performance Testing guide file 26 Q10), but the client-side load tool's own data is what tells you **where in the load curve** to go looking.

### Q2. Your JMeter test shows a much lower throughput than expected — how do you determine if the bottleneck is the target server or the JMeter load generator itself?

**Answer:** Monitor the **load-generating machine's own resource usage** (CPU, memory, network) during the run — via the OS's own tools, or JMeter's PerfMon plugin, which reports the load generator's own system metrics alongside the test results in the same report. If the JMeter machine itself is at or near 100% CPU while generating "only" a modest load, the load generator is the bottleneck, not the target system — a classic, easy-to-miss false conclusion ("the server can't handle much load") when really it's "my one laptop generating the load can't push much load." The fix is distributed testing (Part 1 Q10) or a more powerful/multiple load-generating machines, then re-testing to get a trustworthy number.

### Q3. How would you simulate realistic "think time" variability rather than a fixed delay in both tools?

**Answer:** **JMeter** — use a **Uniform Random Timer** or **Gaussian Random Timer** instead of a Constant Timer, specifying a range/distribution rather than one fixed value. **k6** — since think time is just a `sleep()` call in plain JS, generate a random duration directly:
```javascript
sleep(Math.random() * 2 + 1); // random think time between 1-3 seconds
```
Both achieve the same goal: avoiding the unrealistic "every single simulated user waits the exact identical duration" pattern a fixed timer produces, which can itself create an artificial synchronized-request-wave pattern not representative of real, naturally-staggered user traffic.

### Q4. How would you extend either tool to also validate functional correctness under load, not just measure timing?

**Answer:** This is exactly what JMeter's Assertions (Part 1 Q5) and k6's `check()` (Part 3 Q3) are for — both tools support asserting on response *content*, not just capturing timing, letting a single test run answer both "is it fast enough" and "is it still correct" simultaneously under load. This matters because a system can silently start returning *wrong* data under load (a race condition surfacing only under real concurrency, Database Testing guide file 20 Q15) while still responding *quickly* — a pure timing-only load test would completely miss this, reporting a "fast, passing" result on a system that's actually returning corrupted data to a meaningful fraction of concurrent users.