# 31. Domain-Specific Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Domain Specific" category). Covers testing considerations unique to regulated/high-stakes domains: fintech/banking, healthcare, e-commerce, and travel/logistics — regulatory context, domain-specific edge cases, and compliance-driven test design.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. Why does "domain knowledge" matter for a QA/SDET beyond general testing technique?

**Answer:** Generic testing technique (boundary analysis, equivalence partitioning, automation skill) tells you *how* to test, but domain knowledge tells you *what* actually matters to test — the specific business rules, regulatory requirements, and realistic edge cases that are unique to an industry. A tester without domain context might thoroughly test a banking app's UI flows while missing that a specific rounding behavior violates a regulatory requirement, or test a healthcare app's forms without knowing which fields are subject to HIPAA-driven access logging requirements. Strong domain-aware testers ask "what would actually go wrong *in this specific business*," not just "what would go wrong in any web app."

---

### 2. What is PCI-DSS and what should a tester on a payments-handling application know about it?

**Answer:** Payment Card Industry Data Security Standard — a mandatory security standard for any system that stores, processes, or transmits credit card data. Key tester-relevant points: **cardholder data should never appear in logs, error messages, or non-production environments** in raw form (a very common real-world violation — a debug log accidentally printing a full card number); systems should use **tokenization** (a payment processor's token standing in for the real card number) so the application itself often never touches raw card data directly, which changes what you're actually testing (token handling and correct routing to the processor, not raw card number validation); and **test card numbers** (standardized fake numbers provided by processors like Stripe/Visa test modes) should always be used in non-production testing, never real cards.

---

### 3. What is HIPAA and what should a tester on a healthcare application know about it?

**Answer:** Health Insurance Portability and Accountability Act (US) — governs protection of PHI (Protected Health Information). Tester-relevant implications: **access logging/audit trails** are often a hard requirement (every access to a patient record should be logged with who/when/what) and should be explicitly tested as a feature, not assumed; **minimum necessary access** — testing that a user role only sees the PHI fields relevant to their function, not the full record by default; and **test data must never contain real patient information** in non-production environments (ties directly to Test Data Management guide's synthetic/masking discussion, with HIPAA being one of the concrete regulatory drivers behind that whole discipline).

---

### 4. In e-commerce testing, what are the core transaction-integrity concerns beyond basic "add to cart, checkout" functional flows?

**Answer:** **Price/promotion accuracy** — discounts, coupon codes, and tax calculations applied correctly and consistently across cart, checkout, and final receipt (a common real bug class: cart shows one total, checkout charges a different one due to a race between price updates and cart state). **Inventory consistency under concurrency** — two customers checking out the last unit of stock simultaneously (ties to Database Testing guide Q15's race condition/lost update discussion, applied to a very concrete, high-stakes business scenario). **Order state machine correctness** — an order's lifecycle (placed → paid → fulfilled → shipped → delivered/returned) should only transition through valid states, and refund/cancellation logic needs to correctly handle every stage an order could be cancelled/refunded from, not just the "happy path" cancellation from the earliest state.

---

### 5. What domain-specific testing considerations apply to travel/booking systems?

**Answer:** **Timezone and date-boundary handling** — a flight/hotel booking spanning a date change or timezone crossing (booking a hotel checkout at 11pm in one timezone that's technically the next day in another) is a classic, high-value edge case specific to this domain. **Inventory/availability race conditions** — the same last-seat/last-room concurrency concern as e-commerce (Q4), often with added complexity of holds/reservations with expiry (a seat "held" for 10 minutes during checkout must correctly release back to inventory if the booking isn't completed). **Third-party/GDS (Global Distribution System) integration correctness** — travel platforms often aggregate inventory from multiple external providers, so testing must account for a specific provider's data being temporarily stale/unavailable and verify the platform degrades gracefully (showing other providers' options) rather than failing the whole search.

---

## MEDIUM

### 6. How would you test rounding and currency-precision handling in a financial application, and why is this a genuinely high-stakes testing area?

**Answer:** Floating-point arithmetic (standard IEEE 754 doubles) can introduce tiny precision errors (`0.1 + 0.2 !== 0.3` in most languages) that are irrelevant for most domains but genuinely unacceptable for money, where a systematic rounding bug compounds across millions of transactions into a real, auditable financial discrepancy. Testing approach:
- **Verify the application uses a precise decimal type** (not raw floats) for any monetary value — `BigDecimal` (Java), `Decimal` (Python/`decimal` module), or integer-cents representation — and write tests specifically targeting known float-precision traps (values like 0.1, 0.2, 0.7 that are classic float-representation edge cases) to confirm the app's actual arithmetic doesn't silently fall back to float math anywhere in the pipeline.
- **Test the specific rounding rule used** (round-half-up, round-half-to-even/banker's rounding) explicitly against boundary values (exactly .5 cent cases) — different rounding conventions are each individually valid but must be *consistent* and match the documented/regulatory-required convention, and a mismatch between two parts of a system using different rounding rules for the same calculation is a real, subtle bug class.
- **Multi-currency conversion testing** — verify conversion rate application order and rounding-per-step vs rounding-only-at-the-end are handled per the specified business rule, since these can produce different final results by fractions of a cent that matter at audit/reconciliation time even if invisible to a casual user-facing test.

---

### 7. How would you approach testing a KYC (Know Your Customer) / AML (Anti-Money Laundering) verification flow in a fintech application?

**Answer:**
- **Identity verification edge cases** — test document upload/verification (see Mobile Testing guide's file upload discussion) with valid, expired, and deliberately mismatched documents (name mismatch between document and account) to verify the system correctly flags rather than silently accepting.
- **Risk-scoring/flagging logic** — test that transactions/accounts matching known suspicious patterns (unusually large transfers, rapid sequential transactions, transactions to/from sanctioned-list-adjacent test entities using safe test data, never real sanctioned entities) correctly trigger the defined review/hold workflow rather than processing silently.
- **Regulatory reporting correctness** — if the system generates regulatory reports (e.g. Suspicious Activity Reports), test that flagged transactions are actually captured in the report output completely and accurately, since a gap here isn't just a functional bug but a potential real compliance failure for the business.
- **Audit trail immutability** — KYC/AML decisions (why an account was approved, flagged, or rejected) typically need a tamper-evident audit record; test that this record can't be silently altered after the fact and that it captures enough detail (which rule triggered, what data was reviewed) to be useful in an actual regulatory audit, not just "flagged: yes/no."

---

### 8. How would you test a healthcare application's patient-matching logic (ensuring records for the same real patient are correctly linked, and different patients are never incorrectly merged)?

**Answer:** This is a uniquely high-stakes correctness property in healthcare — both failure directions are dangerous: **failing to match** (the same patient's records fragmented across multiple profiles, meaning a clinician might miss critical history like an allergy recorded under the "other" profile) and **incorrectly matching** (two different patients' records merged, potentially exposing one patient's data to another's care team, or worse, applying one patient's treatment history/allergy information to the wrong patient). Testing:
- **Near-duplicate/similar-identity test cases** — deliberately construct test patients with similar-but-distinct identifying details (same name, different birth date; same birth date, slightly different name spelling; common names shared across multiple synthetic test patients) to verify the matching algorithm's precision at its actual decision boundary, not just obviously-identical or obviously-different cases.
- **Explicit "must never merge" negative tests** — construct test cases specifically designed to tempt an over-eager matching algorithm (very similar demographic data but genuinely different individuals) and assert they remain correctly unmerged, treating this as seriously as a security boundary test (BOLA-style testing in API Testing guide Q28) given the real patient-safety stakes of a false merge.
- **Manual review/override workflow testing** — for ambiguous cases the algorithm correctly flags as uncertain rather than auto-deciding, test that the human-review workflow itself (presenting the ambiguous match for a clinician/data-steward decision) functions correctly, since a well-designed patient-matching system should route genuinely ambiguous cases to human judgment rather than forcing an automated binary decision on every case.

---

## HARD

### 9. Design a testing strategy for a real-time fraud detection system in a payments platform, where both false positives (blocking legitimate transactions) and false negatives (missing real fraud) carry significant, different business costs.

**Answer:**
- **Explicit precision/recall tradeoff testing, not just binary pass/fail** — since fraud detection is fundamentally a probabilistic/ML-driven classification problem (often, though rule-based systems exist too), testing should measure and track precision (of flagged transactions, how many were truly fraudulent) and recall (of actual fraud, how much was caught) as ongoing metrics against a curated, labeled test dataset of known fraud and known-legitimate transactions — a single "did it work" test doesn't capture the actual tradeoff decision the business needs visibility into.
- **Regression testing against a stable labeled dataset as the model/rules evolve** — since fraud patterns and the detection model both change over time, maintain a versioned, curated dataset of known cases (including specific historical false-positive and false-negative incidents that already caused real business/customer impact) and re-run every model/rule change against it, explicitly checking whether a previously-caught case is now missed (recall regression) or a previously-legitimate case is now wrongly flagged (precision regression) — this ties directly to the "production incidents feed back into test coverage" principle echoed across other guides in this collection (Web Testing Q25, API Testing Q35), applied specifically to a fraud model's evolving decision boundary.
- **Adversarial/evolving-pattern test design** — since real fraudsters actively adapt to known detection patterns, periodically test the system against deliberately novel fraud patterns not in the existing training/rule set (red-team-style exercises specifically for the fraud model, distinct from general security testing) to catch model staleness before real fraud exploits the gap in production.
- **Latency-aware testing for real-time decisioning** — fraud checks often must complete within a tight latency budget (e.g. under 200ms) to avoid degrading the checkout experience; test the fraud-check path's latency specifically under realistic load (ties to Performance Testing guide) since a fraud detection system that's accurate but too slow for real-time transaction approval isn't actually deployable as designed.
- **Explicit customer-experience testing for the false-positive path** — a legitimate customer wrongly blocked needs a clear, testable recovery path (a step-up verification flow, a support escalation) rather than a dead-end rejection; test this recovery flow with the same rigor as the fraud-detection logic itself, since from a business-cost perspective, an unrecoverable false positive can be as damaging as a missed fraud case (a frustrated legitimate customer abandoning the platform entirely).

---

## EXPERT

### 10. You're the QA lead for a new cross-border payments product that must simultaneously comply with different, sometimes conflicting regulatory regimes (e.g. GDPR in the EU, differing AML thresholds per country, and country-specific transaction reporting requirements). Design the testing/compliance validation strategy.

**Answer:**
- **Jurisdiction-aware test matrix as a first-class test design dimension** — rather than one generic test suite, explicitly parameterize test scenarios by originating/destination jurisdiction pair, since the *correct expected behavior itself differs by jurisdiction* (a transaction threshold that requires enhanced due diligence in one country may not in another) — this means "correct" isn't a single global answer per test case the way it is in most domains, and the test oracle itself needs a jurisdiction-aware reference table maintained collaboratively with legal/compliance teams, not assumed/invented by the testing team alone.
- **Conflict resolution logic as its own explicitly tested concern** — where two applicable regulatory regimes genuinely conflict (e.g. differing data residency requirements for the same transaction touching both jurisdictions), the system's conflict-resolution rule (usually "apply the stricter of the two" as a common compliance-safe default, but this must be confirmed against actual legal guidance rather than assumed) needs its own dedicated test cases proving the correct regime's rule wins in each specific conflicting scenario, not just that each regime's rule works in isolation.
- **Data residency and cross-border data flow testing** — for GDPR-relevant data specifically, verify data storage/processing locations are actually correct per transaction (EU customer data staying in compliant infrastructure per Cloud Testing guide Q8's data residency discussion) even when the transaction itself is inherently cross-border, which can create genuine architectural complexity (which jurisdiction's rules govern data that's relevant to a transaction spanning two jurisdictions) that testing alone can't resolve — this needs to be a resolved architectural decision *before* it's a testable requirement, surfaced to the team early rather than discovered as an ambiguity during test design.
- **Change management for regulatory drift** — regulations change; the compliance-relevant test suite (jurisdiction thresholds, reporting formats) needs an explicit, owned process for staying current as regulations are updated, ideally with a compliance/legal stakeholder as a required reviewer on any change to the jurisdiction-aware test oracle, since a testing team alone typically isn't equipped to authoritatively determine "is this still the correct legal threshold" without that partnership — this is one of the clearest examples in this whole guide collection of testing strategy requiring a named cross-functional dependency (legal/compliance) as a structural part of the process, not just a technical testing decision made in isolation.
- **Audit-ready evidence generation as a designed test output, not an afterthought** — given the CI/CD guide's regulated-environment audit-trail discussion applies with even more force here (multiple regulators, potentially auditing independently), design the test suite's reporting to produce jurisdiction-specific compliance evidence directly (e.g. "here is proof this specific AML threshold was correctly enforced for this jurisdiction pair, tested on this date, against this system version") rather than a generic pass/fail report that would need manual reconstruction into jurisdiction-specific evidence after the fact during an actual audit under time pressure.