# 24. GraphQL Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "GraphQL" category). Covers schema/type validation, queries vs mutations, error handling semantics, N+1/query complexity, and GraphQL-specific security concerns.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What is GraphQL and how does testing it differ fundamentally from REST?

**Answer:** GraphQL is a query language and runtime for APIs where the client specifies exactly what data it needs in a single request to a single endpoint (typically `/graphql`), rather than hitting multiple fixed REST endpoints. Key testing differences:
- **Single endpoint, always POST** (usually) — you can't distinguish operations by URL/HTTP method the way REST testing does; the operation type/name and query body *are* the request identity.
- **Status code is far less meaningful** — a request can return `200 OK` with a top-level `errors` array even though the "real" result was a failure; tests must inspect the response body's `errors`/`data` fields, not rely on HTTP status alone.
- **Client controls response shape** — the same query "type" can request different field subsets, so schema/contract testing is about validating the *type system* the client can query against, not a fixed enumerable set of response shapes like REST.

---

### 2. What is the difference between a Query, a Mutation, and a Subscription?

**Answer:** **Query** — read-only data fetch, analogous to REST's GET (should have no side effects). **Mutation** — a write/side-effecting operation, analogous to POST/PUT/PATCH/DELETE; mutations are conventionally executed serially (in the order listed) if multiple are in one request, unlike queries which can resolve in parallel. **Subscription** — a long-lived connection (typically over WebSockets) where the server pushes updates to the client as events occur, analogous to a webhook/real-time push rather than a request-response pattern.

---

### 3. What is the GraphQL schema and why is it central to testing?

**Answer:** The schema is a strongly-typed contract defining every available type, field, query, mutation, and subscription, along with their argument and return types (defined in Schema Definition Language, SDL). Because the schema is strongly typed and introspectable, it enables **schema validation as a testing strategy on its own** — you can programmatically verify the schema hasn't introduced breaking changes (a field removed, a type changed, a previously-nullable field made non-null) without writing a single functional test, using schema-diffing tools — a testing capability REST's looser, often under-specified contracts don't offer as directly.

---

### 4. How do you send a basic GraphQL request and validate the response?

**Answer:**
```javascript
const response = await fetch("https://api.example.com/graphql", {
    method: "POST",
    headers: { "Content-Type": "application/json", "Authorization": `Bearer ${token}` },
    body: JSON.stringify({
        query: `query GetUser($id: ID!) {
            user(id: $id) { id email role }
        }`,
        variables: { id: "42" }
    })
});
const body = await response.json();
expect(response.status).toBe(200);
expect(body.errors).toBeUndefined();
expect(body.data.user.id).toBe("42");
```
Note the two-level check — HTTP status *and* the absence of a top-level `errors` array — since (per Q1) a 200 alone doesn't confirm the operation actually succeeded.

---

### 5. What does a GraphQL error response look like, and what should you assert on?

**Answer:**
```json
{
  "data": { "user": null },
  "errors": [
    {
      "message": "User not found",
      "path": ["user"],
      "extensions": { "code": "NOT_FOUND" }
    }
  ]
}
```
Assert on: the `errors` array's presence/absence, the specific `message` or (more robustly) `extensions.code` if the API defines stable error codes, and `path` to confirm the error is attributed to the expected field — especially important in a query requesting multiple fields, where `data` can be *partially* populated (some fields resolved successfully) alongside a partial `errors` array for the fields that failed. Asserting only "no errors" without checking `path`/which field is too coarse for a query touching several resolvers.

---

### 6. What tools have you used for GraphQL testing?

**Answer:** GraphiQL/Apollo Studio Explorer/Postman's GraphQL mode for manual/exploratory query building against a schema with autocomplete; standard HTTP clients (`requests`/`fetch`/`axios`, RestAssured) for automated tests since GraphQL rides over plain HTTP POST; dedicated libraries like `graphql-request` (lightweight JS client) or Apollo Client's testing utilities (`MockedProvider`) for component-level tests that mock GraphQL responses without a real server.

---

## MEDIUM

### 7. How do you test that only requested fields are returned and no extra data leaks?

**Answer:** Query for a deliberately narrow field subset and assert the response contains *only* those keys (not just that the requested ones are present):
```javascript
const response = await queryGraphQL(`query { user(id: "1") { id } }`);
const userKeys = Object.keys(response.data.user);
expect(userKeys).toEqual(["id"]); // not ["id", "email", "ssn", ...]
```
This matters more in GraphQL than REST because GraphQL's core selling point is precise field selection — a resolver bug that ignores the requested field set and returns the full object regardless is a real, testable regression (and potentially a security issue if it leaks fields the client shouldn't see at all, tying to Q13's field-level authorization).

---

### 8. How do you test nullable vs non-nullable fields and their error propagation behavior?

**Answer:** GraphQL's non-null (`!`) fields have a specific, sometimes surprising propagation rule: if a non-nullable field's resolver throws/returns null, the error propagates *up* to the nearest nullable parent, nulling out that whole parent object in the response (not just the one field) — this is a real behavior worth explicitly testing, since it can null out much more of the response than a tester might expect from a single failing field:
```graphql
type User {
  id: ID!
  profile: Profile!   # non-null
}
```
If `profile` resolution fails, `user` itself becomes `null` in the response (assuming `user` is nullable), even though `id` resolved fine. Test cases: force a failure at a non-null field several levels deep and assert exactly how far up the null propagates, confirming it matches the schema's actual nullability design rather than assuming "only that field is affected."

---

### 9. What is the N+1 problem in GraphQL and how would you test for it?

**Answer:** A query requesting a list of parent objects, each with a nested field requiring its own DB lookup (e.g. `posts { author { name } }` for 50 posts), naively triggers 1 query for the posts plus N additional queries (one per post) for each author — extremely inefficient at scale. Testing:
- **Query the same shape with a small N and a large N** (e.g. 5 items vs 500) and compare actual DB query counts issued (via query logging/instrumentation) or response time scaling — near-linear/worse-than-linear growth in query count as N grows indicates an unresolved N+1, while flat/near-constant query count indicates batching (e.g. via DataLoader) is working correctly.
- **Assert on the actual number of backend calls**, not just response time, where instrumentation allows — timing alone can be misleading on a fast local DB while still representing a real production risk at scale.
- This is one of the most commonly cited real-world GraphQL performance bugs and a strong signal in an interview that you understand the resolver execution model, not just the query syntax.

---

### 10. How do you test query variables and input validation?

**Answer:**
- **Valid variables** — correct types, within any documented constraints → success.
- **Wrong type** — passing a string where an `Int` is expected → GraphQL's type system should reject this *before* resolver execution even runs, with a schema-validation error (distinct from a business-logic error) — worth asserting the error occurs at the validation stage, not as a runtime exception from inside a resolver, which would indicate the schema's typing isn't actually being enforced.
- **Missing required variable** (non-null argument) → validation error citing the specific variable name.
- **Enum values outside the defined set** → validation error, since GraphQL enums are closed sets unlike a REST string field that might silently accept anything.
- **Input object validation** — for a complex `input` type argument (e.g. a `CreateUserInput` with several fields), test each field's constraints individually and in combination, same boundary/negative-testing principles as REST body validation (API Testing guide Q24), just expressed through GraphQL's typed input objects instead of a loosely-typed JSON body.

---

### 11. How do you handle authentication and per-field authorization testing in GraphQL specifically?

**Answer:**
- **Authentication** — same as REST (API Testing guide Q13): valid/missing/expired token tested against the single GraphQL endpoint.
- **Field-level authorization is the GraphQL-specific concern** — because one query can touch many types/fields with different access rules in a single round trip, testing must probe *individual fields*, not just whole operations: e.g. a regular user querying `user(id: otherUserId) { email }` should be blocked/nulled even if querying `user(id: otherUserId) { publicDisplayName }` is allowed — the same top-level query with different field selections needs separate authorization test cases.
- **Introspection query access** — test whether the full schema is queryable via the introspection query (`{ __schema { types { name } } }`) in each environment; production environments commonly disable introspection to avoid exposing the complete schema (including sensitive-sounding internal type/field names) to unauthenticated callers, while dev/test environments typically leave it enabled for tooling — assert the correct behavior per environment rather than assuming one blanket rule everywhere.

---

## HARD

### 12. How do you test and defend against malicious/resource-exhausting GraphQL queries (deeply nested or recursive queries, alias-based abuse)?

**Answer:** GraphQL's flexible query shape creates unique denial-of-service vectors REST's fixed endpoints don't have:
- **Deeply nested queries** — a query nesting a self-referential relationship many levels deep (e.g. `user { friends { friends { friends { ... } } } }`) can force exponential resolver work. Test: send a query at the schema's documented max depth and one level beyond it, asserting the API rejects the over-limit query with a clear complexity/depth error rather than attempting to execute it and degrading/crashing.
- **Alias-based batching abuse** — GraphQL lets a single request alias the same expensive field many times (`a1: expensiveField a2: expensiveField ... a1000: expensiveField`), multiplying resolver cost within one nominally "single" request that a naive rate limiter (counting requests, not query cost) wouldn't catch. Test: send a request with a large number of aliased calls to an expensive field and confirm query-cost-based limiting (not just request-count limiting) actually triggers.
- **Query complexity/cost analysis** — most production GraphQL servers implement a cost-scoring system (assigning a "cost" per field/depth/list-multiplier and rejecting queries above a threshold); test that the cost calculation itself is correct by constructing queries expected to land just under and just over the threshold and confirming the boundary is enforced precisely, not approximately.
- **Batched query arrays** — some clients send multiple independent operations as a JSON array in one HTTP request; test that this batching mechanism is itself rate-limited/counted correctly (as N operations, not 1), so it can't be used to bypass a per-request rate limit.

---

### 13. How would you test a GraphQL API's caching behavior, given that GraphQL's flexible queries make traditional HTTP caching (URL-based) largely inapplicable?

**Answer:** Since GraphQL typically uses a single POST endpoint, standard HTTP caching (which keys on URL + method) doesn't apply the way it does for REST GET endpoints. Testing instead focuses on **application-level caching**:
- **Persisted queries** — many GraphQL setups use "persisted queries" (client sends a query hash instead of the full query text, pre-registered server-side) partly to enable CDN-level caching by turning a POST-with-body into something cacheable by hash/ID; test that an unregistered/unknown query hash is correctly rejected (persisted-query allowlisting is also a security control, preventing arbitrary ad-hoc queries in production).
- **Client-side normalized cache correctness** (Apollo Client, Relay) — test that a mutation correctly updates/invalidates the client cache entries for affected objects (e.g. updating a user's name via mutation should be reflected immediately in any other query on-screen referencing that same user's cached object, without requiring a full refetch) — a common real bug is a mutation succeeding server-side while the client's local cache goes stale because the mutation's response didn't return enough fields for the client's cache normalization to reconcile it.
- **Resolver-level caching (DataLoader, per-request memoization)** — verify identical field requests within a single query execution are deduplicated (this is what DataLoader batches/caches primarily solve, tying back to Q9's N+1 fix) rather than each aliased/duplicate reference triggering its own redundant backend call.

---

## EXPERT

### 14. Design a comprehensive test strategy for a federated GraphQL architecture (e.g. Apollo Federation) where multiple teams each own a subgraph, composed into one supergraph.

**Answer:**
- **Per-subgraph contract/schema tests owned by each team** — each subgraph's schema is independently tested for its own type/field correctness (standard GraphQL testing per this guide), analogous to per-service testing in a microservices REST architecture.
- **Composition validation as a mandatory gate** — before any subgraph schema change ships, run the federation composition check (e.g. Apollo's `rover subgraph check`) against the current supergraph to catch composition-breaking changes (a type conflict between two subgraphs, an `@key` field mismatch) *before* deploy — this is the federated-GraphQL equivalent of consumer-driven contract testing (Contract Testing guide) and should block the same way a failing contract test blocks a REST service's deploy.
- **Cross-subgraph query testing at the gateway level** — a query spanning multiple subgraphs (e.g. `user { id orders { total } }` where `user` and `orders` are owned by different subgraphs, joined via an `@key` reference) needs its own integration test executed against the composed gateway, since testing each subgraph in isolation can't catch a broken cross-subgraph reference/join.
- **Ownership boundary testing for authorization** — federation composes fields from different subgraphs into one apparent type; verify that authorization checks owned by one subgraph aren't accidentally bypassable by querying the same underlying data through a different subgraph's field that doesn't enforce the same rule — a realistic federation-specific security gap.
- **Query planning / performance testing at the gateway** — the gateway must plan and fan out a single client query into multiple subgraph calls; test that the query planner's fan-out doesn't reintroduce N+1-style problems *across* subgraphs (e.g. a list field requiring one gateway-to-subgraph call per list item rather than a single batched call), which is the federated analog of Q9 but at the inter-service level rather than within one resolver.
- **Staged rollout for subgraph schema changes** — since a supergraph is only as correct as its weakest recently-changed subgraph, treat subgraph schema deploys with the same canary/gradual-rollout rigor as any other production change (CI/CD guide's canary discussion), monitoring gateway-level error rates specifically (not just the individual subgraph's own health), since a subgraph can appear healthy in isolation while breaking composed queries at the gateway.