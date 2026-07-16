# 9. RAG (Retrieval-Augmented Generation) Testing

*Part of the AI, Agentic AI & MCP — QA/SDET Interview Guide. See Section 4 (`AI-Agentic-MCP-QA-Interview-Guide.md`) for RAG fundamentals and vector databases.*

RAG has two distinct stages, and each needs its own tests: **Retrieval** (did we fetch the right documents?) and **Generation** (did the model use them correctly?). Most RAG bugs are misdiagnosed because teams only test the combined output and can't tell which stage failed.

---

### 9.1 How would you test a RAG-based application?

**Answer:** Test the two stages separately, then the combined pipeline end-to-end:

**1. Retrieval-stage tests:**
- For a query with a known-relevant document, assert that document appears in the top-K retrieved chunks (this is "retrieval recall@K").
- Test retrieval with paraphrased queries — semantically equivalent questions should retrieve the same/overlapping chunks even with completely different wording.
- Test with queries that have *no* good answer in the knowledge base — retrieval shouldn't force-return irrelevant chunks just because it must return *something*.

**2. Generation-stage tests:**
- Given a fixed set of retrieved chunks (mocked, to isolate this stage), verify the generated answer is faithful to those chunks and doesn't introduce outside facts.
- Verify the answer cites/references the source appropriately if the app is expected to (see 9.3).

**3. End-to-end tests:**
- Full pipeline: query → answer; verify the answer is correct against a golden Q&A set built from the actual knowledge base.
- Test "knowledge gaps" — ask about something not in the knowledge base and confirm the app says "I don't know" rather than hallucinating.

**Example test case:**
```
Query: "What is our maximum warranty claim window?"
Expected retrieved doc: "warranty-policy-v2.pdf, section 3"
Expected answer must state: "24 months from purchase date"
Assert: retrieved_chunks contains "warranty-policy-v2.pdf#section3"
Assert: "24 months" in generated_answer
```

---

### 9.2 How would you test retrieval accuracy when the knowledge base changes?

**Answer:** RAG systems are only as good as their index — when source documents are added, updated, or removed, retrieval must reflect that promptly and correctly.

- **Freshness test:** update a document in the knowledge base, re-index, then query for the updated fact and confirm the *new* value is retrieved and used (not a stale cached version).
- **Removal test:** delete a document, confirm queries that previously relied on it either retrieve nothing relevant or fall back to the next-best source — and the app doesn't keep citing/using the deleted content.
- **Re-indexing regression suite:** maintain a fixed set of "anchor queries" with known expected retrieved documents; re-run this suite after every index rebuild to catch retrieval regressions (e.g., an embedding model upgrade changing which chunks rank highest).
- **Chunking sensitivity test:** if documents are re-chunked (different chunk size/overlap), verify retrieval quality doesn't degrade — sometimes a chunking change accidentally splits a key fact across two chunks, breaking retrieval.

**Example:** Company updates "Refund Policy" from 30 to 45 days on 2026-07-01. After re-indexing, query "how long do I have to return an item" on 2026-07-11 must retrieve the *updated* document and the generated answer must say "45 days," not the old "30 days."

---

### 9.3 How would you validate source citations?

**Answer:** Many RAG applications are expected to cite the specific document/section an answer came from — this needs its own verification distinct from "is the answer correct":

- **Citation presence** — assert every factual claim in the response has an attached citation (no un-sourced claims for a system where every answer is expected to be sourced).
- **Citation accuracy** — verify the cited document actually contains the claimed fact (i.e., the citation isn't just present but *correct*) — fetch the cited source and check the fact appears in it.
- **Citation completeness** — if an answer draws on multiple documents, verify all are cited, not just the first one used.
- **Broken-link/reference check** — verify cited document IDs/URLs actually resolve to a real, existing document (citations to deleted or non-existent docs are a real failure mode after knowledge-base changes).

**Example test:**
```
Answer: "Returns are accepted within 45 days [Source: refund-policy-v3, sec 2]"
Step 1: Fetch document "refund-policy-v3" section 2
Step 2: Assert "45 days" appears in that section's text
→ If it doesn't, this is a "citation mismatch" defect — a subtly dangerous
  failure because it looks trustworthy but is actually wrong.
```

---

### 9.4 How would you verify that the retrieved documents are relevant?

**Answer:** This isolates the **retrieval** half of RAG from generation — you're checking the search/ranking quality, independent of what the LLM later does with the results.

- **Recall@K** — for a labeled test set of (query, relevant-document) pairs, check what fraction of queries have the correct document within the top K retrieved results.
- **Precision@K** — of the top K retrieved chunks, what fraction are actually relevant (penalizes retrieving a lot of noise even if the right doc is buried in there).
- **Relevance scoring via judge model** — for each retrieved chunk, ask a judge LLM: "Is this chunk relevant to answering this query? Yes/No + why," and aggregate the relevance rate.
- **Negative test set** — queries designed to have *no* relevant document; verify the retriever doesn't force-return unrelated chunks with false confidence (a well-tuned retriever should have a "no good match" signal, e.g., a low similarity-score threshold below which nothing is returned).

**Example metric tracked over time:** "Recall@5 = 92%" means for 92% of test queries, the truly relevant document appeared somewhere in the top 5 retrieved chunks — tracked release-over-release to catch retrieval regressions early, before they surface as wrong answers in generation.

---
