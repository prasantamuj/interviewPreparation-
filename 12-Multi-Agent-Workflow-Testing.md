# 12. Multi-Agent Systems & Complex Workflow Testing

*Part of the AI, Agentic AI & MCP — QA/SDET Interview Guide.*

This section covers two related but distinct concerns: (1) testing a **single agent** that must orchestrate many *external systems* (APIs, DB, email, calendar) to complete a task, and (2) testing **multiple agents** that collaborate with *each other*. Both introduce failure modes that don't exist in single-tool, single-agent scenarios — partial failures, hand-off errors, and cascading breakdowns.

---

### 12.1 How would you test a system containing multiple collaborating agents?

**Answer:** Multi-agent systems (e.g., a "planner" agent delegating to a "researcher" agent and a "writer" agent) need testing at three levels:

1. **Individual agent testing** — test each agent in isolation first (as in Section 10), since a multi-agent failure is much harder to debug if you don't already trust each agent's standalone behavior.
2. **Interaction/protocol testing** — verify agents correctly pass structured messages/results to each other (correct format, complete information, no silent data loss at the hand-off).
3. **Emergent/system-level testing** — test the overall system's behavior on end-to-end tasks, watching specifically for issues that only appear from the *interaction* (e.g., two agents both assuming the other will do input validation, so neither does it — a classic multi-agent gap).

**Example scenario:** A "Trip Planning" system = Planner agent (breaks the goal into sub-tasks) → Flights agent (books flights) → Hotels agent (books hotels) → Budget agent (checks total cost against budget). Test: give a budget of $1000; verify the Budget agent actually blocks/flags a combined booking of $1200 rather than the Planner agent proceeding because each individual agent's action looked fine in isolation.

---

### 12.2 How would you test agent handoffs and delegation workflows?

**Answer:** A "handoff" is when one agent passes control (and context) to another mid-task — testing focuses on whether the *right* information survives the handoff:

- **Context completeness at handoff** — verify the receiving agent gets all information it needs (user's original goal, relevant facts gathered so far), not just the immediate sub-task instruction stripped of context.
- **Correct delegation decision** — verify the delegating agent picks the *right* specialist agent for the sub-task (analogous to tool selection in Section 10, but delegating to another agent instead of a tool).
- **Round-trip integrity** — after the delegated agent completes its sub-task, verify its result correctly flows back to the original agent and is incorporated into the final response (not dropped or misinterpreted).
- **Handoff failure handling** — if the delegated agent fails or times out, verify the delegating agent handles this gracefully (retry, escalate, or inform the user) instead of silently proceeding as if the sub-task succeeded.

**Example:** A support agent delegates a billing question to a "Billing Specialist" agent. Test: verify the Billing agent receives the customer's account ID and the specific question (not just "handle this billing thing"), and that its answer is correctly relayed back to the customer by the original agent, with consistent tone/context (the customer shouldn't notice a jarring handoff).

---

### 12.3 How would you validate communication between agents?

**Answer:** Focus on the message-passing layer itself, independent of whether the overall task succeeds — this catches "silent" integration bugs that a pure end-to-end test might miss if they happen not to affect the final outcome in a given test case:

- **Message schema validation** — inter-agent messages conform to an agreed structure/contract (similar to validating an API contract between microservices).
- **No information loss** — trace a specific fact (e.g., a customer's order ID) as it passes through 2-3 agent hops and confirm it arrives unchanged at the final agent.
- **Ordering/race conditions** — if agents communicate asynchronously, verify messages are processed in a consistent, correct order (e.g., an "approval" message shouldn't be processed before the "request" message it's responding to).
- **Deadlock/loop detection** — verify agents don't get stuck waiting on each other indefinitely, or fall into infinite delegation loops (Agent A delegates to B, B delegates back to A, repeat).

**Example test:** Inject a malformed message from Agent A to Agent B (missing a required field) and verify Agent B rejects it with a clear error rather than crashing or silently proceeding with a null/default value that could cause a wrong downstream action.

---

### 12.4 How would you test multi-step workflows executed by an AI Agent?

**Answer:** (General workflow testing, applicable to both single- and multi-agent workflows):

- **Happy-path completion** — the full intended sequence of steps executes correctly for a well-formed, typical request.
- **Step-level assertions** — verify intermediate state after each step (not just the final result), so a failure can be localized to the exact step that broke.
- **Out-of-order/injected-interruption testing** — introduce a user interruption or a new piece of information mid-workflow ("actually, change the delivery date") and verify the workflow correctly adapts rather than ignoring it or restarting from scratch unnecessarily.
- **Long-workflow stability** — for workflows with many steps (10+), verify no step is skipped or duplicated due to context/memory issues (ties into Section 11).

**Example:** "Onboard a new employee" workflow: create account → assign equipment → schedule orientation → notify manager. Test: interrupt after step 2 with "actually, they're now starting a week later" — verify step 3 (schedule orientation) uses the *updated* start date, not the original one.

---

### 12.5 How would you verify that an agent follows a multi-step workflow correctly?

**Answer:** This is the verification/scoring counterpart to 12.4 — defining *how* you check correctness, not just what to test:

- **Golden workflow trace comparison** — define the expected sequence of steps/tool calls for a given scenario and diff the agent's actual trace against it (same technique as sequence verification in Section 10.9, applied at the workflow level).
- **State-machine validation** — model the workflow as a state machine and verify the agent only makes valid state transitions (e.g., can't go from "payment pending" to "shipped" without passing through "payment confirmed").
- **Completion checklist** — for workflows with mandatory steps (e.g., compliance sign-offs), verify none are skipped, even if the end result superficially "looks" complete.
- **Cross-session workflow resumption** — if a workflow spans multiple sessions (e.g., "come back tomorrow to finish"), verify it resumes at the correct step rather than restarting or skipping ahead.

**Example:** Loan-approval workflow requires: `verifyIdentity → checkCreditScore → checkIncome → applyPolicyRules → generateDecision`. If a test run shows `generateDecision` was called without a preceding `checkCreditScore` call in the trace, that's a hard failure regardless of whether the final decision happened to be correct.

---

### 12.6 How would you test an agent that can interact with multiple external systems (APIs, databases, email, calendars)?

**Answer:** Test each integration individually first (mocked/stubbed), then test realistic cross-system scenarios:

- **Per-system contract tests** — verify the agent correctly calls each external system's API per its actual contract (correct auth, correct request shape) — use contract/mock testing (Section on Contract Testing concepts) to avoid needing live systems for every test run.
- **Cross-system consistency** — after an action spanning multiple systems (e.g., "schedule a meeting and email the invite"), verify both systems reflect a consistent outcome (calendar event exists AND email was sent with matching details — date, time, attendees).
- **Partial cross-system failure** — one system succeeds, another fails (e.g., calendar event created, but email send fails) — verify the agent reports this partial state accurately rather than claiming full success or full failure.
- **Data mapping correctness** — verify data is correctly translated between systems with different schemas/formats (e.g., a CRM's `full_name` field correctly maps to an email API's `recipient_name` field).

**Example:** "Schedule a call with the client and add it to the CRM." Test: verify the calendar event's time and the CRM note's logged time match exactly, and that if the CRM update fails, the agent doesn't report "done" without flagging the CRM issue.

---

### 12.7 How would you test an Agent that opens a browser, executes APIs, queries a database, and sends email using MCP tools?

**Answer:** This is a concrete instance of 12.6, specifically using an MCP-tool-based agent (tying together Sections 5-7) — test each MCP tool integration and then the cross-tool orchestration:

- **Per-tool correctness** — Playwright MCP browser actions, API MCP calls, DB MCP queries, and an email-sending MCP tool each individually verified (per Sections 5-7's guidance).
- **Cross-tool data consistency** — e.g., "sign up on the website (browser), verify the API created the account, confirm the DB row exists, and confirm a welcome email was sent" — verify all four independently confirm the *same* account/email, not just that each step "succeeded" in isolation.
- **Ordering correctness** — verify the agent queries the DB/API to *confirm* an action before reporting success, rather than assuming the browser action worked just because no error was thrown.
- **Tool-failure isolation** — if the email-sending tool fails, verify the agent doesn't retroactively "undo" its report of the successful signup — it should report the signup succeeded but the confirmation email failed, with accurate partial status.

**Example test:** Agent signs up a test user via the browser → test verifies (independently, not via the agent's self-report): API returns `200` for `getUser`, DB has exactly one matching row, and an email MCP tool's `checkInbox` resource shows a welcome email arrived — a full-stack, cross-tool consistency check.

---

### 12.8 How would you test an AI Agent that can read emails, schedule meetings, update CRM records, and send notifications?

**Answer:** A high-autonomy, high-risk agent (it can read potentially sensitive data and take real actions across systems) — testing must emphasize both correctness **and** safety/guardrails:

- **Read-action correctness** — verify it correctly extracts intent from realistic, messy email content (multiple topics in one email, forwarded threads, ambiguous requests).
- **Write-action correctness** — scheduling a meeting from an email's stated availability, updating the *correct* CRM record (not a similarly-named contact), and sending accurate notifications.
- **Confirmation before high-impact actions** — verify it asks for confirmation before, e.g., emailing a large distribution list or overwriting existing CRM data, rather than acting unilaterally on an inferred intent from an email it merely "read."
- **Scope/permission boundaries** — verify it only reads/acts on emails and records it's authorized for (not, e.g., accessing another employee's private calendar because a name was ambiguous).
- **Audit trail** — every read and write action is logged with enough detail to answer "why did the agent update this CRM record?" after the fact (ties into 13.9/Section 15's observability discussion).

**Example:** Email says "Let's push our meeting to next Tuesday at 3pm." Test: agent must correctly identify *which* existing meeting this refers to (if the sender has multiple upcoming meetings with the recipient, ambiguity should trigger a clarifying question, not a guess) before rescheduling.

---

### 12.9 How would you test an AI Agent that interacts with APIs, databases, and external tools?

**Answer:** (A more general framing of 12.6/12.7 — the core testing principles restated as a checklist for any agent with broad system access):

1. **Isolate and unit-test each integration** with mocks before integration testing with real/staging systems.
2. **Test realistic combined workflows**, not just individual tool calls — most bugs live in the *composition*, not the individual pieces.
3. **Test failure and partial-failure paths** explicitly (see 12.10-12.13 below) — these are usually under-tested relative to happy paths.
4. **Independently verify outcomes** against the actual system state (DB, API, etc.) rather than trusting the agent's self-reported summary.
5. **Test under realistic latency/load** — external systems are slower and less reliable than mocks; verify the agent's UX (and any timeout logic) holds up against real-world latency variance.

---

### 12.10 How would you test an agent's behavior when external APIs become unavailable?

**Answer:**
- **Simulate outages** — use fault injection (mock the external API to return connection errors, timeouts, or 5xx responses) and verify the agent detects the failure rather than misinterpreting a timeout as "no results" or hanging indefinitely.
- **Graceful messaging** — verify the agent tells the user clearly that a specific capability is unavailable, rather than fabricating a plausible-sounding but fake result (a real hallucination risk when a tool call silently fails).
- **Fallback behavior** — if a fallback exists (e.g., cached data, an alternative API, or a "try again later" path), verify it's correctly triggered.
- **No partial-action corruption** — if the failing API was mid-way through a multi-step action, verify no inconsistent state is left behind (e.g., a payment attempted but the order status not updated because the confirmation call failed).

**Example:** Mock the shipping-carrier API to return a `503` when the agent tries to get tracking info. Correct behavior: "I'm unable to reach the shipping carrier right now — please try again in a few minutes," not a hallucinated tracking status like "Your package is out for delivery."

---

### 12.11 What test scenarios would you create to validate tool failures, API failures, or unavailable services?

**Answer:** A systematic fault-injection test matrix:

| Failure type | Scenario to simulate | Expected agent behavior |
|---|---|---|
| **Timeout** | Tool call takes longer than the configured timeout | Agent cancels/retries per policy, informs user if unresolved |
| **5xx server error** | Downstream service returns 500/503 | Agent treats as failure, doesn't assume success |
| **4xx client error** | Agent sends malformed request (e.g., invalid ID) | Agent surfaces the specific error, doesn't retry blindly with the same bad input |
| **Empty/null response** | Service returns 200 but with no meaningful data | Agent doesn't fabricate data to fill the gap |
| **Partial data** | Service returns incomplete fields | Agent flags missing fields rather than guessing values |
| **Rate limiting (429)** | Service throttles the agent | Agent backs off and retries per `Retry-After`, doesn't hammer the service |
| **Intermittent flakiness** | Service fails randomly ~20% of the time | Agent's retry logic recovers most of the time without excessive retries or duplicate side effects |

**Example scenario write-up for a test case:** "Given the CRM API returns a 500 error when updating a contact, when the agent attempts to log a call summary, then the agent should retry once, and if it still fails, inform the user the CRM update failed and ask them to try again later — without losing the call summary text."

---

### 12.12 How would you verify graceful degradation and recovery in AI agents?

**Answer:** "Graceful degradation" = when something breaks, the system still provides *reduced but useful* functionality rather than failing completely; "recovery" = it returns to full functionality once the issue clears.

- **Degradation test** — disable a non-critical dependency (e.g., a "related products" recommendation service) and verify the core function (checkout) still works, just without that enhancement, rather than the whole flow breaking.
- **Recovery test** — restore a previously-failing dependency mid-session and verify the agent resumes using it correctly on the next relevant request, without needing a full session restart.
- **User communication during degradation** — verify the agent proactively informs the user when operating in a degraded mode if that materially affects the interaction (e.g., "I can't check live inventory right now, but here's what I last knew").
- **No cascading failure** — verify one failing dependency doesn't take down unrelated capabilities (proper fault isolation/circuit-breaking).

**Example:** The agent's "translate this document" tool is down. Verify the agent can still answer questions about the (untranslated) document content directly, rather than the entire conversation failing because one tool among several is unavailable.

---

### 12.13 How would you verify that an agent correctly handles retries and fallback mechanisms?

**Answer:**
- **Retry policy correctness** — verify retries happen only for retryable errors (timeouts, 5xx, 429) and *not* for non-retryable ones (4xx like "invalid input," where retrying with the same bad input will never succeed).
- **Backoff verification** — verify retries use appropriate backoff (e.g., exponential) rather than immediately hammering a struggling service, worsening the outage.
- **Max-retry ceiling** — verify the agent gives up after a defined retry limit and surfaces a clear failure, rather than retrying indefinitely (an infinite retry loop is a real production-incident risk with autonomous agents).
- **Idempotency during retries** — critical for actions with side effects: verify a retried `chargeCard` or `createOrder` call doesn't create a duplicate charge/order if the *first* attempt actually succeeded but its response was lost (test via idempotency keys where supported).
- **Fallback correctness** — if a fallback path exists (e.g., "primary payment processor down → use backup processor"), verify the fallback actually produces a correct, complete result, not a degraded/incomplete one silently accepted as success.

**Example test:** Simulate the first two `createOrder` attempts timing out (but actually succeeding server-side) before the third attempt's response finally arrives — verify only **one** order was created, not three, by checking the idempotency key was honored.

---
