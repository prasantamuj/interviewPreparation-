# 45. Security Testing with Burp Suite — Interview Guide & Demonstration


---

# Part 1 — Burp Suite: Fundamentals & Interview Q&A

### 1. What is Burp Suite, and what are the differences between its editions?

**Answer:** Burp Suite (PortSwigger) is the industry-standard integrated platform for web application security testing — an intercepting proxy plus a suite of tools built around it. **Community Edition** (free) includes the core manual-testing tools (Proxy, Repeater, Intruder — rate-limited, Decoder, Comparer, Sequencer) but **no automated vulnerability Scanner**. **Professional Edition** (paid) adds the full automated Scanner, unthrottled Intruder, and save/resume project support — the edition most working security testers and pentesters actually use day to day. **Enterprise Edition** adds CI/CD-integrated, scheduled, scalable automated scanning across many applications with centralized reporting — aimed at DevSecOps pipeline integration (Security Testing guide file 42 Q33) rather than manual, individual-tester use.

---

### 2. Explain Burp Suite's core architecture — how does it actually intercept traffic?

**Answer:** Burp runs as a **local intercepting proxy** — you configure your browser (or mobile device, or API client) to route its traffic through Burp (typically `127.0.0.1:8080`), so every request leaving the browser passes through Burp *before* reaching the real server, and every response passes back through Burp before reaching the browser. This is what lets Burp **intercept, inspect, and modify** requests/responses in real time — the foundation every other Burp tool (Repeater, Intruder, Scanner) builds on. For **HTTPS** traffic specifically, Burp performs a **man-in-the-middle** using its own self-signed CA certificate — which is why Burp's CA certificate must be explicitly installed/trusted in the testing browser (Q3) for HTTPS interception to work without constant certificate-warning errors.

---

### 3. How do you configure a browser to route traffic through Burp, and why install Burp's CA certificate?

**Answer:**
1. In Burp: **Proxy → Options** — confirm the proxy listener is running on `127.0.0.1:8080` (the default).
2. In the browser: set the HTTP/HTTPS proxy to `127.0.0.1:8080` (directly in browser network settings, or more commonly via a dedicated proxy-switcher extension like FoxyProxy for quickly toggling Burp on/off without reconfiguring the whole browser).
3. Navigate to `http://burp` (or `http://burpsuite`) in the proxied browser — Burp serves its own CA certificate download page at this special address.
4. Install and trust that certificate in the browser/OS certificate store.
**Why this matters:** without trusting Burp's CA, every HTTPS site will show a certificate-warning error in the browser (since Burp is technically performing a MITM, which is indistinguishable at the TLS level from a real attack unless the browser is told to trust Burp's specific CA) — installing the cert is what makes Burp's interception "transparent" for legitimate testing purposes on sites you're authorized to test.

---

### 4. What is the Proxy tab, and what's the difference between "Intercept is on" and just viewing the HTTP History?

**Answer:** The **Proxy → Intercept** sub-tab, when toggled **on**, pauses every request from the browser, holding it for the tester to manually inspect/modify/forward (or drop) before it's actually sent — useful for real-time, in-the-moment manipulation of a specific request as you perform an action in the browser. **HTTP History** is a passive, complete log of every request/response that has passed through the proxy, whether Intercept was on or off — the more commonly used day-to-day view for reviewing everything that happened during a testing session and picking specific requests to send onward to Repeater/Intruder (Q5/Q6) for deeper manual testing.

---

### 5. What is Repeater, and how would you use it to manually test an endpoint?

**Answer:** Repeater lets you take a single captured request, **manually edit it**, and **resend it repeatedly**, comparing each response — the core tool for methodical, exploratory manual testing (probing one parameter at a time and observing exactly how the response changes), directly implementing the manual SQLi/XSS probing techniques from Security Testing guide file 42 Q16/Q17.
```
Original captured request:
GET /api/invoices?id=1042 HTTP/1.1
Host: app.example.com
Cookie: session=abc123...

-> Send to Repeater, then manually change id=1042 to id=1043 and resend
-> Compare: does the response now show a DIFFERENT user's invoice data? (IDOR test, file 42 Q15)
```

---

### 6. What is Intruder, and what are the four attack types?

**Answer:** Intruder automates sending **many variations** of a request — substituting one or more marked positions with values from a defined payload set — used for brute-forcing, fuzzing, and enumeration. Four attack types:
- **Sniper** — one payload set, cycled through **one position at a time** (other marked positions stay at their original value) — the default choice for testing a single parameter (e.g. trying many usernames one at a time against a fixed password).
- **Battering ram** — one payload set, but the **same** payload value is inserted into **all** marked positions simultaneously on each request — useful when the same value needs to appear in multiple places at once (e.g. a username that also appears in a hidden field).
- **Pitchfork** — **multiple** payload sets, one per position, iterated **in parallel** (request 1 uses payload-set-A's 1st value + payload-set-B's 1st value; request 2 uses each set's 2nd value; and so on) — used for testing paired/correlated values (e.g. a list of usernames paired with their *known-correct* corresponding passwords).
- **Cluster bomb** — **multiple** payload sets, but every **combination** of values across all sets is tried (a full cross-product) — the choice for a true brute-force across two independent unknowns (every username × every password combination), at the cost of a combinatorially larger number of requests.

---

### 7. What is Decoder used for, and give an example?

**Answer:** Decoder encodes/decodes data in common formats (Base64, URL encoding, HTML entities, hex, ASCII hex) and can also compute hashes — used constantly when a captured value (a token, a parameter) is obviously encoded and needs to be inspected in its real, underlying form, or when crafting an encoded payload to submit.
```
Captured cookie value: eyJ1c2VySWQiOjQyLCJyb2xlIjoibWVtYmVyIn0=

Decoder (Base64 decode) -> {"userId":42,"role":"member"}
```
This immediately reveals the cookie is a Base64-encoded JSON blob with **no encryption or signature protecting it** — a strong, testable signal worth immediately following up on: can this be modified (`"role":"admin"`), re-encoded, and submitted back to escalate privileges (Security Testing guide file 42 Q29)?

---

### 8. What is Comparer used for?

**Answer:** Comparer performs a word-level or byte-level **diff** between two pieces of data (typically two HTTP responses) — used to spot subtle differences between two otherwise-similar responses that might not be obvious from eyeballing each individually. Classic use case: comparing the response for a **valid username + wrong password** login attempt against an **invalid username** login attempt — if the responses differ even slightly (a different error message, a different response time, a different response length), that's a **username enumeration** vulnerability, letting an attacker determine which usernames are valid on the system before even attempting to guess passwords.

---

### 9. What is Sequencer used for?

**Answer:** Sequencer analyzes the **randomness/entropy** of a sequence of tokens (session IDs, password reset tokens, CSRF tokens) captured over many requests — testing whether the token generation is actually cryptographically random and unpredictable, or has exploitable patterns (sequential values, low actual entropy despite looking random at a glance, predictable timestamp-based generation). This directly tests the "session ID predictability" concern raised in Security Testing guide file 42 Q12 — feed Sequencer a large sample of captured tokens (it can auto-request many login/token-issuing requests itself), and it produces an entropy analysis/quality rating flagging whether the token generation is genuinely secure.

---

### 10. What is the Burp Scanner (Professional), and what's the difference between automated crawling and active scanning?

**Answer:** Burp's Scanner (Pro-only, Q1) automates vulnerability discovery in two phases: **Crawl** — automatically navigates the application (following links, submitting forms) to build a map of its full attack surface (analogous to a DAST tool's discovery phase, CI/CD guide file 21 Q17/Security Testing guide file 42 Q33). **Audit** — actively sends crafted, malicious payloads (SQLi probes, XSS probes, and hundreds of other known vulnerability signatures) against every discovered input, flagging findings by severity/confidence. This is what turns Burp from a purely manual tool into something usable for broad, scaled coverage — though (per Security Testing guide file 42 Q35) it's still fundamentally pattern-matching against *known* vulnerability signatures and structurally blind to business-logic-specific vulnerabilities that require human understanding of the application's intended rules.

---

### 11. What is Extender/the BApp Store, and name a commonly used extension.

**Answer:** Extender lets you install third-party or custom-written extensions (in Java, Python via Jython, or Ruby via JRuby) adding new functionality to Burp — the **BApp Store** is Burp's built-in marketplace of community-published extensions. Commonly used examples: **Logger++** (enhanced, filterable logging of all traffic, more powerful than the base HTTP History view), **Autorize** (automates authorization-testing by replaying every captured request under a *lower-privilege* session and flagging any that still succeed — directly automating the Broken Access Control testing methodology from Security Testing guide file 42 Q23), **JSON Web Tokens** (parses, decodes, and helps tamper-test JWTs directly within Burp — automating much of Security Testing guide file 42 Q28's manual JWT testing checklist), and **Turbo Intruder** (a scriptable, high-performance alternative to standard Intruder, purpose-built for testing race conditions, Security Testing guide file 42 Q30).

---

# Part 2 — Burp Suite: Step-by-Step Demonstrations

*All demonstrations below assume Burp's proxy is already configured per Part 1 Q3, and target a local/authorized test application (e.g. OWASP Juice Shop running locally) — never a live system without explicit authorization.*

## Demonstration 1: Manually Testing for SQL Injection with Repeater

**Step 1 — Capture the request.** With Intercept on (or just via HTTP History), submit a normal login form and locate the resulting `POST /login` request in Burp.
```
POST /rest/user/login HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{"email":"test@example.com","password":"correctpass"}
```
**Step 2 — Send to Repeater** (right-click the request → "Send to Repeater," or `Ctrl+R`).

**Step 3 — Modify the `email` field with a classic SQLi probe:**
```json
{"email":"' OR 1=1--","password":"anything"}
```
**Step 4 — Click "Send" and inspect the response.** A vulnerable application returns a `200` with a valid auth token (logged in as the *first* user in the database, since `OR 1=1` matches every row) instead of the expected `401 Unauthorized` — a clear, concrete confirmation of a real SQL injection vulnerability, reproduced with full control via Repeater rather than relying on a scanner's automated flag alone.

**Step 5 — Confirm with a time-based probe** (useful when the response doesn't visibly change, to distinguish "not vulnerable" from "vulnerable but blind"):
```json
{"email":"' OR SLEEP(5)--","password":"anything"}
```
An observably ~5-second-delayed response (visible directly in Repeater's response-time indicator) confirms the injected SQL genuinely executed server-side, even without any visible change in the response body — this is exactly the manual technique described conceptually in Security Testing guide file 42 Q17, now demonstrated with the actual tool.

---

## Demonstration 2: Testing for IDOR/BOLA with Repeater

**Step 1 — Log in as User A**, browse to a resource that's clearly yours (e.g. `GET /api/orders/1042`), and capture that request in Burp.

**Step 2 — Send to Repeater**, then simply change the ID:
```
GET /api/orders/1043 HTTP/1.1
Host: app.example.com
Cookie: session=<User A's session cookie>
```
**Step 3 — Send and inspect.** If the response returns `200` with a *different* order's real data (belonging to a different user), that's a confirmed IDOR/BOLA vulnerability (Security Testing guide file 42 Q15) — User A's own session was able to retrieve User B's private data purely by guessing/incrementing an ID, with zero server-side ownership check.

**Step 4 — Systematize this across every resource-by-ID endpoint** discovered in the Target → Site Map, since IDOR is commonly present on some endpoints in an application while correctly protected on others — one confirmed instance doesn't mean every endpoint is safe, and one clean result doesn't mean the whole app is safe either; this needs to be walked through methodically per endpoint (per Security Testing guide file 42 Q23's systematic testing-matrix approach).

---

## Demonstration 3: Brute-Force Testing a Login Endpoint with Intruder

**Step 1 — Capture a login request** and send it to Intruder (`Ctrl+I`).

**Step 2 — Mark the payload position** around the password field (Intruder auto-marks likely positions, or manually select the value and click "Add §"):
```
POST /login HTTP/1.1
...
{"username":"admin","password":"§placeholder§"}
```
**Step 3 — Choose attack type: Sniper** (Part 1 Q6) — a single position, single payload set, ideal for testing many password guesses against one fixed username.

**Step 4 — Load a payload list** (Payloads tab) — either a built-in wordlist or a custom list of common passwords.

**Step 5 — Start attack**, then sort the results grid by **response length** or **status code**. A successful login typically produces a response with a **different length or status code** than the many failed attempts (which usually all look identical to each other) — this makes the one successful guess visually obvious in the results grid without needing to manually inspect hundreds of individual responses one at a time.

**Step 6 — What this demonstrates about the application under test:** if this attack succeeds without ever being blocked/rate-limited/CAPTCHA'd, it's a direct, hands-on confirmation of the missing brute-force protection gap described in Security Testing guide file 42 Q20 — and re-running the exact same Intruder attack *after* a rate-limiting fix is deployed (expecting it to now be blocked after N attempts) is the correct way to verify that fix actually works, rather than just reviewing the fix's code.

---

## Demonstration 4: Decoding and Tampering with a JWT

**Step 1 — Capture a request** containing a JWT (typically in the `Authorization: Bearer <token>` header).

**Step 2 — Send the token value to Decoder**, and decode each of the three dot-separated segments as **Base64**:
```
Header (decoded):  {"alg":"HS256","typ":"JWT"}
Payload (decoded): {"userId":42,"role":"member","exp":1735689600}
```
**Step 3 — Tamper with the payload** in Decoder (change `"role":"member"` to `"role":"admin"`), then re-encode it back to Base64.

**Step 4 — Reassemble** the token (header.tamperedPayload.originalSignature) and send it back to the application via Repeater in the `Authorization` header. A properly-implemented server **re-verifies the signature against the modified payload and rejects it** (since the signature no longer matches); a vulnerable server that trusts the payload's claims without re-verifying the signature will incorrectly grant admin access — directly demonstrating the manual JWT-tampering test described in Security Testing guide file 42 Q28.

---

## Demonstration 5: Generating a CSRF Proof-of-Concept

**Step 1 — Capture a state-changing request** you suspect lacks CSRF protection (e.g. `POST /api/change-email`).

**Step 2 — Right-click the request → "Engagement tools" → "Generate CSRF PoC."** Burp automatically generates a complete, ready-to-use HTML page containing a hidden auto-submitting form replicating that exact request.

**Step 3 — Host/open that generated HTML page** (in a *different* browser session, or the same browser after switching to an "already logged in as the victim" state) and observe whether the action executes automatically without any user interaction beyond loading the page — a live, concrete demonstration of the CSRF vulnerability described in Security Testing guide file 42 Q5, rather than a purely theoretical description of the risk. If the application correctly requires a CSRF token that Burp's generated PoC page can't supply (since it doesn't know the value), the forged request correctly fails — a passing result confirming the protection works.

---

# Part 3 — Advanced Interview Q&A: Automating and Scaling Burp Usage

### Q1. Burp's Scanner needs to test authenticated pages, but sessions expire during a long automated scan — how do you handle this?

**Answer:** Burp's **Session Handling Rules** (Project options → Sessions) let you define a **macro** — a recorded sequence of requests (e.g. the login flow) that Burp automatically replays to obtain a **fresh** session whenever it detects the current one has expired (typically detected via a rule matching a specific response pattern, like a redirect to `/login` or a `401` status) — this keeps a long-running automated scan authenticated throughout, without a human needing to manually re-log-in and restart the scan partway through. This is a frequently-asked practical question specifically because it's a common real obstacle when first attempting to automate scanning of any non-trivial authenticated application.

### Q2. How would you integrate Burp Suite into a CI/CD pipeline?

**Answer:** Burp Suite Enterprise Edition (Q1) is purpose-built for this — it exposes an API/CLI for triggering scheduled or CI-triggered scans against a target and reporting results back in a CI-consumable format, directly implementing the DAST stage described in Security Testing guide file 42 Q33's DevSecOps pipeline design. For teams without an Enterprise license, an alternative is scripting Burp's REST API (available in Professional edition too, for local automation) to programmatically launch a scan against a freshly-deployed test/staging environment as a pipeline stage, with a CI script parsing the resulting report and failing the build on any critical/high finding — mirroring the same severity-based gating principle covered generally in file 42 Q33.

### Q3. What's the difference between using Burp Scanner's automated findings directly versus using Burp as a manual-testing platform — how do you decide the right balance for a given engagement?

**Answer:** Automated Scanner findings are fast and broad but come with a real false-positive rate and, more importantly, are structurally blind to business-logic-specific vulnerabilities (Security Testing guide file 42 Q35) — a scanner has no understanding of what a *specific* application's checkout flow, discount logic, or workflow ordering *should* be. The practical balance: run the automated Scanner first for broad, fast coverage of well-known vulnerability *patterns* (injection, XSS, missing headers), then invest manual Repeater/Intruder-driven testing time specifically on the application's unique, high-value business logic and authorization boundaries (IDOR/BOLA per-resource testing, workflow-order bypass testing) that no generic scanner signature could ever be written to detect — this mirrors the exact "automated tooling for known patterns, manual testing for business logic and novel issues" principle articulated generally in Security Testing guide file 42 Q35, now applied concretely to how you'd actually allocate a fixed amount of testing time using this specific tool.