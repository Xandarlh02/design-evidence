# Navigation evidence: structure and wayfinding

This file covers how an information architecture is shaped and how people find their way through it: hierarchy depth, multiple routes to content, consistent placement and naming of navigation, bypassing repeated blocks, showing the current location, page and view titles, breadcrumbs, back behaviour, local navigation, and list-detail structures across window sizes. Sources are the WCAG 2.2 Understanding documents, Apple's Human Interface Guidelines, Material Design 3, the W3C ARIA Authoring Practices Guide, the GOV.UK Design System, and Nielsen Norman Group articles. Claims resting on WCAG, Apple or Material are labelled `standard`; claims resting only on NN/g, GOV.UK or the ARIA Authoring Practices Guide are labelled `convention`, because those pages give practitioner guidance without reporting a controlled study.

## EV-NAV-001: Prefer a broad, shallow hierarchy with specific categories; add shortcuts when depth is unavoidable
**Strength:** convention
**Claim:** Organise content so that important pages are not buried under several intervening levels, and give each level specific, non-overlapping category labels. Where a deep structure cannot be avoided, add shortcuts (for example an A–Z list or most-viewed links) that jump straight to lower levels, and group long flat lists visually rather than pushing items further down.
**Evidence:** NN/g states that "Content is more discoverable when it's not buried under multiple intervening layers" and that, other things being equal, deep hierarchies are harder to use, because few categories per level tend to be generic and confusing. It also warns that very broad menus can overlap conceptually and overwhelm users, and recommends visual grouping for long lists. For deep sites it calls alternative navigation options "critical", and names breadcrumbs and sitemaps as orientation aids; it recommends card sorting and tree testing to settle the balance. The article reasons from site examples and does not report a controlled study.
**Sources:**
- Kathryn Whitenton, "Flat vs. Deep Website Hierarchies", Nielsen Norman Group, 2013 — https://www.nngroup.com/articles/flat-vs-deep-hierarchy/
**Applies when:** planning or reviewing the category structure of any site or app with more than a handful of pages.
**Exception:** NN/g notes that some domains have too many categories for one level, and that intermediate category pages can help when showing specific topics too early would confuse the audience.

## EV-NAV-002: Provide more than one way to reach each page, and do not let search replace browsing
**Strength:** standard
**Claim:** Within a set of pages, offer at least two routes to any page, such as navigation menus plus site search, a site map, a table of contents, or links between related pages. Keep browsable navigation even when search is good, because search alone asks people to know and recall the right terms.
**Evidence:** WCAG 2.2 SC 2.4.5 Multiple Ways (Level AA) requires that "More than one way is available to locate a web page within a set of web pages", except for pages that are the result of, or a step in, a process. The Understanding document notes that some users with visual or cognitive disabilities find search easier than a large navigation bar, while others prefer a site map or sequential browsing. NN/g gives five reasons sites cannot rely on search only: it needs knowledge of the search space, increases memory load, costs more interaction than browsing, often works poorly on individual sites, and users have weak search skills; navigation shows people what exists and teaches them the structure of the space.
**Sources:**
- W3C, "Understanding Success Criterion 2.4.5: Multiple Ways", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/multiple-ways.html
- Raluca Budiu, "Search Is Not Enough: Synergy Between Navigation and Search", Nielsen Norman Group, 2014 — https://www.nngroup.com/articles/search-not-enough/
**Applies when:** any multi-page website or web application claiming WCAG 2.2 AA conformance; the NN/g point applies to any product weighing search against navigation.
**Exception:** WCAG exempts pages reached only as the result of a process or task, such as a search-results page or a payment confirmation.

## EV-NAV-003: Keep repeated navigation in the same place and the same order on every screen
**Strength:** standard
**Claim:** Navigation that repeats across pages or screens must appear in the same relative order each time, and its destinations should keep fixed positions. Sub-navigation can expand within it, but the shared items must not be reordered unless the user chooses to change them.
**Evidence:** WCAG 2.2 SC 3.2.3 Consistent Navigation (Level AA) requires that repeated navigational mechanisms "occur in the same relative order each time they are repeated, unless a change is initiated by the user". The Understanding document explains that screen-magnifier users, users relying on spatial memory, and screen-reader users moving sequentially all depend on predictable placement, and gives a search field that is consistently the last item on every page as an example. Material 3 says navigation bar destinations "should be consistent across app screens" and have "fixed positions. Don’t scroll them or modify their positions", and says to "Always put the rail in the same place, even on different screens of an app."
**Sources:**
- W3C, "Understanding Success Criterion 3.2.3: Consistent Navigation", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/consistent-navigation.html
- Material Design 3, "Navigation bar – Overview" — https://m3.material.io/components/navigation-bar/overview
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
- Material Design 3, "Navigation rail – Overview" — https://m3.material.io/components/navigation-rail/overview
**Applies when:** any set of web pages with shared navigation (WCAG); Android and web products using Material navigation bars or rails.
**Exception:** WCAG allows the order to change when the user initiates it, for example through preferences or an adaptive user agent.

## EV-NAV-004: Identify components with the same function the same way everywhere
**Strength:** standard
**Claim:** Give recurring controls such as global navigation links, search, account controls and footer links the same label, icon and accessible name wherever they appear. A responsive design may show a text label on desktop and an icon on mobile, as long as both carry the same accessible name.
**Evidence:** WCAG 2.2 SC 3.2.4 Consistent Identification (Level AA) requires that "Components that have the same functionality within a set of web pages are identified consistently." The Understanding document names global navigation links, search controls, account controls and footer links as the components where this matters most. It lists as failures a search button labelled "Search" on some pages and "Find" on others, two identical-looking buttons with different accessible names, and the same save function shown with different icons. It treats a visible "Search" label on large viewports and a magnifying-glass icon named "Search" on small viewports as consistent.
**Sources:**
- W3C, "Understanding Success Criterion 3.2.4: Consistent Identification", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/consistent-identification.html
**Applies when:** any set of web pages with repeated components; useful as a review check for any app with shared navigation chrome.
**Exception:** Labels may change to reflect context while still being recognisably the same function, such as a pagination link shown as "Page 4" on one page and "Previous page" on the next; components with different functions are out of scope.

## EV-NAV-005: Let keyboard and screen-reader users skip repeated navigation
**Strength:** standard
**Claim:** Provide a mechanism, such as a "Skip to main content" link or proper landmarks and headings, to bypass blocks repeated across pages, including the global navigation, header content and long filter lists. Place breadcrumbs and back links before the main content so the same skip link passes them too.
**Evidence:** WCAG 2.2 SC 2.4.1 Bypass Blocks (Level A) requires that "A mechanism is available to bypass blocks of content that are repeated on multiple web pages." The Understanding document's example describes a news page where, without a skip link, a keyboard user tabs through approximately 40 links and a screen-reader user hears 200 words before the main story; a second example puts a skip link above a long list of e-commerce filters. The GOV.UK Design System tells teams to place back links and breadcrumbs "at the top of a page, before the <main> element" so that the skip link skips all navigation links.
**Sources:**
- W3C, "Understanding Success Criterion 2.4.1: Bypass Blocks", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/bypass-blocks.html
- GOV.UK Design System, "Back link" — https://design-system.service.gov.uk/components/back-link/
- GOV.UK Design System, "Breadcrumbs" — https://design-system.service.gov.uk/components/breadcrumbs/
**Applies when:** any website or web application with navigation or other blocks repeated across pages; see EV-SEO-004 for landmark markup.
**Exception:** WCAG does not require mechanisms that duplicate user-agent features; for example, navigation placed at the bottom of a page may not need a skip link because browsers can jump to the top.

## EV-NAV-006: Show where the user is in the navigation, with more than one visual cue
**Strength:** standard
**Claim:** Mark the current destination in persistent navigation, and the current selection in each pane of a split view, so people can tell where they are. Mark exactly one destination as active, and combine cues (for example a filled icon, an indicator shape and a colour or weight change) rather than relying on a subtle single change.
**Evidence:** WCAG 2.2 SC 2.4.8 Location (Level AAA) requires that "Information about the user's location within a set of web pages is available", citing breadcrumbs and site maps as examples. Material 3 says to use the active indicator "only for the active destination" with a filled icon, says not to use the indicator for more than one destination at a time, and requires active and inactive icons to have "a minimum 3:1 contrast ratio with the container". Apple's split-view guidance says to "persistently highlight the current selection in each pane that leads to the detail view" so people stay oriented. NN/g's tab guidance recommends "at least two selection indicators", especially when there are only two tabs.
**Sources:**
- W3C, "Understanding Success Criterion 2.4.8: Location", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/location.html
- Material Design 3, "Navigation bar – Guidelines" — https://m3.material.io/components/navigation-bar/guidelines
- Material Design 3, "Navigation bar – Accessibility" — https://m3.material.io/components/navigation-bar/accessibility
- Apple, "Split views", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/split-views
- Evan Sunwall, "Tabs, Used Right", Nielsen Norman Group, 2024 — https://www.nngroup.com/articles/tabs-used-right/
**Applies when:** any persistent navigation (bars, rails, sidebars, tabs) and multi-pane layouts; see EV-A11Y-004 on not using colour alone.
**Exception:** NN/g notes that when a page sits under no navigation item (for example one reached from the footer), no tab may be selected.

## EV-NAV-007: Title every page and view by its content; Apple and Material differ on using the product name
**Strength:** standard
**Claim:** Give each page a title that describes its topic or purpose, and update it when a single-page app changes view. In app bars, keep the title short and specific to the current view. Apple says not to use the app name as a window title; Material allows an app bar headline to describe the product itself.
**Evidence:** WCAG 2.2 SC 2.4.2 Page Titled (Level A) requires that "Web pages have titles that describe topic or purpose", and the Understanding document says single-page applications should change the title dynamically to reflect the current view; it accepts the name of a web application as a sufficient title. Apple's toolbar guidance says a title "helps people confirm their location", to keep it "under 15 characters long", and "Don’t title windows with your app name." Material 3 says the app bar headline can describe "The current page", "The current section" or "The product", and says not to truncate it. Search-result titles are covered separately in EV-SEO-001.
**Sources:**
- W3C, "Understanding Success Criterion 2.4.2: Page Titled", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/page-titled.html
- Apple, "Toolbars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/toolbars
- Material Design 3, "App bars – Guidelines" — https://m3.material.io/components/app-bars/guidelines
**Applies when:** document titles on every web page (WCAG); visible view titles in iOS, iPadOS and macOS apps (Apple) and in Android and web apps using Material app bars.

## EV-NAV-008: Breadcrumbs show the hierarchy, not the session history, and only on hierarchical sites
**Strength:** convention
**Claim:** Use a breadcrumb trail on sites with more than two levels to show the current page's ancestors, starting with the home page and linking each ancestor. Do not use it as session history, as a substitute for global or local navigation, or on flat or linear sites. On phones keep it to one line by showing fewer levels. NN/g and GOV.UK disagree on whether to include the current page as an unlinked final item.
**Evidence:** NN/g says breadcrumbs "augment but do not replace" main navigation, must show "the hierarchical structure of the site" rather than visited pages, should show one canonical path on polyhierarchical sites, and should start with a link to the home page; it calls them unnecessary for flat sites "with only 1 or 2 levels of categories" or linear sites. On mobile it advises against trails that wrap or are cramped and suggests showing only the last level(s). It recommends including the current page as the last, unlinked item. The GOV.UK Design System says not to use breadcrumbs on flat sites or "to show progress through a linear journey", says trails should "end with the parent section of the current page", and offers a mobile option that shows only the first and last items; its change log records that it removed guidance to include the current page's name.
**Sources:**
- Page Laubheimer, "Breadcrumbs: 11 Design Guidelines for Desktop and Mobile", Nielsen Norman Group, 2018 (last reviewed 2026) — https://www.nngroup.com/articles/breadcrumbs/
- GOV.UK Design System, "Breadcrumbs" — https://design-system.service.gov.uk/components/breadcrumbs/
- GOV.UK Design System, "Back link" — https://design-system.service.gov.uk/components/back-link/
**Applies when:** websites and web apps with three or more levels of hierarchy, especially where people arrive on deep pages from search engines or external links.
**Exception:** GOV.UK's Back link page says never to use a back link together with breadcrumbs, and its Breadcrumbs page says to consider whether a page with a sidebar needs breadcrumbs at all.

## EV-NAV-009: Mark up breadcrumbs as a labelled navigation landmark
**Strength:** convention
**Claim:** Put the breadcrumb trail inside a navigation landmark with an accessible label such as "Breadcrumb", use an ordered list of links, and mark a linked current-page item with aria-current="page".
**Evidence:** The W3C ARIA Authoring Practices Guide breadcrumb pattern specifies that the trail "is contained within a navigation landmark region", that the landmark is labelled with aria-label or aria-labelledby, and that "The link to the current page has aria-current set to page", which is optional when the current page is not a link. The GOV.UK Design System's breadcrumb markup uses a nav element with aria-label="Breadcrumb" around an ordered list, a change it made in 2024 "to better describe the component to assistive technologies". The Authoring Practices Guide is non-normative guidance, so this claim is labelled convention.
**Sources:**
- W3C WAI, "Breadcrumb Pattern", ARIA Authoring Practices Guide — https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/
- GOV.UK Design System, "Breadcrumbs" — https://design-system.service.gov.uk/components/breadcrumbs/
**Applies when:** any web page that shows a breadcrumb trail; see EV-SEO-004 for semantic landmarks in general.

## EV-NAV-010: Use the standard Back control and return people to the screen as they left it
**Strength:** standard
**Claim:** Put Back at the leading edge of the top bar using the platform's standard back affordance, and make it return to the previous screen in the state the user last saw, including scroll position. In list-detail layouts show Back only when the list and detail are on separate screens.
**Evidence:** Apple says to "Use the standard Back and Close buttons", that people know the standard Back button "lets them retrace their steps through a hierarchy", to prefer the standard symbols, and not to use a text label that says Back or Close. Material 3 says the app bar's leading button is typically a menu icon or "A back arrow, which returns to the previous screen"; its list-detail layout shows the back button "in detail view only for single-pane layouts" and says detail views should retain their scroll position. The GOV.UK Design System, for multi-page web transactions, says to "Make sure the link takes users to the previous page they were on, in the state they last saw it", noting that some sites break the browser back button; unlike Apple, it uses the visible text "Back", or "Go back to [page]" in complex journeys.
**Sources:**
- Apple, "Toolbars", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/toolbars
- Material Design 3, "App bars – Guidelines" — https://m3.material.io/components/app-bars/guidelines
- Material Design 3, "Canonical layout examples – List-detail" — https://m3.material.io/foundations/layout/canonical-examples/list-detail
- GOV.UK Design System, "Back link" — https://design-system.service.gov.uk/components/back-link/
**Applies when:** iOS, iPadOS and macOS apps (Apple); Android and web apps using Material app bars; multi-page web transactions (GOV.UK).
**Exception:** In two-pane layouts Material uses a selected state in the list instead of a back button.

## EV-NAV-011: Add local navigation where people browse within a section, and keep it less prominent than global navigation
**Strength:** convention
**Claim:** For sections that people explore page by page, or that they often enter from deep links, show local navigation listing the current page's siblings (and children where useful). Keep it visible but visually subordinate to the global navigation, and switch to breadcrumbs when the hierarchy gets too deep for it.
**Evidence:** NN/g defines local navigation as navigation "contextual to the user’s current location", showing sibling and child pages, and says it works as a "You are here" indicator, a wayfinding aid and a shortcut to deep content. It finds it most useful for exploratory browsing and for users who start on interior pages, and less useful for small sites. It says local navigation "should not be more salient than the global navigation", reporting a test where users missed an under-emphasised global navigation entirely. It notes that horizontal local navigation realistically supports only 2–3 tiers before intruding on content, and suggests breadcrumbs for deeper pages.
**Sources:**
- Page Laubheimer, "Local Navigation Is a Valuable Orientation and Wayfinding Aid", Nielsen Norman Group, 2021 — https://www.nngroup.com/articles/local-navigation/
**Applies when:** desktop websites with sections of several related pages; the article covers desktop, with mobile sub-navigation treated elsewhere.
**Exception:** Sites with few pages are unlikely to benefit, and very deep sites may do better with lighter aids such as contextual related links.

## EV-NAV-012: Show list and detail side by side only in wide (regular) windows, and mark the selected item in the list
**Strength:** standard
**Claim:** For parent-child content (inbox and message, catalogue and item), show list and detail in two panes only on wide windows, with the selected item highlighted in the list, and one pane at a time on narrow windows, where Back returns from detail to list. Make it easy to move between the panes at every width. Pane counts per breakpoint are EV-RESP-003, and keeping the selection, view and scroll position when the window resizes is EV-RESP-008.
**Evidence:** Material 3's list-detail layout uses 1 pane for compact windows (0-599 dp), 1 (recommended) or 2 panes for medium (600-839 dp), and 2 panes from expanded (840+ dp) upwards. It shows a selected state in the list only in two-pane layouts and shows the back button in the detail view only for single-pane layouts (EV-NAV-010); its resize rules (return to the previously shown view, "Consistency is key") are recorded in EV-RESP-008, and it says detail views keep their scroll position when navigating to other items. Apple says to "Prefer using a split view in a regular — not a compact — environment" because multiple panes on an iPhone in portrait become hard to read and use, and on iPad to make sure people can move between panes logically at narrow, compact and intermediate widths.
**Sources:**
- Material Design 3, "Canonical layout examples – List-detail" — https://m3.material.io/foundations/layout/canonical-examples/list-detail
- Apple, "Split views", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/split-views
**Applies when:** Android and web layouts following Material breakpoints; iOS and iPadOS apps using split views.
**Exception:** Material notes that for multi-select or selection without deep navigation, the list view with the item selected may be shown in single-pane mode instead of the detail.
