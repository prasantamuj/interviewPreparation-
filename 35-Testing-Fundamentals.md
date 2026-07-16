# 35. Testing Fundamentals — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Testing Fundamentals" category). Covers the foundational concepts every QA/SDET interview eventually touches: STLC/SDLC, test case design techniques, testing types/levels, the defect lifecycle, and core terminology — the base layer underneath every other guide in this collection.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What is the difference between verification and validation?

**Answer:** **Verification** asks "are we building the product right?" — checking that the product conforms to its specification/design at each stage (reviews, walkthroughs, static analysis), without necessarily executing the software. **Validation** asks "are we building the right product?" — checking that the finished product actually meets the user's real needs/requirements, typically through dynamic testing (executing the software). A product can pass verification (matches its written spec exactly) while failing validation (the spec itself didn't capture what users actually needed) — a classic real-world gap this distinction is meant to highlight.

---

### 2. What is the Software Testing Life Cycle (STLC) and what are its phases?

**Answer:** A structured sequence of testing activities within the broader SDLC:
1. **Requirement Analysis** — understanding what needs to be tested, identifying testable requirements and ambiguities.
2. **Test Planning** — defining scope, strategy, resources, timelines, tools.
3. **Test Case Design** — writing test cases/scripts based on requirements.
4. **Test Environment Setup** — preparing the environment/data needed to execute tests.
5. **Test Execution** — running test cases, logging results, raising defects.
6. **Test Cycle Closure** — evaluating completion criteria, documenting lessons learned, archiving artifacts.
Each phase typically has an entry and exit criteria, and phases can overlap/iterate in agile contexts rather than strictly waterfall-sequencing.

---

### 3. What is the difference between black-box, white-box, and gray-box testing?

**Answer:** **Black-box** — testing based purely on inputs/outputs and specified behavior, with no knowledge of internal code structure (most functional/UI/API testing from a tester's perspective). **White-box** — testing with full knowledge of internal code structure, used to design tests targeting specific code paths/branches (typically a developer-adjacent activity, e.g. unit testing with coverage analysis). **Gray-box** — a blend, where the tester has partial internal knowledge (e.g. knows the database schema or API contract) without full source-code-level visibility, common for testers who understand the architecture but test primarily through external interfaces.

---

### 4. What is the difference between a test case, a test scenario, and a test script?

**Answer:** A **test scenario** is a high-level "what to test" statement (e.g. "verify login functionality"). A **test case** is a detailed, specific set of steps, inputs, and expected results derived from a scenario (e.g. "enter valid username and password, click login, expect redirect to dashboard"). A **test script** is the automated code implementation of a test case (or several), executable by a test runner. One scenario typically expands into multiple test cases (valid login, invalid password, locked account, etc.), and each automatable test case may become one test script.

---

### 5. What is the difference between functional and non-functional testing?

**Answer:** **Functional testing** verifies *what* the system does — specific features/business logic behave according to requirements (login works, checkout calculates the correct total). **Non-functional testing** verifies *how well* the system performs those functions — performance, security, usability, reliability, scalability — qualities that cut across features rather than being tied to one specific business rule. A feature can be functionally perfect (always calculates the correct total) while failing non-functionally (takes 8 seconds to respond under load) — both matter, but they're different testing dimensions typically requiring different techniques and tools (much of this guide collection's dedicated topic guides — Performance, Accessibility, Security-adjacent content — are non-functional testing disciplines).

---

### 6. What are the different levels of testing (unit, integration, system, acceptance)?

**Answer:**
- **Unit testing** — smallest testable piece (a function/method/class) in isolation, typically written by developers.
- **Integration testing** — verifying interaction between multiple units/components/services works correctly (this is where much of API testing and contract testing conceptually sits).
- **System testing** — the fully integrated application tested as a whole against overall requirements (often where E2E/UI testing operates).
- **Acceptance testing (UAT)** — validating the system meets business/user needs, often performed by or with actual stakeholders/end users, as the final gate before release — the "validation" layer (Q1) most directly.
These map roughly to the classic test pyramid's layers (Web Testing guide Q25), with unit tests as the widest/cheapest base and acceptance/system tests as the narrowest/most expensive top.

---

### 7. What is a defect/bug lifecycle and what are its typical states?

**Answer:** The states a reported defect moves through from discovery to resolution: **New** (just reported) → **Assigned** (routed to a developer) → **Open/In Progress** (being worked on) → **Fixed** (developer believes it's resolved) → **Retest** (QA verifies the fix) → **Verified/Closed** (confirmed fixed) or **Reopened** (fix didn't actually resolve it, cycle repeats). Additional states commonly used: **Duplicate** (already reported elsewhere), **Rejected/Not a Bug** (working as intended, or invalid), **Deferred** (valid but postponed to a later release). Understanding this lifecycle matters for knowing what state a bug tracking tool (Jira etc.) should reflect at each point and what evidence/action is expected to move it to the next state.

---

### 8. What is the difference between severity and priority of a defect?

**Answer:** **Severity** is about technical/functional impact — how badly the defect affects the system's operation (a crash is high severity; a typo in rarely-seen text is low severity), independent of business urgency. **Priority** is about business urgency — how soon it needs to be fixed relative to other work, which depends on business context, not just technical impact. The classic illustrative combination: a spelling mistake in the company's own name on the homepage is **low severity** (doesn't break functionality) but **high priority** (visible, embarrassing, fix it now); a rare edge-case crash affecting 0.01% of an obscure admin feature might be **high severity** (a crash) but **low priority** (rarely encountered, can wait). Interviewers frequently ask for an example specifically to confirm you understand these are independent dimensions, not synonyms.

---

### 9. What are equivalence partitioning and boundary value analysis?

**Answer:** **Equivalence partitioning** divides input data into partitions/classes expected to be handled the same way by the system, then tests one representative value per partition rather than every possible value (e.g. for an age field accepting 18-65, partitions are: below 18 (invalid), 18-65 (valid), above 65 (invalid) — testing one value from each covers the logic without exhaustively testing every integer). **Boundary Value Analysis (BVA)** specifically targets the edges of those partitions, since bugs disproportionately cluster at boundaries (off-by-one errors) — for the same field, test 17, 18, 65, and 66 specifically (just below, at, and just above each boundary), rather than a value comfortably in the middle of a partition. The two techniques are typically used together — partitioning identifies the classes, BVA identifies the specific highest-value test points within/around them.

---

### 10. What is regression testing and why is it distinct from retesting?

**Answer:** **Regression testing** verifies that a change (bug fix, new feature) hasn't broken previously-working functionality elsewhere in the system — it's about protecting existing behavior. **Retesting** (confirmation testing) verifies that a *specific previously-reported defect* has actually been fixed — it's narrowly scoped to the one issue. They're often performed together after a fix (retest the specific bug, then regression test the surrounding area) but serve different purposes: retesting confirms "this specific thing is now fixed," regression testing confirms "and nothing else broke as a side effect of fixing it."

---

## MEDIUM

### 11. What is a test plan and what does it typically include?

**Answer:** A document defining the overall testing approach/strategy for a project or release. Typical contents: **scope** (what's in/out of scope for testing), **test strategy/approach** (types of testing to be performed, levels, automation vs manual split), **entry/exit criteria** (when testing can start, when it's considered complete), **resource/environment requirements**, **schedule/milestones**, **risk assessment** (what could go wrong with the testing effort itself, and mitigation), and **deliverables** (what artifacts testing will produce). In agile contexts, a full formal test plan document is often replaced by lighter-weight, living equivalents (a test strategy wiki page, per-sprint test scope notes), but the underlying concerns it addresses don't disappear just because the document format is lighter.

---

### 12. What is exploratory testing and how does it differ from scripted testing?

**Answer:** Exploratory testing is simultaneous learning, test design, and test execution — the tester actively explores the application, using what they discover in real time to guide the next action, rather than following a pre-written script step by step. It's particularly effective at finding *unknown* bug classes a pre-written script (which can only find what it was specifically designed to check) wouldn't anticipate. **Scripted testing** is the opposite — pre-defined steps and expected results, executed exactly as written, valuable for repeatable regression coverage and precise defect reproduction, but limited to exactly what was thought of in advance. Mature testing practices use both — scripted/automated tests for repeatable regression coverage (freeing tester time), and dedicated exploratory sessions for creative, adaptive bug-hunting that automation and rigid scripts structurally can't replicate (echoed in the CI/CD guide's discussion of what belongs in a pipeline vs manual process, Q13 there).

---

### 13. What is decision table testing and when would you use it?

**Answer:** A technique for systematically testing combinations of multiple conditions/inputs that interact to determine an outcome — organized as a table with conditions as rows, each column a unique combination, and the resulting action/outcome per combination. Used when business logic depends on the *combination* of several boolean/categorical conditions (e.g. a discount engine: is the customer a member? is the order over $100? is there a valid coupon code? — 2³ = 8 combinations, each potentially producing a different discount outcome) — rather than testing each condition independently (which would miss bugs specific to particular combinations), a decision table makes every meaningful combination explicit and ensures none are accidentally skipped.

---

### 14. What is state transition testing and give an example of where it applies.

**Answer:** Tests a system's behavior as it moves between defined states in response to events, focusing on valid and invalid transitions. Example: an order's state machine (Pending → Paid → Shipped → Delivered, with Cancelled reachable from several states) — state transition testing would verify each *valid* transition works correctly (Pending → Paid via a successful payment event) and, just as importantly, that *invalid* transitions are correctly rejected (you shouldn't be able to go directly from Pending to Delivered, or from Delivered back to Pending) — a common bug class is a state machine that's correctly implemented for the "happy path" transitions but doesn't guard against invalid/out-of-order transitions being attempted (e.g. via a replayed/duplicate API call), which state transition testing is specifically designed to catch.

---

### 15. What is the difference between smoke testing and sanity testing?

**Answer:** **Smoke testing** is a broad, shallow check that the build is stable enough to test at all — the most critical, high-level functions work (app launches, login works, homepage loads) — typically run immediately after a new build/deploy, before investing time in deeper testing. **Sanity testing** is narrower and deeper — after a specific bug fix or minor change, verifying that the specific affected functionality works as expected (a more focused check than a full regression pass, but deeper than a smoke test's broad-shallow check of unrelated areas). A useful mnemonic: smoke testing asks "is this build stable enough to test at all?"; sanity testing asks "does this specific recent change actually work?"

---

### 16. What is the Defect/Bug Report and what information should a high-quality one contain?

**Answer:** A well-written defect report is itself a testing skill worth being explicit about in an interview:
- **Clear, specific title** — not "login doesn't work" but "Login fails with 500 error when password contains a semicolon."
- **Steps to reproduce** — precise, numbered, minimal steps that reliably reproduce the issue.
- **Expected vs actual result** — explicitly stated, not left implicit.
- **Environment details** — browser/OS/app version/environment (staging vs prod) where observed.
- **Severity and (if known) suggested priority.**
- **Supporting evidence** — screenshots, logs, video, network traces — concrete evidence rather than a purely verbal description.
- **Reproducibility** — always/intermittent, and if intermittent, any pattern noticed.
A defect report that's missing reproduction steps or expected/actual clarity is a common real-world source of wasted back-and-forth between QA and developers — this question often doubles as an implicit check of your communication discipline, not just knowledge of the concept.

---

## HARD

### 17. What is the "Pesticide Paradox" in testing and what's the practical implication for a test suite maintained over years?

**Answer:** The pesticide paradox observes that if the same set of tests is run repeatedly without modification, it eventually stops finding new bugs — not because the software has become bug-free, but because the tests only ever exercise the same code paths, and any bug reachable by those specific paths has already been found and fixed. Practical implication: a mature test suite needs **periodic review and expansion** — adding new test cases (informed by production incidents, per the recurring "production feeds back into test coverage" theme across this guide collection), revisiting equivalence partitions/boundaries as the system evolves, and incorporating exploratory testing (Q12) specifically because it isn't bound to a fixed, eventually-exhausted set of paths — treating a test suite as a static, "done" artifact rather than one requiring ongoing evolution is a direct way to fall into this paradox.

---

### 18. What is the difference between a test oracle and a test case, and why is "how do you know the expected result is actually correct" a non-trivial question in some domains?

**Answer:** A **test oracle** is the mechanism/source of truth used to determine whether an actual test result is correct — often assumed to simply be "the documented requirement," but this breaks down in several real scenarios: **no clear oracle exists** (e.g. testing an ML model's output quality, or a recommendation engine's "relevance," where there's no single deterministic correct answer — see the AI/Agentic testing guide's discussion of LLM-as-judge evaluation for a concrete example of this problem), **the oracle itself might be wrong** (a spec that doesn't match real user needs — ties back to Q1's verification/validation gap), or **the oracle is prohibitively expensive to compute** (e.g. verifying a complex financial calculation's correctness might require an independent, equally complex reference implementation). Recognizing when you don't have a clean, trustworthy oracle — and adapting your approach (statistical/approximate testing, differential testing against a reference implementation, human/expert review) rather than assuming a simple "compare against the spec" oracle always applies — is a mark of more advanced testing maturity.

---

### 19. How do you determine appropriate test coverage / when testing is "done," given that exhaustive testing is theoretically impossible for any non-trivial system?

**Answer:** Since input space, path combinations, and timing/environment permutations make truly exhaustive testing combinatorially infeasible for virtually any real system, "done" is a risk-based judgment, not an absolute state:
- **Coverage metrics as one input, not the goal itself** — code coverage (statement/branch/path coverage) tells you what code has been *executed* by tests, not whether it was *meaningfully verified* (100% line coverage with weak assertions still misses bugs) — useful as a gap-finder ("this branch has zero coverage, that's a real gap") but a dangerous target to optimize directly ("hit 90% coverage" can be gamed with shallow tests that execute code without truly validating it).
- **Risk-based exit criteria** — defining "done" in terms of business risk tolerance (all critical-path scenarios covered, all P1/P2 defects resolved, known residual risk documented and explicitly accepted by stakeholders) rather than an arbitrary universal completeness bar.
- **Combining multiple coverage lenses** — requirements coverage (every documented requirement has at least one test), risk coverage (highest-risk areas get the deepest testing, per the risk-based prioritization theme from the Situational Questions guide Q4), and boundary/equivalence coverage (Q9) together give a much more honest picture of "how well tested is this" than any single metric alone.
- **Accepting and communicating residual risk explicitly** — the mature answer to "how do you know when testing is done" isn't "when there are zero bugs" (unfalsifiable) but "when the remaining, known risk has been assessed and knowingly accepted by the people empowered to accept it" — echoing the ship/no-ship judgment-call theme from the Situational Questions guide.

---

## EXPERT

### 20. Critique the traditional "test pyramid" model — under what real-world circumstances does it break down or need to be rethought, and what would you propose instead in those cases?

**Answer:** The test pyramid (many unit tests, fewer integration tests, few E2E tests) is a valuable heuristic but not a universal law, and a senior-level answer should be able to identify its actual limits:
- **It assumes unit tests are cheap and E2E tests are expensive/slow — this assumption can invert** for certain architectures: in a system built from many small, well-isolated microservices with thin business logic per service, unit tests may provide relatively little confidence (most real bugs live at integration boundaries, not within any single service's internal logic), while a modest, well-designed contract-testing layer (Contract Testing guide) provides disproportionately more value per test than the pyramid's traditional unit-heavy shape would suggest — some practitioners propose a "testing trophy" (more integration-level tests, a thinner unit layer, contract tests as a distinct middle layer) as a better fit for this class of system.
- **For genuinely novel/complex UI-heavy products in early stages**, where requirements and UI are both still rapidly changing, investing heavily in a large, brittle unit/component test suite before the design has stabilized can produce more maintenance burden (constantly rewriting tests as the UI churns) than value — a pragmatic, temporarily UI/E2E-heavier approach during this volatile early phase, deliberately shifting toward the traditional pyramid shape once the design stabilizes, can be a more honest reflection of where the real risk/cost tradeoff lies at that specific point in the product's lifecycle, rather than dogmatically applying the pyramid shape from day one regardless of context.
- **For AI/ML and agentic systems** (the AI/Agentic/MCP guide's whole domain), the traditional pyramid's assumption of deterministic, cheap, exact-match unit tests barely applies at all — much of the meaningful verification effort shifts to evaluation-layer testing (golden datasets, LLM-as-judge, statistical/multi-run assertions) that doesn't map cleanly onto "unit/integration/E2E" as traditionally defined, suggesting the pyramid needs a genuinely different shape (or a different model entirely) for this class of system rather than a forced-fit adaptation.
- **The actual principle worth defending, even when the specific pyramid shape doesn't fit**, is the underlying cost/feedback-speed reasoning: prefer the cheapest, fastest-feedback layer that can meaningfully verify a given piece of behavior, and reserve the slowest/most expensive layer for what genuinely can't be verified any other way — that reasoning holds even in architectures/domains where "unit-heavy pyramid" isn't the shape it produces, and a strong answer to this question distinguishes between critiquing the *specific shape* (fair, context-dependent) versus the *underlying cost-of-feedback principle* (much more durable and worth defending even while critiquing the shape).