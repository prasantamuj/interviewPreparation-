# 18. API Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "API" category). Covers REST fundamentals, HTTP semantics, authentication/authorization, contract & schema validation, tooling (Postman/RestAssured/Supertest), negative & security testing, and API-specific performance concerns.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What is API testing and how does it differ from UI testing?

**Answer:** API testing validates the business logic, data contracts, and integration layer directly at the protocol level (usually HTTP), bypassing the UI. Differences:

| | API Testing | UI Testing |
|---|---|---|
| Speed | Fast (ms) | Slow (seconds, rendering) |
| Stability | Stable — no DOM/layout flakiness | Flaky — timing, locators, rendering |
| Coverage | Business logic, data, edge cases | User workflows, visual correctness |
| Feedback | Early (can run before UI exists) | Late (needs full stack) |
| Test pyramid position | Middle (service layer) | Top (few, high-value tests) |

API tests catch regressions closer to the source and run in CI far more cheaply, which is why the test pyramid recommends many more API tests than UI tests.

---

### 2. What are the common HTTP methods and their purpose?

**Answer:**
- **GET** — retrieve a resource; safe (no side effects) and idempotent.
- **POST** — create a resource or trigger a non-idempotent action.
- **PUT** — replace a resource entirely; idempotent.
- **PATCH** — partially update a resource; not guaranteed idempotent (depends on implementation).
- **DELETE** — remove a resource; idempotent (deleting twice leaves the same end state).
- **HEAD** — like GET but returns headers only, no body.
- **OPTIONS** — discovers allowed methods/CORS policy for a resource.

---

### 3. What is the difference between idempotent and safe HTTP methods?

**Answer:** **Safe** means the method doesn't alter server state at all (GET, HEAD, OPTIONS). **Idempotent** means calling it once or N times produces the same server state (GET, PUT, DELETE, HEAD — but *not* POST). All safe methods are idempotent, but not all idempotent methods are safe (PUT changes state but repeating it doesn't change it further). This matters for testing: idempotency lets you safely retry a request after a timeout without side effects; testing it means calling the same request twice and asserting the end state (and ideally response) is identical.

---

### 4. What is a status code and name the key categories.

**Answer:**
- **1xx Informational** — request received, continuing (rare in typical API testing, e.g. 100 Continue).
- **2xx Success** — 200 OK, 201 Created, 202 Accepted, 204 No Content.
- **3xx Redirection** — 301 Moved Permanently, 304 Not Modified.
- **4xx Client Error** — 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 409 Conflict, 422 Unprocessable Entity, 429 Too Many Requests.
- **5xx Server Error** — 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout.

A well-designed test suite asserts on the *exact* code, not just "2xx" — e.g. distinguishing 201 (created, with Location header) from 200 is a real assertion, not pedantry.

---

### 5. What's the difference between 401 Unauthorized and 403 Forbidden?

**Answer:** **401** means authentication failed or is missing — the server doesn't know who you are (or your credentials/token are invalid/expired). **403** means the server *does* know who you are, but you don't have permission for this resource/action. A common bug is returning 403 for an expired token (should be 401) or leaking resource existence via 403 vs 404 (should often be 404 to avoid confirming a resource exists to an unauthorized user).

---

### 6. What is a request header vs a response header? Give examples.

**Answer:** **Request headers** are sent by the client to give the server metadata about the request: `Authorization`, `Content-Type`, `Accept`, `User-Agent`, `Accept-Language`. **Response headers** are sent back by the server: `Content-Type`, `Set-Cookie`, `Cache-Control`, `ETag`, `X-RateLimit-Remaining`, `Location` (on 201/redirects). Testing headers matters — e.g. asserting `Content-Type: application/json` is actually returned, not just assumed.

---

### 7. What is JSON Schema and why validate responses against it?

**Answer:** JSON Schema is a declarative spec describing the expected shape of a JSON document — required fields, types, formats, enums, nested structure. Validating a response against a schema (rather than hardcoding field-by-field assertions) catches structural regressions (a field silently becoming null, a type changing from string to number, a required field disappearing) without needing to update the test for every new optional field added. Tools: `jsonschema` (Python), `ajv` (JS), `everit-json-schema` (Java), or RestAssured's built-in `matchesJsonSchemaInClasspath()`.

---

### 8. How do you test a GET endpoint that returns a list — what should you check?

**Answer:**
1. Status code 200.
2. Response is a JSON array (or has a `data`/`items` wrapper — check the actual contract).
3. Each item has the expected schema/fields.
4. Empty state — what happens with zero results (empty array, not null or error)?
5. Pagination metadata if present (`total`, `page`, `pageSize`, `next`/`hasMore`).
6. Ordering, if the API guarantees one (default sort).
7. Content-Type header is `application/json`.
8. Response time within SLA.

---

### 9. What tools have you used for API testing?

**Answer:** Common answer structure — name a manual/exploratory tool, a code-based framework, and a CLI/CI tool:
- **Manual/exploratory:** Postman, Insomnia.
- **Code-based (Java):** RestAssured + JUnit/TestNG.
- **Code-based (JS/TS):** Supertest, Axios + Jest/Vitest, Playwright's `request` fixture.
- **Code-based (Python):** `requests` + `pytest`, `httpx`.
- **CLI/CI:** Newman (runs Postman collections headlessly), curl for quick checks.
- **Contract testing:** Pact.
- **Performance:** k6, JMeter, Gatling (see Performance guide).

---

### 10. What is the difference between PUT and PATCH?

**Answer:** **PUT** replaces the entire resource — any field omitted from the payload is typically reset/removed. **PATCH** applies a partial update — only the fields provided are changed, others remain untouched. A common bug to test for: does PUT actually null out omitted fields (correct per spec) or silently ignore them (contract violation)? PATCH implementations often use JSON Merge Patch (RFC 7396) or JSON Patch (RFC 6902, an array of operations like `{"op":"replace","path":"/name","value":"X"}`) — know which one an API under test uses since it changes payload shape entirely.

---

### 11. What is a query parameter vs a path parameter?

**Answer:** **Path parameter** identifies a specific resource and is part of the URL structure: `/users/{id}` → `/users/42`. **Query parameter** modifies the request (filtering, sorting, pagination) and comes after `?`: `/users?role=admin&page=2`. Testing implication: path params are usually mandatory and typed (test invalid types, e.g. `/users/abc` where a number is expected → should be 400, not 500); query params are usually optional (test their absence, invalid values, and combinations).

---

### 12. What does REST stand for and what are its key constraints?

**Answer:** Representational State Transfer. Key constraints (Fielding's dissertation):
1. **Client-server** separation.
2. **Statelessness** — each request contains all info needed; server holds no client session state.
3. **Cacheable** responses (explicit via headers).
4. **Uniform interface** — resources identified by URIs, manipulated via standard representations.
5. **Layered system** — client can't tell if it's talking directly to the server or through intermediaries (proxies, gateways).
6. **Code on demand** (optional) — server can extend client via downloadable code.

Testing implication of statelessness specifically: a test that depends on server-side session state between calls (rather than tokens/cookies sent every request) is testing a contract violation if the API claims to be RESTful.

---

## MEDIUM

### 13. How would you test authentication and authorization on an API?

**Answer:** Split into distinct concerns:
- **Authentication (who are you):** valid token → 200; missing token → 401; expired token → 401; malformed/tampered token → 401; token for a different environment (e.g. staging token on prod) → 401.
- **Authorization (what can you do):** valid user hitting their own resource → 200; valid user hitting another user's resource → 403 (or 404 to avoid leaking existence); role-based checks (regular user hitting an admin-only endpoint → 403); privilege escalation attempts (can a normal user set `"role":"admin"` in their own profile update payload?).
- **Token lifecycle:** refresh token flow, token revocation (does a logged-out/revoked token still work — it shouldn't), concurrent session handling.
- **This overlaps directly with OWASP API Security Top 10** — Broken Object Level Authorization (BOLA) and Broken Function Level Authorization are the #1 and #5 most common API vulnerabilities, so authZ testing (not just authN) deserves explicit test cases, not just a "logged in vs logged out" check.

---

### 14. Explain OAuth 2.0 grant types you'd test around.

**Answer:**
- **Authorization Code** — standard for server-side web apps; user redirected to auth server, comes back with a code, exchanged server-side for a token. Test: code reuse should fail (codes are single-use), code expiry, PKCE requirement for public clients.
- **Client Credentials** — machine-to-machine, no user context. Test: scope enforcement (a client credential should only access what its scope grants).
- **Refresh Token** — exchanging a refresh token for a new access token. Test: refresh token rotation (if enabled, old refresh token should be invalidated after use), expiry.
- **(Legacy/discouraged) Implicit and Resource Owner Password Credentials** — if you see these in a system under test, that's itself worth flagging as an outdated/insecure pattern.

As a tester you rarely implement the OAuth flow yourself — you validate that tokens are scoped correctly, expire correctly, and that the API enforces scope/audience claims rather than trusting any valid-looking JWT.

---

### 15. How do you validate a JWT in tests, and what should you check beyond "it's not empty"?

**Answer:**
1. **Structure** — three base64url segments (header.payload.signature).
2. **Claims** — decode the payload (without verifying signature, for test inspection) and assert on `sub`, `exp`, `iat`, `aud`, `iss`, and custom claims (e.g. `role`, `scope`).
3. **Expiry enforcement** — send a request with a token whose `exp` is in the past → must get 401, not silently accepted.
4. **Signature tampering** — modify the payload and resend with the original signature → must be rejected (tests that the API actually verifies the signature rather than trusting the payload).
5. **Algorithm confusion attack** — a classic JWT vulnerability is accepting `alg: none` or accepting an RS256-signed token re-signed as HS256 using the public key as the HMAC secret; a hardened API should reject unexpected algorithms.
6. Never assert on the token being a JWT by shape alone — decode and check the actual semantic claims relevant to the test.

---

### 16. What is API versioning and how do you test backward compatibility?

**Answer:** Versioning strategies: **URI versioning** (`/v1/users`, `/v2/users`), **header versioning** (`Accept: application/vnd.company.v2+json`), **query param versioning** (`?version=2`). Testing backward compatibility:
- Run the **same test suite against both v1 and v2** to confirm v1 consumers aren't broken by a v2 rollout (if they share backend logic).
- Contract tests (see Contract Testing guide) pinned to what actual consumers expect, run against every deploy — this catches "someone added a required field to a shared response" before it ships.
- Test **additive vs breaking** changes explicitly: adding an optional field = safe; renaming/removing a field, changing a type, or making an optional field required = breaking and should fail a compatibility test gate.
- Deprecation testing: does a deprecated endpoint still function during its sunset window, and does it return a `Deprecation`/`Sunset` header as documented?

---

### 17. How do you test pagination on a list endpoint?

**Answer:**
- First page, middle page, last page, and page beyond the last (should return empty, not an error, or a clear "out of range" response depending on contract).
- Consistency of `total`/`totalPages` against actual result count.
- Boundary: `pageSize=0`, negative page numbers, non-numeric page params → should be 400, not 500.
- Stability under concurrent writes: if a record is inserted between fetching page 1 and page 2 with offset-based pagination, do you get a duplicate or a skipped record? (This is why cursor-based pagination is often preferred over offset — testing should include this consistency scenario if the API claims to handle it.)
- Cursor-based pagination: verify the cursor is opaque (don't assume it's a plain base64 of an ID — test that malformed/tampered cursors are rejected, not silently truncate results).

---

### 18. What is the difference between mocking, stubbing, and virtualization in API testing?

**Answer:**
- **Stub** — a hardcoded fake response for a specific call, used to isolate the system under test from a dependency (e.g. stub a downstream payment API to always return success so you can test your own logic).
- **Mock** — like a stub, but also asserts on *how* it was called (was it called once, with the right arguments) — verifies interaction, not just return value.
- **Service virtualization** — a fuller simulation of a dependency's behavior (latency, error rates, stateful responses across calls), used when the real dependency is unavailable, costly, or rate-limited (e.g. WireMock, Mountebank, or Postman Mock Servers). Virtualization is closer to a test double you can point a whole team/environment at, vs a stub that's local to one test.

---

### 19. How do you handle test data and environment config across API test suites?

**Answer:**
- **Environment-driven config** — base URLs, credentials, and feature flags per environment (dev/staging/prod-like) injected via environment variables or a config file, never hardcoded in test bodies.
- **Isolated test data per test** — create the data you need in a setup step and clean it up in teardown, rather than relying on pre-seeded fixtures that other tests might mutate (this is the #1 cause of flaky API suites run in parallel).
- **Idempotent setup** — use unique identifiers (UUIDs, timestamps) in test data so parallel runs and re-runs don't collide on unique constraints.
- **Secrets** — pull tokens/API keys from a secrets manager or CI secret store, never commit them; rotate test credentials separately from production ones.
- See the dedicated **Test Data Management** guide for the broader strategy (masking, synthetic data, refresh cadences).

---

### 20. Write a RestAssured test that validates status code, a header, and a JSON field.

**Answer:**
```java
@Test
public void getUser_returnsExpectedShape() {
    given()
        .baseUri("https://api.example.com")
        .header("Authorization", "Bearer " + token)
    .when()
        .get("/users/42")
    .then()
        .statusCode(200)
        .header("Content-Type", containsString("application/json"))
        .body("id", equalTo(42))
        .body("email", notNullValue())
        .body("role", isOneOf("admin", "member", "viewer"))
        .time(lessThan(500L));
}
```
Key habits this demonstrates: asserting the *exact* status code (not a range), asserting header content-type explicitly, asserting on enum-constrained fields with `isOneOf` rather than just `notNullValue`, and an SLA assertion on response time inline with functional checks.

---

### 21. Write an equivalent test using Python `requests` + `pytest`.

**Answer:**
```python
import requests

def test_get_user_returns_expected_shape():
    resp = requests.get(
        "https://api.example.com/users/42",
        headers={"Authorization": f"Bearer {token}"},
        timeout=5,
    )
    assert resp.status_code == 200
    assert "application/json" in resp.headers["Content-Type"]
    body = resp.json()
    assert body["id"] == 42
    assert body["email"] is not None
    assert body["role"] in ("admin", "member", "viewer")
    assert resp.elapsed.total_seconds() < 0.5
```

---

### 22. How do you test file upload endpoints?

**Answer:**
- **Happy path** — valid file, correct `multipart/form-data`, expected fields returned (URL, size, mimetype).
- **File type validation** — reject disallowed extensions/MIME types; also test **MIME type spoofing** (a `.exe` renamed to `.jpg` with a matching extension but wrong magic bytes/content — a properly hardened API sniffs actual content, not just the extension).
- **Size limits** — file at the limit, just over the limit (should be rejected with 413 Payload Too Large, not a generic 500).
- **Empty file** and **zero-byte** uploads.
- **Malicious payloads** — for security-conscious suites, test uploading files with embedded scripts (SVG with JS, polyglot files) if the app renders/serves uploaded content back — this is an XSS/RCE vector, not just a functional edge case.
- **Concurrent uploads** to the same target (does it overwrite silently, version, or reject with 409?).

---

### 23. What is CORS and how would you test it?

**Answer:** Cross-Origin Resource Sharing controls which origins a browser is allowed to make requests to a given API from. Testing:
- Send a request with an `Origin` header from an allowed origin → response should include `Access-Control-Allow-Origin` matching (or `*`).
- Send from a **disallowed** origin → the header should be absent or not match — note that CORS is enforced by the *browser*, not the server, so an API test hitting the endpoint directly (bypassing a browser) won't be blocked; you're testing that the server sends the *correct headers* for a browser to enforce, not that the server itself blocks the call.
- Test the **preflight** `OPTIONS` request separately — correct `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, and `Access-Control-Max-Age`.
- Test `Access-Control-Allow-Credentials` combined with `*` origin — this combination is actually invalid per spec (`*` can't be used with credentialed requests) and is a common misconfiguration worth a specific test case.

---

### 24. How would you approach negative testing for a POST /orders endpoint?

**Answer:** Enumerate ways the request can be *wrong*, not just missing fields:
- Missing required field → 400 with a field-specific error message.
- Wrong data type (`quantity: "two"` instead of `2`) → 400.
- Out-of-range values (`quantity: -5`, `quantity: 999999999`) → 400 or business-rule-specific rejection.
- Extra/unexpected fields — does the API ignore them, or reject strictly (`additionalProperties: false` behavior)? Both are valid designs, but the actual behavior should be a tested, intentional contract, not incidental.
- Malformed JSON body → 400, not 500.
- Wrong `Content-Type` (e.g. sending form-encoded data to a JSON-only endpoint) → 415 Unsupported Media Type.
- Duplicate submission (same idempotency key, or same order twice quickly) → does it create two orders or is there idempotency protection?
- Referencing a non-existent related resource (`productId` that doesn't exist) → 404 or 422, not 500 or silent success.
- Concurrent conflicting requests (two requests decrementing the same limited-stock item) → race condition test.

---

### 25. How do you test rate limiting?

**Answer:**
1. Send requests up to the documented limit → all succeed, and check `X-RateLimit-Remaining` (or equivalent header) decrements correctly.
2. Exceed the limit → 429 Too Many Requests, with a `Retry-After` header.
3. Verify the limit **resets** correctly after the window elapses.
4. Check whether rate limiting is per-API-key/user or per-IP — test that one user hitting the limit doesn't block a different user sharing the same IP (or vice versa, per the documented policy).
5. Test that rate-limit headers are present even on successful requests, not just on the 429 itself, so clients can back off proactively.

---

## HARD

### 26. How do you test webhooks?

**Answer:** Webhooks invert the normal test direction — the system under test calls *you*. Approach:
- Stand up a receiving endpoint (a test HTTP server, or a tool like webhook.site / ngrok for exploratory testing, or an in-process mock server for automated tests) that the API under test can reach.
- Trigger the event that should fire the webhook, then assert the receiver got a call with the correct payload, headers, and within an SLA time window.
- **Verify signature validation** — most webhook providers sign the payload (e.g. `X-Signature: sha256=...` HMAC of the body with a shared secret); test that a tampered payload with the original signature is rejected by a properly implemented consumer, and that your own webhook sender signs correctly.
- **Retry behavior** — if your receiver returns a non-2xx or times out, does the sender retry with backoff? How many times, and is there an eventual dead-letter/failure notification?
- **Idempotency on the receiver side** — webhooks can be delivered more than once (at-least-once delivery is common); the receiver must handle duplicate delivery of the same event ID without double-processing.
- **Ordering** — can events arrive out of order? Does the consumer need to handle a "customer.updated" arriving before "customer.created"?

---

### 27. How would you design a test strategy for an API with eventual consistency (e.g. behind a message queue)?

**Answer:** The core challenge: a write (POST) returns 202 Accepted, but the effect (e.g. the record showing up in a subsequent GET, or a downstream system receiving it) happens asynchronously. Strategy:
- **Poll with timeout, not sleep** — poll the read endpoint (or a status endpoint) with a bounded retry/backoff loop and an explicit max-wait, rather than a fixed `sleep(5)` which is both slow (wastes time when it's fast) and flaky (fails when it's occasionally slower).
- **Assert on a status field**, if the API exposes one (`status: "processing" → "completed"`), rather than only the final state.
- **Test the failure path** of the async process too — not just "it eventually succeeds," but what happens if the downstream processing fails (does the status move to `"failed"` with an error reason, is there a retry, is there an alert)?
- **Contract test the message shape** on the queue itself if you have access (e.g. consume from a test topic/queue in Kafka/SQS and assert the message schema), not just the HTTP-level response.
- **Test race conditions** — GET immediately after POST, before processing completes — should return a sensible interim state (e.g. `202`/`pending`), not a 404 or crash.

---

### 28. How do you test an API for the OWASP API Security Top 10?

**Answer:** Map key categories to concrete test cases:
- **BOLA (Broken Object Level Authorization)** — user A requests user B's resource by ID → must be blocked. This is the single most common real-world API vuln; test it on *every* resource-by-ID endpoint, not just "the important ones."
- **Broken Authentication** — weak token expiry, no lockout on repeated failed logins, predictable session tokens.
- **Broken Object Property Level Authorization** — mass assignment: can a client set `isAdmin: true` in a payload the API wasn't expecting to expose as writable?
- **Unrestricted Resource Consumption** — no pagination limits, no request size caps, no rate limiting → test with a very large `pageSize` or payload.
- **Broken Function Level Authorization** — a regular user calling an admin endpoint directly by URL even though it's not in their UI.
- **Server-Side Request Forgery (SSRF)** — if the API accepts a URL parameter (e.g. "fetch this image from a URL"), test that it can't be pointed at internal-only addresses (`169.254.169.254` cloud metadata endpoint, `localhost`, internal IPs).
- **Security Misconfiguration** — verbose error messages leaking stack traces, default credentials still active, unnecessary HTTP methods enabled.
- **Injection** — SQL/NoSQL/command injection via any field the API passes to a backend query, including headers and JSON field values, not just URL params.
- **Improper Inventory Management** — old/undocumented API versions still reachable and unpatched (`/v1/` still live and vulnerable while docs only mention `/v2/`).
- **Unsafe Consumption of 3rd-Party APIs** — does the API blindly trust and forward data from an upstream integration without validating it?

This list (OWASP API Security Top 10, 2023 edition) is worth naming explicitly in an interview — it signals you test APIs with a security mindset, not just a functional one.

---

### 29. How would you test an API for SQL/NoSQL injection without a dedicated security tool?

**Answer:** Send crafted payloads in every input surface (query params, path params, JSON body fields, headers) and check for anomalous behavior, not just an error:
- Classic SQLi probes: `' OR '1'='1`, `'; DROP TABLE users;--`, timing-based (`' OR SLEEP(5)--` — a 5-second delayed response confirms the input reached a raw query).
- NoSQL injection (MongoDB-style): `{"username": {"$ne": null}, "password": {"$ne": null}}` sent as a JSON body instead of string values — if this bypasses auth, the API isn't sanitizing operator injection.
- Correct behavior: the API returns a normal 400 validation error or safely treats the input as a literal string with no match — *not* a 500 (which suggests the raw input reached the DB layer unescaped) and not a different response time or behavior that reveals the query executed.
- This is exploratory/manual-leaning testing — full injection testing is really the domain of DAST tools (Burp Suite, OWASP ZAP) and should be flagged as such: functional API testers do a basic smoke pass, dedicated security testing owns the deep sweep.

---

### 30. How do you performance-test an API without a dedicated load testing phase — what can you check in a functional suite?

**Answer:**
- **Response time assertions** inline with functional tests (e.g. `assertThat(responseTime).isLessThan(300ms)`) catch gross regressions early, even though they're not a substitute for real load testing.
- **N+1 query detection** — an endpoint that's fast with 1 related record but degrades badly with 100 (e.g. a list endpoint that queries the DB once per item) — test with a realistically-sized dataset, not just 2-3 fixture records, since N+1 issues are invisible at tiny scale.
- **Payload size scaling** — does response time scale linearly (acceptable) or worse (quadratic — a red flag) as result set size grows?
- **Connection reuse / keep-alive** — verify the client and server aren't needlessly renegotiating TLS per request in a tight loop (visible via timing patterns).
- True load/stress/soak testing is a separate discipline — see the dedicated **Performance Testing** guide — but a good functional suite catches the low-hanging fruit before it reaches that phase.

---

### 31. How do you handle flaky API tests caused by external dependencies?

**Answer:**
- **Isolate what you actually own** — stub/mock true third-party dependencies (payment gateways, email providers) so your test suite's pass/fail reflects your own code's correctness, not a vendor's uptime.
- **Distinguish infrastructure flakiness from real bugs** — retries should be used sparingly and logged distinctly (a test that "passes on retry" is a signal to investigate, not silence).
- **Use contract tests** against third-party APIs (or their sandbox/mock mode) so you catch *their* breaking changes without every functional test depending on their live uptime.
- **Timeouts and backoff** tuned realistically — a test with a 1-second timeout against a dependency with normal 800ms p95 latency will flake constantly; base timeouts on measured SLAs with headroom, not arbitrary round numbers.
- **Idempotent, isolated test data** (per Q19) so parallel test runs don't collide and produce non-deterministic failures that look like flakiness but are actually data races in the test suite itself.

---

## EXPERT

### 32. Design an API test automation framework for a microservices architecture with 40+ services. What are the key architectural decisions?

**Answer:**
- **Test tiering by scope:**
  - *Component/service-level tests* — each service's own API tested in isolation, dependencies stubbed (fast, run on every commit).
  - *Contract tests* — consumer-driven contracts between services (Pact), run in each service's own pipeline against the contract, not against a live deployed dependency (fast, catches breaking changes early — see Contract Testing guide).
  - *Integration/E2E tests* — a thin top layer across real deployed services in a shared environment, kept intentionally small since they're slow and flaky at this scale.
- **Shared test infrastructure, not shared test code duplication** — a common HTTP client wrapper, auth token provider, and test data factory library published as an internal package, so each service team isn't reinventing request/assertion boilerplate, while each team still owns its own test *cases*.
- **Environment strategy** — ephemeral, per-PR environments (spun up via IaC/containers) for integration tests where feasible, to avoid the classic shared-staging-environment problem where one team's bad deploy blocks everyone's tests.
- **Ownership model** — each service team owns its own API test suite and contract; a central platform/QA team owns shared tooling, the CI gating strategy, and the top-level E2E suite.
- **Observability tie-in** — correlate test failures with tracing (e.g. a shared `X-Trace-Id` header propagated through the call chain) so a failure in an E2E test can be traced back to the specific service/hop that caused it, rather than requiring manual bisection across 40 services.
- **Data management at scale** — synthetic data factories with unique namespacing per test run, and a strategy for tearing down/expiring test data automatically so a 40-service shared environment doesn't accumulate unbounded test junk.

---

### 33. How would you test an API that must guarantee "exactly-once" semantics for payment processing?

**Answer:** True exactly-once delivery is effectively impossible over an unreliable network (it's provably reducible to the Two Generals problem) — real systems achieve **effectively-once** via idempotency, and that's what you actually test:
1. **Idempotency key enforcement** — client sends an `Idempotency-Key` header; sending the same request twice with the same key must return the *same* result (same charge, same response) without double-charging, verified by asserting a single ledger entry exists after N duplicate submissions.
2. **Concurrent duplicate requests** — fire the same idempotency key from two threads simultaneously (a real-world retry-storm scenario) and assert exactly one succeeds in creating the charge while the other returns the cached/first result, not a race that creates two.
3. **Key collision across different payloads** — same idempotency key, different amount — the API should reject this as a conflict (422/409), not silently process either value, since that would indicate the key isn't scoped to request content.
4. **Key expiry** — idempotency keys are usually only honored for a bounded window (e.g. 24h); test that reuse after expiry is treated as a new request.
5. **Failure-mode testing** — kill the connection *after* the server processes the charge but *before* the client receives the response (simulate via a proxy that drops the response), then retry with the same key — the retry must return the already-completed result, not attempt a second charge.
6. **Reconciliation-level testing** — beyond the API layer, verify the downstream ledger/accounting system's idempotent write logic independently, since "exactly-once" for money requires guarantees at the storage layer too, not just the API layer.

---

### 34. How do you approach API test strategy when the API is GraphQL rather than REST — what changes?

**Answer:** (High-level framing; full depth in the dedicated GraphQL Testing guide.) Key shifts:
- A single endpoint (`/graphql`) means status-code-based testing is far less meaningful — a query can return `200 OK` with a top-level `errors` array even when the "real" outcome was a failure; tests must assert on the `errors` field, not just HTTP status.
- Field-level authorization becomes more important than endpoint-level, since one query can touch many resolvers/types with different access rules in a single request — BOLA-style tests need to probe individual fields, not just whole queries.
- Query complexity/depth becomes a resource-exhaustion attack surface unique to GraphQL (deeply nested or recursive queries) — worth its own test category (see Q on query complexity limiting in the GraphQL guide).
- Schema introspection testing — is introspection disabled in production (it should usually be, to avoid exposing the full schema to attackers), while still enabled in dev/test environments for tooling.

---

### 35. How do you build confidence in an API test suite's coverage — beyond "we have N tests"?

**Answer:** Test count is a vanity metric; better signals:
- **Requirement/contract traceability** — map test cases back to documented API contract clauses (OpenAPI spec fields, business rules) and identify gaps, rather than counting tests in isolation.
- **Mutation testing** at the service layer — deliberately introduce bugs (flip a comparison operator, skip a validation check) and confirm the suite catches them; a suite with 500 tests that misses an injected bug in core validation logic has a coverage *gap*, not coverage.
- **Boundary/equivalence-class analysis documented explicitly** — for each input, are you testing valid-min, valid-max, invalid-just-below, invalid-just-above, and a null/missing case? A checklist-driven review of this per endpoint finds real gaps that raw test counts hide.
- **Production incident correlation** — after each prod bug, ask "would our suite have caught this?" and if not, add the missing case; over time this converges the suite toward covering the failure modes that actually happen, not just the ones that are easy to imagine upfront.
- **Schema/contract diffing in CI** — automatically flag when the OpenAPI/GraphQL schema changes without a corresponding test change, catching silent contract drift rather than relying on test count to imply coverage of a moving target.