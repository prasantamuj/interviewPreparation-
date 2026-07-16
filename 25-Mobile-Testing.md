# 25. Mobile Testing — QA/SDET Interview Guide

*Part of the QA/SDET Interview Guide (ShapeMyInterview "Mobile" category). Covers native/hybrid/cross-platform testing, Appium, device farms, gestures, network condition simulation, and mobile-specific release concerns.*

**Difficulty tiers:** Easy → Medium → Hard → Expert.

---

## EASY

### 1. What's the difference between native, hybrid, and cross-platform mobile apps, and how does testing differ across them?

**Answer:**
- **Native** (Swift/Kotlin, platform SDKs directly) — best performance/platform-fidelity; testing is fully platform-specific (separate iOS and Android test suites, since the underlying code is entirely separate).
- **Hybrid** (a native shell wrapping a WebView-rendered UI, e.g. Cordova/Ionic) — testing spans both native shell behavior (permissions, native navigation) and web-layer behavior (much like web testing, but inside a WebView context) — tools need to switch context between "native" and "webview" automation modes.
- **Cross-platform** (React Native, Flutter — compiled/bridged to native components, not a WebView) — a single codebase targets both platforms, so much test logic can be shared, but platform-specific rendering/behavior differences still require testing on both OSes, not just one, since the shared codebase doesn't guarantee identical runtime behavior on both platforms.

---

### 2. What is Appium and how does it relate to Selenium?

**Answer:** Appium is an open-source mobile automation framework using the same WebDriver protocol as Selenium, extended for mobile-specific capabilities (app install, gestures, device orientation). It supports native, hybrid, and mobile web apps across iOS and Android from a single API surface (with platform-specific driver backends — XCUITest for iOS, UiAutomator2 for Android under the hood). Because it shares Selenium's WebDriver foundation, teams already skilled in Selenium-based web automation can transfer much of that knowledge (locator strategies, wait patterns, POM) directly to mobile automation.

---

### 3. What are Desired Capabilities in Appium?

**Answer:** A set of key-value configuration parameters passed when starting an Appium session, telling the server which device/app/platform to target and how:
```json
{
  "platformName": "Android",
  "platformVersion": "13",
  "deviceName": "Pixel_6_API_33",
  "app": "/path/to/app.apk",
  "automationName": "UiAutomator2"
}
```
(Newer Appium versions call these "capabilities" without the "Desired" prefix, per the W3C WebDriver spec Appium migrated to — worth knowing both terms since both appear in real codebases depending on Appium version.)

---

### 4. What locator strategies are available for mobile app elements?

**Answer:** Accessibility ID (cross-platform, maps to accessibility labels — generally preferred, doubles as an accessibility check per the Accessibility Testing guide), ID (resource-id on Android, matching native identifiers), class name, XPath (works but slow/brittle on mobile, similar caveats to web), iOS-specific (`-ios predicate string`, `-ios class chain`), Android-specific (`UiAutomator` selectors). Same general principle as web (Web Testing guide Q2) — prefer stable, purpose-built identifiers (accessibility ID / resource-id) over XPath, which is both slower and more brittle against UI changes on mobile too.

---

### 5. What is the difference between testing on an emulator/simulator vs a real device?

**Answer:** **Emulator (Android) / Simulator (iOS)** — software-simulated device running on a dev machine or CI runner; fast to spin up, cheap, good for early functional testing, but can't fully replicate real hardware behavior (actual sensor data, real network radio behavior, real battery/thermal throttling, and — notably for iOS — the Simulator uses x86/ARM host CPU translation and doesn't accurately represent real device performance). **Real device** — required for true performance testing, hardware-dependent features (camera, GPS, biometrics, push notifications on iOS specifically, which don't work fully in the Simulator), and final pre-release validation. Standard practice: use emulators/simulators for fast day-to-day functional test iteration, and real devices (locally owned or via a device farm) for performance, hardware-feature, and pre-release sign-off testing.

---

### 6. What are common mobile-specific test types beyond standard functional testing?

**Answer:** **Interruption testing** (incoming call/SMS/notification while app is in use), **orientation testing** (portrait/landscape transitions preserving state), **background/foreground transition testing** (app state after being backgrounded and resumed, including OS potentially killing it for memory), **installation/upgrade testing** (fresh install, upgrade from an older version preserving local data/migrations, uninstall cleanup), **permission handling** (camera/location/notifications granted, denied, and later revoked mid-session), **battery/network condition testing** (low battery mode behavior, offline/poor connectivity), and **push notification testing** (delivery, tap-to-open deep linking, foreground vs background handling differing).

---

### 7. What tools/services have you used for device coverage (real device testing at scale)?

**Answer:** Cloud device farms — BrowserStack App Live/Automate, Sauce Labs Real Device Cloud, AWS Device Farm, Firebase Test Lab — provide on-demand access to a large matrix of real physical devices/OS versions without owning/maintaining physical device labs. Used for cross-device compatibility testing (screen sizes, OS versions, manufacturer skins like Samsung's One UI which can behave subtly differently from stock Android) at a scale impractical to replicate with a physically owned device set.

---

## MEDIUM

### 8. How do you handle native gestures (swipe, pinch, long-press) in Appium?

**Answer:** Modern Appium (W3C Actions API) expresses gestures as low-level pointer input sequences:
```javascript
// Swipe up (WebdriverIO + Appium example)
await driver.performActions([{
    type: 'pointer', id: 'finger1', parameters: { pointerType: 'touch' },
    actions: [
        { type: 'pointerMove', duration: 0, x: 200, y: 800 },
        { type: 'pointerDown', button: 0 },
        { type: 'pointerMove', duration: 600, x: 200, y: 200 },
        { type: 'pointerUp', button: 0 }
    ]
}]);
```
For common gestures, most Appium client libraries (and plugins like `appium-gestures`) wrap this boilerplate into higher-level helper methods (`swipe()`, `pinch()`, `longPress()`), which is the practical day-to-day approach — but understanding the underlying Actions API matters for custom/compound gestures the helper libraries don't cover.

---

### 9. How do you test push notifications end-to-end in automated tests?

**Answer:**
- **Triggering** — send a test push via the backend/notification service's test/sandbox environment (FCM test tokens for Android, APNs sandbox for iOS) targeting a known test device/token, rather than depending on manually tapping a notification.
- **Foreground handling** — verify the app's in-app notification handling (banner, badge update) when a push arrives while the app is open, since iOS/Android by default don't show the system notification tray banner while the app is in the foreground — this is genuinely different code path than background delivery and needs its own test.
- **Background/tap-to-open with deep linking** — send while backgrounded, simulate a tap on the system notification (Appium can interact with the notification shade on Android; iOS is more restricted here and often requires XCUITest-level access or a real device with specific entitlements), and assert the app opens to the correct deep-linked screen, not just to the home/launch screen.
- **Permission-denied path** — verify the app degrades gracefully (no crash, appropriate in-app messaging) if notification permission was denied, rather than assuming permission is always granted in test.

---

### 10. How do you test an app's behavior under poor/variable network conditions?

**Answer:**
- **Network condition simulation** — most emulators/simulators and device farms support throttling profiles (3G, high latency, packet loss, offline) — test key flows (login, checkout, data sync) under each to verify graceful degradation (loading states, retry logic, meaningful error messages) rather than indefinite spinners or silent failures.
- **Airplane mode / connectivity loss mid-operation** — start an action requiring network (a form submit, a file upload) and toggle connectivity off mid-request; verify the app handles the failure with a retry option or clear error rather than crashing or silently losing the user's input.
- **Offline-first/sync behavior** — for apps supporting offline use with later sync, test conflict scenarios explicitly (the same record edited offline on the device and changed server-side in the meantime) and confirm the documented conflict-resolution behavior (last-write-wins, merge, user-prompted) actually happens as designed.
- **Reconnection recovery** — verify the app detects connectivity restoration and resumes/retries queued operations automatically where that's the intended UX, rather than requiring an explicit user action to notice the network is back.

---

### 11. How do you handle app permissions in automated tests (camera, location, notifications)?

**Answer:**
- **Pre-granting permissions programmatically** for tests not specifically about the permission flow itself — most automation frameworks/device farms support setting permissions at install time (via ADB commands on Android, or Appium capabilities/settings) so the majority of functional tests aren't interrupted by a native permission dialog they're not testing.
- **Dedicated permission-flow tests** — separately test the actual grant/deny dialog interaction itself (native OS dialogs, which Appium can interact with since they're part of the OS UI, though iOS system alerts sometimes need special handling via `mobile: alert` commands rather than standard element locators).
- **Mid-session revocation** — test the app's behavior if a permission is revoked while the app is running or backgrounded (e.g. user revokes location permission in OS settings, then returns to the app) — the app should detect this and prompt/degrade gracefully on the next attempted use of that permission, not crash.
- **First-run vs subsequent-run permission state** — test that a permission already granted in a previous session doesn't re-prompt unnecessarily, and that the app's stored "permission granted" assumption doesn't go stale if the OS-level permission was actually revoked outside the app.

---

## HARD

### 12. How do you design a mobile test automation strategy that balances emulator-based CI speed with the need for real-device confidence?

**Answer:**
- **Tiered execution mirroring the general test pyramid** — fast functional/smoke tests on emulators/simulators on every commit (cheap, fast, parallelizable, good enough for logic-level regressions); a curated, smaller real-device suite (via a cloud device farm) covering hardware-dependent and true performance-sensitive scenarios, run less frequently (nightly, pre-release) given the higher cost/time per real-device run.
- **Explicit device/OS matrix prioritization based on real usage analytics** — rather than attempting exhaustive device coverage (impractical given fragmentation, especially on Android), prioritize the device/OS version combinations that represent the largest share of actual production users, informed by real analytics data, not assumption.
- **Flakiness-aware retry policy specific to real-device runs** — cloud device farm runs have more inherent environmental variability (shared infrastructure, network variance) than local emulator runs; a considered, capped retry policy for real-device flakiness is more defensible here than for emulator-based tests, but should still be tracked as a distinct metric (per CI/CD guide Q11) rather than masking a real bug.
- **Parity checks between emulator and real-device results** — periodically run the same test suite on both and track divergence; a growing gap (tests reliably passing on emulator but failing on real devices) signals the emulator suite is providing false confidence and the real-device tier needs to expand, or specific tests need to move earlier in the pipeline.

---

### 13. How would you test a mobile app's behavior across an OS version upgrade (e.g. testing before a new iOS/Android major release ships to users)?

**Answer:**
- **Beta/developer preview testing** — install and run the existing app (unmodified) against the new OS's public developer beta well before general release, specifically hunting for behavior the app relies on that the new OS changes (permission model changes, deprecated API removal, new default privacy restrictions) — this is proactive, time-boxed testing against a moving beta target, distinct from normal regression testing against a stable OS.
- **API deprecation/removal impact analysis** — cross-reference the new OS's official changelog/deprecation notices against the app's actual API usage (static analysis or manual review) to flag at-risk code paths before they're discovered via a failing test, since some OS-level breaking changes only manifest in edge cases a standard functional suite might not exercise.
- **Upgrade-in-place testing** — install the app's current production version on a device running the old OS, upgrade the OS (not the app) to the new version, and verify the already-installed app continues functioning correctly — distinct from a fresh install on the new OS, since existing users experience the OS-upgrade-with-app-already-installed path, and locally stored data/permissions/keychain entries can behave differently across an OS upgrade than a fresh install.
- **Store review timeline awareness** — coordinate testing timelines against app store review lead times so a required compatibility fix for a new OS release can actually ship before or immediately at the OS's public release, rather than discovering an incompatibility only after the OS ships and review queues are backed up.

---

## EXPERT

### 14. Your mobile app has a crash rate spike reported in production analytics (e.g. Crashlytics) only on a specific manufacturer's devices (e.g. a Samsung model) and OS version, not reproducible on a standard emulator or Pixel device. Design a systematic investigation and testing strategy.

**Answer:**
- **Reproduce on the exact affected hardware first** — manufacturer skins (Samsung One UI, Xiaomi MIUI) can carry real behavioral differences from AOSP/stock Android (different default memory management/process killing aggressiveness, customized permission dialogs, pre-installed OEM security software interfering with certain APIs) that a Pixel device or generic emulator genuinely won't surface — rent/access the exact device model + OS version combination via a device farm (BrowserStack/AWS Device Farm support filtering by exact model) rather than assuming a "close enough" device will reproduce it.
- **Correlate crash analytics with device/OS metadata precisely** — pull the full stack trace plus device model, OS version, RAM, and any custom ROM/manufacturer software version from the crash reporting tool, looking for a pattern beyond just "Samsung" broadly (it might be specific to one RAM tier or one manufacturer OS version specifically, not the whole product line).
- **Manufacturer-specific known-issue research** — cross-reference the crash signature against known OEM-specific bug databases/community reports; some manufacturer-introduced bugs are well-documented (e.g. specific aggressive background-process-killing behavior on certain Android skins affecting apps that rely on background services) and have documented workarounds rather than requiring the team to debug from scratch.
- **Add manufacturer/OS-version segment to the real-device test matrix going forward** — once root-caused, this affected device/OS combination should graduate from "not previously covered" to a permanent line item in the real-device regression matrix (Q12), specifically because production incident correlation (mirroring the general "would our suite have caught this" principle from Web Testing Q25/API Testing Q35) is exactly how a device matrix should evolve over time rather than being fixed upfront.
- **Staged mitigation and monitoring** — if a fix requires a code change (rather than purely a test-coverage gap), ship it via a staged/canary rollout specifically monitoring the previously-affected device segment's crash rate in production before declaring the fix verified, since a fix that works on the rented test device doesn't guarantee it resolves the issue across every unit of that model in the wild (hardware revision variance within "the same model" is itself a known real-world complication).