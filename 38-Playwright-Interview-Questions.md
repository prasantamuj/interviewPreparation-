# 38. Playwright Interview Questions — Comprehensive Guide

*A dedicated, comprehensive bank of Playwright automation-tool interview questions — the kind commonly asked across company interviews, coding platforms, and QA/SDET interview prep sites (distinct from the general Web Testing guide, file 19, which covers Selenium/Playwright/cross-tool concepts broadly; this file goes deep specifically on Playwright). Organized Easy → Medium → Hard → Expert, with TypeScript examples (Playwright's most common usage language) and Python notes where the API differs meaningfully. Questions 30–50 were added after cross-checking other interview-prep platforms (InterviewBit, TestDino, and others — see Sources at the end) for commonly-asked questions not already covered here.*

---

## EASY

### 1. What is Playwright and who maintains it?

**Answer:** Playwright is an open-source browser automation/end-to-end testing framework created and maintained by Microsoft, supporting Chromium, Firefox, and WebKit from a single API, across Node.js/TypeScript, Python, Java, and .NET. It connects to browsers via the browser vendors' own automation protocols (CDP for Chromium, and dedicated protocols for Firefox/WebKit) rather than the W3C WebDriver protocol Selenium uses, which is the architectural root of most of its speed and reliability advantages.

---

### 2. What browsers does Playwright support, and how are they installed?

**Answer:** Chromium, Firefox, and WebKit (Safari's engine) — notably giving WebKit-based test coverage on Linux/Windows/Mac without needing an actual Mac/Safari, unlike Selenium which requires real Safari for WebKit testing. Installed via:
```bash
npm init playwright@latest
npx playwright install          # installs all three browser binaries
npx playwright install chromium # installs just one
```
Playwright manages its own bundled, version-pinned browser binaries rather than relying on the OS's installed browsers, which is what gives it consistent behavior across machines/CI without separate driver-version management (contrast with Selenium's historical ChromeDriver-version-matching pain).

---

### 3. What is auto-waiting in Playwright and what does it check before an action?

**Answer:** Before executing any action (click, fill, check), Playwright automatically waits (up to the configured timeout) for the target element to pass a series of **actionability checks**: attached to the DOM, visible, stable (not mid-animation), receives events (not obscured by another element), and enabled. This eliminates the majority of explicit waits Selenium scripts typically need (Web Testing guide file 19 Q11) — you generally just call `.click()` and Playwright handles the readiness check itself.

---

### 4. What locator strategies does Playwright provide, and which are recommended?

**Answer:** Recommended, in priority order: `getByRole()` (accessible role + name — matches how a screen reader/user perceives the page), `getByText()`, `getByLabel()`, `getByPlaceholder()`, `getByTestId()` (for a dedicated `data-testid` attribute). CSS and XPath (`page.locator('css=...')` / `page.locator('xpath=...')`) are supported but discouraged as a first choice since they couple tests to implementation/styling details rather than user-facing semantics.
```typescript
await page.getByRole('button', { name: 'Submit' }).click();
await page.getByLabel('Email').fill('test@example.com');
await page.getByTestId('cart-count').textContent();
```

---

### 5. What is the difference between `page.locator()` and directly calling `page.click()`?

**Answer:** `page.locator(selector)` creates a **Locator** — a lazy, reusable reference to an element (or set of matching elements) that re-queries the DOM fresh every time an action is performed on it, rather than resolving to a specific element immediately. Older Playwright APIs (`page.click(selector)`, deprecated/legacy style) resolve and act in one step without that reusable, auto-retrying object. Locators are the modern, recommended pattern precisely because their "re-query on every action" behavior is what underpins auto-waiting/auto-retrying reliably across a dynamic page.

---

### 6. How do you write a basic Playwright test, and what testing framework does it use?

**Answer:** Playwright ships its own test runner, `@playwright/test`, built on top of the core library:
```typescript
import { test, expect } from '@playwright/test';

test('homepage has correct title', async ({ page }) => {
    await page.goto('https://example.com');
    await expect(page).toHaveTitle(/Example Domain/);
});
```
**Input:** navigate to `example.com`.
**Expected Output:** test passes; title matches `/Example Domain/`.
Note the `page` fixture is injected automatically per test (Q14) — no manual browser/page setup boilerplate needed.

---

### 7. What is the difference between `page.click()` and `page.dblclick()`, and how do you perform a right-click?

**Answer:**
```typescript
await page.getByRole('button').click();                       // single left click
await page.getByRole('button').dblclick();                     // double click
await page.getByRole('button').click({ button: 'right' });     // right click
```
The `click()` method accepts an options object (`button`, `clickCount`, `position`, `modifiers`) covering most click variants without needing a separate low-level API for common cases (contrast with Selenium's `Actions` class requirement for the same, Web Testing guide file 19 Q17).

---

### 8. How do you take a screenshot in Playwright?

**Answer:**
```typescript
await page.screenshot({ path: 'homepage.png' });                 // viewport screenshot
await page.screenshot({ path: 'full.png', fullPage: true });      // full scrollable page
await page.getByTestId('cart').screenshot({ path: 'cart.png' });  // element-only screenshot
```
**Input:** call after navigating to a page.
**Expected Output:** a `.png` file written to disk capturing the specified scope.

---

## MEDIUM

### 9. What are Playwright fixtures, and how do `test`, `page`, `browser`, and `context` relate to each other?

**Answer:** Fixtures are `@playwright/test`'s dependency-injection mechanism providing pre-configured objects to each test via the test function's destructured parameter, with automatic setup/teardown:
- **`browser`** — one browser process, typically launched once and reused across many tests in a file for speed.
- **`context`** (`BrowserContext`) — an isolated, incognito-like session (its own cookies/storage/cache) created fresh per test by default — this is what gives Playwright tests strong isolation without the overhead of a new full browser process per test (Web Testing guide file 19 Q18).
- **`page`** — a single tab within a context, the primary object tests interact with.
```typescript
test('example', async ({ page, context, browser }) => {
    // page is already a fresh tab in a fresh, isolated context
});
```

---

### 10. How do you create a custom fixture in Playwright (e.g. an authenticated page)?

**Answer:**
```typescript
import { test as base } from '@playwright/test';

type MyFixtures = { loggedInPage: Page };

export const test = base.extend<MyFixtures>({
    loggedInPage: async ({ page }, use) => {
        await page.goto('/login');
        await page.getByLabel('Username').fill('testuser');
        await page.getByLabel('Password').fill('password123');
        await page.getByRole('button', { name: 'Log in' }).click();
        await use(page); // hand the ready-to-use page to the test
        // any code here runs as teardown after the test
    },
});

// usage
test('dashboard shows welcome message', async ({ loggedInPage }) => {
    await expect(loggedInPage.getByText('Welcome')).toBeVisible();
});
```
This is the Playwright-idiomatic replacement for a Page Object's setup method or a `@Before` hook (BDD guide file 27 Q10) — encapsulating reusable setup as a fixture keeps individual tests focused on the behavior being tested, not repeated login boilerplate.

---

### 11. How does Playwright handle multiple tabs/windows?

**Answer:**
```typescript
const [newPage] = await Promise.all([
    context.waitForEvent('page'),   // wait for the new tab/page event
    page.getByRole('link', { name: 'Open in new tab' }).click(),
]);
await newPage.waitForLoadState();
await expect(newPage).toHaveURL(/checkout/);
```
Each `BrowserContext` can have multiple `Page` objects; `context.waitForEvent('page')` is the standard pattern for catching a newly-opened tab (e.g. from `target="_blank"` links) right as it opens, avoiding a race condition between the click and the new page appearing.

---

### 12. How do you intercept and mock network requests in Playwright?

**Answer:**
```typescript
await page.route('**/api/products', async (route) => {
    await route.fulfill({
        status: 200,
        contentType: 'application/json',
        body: JSON.stringify([{ id: 1, name: 'Mock Product' }]),
    });
});
await page.goto('/products');
await expect(page.getByText('Mock Product')).toBeVisible();
```
**Input:** navigate to `/products` with the route mocked.
**Expected Output:** page renders "Mock Product" without ever hitting the real backend.
`page.route()` is Playwright's native network-interception API — used for mocking slow/unavailable/error-state dependencies (per API Testing guide file 18 Q18's stub/mock discussion), testing loading/error UI states on demand, and speeding up tests that don't need to exercise a real backend.

---

### 13. How do you wait for a specific network response rather than relying on auto-waiting alone?

**Answer:**
```typescript
const [response] = await Promise.all([
    page.waitForResponse((resp) => resp.url().includes('/api/orders') && resp.status() === 200),
    page.getByRole('button', { name: 'Place order' }).click(),
]);
const body = await response.json();
expect(body.status).toBe('confirmed');
```
Necessary when an action's *visual* completion (a button becoming clickable again) doesn't guarantee the underlying data operation has actually finished — ties directly to Web Testing guide file 19 Q11's point about auto-waiting covering element actionability but not custom app-level async conditions.

---

### 14. What is Playwright's Trace Viewer and how do you use it to debug a failing test?

**Answer:** The Trace Viewer records a complete, replayable timeline of a test run — DOM snapshots before/after each action, network requests, console logs, and screenshots — viewable in an interactive UI.
```typescript
// playwright.config.ts
use: { trace: 'on-first-retry' }  // or 'on', 'retain-on-failure'
```
```bash
npx playwright show-trace trace.zip
```
This is Playwright's direct answer to Web Testing guide file 19 Q20's "flaky in CI but not locally" debugging problem — rather than guessing from a screenshot alone, the trace lets you step through exactly what the page looked like and what network calls were in flight at each point in the failing run.

---

### 15. How do you run Playwright tests in parallel, and how is this different from sharding?

**Answer:** **Parallelism** (within one machine) — `@playwright/test` runs test *files* in parallel worker processes by default (`workers` config option), each worker getting its own isolated browser/context. **Sharding** (across machines) — splitting the total test suite across multiple CI machines/jobs via `--shard=1/4`, `--shard=2/4`, etc., each machine running a quarter of the suite — the infrastructure-level parallelism layer sitting on top of (not a replacement for) in-process worker parallelism (Web Testing guide file 19 Q18, CI/CD guide file 21 Q9).
```bash
npx playwright test --workers=4          # 4 parallel workers on this machine
npx playwright test --shard=2/4          # this machine runs shard 2 of 4
```

---

### 16. How do you handle authentication once and reuse it across many tests without logging in every time?

**Answer:** Playwright's `storageState` mechanism saves cookies/localStorage after a one-time login and reuses it as the starting state for other tests, avoiding repeated login flows in every test:
```typescript
// global-setup.ts (runs once)
const page = await browser.newPage();
await page.goto('/login');
await page.getByLabel('Username').fill('testuser');
await page.getByRole('button', { name: 'Log in' }).click();
await page.context().storageState({ path: 'auth.json' });
```
```typescript
// playwright.config.ts
use: { storageState: 'auth.json' }
```
Every test now starts already logged in, since each new context is seeded from the saved storage state — a significant speed win for a suite with many tests behind auth, and the practical implementation of the "chain requests / persist auth" pattern discussed conceptually in the Postman guide (file 23 Q9), applied to browser sessions.

---

### 17. How do you handle iframes and Shadow DOM in Playwright?

**Answer:** Covered in depth in Web Testing guide file 19 Q12/Q22 — the Playwright-specific summary:
```typescript
// iframe
await page.frameLocator('#payment-iframe').getByLabel('Card number').fill('4242424242424242');

// Shadow DOM (open shadow roots are pierced automatically)
await page.locator('my-web-component').locator('.inner-button').click();
```
`frameLocator` requires no explicit "switch into" / "switch back" bookkeeping (unlike Selenium's `driver.switchTo().frame()`), and standard locators transparently pierce open shadow roots without special syntax.

---

### 18. How do you run the same test across multiple browsers and configure device emulation?

**Answer:**
```typescript
// playwright.config.ts
projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'mobile-safari', use: { ...devices['iPhone 13'] } },
]
```
```bash
npx playwright test --project=chromium
```
Each `project` entry runs the entire test suite against that browser/device profile; `devices['iPhone 13']` bundles the correct viewport size, user agent, and touch-event emulation for realistic mobile-web testing (Mobile Testing guide file 25 Q1's hybrid/mobile-web category) without needing a real device or separate emulator tooling.

---

## HARD

### 19. How does Playwright's API testing (`request` context) work, and how would you combine UI and API testing in one test?

**Answer:** Playwright includes a built-in HTTP client (`APIRequestContext`) for pure API testing, usable standalone or alongside UI actions in the same test:
```typescript
test('order created via API appears in UI', async ({ page, request }) => {
    const response = await request.post('/api/orders', {
        data: { productId: 42, quantity: 1 },
    });
    expect(response.status()).toBe(201);
    const order = await response.json();

    await page.goto(`/orders/${order.id}`);
    await expect(page.getByText('Order Confirmed')).toBeVisible();
});
```
This directly implements the API Testing guide's (file 18) "validate via API, verify via UI" pattern in one framework/one test file, avoiding needing a separate tool (Postman/RestAssured) just to set up UI-test preconditions faster than clicking through the UI to create the same state.

---

### 20. How would you implement visual regression testing in Playwright?

**Answer:**
```typescript
await expect(page).toHaveScreenshot('homepage.png', {
    maxDiffPixelRatio: 0.02,
    mask: [page.getByTestId('current-timestamp')],  // exclude dynamic content
});
```
`toHaveScreenshot()` is Playwright's built-in visual-comparison assertion — first run generates the baseline, subsequent runs pixel-diff against it and fail if the difference exceeds the configured tolerance. `mask` excludes genuinely dynamic regions (Web Testing guide file 19 Q14's masking discussion) from the comparison so they don't cause false-positive failures on every run.

---

### 21. How do you generate Playwright test code automatically, and what is Codegen actually useful for vs. not?

**Answer:**
```bash
npx playwright codegen https://example.com
```
Opens a browser where manual clicks/typing are recorded and converted live into Playwright code, plus a Playwright Inspector panel for picking robust locators interactively. **Useful for:** quickly bootstrapping a test skeleton, discovering good locator strategies for a specific page, exploratory prototyping. **Not a substitute for:** a well-designed Page Object Model or fixture-based structure — codegen output is typically flat, unstructured, and full of implementation-detail locators that need refactoring into a maintainable suite, not something to commit to a repo verbatim (echoes the general anti-pattern warning against "codegen-only" automation raised implicitly across this guide collection's maintainability discussions, Web Testing guide file 19 Q5/Q21).

---

### 22. How do you handle file uploads and downloads in Playwright?

**Answer:**
```typescript
// Upload — no OS file picker interaction needed
await page.getByLabel('Upload file').setInputFiles('./fixtures/resume.pdf');

// Download
const [download] = await Promise.all([
    page.waitForEvent('download'),
    page.getByRole('button', { name: 'Export CSV' }).click(),
]);
await download.saveAs('./downloads/export.csv');
console.log(await download.path());
```
Matches the general pattern from Web Testing guide file 19 Q13, with Playwright's `download` event giving a structured `Download` object (path, suggested filename, save method) rather than requiring filesystem polling to detect a completed download.

---

### 23. How would you structure a large Playwright test suite for maintainability (Page Object Model, fixtures, config)?

**Answer:**
```typescript
// pages/LoginPage.ts
export class LoginPage {
    constructor(private page: Page) {}
    async login(username: string, password: string) {
        await this.page.getByLabel('Username').fill(username);
        await this.page.getByLabel('Password').fill(password);
        await this.page.getByRole('button', { name: 'Log in' }).click();
    }
}

// fixtures.ts
export const test = base.extend<{ loginPage: LoginPage }>({
    loginPage: async ({ page }, use) => { await use(new LoginPage(page)); },
});

// tests/login.spec.ts
test('valid login redirects to dashboard', async ({ page, loginPage }) => {
    await page.goto('/login');
    await loginPage.login('testuser', 'password123');
    await expect(page).toHaveURL('/dashboard');
});
```
Combines the Page Object Model (Web Testing guide file 19 Q5) with Playwright's fixture injection (Q9/Q10) so tests read as business-readable steps, locators live in exactly one place, and setup is reusable/composable rather than duplicated per test file.

---

### 24. How do you configure retries, timeouts, and reporters in `playwright.config.ts`?

**Answer:**
```typescript
export default defineConfig({
    timeout: 30_000,
    expect: { timeout: 5_000 },
    retries: process.env.CI ? 2 : 0,          // only retry in CI, not locally
    reporter: [['html'], ['junit', { outputFile: 'results.xml' }]],
    use: {
        actionTimeout: 10_000,
        trace: 'on-first-retry',
        video: 'retain-on-failure',
    },
});
```
The `retries` pattern (retry in CI, not locally) reflects the CI/CD guide's flaky-test-quarantine philosophy (file 21 Q11) — a small, bounded, *visible* retry allowance for genuine CI-environment flakiness, not a blanket mask for real bugs; pairing `retries` with `trace: 'on-first-retry'` ensures every retried (i.e. suspicious) run captures full debugging evidence automatically.

---

### 25. How would you debug a Playwright test interactively, step by step?

**Answer:**
```bash
npx playwright test --debug            # opens Playwright Inspector, pauses before each action
PWDEBUG=1 npx playwright test           # equivalent via env var
```
```typescript
await page.pause();  // insert inline to pause execution at a specific point mid-test
```
The Inspector lets you step through actions one at a time, inspect the live DOM, and even edit/test locators against the current page state interactively — the fastest way to iterate on a flaky or newly-written locator without a full test-run/edit/re-run cycle.

---

## EXPERT

### 26. How would you design a Playwright test architecture for a large enterprise application with hundreds of specs, needing fast CI feedback, high stability, and clear ownership?

**Answer:** Combining several of this guide's techniques into one coherent architecture:
- **Tiered execution** — a fast, required "smoke" project (`@playwright/test` tags via `test.describe('@smoke', ...)`) gating every PR, with the full regression suite sharded (Q15) across CI runners on a scheduled/nightly basis — mirrors CI/CD guide file 21 Q5's fast-gate-vs-full-suite split applied specifically to Playwright's tagging/sharding features.
- **Shared fixture library** (Q10) for cross-cutting concerns (auth via `storageState`, common API setup via the `request` fixture, Q19) published as an internal package so teams aren't duplicating boilerplate.
- **Strict POM boundaries** (Q23) with ownership mapped to feature teams (CODEOWNERS-style), so a UI change's test-maintenance cost lands on the team that made the change, not a central QA team.
- **Mandatory trace-on-failure + HTML report artifact upload in CI** (Q14/Q24) so any red build is immediately debuggable from CI artifacts alone, without needing local reproduction as the first debugging step.
- **Flake tracking and quarantine process** (CI/CD guide file 21 Q11) built on top of Playwright's own retry/reporter data — a test that only passes on retry gets flagged and routed to an owner, not silently tolerated indefinitely.
- **Cross-browser/device matrix scoped by real usage data** (Q18, Web Testing guide file 19 Q9) — full smoke suite on Chromium every commit, full cross-browser/device matrix nightly or pre-release, not on every PR.

---

### 27. Playwright's official positioning emphasizes "web-first assertions" and auto-retrying `expect()` — explain what this means mechanically and why it matters for flakiness.

**Answer:** A standard assertion library check (`assert x === y`) evaluates once, immediately — if the value isn't ready yet (e.g. text that appears after an async render), it fails instantly regardless of whether it would have been true a moment later. Playwright's `expect(locator).toHaveText(...)` (and similar web-first matchers) instead **polls/retries the assertion itself** internally up to its configured timeout, re-evaluating the locator and condition repeatedly until it passes or times out:
```typescript
await expect(page.getByTestId('cart-count')).toHaveText('3'); // retries internally, not a one-shot check
```
This mechanically eliminates an entire category of flaky test (assert-fired-one-render-cycle-too-early) without the test author writing any explicit wait/retry logic — the assertion *is* the wait. Understanding this distinguishes candidates who've internalized *why* Playwright is more stable than older frameworks from those who've only memorized that "Playwright has auto-waiting" as a fact without the underlying mechanism.

---

### 28. How would you extend Playwright to test a component library in isolation (Playwright Component Testing), and how does this change the test pyramid discussion from the Web Testing guide?

**Answer:** `@playwright/experimental-ct-react` (and equivalent packages for Vue/Svelte) mount a single component in a real browser without a full application/server, using the same Playwright API (`page.getByRole`, `expect`) against just that component's rendered output:
```typescript
import { test, expect } from '@playwright/experimental-ct-react';
import { Counter } from './Counter';

test('counter increments on click', async ({ mount }) => {
    const component = await mount(<Counter initial={0} />);
    await component.getByRole('button', { name: '+' }).click();
    await expect(component.getByText('1')).toBeVisible();
});
```
This sits at the **component-test layer** of the test pyramid (Web Testing guide file 19 Q25) — faster and more isolated than a full E2E Playwright test (no app server, no routing, no real backend), while still using real browser rendering (unlike a pure JSDOM-based unit test), giving genuine layout/CSS/event-handling fidelity that a non-browser component test can't. A mature Playwright-based strategy therefore often spans *all three* pyramid layers with the same tool/API family — component tests for isolated UI logic, full E2E specs (Q23) for critical user journeys — reducing the tooling fragmentation that traditionally existed between a separate component-testing tool and a separate E2E tool.

---

### 29. How does Playwright's architecture (single process controlling browsers via native protocols) fundamentally differ from Selenium's WebDriver-protocol architecture, and what specific classes of flakiness does this eliminate versus merely reduce?

**Answer:** Selenium's WebDriver protocol is a stateless, synchronous HTTP command protocol — every action (click, get text) is a full HTTP round-trip to a separate driver process, which itself translates the command to the browser; there's no persistent, low-latency channel for the client to observe the browser's real-time state between commands. Playwright instead maintains a **persistent, bidirectional connection** to the browser (via CDP for Chromium, or purpose-built protocols for Firefox/WebKit) from within the same Node.js process driving the test, letting it **subscribe to real browser events directly** (DOM mutations, network events, frame lifecycle) rather than only ever *polling* via repeated HTTP-style queries.
**Concretely eliminated, not just reduced:** race conditions between "the driver checked element state" and "the state changed a moment later" are structurally reduced because actionability checks (Q3) and web-first assertions (Q27) are evaluated against a live, eventing connection rather than a stale HTTP-round-trip snapshot — though it's important to be precise in an interview that this **reduces** rather than **fully eliminates** all flakiness classes (genuine application-level race conditions, backend timing issues, and test-data races per Test Data Management guide file 30 are architecture-independent and remain possible regardless of automation tool). The honest, senior-level framing: Playwright's architecture removes an entire *category* of tool-induced flakiness that was endemic to WebDriver's synchronous polling model, but doesn't and can't remove flakiness rooted in the application or test design itself.

---

## ADDITIONAL QUESTIONS (from other interview-prep platforms)

*The questions below were found while cross-checking other Playwright interview-question sources and cover ground the first 29 questions didn't — locator internals, dialog/network edge cases, fixture scoping, debugging-tool distinctions, flaky-test root causes specific to Playwright, and the newer AI/MCP-agent tooling layer.*

### 30. Why would you choose Playwright over Selenium for a new project?

**Answer:** Beyond the architectural difference (Q29), the practical decision factors interviewers look for: **built-in parallelism and test runner** (`@playwright/test` ships a runner, reporter, and parallelization out of the box — Selenium requires assembling TestNG/JUnit + a grid separately); **auto-waiting eliminates most explicit-wait boilerplate** (Q3, Q27) that Selenium suites accumulate over time; **native WebKit support** without needing real Safari (Q2); **built-in tracing/debugging tooling** (Trace Viewer, Inspector, UI Mode) with no third-party setup; and **first-class API testing and network interception** in the same tool (Q19, Q12). The honest counterpoint worth naming: Selenium has a far larger ecosystem, broader language support, and is often already deeply embedded in large legacy suites — "rewrite an existing mature Selenium suite in Playwright" is a much weaker case than "which tool for a new project," and a senior answer distinguishes the two scenarios rather than treating Playwright as unconditionally better.

---

### 31. What is async/await, and why does Playwright's API depend on it so heavily?

**Answer:** Nearly every Playwright action (`click()`, `fill()`, `waitForResponse()`, etc.) is asynchronous — it returns a `Promise` because the actual operation happens in the browser process, not in the Node.js process running the test, and the two communicate over the persistent connection described in Q29. `await` pauses execution of the test function until that promise resolves (the action actually completed in the browser) before moving to the next line:
```typescript
await page.getByRole('button', { name: 'Submit' }).click(); // waits for the click to actually happen
await expect(page.getByText('Success')).toBeVisible();       // only runs after
```
Forgetting `await` is one of the most common real bugs in Playwright test code — the test function races ahead to its next line (or finishes entirely) before the browser action completes, producing confusing, intermittent failures that look like flakiness but are actually a missing `await`.

---

### 32. What's the difference between `browser.newPage()` and `browser.newContext()` + `context.newPage()`, and when do you use which?

**Answer:** `browser.newPage()` is shorthand that implicitly creates a new isolated `BrowserContext` *and* a page inside it in one call — convenient for simple, single-page tests. Calling `browser.newContext()` explicitly gives you the `BrowserContext` object first, letting you configure it (viewport, permissions, `storageState`, locale) *before* creating any pages inside it, and lets you create **multiple pages sharing that same context** (useful for multi-tab scenarios, Q11, where both tabs should share cookies/session). Rule of thumb: use the explicit `newContext()` form whenever you need context-level configuration or multiple pages sharing one session; the shorthand `newPage()` is fine for a single default-configured page.

---

### 33. How would you set up a test involving two different user roles interacting at once (e.g. an admin approving something a regular user submitted)?

**Answer:** Two separate `BrowserContext`s (Q32) in the same test, each with its own `storageState` (Q16) so each is authenticated as a different user simultaneously:
```typescript
test('admin approves user submission', async ({ browser }) => {
    const userContext = await browser.newContext({ storageState: 'user-auth.json' });
    const adminContext = await browser.newContext({ storageState: 'admin-auth.json' });
    const userPage = await userContext.newPage();
    const adminPage = await adminContext.newPage();

    await userPage.goto('/submit');
    await userPage.getByRole('button', { name: 'Submit request' }).click();

    await adminPage.goto('/admin/requests');
    await expect(adminPage.getByText('New request pending')).toBeVisible();
    await adminPage.getByRole('button', { name: 'Approve' }).click();

    await userPage.reload();
    await expect(userPage.getByText('Approved')).toBeVisible();
});
```
Since each `BrowserContext` is fully isolated (separate cookies/storage, Q9), this genuinely simulates two independent browser sessions within a single test file, without needing two separate test runs or manual coordination.

---

### 34. What is "strict mode" for Playwright locators, and how do you fix a strict-mode violation?

**Answer:** By default, Playwright locator actions (`.click()`, `.fill()`, `.textContent()`) require the locator to resolve to **exactly one** matching element — if it matches zero or more than one, Playwright throws a strict-mode violation error rather than guessing (silently acting on the first match, which is what many older tools do and which causes hard-to-notice bugs when a page later gains a second matching element). Fixes:
```typescript
// Too broad — matches every button on the page
await page.locator('button').click(); // throws: strict mode violation, 5 elements found

// Fix 1: narrow with a more specific role/name
await page.getByRole('button', { name: 'Submit' }).click();

// Fix 2: scope to a container first
await page.getByTestId('checkout-form').getByRole('button', { name: 'Submit' }).click();

// Fix 3: explicitly pick one by position (last resort — fragile if order isn't guaranteed)
await page.locator('button').first().click();
```
Strict mode is a deliberate reliability feature, not an inconvenience to work around by defaulting to `.first()` everywhere — a strict-mode violation is usually Playwright correctly telling you your locator isn't specific enough yet.

---

### 35. How do you chain and filter locators (`.filter()`, `.and()`, `.or()`, `.nth()`)?

**Answer:**
```typescript
// filter() — narrow a locator by text or a nested element
await page.getByRole('listitem').filter({ hasText: 'Product A' })
    .getByRole('button', { name: 'Add to cart' }).click();

// and() — combine two conditions on the same elements
const errorRow = page.getByRole('row').filter({ hasText: 'Failed' })
    .and(page.getByRole('row').filter({ hasText: 'Critical' }));

// or() — match either condition
const closeButton = page.getByRole('button', { name: 'Close' })
    .or(page.getByRole('button', { name: 'Dismiss' }));

// nth() — pick by index when order is genuinely stable/meaningful
await page.getByRole('listitem').nth(2).click();
```
This is the recommended alternative to reaching for CSS/XPath (Q4) when a simple `getByRole`/`getByText` alone isn't specific enough — chaining/filtering keeps the locator semantic and readable rather than falling back to a brittle structural selector.

---

### 36. What's the difference between `page.locator()` and the older `page.$()` / `page.$$()` methods?

**Answer:** `page.$()`/`page.$$()` (ElementHandle-based, ported over from Puppeteer-style APIs) resolve to a specific DOM element (or list of elements) **immediately** at the time you call them — a snapshot in time, with no auto-waiting or auto-retrying built in, and prone to going stale if the DOM re-renders afterward (the same "stale element" problem Selenium suffers from, Web Testing guide file 19 Q16). `page.locator()` is lazy (Q5) — it doesn't resolve to a real element until an action is performed on it, and re-resolves fresh on every action, which is what gives it auto-waiting/auto-retrying for free. `$`/`$$` are effectively legacy/discouraged in modern Playwright code; `locator()` (and its `getBy*` convenience wrappers) is the correct default for all new tests.

---

### 37. What's the difference between `fill()`, `type()`/`pressSequentially()`, and when would you use each?

**Answer:**
```typescript
await page.getByLabel('Email').fill('test@example.com');            // sets the value directly (fast)
await page.getByLabel('Search').pressSequentially('playwright', { delay: 100 }); // types key-by-key
```
`fill()` sets the input's value directly (fires the appropriate input/change events but doesn't simulate individual keystrokes) — fast and correct for the overwhelming majority of form-filling scenarios. `pressSequentially()` (the modern replacement for the deprecated `type()`) simulates real keystroke-by-keystroke typing, needed specifically when testing UI that reacts to *each individual keystroke* (a live autocomplete/search-suggestion dropdown, a character counter, key-by-key input validation) where `fill()`'s single-shot value-set wouldn't trigger the same per-keystroke behavior. Defaulting to `pressSequentially()` everywhere "to be safe" is an anti-pattern — it's meaningfully slower and unnecessary for simple form fields.

---

### 38. Why should you avoid `page.waitForTimeout()`?

**Answer:** `waitForTimeout(ms)` is a hardcoded sleep — it waits a fixed duration regardless of whether the condition you actually care about happened sooner (wasting time) or later (still flaky, if the real async operation sometimes takes longer than your guessed timeout) — exactly the hardcoded-sleep anti-pattern called out generally in Web Testing guide file 19 Q4. Playwright's whole design (auto-waiting, web-first assertions, `waitForResponse`/`waitForLoadState`) exists specifically so you never need to guess a duration — you wait for the *actual condition* (element visible, response received, URL changed) instead. `waitForTimeout` should be treated as a debugging-only tool (e.g. temporarily slowing down a test to watch it visually) or an absolute last resort for a condition genuinely impossible to observe any other way, never a default synchronization strategy.

---

### 39. What's the difference between `waitForLoadState()`, `waitForURL()`, and `waitForResponse()`?

**Answer:**
- **`waitForLoadState(state)`** — waits for a page-level lifecycle event: `'load'` (all resources loaded), `'domcontentloaded'`, or `'networkidle'` (no network activity for 500ms — useful but can be slow/flaky on pages with persistent background polling, so it's best reserved for pages that genuinely go fully idle).
- **`waitForURL(pattern)`** — waits for the page's URL to match a given string/regex, typically after a client-side navigation/redirect (`await page.waitForURL('**/dashboard')`).
- **`waitForResponse(matcher)`** (Q13) — waits for a *specific network response* matching a URL/predicate, the most targeted of the three, used when you need to confirm a particular API call actually completed (and optionally inspect its body) rather than a generic page-level signal.
Choosing the most specific of the three for what you're actually waiting on (usually `waitForResponse` for a data-dependent assertion, `waitForURL` for a navigation) produces more reliable, less arbitrarily-slow tests than defaulting to the broadest (`waitForLoadState('networkidle')`) for everything.

---

### 40. How do you handle native browser dialogs (`alert`, `confirm`, `prompt`) in Playwright?

**Answer:** Unlike Selenium's separate `Alert` API (Web Testing guide file 19 Q8), Playwright handles dialogs via an **event listener** registered *before* the action that triggers the dialog, since a native dialog blocks the page and must be handled proactively:
```typescript
page.on('dialog', async (dialog) => {
    console.log(dialog.message());     // read the alert/confirm text
    await dialog.accept();             // or dialog.dismiss(), or dialog.accept('some text') for prompt()
});
await page.getByRole('button', { name: 'Delete account' }).click(); // triggers a confirm() dialog
```
If no `dialog` listener is registered, Playwright **auto-dismisses** any dialog by default (unlike a real browser, which would block indefinitely) — meaning a test can silently proceed past a dialog you didn't realize was there, which is worth explicitly knowing since it can mask a bug rather than surfacing it as a hang.

---

### 41. How do you abort or modify a request in flight using `page.route()`, beyond just mocking a full response?

**Answer:** `route.fulfill()` (Q12) fully replaces the response. Two other common patterns:
```typescript
// Abort a request entirely — simulate an offline/failed third-party call
await page.route('**/analytics.js', (route) => route.abort());

// Modify the outgoing request before it's sent (e.g. inject a header)
await page.route('**/api/**', (route) => {
    const headers = { ...route.request().headers(), 'X-Test-Run-Id': 'run-123' };
    route.continue({ headers });
});
```
`route.abort()` is the direct implementation of the "simulate a dependency being unavailable" testing pattern (API Testing guide file 18 Q31/Performance Testing guide file 26 Q11) at the browser-network layer — useful for testing a frontend's error-state handling when a specific third-party script or API call fails, without needing to actually take that dependency down.

---

### 42. What's the difference between worker-scoped and test-scoped fixtures?

**Answer:** By default, a custom fixture (Q10) is created fresh for **every test** (test-scoped). Declaring it worker-scoped instead creates it **once per worker process** and reuses it across every test that worker runs:
```typescript
export const test = base.extend<{}, { sharedApiToken: string }>({
    sharedApiToken: [async ({}, use) => {
        const token = await fetchApiTokenOnce(); // expensive — do it once per worker, not per test
        await use(token);
    }, { scope: 'worker' }],
});
```
Use worker-scoped fixtures for genuinely expensive, safely-shareable setup (an auth token that doesn't need to be unique per test, a database connection pool) — but be careful: a worker-scoped fixture's state is **shared across all tests in that worker**, so it must be read-only or safely reusable, never something a test mutates in a way that could leak into a sibling test (the same test-isolation principle from Test Data Management guide file 30 Q5, applied to fixture scope specifically).

---

### 43. What's the difference between Playwright Inspector, UI Mode, and `--debug`?

**Answer:**
- **`--debug`** (or `PWDEBUG=1`) — launches the **Playwright Inspector**, a separate debugger window that pauses before each action, lets you step through, and includes a locator picker — best for debugging one specific failing test in isolation.
- **UI Mode** (`npx playwright test --ui`) — a full interactive test-runner UI showing the whole test suite in a sidebar, with time-travel debugging (scrub through a completed run's DOM snapshots at each step, similar to Trace Viewer but live/interactive during development), watch mode (re-runs affected tests on file save), and the ability to pick and re-run individual tests — the primary tool for active day-to-day test *authoring*, not just post-failure debugging.
- **Trace Viewer** (Q14) — for inspecting a trace *artifact* after the fact (e.g. downloaded from a CI run), not a live/interactive session against a running browser.
A well-rounded answer distinguishes these by *when* you'd reach for each: UI Mode while writing/iterating on tests locally, Inspector/`--debug` for stepping through one specific test's logic, Trace Viewer for post-mortem debugging of a CI failure you can't reproduce locally.

---

### 44. What are the most common root causes of flaky tests specifically in a Playwright suite (as opposed to generic flakiness causes)?

**Answer:** Building on the general causes (Web Testing guide file 19 Q4), the Playwright-specific ones interviewers listen for:
- **Missing `await`** (Q31) — the single most common Playwright-specific flaky-test cause; the test races ahead of an async action.
- **Asserting before a client-side re-render settles**, bypassing web-first assertions (Q27) in favor of a one-shot check (e.g. `expect(await locator.textContent()).toBe(...)` instead of `await expect(locator).toHaveText(...)` — the former doesn't retry).
- **Overusing `waitForTimeout`** (Q38) instead of condition-based waits, especially against a backend with variable response times.
- **Test data races under parallel execution** — same root cause as any framework (Test Data Management guide file 30 Q5), not Playwright-specific, but worth naming since Playwright's default high parallelism (Q15) surfaces this class of bug *faster* than a slower, more sequential legacy suite would.
- **`networkidle` waits on pages with persistent background polling/analytics** (Q39) — the wait never actually resolves cleanly (or resolves inconsistently) because the page genuinely never goes idle, producing intermittent timeouts.
- **Shared worker-scoped fixture state accidentally mutated by one test** (Q42) leaking into another test on the same worker.

---

### 45. How do you isolate or deprioritize known-slow tests so they don't block a fast CI gate?

**Answer:** Tag slow/expensive tests explicitly and run them as a separate project/job:
```typescript
test('full data export of 100k records @slow', async ({ page }) => { /* ... */ });
```
```bash
npx playwright test --grep-invert @slow    # fast required gate — excludes slow tests
npx playwright test --grep @slow            # separate, slower scheduled job
```
This is the Playwright-specific mechanism for the CI/CD guide's fast-gate-vs-scheduled-full-suite split (file 21 Q5) — `--grep`/`--grep-invert` against a tagging convention in the test title (or `test.describe.configure({ mode: 'serial' })`/annotations in newer versions) lets one codebase serve both a lean per-PR gate and a comprehensive scheduled run without maintaining two separate test suites.

---

### 46. What is Playwright MCP, and how is it different from the Playwright CLI (`codegen`)?

**Answer:** The **Playwright CLI**'s `codegen` (Q21) is a **record-and-generate** tool — a human manually interacts with a browser and Playwright translates those exact recorded actions into static code, once, at authoring time. **Playwright MCP** (Recipe C in file 37, and file 07) exposes Playwright's browser-control actions as MCP tools an **LLM agent calls dynamically at runtime**, deciding the action sequence itself from a natural-language goal, potentially differently each run depending on the page's current state — codegen produces fixed code you commit to your repo; MCP-driven execution is a live, adaptive agent session that doesn't produce a static script by default (though a session can optionally be used to *bootstrap* one). The practical distinction worth stating clearly in an interview: codegen is a one-time authoring aid for deterministic scripts; MCP is a runtime execution mode for non-deterministic, natural-language-driven testing (Web Testing guide's determinism tradeoffs, and file 37 Part D's limitations discussion, apply directly to MCP but not to codegen-authored scripts).

---

### 47. When would you use Codegen versus an AI agent (Playwright MCP) for generating/running tests?

**Answer:** **Codegen** — when you know the exact scenario and want a fast starting point for a *permanent, deterministic* regression test you'll commit and maintain (Q21/Q46) — the output is refined into a stable script, not re-generated each run. **AI agent (MCP)** — for exploratory testing, rapidly covering a brand-new feature before a scripted suite exists, or natural-language-driven test authoring where adapting to minor UI drift automatically is more valuable than perfect determinism (Web Testing guide file 19's exploratory-testing discussion, file 37 Part D). A mature workflow often uses both in sequence: an MCP agent explores and validates a new scenario quickly, and once it's proven valuable, it gets "graduated" into a codegen-assisted, hand-refined permanent script (file 37 D5's graduation pattern) — treating the two as complementary stages, not competing choices.

---

### 48. When should you *not* use Playwright?

**Answer:** A good calibration question testing whether a candidate treats Playwright as a universal hammer or understands its actual scope:
- **Pure unit/logic testing** — Playwright is a browser-automation/E2E tool; testing a pure function or business-logic class doesn't need a browser at all and belongs in a fast unit-test framework (Jest/Vitest/pytest), not Playwright, even though Playwright *can* technically run assertions on non-browser code.
- **Native mobile app testing** — Playwright automates web browsers (including mobile-web emulation, Q18) but doesn't drive native iOS/Android apps; that's Appium's domain (Mobile Testing guide file 25).
- **Extremely high-volume load/performance testing** — Playwright can measure client-side timing (K12-adjacent concerns) but isn't designed to simulate thousands of concurrent virtual users the way k6/JMeter/Gatling are (Performance Testing guide file 26) — using it for load generation is misusing the tool.
- **When a project is already deeply invested in a mature, stable Selenium suite** with no acute pain point — a rewrite purely for Playwright's technical advantages (Q30) needs to be weighed against real migration cost, not treated as an automatic win.

---

### 49. What are the security and data-privacy risks of using AI testing agents (e.g. Playwright MCP-driven agents) against real applications?

**Answer:** Extends file 37's security-testing content (Part J there) to the specific case of an agent *driving your own application* rather than being tested itself:
- **Credential/PII exposure to the LLM provider** — if an agent session includes real user data (screenshots, page content, form values) in its context sent to a third-party LLM API, that data leaves your infrastructure boundary; test/staging data used in agent-driven sessions should follow the same synthetic/masked-data discipline as any other test environment (Test Data Management guide file 30), never real production PII.
- **Unintended destructive actions** — an agent given broad tool access and a loosely-specified goal could take an unintended real action (submitting a real form, deleting real test data) beyond what a human would have done manually; scope agent sessions to sandboxed environments with least-privilege access (file 37 Part C9's principle, applied to Playwright MCP specifically).
- **Prompt injection via page content** — a page under test could (accidentally, via user-generated content, or adversarially in a security-testing context) contain text that hijacks the agent's next action (file 37 J1's indirect injection risk, now via *webpage content* specifically rather than a document/email) — a real concern if an agent is ever pointed at pages containing untrusted user-generated content.
- **Audit trail gaps** — an agent's dynamically-decided action sequence needs the same tracing/logging (file 37 K18) as any other agent, so a problematic session (whether a bug or a security incident) can be reconstructed after the fact.

---

### 50. In an AI-driven testing pipeline, what's the difference between an "Autonomous" workflow and an "Approval-Required" checkpoint?

**Answer:** An **Autonomous** workflow lets the agent execute its full planned action sequence without pausing for human confirmation — appropriate for lower-risk, well-sandboxed scenarios (read-only exploratory testing, actions fully contained to disposable test data) where a wrong action's blast radius is small and recoverable. An **Approval-Required** checkpoint inserts a mandatory human confirmation step before the agent proceeds past a specific point — reserved for higher-risk actions (anything touching real/production-adjacent systems, an irreversible action, a first-time-ever execution of a new agent workflow not yet proven reliable) — directly mirroring file 37's L2 enterprise-agent-testing answer ("human-approval gates for high-risk actions... graduating to full autonomy only after a sustained period of demonstrated reliability"). Designing *which* checkpoints get which treatment is itself a risk-based decision (Situational Questions guide file 32's risk-based prioritization theme) that should be made explicitly and documented, not left to default tooling behavior or individual engineer discretion per run.

---

**Sources** (for questions 30–50, cross-referenced against multiple platforms and rewritten in this guide's own words with additional context/examples):
- [Playwright Interview Questions and Answers for Automation Testers (2026) — InterviewBit](https://www.interviewbit.com/playwright-interview-questions-answers/)
- [85+ Playwright Interview Questions and Answers (2026) — TestDino](https://testdino.com/playwright-interview-questions-answers-2026)

---

## ADDITIONAL QUESTIONS — Practical Walkthroughs (TypeScript + Python)

*Every question below is answered with runnable code in **both** TypeScript and Python (`pytest-playwright` / `playwright.sync_api`), since the two APIs differ mainly in naming convention (`camelCase` vs `snake_case`) and a few idioms (Python favors context managers over `Promise.all`). Some topics were already covered TS-only earlier in this guide (cross-referenced below) and are given a Python counterpart here; the rest are new, hands-on "how do I actually do X" questions.*

### 51. What is Playwright, and why is it preferred over Selenium *and* Cypress?

**Answer:** Playwright vs Selenium is covered in depth in Q1/Q29/Q30. Playwright vs **Cypress** specifically:
| | Playwright | Cypress |
|---|---|---|
| Architecture | Runs *outside* the browser, controls it via CDP/native protocols (Q29) | Runs *inside* the browser's JS execution context |
| Multi-tab / multi-origin | Native support (Q11) | Historically limited — Cypress traditionally can't easily control two tabs or navigate across origins mid-test |
| Browser support | Chromium, Firefox, WebKit | Chromium-family + Firefox (WebKit support is newer/more limited) |
| Language support | TypeScript/JS, Python, Java, .NET | JavaScript/TypeScript only |
| Parallelism | Built into the free OSS test runner (Q15) | Free tier runs serially; parallel/sharded execution requires the paid Cypress Cloud dashboard |
| API testing | Built-in `request` context (Q7/Q57) | Possible via `cy.request()` but less full-featured |
Cypress still has strong points (a very polished interactive test-runner UI historically, real-time reload during authoring), but Playwright's cross-browser reach, native multi-tab/multi-origin support, multi-language support, and free built-in parallelism are usually the deciding factors cited in interviews for why teams pick it over Cypress specifically.

---

### 52. Explain Playwright's "Auto-waiting" mechanism. *(with Python)*

**Answer:** Full mechanism explained in Q3/Q27. Same behavior, both languages — no manual wait needed before the click below even if the button becomes enabled asynchronously:
```typescript
// TypeScript
await page.getByRole('button', { name: 'Submit' }).click(); // auto-waits for visible+stable+enabled
await expect(page.getByText('Success')).toBeVisible();       // auto-retries until true or timeout
```
```python
# Python (sync API)
page.get_by_role("button", name="Submit").click()   # auto-waits, identical semantics
expect(page.get_by_text("Success")).to_be_visible()  # auto-retries
```
**Input:** click a button whose target text renders 300ms later via an async state update.
**Expected Output:** test passes without any explicit `sleep`/`waitForTimeout` in either language.

---

### 53. What is the difference between a Browser, a Browser Context, and a Page? *(with Python)*

**Answer:** Full explanation in Q9/Q32.
```typescript
// TypeScript
const browser = await chromium.launch();
const context = await browser.newContext();
const page = await context.newPage();
await page.goto('https://example.com');
```
```python
# Python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    context = browser.new_context()
    page = context.new_page()
    page.goto("https://example.com")
```
**Input:** launch Chromium, create one context, one page, navigate.
**Expected Output:** a loaded page object ready for interaction, isolated from any other context's cookies/storage.

---

### 54. What are Playwright Locators, and why are they preferred over standard CSS/XPath? *(with Python)*

**Answer:** Full reasoning in Q4/Q36. Note the naming convention shift: TypeScript's `camelCase` methods become Python's `snake_case`.
```typescript
// TypeScript
await page.getByRole('button', { name: 'Add to cart' }).click();
await page.getByLabel('Email').fill('test@example.com');
await page.getByTestId('cart-count').textContent();
```
```python
# Python
page.get_by_role("button", name="Add to cart").click()
page.get_by_label("Email").fill("test@example.com")
page.get_by_test_id("cart-count").text_content()
```
Locators are preferred over raw CSS/XPath because they express **user-facing intent** (a role and accessible name, matching how a real user/screen-reader perceives the element) rather than DOM structure, and they auto-wait/auto-retry (Q3) — a CSS selector string alone has neither property.

---

### 55. How do you handle authentication (login) across multiple tests efficiently? *(with Python)*

**Answer:** Full pattern in Q16. Python's `pytest-playwright` plugin uses the same `storage_state` concept:
```typescript
// TypeScript — global-setup.ts (see Q65 below for the full setup file)
await context.storageState({ path: 'auth.json' });
// playwright.config.ts
use: { storageState: 'auth.json' }
```
```python
# Python — save once
context.storage_state(path="auth.json")

# Python — reuse in every test via a fixture (conftest.py)
import pytest

@pytest.fixture(scope="session")
def browser_context_args(browser_context_args):
    return {**browser_context_args, "storage_state": "auth.json"}
```
**Input:** log in once, save cookies/localStorage; every subsequent test's `context`/`page` fixture starts pre-authenticated.
**Expected Output:** zero repeated login UI flows across the whole suite, in either language.

---

### 56. What are Playwright Fixtures? *(with Python)*

**Answer:** TypeScript fixtures explained in Q9/Q10/Q42. Python's `pytest-playwright` plugin uses **pytest's own native fixture system** (not a Playwright-specific mechanism) — `page`, `context`, and `browser` arrive as standard pytest fixtures, and custom ones are just regular pytest fixtures in `conftest.py`:
```typescript
// TypeScript — custom fixture
export const test = base.extend<{ loginPage: LoginPage }>({
    loginPage: async ({ page }, use) => { await use(new LoginPage(page)); },
});
```
```python
# Python — conftest.py
import pytest
from pages.login_page import LoginPage

@pytest.fixture
def login_page(page):
    return LoginPage(page)

# test_login.py
def test_valid_login(login_page, page):
    login_page.login("testuser", "password123")
    expect(page).to_have_url("/dashboard")
```
The conceptual role is identical (reusable, auto-injected setup/teardown per test) — Python just piggybacks on pytest's existing, already-familiar fixture system rather than Playwright inventing a parallel one.

---

### 57. How do you perform API testing within Playwright (achieving API testing using Playwright)? *(with Python)*

**Answer:** Full explanation in Q19. Same `APIRequestContext` concept in both languages:
```typescript
// TypeScript
test('order created via API', async ({ request }) => {
    const response = await request.post('/api/orders', { data: { productId: 42, quantity: 1 } });
    expect(response.status()).toBe(201);
    const order = await response.json();
    expect(order.productId).toBe(42);
});
```
```python
# Python
def test_order_created_via_api(page, request_context):
    response = request_context.post("/api/orders", data={"productId": 42, "quantity": 1})
    assert response.status == 201
    order = response.json()
    assert order["productId"] == 42
```
**Input:** `POST /api/orders` with `{productId: 42, quantity: 1}`.
**Expected Output:** `201` status, response body's `productId` equals `42` — validated purely through Playwright's HTTP client, no browser needed for this test at all (though it can run in the same file/session as a UI test, per Q19's combined example).

---

### 58. What is the Playwright Trace Viewer? *(with Python)*

**Answer:** Full explanation in Q14. Enabling it differs slightly by config location:
```typescript
// playwright.config.ts
use: { trace: 'on-first-retry' }
```
```python
# pytest.ini or command line
# pytest --tracing=retain-on-failure
```
```bash
npx playwright show-trace trace.zip   # same viewer, same command, regardless of which language generated the trace
```
The Trace Viewer artifact and viewing command are identical either way — traces are a language-agnostic `.zip` file format, so a trace generated by a Python test suite opens in exactly the same visual tool as one generated by TypeScript.

---

### 59. How do you handle dynamic elements or elements that take time to load? *(with Python)*

**Answer:** Auto-waiting (Q3/Q52) handles the majority of cases automatically. For elements gated behind an async condition not tied to a single element's own state (Q39), wait explicitly:
```typescript
// TypeScript
await page.waitForSelector('.product-list li', { state: 'visible' });
await page.waitForResponse(resp => resp.url().includes('/api/products') && resp.status() === 200);
```
```python
# Python
page.wait_for_selector(".product-list li", state="visible")
page.wait_for_response(lambda r: "/api/products" in r.url and r.status == 200)
```
**Input:** a product list rendered only after an async API call resolves.
**Expected Output:** the wait resolves only once the real content is present — no hardcoded `sleep`/`waitForTimeout` (Q38) in either language.

---

### 60. How does Playwright handle parallel test execution, and what is Sharding? *(with Python)*

**Answer:** Full concept in Q15. Both languages expose the same two levers — in-process worker parallelism and cross-machine sharding — through their respective CLIs:
```bash
# TypeScript
npx playwright test --workers=4
npx playwright test --shard=2/4

# Python
pytest --numprocesses=4              # via pytest-xdist, the Python equivalent of --workers
pytest --shard-id=2 --num-shards=4   # via pytest-playwright's sharding support (or pytest-split)
```
**Input:** a suite of 100 tests split 4 ways.
**Expected Output:** each shard/worker runs ~25 tests; total wall-clock time drops roughly 4x versus fully sequential execution (minus coordination overhead) in either ecosystem.

---

### 61. How do you intercept and mock network requests? *(with Python)*

**Answer:** Full pattern in Q12/Q41.
```typescript
// TypeScript
await page.route('**/api/products', async (route) => {
    await route.fulfill({ status: 200, contentType: 'application/json', body: JSON.stringify([{ id: 1, name: 'Mock Product' }]) });
});
```
```python
# Python
def handle_route(route):
    route.fulfill(status=200, content_type="application/json", body='[{"id": 1, "name": "Mock Product"}]')

page.route("**/api/products", handle_route)
```
**Input:** navigate to `/products` with the route mocked as above.
**Expected Output:** page renders "Mock Product" without a real backend call, in either language.

---

### 62. How do you structure a scalable Playwright framework (Page Object Model)? *(with Python)*

**Answer:** Full TypeScript pattern in Q23.
```typescript
// TypeScript — pages/LoginPage.ts
export class LoginPage {
    constructor(private page: Page) {}
    async login(username: string, password: string) {
        await this.page.getByLabel('Username').fill(username);
        await this.page.getByLabel('Password').fill(password);
        await this.page.getByRole('button', { name: 'Log in' }).click();
    }
}
```
```python
# Python — pages/login_page.py
class LoginPage:
    def __init__(self, page):
        self.page = page

    def login(self, username: str, password: str):
        self.page.get_by_label("Username").fill(username)
        self.page.get_by_label("Password").fill(password)
        self.page.get_by_role("button", name="Log in").click()

# test_login.py
def test_valid_login(page):
    login_page = LoginPage(page)
    page.goto("/login")
    login_page.login("testuser", "password123")
    expect(page).to_have_url("/dashboard")
```
Same structural principle either way: one class per page, locators defined once, tests read as business-readable steps (Web Testing guide file 19 Q5).

---

### 63. A test passes locally but is flaky in CI/CD. How do you debug it? *(with Python)*

**Answer:** Methodology covered in depth in Web Testing guide file 19 Q20; the Playwright-specific tooling to reach for is identical regardless of language, since traces/videos are language-agnostic artifacts (Q58):
```bash
# TypeScript — capture full evidence automatically on CI retries
# playwright.config.ts: use: { trace: 'on-first-retry', video: 'retain-on-failure' }

# Python — equivalent via CLI flags or pytest.ini
pytest --tracing=retain-on-failure --video=retain-on-failure
```
Then: download the trace/video artifact from the CI run, open with `npx playwright show-trace trace.zip` (Q14), and check specifically for CI-only differences — headless vs headful rendering, CPU/network throttling under CI's shared runners, timezone/locale differences, or a parallelism level higher than the CI machine can comfortably handle (Web Testing guide file 19 Q20's full checklist applies here regardless of which language wrote the test).

---

### 64. How do you interact with elements inside iframes or Shadow DOM? *(with Python)*

**Answer:** Full explanation in Q17.
```typescript
// TypeScript
await page.frameLocator('#payment-iframe').getByLabel('Card number').fill('4242424242424242');
await page.locator('my-web-component').locator('.inner-button').click(); // pierces open shadow DOM
```
```python
# Python
page.frame_locator("#payment-iframe").get_by_label("Card number").fill("4242424242424242")
page.locator("my-web-component").locator(".inner-button").click()  # pierces open shadow DOM
```
**Input:** a payment form rendered inside a cross-origin `<iframe>`.
**Expected Output:** the card-number field is filled correctly in either language, with no manual "switch into frame / switch back" bookkeeping required.

---

### 65. Create the Authentication Setup File

**Answer:** A dedicated setup step that logs in **once** before the test suite runs, saving the authenticated session to disk for every other test to reuse (the mechanism behind Q16/Q55).
```typescript
// TypeScript — auth.setup.ts
import { test as setup } from '@playwright/test';

const authFile = 'playwright/.auth/user.json';

setup('authenticate', async ({ page }) => {
    await page.goto('/login');
    await page.getByLabel('Username').fill('testuser');
    await page.getByLabel('Password').fill('password123');
    await page.getByRole('button', { name: 'Log in' }).click();
    await page.waitForURL('/dashboard');
    await page.context().storageState({ path: authFile });
});
```
```typescript
// playwright.config.ts
projects: [
    { name: 'setup', testMatch: /auth\.setup\.ts/ },
    { name: 'chromium', use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' }, dependencies: ['setup'] },
]
```
```python
# Python — conftest.py (session-scoped fixture achieving the same one-time-login goal)
import pytest
from pathlib import Path

AUTH_FILE = Path("playwright/.auth/user.json")

@pytest.fixture(scope="session")
def auth_setup(browser):
    if not AUTH_FILE.exists():
        AUTH_FILE.parent.mkdir(parents=True, exist_ok=True)
        context = browser.new_context()
        page = context.new_page()
        page.goto("/login")
        page.get_by_label("Username").fill("testuser")
        page.get_by_label("Password").fill("password123")
        page.get_by_role("button", name="Log in").click()
        page.wait_for_url("/dashboard")
        context.storage_state(path=str(AUTH_FILE))
        context.close()
    return str(AUTH_FILE)
```
**Input:** run the suite for the first time with no `auth.json`/`user.json` present.
**Expected Output:** one login happens (via the dedicated `setup` project in TS, or the session-scoped fixture in Python), producing a saved storage-state file every other test then reuses (Q66) — a real login only ever happens once per suite run, not once per test.

---

### 66. Write Authenticated Tests

**Answer:** Consuming the storage state produced in Q65 — every test starts already logged in, no login steps inside the test itself:
```typescript
// TypeScript — any test file under the 'chromium' project (Q65's config) is automatically authenticated
import { test, expect } from '@playwright/test';

test('authenticated user sees their profile', async ({ page }) => {
    await page.goto('/profile'); // no login step needed — storageState already applied
    await expect(page.getByText('Welcome, testuser')).toBeVisible();
});
```
```python
# Python
import pytest

@pytest.fixture
def authenticated_page(browser, auth_setup):
    context = browser.new_context(storage_state=auth_setup)
    page = context.new_page()
    yield page
    context.close()

def test_authenticated_user_sees_profile(authenticated_page):
    authenticated_page.goto("/profile")
    expect(authenticated_page.get_by_text("Welcome, testuser")).to_be_visible()
```
**Input:** navigate directly to `/profile`, a page requiring authentication.
**Expected Output:** the profile page loads immediately (no redirect to `/login`), and "Welcome, testuser" is visible — confirming the reused session is genuinely authenticated, in either language.

---

### 67. Give all the locator strategies in Playwright

**Answer:** The complete set, TypeScript / Python side by side:

| Purpose | TypeScript | Python |
|---|---|---|
| By ARIA role + accessible name (recommended default) | `page.getByRole('button', { name: 'Submit' })` | `page.get_by_role("button", name="Submit")` |
| By visible text | `page.getByText('Welcome')` | `page.get_by_text("Welcome")` |
| By `<label>` association | `page.getByLabel('Email')` | `page.get_by_label("Email")` |
| By placeholder text | `page.getByPlaceholder('Search...')` | `page.get_by_placeholder("Search...")` |
| By `alt` attribute (images) | `page.getByAltText('Company logo')` | `page.get_by_alt_text("Company logo")` |
| By `title` attribute | `page.getByTitle('Close dialog')` | `page.get_by_title("Close dialog")` |
| By dedicated `data-testid` | `page.getByTestId('cart-count')` | `page.get_by_test_id("cart-count")` |
| Raw CSS selector (fallback) | `page.locator('.cart-item:nth-child(2)')` | `page.locator(".cart-item:nth-child(2)")` |
| Raw XPath (fallback) | `page.locator('xpath=//div[@id="cart"]')` | `page.locator('xpath=//div[@id="cart"]')` |
| Filter by nested text/element | `locator.filter({ hasText: 'In Stock' })` | `locator.filter(has_text="In Stock")` |
| Combine conditions | `locatorA.and(locatorB)` / `locatorA.or(locatorB)` | `locator_a.and_(locator_b)` / `locator_a.or_(locator_b)` |
| By position | `locator.first` / `locator.last` / `locator.nth(2)` | `locator.first` / `locator.last` / `locator.nth(2)` |
| Inside an iframe | `page.frameLocator('#frame').getByRole(...)` | `page.frame_locator("#frame").get_by_role(...)` |
| Chained/scoped locator | `page.getByTestId('form').getByRole('button')` | `page.get_by_test_id("form").get_by_role("button")` |
**Recommended priority order** (most to least stable, per Q4): `getByRole` → `getByLabel`/`getByText`/`getByPlaceholder` → `getByTestId` → raw CSS → raw XPath (last resort).

---

### 68. How to achieve mobile testing using Playwright

**Answer:** Playwright emulates mobile devices (viewport, user agent, touch, device pixel ratio) rather than driving a real native app (that's Appium's domain, Mobile Testing guide file 25) — covered at the config level in Q18; here's per-test device emulation plus touch gestures:
```typescript
// TypeScript
import { devices } from '@playwright/test';

test.use({ ...devices['iPhone 13'] });

test('mobile menu opens on tap', async ({ page }) => {
    await page.goto('/');
    await page.getByRole('button', { name: 'Menu' }).tap();   // touch tap, not click
    await expect(page.getByRole('navigation')).toBeVisible();
});
```
```python
# Python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    iphone_13 = p.devices["iPhone 13"]
    browser = p.webkit.launch()
    context = browser.new_context(**iphone_13)
    page = context.new_page()
    page.goto("https://example.com")
    page.get_by_role("button", name="Menu").tap()
    assert page.get_by_role("navigation").is_visible()
```
**Input:** load the homepage under an emulated iPhone 13 viewport/user-agent, tap the menu button.
**Expected Output:** the mobile navigation drawer becomes visible — validated as true mobile-web responsive behavior, not native-app behavior.

---

### 69. How to interact with the network console and print API details

**Answer:** Listen to Playwright's `request`/`response` events to log every network call a page makes (not just ones you deliberately mock/wait for) — the browser-automation equivalent of watching DevTools' Network tab programmatically:
```typescript
// TypeScript
page.on('request', (request) => {
    console.log(`>> ${request.method()} ${request.url()}`);
});
page.on('response', async (response) => {
    console.log(`<< ${response.status()} ${response.url()}`);
    if (response.url().includes('/api/')) {
        console.log('Body:', await response.text());
    }
});
await page.goto('/products');
```
```python
# Python
def log_request(request):
    print(f">> {request.method} {request.url}")

def log_response(response):
    print(f"<< {response.status} {response.url}")
    if "/api/" in response.url:
        print("Body:", response.text())

page.on("request", log_request)
page.on("response", log_response)
page.goto("/products")
```
**Input:** navigate to `/products`, a page that fires two API calls (`/api/products`, `/api/user`).
**Expected Output:** console prints each request's method+URL as it's sent, and each response's status+URL (plus body for `/api/` calls) as it arrives — useful for debugging exactly what a page is calling without opening DevTools manually.

---

### 70. How to log the console logs (browser console output)

**Answer:** Listen to the `console` event to capture `console.log`/`warn`/`error` calls made by the page's own JavaScript — useful for catching client-side errors a purely UI-level test would otherwise miss:
```typescript
// TypeScript
page.on('console', (msg) => {
    console.log(`[browser ${msg.type()}] ${msg.text()}`);
});

// Fail the test if the page logs any console error
page.on('console', (msg) => {
    if (msg.type() === 'error') throw new Error(`Console error: ${msg.text()}`);
});
```
```python
# Python
def log_console(msg):
    print(f"[browser {msg.type}] {msg.text}")

page.on("console", log_console)

# Collect and assert no errors occurred during the test
console_errors = []
page.on("console", lambda msg: console_errors.append(msg.text) if msg.type == "error" else None)
page.goto("/products")
assert console_errors == [], f"Unexpected console errors: {console_errors}"
```
**Input:** navigate to a page whose JS logs `console.error('Failed to load recommendations')` during a non-critical background call.
**Expected Output:** the error text is captured and printed/asserted on — surfacing a real client-side bug that a purely visual/DOM-based test wouldn't have caught at all.

---

### 71. How to validate button/element styling — font size, color, etc. — using Playwright

**Answer:** Use `evaluate()` to read the computed CSS style directly from the browser (the same value DevTools' "Computed" tab would show), or Playwright's built-in `toHaveCSS` assertion for the common case:
```typescript
// TypeScript
const button = page.getByRole('button', { name: 'Submit' });
await expect(button).toHaveCSS('font-size', '16px');
await expect(button).toHaveCSS('background-color', 'rgb(37, 99, 235)');

// For a style not covered by toHaveCSS, read it directly
const fontWeight = await button.evaluate((el) => getComputedStyle(el).fontWeight);
expect(fontWeight).toBe('600');
```
```python
# Python
button = page.get_by_role("button", name="Submit")
expect(button).to_have_css("font-size", "16px")
expect(button).to_have_css("background-color", "rgb(37, 99, 235)")

font_weight = button.evaluate("el => getComputedStyle(el).fontWeight")
assert font_weight == "600"
```
**Input:** a "Submit" button styled with `font-size: 16px; font-weight: 600; background-color: #2563eb`.
**Expected Output:** both assertions pass — `toHaveCSS`/`to_have_css` for the two style properties checked directly, and the `evaluate()`-read `fontWeight` matching `"600"` — a practical way to catch a design-system regression (Web Testing guide file 19 Q14's visual-regression discussion) at the CSS-property level rather than only via full-page pixel screenshots.

---

### 72. How to upload a file using Playwright (via `setInputFiles`)

**Answer:** For a standard `<input type="file">` element directly present in the DOM, set the file(s) programmatically — no OS file-picker dialog interaction needed (Q22 covers this; repeated here with Python added):
```typescript
// TypeScript
await page.getByLabel('Upload resume').setInputFiles('./fixtures/resume.pdf');
await page.getByLabel('Upload photos').setInputFiles(['./fixtures/photo1.jpg', './fixtures/photo2.jpg']); // multiple
await page.getByLabel('Upload resume').setInputFiles([]); // clear the selection
```
```python
# Python
page.get_by_label("Upload resume").set_input_files("./fixtures/resume.pdf")
page.get_by_label("Upload photos").set_input_files(["./fixtures/photo1.jpg", "./fixtures/photo2.jpg"])
page.get_by_label("Upload resume").set_input_files([])  # clear
```
**Input:** `./fixtures/resume.pdf` (a real test fixture file on disk).
**Expected Output:** the file input's `files` property is set to that file, and the page's own JS-driven upload logic (e.g. showing "resume.pdf selected") reacts exactly as it would for a real user-picked file, in either language.

---

### 73. How to upload a file through the browser's native file picker dialog (when there's no direct `<input type="file">` to target)

**Answer:** Some UIs trigger the OS file-picker dialog via a custom button/JS click rather than a directly-clickable `<input type="file">` — for this case, Playwright intercepts the dialog itself via the `filechooser` event rather than calling `setInputFiles` on an input element:
```typescript
// TypeScript
const [fileChooser] = await Promise.all([
    page.waitForEvent('filechooser'),
    page.getByRole('button', { name: 'Choose file' }).click(), // custom button opens the OS picker
]);
await fileChooser.setFiles('./fixtures/resume.pdf');
```
```python
# Python — expect_file_chooser context manager
with page.expect_file_chooser() as fc_info:
    page.get_by_role("button", name="Choose file").click()
file_chooser = fc_info.value
file_chooser.set_files("./fixtures/resume.pdf")
```
**Input:** click a custom "Choose file" button that programmatically opens the OS file picker (rather than being itself an `<input type="file">`).
**Expected Output:** Playwright intercepts the file-chooser event before the (un-automatable) native OS dialog would actually appear, and injects the specified file directly — the correct technique specifically when Q72's simpler `setInputFiles`-on-a-visible-input approach doesn't apply because there's no directly targetable file input in the DOM.