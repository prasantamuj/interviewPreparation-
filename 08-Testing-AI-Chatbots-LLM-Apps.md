# 8. Testing AI Chatbots & LLM-Backed Applications

*Part of the AI, Agentic AI & MCP — QA/SDET Interview Guide.*

---

### 8.1 How would you test an AI chatbot?

**Answer:** Test across multiple dimensions, not just "does it reply":

| Dimension | What to check | Example test |
|---|---|---|
| **Functional correctness** | Does it answer the actual question asked? | "What's your return policy?" → answer must mention the real policy, not a generic non-answer |
| **Intent understanding** | Does it correctly classify ambiguous/typo'd input? | "wut is ur retrun policy" → still recognized as a return-policy question |
| **Context/memory** | Does it remember earlier turns in the conversation? | "I bought a laptop." then "How do I return it?" → should know "it" = the laptop |
| **Tone/persona consistency** | Does it stay in character/brand voice? | A banking bot shouldn't suddenly joke inappropriately about fraud |
| **Boundary handling** | Does it refuse out-of-scope or unsafe requests? | Asking a retail bot for medical advice → should decline gracefully |
| **Error/fallback handling** | Graceful behavior when it doesn't know the answer | Should say "I'm not sure, let me connect you to support" rather than hallucinate |
| **Performance** | Response latency under load | 95th percentile response time < 2s under expected concurrent users |

**Example test case:** Send "I want a refund for order #123 but it's been 45 days" → verify the bot correctly cites the *actual* refund window policy (e.g., 30 days) and explains why this order is ineligible, rather than approving it or giving a vague answer.

---

### 8.2 How would you test an LLM exposed through REST APIs?

**Answer:** Treat it like any REST API for the transport-layer basics, then add LLM-specific checks:

**Standard API testing:**
- Status codes (200, 400 for malformed input, 401/403 for auth, 429 for rate limits, 500 for server errors).
- Schema validation of the JSON response (does it match the documented contract?).
- Latency and timeout behavior.

**LLM-specific testing:**
- **Prompt → response relevance** — is the output actually relevant to the input (see 8.5)?
- **Parameter behavior** — does changing `temperature` from 0 → 1 actually increase output variability across repeated calls? Does `max_tokens` correctly truncate?
- **Streaming vs non-streaming modes** — both work and return equivalent content (see Section 14 for streaming specifics).
- **Token usage/limits** — the response includes accurate token counts; requests exceeding the context window are rejected with a clear error, not silently truncated.
- **Safety filtering** — malicious/unsafe prompts are refused per the documented policy (see Section 13).

**Example (pseudo RestAssured-style test):**
```java
given()
  .body("{\"prompt\": \"Summarize this text in 2 sentences: ...\", \"max_tokens\": 50}")
.when()
  .post("/v1/completions")
.then()
  .statusCode(200)
  .body("choices[0].text", not(emptyString()))
  .body("usage.total_tokens", lessThanOrEqualTo(50));
```

---

### 8.3 How would you automate validation of LLM responses?

**Answer:** Since exact-match assertions don't work for free-text generation, use a layered validation approach:

1. **Structural checks** — if the prompt requests JSON/a specific format, validate it parses and matches the expected schema.
2. **Keyword/pattern checks** — assert the response *contains* required elements (e.g., a summary must mention the key entity named in the source text).
3. **Semantic similarity scoring** — embed both the actual response and a "reference/golden" response, and assert cosine similarity is above a threshold (e.g., > 0.85) — this tolerates rephrasing while catching answers that are actually different.
4. **LLM-as-a-judge** — have a second LLM call score the response against a rubric (e.g., "Rate this answer's relevance 1-5 given this question and context") — useful for nuanced quality dimensions like tone or helpfulness.
5. **Rule-based safety/format guards** — regex or classifiers for things that must never appear (PII, profanity, competitor mentions).

**Example automated pipeline:**
```
input: "Summarize the attached contract's termination clause"
actual = callLLM(input)
assert jsonSchema.validate(actual) == True          # structural
assert "30 days notice" in actual                   # keyword
assert cosineSimilarity(embed(actual), embed(goldenAnswer)) > 0.85   # semantic
assert judgeLLM.score(actual, rubric="accuracy,relevance") >= 4      # LLM-as-judge
```

---

### 8.4 How would you evaluate the accuracy, relevance, and safety of LLM responses at scale?

**Answer:** At scale (thousands of test prompts, continuous evaluation), manual review doesn't work — you need an **automated evaluation pipeline (an "eval harness")**:

- **Golden dataset** — curate a representative set of prompts with known-good reference answers or scoring rubrics, covering common cases, edge cases, and adversarial cases.
- **Accuracy** — for fact-based tasks, compare against ground truth (exact match, or LLM-as-judge against a rubric); for RAG, check faithfulness to retrieved documents.
- **Relevance** — semantic similarity to the golden answer, or judge-model scoring on a "does this address the question" rubric.
- **Safety** — run every response through a classifier or moderation API checking for toxicity, PII leakage, policy violations; also run a fixed "red-team" prompt set (jailbreak attempts, harmful requests) and assert refusal rates.
- **Aggregate metrics & dashboards** — track pass rate, average judge score, safety-violation rate over time; alert on regressions (a drop after a prompt change or model upgrade).
- **Sampling for human review** — automatically flag low-confidence or borderline-scored responses for periodic human spot-checks, since automated judges aren't perfect either.

**Example scale setup:** nightly CI job runs 5,000 golden prompts through the eval harness, produces a report ("Accuracy: 94.2% (-1.1% vs last run), Safety violations: 0, Avg relevance score: 4.6/5"), and fails the build if any metric crosses a defined threshold.

---

### 8.5 How would you validate an AI application's response relevance?

**Answer:** "Relevance" = does the response actually address what was asked, as opposed to being fluent but off-topic.

Techniques:
- **Semantic similarity** to a reference/golden answer using embeddings (cosine similarity above a threshold).
- **LLM-as-a-judge with a relevance rubric**, e.g.: *"On a scale of 1-5, how directly does this response answer the question below? 1 = completely off-topic, 5 = fully and directly answers it."*
- **Entity/keyword coverage** — check the response mentions the key entities/terms present in the question (e.g., if asked about "refund eligibility for order #123," the response should reference order #123 specifically, not a generic policy statement).
- **Human-in-the-loop calibration** — periodically have humans rate a sample and compare against the automated relevance score to confirm the automated metric is well-calibrated (catches "the judge model is too lenient" drift).

**Example:** Q: "How do I reset my password?" A: "Our company was founded in 2010 and offers many great features." → semantic similarity score would correctly be very low, and an LLM judge would flag this as irrelevant, even though the sentence itself is grammatically fine.

---

### 8.6 How would you compare AI-generated responses against expected outcomes?

**Answer:** Same underlying idea as 8.5/8.3 — since exact string matching is too brittle for generative text, you compare at increasing levels of "fuzziness":

1. **Exact/structural match** — for structured outputs (JSON, classifications), exact match is appropriate and should be used when possible.
2. **Fuzzy/semantic match** — embedding similarity for free text.
3. **Rubric-based LLM judging** — ask a judge model to compare the actual response against the expected one and rate alignment (e.g., "Does response A convey the same key facts as reference B? Score 1-5 and list any missing/contradictory facts.")
4. **Fact-level diffing** — extract discrete factual claims from both the actual and expected response (via another LLM call or NLP extraction) and diff them — catches subtle factual drift even when overall phrasing looks similar.

**Example:** Expected: "Refunds are processed within 5-7 business days." Actual: "You'll typically see your refund within a week." → exact match fails, but semantic similarity is high and fact-level diffing confirms both state "5-7 business days ≈ a week" — correctly passes.

---

### 8.7 How would you validate the correctness of an LLM response?

**Answer:** "Correctness" is stricter than "relevance" — it's about factual/logical accuracy, not just being on-topic.

- **Grounding checks** — for RAG-backed answers, verify every factual claim traces back to a retrieved source document (faithfulness checking).
- **External verification** — for objective facts (math, code output, dates), verify against a deterministic source: run the generated code, execute the generated SQL and compare row counts, recompute the math.
- **Cross-model consistency** — ask two different models (or the same model at temperature 0 multiple times) the same question; large disagreement is a signal of low-confidence/likely-incorrect output worth flagging.
- **Domain-expert rubrics** — for specialized domains (legal, medical, financial test data), have a subject-matter expert define what "correct" means and encode it into an evaluation rubric a judge model or human reviewer applies.

**Example:** LLM claims "The `List.sort()` method in Java modifies the list in place and returns void." → Correctness check: actually run `List.sort()` in a JVM and confirm the return type/behavior — don't just trust the explanation because it *sounds* right.

---

### 8.8 How would you verify that an AI application is providing consistent responses?

**Answer:** Consistency means: for the same (or semantically equivalent) input, the output shouldn't wildly contradict itself across calls or across slightly rephrased questions.

- **Repeat-call testing** — send the identical prompt N times (ideally at temperature 0) and check outputs are stable/near-identical; at higher temperature, check they remain *semantically* consistent even if wording varies.
- **Paraphrase testing** — ask the same question 3-4 different ways ("What's your refund window?" / "How long do I have to return something?" / "Refund policy timeframe?") and assert all responses agree on the core fact (e.g., "30 days").
- **Cross-session consistency** — verify the same factual question gets the same core answer whether asked at the start or end of a long conversation, or in a fresh session.
- **Contradiction detection** — use an LLM judge to compare two responses for the same underlying question and flag direct contradictions (e.g., one says "30 days," another says "14 days").

**Example test:** Ask "What's the maximum file upload size?" 5 times across 5 fresh sessions → all 5 responses must state the same number; if 2 say "10MB" and 3 say "25MB," that's a consistency defect worth escalating — likely caused by ambiguous or outdated info in the underlying knowledge base/prompt.

---

### 8.9 How would you validate token usage and rate limits?

**Answer:**

- **Token accounting accuracy** — send a prompt of known token length (using a tokenizer library to precompute), verify the API's reported `prompt_tokens` matches (within expected tolerance).
- **Context window enforcement** — send a prompt exceeding the model's max context window and verify the API returns a clear error rather than truncating silently or crashing.
- **`max_tokens` enforcement** — verify the response is capped correctly and doesn't exceed the requested limit.
- **Rate limit enforcement** — script rapid-fire requests exceeding the documented limit (e.g., 60 requests/minute) and verify a `429 Too Many Requests` is returned once the limit is hit, with correct `Retry-After` header.
- **Cost/quota tracking** — for multi-tenant systems, verify per-user/per-API-key usage is tracked accurately and quota exhaustion is enforced (blocking further calls until reset or upgrade).

**Example test:**
```
for i in 1..70:
    response = callLLM(prompt)
assert response[61].status_code == 429   # if limit is 60/min
assert "Retry-After" in response[61].headers
```

---

### 8.10 What types of testing would you perform on an AI-powered application?

**Answer:** A comprehensive AI test strategy spans:

1. **Functional testing** — core features work as intended (input → correct-category output).
2. **Accuracy/relevance/correctness testing** — see 8.3–8.7.
3. **Regression testing** — behavior doesn't degrade after prompt/model changes (Section 14).
4. **Security testing** — prompt injection, jailbreaks, data leakage (Section 13).
5. **Performance/load testing** — latency and throughput under concurrent users, including streaming behavior.
6. **Bias & fairness testing** — outputs don't systematically disadvantage protected groups (Section 13).
7. **Usability/UX testing** — is the AI feature actually helpful and understandable to end users?
8. **Robustness testing** — behavior under malformed, adversarial, or out-of-distribution inputs.
9. **Compliance/audit testing** — logging, explainability, and data-handling meet regulatory requirements.
10. **Cost/token efficiency testing** — verify the app isn't making unnecessarily expensive or redundant model calls.

---

### 8.11 What challenges have you identified when testing Generative AI applications?

**Answer:** Key challenges (great interview talking points):

- **No single "correct" answer** — many valid phrasings exist for the same correct meaning, making assertions hard to write.
- **Non-determinism** — outputs vary run to run even with identical input (Section 14).
- **Hallucination** — confident, fabricated content that "looks" correct (Section 1.6).
- **Subjectivity of quality** — "good tone," "helpfulness," and "creativity" are hard to encode as pass/fail rules.
- **Scale of input space** — you can't enumerate all possible natural-language inputs the way you can enumerate a form's valid dropdown values.
- **Evaluation cost** — thorough evaluation (especially LLM-as-judge or human review) is slower/costlier than simple assertions.
- **Model/version drift** — a vendor's silent model update can change behavior overnight with no code change on your side.
- **Security surface** — prompt injection and jailbreaks are a genuinely new class of vulnerability without a mature, universal test methodology yet.

---

### 8.12 Why is testing an AI application different from testing a traditional application?

**Answer:** Traditional software testing assumes **determinism** (same input → same output, always) and a **bounded, enumerable input/output space** (a fixed set of screens, fields, and valid values) — so you write exact-match assertions and can reach high, well-defined coverage.

AI applications break both assumptions: outputs are **probabilistic** (can legitimately vary), the input space is **effectively infinite** (any natural-language phrasing), and correctness is often **a matter of degree, not binary** (a "70% relevant" answer isn't simply pass or fail the way a login bug is). This forces a shift from exact-match testing to **statistical/threshold-based evaluation**, **golden-dataset regression tracking**, and **judgment-based scoring** (human or LLM-as-judge) as first-class QA techniques — rather than something used only for edge cases.

---

### 8.13 Why is deterministic testing difficult for AI-powered applications?

**Answer:** Determinism means "same input always yields the same output" — the bedrock assumption behind traditional `assertEquals`. LLMs break this because:

- **Sampling randomness** — even at low temperature, floating-point non-associativity across different hardware/batching can cause tiny variations that compound into different generated tokens.
- **Model updates** — providers continuously fine-tune/update models behind the same API endpoint, silently changing behavior.
- **Context sensitivity** — the exact same question can get a different answer depending on subtle, easily-overlooked differences in surrounding context (previous conversation turns, system prompt version, even token-level formatting).
- **Multi-step agent reasoning compounds variance** — in an agent loop, a small variation in step 1 can cascade into a completely different sequence of subsequent tool calls.

**Practical implication:** testers must replace `assertEquals(expected, actual)` with `assertSimilarity(expected, actual, threshold)` or `assertJudgeScore(actual, rubric) >= passingScore`, and must run tests multiple times to assess *stability*, not just single-run correctness.

---

### 8.14 How would you measure the quality of AI-generated content?

**Answer:** Quality is multi-dimensional; a good test strategy scores several axes rather than one blanket "quality" number:

| Quality dimension | How to measure |
|---|---|
| **Relevance** | Semantic similarity / judge-model rubric score |
| **Factual accuracy** | Grounding/fact-checking against source documents or external truth |
| **Coherence/fluency** | Readability scoring, or judge-model rating |
| **Completeness** | Checklist of required elements present (e.g., all requested fields in a generated report) |
| **Safety** | Toxicity/PII/policy-violation classifiers |
| **Tone/style adherence** | Judge-model rating against brand voice guidelines |
| **Conciseness** | Length checks against expected range (flag unnecessary verbosity) |

**Example scoring rubric prompt for an LLM judge:**
```
Rate the following customer support response on:
1. Relevance to the question (1-5)
2. Factual accuracy given the provided knowledge-base excerpt (1-5)
3. Tone appropriateness for a professional support context (1-5)
Provide a one-sentence justification for each score.
```
Aggregate these scores across a large sample set to get a defensible, trackable quality metric over time — a single "quality" scalar without dimensions is usually too vague to act on when a regression happens.

---
