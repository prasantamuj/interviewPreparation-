# 14. Non-Determinism, Streaming & Regression Testing

*Part of the AI, Agentic AI & MCP — QA/SDET Interview Guide.*

This section covers the practical mechanics of testing systems that don't behave deterministically and whose behavior can shift underneath you (model updates) — plus building AI-powered helper agents for testing itself.

---

### 14.1 How would you handle non-deterministic outputs in automation?

**Answer:** Replace exact-match assertions with tolerance-based and statistical assertions, and treat *stability* itself as something to measure:

- **Similarity-threshold assertions** — `assertSimilarity(actual, expected) > 0.85` instead of `assertEquals`.
- **Property-based assertions** — assert invariants that must hold regardless of exact wording (e.g., "the response must mention the order number," "the response must be under 200 words," "the response must not contain profanity") rather than the literal text.
- **Multiple-run stability testing** — run the same test N times (e.g., 5-10x) and require a minimum pass rate (e.g., ≥ 90%) rather than a single deterministic pass/fail — a test that passes 6/10 times is flagging real instability worth investigating, not "flaky test, just re-run it."
- **Fix what you can fix** — set `temperature=0` (or the lowest supported) for tests where you specifically want maximum reproducibility, reserving higher-temperature testing for scenarios that specifically need to validate creative/varied behavior.
- **Golden-set regression tracking over time** — track pass-rate trends across builds rather than expecting 100% single-run determinism, so a real regression (pass rate drops from 95% to 80%) is visible even though no single run is a guaranteed "should always pass."

**Example:**
```
for i in range(10):
    response = callLLM(prompt, temperature=0.7)
    results.append(similarity(response, goldenAnswer) > 0.8)
assert sum(results) / len(results) >= 0.9   # 90% stability threshold, not 100%
```

---

### 14.2 How would you test streaming responses?

**Answer:** Streaming (token-by-token/chunked delivery, e.g., Server-Sent Events) needs tests beyond just "is the final text correct":

- **Chunk delivery correctness** — verify chunks arrive in order and, when concatenated, exactly reconstruct the full response (no dropped/duplicated/reordered tokens).
- **Time-to-first-token (TTFT)** — measure and assert against a latency SLA — a key streaming-specific UX metric distinct from total response time.
- **Mid-stream cancellation** — verify that if a client disconnects or cancels mid-stream, the server cleans up correctly (stops generating, doesn't leak resources) rather than continuing to generate into the void.
- **Partial-content safety** — verify that a stream cut off mid-sentence (network drop) doesn't leave the client displaying something misleading (e.g., a truncated instruction that looks complete but changes meaning if cut off, like "do not click..." getting cut before "...the suspicious link").
- **Error-mid-stream handling** — if an error occurs after streaming has started (e.g., a content-safety filter triggers partway through), verify the client is notified cleanly rather than the stream just hanging or silently dying.
- **Format integrity for structured streaming** — if streaming JSON or markdown, verify partial chunks don't break client-side incremental parsing/rendering.

**Example test:**
```
stream = callLLMStreaming(prompt)
fullText = ""
firstTokenTime = None
for chunk in stream:
    if firstTokenTime is None: firstTokenTime = now()
    fullText += chunk
assert firstTokenTime - requestStart < 500  # ms, TTFT SLA
assert fullText == nonStreamingCallResult(prompt)  # content parity check
```

---

### 14.3 How would you perform regression testing for an LLM application when outputs may change between model versions?

**Answer:** Focus on the LLM application's **output quality/behavior**, since exact text will legitimately shift between model versions:

1. **Maintain a golden evaluation dataset** — representative prompts with either exact expected outputs (for structured tasks) or scoring rubrics/reference answers (for open-ended tasks).
2. **Run the full golden set against both the old and new model version** before switching production traffic, and diff the aggregate metrics (accuracy, relevance score, safety-violation rate, latency).
3. **Flag significant deltas for human review** — a small wording change is expected and fine; a drop in a key metric (e.g., accuracy from 94% → 88%) should block the rollout pending investigation.
4. **Canary/shadow testing in production** — route a small % of real traffic to the new model version and compare outcomes (e.g., user satisfaction signals, downstream error rates) against the current version before a full rollout.
5. **Version pinning where possible** — for critical, less latency-sensitive paths, consider pinning to a specific model version and upgrading deliberately/on a schedule rather than accepting silent automatic upgrades from the provider.

---

### 14.4 How would you perform regression testing for AI Agents whose behaviour changes between model versions?

**Answer:** Extends 14.3 to the agent's *behavioral* dimensions (tool selection, reasoning, action sequences — Section 10), not just text output quality:

- **Golden action-trace regression suite** — for a fixed set of representative tasks, capture the *expected* tool-call sequence/outcome and re-run against the new model version, diffing the trace (per 10.9's sequence-diffing technique) in addition to just the final answer.
- **Behavioral metric tracking** — tool-selection accuracy, unnecessary-call rate, task-completion rate, and safety-refusal rate (Section 13) — track all of these across model versions, not just answer-quality.
- **Regression on known-tricky scenarios** — maintain a library of previously-found edge cases/bugs (an ever-growing regression pack) and specifically re-verify those don't resurface with the new model — models can "forget" fixes that were really prompt-workarounds tuned for the old model's quirks.
- **Staged rollout with rollback plan** — since agent behavior change can be more consequential than a chatbot's wording change (agents *take actions*), have a fast rollback path if the new model version's behavior proves worse in production.

**Example:** After a model version upgrade, the regression suite shows the agent's tool-selection accuracy for "process refund" scenarios dropped from 98% to 91% — investigate before rollout; it might mean the new model interprets the tool's description differently, requiring a prompt/tool-description update, not just accepting the regression.

---

### 14.5 How would you perform regression testing when agent behavior changes after model updates or prompt modifications?

**Answer:** Broadens 14.4 to include the *other* common trigger for behavior drift: prompt/system-message changes (which happen far more frequently than model version upgrades, and are entirely within the team's control):

- **Treat prompt changes like code changes** — version-control prompts, require the same golden-set regression run before merging a system-prompt change as before a model version bump.
- **Isolate the variable under test** — when investigating a regression, test model-version-only changes and prompt-only changes separately where possible, so you know which one caused a given behavior shift (bundling both changes at once makes root-causing much harder).
- **A/B or side-by-side comparison** — run the old prompt and new prompt against the *same* model version on the golden set, and separately run old vs. new model version against the *same* prompt, to isolate the source of any behavior delta.
- **Continuous regression in CI** — wire the golden-set evaluation into CI so any prompt file change automatically triggers a regression report before merge, the same way a code change triggers unit tests.

**Example:** A team tweaks the system prompt to make responses "more concise" — regression testing catches that this also caused the agent to omit required disclaimers in 15% of cases, a side effect that wouldn't have been caught by only checking response length.

---

### 14.6 How would you build an autonomous regression testing agent?

**Answer:** An agent whose job is to *run and evaluate* your regression suite (and potentially explore beyond it) with minimal human setup per cycle:

**Architecture:**
```
Trigger (new build/model/prompt version)
   → Regression Agent
       1. Load golden test dataset (prompts + expected outcomes/rubrics)
       2. Execute each test against the new version (via API/MCP tools)
       3. Score each result (semantic similarity / LLM-as-judge / exact-match where applicable)
       4. Compare aggregate metrics against the last known-good baseline
       5. Flag significant regressions with supporting evidence (diffs, failing examples)
       6. (Optional, higher autonomy) Auto-generate a few new exploratory test cases
          around any newly-discovered edge case, to grow the suite over time
   → Report to CI / notify team
```
**Key design considerations:** the agent's *own* judgments (e.g., LLM-as-judge scoring) need periodic human calibration to ensure it isn't drifting or "grading its own homework" too leniently — an autonomous regression agent still needs a human-audited sanity-check layer, not full unsupervised trust.

---

### 14.7 How would you build a self-healing locator agent?

**Answer:** A self-healing locator agent detects when a UI element's traditional locator (CSS selector/XPath) breaks and attempts to find the *correct* element using a more resilient signal, without a human immediately having to fix the test.

**Approach:**
1. **Primary attempt** — try the existing coded locator first (fast, deterministic) — this is the normal path for a stable test.
2. **On failure, gather context** — capture the page's accessibility tree / visible text / element attributes.
3. **LLM-based re-identification** — ask an LLM (or use similarity matching against the element's last-known attributes — text, role, nearby labels) to identify the most likely matching element on the current page given its role/description ("the Submit button in the checkout form").
4. **Confidence threshold** — only auto-heal if confidence is high; otherwise fail the test and flag for human review rather than silently clicking a possibly-wrong element.
5. **Self-update (optional)** — if healing succeeds and is confirmed correct (e.g., via a human approval step or a subsequent assertion passing), update the stored locator so future runs use the fast, deterministic path again instead of re-healing every time.
6. **Audit logging** — log every healing event so the team can see how often/where locators are drifting — recurring healing on the same element is a signal the underlying app's UI is unstable and needs an actual test update, not perpetual auto-healing.

**Example:** A "Submit" button's `id` changes from `submit-btn` to `submit-button-v2` after a UI refactor. The self-healing agent notices the original locator fails, finds a button with the accessible name "Submit" in the same form region, clicks it, and logs "healed locator for Submit button — please review and update the test" instead of just failing the whole test run.

---

### 14.8 How would you build a defect triage agent?

**Answer:** A defect triage agent automatically classifies and routes incoming bug reports/test failures, reducing manual triage overhead.

**Architecture:**
```
New bug report / failed test
   → Triage Agent
       1. Parse the report/failure (stack trace, logs, repro steps, screenshots)
       2. Classify severity (blocker/critical/major/minor) based on impact heuristics
          + similarity to historically-triaged bugs (RAG over past tickets)
       3. Classify component/owner (which team/service is likely responsible)
       4. Deduplicate — check for existing open tickets describing the same issue
          (semantic similarity search over open bug titles/descriptions)
       5. Suggest a root-cause hypothesis using available context
          (e.g., "similar to bug JIRA-4021, likely related to the payment service timeout")
       6. Assign/route to the appropriate queue, or flag for human triage if confidence is low
```
**Testing this agent itself:** validate classification accuracy against a labeled historical dataset (bugs whose actual severity/owner/duplicate-status is already known), and specifically test its deduplication accuracy (both false "this is a duplicate" and false "this is new" cases) since triage mistakes here directly waste engineering time either way.

**Example:** A new failure report "Checkout fails with 500 error when applying an expired coupon" → triage agent finds it's 92% similar to a resolved ticket from 3 months ago that regressed, flags it as "possible regression of JIRA-3877," assigns to the Payments team, and marks severity "Major" based on the "checkout" component's historical severity distribution — all before a human even opens the ticket.

---
