# Responsive evidence: breakpoints and panes

This file covers how a layout should change as the window gets wider: deciding by window size rather than device, the Material 3 breakpoints and Apple size classes, how many panes to show at each width, default pane sizes, keeping functionality stable across sizes, canonical layouts, adapting live to rotation and resizing, and using large windows well. Swapping bottom navigation for side navigation as width grows is EV-NAV-015. Sources are Apple's Human Interface Guidelines, Material Design 3, Android Developers and web.dev. Every claim is labelled `standard` because each rests on a platform guideline (Apple HIG, Material 3 or Android Developers); where web.dev practitioner guidance is cited alongside, it supports rather than carries the claim.

## EV-RESP-001: Base layout decisions on the window's available size, not on device type or orientation
**Strength:** standard
**Claim:** Choose a layout from the space the app or page actually has, not from the device model or whether it is held in portrait or landscape. Split-screen, resizable windows and foldables mean the same device can present very different widths. Apple, Material/Android and web.dev agree on this.
**Evidence:** Apple's Layout guidance says to "Determine layout based on size classes, not device type or orientation", because orientation and device type give no information about how much space is available. Material 3 says to design for breakpoints instead of specific devices because available window space "is dynamic and changes based on user behavior", and because devices fall into different breakpoints depending on orientation. Android Developers states that window size classes "are explicitly not determined by the size of the device screen" and can change while the app runs. web.dev advises against defining breakpoints by device class, product or operating system, and instead letting content decide where the layout changes.
**Sources:**
- Apple, "Human Interface Guidelines: Layout", Adaptability: Size classes — https://developer.apple.com/design/human-interface-guidelines/layout
- Material Design 3, "Breakpoints: Overview" — https://m3.material.io/foundations/layout/breakpoints/overview
- Android Developers, "Use window size classes" — https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes
- web.dev, "Responsive web design basics", How to choose breakpoints — https://web.dev/articles/responsive-web-design-basics
**Applies when:** any app or site that can run at more than one window size: iOS, iPadOS and macOS apps (Apple); Android apps and web (Material and Android Developers); websites (web.dev).

## EV-RESP-002: Material defines five numeric width breakpoints; Apple defines two size classes per axis
**Strength:** standard
**Claim:** On Android and the web, Material adapts layouts at five width breakpoints: compact (under 600dp), medium (600–839dp), expanded (840–1199dp), large (1200–1599dp) and extra-large (1600dp+). iOS and iPadOS instead give each axis one of two size classes, compact or regular, and Apple expects layouts to handle every combination. The two systems differ in granularity and Apple publishes no point widths for its classes on the Layout page, so do not map one onto the other.
**Evidence:** Material 3's breakpoint table lists the five widths above with typical devices (phone in portrait for compact, tablet in portrait for medium, phone or tablet in landscape for expanded, desktop for large and extra-large), and states these breakpoints "apply to Android and web". Android Developers gives the same widths and adds height classes (compact below 480dp, medium 480dp up to 900dp, expanded 900dp and above), noting that width is usually more relevant because of vertical scrolling; Material 3 likewise says it is rare for layouts to need to adjust to height. Apple's Layout page says the horizontal class decides whether an app is narrow or wide and the vertical class whether it is short or tall, that the system sets them from device type, window configuration and multitasking state, and advises "Consider all possible combinations of size classes."
**Sources:**
- Material Design 3, "Breakpoints: Overview" — https://m3.material.io/foundations/layout/breakpoints/overview
- Android Developers, "Use window size classes" — https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes
- Apple, "Human Interface Guidelines: Layout", Size classes — https://developer.apple.com/design/human-interface-guidelines/layout
**Applies when:** choosing the width thresholds at which a layout changes: Android and web per Material; iOS and iPadOS apps per Apple.

## EV-RESP-003: Show one pane at compact widths, up to two at expanded and large, and never more than three
**Strength:** standard
**Claim:** Match the number of side-by-side panes to the breakpoint: a single pane at compact widths, a single pane by default at medium widths, two panes at expanded and large widths, and two (or at most three) at extra-large widths. Every layout needs at least one flexible pane. Reserve two panes at medium widths for low-density content such as settings.
**Evidence:** Material 3's breakpoint guidance recommends a single pane for compact and medium, two panes for expanded and large, and considering three panes at extra-large. Its pane guidance says "Don't use more than three panes.", tabulates the recommended totals (compact 1; medium 1, or 2; expanded 2, or 1; large 2, or 1; extra-large 2, or 1 or 3) and states "All layouts need at least one flexible pane." It warns that two panes in a medium layout with high information density can reduce usability, while low-density content with clear actions suits two panes. A single pane remains appropriate at expanded and larger widths for dense content or media such as video. Material 3's own pages differ slightly on extra-large: the breakpoint overview marks 1 to 3 panes as recommended, the pane page recommends 2.
**Sources:**
- Material Design 3, "Breakpoints: Overview" — https://m3.material.io/foundations/layout/breakpoints/overview
- Material Design 3, "Scaffold: Panes" — https://m3.material.io/foundations/layout/scaffold/panes
- Material Design 3, "Breakpoints: Medium" — https://m3.material.io/foundations/layout/breakpoints/medium
**Applies when:** Android apps and web layouts following Material that present lists, details, feeds or supporting content side by side.

## EV-RESP-004: Size panes from Material's defaults: an even split, or a 360dp or 412dp fixed pane beside a flexible one
**Strength:** standard
**Claim:** In a two-pane split, give each pane 50% of the window by default rather than custom widths. In a fixed-and-flexible layout, make the fixed pane 360dp at expanded widths and 412dp at large and extra-large widths. In most resizable layouts, remember the width people choose.
**Evidence:** Material 3's medium-breakpoint page says each pane in a two-pane layout "should take up 50% of the window width" and to avoid custom widths. The expanded page sets the fixed pane to "a width of 360dp by default", and the large and extra-large page sets it to 412dp (noting side sheets have a default maximum width of 400dp). The pane page says a navigation rail or drawer only reduces one pane so the spacer stays visually centred, recommends 360dp and 412dp as snap widths when resizing with a drag handle, and describes persistent resizing that remembers a person's pane width, recommended "for most resizable layouts".
**Sources:**
- Material Design 3, "Breakpoints: Medium" — https://m3.material.io/foundations/layout/breakpoints/medium
- Material Design 3, "Breakpoints: Expanded" — https://m3.material.io/foundations/layout/breakpoints/expanded
- Material Design 3, "Breakpoints: Large & extra-large" — https://m3.material.io/foundations/layout/breakpoints/large-extra-large
- Material Design 3, "Scaffold: Panes" — https://m3.material.io/foundations/layout/scaffold/panes
**Applies when:** Android and web layouts following Material that show two panes at medium or wider breakpoints.

## EV-RESP-006: Keep the same functionality at every size; change only how much of it is visible
**Strength:** standard
**Claim:** Do not remove features or content because the window is narrower. Change how much is shown at once, and when you swap components between sizes, swap only components that do the same job.
**Evidence:** Apple's Layout page says "Keep functionality the same as size classes change" and not to change an app's functionality based on the space it occupies, while allowing the amount of visible functionality to change. Material 3 says swapped components must be functionally equivalent and the swap must serve a functional and ergonomic purpose, giving "Don't swap a button for a chip" and not swapping a button with a menu as examples. web.dev, as practitioner guidance, warns against hiding content just because it does not fit, because screen size does not predict what a user wants to see.
**Sources:**
- Apple, "Human Interface Guidelines: Layout", Size classes — https://developer.apple.com/design/human-interface-guidelines/layout
- Material Design 3, "Breakpoints: Overview", What should be swapped — https://m3.material.io/foundations/layout/breakpoints/overview
- web.dev, "Responsive web design basics", Avoid hiding content — https://web.dev/articles/responsive-web-design-basics
**Applies when:** any responsive or adaptive layout that hides, collapses or swaps elements between window sizes.
**Exception:** Material and Apple both allow revealing more of the same functionality on larger windows (for example an expanded navigation rail or exposing items otherwise held in an overflow menu).

## EV-RESP-007: Start from the canonical layout that matches the content: feed, list-detail or supporting pane
**Strength:** standard
**Claim:** Pick a starting layout from the relationship in the content: a feed for browsing many similar items, list-detail for parent-child pairs such as inbox and message, and supporting pane when secondary content only makes sense next to the primary content. Each has defined behaviour per breakpoint.
**Evidence:** Material 3 names three canonical layout examples, feed, list-detail and supporting pane, each with configurations for compact, medium and expanded breakpoints. A feed stacks cards vertically at compact width and adds columns at larger breakpoints. List-detail shows one view at a time at compact width and both panes at expanded widths and above. A supporting pane sits below the focus pane at compact and medium widths and beside it, as a fixed 360 dp pane, at expanded widths; the primary area takes "typically about two-thirds" of the window. Material's desktop guidance recommends starting from these canonical layouts when scaling a mobile app up. Apple's split-view guidance for list and detail, and the selected state in two-pane layouts, are EV-NAV-012.
**Sources:**
- Material Design 3, "Canonical layout examples: Overview" — https://m3.material.io/foundations/layout/canonical-examples/overview
- Material Design 3, "Canonical layout examples: Feed" — https://m3.material.io/foundations/layout/canonical-examples/feed
- Material Design 3, "Canonical layout examples: List-detail" — https://m3.material.io/foundations/layout/canonical-examples/list-detail
- Material Design 3, "Canonical layout examples: Supporting pane" — https://m3.material.io/foundations/layout/canonical-examples/supporting-pane
- Material Design 3, "Design for desktop: Layout" — https://m3.material.io/foundations/desktop/layout
**Applies when:** Android and web screens following Material that must work from phone to desktop widths.

## EV-RESP-008: Adapt live to rotation, folding and window resizing, and keep the person's place
**Strength:** standard
**Claim:** Treat window size as something that changes while the app or page is open, and preserve context when it does: the selected item, the view shown and in-progress work should survive a change from two panes to one or back.
**Evidence:** Material 3 lists the triggers a compact layout must handle dynamically, including unfolding, rotating, leaving split-screen, multi-window resizing and free-form window resizing. Android Developers states "The window size class can change throughout the lifetime of your app." Material's list-detail guidance says that going from two panes to one should normally show the selected item's detail, that a layout should return to the view it showed before, and that detail views should retain their scroll position when navigating to other items. Apple's Layout page says people expect the experience to stay familiar when they rotate, resize a window or add a display, and its Multitasking page says an app "always needs to be prepared to save and restore their context".
**Sources:**
- Material Design 3, "Breakpoints: Compact" — https://m3.material.io/foundations/layout/breakpoints/compact
- Material Design 3, "Canonical layout examples: List-detail" — https://m3.material.io/foundations/layout/canonical-examples/list-detail
- Android Developers, "Use window size classes" — https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes
- Apple, "Human Interface Guidelines: Layout", Adaptability — https://developer.apple.com/design/human-interface-guidelines/layout
- Apple, "Human Interface Guidelines: Multitasking" — https://developer.apple.com/design/human-interface-guidelines/multitasking
**Applies when:** apps and pages that can be rotated, resized, split-screened or opened on foldables: Android and web per Material; iOS, iPadOS and macOS apps per Apple.

## EV-RESP-009: On large windows, use the extra space for more content instead of stretching a phone layout
**Strength:** standard
**Claim:** At desktop and tablet widths, add columns or panes, or cap and centre a single column; do not simply widen everything. Keep buttons and text fields at their default widths rather than stretching them across the pane, and keep text measure readable (see EV-LAYOUT-007; Material and web.dev give different ranges).
**Evidence:** Material 3's desktop layout guidance says "If keeping a single pane on desktop, cap and center the content width to avoid looking like a stretched phone UI." Its desktop components page says full-width buttons and text fields "can feel imprecise on large screens" and should keep default widths. The breakpoint overview says extra space does not just mean making the same thing bigger, and to adjust margins and type so text stays "between 40–60 characters per line"; web.dev instead cites 70 to 80 characters per line and recommends limiting a panel's maximum width on large screens. Apple advises using large Mac displays to present more content in fewer nested levels, and using the large iPad display to elevate content while minimising modal interfaces.
**Sources:**
- Material Design 3, "Design for desktop: Layout" — https://m3.material.io/foundations/desktop/layout
- Material Design 3, "Design for desktop: Components" — https://m3.material.io/foundations/desktop/components
- Material Design 3, "Breakpoints: Overview" — https://m3.material.io/foundations/layout/breakpoints/overview
- web.dev, "Responsive web design basics", Optimize text for reading — https://web.dev/articles/responsive-web-design-basics
- Apple, "Human Interface Guidelines: Designing for macOS" — https://developer.apple.com/design/human-interface-guidelines/designing-for-macos
- Apple, "Human Interface Guidelines: Designing for iPadOS" — https://developer.apple.com/design/human-interface-guidelines/designing-for-ipados
**Applies when:** layouts shown at expanded, large or extra-large widths: Android desktop, tablet and web per Material; macOS and iPadOS apps per Apple; websites per web.dev.
