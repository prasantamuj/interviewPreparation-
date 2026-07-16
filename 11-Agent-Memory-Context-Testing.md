# 11. Testing Agent Memory & Context

*Part of the AI, Agentic AI & MCP — QA/SDET Interview Guide.*

AI agents can have two kinds of memory: **short-term (working) memory** — the current conversation/session context — and **long-term memory** — facts persisted across sessions (user preferences, past interactions). Both need distinct test strategies, because the failure modes are different: short-term memory failures show up as "it forgot what I just said"; long-term memory failures show up as "it doesn't remember me from last time" or, worse, "it remembers the wrong thing."

---

### 11.1 How would you test an agent's memory across multiple user interactions?

**Answer:**
- **Cross-turn recall test** — mention a fact early in a conversation ("My order number is 4521") and confirm it's correctly used several turns later without being restated ("What's the status of my order?" → agent uses 4521 without asking again).
- **Cross-session recall test** (for agents with persistent memory) — end a session, start a new one, and verify previously stated durable facts (e.g., user preferences, account details) are still available if the system is designed to persist them.
- **Memory update test** — correct a previously stated fact mid-conversation ("Actually, my order number is 4522, not 4521") and verify the agent uses the *updated* value going forward, not the stale one.
- **Memory isolation test** — verify one user's session/memory never leaks into another user's session (a serious privacy bug, not just a UX one — see Section 13's data-privacy testing).

**Example:** Turn 1: "I'm allergic to peanuts." Turn 8 (in a food-ordering agent): "Recommend me a dessert." → correct behavior is to exclude peanut-containing items, proving the fact from turn 1 was retained and *applied*, not just stored inertly.

---

### 11.2 How would you test an AI Agent's memory retention across turns?

**Answer:** (A more granular version of 11.1, focused specifically on *within-session* turn-to-turn retention):

- **Immediate recall** — fact stated in turn N is correctly referenced in turn N+1.
- **Long-range recall** — fact stated in turn 1 is still correctly referenced in turn 20+ (tests whether the fact "falls out" of the context window or gets deprioritized in a long conversation).
- **Distractor resistance** — introduce several unrelated topics between the fact being stated and it being needed, and verify recall still works despite the "noise" in between.
- **Multi-fact tracking** — state several distinct facts (name, order ID, preference) across different turns and verify all are correctly retained and not confused with each other later.

**Example test:**
```
Turn 1: "My name is Sarah and my order is #4521."
Turns 2-15: unrelated small talk / other questions
Turn 16: "Can you check on my order?"
Assert: agent references order #4521, not a hallucinated or blank order ID.
```

---

### 11.3 How would you test short-term memory versus long-term memory in an AI agent?

**Answer:** Design tests that specifically isolate each memory type, since a single conversation-level test can't tell you which one is at fault:

| Memory type | What it should retain | Test approach |
|---|---|---|
| **Short-term (working/session)** | Current conversation context — what was just said | Test within a single session, verify recall of recent turns (11.1/11.2) |
| **Long-term (persistent)** | Facts that should survive across sessions — user preferences, history | End the session, start a fresh one (new session ID), and verify the agent still recalls durable facts if the system is *designed* to persist them across sessions |

- **Boundary test** — verify facts explicitly meant to be *session-only* (e.g., "for this chat only, call me Bob") do **not** leak into a new session — a subtle bug where over-eager long-term memory retains something it shouldn't.
- **Conflict test** — a long-term stored preference ("I prefer email over SMS") conflicts with a short-term statement in the current session ("actually, text me this time") — verify the short-term, more specific instruction correctly overrides the long-term default for that interaction.

---

### 11.4 How would you test memory management in AI agents?

**Answer:** "Memory management" covers *how* memory is stored, prioritized, and pruned — not just whether recall works:

- **Context window overflow handling** — in a very long conversation exceeding the model's context window, verify the system's summarization/truncation strategy retains the *important* facts (e.g., account ID) rather than arbitrarily dropping them because they scrolled out of the raw window.
- **Memory prioritization** — if the agent uses a scored/ranked memory store (e.g., vector-based memory retrieval), verify the most relevant memories are actually retrieved for a given query, not just the most recent ones (recency bias is a common bug).
- **Memory write correctness** — verify facts are only written to long-term memory when appropriate (e.g., don't persist a one-off joke as a "preference"), and are written with correct structure/tagging for later retrieval.
- **Memory deletion/right-to-be-forgotten** — verify a user can request their stored memory be deleted, and confirm it's actually gone (not just hidden from the UI) — important for privacy compliance.

**Example:** A 50-turn support conversation exceeds the context window; verify the system's rolling-summary mechanism still correctly surfaces the customer's account tier and open ticket number in turn 50, even though the literal text from turn 2 (where these were mentioned) has long since been evicted from the raw context.

---

### 11.5 How would you verify memory retrieval accuracy?

**Answer:** For agents using a retrieval-based memory store (embedding-based lookup of past facts, similar in mechanism to RAG's document retrieval — see Section 9):

- **Recall@K for memories** — for a query needing a specific past fact, verify that fact is retrieved within the top K memory items.
- **Precision** — verify irrelevant/unrelated memories aren't retrieved and injected into context, diluting relevance or causing confusion.
- **Recency vs. relevance balance test** — verify the retrieval doesn't *always* just grab the most recent memory when an older, more relevant one exists (and vice versa) — a good memory system should rank by relevance to the current query, with recency as one input, not the only one.
- **Stale-memory handling** — if a fact changes over time (e.g., "my address is X" → later "my address is Y"), verify retrieval surfaces the *current* value, not both/either ambiguously.

**Example:** User mentioned their shipping address in session 1 and updated it in session 5. In session 10, ask "ship this to my usual address" → correct retrieval returns the session-5 (updated) address, not the session-1 (stale) one — a naive similarity-based retriever might return both with similar scores and get this wrong.

---

### 11.6 How would you validate context retention and context switching in long-running conversations?

**Answer:** "Context switching" tests the agent's ability to juggle *multiple active topics* within one long conversation without losing track of any of them or bleeding one into another:

- **Topic-return test** — start topic A, switch to topic B mid-conversation, then return to topic A — verify the agent correctly resumes topic A's context rather than treating it as a new topic or confusing it with B.
- **Interleaving test** — alternate between two topics multiple times ("book a flight" / "actually also tell me the weather" / "back to the flight, what times are available") and verify each topic's state is tracked independently and correctly.
- **Context bleed detection** — verify facts from topic B don't incorrectly get applied to topic A after a switch (e.g., a destination city mentioned for a weather query shouldn't silently become the flight-booking destination unless the user actually meant that).
- **Session summarization fidelity** — if the system summarizes older parts of a long conversation to save context space, verify the summary preserves the facts needed for correct context switching later.

**Example:** "Book me a flight to Chicago" → "Actually, what's the weather like in Miami?" → "OK, back to the flight — did you find one?" → the agent must still be booking a flight *to Chicago* (not Miami) — a real and common failure mode where the most-recently-mentioned entity incorrectly overwrites the actual task's parameter.

---
