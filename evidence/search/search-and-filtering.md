# Search evidence: search and filtering

This file covers in-product search and the controls that narrow results: where the search entry point goes and how prominent it is, hint text, suggestions, result ranking, search scope, no-results pages, filter chips and tokens, filter categories, when filters apply, and filters on phones. Sources are Apple's Human Interface Guidelines, Material Design 3, WCAG 2.2 and Nielsen Norman Group. Claims resting on Apple or Material are labelled `standard`; EV-SEARCH-005 is `research-backed` because its NN/g source reports measured search-success data from a user study; claims resting only on NN/g practitioner guidance are labelled `convention`. EV-SEARCH-002 records a direct disagreement between Apple and Material.

## EV-SEARCH-001: Make search as prominent as its importance, and reachable from one consistent place
**Strength:** standard
**Claim:** If search is a primary way into the product, give it a persistent, visible field in a primary position rather than a small icon; if it is secondary, an icon button is enough. Offer one clearly identified search for all content, available from every page, with local search only for clearly distinct sections.
**Evidence:** Apple says "If search is important, give it a primary position in your app or view" and to "Aim to make your app’s content searchable through a single location", with local search acting as a filter in clearly distinct sections. Material 3 says to use a search app bar "when search is the primary, global function", a search bar to search one view, and a search icon button "when search is a secondary action or not the main focus". NN/g says search is users' "escape hatch" when navigation fails, so it should be available from every page; that on home pages search "should be a type-in field and not a link", at the top of the page and wide enough for the typical query; and reports that replacing a search link with a box on one site increased search use by 91%. WCAG's consistent-navigation example of a search field in the same place on every page is covered in EV-NAV-003.
**Sources:**
- Apple, "Searching", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/searching
- Material Design 3, "Search – Guidelines" — https://m3.material.io/components/search/guidelines
- Jakob Nielsen, "Search: Visible and Simple", Nielsen Norman Group, 2001 — https://www.nngroup.com/articles/search-visible-and-simple/
**Applies when:** any app or website with enough content that people look for specific items; Apple for iOS, iPadOS and macOS, Material for Android and web, NN/g for websites.
**Exception:** NN/g allows interior pages with a very simple design to use a search link instead of a box.

## EV-SEARCH-002: On phones, Apple puts search at the bottom when there is room; Material puts it at the top
**Strength:** standard
**Claim:** Apple and Material disagree on where search goes on a phone. Apple says to place search at the bottom of the screen (in a toolbar, or as a tab in the tab bar) when there is room, and at the top when content at the bottom must not be covered or there is no bottom toolbar. Material places the search bar at the top of the screen and opens focused search full-screen on compact windows. Follow the guideline for the platform being built.
**Evidence:** Apple lists three iOS entry points (a tab in the tab bar, a toolbar at the bottom or top, or inline with content) and says "Place search at the bottom if there’s room", because bottom search stays easy to reach; it says to place search at the top "when itʼs important to defer to content at the bottom of the screen, or thereʼs no bottom toolbar." Material 3 says "A search bar is typically placed at the top of a screen to remain prominent and accessible", that search bars "should usually be placed at the top of the content", and that focused search uses a full-screen layout by default in compact windows and a docked layout in medium and expanded windows. Both allow search to be its own destination reached from the tab bar or navigation bar.
**Sources:**
- Apple, "Search fields", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/search-fields
- Material Design 3, "Search – Guidelines" — https://m3.material.io/components/search/guidelines
**Applies when:** iOS apps (Apple position); Android and web apps at compact widths (Material position).
**Exception:** Apple's iPadOS and macOS guidance puts search at the trailing side of the toolbar or at the top of a sidebar, which is closer to Material's top placement.

## EV-SEARCH-003: Say what can be searched in the field's hint, and use it as the accessible name
**Strength:** standard
**Claim:** Write hint text that names what the field searches, such as "Search your messages", so the scope is clear before typing, and give the field an accessible name that matches it. A magnifying-glass icon is acceptable as the visible cue when its text alternative is "Search".
**Evidence:** Apple says to "Use placeholder text to help people know what they can search for" and to show the current scope with "a descriptive placeholder text, a scope bar, or a title". Material 3 says search bars "should always include the word Search", with examples such as "Search inbox" and "Search Photos", and that "The hinted search text should be used as the accessibility label describing the search bar." The WCAG 2.2 SC 2.4.6 Understanding document says a magnifying-glass icon next to a text field with the text alternative "Search" is commonly understood as a search field. This is a narrower case than general form fields, where EV-FORM-002 warns against placeholder-only labels; Material's rule keeps the hint available to assistive technology as the field's name.
**Sources:**
- Apple, "Search fields", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/search-fields
- Apple, "Searching", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/searching
- Material Design 3, "App bars – Guidelines" — https://m3.material.io/components/app-bars/guidelines
- Material Design 3, "Search – Accessibility" — https://m3.material.io/components/search/accessibility
- Material Design 3, "Search – Guidelines" — https://m3.material.io/components/search/guidelines
- W3C, "Understanding Success Criterion 2.4.6: Headings and Labels", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html
**Applies when:** single search fields in apps and websites; for other form inputs follow EV-FORM-002 and EV-A11Y-013.

## EV-SEARCH-004: Offer recent and predictive suggestions that lead to good results, and announce them
**Strength:** standard
**Claim:** Show recent searches when the field is focused and predictive suggestions as people type; where possible, start returning results while they type. Suggest only queries that return relevant results, style the typed and suggested parts differently, announce new suggestions to screen readers, and let people clear their search history.
**Evidence:** Apple says to "Consider showing suggested search terms", such as recent searches before search begins or predictive suggestions while typing, to "start search immediately when a person types" if possible, and, because history can be seen by others, to provide a way to clear it. Material 3 says focused search can show suggestions before typing and results during typing, and its accessibility guidance says "When search suggestions and results appear, the screen reader must announce the change." NN/g found suggestions were selected in only 23% of the instances where they were offered (31 of 136), but still help as a reference for spelling and range; it says suggested queries that return zero or irrelevant results "are worse than unhelpful", and recommends visually distinguishing the user's characters from the suggested ones and simple text suggestions on mobile.
**Sources:**
- Apple, "Search fields", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/search-fields
- Apple, "Searching", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/searching
- Material Design 3, "Search – Guidelines" — https://m3.material.io/components/search/guidelines
- Material Design 3, "Search – Accessibility" — https://m3.material.io/components/search/accessibility
- Kate Moran, "Site Search Suggestions", Nielsen Norman Group, 2018 — https://www.nngroup.com/articles/site-search-suggestions/
**Applies when:** search fields in apps and websites with enough content or query volume to support suggestions; see EV-A11Y-016 for live-region announcements on the web.
**Exception:** Material also allows waiting to show suggestions or results until a search is submitted.

## EV-SEARCH-005: Design for success on the first query: rank the best results first
**Strength:** research-backed
**Claim:** Assume most people type short queries and will not refine them. Make short queries return relevant results, put the most relevant results at the top of the first page, and keep advanced search off the main entry point.
**Evidence:** NN/g reports a study of e-commerce shoppers in which search success fell from 51% on the first query to 32% on the second and 18% on the third, and almost half the users whose first search failed gave up immediately. It reports a mean query length of 2.0 words, says users "almost never look beyond the second page of search results", and advises against offering advanced search from the home page. Apple's guidance agrees: "Provide the most relevant search results first to minimize the need for someone to scroll", and consider categorising results.
**Sources:**
- Jakob Nielsen, "Search: Visible and Simple", Nielsen Norman Group, 2001 — https://www.nngroup.com/articles/search-visible-and-simple/
- Apple, "Search fields", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/search-fields
**Applies when:** site or in-app search over a catalogue or content collection.
**Exception:** NN/g suggests offering advanced search as a link from the results page for users whose search did not find what they wanted.

## EV-SEARCH-006: Default to the broadest scope, show the current scope, and let people widen it in one step
**Strength:** standard
**Claim:** Search everything by default and let people narrow afterwards. When a narrower scope is active, state it near the field and at the top of the results, give scope options distinct names, and offer a one-click way to search everything, especially when a scoped search finds nothing.
**Evidence:** Apple says to "Default to a broader scope and let people refine it as they need", to use a scope bar for "clearly defined search categories", and to "Clearly display the current scope of a search." NN/g recommends setting the default scope to "all", stating a narrow scope at the top of the results page, and offering "one-click access to enlarge the scope". A later NN/g article explains why: users expect search to cover the whole site, overlook scope selectors, and forget a scope they chose earlier; it recommends that the default autocomplete item carry no scope, that scopes be removable with one click, and that scope categories have "clear, distinct category names", and calls two search boxes on one page "consistently problematic".
**Sources:**
- Apple, "Search fields", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/search-fields
- Apple, "Searching", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/searching
- Jakob Nielsen, "Search: Visible and Simple", Nielsen Norman Group, 2001 — https://www.nngroup.com/articles/search-visible-and-simple/
- Katie Sherwin, "Scoped Search: Dangerous, but Sometimes Useful", Nielsen Norman Group, 2015 — https://www.nngroup.com/articles/scoped-search/
**Applies when:** any search that can be limited to a section, category or content type.
**Exception:** Apple supports inline search fields that deliberately filter only the adjacent list, placed next to the content they search so the local scope is clear.

## EV-SEARCH-007: Make a no-results page say so plainly and offer a way forward
**Strength:** convention
**Claim:** When a search returns nothing, state that clearly in the main body of the page, restate the query, keep it in an editable search box, and suggest alternatives such as spelling corrections, similar queries that do return results, or advice to use different or fewer words. Do not use humour that could read as mocking the user.
**Evidence:** NN/g gives three guidelines for no-results pages: make it obvious there are no results, offer a path forward, and do not mock the user. It describes an eyetracking session in which a user never fixated on a small, lightweight no-results message and scanned unrelated content as if it were results. Its list of recovery aids includes restating the query, a search box "with the original query still in it for easy editing", similar queries that return results, spelling corrections, and advice on changing the query. Material 3 similarly says that once a search is run "the input text should remain visible, but not in focus." Empty states outside search are EV-WRITE-011.
**Sources:**
- Kathryn Whitenton, "3 Guidelines for Search Engine 'No Results' Pages", Nielsen Norman Group, 2014 — https://www.nngroup.com/articles/search-no-results-serp/
- Material Design 3, "Search – Guidelines" — https://m3.material.io/components/search/guidelines
**Applies when:** site and in-app search results pages, and filtered lists that can end up empty.

## EV-SEARCH-008: Place filter chips by the search field, and turn search terms into removable tokens paired with suggestions
**Strength:** standard
**Claim:** Offer search refinements as filter chips under the search field, or in a side sheet when there are many. Turn typed or chosen terms into tokens or input chips that people can edit and remove, and pair them with suggestions so people learn which tokens exist. Chip labelling, selection behaviour, spacing and target size follow EV-CTRL-018.
**Evidence:** Material 3 says to use chips "for secondary choices, like refining results", that filter chips can sit under a search field or in a side sheet when there are many, and that input chips convert typed text, must have a trailing remove icon, and can be deleted with Backspace. Apple describes a token as a search term that "acts as a filter for any additional terms in the search", says to "Consider pairing tokens with search suggestions" because people may not know which tokens exist, and to use a scope bar for clearly defined categories. Material's general chip rules (noun labels of "20 characters or fewer", one selection behaviour per page, an 8dp gap and 48x48dp targets) are EV-CTRL-018.
**Sources:**
- Material Design 3, "Chips – Guidelines" — https://m3.material.io/components/chips/guidelines
- Apple, "Search fields", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/search-fields
- Apple, "Token fields", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/token-fields
**Applies when:** search results and lists that can be narrowed by a manageable number of categories; Material for Android and web, Apple for iOS, iPadOS and macOS (token fields themselves are macOS only).

## EV-SEARCH-009: Base filter categories on what users care about, label them plainly, and put the most important first
**Strength:** convention
**Claim:** Choose filter categories that cover what users weigh when choosing, tailored to each content type. Label categories and values in users' words without internal jargon, make it predictable which values sit under which category, and order categories and values by importance to users. Build full faceted navigation only when users need it.
**Evidence:** NN/g says usable filters are "appropriate, predictable, free of jargon, and prioritized". It reports test participants put off by a missing size filter, confused by overlapping categories labelled Style and Item Type, and unable to interpret internal codes used as values. It advises general, high-level categories near the top unless one attribute dominates the choice, numeric values sorted in order, and alphabetical order only where users know the value names, and points to search logs, interviews and analytics to find the right terms. A separate NN/g article says facets are more flexible than simple filters but cost more to build and maintain and add interaction cost, so teams should confirm users need them first.
**Sources:**
- Kate Moran, "Defining Helpful Filter Categories and Values for Better UX", Nielsen Norman Group, 2018 — https://www.nngroup.com/articles/filter-categories-values/
- Kathryn Whitenton, "Filters vs. Facets: Definitions", Nielsen Norman Group, 2014 — https://www.nngroup.com/articles/filters-vs-facets/
**Applies when:** catalogues, listings and search results with filters or facets.

## EV-SEARCH-010: Apply filters in a way that suits user intent, and do not move the page while people are still choosing
**Strength:** convention
**Claim:** Apply each filter immediately for exploratory users on a fast system; batch selections behind an Apply button when users have several criteria in mind or results load slowly, as on mobile. Do not scroll the page back to the top while the user is still in the filter area, and show updates as one dimmed results area with a progress indicator rather than a flicker of changing items.
**Evidence:** NN/g says the choice between batch and interactive filtering depends on "user intent" and "site speed": interactive filtering helps exploratory users and can show counts per filter that help avoid zero results, while batch filtering suits users with clear criteria and saves waiting. It recommends an Apply button on mobile, or updating results after 1–2 seconds without further selections. It reports that jumping to the top after each filter disorients users and can cause accidental taps on the wrong filter, and recommends dimming the results with a progress indicator during updates. It notes that scrolling to the top is right when few results remain and the visible area would otherwise look empty.
**Sources:**
- Katie Sherwin, "User Intent Affects Filter Design", Nielsen Norman Group, 2016 — https://www.nngroup.com/articles/applying-filters/
**Applies when:** filter and facet panels on results pages and catalogues, on desktop and mobile web.

## EV-SEARCH-011: On phones, open filters in a tray over the results and keep the result count visible
**Strength:** convention
**Claim:** On small screens, open filters in a panel that overlays the results rather than on a separate screen, keep part of the results and the total result count visible while people change filters, and label the entry point with a word such as "Filter" rather than an unexplained icon.
**Evidence:** NN/g says the strength of faceted search is showing the filter controls and the results at the same time, and that placing mobile filters on a separate screen forces people to go back and forth to see their effect. It describes a tray pattern in which the facet panel overlays the results from the right edge, the results stay visible in the background and update, the total number of results is always visible, and the entry point uses words such as Filter or Refine, which it calls "far more understandable than cryptic icons". Material 3 similarly suggests a side sheet to organise many filter chips.
**Sources:**
- Kathryn Whitenton, "Mobile Faceted Search with a Tray: New and Improved Design Pattern", Nielsen Norman Group, 2015 — https://www.nngroup.com/articles/mobile-faceted-search/
- Material Design 3, "Chips – Guidelines" — https://m3.material.io/components/chips/guidelines
**Applies when:** mobile web and app interfaces where results can be narrowed by several filters.
