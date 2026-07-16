# 29. Contract Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Contract Testing" category). Covers consumer-driven contract testing, Pact, the contract broker workflow, schema validation vs contract testing, and where contract testing fits relative to integration/E2E testing.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What is contract testing and what problem does it solve?

**Answer:** Contract testing verifies that two independently-deployed services (a consumer and a provider) agree on the shape of the requests/responses they exchange — without needing both services running together in a real integration environment. It solves the problem of catching breaking API changes *before* they reach production, at the speed of a unit test rather than the speed/flakiness of a full E2E integration test, and without requiring every service's CI pipeline to stand up every one of its dependencies just to test the interface between them.

---

### 2. What is the difference between consumer-driven and provider-driven contract testing?

**Answer:** **Consumer-driven** — the consumer (the service calling an API) defines what it actually needs/expects from the provider, generating a contract from the consumer's own test expectations; the provider then verifies it satisfies every consumer's published contract. This is the dominant, more valuable model since it directly captures *real* usage rather than a theoretical full API surface. **Provider-driven** (less common as a distinct practice) — the provider publishes its own contract/schema (e.g. an OpenAPI spec) as the source of truth, and consumers validate against it — closer to schema validation (Q7) than true consumer-driven contract testing, since it doesn't capture what consumers *specifically* rely on, only what the provider claims to offer.

---

### 3. What is Pact and what is the core workflow?

**Answer:** Pact is the most widely used consumer-driven contract testing framework, with client libraries across many languages (JS, Java, Python, .NET, Ruby, Go). Core workflow:
1. **Consumer writes a test** against a mocked version of the provider, defining the expected request it will send and the response it expects back.
2. Running this test generates a **contract file (pact file)** — a JSON document describing the expected interactions.
3. The contract is **published to a Pact Broker** (a shared service storing contracts and verification results).
4. The **provider fetches the contract(s)** from the broker and runs a **verification test** — replaying each expected request against its *real* implementation and checking the actual response matches what the consumer expects.
5. Verification results are published back to the broker, giving both sides visibility into whether the contract currently holds.

---

### 4. What is the difference between contract testing and schema validation (e.g. JSON Schema/OpenAPI validation)?

**Answer:** Schema validation checks that a response *conforms to a declared shape* (types, required fields) — it validates structure in isolation. Contract testing validates that the **actual, specific expectations of a real consumer** are met by the actual provider — it's usage-driven and bidirectional (both the consumer's expectation and the provider's fulfillment of it are verified against each other), not just a one-sided structural check. A response can pass schema validation (correct types, all required fields present) while still breaking a real consumer that depended on a specific field's exact value pattern, an ordering guarantee, or a field the schema marks optional but a specific consumer actually requires — contract testing catches this class of gap that pure schema validation doesn't.

---

### 5. What is the difference between contract testing and full integration/E2E testing?

**Answer:** Integration/E2E tests exercise real, deployed services talking to each other over the network — highest fidelity, but slow, environment-dependent, and flaky at scale (multiple services' availability/state all need to align). Contract testing verifies the same interface-correctness concern **without** requiring both services running together — the consumer test runs against a mock, the provider test runs against a replayed contract, each independently and fast. The tradeoff: contract testing doesn't catch true end-to-end business-flow bugs (e.g. a multi-step workflow spanning several services producing a wrong overall outcome even though each individual interface honors its contract) — it's a complement to, not a full replacement for, a thin layer of true E2E tests reserved for the highest-value critical journeys (echoing the test pyramid reasoning in Web Testing guide Q25).

---

## MEDIUM

### 6. Write a basic Pact consumer test (conceptually) and explain what it produces.

**Answer:**
```javascript
// Consumer test (JS/Pact.js style)
describe('User API consumer', () => {
  it('returns a user by id', async () => {
    await provider.addInteraction({
      state: 'a user with id 42 exists',
      uponReceiving: 'a request for user 42',
      withRequest: { method: 'GET', path: '/users/42' },
      willRespondWith: {
        status: 200,
        body: { id: 42, email: like('user@example.com'), role: 'member' }
      }
    });

    const user = await userApiClient.getUser(42);
    expect(user.id).toBe(42);
  });
});
```
Running this test against Pact's mock provider produces a **pact file** capturing this interaction. Note `like()` — a matcher indicating "any value of this *type/shape*" rather than an exact literal match, so the contract doesn't over-specify (e.g. requiring the email to always literally be `user@example.com` in every real provider response) beyond what the consumer actually cares about (that it's a string in email-like form).

---

### 7. What is a provider state and why is it necessary?

**Answer:** A provider state (`state: 'a user with id 42 exists'` in Q6) tells the provider's verification step what data setup is required for a given interaction to be meaningfully replayable against the real provider implementation — without it, the provider verification would try to GET `/users/42` against a database with no such user, getting a 404 instead of the expected 200 and failing verification for a reason unrelated to an actual contract violation. The provider side implements a state-handler mapping each named state to the actual test-data setup needed (e.g. inserting a fixture user with ID 42) before replaying that specific interaction.

---

### 8. What is the Pact Broker and what role does it play beyond just storing files?

**Answer:** Beyond simple storage, the Pact Broker provides:
- **Verification result tracking** — which provider versions have verified which consumer contract versions, and whether that verification passed.
- **The "can-i-deploy" check** — a query the CI pipeline runs before deploying either a consumer or provider, answering "has this specific version been verified as compatible with what's currently deployed on the other side?" — this is what actually turns contract testing into a deploy-time safety gate rather than just an informational test.
- **Webhooks** — triggering a provider's verification pipeline automatically whenever a consumer publishes a new/changed contract, so the provider finds out about a new consumer expectation proactively rather than only at its own next scheduled build.
- **Network visualization** — a service dependency graph derived from actual contract relationships, useful for understanding real consumer/provider relationships across a microservices architecture without relying on tribal knowledge (ties to CI/CD guide's dependency-aware deployment question).

---

### 9. How does the "can-i-deploy" check work in a CI/CD pipeline, and why does it matter?

**Answer:**
```bash
pact-broker can-i-deploy \
  --pacticipant OrderService \
  --version $GIT_SHA \
  --to-environment production
```
This queries the broker: "if I deploy this exact version of OrderService to production, has it verified successfully against every consumer contract that's *currently deployed in production*?" It returns a pass/fail the pipeline can gate the deploy on. This is what makes contract testing an actual deployment safety mechanism rather than just a test suite that runs and reports — it directly answers the deploy-time question "will this break someone downstream right now," accounting for what's actually live, not just what's in the latest contract file.

---

### 10. How do you handle contract testing for asynchronous/event-driven interactions (message queues), not just synchronous HTTP?

**Answer:** Pact and similar tools support message-based (not just HTTP) contract testing for queue/event-driven interactions:
- The **consumer test** defines the expected shape of a message it will receive/process (from a queue/topic) and asserts its own handler processes it correctly, without needing a real message broker running.
- The **provider (message producer) verification** confirms the actual messages it produces match what's been contracted, typically by capturing a sample produced message and validating it against the contract's expected shape.
- This decouples testing the *message contract* from testing the actual broker/transport mechanics (Kafka/RabbitMQ/SQS delivery guarantees, ordering, retries) which are a separate testing concern (ties to API Testing guide Q27 on eventual consistency, and Q26 on webhook idempotency/retry testing) layered on top of, not replaced by, the contract check itself.

---

## HARD

### 11. Your provider team wants to make a change that would break the contract for one specific consumer, but the change is needed for a different, more strategically important consumer. How does contract testing help navigate this, and what's the actual resolution process?

**Answer:** Contract testing's value here isn't resolving the conflict automatically — it's **surfacing it clearly and early** rather than as a surprise production incident:
- **The provider's verification pipeline fails visibly against the affected consumer's contract** the moment the breaking change is attempted, giving concrete, specific evidence of exactly what breaks (which field, which consumer) rather than a vague "this might affect someone downstream."
- **This becomes an explicit cross-team negotiation, not a technical override** — the provider team can't just ignore a failing contract verification and deploy anyway (if `can-i-deploy`, Q9, is properly gating the pipeline); resolving it requires either: (a) designing the change to be backward-compatible (additive, versioned, or negotiated field-level compromise satisfying both consumers), (b) explicitly coordinating a breaking-change migration with the affected consumer team (they update their contract/implementation in lockstep with the provider's change, verified together before either side deploys), or (c) versioning the API/contract (Q12) so both old and new consumers are served correctly during a transition period.
- **This is exactly the scenario contract testing is designed to force into the open early** — rather than the alternative (no contract testing, the change ships, the affected consumer breaks in production, and the org discovers the conflict via an incident instead of a pre-deploy pipeline failure with a clear, specific message about exactly what and whom it affects).

---

### 12. How do you version contracts/APIs in a Pact-based workflow when a provider needs to support multiple, incompatible consumer expectations simultaneously during a migration?

**Answer:**
- **Tag-based contract versioning in the broker** — Pact Broker supports tagging contract and verification versions (e.g. by consumer application version, or by environment/deployment tag), so a provider can verify against *multiple* tagged contract versions simultaneously (an old consumer's still-deployed contract and a new consumer version's updated contract), rather than the broker only ever holding one "current" contract per consumer.
- **Provider supports both old and new shapes during the transition window** — mirrors the general API backward-compatibility approach (API Testing guide Q16), with contract verification explicitly run against both the old consumer's contract (still passing, unchanged) and the new consumer's updated contract (verifying the new expected shape) in the same CI run, giving concrete proof neither side is broken during the migration.
- **Deployment-tag-aware `can-i-deploy` checks** — using environment/deployment tags correctly (Q9) ensures the check reflects "what's actually live in production right now" (which might still include the old consumer version) rather than an idealized "latest contract only" view, which is what prevents a provider from prematurely dropping support for a still-deployed old consumer.
- **Explicit contract retirement once migration completes** — once the old consumer is fully migrated/decommissioned, its now-obsolete contract should be explicitly retired/deleted from the broker (Pact Broker supports this) so it stops being a verification requirement going forward — leaving stale contracts around indefinitely creates unnecessary ongoing verification burden and confusion about what's actually still a real dependency.

---

## EXPERT

### 13. Design a contract testing rollout strategy for an organization with 100+ microservices and no existing contract testing practice, where teams are currently relying entirely on a slow, flaky shared-staging E2E test suite to catch cross-service breaking changes (mirroring the CI/CD guide's large-scale integration gap scenario). What's your adoption sequence and how do you measure success?

**Answer:**
- **Start with the highest-incident-correlation service pairs, not a blanket mandate** — mine historical incident data for which producer/consumer relationships have actually caused the most cross-service breaking-change incidents, and pilot contract testing on those specific relationships first, since this both delivers the most immediate risk reduction and produces the most compelling internal case-study evidence for wider rollout (mirrors the phased-pilot reasoning from the BDD guide's large-scale adoption question).
- **Run contract testing in parallel with the existing E2E suite initially, not as an immediate replacement** — don't remove the safety net of the (admittedly slow/flaky) E2E suite until contract testing has demonstrated it actually catches the class of bugs the E2E suite was catching, for a meaningful burn-in period; prematurely removing an existing (if imperfect) safety net before the replacement is proven is a common, costly mistake in large migrations.
- **Invest in shared broker infrastructure and tooling early, centrally** — a single, well-supported Pact Broker instance (or equivalent) with CI templates/reusable pipeline snippets for the common consumer-test and provider-verification patterns, so 100 teams aren't each solving the same broker-integration and CI-wiring problem independently (mirrors the "shared tooling, team-owned test cases" principle from the API Testing guide's microservices framework design question).
- **Make contract publishing/verification part of the standard service scaffolding/template**, not an opt-in each team must remember — new services and new consumer relationships should get contract testing wired in by default from creation, so the practice compounds forward rather than requiring an ever-growing retrofit backlog against existing services.
- **Measure success via reduction in the specific failure mode being targeted** — track cross-service breaking-change incidents specifically (not overall incident count, which has many unrelated causes) before and after rollout per adopted service pair, plus E2E suite runtime/flakiness trend as contract testing absorbs more of the interface-correctness verification burden that the E2E suite used to (imperfectly) provide; these targeted metrics make the business case concrete rather than relying on "contract testing is best practice" as an abstract justification.
- **Plan the eventual E2E suite scope reduction explicitly, as a deliberate later phase** — once contract testing coverage across the most critical service relationships is mature and proven (via the metrics above), deliberately shrink the E2E suite's scope to the genuinely small set of true cross-cutting business-flow scenarios that contract testing structurally can't cover (Q5), rather than leaving a bloated, slow, largely-redundant E2E suite running indefinitely alongside contract testing out of institutional inertia — the entire point of the investment is to eventually retire the slow, flaky, over-scoped integration suite it was meant to replace.