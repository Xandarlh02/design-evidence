# Navigation evidence: bars, rails, sidebars and tabs

This file covers the components that carry an app's primary navigation and how to choose between them: bottom tab bars and navigation bars, navigation rails, drawers and sidebars, in-page tabs and top app bars or toolbars. It addresses destination counts, separating navigation from actions, choosing a component by window width, hidden (hamburger) navigation, visibility on scroll, labels, stable destination sets, per-section state, side-navigation grouping and keeping top bars sparse. Sources are Apple's Human Interface Guidelines, Material Design 3, WCAG 2.2 and Nielsen Norman Group. Most claims are `standard` because they rest on the two platform guidelines; EV-NAV-016 is `research-backed` because its NN/g source reports a quantitative study with 179 participants. Where Apple and Material take different positions, the claim says so.

## EV-NAV-013: Use a bottom bar for a small set of top-level destinations; Material sets three to five
**Strength:** standard
**Claim:** On phones, put the app's top-level destinations in a bottom tab bar or navigation bar. Material sets the range at three to five destinations; Apple sets no fixed number but says fewer tabs are easier, overflow into a More tab should be avoided, and a customisable iPad tab bar should default to five or fewer. Use tabs for fewer than three, and another pattern for more than five.
**Evidence:** Material 3 says navigation bars "provide access to three to five destinations", should not be used "for fewer than three destinations. Instead, use tabs", and that with more than five items "the elements may collide and there likely won’t be enough space for translated text", recommending tabs or a modal expanded navigation rail instead. Apple says a tab bar lets people navigate between top-level sections, that "it’s generally easier to navigate among fewer tabs", to "Avoid overflow tabs" because the More tab "makes it harder for people to reach and notice content", and, for customisable iPad tab bars, to "aim for a default list of five or fewer". Apple suggests a sidebar, or a tab bar that adapts to one, for complex structures.
**Sources:**
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
- Apple, "Tab bars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/tab-bars
**Applies when:** iOS and iPadOS apps (Apple); Android and web apps at compact and medium widths (Material).

## EV-NAV-014: Use navigation bars for navigation only; put actions in a toolbar
**Strength:** standard
**Claim:** Keep the tab bar or navigation bar for moving between top-level sections, and place commands that act on the current view in a toolbar or app bar. Do not use a navigation item to trigger a one-off task.
**Evidence:** Apple says to "Use a tab bar to support navigation, not to provide actions", and that controls acting on the current view belong in a toolbar; its toolbar page adds that "a tab bar is specifically for navigating between areas of an app." Material 3 says navigation bars "shouldn’t be used for accessing single tasks, such as viewing one email", that toolbars provide "actions related to the current page", and that because both sit at the bottom of the window they "should not be shown at the same time": show the navigation bar on primary pages and toolbars on subsequent pages with actions.
**Sources:**
- Apple, "Tab bars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/tab-bars
- Apple, "Toolbars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/toolbars
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
- Material Design 3, "Toolbars – Guidelines" — https://m3.material.io/components/toolbars/guidelines
**Applies when:** iOS and iPadOS apps (Apple); Android and web apps using Material components.
**Exception:** Apple notes that in iPadOS a toolbar and a tab bar can share the same horizontal space at the top of the view.

## EV-NAV-015: Choose the navigation component by window width, and show only one at a time
**Strength:** standard
**Claim:** Use a bottom bar on narrow windows and move to side navigation (a rail or sidebar) as width grows, keeping the same destinations. Material ties the swap to breakpoints: a navigation bar at compact (and optionally medium), a navigation rail from medium upward, optionally expanded by default at the largest sizes; it says never to show a navigation bar and a rail together, and treats the navigation drawer as superseded by the expanded rail. Apple names no threshold: it says to consider a tab bar first and use a sidebar when there are more areas than fit or more space is available, ideally through a tab bar that converts to a sidebar.
**Evidence:** Material 3 says to "Only use navigation bars for compact and medium breakpoints", a rail for expanded and larger windows, and that a rail can transform into a bar on small screens, adding "Never use the navigation rail and navigation bar simultaneously" and that a navigation rail "should be the only visible navigation element". Its breakpoint overview gives the example of swapping a bottom navigation bar in a compact layout for a navigation rail in a medium layout, and its swappable-components table lists a navigation bar at compact and a collapsed rail at medium and expanded; its desktop guidance says to "switch to a navigation rail at medium breakpoints and above", considering an expanded rail by default at extra-large. At medium widths Material also allows a navigation bar with a two-pane layout so the panes can use the full width. Its drawer pages say the drawer "is no longer recommended" in the Expressive update, in favour of the expanded navigation rail, that teams should avoid "two navigation components on the same screen", and that on web below 320 CSS pixels a drawer should become a navigation bar. Apple says a sidebar "requires a large amount of vertical and horizontal space", to "Consider using a tab bar first", and that the adaptable tab-bar style converts to a sidebar to reach less frequently used content; its Layout page suggests taking advantage of larger spaces "to switch from a tab bar to a sidebar". Pane counts per breakpoint are EV-RESP-003.
**Sources:**
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
- Material Design 3, "Navigation rail – Guidelines" — https://m3.material.io/components/navigation-rail/guidelines
- Material Design 3, "Navigation drawer – Overview" — https://m3.material.io/components/navigation-drawer/overview
- Material Design 3, "Navigation drawer – Guidelines" — https://m3.material.io/components/navigation-drawer/guidelines
- Material Design 3, "Breakpoints: Overview" — https://m3.material.io/foundations/layout/breakpoints/overview
- Material Design 3, "Breakpoints: Medium" — https://m3.material.io/foundations/layout/breakpoints/medium
- Material Design 3, "Design for desktop: Components" — https://m3.material.io/foundations/desktop/components
- Apple, "Sidebars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sidebars
- Apple, "Tab bars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/tab-bars
- Apple, "Human Interface Guidelines: Layout", Size classes — https://developer.apple.com/design/human-interface-guidelines/layout
**Applies when:** apps and sites with three or more top-level destinations that run on both phones and larger windows: responsive web and Android layouts following Material breakpoints; iOS and iPadOS apps.
**Exception:** Apple allows a sidebar inside a tab for secondary navigation in deep hierarchies (visionOS), as long as sidebar selections do not change the open tab; Material allows tabs alongside a rail as an extra visible layer.

## EV-NAV-016: Hiding the main navigation behind a menu icon reduces discoverability, most of all on desktop
**Strength:** research-backed
**Claim:** On desktop, show the top-level navigation options visibly rather than behind a hamburger or "Menu" button. On phones, show up to four top-level links visibly; with more, hide only the remainder and support the menu with in-page links to important content.
**Evidence:** NN/g's quantitative study with 179 participants on 6 sites found hidden navigation less discoverable than visible or combination navigation on both desktop and mobile. On desktop, people used hidden menus in 27% of cases against 48% (visible) and 50% (combo); on mobile, 57% for hidden against 86% for combo. Content discoverability dropped by more than 20% with hidden navigation, perceived difficulty rose by 21% compared with visible navigation, and desktop users were at least 39% slower. NN/g recommends: "Do not use hidden navigation (such as hamburger icons) in desktop user interfaces", and on mobile to display 4 or fewer top-level links visibly. A separate NN/g article argues that putting desktop global categories in a drop-down hides what a site offers from people who enter on deep pages. Material 3 suggests hiding navigation behind a menu icon (a modal expanded rail) as one option when a product has more than five destinations.
**Sources:**
- Kara Pernice and Raluca Budiu, "Hamburger Menus and Hidden Navigation Hurt UX Metrics", Nielsen Norman Group, 2016 — https://www.nngroup.com/articles/hamburger-menus/
- Jen Cardello and Kathryn Whitenton, "Killing Off the Global Navigation: One Trend to Avoid", Nielsen Norman Group, 2014 — https://www.nngroup.com/articles/killing-global-navigation-one-trend-avoid/
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
**Applies when:** websites and web apps on desktop and mobile; the study tested live websites, not native apps.
**Exception:** NN/g notes that hiding desktop global navigation may be acceptable when the audience is mostly logged-in or frequent users, or relies almost entirely on search or related links; it recommends checking with analytics first.

## EV-NAV-017: Keep primary navigation on screen; Material allows hide-on-scroll, Apple stresses keeping the tab bar visible
**Strength:** standard
**Claim:** Keep the primary navigation visible as people move between sections, and never leave it permanently covered. Material allows a navigation bar to hide when scrolling down and return when scrolling up, but not while a screen reader is active, and says the collapsed rail should not be hidden. Apple says to keep the tab bar visible because hiding it makes people forget where they are, allowing it to cover only for modal views (and to minimise when it carries an accessory such as a mini player).
**Evidence:** Apple says to "Make sure the tab bar is visible when people navigate to different sections of your app. If you hide the tab bar, people can forget which area of the app they’re in", with a modal view as the exception; in iOS a tab bar with an attached accessory can minimise as people scroll. Apple also says to avoid hiding a sidebar by default so it stays discoverable. Material 3 says "Upon scroll, the navigation bar can appear or disappear" but "Don’t hide the navigation bar on scroll when a screen reader is active", that bars can be temporarily covered by dialogs, sheets or the keyboard but "should not be permanently obstructed on any screen", and that the collapsed rail "should not be hidden" while its destinations stay fixed during vertical scrolling.
**Sources:**
- Apple, "Tab bars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/tab-bars
- Apple, "Sidebars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sidebars
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
- Material Design 3, "Navigation rail – Guidelines" — https://m3.material.io/components/navigation-rail/guidelines
**Applies when:** iOS and iPadOS apps (Apple); Android and web apps using Material navigation bars and rails.

## EV-NAV-018: Give every destination a short, descriptive text label; do not truncate or shrink it
**Strength:** standard
**Claim:** Pair each navigation icon with a visible text label of one or two words that describes the destination. Do not drop labels, truncate them or reduce the type size to fit; make the bar grow to show full labels at larger text sizes. Where the visible word is ambiguous, give a more descriptive accessible name.
**Evidence:** Apple says to "Include tab labels to help with navigation" and to "Use single words whenever possible." Material 3 says "All navigation items require a label text. It should be 1-2 words" for navigation bars (one word for rails), shows "Don’t remove the labels from navigation items" and warns against wrapping, truncating or shrinking labels. Its accessibility guidance says the bar should grow vertically with larger text, to "ensure the full label is always visible on-screen at up to 2x text sizing", and that an ambiguous visible label such as Library can carry a fuller accessibility label such as Music library. WCAG 2.2 SC 2.4.6 Headings and Labels (Level AA) requires that "Headings and labels describe topic or purpose."
**Sources:**
- Apple, "Tab bars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/tab-bars
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
- Material Design 3, "Navigation bar – Accessibility" — https://m3.material.io/components/navigation-bar/accessibility
- Material Design 3, "Navigation rail – Guidelines" — https://m3.material.io/components/navigation-rail/guidelines
- W3C, "Understanding Success Criterion 2.4.6: Headings and Labels", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html
**Applies when:** bottom bars, rails, sidebars and tabs on iOS, Android and the web.
**Exception:** Material's drawer guidance allows truncating labels that exceed the container width, and allows text-only drawer items without icons.

## EV-NAV-019: Keep the set of destinations stable; do not hide or disable them when a section is empty
**Strength:** standard
**Claim:** Show the same navigation destinations in every state. If a section has nothing to show yet, keep its tab and explain on that screen why it is empty, rather than hiding or disabling the item.
**Evidence:** Apple says "Don’t disable or hide tab bar buttons, even when their content is unavailable", because buttons that come and go make an app "appear unstable and unpredictable", and that if a section is empty the app should "explain why its content is unavailable." Material 3's navigation bar overview states "Destinations don't change. They should be consistent across app screens." Unavailable items in menus, including Apple's menu bar, are EV-CTRL-021.
**Sources:**
- Apple, "Tab bars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/tab-bars
- Material Design 3, "Navigation bar – Overview" — https://m3.material.io/components/navigation-bar/overview
**Applies when:** tab bars, navigation bars and rails in iOS, Android and web apps, including signed-out or first-run states where a section has no content.

## EV-NAV-020: Preserve each section's state when people switch between top-level destinations
**Strength:** standard
**Claim:** When someone leaves a top-level section and comes back, return them to where they were (scroll position, open tab, in-line search) unless there is a clear reason to reset. Selecting the destination that is already active should scroll it back to the top.
**Evidence:** Apple says tab bars let people "quickly switch between sections of the view while preserving the current navigation state within each section." Material 3 lets a navigation bar either preserve or reset state, defining preserve as returning to "their scroll position, current tab, and in-line search status", and says an app with frequent switching between sections "should preserve each section’s state". It adds that "Re-selecting the currently active destination should reset the scroll position to the top of the page", and that swiping across the screen does not switch navigation-bar destinations.
**Sources:**
- Apple, "Tab bars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/tab-bars
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
**Applies when:** iOS and iPadOS apps with tab bars; Android and web apps with Material navigation bars or rails; single-page web apps with persistent top-level navigation.

## EV-NAV-021: Use tabs for related views within a page, not for app destinations or ordered steps
**Strength:** standard
**Claim:** Use tabs to switch between peer groups of related content at the same level of hierarchy within one page. Do not use them for sequential content, do not mix tabs that navigate away with tabs that change the panel, keep the number small, and place the tab list directly above its panel.
**Evidence:** Material 3 says "Tabs organize groups of related content that are at the same level of hierarchy", to "Use tabs to group related content, not sequential content", and to use "navigation for distinct pages and tabs for related content within a page"; for fixed tabs in compact windows it says "Avoid using more than four tabs at once", and warns against swipeable content inside tabbed areas. NN/g distinguishes in-page tabs from navigation tabs, says "Mixing in-page and navigation tabs within one tab control will disorient users", recommends few tabs because overflowed tabs become less discoverable, one row only, the tab list above the panel, and labels of 1-2 words. It advises against tabs when users need to compare content across them.
**Sources:**
- Material Design 3, "Tabs – Guidelines" — https://m3.material.io/components/tabs/guidelines
- Material Design 3, "Tabs – Accessibility" — https://m3.material.io/components/tabs/accessibility
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
- Evan Sunwall, "Tabs, Used Right", Nielsen Norman Group, 2024 — https://www.nngroup.com/articles/tabs-used-right/
**Applies when:** Android and web interfaces using in-page tabs; the NN/g guidance applies to tab controls on any platform.
**Exception:** Material allows scrollable tabs when a set cannot fit, offsetting the first tab by 52dp so it is clear more are available; it advises against tab sets that loop infinitely because they can trap screen-reader users.

## EV-NAV-022: Keep side navigation shallow and grouped under short labels
**Strength:** standard
**Claim:** In a sidebar, generally show no more than two levels of hierarchy (Apple; Material sets no limit for drawers), put frequently used destinations first, and group related destinations under short section labels or dividers between groups. Move deeper hierarchies into a split view with a content list.
**Evidence:** Apple says "In general, show no more than two levels of hierarchy in a sidebar", and for deeper data to consider a split view with a content list between the sidebar and the detail view; it recommends disclosure controls for long content, succinct group labels, letting people customise the sidebar, and not hiding it by default. Material 3 says to "Put the most frequent destinations at the top and group related destinations together", recommends drawers for "2 or more levels of navigation hierarchy", uses short subhead section labels, and says to use dividers between groups, not between individual destinations. It also says icons should be used for all destinations or none.
**Sources:**
- Apple, "Sidebars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sidebars
- Material Design 3, "Navigation drawer – Overview" — https://m3.material.io/components/navigation-drawer/overview
- Material Design 3, "Navigation drawer – Guidelines" — https://m3.material.io/components/navigation-drawer/guidelines
**Applies when:** iPadOS and macOS sidebars (Apple); Android and web side navigation following Material (drawers, or expanded rails that replace them).

## EV-NAV-023: Keep top bars sparse: title, navigation and one or two actions
**Strength:** standard
**Claim:** Limit the top bar to the view title, a leading navigation control and the one or two actions people need most, with a single emphasised primary action. Move other commands into a toolbar or a More menu only when necessary. Apple uses a More menu inside the toolbar; Material advises against an overflow menu in the app bar and moves extra actions to a toolbar.
**Evidence:** Apple says to "Choose items deliberately to avoid overcrowding", to aim for a maximum of three groups of controls, to specify only one primary action placed on the trailing side, and to "only add this menu if you really need it" for a More menu; on iOS it says to prioritise only the most important items. Material 3 says app bars "should only have one action, two if necessary", that with many actions they belong in a toolbar, to "Avoid placing an overflow menu in the app bar when possible", and not to use multiple filled or tonal buttons. Its search app bar allows up to two trailing icons with an avatar on mobile and up to four on larger screens.
**Sources:**
- Apple, "Toolbars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/toolbars
- Material Design 3, "App bars – Guidelines" — https://m3.material.io/components/app-bars/guidelines
**Applies when:** top navigation bars and toolbars in iOS, iPadOS and macOS apps (Apple), and top app bars in Android and web apps (Material).
