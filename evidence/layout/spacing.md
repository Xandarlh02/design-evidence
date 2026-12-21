# Layout evidence: spacing and grouping

This file covers how proximity, whitespace, and a consistent spacing scale structure a layout so users can scan and act efficiently. The claims address grouping related elements through proximity, using whitespace rather than heavy dividers to separate content, and maintaining a single spacing scale across components. EV-LAYOUT-004 to EV-LAYOUT-006 are drawn from NN/g published guidelines and the GOV.UK Design System; none have been measured in controlled studies, so the honest strength label is `convention`. EV-LAYOUT-014 and EV-LAYOUT-015 add Material Design 3 and Apple Human Interface Guidelines spacing guidance, labelled `standard` because they rest on platform guidelines.

## EV-LAYOUT-004: Group related elements with proximity
**Strength:** convention
**Claim:** Place related controls and content close together and separate unrelated groups with more space. Proximity communicates relationship before any label is read — users perceive nearby elements as sharing functionality or meaning, and elements spaced apart as belonging to separate groups.
**Evidence:** NN/g's "Proximity Principle in Visual Design" states that "items close together are likely to be perceived as part of the same group — sharing similar functionality or traits" and that proximity "is one of the most important grouping principles and can overpower competing visual cues such as similarity of color or shape." The article describes Gestalt proximity principles as established knowledge from the first half of the 20th century but does not cite specific academic papers or named researchers; the article is a practitioner guide, not a primary research citation. It illustrates the principle through concrete product examples: a form chunked into three groups of four fields appears less daunting than twelve undifferentiated fields, and a misplaced Add button near unrelated navigation controls was routinely missed by users.
**Sources:**
- Nielsen Norman Group, "Proximity Principle in Visual Design" — https://www.nngroup.com/articles/gestalt-proximity/
**Applies when:** forms, toolbars, card layouts, any grouped content.

## EV-LAYOUT-005: Use whitespace to separate, not borders alone
**Strength:** convention
**Claim:** Prefer adequate spacing over heavy dividers or boxes to structure a layout. Whitespace alone can communicate groupings and boundaries; sufficient spacing reduces clutter and improves comprehension without adding visual noise.
**Evidence:** NN/g's "Proximity Principle in Visual Design" states that "using varying amounts of whitespace to either unite or separate elements is key to communicating meaningful groupings." The article shows that groupings remain "discernible even without viewing the actual text," demonstrating that spatial distance is sufficient to communicate structure independently of borders or rules. It also notes that "whitespace around well-designed headings signals which paragraphs they are associated with" — again without any dividing line. The article does not mention borders or dividers at all, implying they are not required when spacing is used deliberately.
**Sources:**
- Nielsen Norman Group, "Proximity Principle in Visual Design" — https://www.nngroup.com/articles/gestalt-proximity/
**Applies when:** content-dense pages.
**Exception:** data tables and dense enterprise grids where available space is scarce and explicit row rules aid alignment.

## EV-LAYOUT-006: Use a single consistent spacing scale
**Strength:** convention
**Claim:** Derive all margins and padding from one limited spacing scale rather than ad-hoc values. Consistent spacing rhythm is easier to scan and signals care in execution; it also simplifies maintenance because components share a common set of values.
**Evidence:** The GOV.UK Design System's spacing guidance defines two predefined scales — a responsive scale that adapts based on screen size (switching at the 640 px tablet breakpoint) and a static scale that stays the same for all screen sizes. Both scales are enforced through dedicated SASS helpers: `govuk-responsive-margin`, `govuk-responsive-padding`, and `govuk-spacing`. Providing these helpers means all margins and padding are derived from a single shared scale rather than chosen as ad-hoc pixel values — a structural constraint that makes deviations from the scale the explicit choice rather than the default.
**Sources:**
- GOV.UK Design System, "Spacing" — https://design-system.service.gov.uk/styles/spacing/
**Applies when:** any multi-component UI.

## EV-LAYOUT-014: Material spaces layouts on an 8dp scale and applies spacing as container padding and gaps, not child margins
**Strength:** standard
**Claim:** When following Material, take margins, padding and gaps from the 8dp-based spacing tokens (with a few smaller nested values such as 2, 4 and 6dp) instead of ad-hoc numbers, and define padding and gaps on the parent container rather than margins on each child. This is a platform instance of the single spacing scale in EV-LAYOUT-006.
**Evidence:** Material 3's Spacing overview says "The spacing system is measured on an 8dp scale, where space100 = 8dp", that spacing has three categories (padding, gaps and margins), and advises using padding and gaps before margins: define them on the parent container and avoid margins on child elements, which are usually not uniform and need more tokens. The tokens page lists system values from 0dp to 72dp, says the main units are multiples of 8dp, and that nested units such as 2dp, 4dp, 6dp and 10dp are also used; custom tokens should follow the multiplier pattern, for example space225 = 18dp. Material notes the spacing tokens are currently only implemented in Jetpack Compose.
**Sources:**
- Material Design 3, "Spacing: Overview" — https://m3.material.io/styles/spacing/overview
- Material Design 3, "Spacing: Tokens" — https://m3.material.io/styles/spacing/tokens
- Material Design 3, "Spacing: Applying spacing" — https://m3.material.io/styles/spacing/applying-spacing
**Applies when:** Android and web interfaces built on Material, or any design system choosing a base spacing unit.

## EV-LAYOUT-015: Let layouts grow with enlarged text: keep spacing, let rows grow and stack side-by-side items
**Strength:** standard
**Claim:** Design layouts to accommodate text enlarged to at least 200%: keep the same spacing, let rows and containers grow taller rather than cropping text, and stack horizontally adjacent items vertically when there is no longer room.
**Evidence:** Apple's Layout guidance says apps that do not respond to Dynamic Type can be difficult or impossible to use, and that horizontally adjacent views may need to stack vertically and table rows may need to grow so text is not cropped or overlapping. Apple's Accessibility guidance says to give people the option to enlarge text "by at least 200 percent (or 140 percent in watchOS apps)". Material 3's Applying spacing guidance says "When text is scaled up to 200%, the same spacing should be preserved by default." The WCAG 2.2 Reflow Understanding document notes it should be possible to enlarge all text to at least 200% (SC 1.4.4 Resize Text) while also meeting Reflow (see EV-RESP-016). Restacking and column changes at large text sizes are EV-TYPE-013, and which parts of a layout scale are EV-TYPE-011.
**Sources:**
- Apple, "Human Interface Guidelines: Layout", Adaptability — https://developer.apple.com/design/human-interface-guidelines/layout
- Apple, "Human Interface Guidelines: Accessibility", Vision — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Material Design 3, "Spacing: Applying spacing" — https://m3.material.io/styles/spacing/applying-spacing
- W3C, "Understanding SC 1.4.10: Reflow", WCAG 2.2, Overlap with other success criteria — https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
**Applies when:** any layout containing text that users can resize through system text size, Dynamic Type or browser zoom: Apple platforms, Android and web.
