# Feedback evidence: loading and progress

This file covers how an interface should behave while people wait: which response-time thresholds call for which kind of feedback, determinate versus indeterminate indicators, skeleton screens, where indicators go, how they are labelled for assistive technology, pull-to-refresh, and app launch. Sources are the Apple Human Interface Guidelines, Material Design 3, Nielsen Norman Group and web.dev. Ten claims are `standard` because Apple or Material state them as platform guidance (NN/g and web.dev add supporting detail); one is `research-backed` because the NN/g article reports a measured study. Where Apple, Material and NN/g give different numbers, each claim says so rather than picking one.

## EV-STATE-001: Match the feedback to the expected wait; the platforms draw the lines at different times
**Strength:** standard
**Claim:** Show no loading feedback for responses that feel instant, a lightweight indeterminate indicator for short waits, and a determinate indicator for long ones. Material puts the lines at 200ms and 5s; NN/g puts them at about 1 second and 10 seconds; Apple gives no number beyond "more than a moment or two". Pick one scheme and apply it consistently.
**Evidence:** Material's progress and loading indicator guidelines give a table: under 200ms no indicator, between 200ms and 5s a loading indicator, over 5s a progress indicator. Nielsen's response-time limits say 0.1 second feels instantaneous, 1.0 second keeps the flow of thought, and 10 seconds is the limit for holding attention; delays of more than 1 second should show that the computer is working, and anything slower than 10 seconds needs a percent-done indicator. A separate NN/g article reserves looped spinners for waits of 2–10 seconds and calls them distracting under 1 second, because users cannot keep up with what flashed on screen. Apple's Loading page says progress indicators are for loading that takes "more than a moment or two". The NN/g limits rest on the perceptual research the page cites (Miller 1968; Card et al. 1991), but the page reports no data of its own.
**Sources:**
- Material Design 3, "Progress indicators – Guidelines" — https://m3.material.io/components/progress-indicators/guidelines
- Material Design 3, "Loading indicator – Guidelines" — https://m3.material.io/components/loading-indicator/guidelines
- Jakob Nielsen, "Response Times: The 3 Important Limits", Nielsen Norman Group, 1993 (2014 update) — https://www.nngroup.com/articles/response-times-3-important-limits/
- Katie Sherwin, "Progress Indicators Make a Slow System Less Insufferable", Nielsen Norman Group, 2014 — https://www.nngroup.com/articles/progress-indicators/
- Apple, "Human Interface Guidelines: Loading" — https://developer.apple.com/design/human-interface-guidelines/loading
**Applies when:** any action or page load that can take longer than a fraction of a second, on web and native apps. The Material thresholds are Android and web guidance per Material; the NN/g thresholds are platform-neutral.
**Exception:** NN/g notes a percent-done indicator may be used below 10 seconds when the system processes a known set of records (for example "Updating address 3 of 50"), and advises lowering the cut-off when wait times vary widely.

## EV-STATE-002: Keep the wait indicator moving; a moving indicator makes people willing to wait longer
**Strength:** research-backed
**Claim:** During a wait, show an animated indicator rather than static "Loading..." text or nothing. If the process stalls, say so and explain what people can do, rather than leaving an indicator running that no longer reflects reality.
**Evidence:** NN/g reports a University of Nebraska-Lincoln study (Nah, 2004) in which participants waiting for a page saw either a looping progress bar or no indicator; those who saw the moving bar reported higher satisfaction and were "willing to wait on average 3 times longer". The article advises against static indicators because, if the system hangs, users cannot tell that they need to restart. Apple's progress indicator guidance says to keep indicators moving because people associate a stationary indicator with a stalled process or a frozen app, and if a process stalls, to give feedback that explains the problem and what people can do about it.
**Sources:**
- Katie Sherwin, "Progress Indicators Make a Slow System Less Insufferable", Nielsen Norman Group, 2014 — https://www.nngroup.com/articles/progress-indicators/
- Apple, "Human Interface Guidelines: Progress indicators" — https://developer.apple.com/design/human-interface-guidelines/progress-indicators
**Applies when:** any wait long enough to need an indicator (see EV-STATE-001), on web and native apps.
**Exception:** NN/g warns that an indefinitely spinning indicator becomes ambiguous on long waits; past about 10 seconds use a percent-done indicator (EV-STATE-003).

## EV-STATE-003: Prefer a determinate indicator when the duration is knowable, and switch to one as soon as it is
**Strength:** standard
**Claim:** Use a determinate (percent-done) indicator when you know how far along the task is; use an indeterminate one only when you do not. If an indeterminate process becomes measurable, switch to determinate, keeping the same indicator shape. Apple and Material agree.
**Evidence:** Apple says to use a determinate indicator when possible because it helps people decide whether to wait, come back later or abandon the task, and to switch a progress bar from indeterminate to determinate once the duration can be determined; it also says not to switch from the circular style to the bar style because the change can disrupt the interface. Material says a progress indicator should change from indeterminate to determinate as more information becomes available, and says not to transition a loading indicator (its short-wait shape-morphing indicator) into a determinate progress indicator. NN/g adds that percent-done indicators reduce uncertainty and give users control over whether to wait.
**Sources:**
- Apple, "Human Interface Guidelines: Progress indicators" — https://developer.apple.com/design/human-interface-guidelines/progress-indicators
- Material Design 3, "Progress indicators – Guidelines" — https://m3.material.io/components/progress-indicators/guidelines
- Material Design 3, "Loading indicator – Guidelines" — https://m3.material.io/components/loading-indicator/guidelines
- Katie Sherwin, "Progress Indicators Make a Slow System Less Insufferable", Nielsen Norman Group, 2014 — https://www.nngroup.com/articles/progress-indicators/
**Applies when:** uploads, downloads, conversions, installs, multi-step processing and any long-running task whose remaining work can be estimated.

## EV-STATE-004: Report progress honestly; do not race to 90 percent and then stall
**Strength:** standard
**Claim:** A determinate indicator must reflect real progress at a believable pace. Uneven progress that jumps ahead and then hangs near the end undermines trust. Where exact estimates are impossible, give an approximate time or a step count rather than false precision.
**Evidence:** Apple asks for progress to be reported as accurately as possible and suggests evening out the pace, warning: "Showing 90 percent completion in five seconds and the last 10 percent in 5 minutes can make people wonder if your app is still working and can even feel deceptive." Material says a determinate indicator "must accurately represent the progress of what it's measuring". NN/g says a fast start that hangs at the end negates the benefit of showing progress; it suggests starting slower and speeding up near the end, giving a rough estimate such as "About 3 minutes remaining", or showing the number of steps. Apple's advice to even out the pace and NN/g's advice to start slower and finish faster differ in emphasis, though both aim to avoid a stall at the end.
**Sources:**
- Apple, "Human Interface Guidelines: Progress indicators" — https://developer.apple.com/design/human-interface-guidelines/progress-indicators
- Material Design 3, "Progress indicators – Guidelines" — https://m3.material.io/components/progress-indicators/guidelines
- Katie Sherwin, "Progress Indicators Make a Slow System Less Insufferable", Nielsen Norman Group, 2014 — https://www.nngroup.com/articles/progress-indicators/
**Applies when:** any determinate progress bar or ring, including upload and processing flows.

## EV-STATE-005: On long operations, let people cancel and get on with something else
**Strength:** standard
**Claim:** For long-running work, provide a Cancel control (and Pause where cancelling would lose progress), and do not hold the whole interface hostage: let people keep using the rest of the product or leave while the work continues. Warn before a cancel throws work away.
**Evidence:** Apple says to include a Cancel button when people can interrupt a process without negative side effects, to add a Pause button where cancelling would lose work such as a partly downloaded file, and to show an alert offering to confirm or resume when cancelling loses progress. Apple's Loading page says to let people do other things in the app while content loads in the background. Material says that if the wait is very long, consider letting people navigate away while the process finishes. Nielsen's response-time article says operations slower than 10 seconds need "a clearly signposted way for the user to interrupt the operation" and that users will want to do other tasks during such delays. web.dev advises against loading modals that cover the screen and cannot be escaped on unstable networks.
**Sources:**
- Apple, "Human Interface Guidelines: Progress indicators" — https://developer.apple.com/design/human-interface-guidelines/progress-indicators
- Apple, "Human Interface Guidelines: Loading" — https://developer.apple.com/design/human-interface-guidelines/loading
- Material Design 3, "Progress indicators – Guidelines" — https://m3.material.io/components/progress-indicators/guidelines
- Jakob Nielsen, "Response Times: The 3 Important Limits", Nielsen Norman Group, 1993 (2014 update) — https://www.nngroup.com/articles/response-times-3-important-limits/
- Mustafa Kurtuldu and Thomas Steiner, "Offline UX design guidelines", web.dev, 2016 — https://web.dev/articles/offline-ux-design-guidelines
**Applies when:** operations likely to take more than about 10 seconds, such as uploads, exports, imports, syncs and large downloads.
**Exception:** Apple notes some processes cannot be interrupted without side effects; offer Cancel only when it is feasible, and explain the consequence when it is not harmless.

## EV-STATE-006: Use content-shaped skeletons for full-page loads, and keep the layout stable as content arrives
**Strength:** standard
**Claim:** When a whole page or screen is loading, show a placeholder that mirrors the final layout, then fade the real content in without shifting things around. Do not use skeletons for very fast loads, for non-page processes such as uploads, or as a bare frame with no content shapes.
**Evidence:** Apple's Loading guidance says to show something as soon as possible, such as placeholder text, graphics or animations, because people can read a blank screen as a problem. Material describes skeleton loaders as UI abstractions that hint where content will appear, reduce perceived latency and stabilise layouts; they pulse subtly and the content quickly fades in on top, and its transition guidance says to avoid content shifting or popping in as it loads. NN/g says skeleton screens are for full-page loads under 10 seconds, are unnecessary when a page loads in under 1 second, should not stand in for processes like uploads (use a progress bar), and should not be frame-only because a mostly blank screen looks broken. NN/g's guidance is practitioner advice without study data on the page.
**Sources:**
- Apple, "Human Interface Guidelines: Loading" — https://developer.apple.com/design/human-interface-guidelines/loading
- Material Design 3, "Transitions – Transition patterns" (Skeleton loaders) — https://m3.material.io/styles/motion/transitions/transition-patterns
- Material Design 3, "Transitions – Applying transitions" (Stable layouts) — https://m3.material.io/styles/motion/transitions/applying-transitions
- Samhita Tankala, "Skeleton Screens 101", Nielsen Norman Group, 2023 — https://www.nngroup.com/articles/skeleton-screens/
**Applies when:** initial page or screen loads and full-view refreshes on web and native apps.
**Exception:** Pulsing or shimmering skeletons are motion; NN/g notes such animation can distract or create accessibility problems for some users, so respect reduced-motion settings (EV-MOTION-008).

## EV-STATE-007: Use one indicator for a group, in a consistent place, with the same style for the same process everywhere
**Strength:** standard
**Claim:** When several items load together, show a single indicator for the group rather than one per item. Put indicators for a given kind of process in a consistent location and use the same variant for it throughout the product. Apple and Material agree.
**Evidence:** Material says that when multiple items are loading, use a single progress indicator for the group and do not add one to every activity; a single linear indicator at the top of a page shows the whole page is loading. It also says a process should use the same indicator variant throughout the product: if refreshing uses a circular indicator in one place, it should use circular everywhere. Apple says to display a progress indicator in a consistent location so people can reliably find the status of an operation.
**Sources:**
- Material Design 3, "Progress indicators – Guidelines" — https://m3.material.io/components/progress-indicators/guidelines
- Apple, "Human Interface Guidelines: Progress indicators" — https://developer.apple.com/design/human-interface-guidelines/progress-indicators
**Applies when:** pages, lists and dashboards where several pieces load at once, and any product with repeated loading or refresh actions.
**Exception:** Material allows separate indicators for elements that are activated independently.

## EV-STATE-008: Put the indicator where the result will appear: on the loading container, in the gap for new items, or in the button that started it
**Strength:** standard
**Claim:** Place loading feedback at the spot it describes. Attach a linear indicator to the edge of the container that is loading; centre a circular indicator on the element that is loading; when loading more items, place it in the empty space where they will appear without covering existing content; for an action, show it inside the button that triggered it.
**Evidence:** Material places a linear indicator along the edge of the loading container (top of the screen for the whole page, on a card for just that card), centres circular and loading indicators on the page or container that is loading, and says to place them in the empty space where new content will appear, not overlapping existing content. Material allows a circular indicator inside a button to show its action is in progress, but cautions against applying indicators to every button in a list. Apple's macOS guidance prefers a small spinner within a small area such as a text field or next to the control it relates to. NN/g says spinners suit a single module such as a card, while skeleton screens suit full-screen loads. Pressed states and in-button progress labels are EV-CTRL-008.
**Sources:**
- Material Design 3, "Progress indicators – Guidelines" — https://m3.material.io/components/progress-indicators/guidelines
- Material Design 3, "Loading indicator – Guidelines" — https://m3.material.io/components/loading-indicator/guidelines
- Apple, "Human Interface Guidelines: Progress indicators" — https://developer.apple.com/design/human-interface-guidelines/progress-indicators
- Samhita Tankala, "Skeleton Screens 101", Nielsen Norman Group, 2023 — https://www.nngroup.com/articles/skeleton-screens/
**Applies when:** placing any progress or loading indicator in a page, card, list or button.

## EV-STATE-009: Name what is loading, both on screen and for assistive technology
**Strength:** standard
**Claim:** Give every progress or loading indicator an accessible name that says which content or process it refers to, and use the progress bar role. Any visible description should add specific context; a bare "Loading" adds little.
**Evidence:** Material's accessibility guidance for both progress and loading indicators says the indicator needs an accessibility label, should use the progress bar role, and the label should name the process and the affected content, giving "Loading news article" and "Refreshing page" as examples. Apple says a description can provide context for the task but should be accurate and succinct: "Avoid vague terms like loading or authenticating because they seldom add value." NN/g suggests text explaining why the user is waiting, such as "Loading comments". Apple and Material agree that the content should be named; Apple's macOS guidance adds that a spinner which appears after the person starts a process usually needs no visible label.
**Sources:**
- Material Design 3, "Progress indicators – Accessibility" — https://m3.material.io/components/progress-indicators/accessibility
- Material Design 3, "Loading indicator – Accessibility" — https://m3.material.io/components/loading-indicator/accessibility
- Apple, "Human Interface Guidelines: Progress indicators" — https://developer.apple.com/design/human-interface-guidelines/progress-indicators
- Katie Sherwin, "Progress Indicators Make a Slow System Less Insufferable", Nielsen Norman Group, 2014 — https://www.nngroup.com/articles/progress-indicators/
- W3C, "Understanding SC 4.1.3: Status Messages", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
**Applies when:** every progress bar, spinner, loading indicator and skeleton region. On the web, progress updates also count as status messages under WCAG SC 4.1.3, so they must be exposed to assistive technology (live-region mechanics: EV-A11Y-016).

## EV-STATE-010: Refresh content automatically, and give pull-to-refresh a visible, non-gesture alternative
**Strength:** standard
**Claim:** Keep frequently changing content fresh without making people refresh by hand. Where pull-to-refresh is offered, keep its indicator visible until new content appears, and also provide a refresh control that works with a single tap or click.
**Evidence:** Apple says people expect automatic refreshes to happen periodically: "Don't make people responsible for initiating every update." It adds that a refresh control's title should be omitted unless it adds value, such as when the content was last updated. Material says the pull-to-refresh indicator must pass a threshold before refreshing, stays visible until the refresh completes and new content is visible, and should not scroll off-screen. Material's loading-indicator accessibility page says pull-to-refresh "can't be accessible by just swiping" and calls for an alternative way to refresh with a single pointer, such as a refresh button in a menu or app bar.
**Sources:**
- Apple, "Human Interface Guidelines: Progress indicators" (Refresh content controls) — https://developer.apple.com/design/human-interface-guidelines/progress-indicators
- Material Design 3, "Loading indicator – Guidelines" — https://m3.material.io/components/loading-indicator/guidelines
- Material Design 3, "Loading indicator – Accessibility" — https://m3.material.io/components/loading-indicator/accessibility
**Applies when:** feeds, inboxes, lists and other dynamic content that offers pull-to-refresh (iOS and iPadOS per Apple; Android, specifically Jetpack Compose, per Material). On the web, the single-pointer alternative for gestures is covered by EV-RESP-022.

## EV-STATE-011: Launch straight into usable content; a launch screen should mirror the first screen, not advertise
**Strength:** standard
**Claim:** Get people to the first usable screen as fast as possible. Where the platform needs a launch screen, make it nearly identical to the first screen, with no text or branding, and restore where the person left off when the app restarts.
**Evidence:** Apple's Launching page says to launch instantly because people sometimes don't want to wait more than a couple of seconds. It says a launch screen's sole function is to make the experience feel quick to launch; it should be nearly identical to the first screen to avoid an unpleasant flash, should avoid text because it won't be localised, and should not advertise or include logos unless they are a fixed part of the first screen. Apple also asks apps to restore the previous state on restart, down to scroll position.
**Sources:**
- Apple, "Human Interface Guidelines: Launching" — https://developer.apple.com/design/human-interface-guidelines/launching
**Applies when:** iOS, iPadOS and tvOS apps (launch screens); restoring state on restart applies to Apple platforms generally. Installed web apps can apply the same reasoning, but the source does not address the web.
**Exception:** Apple notes macOS, visionOS and watchOS do not require launch screens, and suggests any branded splash screen belongs at the start of onboarding rather than at launch.
