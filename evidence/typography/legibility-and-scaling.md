# Typography evidence: legibility and text scaling

This file covers what happens to text when people change it: enlarging text to 200%, which parts of a layout should scale, adapting layouts at large sizes, truncation, user text-spacing overrides, images of text, web font-size units, and right-to-left alignment. Sources are WCAG 2.2 Understanding documents (1.4.4, 1.4.5, 1.4.10, 1.4.12), the Apple Human Interface Guidelines (Typography, Accessibility, Right to left) and Material Design 3 (Writing and text, Typography). All claims are labelled `standard` because each rests on a normative WCAG criterion or a platform guideline; the WCAG 1.4.12 page also reports the reading-speed research its metrics came from. Contrast for text is covered in evidence/accessibility/contrast.md and body line spacing in EV-LAYOUT-008.

## EV-TYPE-010: Let people enlarge text to at least 200%; Apple, Material and WCAG agree
**Strength:** standard
**Claim:** Text must remain readable and usable when enlarged to 200%, with nothing clipped, truncated without recourse, or overlapping. All three name 200%: WCAG 2.2 SC 1.4.4 (Level AA) requires it, Material says UIs should support it, and Apple calls it the ideal; Apple sets 140% for watchOS.
**Evidence:** WCAG SC 1.4.4 requires that, "Except for captions and images of text, text can be resized without assistive technology up to 200 percent without loss of content or functionality"; it lists failures where resizing "causes the text, image or controls to be clipped, truncated or obscured" (F69) and where text-based form controls do not resize (F80). Apple: "Ideally, give people the option to enlarge text by at least 200 percent (or 140 percent in watchOS apps)", through Dynamic Type or custom UI. Material: "UIs should support a minimum text increase of 200%."
**Sources:**
- W3C, "Understanding SC 1.4.4: Resize Text (Level AA)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html
- Apple, "Human Interface Guidelines: Accessibility", Vision — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Material Design 3, "Writing and text: Text resizing" — https://m3.material.io/foundations/writing/text-resizing
**Applies when:** all text on the web (WCAG AA), on Apple platforms (Dynamic Type) and on Android and web per Material.
**Exception:** WCAG excludes captions and images of text from 1.4.4; Apple's target for watchOS apps is 140 percent.

## EV-TYPE-011: When text grows, scale the text and its line height, not the padding; Apple also scales meaningful icons
**Strength:** standard
**Claim:** Material scales text and line height by the chosen multiplier while padding and spacing stay at their default size, and leaves components that contain no text at 1x. Apple asks for icons that carry meaning to grow with the font size. The two rules cover different elements: Material's fixed list is text-free controls such as checkboxes and progress indicators; Apple's growing list is informative icons.
**Evidence:** Material says that when text is resized "Text and line height scale up proportionally", while padding and spacing between elements "remain constant at 1x the default size"; its example is a 14pt font becoming 28pt at 2x, and a button keeping 8dp top and bottom padding and 24dp side padding as its text grows. It adds that components without text, "like progress indicators, checkboxes, or radio buttons, aren't affected by text resizing." Apple: "Increase the size of meaningful interface icons as font size increases", noting that SF Symbols scale with Dynamic Type automatically.
**Sources:**
- Material Design 3, "Writing and text: Text resizing" — https://m3.material.io/foundations/writing/text-resizing
- Apple, "Human Interface Guidelines: Typography", Supporting Dynamic Type — https://developer.apple.com/design/human-interface-guidelines/typography
**Applies when:** implementing in-app text scaling or Dynamic Type support: Apple platforms per the HIG; Android and web per Material.

## EV-TYPE-012: Scale content text first; space-limited bar and tab labels may stay fixed if an enlarged version is available
**Strength:** standard
**Claim:** In native apps, people who enlarge text mostly want the content larger, not every word on screen. Apple says tab titles need not grow; Material lets top app bars, navigation bars, navigation rails and fixed tabs keep 1x text and show the enlarged label in a touch-and-hold tooltip.
**Evidence:** Apple: "Prioritize important content when responding to text-size changes"; people "don't always want to increase the size of every word on the screen" and, when enlarging text in a tabbed window, "they don't expect the tab titles to increase in size." Material: for components with "stricter space and character limits" the "text size in the component remains displayed at 1x while the scaled up text is displayed in a tooltip on touch & hold", and names top app bar, navigation bar, navigation rail and fixed tabs as the places where tooltips are "the best choice".
**Sources:**
- Apple, "Human Interface Guidelines: Typography", Conveying hierarchy — https://developer.apple.com/design/human-interface-guidelines/typography
- Material Design 3, "Writing and text: Text resizing", Use touch & hold tooltips — https://m3.material.io/foundations/writing/text-resizing
**Applies when:** native iOS, iPadOS and Android apps responding to the system text-size setting.
**Exception:** On the web, WCAG 1.4.4 (EV-TYPE-010) covers all text, including controls and labels, so navigation labels must still reach 200% under browser zoom or text resizing.

## EV-TYPE-013: At large text sizes, restack the layout instead of truncating or overlapping
**Strength:** standard
**Claim:** As text grows, change side-by-side arrangements to stacked ones, reduce the number of columns, keep scrolling to one direction, and keep primary elements at the top. On the web, WCAG 1.4.10 sets the testable bar: content works at 320 CSS pixels wide without two-dimensional scrolling.
**Evidence:** Apple: "consider using a stacked layout where text appears above secondary items", "Reduce the number of columns when the font size increases", and "keep primary elements toward the top of a view even when the font size is very large". Material: "components can be stacked on top of one another, rather than fixed side-by-side", and "Vertical scrolling is preferable to horizontal." WCAG 2.2 SC 1.4.10 Reflow (Level AA) requires content to work "without requiring scrolling in two dimensions" for vertically scrolling content "at a width equivalent to 320 CSS pixels", which equals a 1280 CSS pixel viewport at 400% zoom; that requirement is recorded in full in EV-RESP-016. Keeping spacing and letting rows grow with enlarged text is EV-LAYOUT-015.
**Sources:**
- Apple, "Human Interface Guidelines: Typography", Supporting Dynamic Type — https://developer.apple.com/design/human-interface-guidelines/typography
- Material Design 3, "Writing and text: Text resizing", Reflow the layout — https://m3.material.io/foundations/writing/text-resizing
- W3C, "Understanding SC 1.4.10: Reflow (Level AA)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
**Applies when:** any layout with side-by-side text, inline metadata, button rows or multiple columns; on all platforms.
**Exception:** WCAG exempts parts of the content that need two-dimensional layout for meaning, such as maps, data tables (not individual cells), video and games.

## EV-TYPE-014: Never truncate text without a way to read the rest
**Strength:** standard
**Claim:** Wrap text and let containers grow first. Use an ellipsis only where the full text is reachable through a tooltip, link, focus or a detail view; an ellipsis with no way to see the hidden text fails.
**Evidence:** Material: "Wrap text, and if it still doesn't fit, provide a way for users to see more", "Don't cut off text without providing a way for users to view it", and "If there's an ellipsis, but no way to show the truncated text, it is not accessible". Apple: "aim to display as much useful text at the largest accessibility font size as you do at the largest standard font size", and avoid truncation in scrollable regions "unless people can open a separate view to read the rest". WCAG's 1.4.4 Understanding document accepts truncation "if the component's full content is available on focus or after user activation" and there is an indication, besides the truncation itself, that the content can be accessed, and its 1.4.12 document says text truncated only when spacing is changed fails "if there is no mechanism to show the truncated text".
**Sources:**
- Material Design 3, "Writing and text: Text truncation" — https://m3.material.io/foundations/writing/text-truncation
- Apple, "Human Interface Guidelines: Typography", Supporting Dynamic Type — https://developer.apple.com/design/human-interface-guidelines/typography
- W3C, "Understanding SC 1.4.4: Resize Text (Level AA)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html
- W3C, "Understanding SC 1.4.12: Text Spacing (Level AA)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html
**Applies when:** titles, list rows, cards, table cells, tabs and any fixed-width text container, at default and enlarged sizes.

## EV-TYPE-015: Let text survive user spacing overrides: no fixed-height text boxes
**Strength:** standard
**Claim:** Web content must lose nothing when a user sets line height to 1.5 times the font size, paragraph spacing to 2 times, letter spacing to 0.12 times and word spacing to 0.16 times. Authors need not use these values, only tolerate them; the failures WCAG illustrates are text cut off vertically or horizontally and text that overlaps other content.
**Evidence:** WCAG 2.2 SC 1.4.12 Text Spacing (Level AA) lists line height "at least 1.5 times the font size", spacing after paragraphs "at least 2 times", letter spacing "at least 0.12 times" and word spacing "at least 0.16 times", and notes that "Content is not required to use these text spacing values." Its examples of failure are text cut off vertically or horizontally and headings that overlap the following text. The document says the metrics come from research, chiefly a McLeish study of letter spacing and reading speed in young readers with low vision. Authored line spacing for body text is EV-LAYOUT-008; this claim is about user overrides.
**Sources:**
- W3C, "Understanding SC 1.4.12: Text Spacing (Level AA)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html
**Applies when:** web content built with HTML and CSS (the criterion applies to markup technologies; it does not currently apply to PDF).
**Exception:** Languages and scripts that do not use one of the properties (for example, paragraph spacing in Japanese) conform using only the properties they use.

## EV-TYPE-016: Use real text, not images of text
**Strength:** standard
**Claim:** Present words as live text, not as pictures of text, so people can resize, restyle and recolour them and screen readers can read them. Where text inside an image is essential, put that information in the alt text.
**Evidence:** WCAG 2.2 SC 1.4.5 Images of Text (Level AA) requires that "text is used to convey information rather than images of text" when the technology can achieve the presentation, except where the image can be customised or the presentation is essential; "Logotypes (text that is part of a logo or brand name) are considered essential." The 1.4.12 Understanding document adds that "canvas implementations of text are considered to be images of text." Material: "Screen readers are unable to read text that is embedded in imagery. If there is essential information embedded as text in the image, include the essential information in the alt text."
**Sources:**
- W3C, "Understanding SC 1.4.5: Images of Text (Level AA)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/images-of-text.html
- W3C, "Understanding SC 1.4.12: Text Spacing (Level AA)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html
- Material Design 3, "Writing and text: Best practices", Embedded text in images — https://m3.material.io/foundations/writing/best-practices
**Applies when:** headings, banners, buttons, promotional tiles and any text rendered as an image or in a canvas, on the web and in Material-based apps.
**Exception:** Logotypes and cases where a particular presentation of the text is essential; graphs, screenshots and diagrams that convey more than text are outside the definition.

## EV-TYPE-017: On the web, size text in rem and do not size it with viewport units alone
**Strength:** standard
**Claim:** Material's unit for web font sizes is rem, converted from its sp values by dividing by 16. WCAG lists incorrect use of viewport units to size text as a failure of SC 1.4.4, and form controls whose text does not resize as another.
**Evidence:** Material's type-scale page gives sp as the Android font-size unit and rem as the web unit, explaining that "Web browsers calculate the REM (the root em size) based on the root element size. The default for modern web browsers is 16px, so the conversion is SP_SIZE/16 = rem." WCAG's 1.4.4 Understanding document lists "F94: Failure of Success Criterion 1.4.4 due to incorrect use of viewport units to resize text" and F80, where "text-based form controls do not resize when visually rendered text is resized up to 200%", and names "Ensuring that text containers resize when the text resizes" as a sufficient technique.
**Sources:**
- Material Design 3, "Typography: Type scale & tokens", Font size units — https://m3.material.io/styles/typography/type-scale-tokens
- W3C, "Understanding SC 1.4.4: Resize Text (Level AA)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html
**Applies when:** writing CSS font sizes for web pages and web apps.

## EV-TYPE-018: In right-to-left interfaces, align paragraphs by their own language and never reverse the digits of a number
**Strength:** standard
**Claim:** Apple: mirror text alignment to the interface direction for short text, but align a paragraph (three or more lines) to its own language; keep one alignment for all items in a list; never reverse the digits within a number, though sequences that show progress or order follow the flipped direction.
**Evidence:** Apple's Right to left page says to "Adjust text alignment to match the interface direction", but to "Align a paragraph based on its language, not on the current context", defining a paragraph as "three or more lines of text" and noting that right-aligning left-to-right text "can make the beginning of each line difficult to see". It says to "Use a consistent alignment for all text items in a list", and "Don't reverse the order of numerals in a specific number", such as a phone or credit card number, while reversing the order of numerals "that show progress or a counting direction".
**Sources:**
- Apple, "Human Interface Guidelines: Right to left", Text alignment and Numbers and characters — https://developer.apple.com/design/human-interface-guidelines/right-to-left
**Applies when:** apps on Apple platforms localised into right-to-left languages such as Arabic and Hebrew, or showing mixed-direction user content.
