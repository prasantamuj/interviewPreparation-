# 19. Web (UI) Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Web" category). Covers browser automation (Selenium/Playwright), locator strategy, waits & synchronization, cross-browser testing, flaky test root causes, visual regression, and Page Object design.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What is the difference between Selenium and Playwright?

**Answer:**
| | Selenium | Playwright |
|---|---|---|
| Architecture | WebDriver protocol (HTTP commands to a browser driver) | Direct CDP/WebSocket connection to the browser |
| Auto-waiting | Manual/explicit waits mostly required | Built-in actionability auto-waits before every action |
| Speed | Slower (protocol overhead) | Faster |
| Browser support | Chrome, Firefox, Safari, Edge (via drivers) | Chromium, Firefox, WebKit (bundled browsers) |
| Multi-tab/frame handling | More manual | First-class API |
| Network interception | Limited/via proxy | Native (`page.route()`) |
| Language support | Very broad (Java, Python, C#, JS, Ruby...) | Fewer but strong (JS/TS, Python, Java, .NET) |

Playwright was built later specifically to solve pain points Selenium users hit (flaky waits, cross-browser driver management), which is why most greenfield projects since ~2021 default to it, while Selenium remains dominant in large legacy suites and enterprises with deep existing investment.

---

### 2. What locator strategies are available and which should you prefer?

**Answer:** ID, name, class name, CSS selector, XPath, link text, tag name — and in Playwright/Testing Library-style tools, role-based and text-based locators. Preference order, most to least stable:
1. **`data-testid` / dedicated test attributes** — immune to styling/text/structure changes.
2. **Accessible role + name** (`getByRole('button', {name: 'Submit'})`) — stable *and* doubles as an accessibility check.
3. **ID** — stable if IDs are stable in the app (not always true with generated IDs).
4. **CSS selector** — readable, but breaks on structural/styling refactors.
5. **XPath** — most powerful (can traverse up the DOM, text-based matching) but most brittle and slowest; use only when nothing else works (e.g. matching by visible text with no other hook).

---

### 3. What is an explicit wait vs an implicit wait?

**Answer:** **Implicit wait** is a global setting telling the driver to poll the DOM for up to N seconds *whenever* it looks for any element, before throwing `NoSuchElementException`. **Explicit wait** targets a specific condition for a specific element (`WebDriverWait().until(elementToBeClickable(...))`). Mixing the two is a well-known anti-pattern in Selenium — implicit and explicit waits can compound (each polling internally), causing unpredictable, inconsistently long waits; the accepted practice is to use explicit waits exclusively and leave implicit wait at its default (0).

---

### 4. What is a flaky test and name common causes in UI automation.

**Answer:** A flaky test passes and fails intermittently against unchanged code. Common causes:
- **Timing/synchronization** — asserting before an async UI update (API call, animation, re-render) completes.
- **Hardcoded sleeps** (`Thread.sleep`) — too short = flaky, too long = slow suite, and it's usually a symptom of the wrong fix for a synchronization problem.
- **Test order dependency / shared state** — a test relies on data or app state left by a previous test.
- **Environment instability** — shared test environments perturbed by other test runs or backend deploys.
- **Non-deterministic data** — matching on data that varies by run (dates, IDs, random ordering) without normalizing it in assertions.
- **Animations/transitions** — clicking an element mid-animation before it's stable/clickable.
- **Parallel execution race conditions** — tests colliding on shared resources (same test account, same DB row).

---

### 5. What is the Page Object Model (POM) and why use it?

**Answer:** POM encapsulates a page's locators and interactions behind a class, so tests call semantic methods (`loginPage.login(user, pass)`) instead of raw locator/action code. Benefits: a UI change only requires updating the page object, not every test that touches that page; tests read like business-readable steps; locators are defined once, reducing duplication and drift. It's the single most impactful maintainability pattern in UI automation, which is why it comes up in nearly every UI-testing interview.

---

### 6. What's the difference between `findElement` and `findElements` in Selenium?

**Answer:** `findElement` returns the first matching element or throws `NoSuchElementException` if none match. `findElements` returns a `List` of all matches (empty list, not an exception, if none match) — useful for existence checks (`.size() == 0`) without wrapping in a try/catch, and for iterating over multiple matching elements (e.g. all rows in a table).

---

### 7. How do you handle a dropdown/select element in Selenium?

**Answer:** Use the `Select` class rather than clicking options manually (native `<select>` elements render as OS-level widgets that Selenium can't click into reliably):
```java
Select dropdown = new Select(driver.findElement(By.id("country")));
dropdown.selectByVisibleText("India");
dropdown.selectByValue("IN");
dropdown.selectByIndex(2);
```
For custom (non-native, div-based) dropdowns built with JS frameworks, `Select` doesn't apply — you interact with them as regular clickable elements (click to open, click the option element), since there's no real `<select>` under the hood.

---

### 8. How do you handle browser alerts/popups?

**Answer:** Native JS `alert()`/`confirm()`/`prompt()` dialogs block the page and must be handled via the driver's `Alert` API, not by clicking coordinates:
```java
Alert alert = driver.switchTo().alert();
alert.accept();       // OK
alert.dismiss();      // Cancel
alert.sendKeys("text"); // for prompt()
String msg = alert.getText();
```
Note this is distinct from custom HTML/CSS modal "popups" (which are just DOM elements you interact with normally) — a common interview trick question is to clarify which kind is meant.

---

### 9. What is cross-browser testing and what's a practical strategy for it?

**Answer:** Verifying the app behaves/renders consistently across browsers (Chrome, Firefox, Safari/WebKit, Edge) and versions. Practical strategy:
- Run the **full functional suite on one primary browser** (usually Chrome, highest market share) on every commit.
- Run the **same suite on the full browser matrix on a schedule** (nightly) or before release, rather than on every commit, since multiplying suite runtime by browser count gets expensive fast.
- Use a **cloud grid** (BrowserStack, Sauce Labs, LambdaTest) or Playwright's bundled browser binaries to avoid maintaining physical devices/VMs for every browser/OS combo.
- Prioritize **real user browser/OS analytics** (from your actual traffic) to decide which combinations matter, rather than testing every theoretical combination.

---

### 10. What is the difference between `driver.close()` and `driver.quit()`?

**Answer:** `close()` closes the current browser tab/window only — if other tabs are open under the same driver session, the session stays alive. `quit()` closes all windows/tabs and ends the entire WebDriver session, releasing all associated resources. Forgetting `quit()` in teardown is a common cause of orphaned browser processes accumulating on CI agents.

---

## MEDIUM

### 11. How does Playwright's auto-waiting work, and when do you still need explicit waits?

**Answer:** Before every action (click, fill, check), Playwright automatically waits for the element to be **attached, visible, stable (not animating), enabled, and not obscured** — actionability checks — up to the configured timeout, before performing the action. This eliminates most explicit waits Selenium requires. You still need explicit handling for:
- Waiting on a **network response** to complete before asserting (`page.waitForResponse()`), since the element might be actionable before data has actually loaded into it.
- **Custom app-specific conditions** not tied to a single element (e.g. "wait until a global loading spinner overlay disappears").
- **Polling assertions** (`expect.poll()`) for conditions not backed by the DOM directly (e.g. a value in `localStorage`).

---

### 12. How do you handle iframes in Selenium/Playwright?

**Answer:** Elements inside an `<iframe>` aren't part of the main document's accessible DOM tree from the driver's perspective — you must switch context first.
```java
// Selenium
driver.switchTo().frame("frameNameOrId"); // or index, or WebElement
driver.findElement(By.id("innerButton")).click();
driver.switchTo().defaultContent(); // back to main page
```
```javascript
// Playwright — no explicit switch needed, target the frame directly
const frame = page.frameLocator('#my-iframe');
await frame.getByRole('button', { name: 'Submit' }).click();
```
Playwright's `frameLocator` is notably less error-prone than Selenium's stateful switch, since you don't have to remember to switch back and can accidentally leave the driver "stuck" in a frame context.

---

### 13. How do you test file uploads and downloads in browser automation?

**Answer:**
- **Upload:** for a native `<input type="file">`, `sendKeys(absolutePath)` in Selenium or `setInputFiles(path)` in Playwright sets the file directly without needing to interact with the OS file picker dialog (which automation tools can't reliably control anyway, since it's a native OS window outside the browser's DOM).
- **Download:** configure the browser to auto-download to a known directory without a save dialog (browser profile/preference), then assert the file exists at the expected path with expected content/size. Playwright has a first-class `page.waitForEvent('download')` API returning a `Download` object you can save and inspect directly, which is more reliable than filesystem polling.

---

### 14. What is visual regression testing and how do you keep it from being flaky?

**Answer:** Visual regression captures a screenshot (full page, viewport, or specific element) and diffs it pixel-by-pixel (or via perceptual diffing) against a baseline, flagging unintended visual changes. Tools: Percy, Applitools, Playwright's built-in `toHaveScreenshot()`, Chromatic (for component-level). Keeping it stable:
- **Mask or exclude dynamic content** (timestamps, ads, animations, random avatars) from the diff rather than trying to make them deterministic.
- **Disable animations/transitions** in the test environment (CSS override) so screenshots aren't taken mid-transition.
- **Fix viewport size and device pixel ratio** explicitly — don't rely on default/inherited window sizing.
- **Run on consistent OS/browser rendering** (usually via a container/cloud service) — font rendering differs subtly across OSes, so local-machine screenshots vs CI-generated baselines will mismatch even with identical code.
- **Threshold tuning** — allow a small pixel-diff tolerance rather than requiring byte-perfect match, to absorb anti-aliasing noise.

---

### 15. How do you test responsive design across breakpoints?

**Answer:**
- Automate viewport resizing (`page.setViewportSize()`/`driver.manage().window().setSize()`) across defined breakpoints (mobile ~375px, tablet ~768px, desktop ~1440px) and assert layout-dependent behavior (mobile nav hamburger appears below X px, grid columns collapse, elements aren't overlapping/cut off).
- Combine with **visual regression** per breakpoint for pixel-level layout catches that functional assertions miss.
- Test **touch-specific interactions** (tap, swipe, pinch-zoom) separately from mouse interactions when targeting actual mobile viewports/devices, since hover states don't exist on touch and click emulation isn't a perfect substitute for touch events.
- Real device/cloud testing (BrowserStack, Sauce Labs) for a final pass, since emulated viewports don't catch OS-level rendering quirks (real Safari on iOS vs desktop Safari's mobile emulation mode can differ).

---

### 16. How do you deal with a "stale element reference" exception in Selenium?

**Answer:** This happens when a previously located `WebElement` reference is no longer attached to the DOM — usually because the page re-rendered (React/Vue re-render, AJAX refresh, navigation) after you found the element but before you acted on it. Fixes:
- **Re-locate the element right before interacting with it** rather than holding onto a reference across steps/waits.
- Wrap re-location in an explicit wait condition (`ExpectedConditions.refreshed(elementToBeClickable(...))`), which retries locating + checking the condition together.
- Avoid storing `WebElement` objects across page-object method calls that might trigger a re-render in between; store locators (`By` objects) instead, and resolve them fresh each time.

---

### 17. What's the difference between `Actions` class usage and native click for interactions like hover, drag-and-drop, and right-click?

**Answer:** Selenium's `Actions` class builds low-level input event sequences (mouse move, button down/up, key press) needed for interactions that a simple `.click()` can't express:
```java
new Actions(driver)
    .moveToElement(menuItem)      // hover
    .pause(Duration.ofMillis(300))
    .click(subMenuItem)
    .perform();

new Actions(driver)
    .dragAndDrop(source, target)
    .perform();
```
Common pitfalls: drag-and-drop implemented via HTML5 drag events (not plain mouse events) often needs JS-level event dispatch instead of `Actions.dragAndDrop()`, since some frameworks' drag handling doesn't respond to synthesized native mouse events the same way. Playwright's `dragTo()` handles more of this transparently but still has known gaps with custom drag libraries, where falling back to manual `mouse.down()/move()/up()` sequences is sometimes required.

---

### 18. How do you run UI tests in parallel without them interfering with each other?

**Answer:**
- **Independent browser contexts/sessions per test** — Playwright's `BrowserContext` gives each test an isolated cookie/storage/cache sandbox from a single shared browser process, which is far cheaper than a whole new browser instance per test (Selenium Grid typically parallelizes at the full-driver-instance level instead).
- **No shared mutable test data** — each test creates its own user/account/records (see API Testing guide Q19) so parallel tests never race on the same row.
- **Stateless test order** — no test should depend on another having run first; enforce this by running the suite in randomized order in CI to surface hidden ordering dependencies early.
- **Sharding** — split the suite across multiple CI workers/machines (by file, by tag, or by historical duration for balanced shards) to parallelize at the infrastructure level in addition to in-process parallelism.

---

### 19. How do you assert that an element is NOT present without slowing down every test with a full wait timeout?

**Answer:** Asserting absence is inherently tricky — you can't wait for "not there" the same way you wait for "there," since the element might just not have appeared *yet*. Approaches:
- If the element is expected to have been present and then removed (post-action), wait for the *specific removal event* (a loading spinner disappearing) with a real wait condition (`waitForSelector(..., {state: 'detached'})` in Playwright) tied to an actual state transition, not a blind absence check from page load.
- If asserting something should never appear at all (e.g. no error banner after a valid form submit), use a **short, explicit timeout** deliberately shorter than the default (e.g. 1-2s) since you're not waiting for something to happen — you're bounding how long you'll tolerate checking before concluding it's truly absent, and a long timeout here just makes every passing "absence" test slow for no benefit.

---

## HARD

### 20. Your UI suite passes locally but is flaky only in CI. How do you debug this systematically?

**Answer:**
1. **Reproduce with CI-like constraints locally** — throttle CPU/network, run headless (not headful), run at the same parallelism level, since CI runners are typically slower/more resource-constrained than a dev machine, and headless rendering can differ subtly from headful.
2. **Capture artifacts on failure** — screenshots, video, trace files (Playwright's trace viewer is built exactly for this — records DOM snapshots, network, console per step), and full browser/console logs, so failures are diagnosable from CI output alone rather than requiring reproduction.
3. **Check for resource contention** — too many parallel workers for the CI machine's actual CPU/memory causes real timing differences (not just "CI is slower" but genuinely different event-loop scheduling), which changes race-condition-prone timing windows.
4. **Look for environment differences** — different base URL/data seed state, different browser version pinned in CI vs local, different timezone/locale (a classic source of date-related flakiness invisible locally).
5. **Isolate via repeated runs** — CI-side re-run the specific failing test N times in a loop to gauge actual failure rate and see if it's a genuine race vs a one-off infra blip, rather than treating a single failure as conclusive of anything.
6. **Fix the root cause, don't paper over with retries** — a retry-on-failure CI setting can hide a real, worsening flake rate; track flake rate as a metric over time, not just pass/fail per run.

---

### 21. How would you design a UI automation framework to survive frequent UI redesigns (e.g. a fast-moving product team constantly changing markup)?

**Answer:**
- **Push for `data-testid` attributes as a team convention/contract** between frontend devs and QA — the single highest-leverage mitigation, since it decouples test stability from visual/structural churn entirely. This requires organizational buy-in, not just a testing-side decision — worth naming explicitly as a cross-team practice you'd advocate for.
- **Strict POM boundaries** — no test file ever contains a raw locator; every locator lives in exactly one page object, so a redesign touches N page objects, not M×N test files.
- **Behavior-focused assertions over structure-focused ones** — assert "the cart shows 3 items" via a semantic API/state check or accessible text, not by counting `<div class="cart-row">` elements whose class name a redesign might rename.
5. **Component-level test isolation** — where feasible, pair broad E2E UI coverage with narrower component tests (e.g. Storybook + component testing) that redesigns are less likely to break wholesale, reserving expensive full E2E flows for the handful of true critical user journeys.
6. **Fast feedback on breakage** — run the suite against feature-branch preview deployments before merge (not just after), so a redesign's test breakage is caught and fixed by the same PR that caused it, while context is fresh, instead of surfacing as an unrelated-looking failure days later on main.

---

### 22. How do you test Shadow DOM elements (e.g. web components)?

**Answer:** Shadow DOM encapsulates a subtree so normal `querySelector`/CSS locators from the light DOM can't pierce into it. Handling:
- **Selenium 4+** has native shadow root support: `WebElement shadowHost = driver.findElement(By.cssSelector("my-component")); SearchContext shadowRoot = shadowHost.getShadowRoot(); shadowRoot.findElement(By.cssSelector(".inner"));`
- **Playwright** pierces open shadow roots transparently with standard locators (`page.locator('my-component >>> .inner')` or just chained locators, since Playwright's engine traverses open shadow DOM by default) — a notable ergonomic advantage over Selenium here.
- **Closed shadow roots** (`mode: 'closed'`) can't be accessed by *any* automation tool via the standard API, by design (the browser itself hides them) — the only workaround is JS injection tricks that patch `attachShadow` before the component initializes, which is fragile and usually a sign to raise the issue with the dev team rather than fight it in test code.

---

### 23. How would you build a strategy for testing a single-page application (SPA) where the URL doesn't always change on navigation?

**Answer:**
- **Wait on app-state signals, not URL/navigation events** — SPAs often update the DOM via client-side routing without a full navigation event Selenium/Playwright's default navigation waits would catch; assert on the resulting DOM/content change directly (e.g. wait for the new page's unique heading) rather than `waitForNavigation()`, which may not fire at all for client-side routes.
- **Handle history API interplay** — test browser back/forward button behavior explicitly, since SPAs can mismanage `pushState`/`popState` in ways that break the back button even though manual clicking through the UI seems fine.
- **Race conditions between route change and data fetch** — a route can render its shell before the API call backing it resolves; assert on final loaded content, and separately test the loading-state UI itself as its own behavior worth covering, not skip past it.
- **Memory leak awareness in long-running SPA sessions** — if a test suite simulates a long user session (many in-app navigations without full reload), watch for degrading performance/memory across the session, which is a category of bug that classic multi-page-app testing wouldn't surface at all.

---

## EXPERT

### 24. Design a UI test architecture for a product used across web, and embedded as a widget in third-party sites (an iframe-embeddable widget). What unique testing challenges does the embedded context introduce?

**Answer:**
- **Host-page interference** — the widget must be tested not just in isolation but embedded inside various third-party page contexts, since host-page CSS, JS globals, and event listeners can leak into or conflict with the widget (CSS specificity wars, global variable collisions, `postMessage` protocol correctness between host and widget).
- **Cross-origin constraints** — if the widget iframe is cross-origin from the host page (typical for real third-party embeds), automation must explicitly account for `frameLocator`-style access patterns (Q12) *and* test the postMessage-based communication contract between host and iframe as its own integration surface, independent from testing either side alone.
- **CSP (Content Security Policy) variance** — different host sites may apply different CSPs that could block the widget's own scripts/styles/fonts from loading; test against a representative matrix of restrictive CSP configurations, not just a permissive default.
- **Sizing/responsive behavior inside an unpredictable host layout** — unlike a full page you control, the iframe's container size is dictated by the host site's layout, which your test matrix can't fully enumerate; design tests around a set of representative host container sizes/aspect ratios rather than trying to cover every possible embed.
- **Versioning/rollback safety** — since the widget may be embedded on sites you don't control the deploy cadence of, a breaking change ships instantly to every embed simultaneously; a canary/feature-flag rollout strategy validated by automated smoke tests against production-representative host pages before full rollout is a critical safety net, not a nice-to-have.
- **Test environment realism** — maintain a small set of "reference host pages" mimicking real integration patterns (different CSS frameworks, different iframe-sizing strategies) as first-class, version-controlled test fixtures, since testing the widget only in a blank/ideal host page misses the majority of real-world breakage.

---

### 25. How do you decide the split between E2E UI tests, component tests, and unit tests for a large frontend codebase — and how do you defend that ratio to stakeholders who want "more E2E coverage" for confidence?

**Answer:** Apply the test pyramid, but the defense is about **cost/signal tradeoffs**, not dogma:
- **Unit tests** (pure functions, reducers, utility logic) — cheapest, fastest, most precise failure localization; should be the largest layer by count.
- **Component tests** (render a component in isolation with mocked props/API, assert behavior) — catch UI logic bugs (conditional rendering, event handling) without full-app/browser overhead; much faster and more stable than full E2E, and pinpoint the failing component directly.
- **E2E UI tests** — the only layer that catches real integration issues (routing, real API wiring, cross-component interaction, actual browser rendering) but are slowest, most flake-prone, and least specific in failure localization (a failure could be anywhere in the stack).
- **The stakeholder argument:** more E2E tests intuitively *feel* like more confidence, but past a certain point they buy diminishing coverage per dollar of CI time and maintenance burden, while flakiness from an overgrown E2E suite actively erodes trust in the whole suite (teams start ignoring "probably flaky" red builds, which is worse than having less coverage). The actual lever for confidence is: keep E2E scoped to true critical user journeys (login, checkout, core workflow — the paths where a bug is a business emergency), and get bug-catching breadth from the cheaper, faster, more stable layers underneath. Bring data if possible — flake rate, CI minutes consumed per layer, and defects actually caught per layer historically — rather than arguing the pyramid shape as pure theory.

---

### 26. A visual regression suite starts producing a wave of false positives after a routine OS/browser update on the CI runners. How do you diagnose and prevent recurrence?

**Answer:**
- **Diagnose:** confirm the diffs are uniform/systemic (font rendering/anti-aliasing shifts across nearly all screenshots) rather than localized to specific components, which points to a rendering-engine-level change (font hinting, subpixel rendering, color profile) rather than an actual app regression. Compare against a known-good screenshot pixel-diffed against the new one to characterize whether it's a global sub-pixel shift or a real layout break.
- **Immediate fix:** re-baseline against the new environment once confirmed as a false positive — but re-baselining blindly without human visual review of a sample risks rubber-stamping an actual regression that coincided with the OS update.
- **Prevent recurrence:**
  - **Pin the rendering environment** — run visual tests inside a fixed, version-locked container image (not "latest CI runner image") so OS/browser/font package updates only happen on a deliberate, reviewed schedule, not silently via CI infrastructure updates.
  - **Font-lock the test environment** — bundle/pin the exact fonts used in visual baselines rather than relying on system fonts that can change with an OS update.
  - **Add a controlled upgrade process** — treat "bump the visual-testing container image" as its own reviewed change with an expected full re-baseline step, rather than something that happens as a side effect of an unrelated CI infra update.
  - **Tiered sensitivity** — use a slightly higher pixel-diff tolerance for anti-aliasing-prone areas (text-heavy regions) while keeping tight tolerance for layout-critical regions (alignment, spacing), so future minor rendering shifts don't cause blanket suite-wide failures again.