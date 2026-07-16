# 22. Accessibility Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Accessibility" category). Covers WCAG principles, ARIA, screen reader/keyboard testing, automated tooling (axe, Lighthouse), and manual audit technique.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What is accessibility testing and why does it matter?

**Answer:** Accessibility (a11y) testing verifies that an application can be used by people with disabilities — visual (blindness, low vision, color blindness), auditory, motor (limited fine motor control, no mouse use), and cognitive. It matters both ethically (equal access) and legally in many jurisdictions (ADA in the US, EN 301 549 in the EU, and similar standards elsewhere) — non-compliance carries real legal/financial risk, not just reputational, which is why it's frequently a required, not optional, part of a QA scope on public-facing products.

---

### 2. What is WCAG and what are its four core principles?

**Answer:** Web Content Accessibility Guidelines (W3C standard). Organized around **POUR**:
- **Perceivable** — information must be presentable in ways users can perceive (alt text for images, captions for video, sufficient color contrast).
- **Operable** — UI components must be operable (keyboard-accessible, no content that flashes in a way that triggers seizures, enough time to read/interact).
- **Understandable** — content and operation must be understandable (readable text, predictable navigation, input error identification/suggestions).
- **Robust** — content must work reliably across current and future assistive technologies (valid, semantic markup that screen readers can parse correctly).
WCAG defines three conformance levels: **A** (minimum), **AA** (the standard most organizations target/are legally required to meet), **AAA** (highest, rarely required in full).

---

### 3. What is the difference between WCAG Level A, AA, and AAA?

**Answer:** Levels are cumulative — AA includes all A criteria plus more, AAA includes all AA criteria plus more. **Level A** covers the most basic barriers (e.g. alt text present at all). **Level AA** is the de facto legal/industry standard (e.g. 4.5:1 minimum color contrast for normal text) — most compliance audits target AA. **Level AAA** includes stricter criteria (7:1 contrast, sign language for video) that are often impractical to achieve for all content types, so W3C itself doesn't recommend AAA as a general site-wide target — worth knowing this nuance, since claiming "we test to AAA" without qualification is often either inaccurate or means something narrower than "every AAA criterion, everywhere."

---

### 4. What is ARIA and when should you use it?

**Answer:** Accessible Rich Internet Applications — a set of HTML attributes (`role`, `aria-label`, `aria-hidden`, `aria-expanded`, etc.) that add accessibility semantics to elements, primarily for custom/dynamic widgets that native HTML doesn't already express (a custom dropdown built from `<div>`s, for instance). The first rule of ARIA use is: **prefer native semantic HTML first** (`<button>` over `<div role="button">`) — native elements come with built-in keyboard support and semantics for free; ARIA should fill gaps only where native HTML genuinely can't express the needed semantics, since incorrectly-applied ARIA can make an element *less* accessible than no ARIA at all (e.g. `role="button"` without also adding keyboard event handling and `tabindex` leaves a fake button that a screen reader announces as a button but a keyboard user still can't activate).

---

### 5. What tools have you used for accessibility testing?

**Answer:**
- **Automated scanners:** axe DevTools (browser extension + `axe-core` library for CI integration), Lighthouse (Chrome DevTools' built-in audit, includes an accessibility score), WAVE.
- **Screen readers (manual testing):** NVDA and JAWS (Windows), VoiceOver (macOS/iOS), TalkBack (Android).
- **Color contrast checkers:** WebAIM Contrast Checker, browser DevTools' built-in contrast ratio display.
- **Keyboard-only navigation** — no dedicated tool needed; unplug/ignore the mouse and navigate the whole flow with Tab/Shift+Tab/Enter/Space/Arrow keys.
A strong answer names both the automated layer *and* manual/assistive-tech testing, since automated tools alone (per Q9) only catch a fraction of real accessibility issues.

---

### 6. What is alt text and what makes it good vs bad?

**Answer:** The `alt` attribute on an `<img>` describes the image's content/purpose for screen reader users (and displays if the image fails to load). Good alt text is concise and conveys the image's *function/meaning* in context, not just a literal visual description — e.g. an image that's a submit button should have `alt="Submit order"`, not `alt="blue rectangular button icon"`. Purely decorative images (with no informational value) should have an empty `alt=""` (not omitted entirely) so screen readers skip them silently rather than announcing a meaningless filename.

---

### 7. What is color contrast ratio and what's the minimum required for WCAG AA?

**Answer:** Contrast ratio measures the luminance difference between foreground text and its background, expressed as a ratio (e.g. 4.5:1). WCAG AA requires:
- **4.5:1** for normal-size text.
- **3:1** for large text (18pt+/24px+, or 14pt/18.5px+ bold).
- **3:1** for UI components and graphical objects (e.g. input borders, icons conveying meaning).
Low contrast is one of the single most common real-world accessibility violations found in audits — it's cheap to test (automatable, exact numeric threshold) and cheap to fix, making it a high-value first check.

---

### 8. Why shouldn't color alone be used to convey information?

**Answer:** Users with color blindness (~8% of men) or who use a screen reader (no color perception at all) can't distinguish information conveyed by color alone — e.g. a form field highlighted only in red to indicate an error is invisible as an "error" signal to these users. WCAG requires a secondary indicator alongside color: an icon, text label ("Error: ..."), or pattern/texture, so the information doesn't depend on color perception at all.

---

## MEDIUM

### 9. Why can't automated accessibility scanners catch everything — what do they typically miss?

**Answer:** Automated tools (axe, Lighthouse) reliably catch **objectively verifiable** issues: missing alt text, insufficient contrast ratio, missing form labels, invalid ARIA attribute values, missing document language. Industry estimates commonly cite automated tools catching roughly 30-50% of WCAG success criteria — the rest require human judgment:
- **Alt text quality** — a scanner confirms `alt` exists, not that it's meaningful/accurate (`alt="image123.png"` passes automated checks but fails a human review).
- **Logical reading/focus order** — a scanner can't judge whether the *sequence* Tab order or screen-reader reading order makes semantic sense.
- **Keyboard trap detection in complex widgets** — a scanner might not catch that a custom modal traps focus inside forever with no way to Tab out or close via Escape.
- **Meaningful heading structure** — a scanner checks heading tags exist/nest correctly but not whether headings actually describe the content usefully for screen-reader users navigating by heading.
This is why a credible a11y testing answer always pairs automated scanning with manual keyboard and screen-reader testing, not automated tooling alone.

---

### 10. How do you perform keyboard-only navigation testing, and what specifically do you check?

**Answer:** Navigate the entire flow using only Tab, Shift+Tab, Enter, Space, and arrow keys (no mouse):
- **All interactive elements reachable** — every link, button, form field, custom widget must be reachable via Tab in a logical order matching visual/reading order.
- **Visible focus indicator** — the currently focused element must have a clear visual outline (never `outline: none` removed without a replacement focus style — a very common real-world bug from over-aggressive CSS resets).
- **No keyboard traps** — focus must be able to move both into and *out of* every widget/modal; a classic bug is a modal that traps focus correctly (good, for modals) but never releases it after closing.
- **Custom widgets follow expected key conventions** — a custom dropdown should open with Enter/Space and Arrow keys should move between options (per the ARIA Authoring Practices Guide patterns), not require a mouse click to functionally work at all.
- **Skip links** — a "Skip to main content" link as the first focusable element, letting keyboard/screen-reader users bypass repetitive navigation on every page load.

---

### 11. How do you test with a screen reader (e.g. NVDA or VoiceOver) and what should you listen for?

**Answer:**
- **Turn off the monitor (or close your eyes)** while testing, ideally — a common mistake is "testing with a screen reader" while still visually following along, which doesn't actually validate whether the experience makes sense audio-only.
- **Form fields announce their label, type, and state** — "Email, edit text, required" not just "edit text" with no label read at all (a classic bug: a visually-associated label via proximity/CSS but no programmatic `<label for>` / `aria-labelledby` link).
- **Buttons/links announce their purpose from the accessible name alone** — a screen reader user navigating by a list of all links/buttons on a page (a common screen-reader navigation pattern) needs each to make sense out of context; five links all announced as "Click here" fail this even if visually distinguished by surrounding text.
- **Dynamic content changes are announced** — e.g. a form validation error appearing after submit should be announced automatically (via `aria-live` regions), not require the user to manually re-navigate to discover it appeared.
- **Images/icons announce meaningfully or are correctly silenced** (Q6) — test that decorative icons aren't creating audio clutter ("image, image, image" between every menu item).

---

### 12. What is focus management and why does it matter for single-page applications specifically?

**Answer:** Focus management is deliberately controlling where keyboard focus goes after a UI change — critical in SPAs because client-side route changes don't trigger the browser's native "new page loaded" behavior that normally resets focus to the top/document. Without explicit handling: after a client-side navigation, focus silently stays wherever it was on the *previous* view (e.g. still on a "Next" button that's no longer visually present), disorienting keyboard/screen-reader users who have no visual cues to know where they are. Correct pattern: after a route change, programmatically move focus to the new view's main heading or content container, and announce the navigation via an `aria-live` region if there's no full page reload to naturally trigger a screen reader's re-orientation.

---

### 13. How do you test forms for accessibility beyond basic label presence?

**Answer:**
- **Programmatic label association** — `<label for="email">` matching the input's `id`, or `aria-labelledby`/`aria-label` — not just visually adjacent text with no code-level link.
- **Error identification and description** — `aria-invalid="true"` and `aria-describedby` pointing to the specific error message text, so a screen reader announces *what's* wrong, not just that something is.
- **Required field indication** — both visually (not color alone, per Q8) and programmatically (`required` attribute or `aria-required`).
- **Grouping related fields** — `<fieldset>`/`<legend>` for radio button groups or related field clusters, so a screen reader announces the group's purpose, not just each individual input in isolation.
- **Autocomplete attributes** (`autocomplete="email"`) — benefits users with cognitive/motor disabilities by enabling browser autofill, reducing the interaction burden.
- **Sufficient time / no unexpected auto-submit** — a form that times out and clears data without warning fails WCAG's "enough time" criterion for users who need longer to complete forms (motor or cognitive disabilities).

---

## HARD

### 14. How would you test a complex custom widget (e.g. a combobox with autocomplete, or a data grid) for accessibility?

**Answer:**
- **Reference the ARIA Authoring Practices Guide (APG) pattern first** — W3C publishes canonical expected keyboard/ARIA behavior for common complex widgets (combobox, grid, tree, tabs); test against that documented pattern rather than inventing bespoke expected behavior, since deviating from the established convention itself creates a usability problem for experienced assistive-tech users who expect the standard pattern.
- **Full keyboard interaction matrix** — for a combobox specifically: Arrow Down opens/moves through suggestions, Enter selects, Escape closes without selecting, Tab moves focus away and closes the list; each of these needs its own explicit test, not just "can I open it."
- **Correct ARIA roles/states reflecting live widget state** — `aria-expanded` toggling correctly as the list opens/closes, `aria-activedescendant` tracking which suggestion is currently highlighted (rather than moving actual DOM focus, which is the correct pattern for this widget type specifically) — test that these attribute values update in real time as state changes, not just that they exist in the initial markup.
- **Data grid specific concerns** — 2D arrow-key navigation between cells, row/column headers correctly associated so a screen reader announces "Row 3, Column: Status" when navigating, and virtualized/infinite-scroll grids (rendering only visible rows in the DOM) need explicit testing that this optimization doesn't break screen reader announcement of total row count/position, since virtualization is a common source of subtle a11y regressions invisible to sighted testers.
- **Test with more than one screen reader** where feasible — NVDA and JAWS (and VoiceOver on Mac) have real behavioral differences in how they handle some ARIA patterns; a widget validated only against one may still have gaps against another, which matters when your user base spans both.

---

### 15. How do you integrate accessibility testing into a CI/CD pipeline without it becoming either ignored (too noisy) or blocking too aggressively (too strict too early)?

**Answer:**
- **Automated scan (axe-core) as a required PR gate for new/changed components**, scoped to *new* violations rather than blocking on pre-existing legacy debt all at once — a common real rollout mistake is turning on strict a11y gating across an entire legacy codebase in one PR, generating hundreds of pre-existing failures that get the whole check disabled/ignored out of necessity.
- **Baseline + no-regression policy** — snapshot the current known violation count/list, then gate only on *not increasing* it, while a separate, tracked backlog effort pays down the existing debt on its own timeline.
- **Severity-tiered gating** — critical/serious axe violations (missing alt text, failing contrast, missing form labels) block the build; moderate/minor findings surface as warnings/tracked issues without blocking, avoiding an all-or-nothing gate that teams route around.
- **Manual/assistive-tech testing on a scheduled cadence, not per-PR** — since automated tools can't catch everything (Q9), pair the CI gate with a periodic (e.g. per-release or monthly) manual audit pass by someone trained in screen-reader/keyboard testing, rather than pretending the CI gate alone constitutes full accessibility coverage.
- **Visible reporting/trend tracking** — a dashboard showing violation trend over time (not just pass/fail per build) helps demonstrate progress and keeps accessibility work visible to stakeholders beyond the immediate PR review.

---

## EXPERT

### 16. Your company is targeting WCAG 2.2 AA compliance ahead of a legal compliance deadline, across a large legacy application with years of accumulated inaccessible patterns. Design the overall testing/remediation strategy.

**Answer:**
- **Baseline audit first, prioritized by severity and reach, not file-by-file order** — run a full automated scan across the app plus a manual audit of the top-trafficked/most business-critical flows (checkout, login, core workflow) to build a prioritized violation inventory; fixing the highest-traffic pages' critical issues first delivers the most real-world impact and the most legal-risk reduction per unit of engineering effort, rather than working alphabetically through every page.
- **Categorize violations by fix pattern, not just by page** — many violations across a legacy app trace back to a small number of shared root causes (a design system's button component missing focus styles, a form component missing label association) — fixing the *shared component* once remediates the issue across every page that uses it, which is far more efficient than fixing each occurrence individually.
- **Establish the CI gate (Q15) going forward** to stop the debt from growing further while remediation work is underway — otherwise new code keeps adding violations faster than the remediation team can fix old ones.
- **Legal/compliance-aware documentation trail** — for a deadline-driven compliance effort, maintain a documented audit trail (what was tested, when, against which WCAG version/level, what was found and fixed) since this is often required evidence in the compliance process itself, not just an engineering nice-to-have — ties directly to the CI/CD guide's audit-trail question for regulated environments.
- **Realistic scoping conversation with stakeholders** — be explicit that "100% WCAG AA compliance" for a large legacy app by a hard deadline is often not fully achievable, and the honest strategy is prioritized risk reduction (critical user journeys fully compliant, comprehensive violation inventory for the rest with a committed remediation roadmap) rather than promising blanket compliance that isn't realistically deliverable in the given time — this framing (triage under a real deadline, not idealized total coverage) is usually what distinguishes a senior-level answer from a junior one on this question.
- **User testing with actual assistive-tech users**, not just tester-simulated screen-reader/keyboard testing, for the highest-risk/highest-traffic flows before declaring them compliant — internal testers, however well-trained, don't fully replicate the lived expertise of a daily screen-reader user, and a compliance program that skips this step has a real gap between "passes our internal audit" and "actually works well for real users."