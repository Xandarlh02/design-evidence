# Layout evidence: visual hierarchy

This file covers how to structure visual weight across a screen so users can scan and act efficiently. The claims address hierarchy through size, colour, and contrast; the role of a single dominant focal point; and the principle that visual prominence should reflect task priority. EV-LAYOUT-001 to EV-LAYOUT-003 are drawn from NN/g published guidelines; none have been measured in controlled studies, so the honest strength label is `convention`. EV-LAYOUT-013 adds reading order and right-to-left mirroring from Apple's Human Interface Guidelines and Material Design 3, labelled `standard` because it rests on platform guidelines.

## EV-LAYOUT-001: Establish a clear visual hierarchy
**Strength:** convention
**Claim:** Use size, weight, colour, and contrast so the most important element is perceived first and the eye moves through the screen in priority order. Limit size variation to roughly three levels (large, medium, small) to preserve a legible hierarchy without visual noise.
**Evidence:** NN/g's "Visual Hierarchy in UX: Definition" states that visual hierarchy "refers to the organization of design elements so that the eye is guided to consume each in order of intended importance" and that the page's visual hierarchy "controls the delivery of information from the system to the end user." The article identifies scale as "key in creating visual hierarchy" — larger elements "stand out more and attract users' attention" — and notes that contrast in value and saturation, not raw colour, determines what draws the eye. It recommends limiting designs to three size variations to maintain a readable hierarchy.
**Sources:**
- Nielsen Norman Group, "Visual Hierarchy in UX: Definition" — https://www.nngroup.com/articles/visual-hierarchy-ux-definition/
**Applies when:** any screen with more than a few elements.

## EV-LAYOUT-002: Give each view one dominant focal point
**Strength:** convention
**Claim:** Make a single element clearly dominant per view. When multiple elements compete at equal visual weight, the hierarchy collapses and users struggle to know where to focus first.
**Evidence:** NN/g's "Visual Hierarchy in UX: Definition" describes the failure mode directly: when elements are "all relatively equal in size and color and lack breathing room," users struggle to focus. The article states that "if everything is contrasted, then nothing stands out," explaining why undifferentiated, competing elements undermine effective scanning. Giving one element a clear size, contrast, or spacing advantage over all others establishes the dominant focal point that guides entry into the page.
**Sources:**
- Nielsen Norman Group, "Visual Hierarchy in UX: Definition" — https://www.nngroup.com/articles/visual-hierarchy-ux-definition/
**Applies when:** landing pages, hero sections, primary task screens.

## EV-LAYOUT-003: Match visual prominence to task priority
**Strength:** convention
**Claim:** The most visually prominent element on a screen should be the highest-priority action or piece of information, not a decorative element. Misaligned prominence — where a low-priority item draws the most attention — causes users to overlook the primary task path.
**Evidence:** NN/g's "Visual Hierarchy in UX: Definition" establishes that visual hierarchy "controls the delivery of information from the system to the end user" and that bright, saturated colours should emphasise important items while less-saturated colours serve secondary content. The same article warns that if visual contrast is applied indiscriminately, "nothing stands out," meaning prominence choices must track importance. Applying strong visual weight to decorative elements therefore competes directly with the hierarchy needed to guide users to primary actions.
**Sources:**
- Nielsen Norman Group, "Visual Hierarchy in UX: Definition" — https://www.nngroup.com/articles/visual-hierarchy-ux-definition/
**Applies when:** any task-oriented UI.

## EV-LAYOUT-013: Put the most important content at the top and leading edge, and mirror the layout for right-to-left languages
**Strength:** standard
**Claim:** Order content by importance in reading order, placing the most important items near the top and leading side. Use leading and trailing rather than left and right so the layout mirrors for right-to-left languages, but keep elements that do not mirror, such as media controls, clocks and charts in some languages, left-to-right.
**Evidence:** Apple's Layout guidance says people often view content from top to bottom and from the leading to trailing side, so "place the most important items near the top and leading side of the window or display", and to prefer standard system components that adapt to right-to-left reading order. Material 3 says over 2 billion people read right-to-left languages, that in a mirrored layout reading flow starts from the top right corner, that navigation rails sit on the leading edge (the right in RTL), and that leading and trailing spacing swap sides. It also lists exceptions: media player controls are always LTR, clocks still turn clockwise, graphs and charts keep LTR for Persian and Urdu, and Hebrew keeps timelines and media controls LTR.
**Sources:**
- Apple, "Human Interface Guidelines: Layout", Visual hierarchy — https://developer.apple.com/design/human-interface-guidelines/layout
- Material Design 3, "Bidirectionality & RTL" — https://m3.material.io/foundations/layout/bidirectionality-rtl
- Material Design 3, "Spacing: Overview", Parts of spacing — https://m3.material.io/styles/spacing/overview
**Applies when:** any screen layout, and especially products localised into Arabic, Hebrew, Persian, Urdu or other right-to-left languages: Apple platforms (Apple), Android and web (Material).
