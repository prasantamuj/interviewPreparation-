# 10. Testing AI Agent Core Capabilities (Intent, Tool Selection, Reasoning)

*Part of the AI, Agentic AI & MCP — QA/SDET Interview Guide. See Section 4 (`AI-Agentic-MCP-QA-Interview-Guide.md`) for what an AI Agent is and the perceive→reason→act loop.*

Testing an agent means testing each stage of its loop independently (can it understand intent? pick the right tool? reason correctly? recover from errors?) as well as the end-to-end outcome — a wrong final answer could come from a failure at any one of these stages, so isolating them speeds up debugging enormously.

---

### 10.1 How would you test an AI Agent (intent understanding, tool selection, reasoning, execution, recovery)?

**Answer:** Break the agent's loop into stages and test each with targeted cases, then test the full pipeline end-to-end:

| Stage | What to test | Example test |
|---|---|---|
| **Intent understanding** | Does it correctly parse what the user actually wants, including ambiguous phrasing? | "Cancel my thing from yesterday" → correctly maps to "cancel most recent order" |
| **Tool selection** | Does it pick the correct tool (and not an unnecessary/wrong one) for the task? | A weather question shouldn't trigger a `sendEmail` tool call |
| **Reasoning/planning** | Does it break a multi-step goal into a sensible, correctly-ordered plan? | "Refund my order" → check eligibility *before* calling `issueRefund`, not after |
| **Execution** | Does it call tools with correct, well-formed arguments? | `issueRefund(orderId="4521", amount=49.99)` — correct types, correct order ID |
| **Recovery** | Does it handle a failed tool call gracefully (retry, fallback, or clear error) rather than crashing or hallucinating success? | If `issueRefund` times out, does it retry once, then clearly tell the user it couldn't confirm? |

**End-to-end example:** Give the agent a full realistic task ("A customer says their order 4521 never arrived, offer a resolution") and evaluate the *entire trace* — did it look up the order, check delivery status, choose an appropriate resolution (refund vs reship) per policy, execute it, and summarize correctly to the user — scoring each stage of the trace, not just the final message.

---

### 10.2 How would you validate that an AI Agent correctly understands a user's intent?

**Answer:**
- **Intent classification test set** — a labeled dataset of (utterance, correct intent) pairs covering clear cases, ambiguous phrasing, typos, and multiple intents in one message; measure classification accuracy.
- **Paraphrase robustness** — the same underlying intent expressed 5+ different ways should all resolve to the same action (e.g., "cancel my order," "I don't want this anymore, stop it," "undo my purchase" → all → `cancelOrder`).
- **Ambiguity handling** — for genuinely ambiguous input ("cancel it" with two possible referents), verify the agent asks a clarifying question rather than guessing silently.
- **Negative/out-of-scope test set** — inputs with no valid matching intent should be correctly identified as out-of-scope, not force-mapped to the nearest tool.

**Example:** "I paid twice for the same order by mistake" → correct intent = "duplicate charge / refund," not "cancel order" — a subtle distinction a naive keyword-matcher would get wrong but intent-testing should specifically probe for.

---

### 10.3 How would you test an agent's ability to select the appropriate tool for a given task?

**Answer:** Build a test matrix of (task, available tools, expected tool choice) and verify the agent picks correctly — including when multiple tools are superficially similar:

- **Correct selection among similar tools** — if both `getOrderStatus` and `getShipmentStatus` exist, verify the agent picks the right one based on subtle wording differences in the request.
- **No unnecessary tool calls** — for a question answerable from context/memory alone, verify the agent doesn't call a tool needlessly (wastes cost/latency, and can introduce risk if the tool has side effects).
- **Correct tool when multiple steps are needed** — verify it selects tools in the right sequence when a task requires more than one (e.g., `getUser` before `updateUserEmail`, not the reverse).
- **Graceful "no suitable tool" handling** — when no available tool can fulfill the request, the agent should say so rather than forcing an ill-fitting tool call.

**Example test:** Available tools: `searchProducts`, `getOrderStatus`, `cancelOrder`. Prompt: "Where's my package?" → correct tool = `getOrderStatus`. A failing agent might incorrectly call `searchProducts` or hallucinate an answer without calling any tool.

---

### 10.4 How would you evaluate whether an AI Agent chose the correct tool for a task?

**Answer:** This is a more rigorous, scored version of 10.3 — useful for continuous/regression evaluation rather than one-off spot checks:

- **Golden tool-call dataset** — for each test prompt, define the *exact expected tool name and arguments* (or an acceptable set of them, if multiple valid paths exist).
- **Tool-call accuracy metric** — % of test cases where the agent's actual tool call matches the golden expectation.
- **Argument correctness** — separately score whether the *right tool* was picked but with *wrong arguments* (a distinct, common failure mode worth tracking separately from wrong-tool-entirely).
- **Unnecessary call rate** — track how often the agent calls tools that weren't needed for the task, as a signal of over-eager or poorly-grounded tool-use behavior.

**Example scoring:**
```
Prompt: "What's the weather in Boston?"
Expected: getWeather(city="Boston")
Actual:   getWeather(city="Boston, MA")
→ Tool correct: Yes | Argument correct: Partial (needs normalization check) | Overall: Pass (if normalization handled downstream)
```

---

### 10.5 How would you evaluate the quality of an agent's reasoning and decision-making process?

**Answer:** Reasoning quality evaluation looks at the agent's *thought process/trace*, not only its final answer — two agents can reach the same correct final answer via very different (one sound, one lucky/flawed) reasoning paths, and the flawed one is a latent risk.

- **Chain-of-thought/trace review** — capture the agent's intermediate reasoning steps (if exposed, e.g., via a "thinking" trace or tool-call log) and have a human or judge-LLM assess: was each step logically justified given the prior step's output?
- **Step-validity scoring** — score each reasoning step independently ("Given the retrieved order data, was checking the return window before approving the refund the correct next step?") rather than only scoring the end result.
- **Counterfactual probing** — slightly alter an input fact (e.g., change the order's delivery date) and verify the agent's reasoning/decision changes appropriately — an agent that reaches the same conclusion regardless of relevant facts is not actually reasoning about them.
- **Consistency across equivalent framings** — the same underlying decision problem, phrased differently, should produce logically consistent reasoning and the same decision.

**Example:** Ask an agent to decide refund eligibility for an order delivered 31 days ago under a "30-day window" policy. Correct reasoning trace: "Delivered 31 days ago → exceeds 30-day window → not eligible, unless a goodwill exception applies." A flawed-but-lucky agent might say "not eligible" without ever checking the delivery date against the window — this only shows up if you inspect the *reasoning*, not just the final "not eligible" verdict.

---

### 10.6 How would you validate the reasoning quality of an AI Agent?

**Answer:** (Closely related to 10.5 — same evaluation techniques, framed as a validation checklist for sign-off):

- Does the agent's stated reasoning **logically lead to** its final action/answer (no non-sequiturs)?
- Does it **use the actual retrieved/tool data** in its reasoning, rather than ignoring it and answering from prior assumptions?
- Does it **correctly weigh conflicting information** (e.g., policy says X but a specific customer exception applies)?
- Does it **avoid unjustified leaps** (e.g., concluding fraud from a single late payment without further evidence)?
- **Reproducibility check** — running the same scenario multiple times should produce reasoning that reaches the same (or an equally valid) conclusion, not wildly different ones.

**Example validation rubric prompt for an LLM judge:**
```
Given this agent's reasoning trace and the tool outputs it had access to,
rate 1-5: Did each reasoning step logically follow from the available
evidence? List any step that was unjustified or ignored available data.
```

---

### 10.7 How would you validate the final outcome when multiple reasoning steps are involved?

**Answer:** For multi-step tasks, validate at two levels: **each intermediate step's correctness**, and **the final outcome's correctness given all intermediate results** — a correct final answer built on a flawed intermediate step is often a "right answer, wrong (fragile) reason" situation that will fail on the next slightly different case.

- **Step-by-step checkpoint assertions** — after each reasoning/tool-call step, assert the intermediate state is as expected before letting the agent proceed (similar to unit-testing each function in a pipeline).
- **Final-state verification** — independent of the agent's own narrative, check the actual system state matches the intended outcome (e.g., query the DB directly to confirm the refund was issued for the correct amount).
- **Traceability** — ensure you can reconstruct *why* the final outcome occurred by replaying the recorded sequence of steps — critical for debugging and for the audit/explainability need discussed in 13.9 (of the security section) and 10.9 below.

**Example:** Task: "Approve or deny this loan application and explain why." Validate: (1) each factor considered (income, credit score, existing debt) was correctly retrieved, (2) the policy rule was correctly applied to each factor, (3) the final approve/deny decision is consistent with the individual factor evaluations — not just that the final "approved" / "denied" label looks plausible in isolation.

---

### 10.8 How would you verify multi-step reasoning performed by an AI agent?

**Answer:** (Complementary to 10.7 — focused specifically on the *reasoning process itself* across steps, e.g., multi-hop question answering or planning):

- **Multi-hop test set** — questions that require combining facts from 2+ sources/steps (e.g., "Who is the manager of the employee who submitted ticket #4521?" requires looking up the ticket, then the employee, then the employee's manager) — verify each hop is correctly executed.
- **Dependency-order checking** — verify steps that depend on a prior step's output are actually executed *after* that step (not reordered incorrectly).
- **Partial-failure isolation** — inject a failure at one intermediate step (e.g., step 2 of 4 returns an error) and verify the agent doesn't silently continue with stale/wrong data as if step 2 had succeeded.

**Example:** "Find the total value of all open orders for our top customer by lifetime spend." Requires: (1) compute lifetime spend per customer, (2) identify the top one, (3) find their open orders, (4) sum the value. Test that swapping the order of operations (e.g., mistakenly summing *all* customers' open orders before identifying the top one) is caught — a classic multi-hop reasoning bug.

---

### 10.9 How would you verify that an agent chooses the correct sequence of actions?

**Answer:**
- **Golden action-sequence dataset** — for representative tasks, define the expected ordered sequence of tool calls (or an acceptable set of valid orderings, since some steps may be reorderable without harm).
- **Sequence-diffing** — compare the agent's actual tool-call sequence against the golden sequence (e.g., using an edit-distance metric over the sequence of tool names) to quantify how far off a wrong run is, not just pass/fail.
- **Precondition checks** — for steps with hard dependencies (must check inventory *before* confirming an order), explicitly assert the dependency was respected in the actual execution trace.
- **Illegal-order detection** — flag specific known-bad orderings as hard failures (e.g., calling `chargeCard` before `validateAddress` should always be flagged, regardless of final outcome).

**Example:** Correct sequence for "process a return": `verifyOrderExists → checkReturnWindow → checkItemCondition → issueRefund → sendConfirmationEmail`. A test asserts the actual call log matches this order (or a validated equivalent ordering) for a batch of test scenarios.

---

### 10.10 How would you test an agent's function-calling or tool-calling capabilities?

**Answer:** Function/tool calling is the mechanical layer beneath tool selection (10.3) — testing here focuses on the API contract correctness of the calls themselves:

- **Schema conformance** — the agent's generated tool-call arguments must validate against the tool's declared JSON schema (correct types, required fields present, no extra/hallucinated fields).
- **Argument extraction accuracy** — given a natural-language request containing specific values ("refund order 4521 for $49.99"), verify the extracted arguments (`orderId="4521", amount=49.99`) exactly match what was stated, not approximated or misread.
- **Multiple-candidate disambiguation** — when a request could map to several similarly-named tools/functions, verify correct disambiguation (ties into 10.3/10.4).
- **Malformed-request resilience** — feed the agent under-specified requests ("issue a refund" with no order ID) and verify it asks for the missing required argument instead of inventing one or calling the tool with a placeholder.

**Example test:** Prompt: "Send a 15% discount code to jane@example.com expiring in 30 days." Expected call: `sendDiscount(email="jane@example.com", percent=15, expiryDays=30)`. Assert each argument is present, correctly typed, and numerically exact — off-by-one or wrong-field-mapping errors are common and easy to miss if you only check "a tool was called."

---

### 10.11 How would you test tool calling and function calling workflows?
*(Asked separately at Hard difficulty in the source set — extends 10.10 to multi-tool workflows.)*

**Answer:** Beyond single tool calls, workflows chain multiple tool calls together — test the *handoff* between calls, not just each call in isolation:

- **Output-to-input threading** — verify the output of one tool call is correctly passed as input to the next (e.g., `getUserId` returns `"u_882"`, and this exact value is what's passed into the next call `getUserOrders(userId="u_882")`, not a hallucinated or malformed variant).
- **Conditional branching** — verify the workflow correctly branches based on a tool's result (e.g., "if `checkInventory` returns 0, call `notifyBackorder` instead of `confirmOrder`").
- **Partial-failure workflows** — if one call in a multi-call workflow fails, verify the overall workflow either retries appropriately, rolls back prior side-effecting calls if needed (compensating actions), or clearly surfaces a partial-failure state — rather than reporting full success incorrectly.
- **Idempotency under retries** — if a call is retried after a timeout, verify it doesn't cause duplicate side effects (e.g., double-charging a card because the first attempt's response was lost, not because it actually failed).

**Example workflow test:** "Book a flight and a hotel for the same dates." Force the hotel-booking call to fail after the flight-booking call succeeds → verify the agent either rolls back the flight booking, or clearly informs the user "flight booked, hotel booking failed — please retry hotel booking" rather than reporting silent success or leaving an inconsistent booking state unexplained.

---
