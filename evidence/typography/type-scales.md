# Typography evidence: type scales, sizes, weights and fonts

This file covers the platform type systems: default and minimum text sizes, semantic text styles and type roles, font weight, how many typefaces to use, custom fonts, scripts other than Latin, leading by role, tabular figures and all-caps text. Sources are the Apple Human Interface Guidelines (Typography, Accessibility, Text views), Material Design 3 (Typography pages), GOV.UK content guidance and Butterick's Practical Typography. Most claims are labelled `standard` because they rest on Apple or Material platform guidelines; Butterick and GOV.UK figures are cited as supporting convention-level guidance inside those claims. Line length, body line spacing and limiting the number of sizes are already covered in evidence/layout/typography.md (EV-LAYOUT-007, EV-LAYOUT-008, EV-LAYOUT-009) and are cross-referenced, not repeated.

## EV-TYPE-001: Set body text at the platform default and never below its minimum; Apple and Material anchor on different numbers
**Strength:** standard
**Claim:** Use the platform's default size for body text and keep readable text at or above the platform minimum. Apple gives a default and a minimum per platform (iOS and iPadOS: 17 pt default, 11 pt minimum); Material anchors its type scale on a key base size of 14 for body text. The numbers and units (pt, sp) differ; follow the platform you are building for rather than averaging them.
**Evidence:** Apple's Typography page says to "Follow the recommended default and minimum text sizes for each platform — for both custom and system fonts" and tabulates default/minimum sizes: iOS, iPadOS 17 pt / 11 pt; macOS 13 pt / 10 pt; tvOS 29 pt / 23 pt; visionOS 17 pt / 12 pt; watchOS 16 pt / 12 pt. Material states that it "uses the Major Second type scale with 14 as its key base size", which "anchors to the most essential style used most often for typesetting body text", and names sp as the Android unit and rem as the web unit. For websites, Butterick's practitioner guidance recommends "body text of 15–25 pixels".
**Sources:**
- Apple, "Human Interface Guidelines: Typography", Ensuring legibility — https://developer.apple.com/design/human-interface-guidelines/typography
- Material Design 3, "Typography: Type scale & tokens", Customizing your type scale — https://m3.material.io/styles/typography/type-scale-tokens
- Matthew Butterick, "Point size", Practical Typography — https://practicaltypography.com/point-size.html
**Applies when:** choosing the body text size: Apple platforms per the HIG; Android and web per Material; websites generally per Butterick.

## EV-TYPE-002: Build hierarchy from the platform's named text styles and use only the ones you need
**Strength:** standard
**Claim:** Assign each piece of text a semantic style instead of picking sizes ad hoc: Apple's text styles (Large Title down to Caption 2) or Material's five roles (display, headline, title, body, label), each in large, medium and small. Material expects a product to use a subset of its styles, with clearly different sizes between the levels it keeps.
**Evidence:** Apple says "A text style specifies a combination of font weight, point size, and leading values for each text size", that text styles "form a typographic hierarchy", and that they "allow text to scale proportionately when people change the system's text size"; its iOS default table runs from Large Title (34 pt) to Caption 2 (11 pt). Material organises styles into "five roles" that "are named to describe their purposes", where "Each role has three sizes: large, medium, and small", in a scale of "15 baseline and 15 emphasized" styles, and states "No single product will use all the styles." Material adds that sizes "should aim to provide impactful contrast between sizes by avoiding small differences." EV-LAYOUT-009 covers keeping the set of sizes small.
**Sources:**
- Apple, "Human Interface Guidelines: Typography", Using system fonts and Specifications — https://developer.apple.com/design/human-interface-guidelines/typography
- Material Design 3, "Typography: Applying type" — https://m3.material.io/styles/typography/applying-type
- Material Design 3, "Typography: Type scale & tokens" — https://m3.material.io/styles/typography/type-scale-tokens
**Applies when:** defining or auditing a text hierarchy: Apple platforms per the HIG; Android and web per Material.

## EV-TYPE-003: Avoid light and thin weights for small text
**Strength:** standard
**Claim:** Set body-size and smaller text in regular weight or heavier. Apple says to avoid its Ultralight, Thin and Light weights and to set a thin custom font larger than the recommended sizes; Material cautions against very light weights for body text and against very heavy weights at small sizes, keeping light weights for large display type.
**Evidence:** Apple: "In general, avoid light font weights", preferring "Regular, Medium, Semibold, or Bold" and avoiding "Ultralight, Thin, and Light font weights, which can be difficult to see, especially when text is small"; "If you use a custom font with a thin weight, aim for larger than the recommended sizes to increase legibility." Material: "Be careful when using very light weight for body text. Lower-resolution displays can struggle to show thin typography, especially at small sizes", suggests lighter weights "at larger font sizes, such as display type", and warns that "Excessive weight at smaller sizes can make text harder to read".
**Sources:**
- Apple, "Human Interface Guidelines: Typography", Ensuring legibility — https://developer.apple.com/design/human-interface-guidelines/typography
- Material Design 3, "Typography: Editorial treatments", Weight — https://m3.material.io/styles/typography/editorial-treatments
**Applies when:** choosing weights for body, label and caption text: Apple platforms per the HIG; Android and web per Material.
**Exception:** Light weights are acceptable at large display sizes, which Material explicitly suggests.

## EV-TYPE-004: Use few typefaces; keep expressive fonts to large display text and readable fonts for body and labels
**Strength:** standard
**Claim:** Keep the number of typefaces small. Material allows a separate brand typeface for display and headline sizes but wants a plain, readable typeface for body and label text and caution with expressive fonts at title size; Apple warns that mixing many typefaces obscures hierarchy and hurts readability.
**Evidence:** Apple: "Minimize the number of typefaces you use, even in a highly customized interface. Mixing too many different typefaces can obscure your information hierarchy and hinder readability". Material describes a brand typeface "used for larger type styles, like Headline and Display, to focus on expression" and a plain typeface "used for smaller type styles, like Body and Label, to focus on readability"; it says "Avoid expressive or decorative fonts for body text because these can be harder to read at small sizes", tells designers to "use caution when using expressive fonts" for titles, and says editorial treatments "shouldn't be used in labels or just to give information."
**Sources:**
- Apple, "Human Interface Guidelines: Typography", Conveying hierarchy — https://developer.apple.com/design/human-interface-guidelines/typography
- Material Design 3, "Typography: Type scale & tokens", Customize the typeface — https://m3.material.io/styles/typography/type-scale-tokens
- Material Design 3, "Typography: Applying type", Roles — https://m3.material.io/styles/typography/applying-type
- Material Design 3, "Typography: Editorial treatments" — https://m3.material.io/styles/typography/editorial-treatments
**Applies when:** choosing brand and interface fonts: Apple platforms per the HIG; Android and web per Material.

## EV-TYPE-005: A custom font must keep the system font's text-size and bold-text behaviour
**Strength:** standard
**Claim:** If you replace the system font, make the custom font respond to the person's text-size setting (Dynamic Type) and to Bold Text exactly as the system font would, keep it at or above the platform minimum sizes, and test it with those settings on.
**Evidence:** Apple: "System fonts automatically support Dynamic Type (where available) and respond when people turn on accessibility features, such as Bold Text. If you use a custom font, make sure it implements the same behaviors." It also says "Make sure custom fonts are legible", guided by the recommended minimum sizes. Apple's Text views page says to "test your content with accessibility options turned on, such as bold text." The 200% enlargement target is EV-TYPE-010.
**Sources:**
- Apple, "Human Interface Guidelines: Typography", Using custom fonts — https://developer.apple.com/design/human-interface-guidelines/typography
- Apple, "Human Interface Guidelines: Text views" — https://developer.apple.com/design/human-interface-guidelines/text-views
**Applies when:** Apple-platform apps that use a non-system font; the Dynamic Type part does not apply on macOS, which Apple notes does not support it.

## EV-TYPE-006: Plan for scripts your font lacks: define a fallback chain and let line height grow for taller scripts
**Strength:** standard
**Claim:** Material: when using a variable font such as Roboto Flex, define a fallback order that ends in a broad-coverage family, and let line height adapt to the script, because many scripts are taller than Latin. Components with fixed heights are where localised text breaks.
**Evidence:** Material defines font fallback as "when a similar font is used as a replacement when the current font doesn't support the text's characters", gives the order Roboto Flex, then Roboto, then the Noto Sans collection, and notes that Noto Sans "supports more than 150 scripts". Its language-height categories are Small (Cyrillic, Greek, Hebrew and Latin-based languages except Vietnamese), "Medium (~7% taller)" for most other languages, "Large (~30% taller): Burmese, Telugu" and "Extra large (~100% taller): Nastaliq". It warns that "Ignoring language height can lead to overlapping text and broken UI elements" and that "Components with fixed heights are built for small values and may not adapt by default."
**Sources:**
- Material Design 3, "Typography: Fonts", Fallback protection with variable fonts — https://m3.material.io/styles/typography/fonts
- Material Design 3, "Typography: Type scale & tokens", Language height support — https://m3.material.io/styles/typography/type-scale-tokens
**Applies when:** products localised into, or displaying user content in, non-Latin scripts; Android and web per Material.

## EV-TYPE-007: Use tighter leading for large display text and looser leading for body; never tight leading for three or more lines
**Strength:** standard
**Claim:** Material recommends a line height of about 1.2 times the size for title, headline and display styles and about 1.5 times for body and label. Apple recommends loose leading for long passages and avoiding tight leading whenever three or more lines are shown, even where height is limited.
**Evidence:** Material: "For larger type legibility using styles like title, headline, and display, we recommend a line height ratio of 1.2 times the type size" and "For smaller body copy using styles like body and label, we recommend a line height ratio around 1.5 times the type size." Apple says loose leading in wide columns or long passages "can make it easier for people to keep their place", allows tight leading in height-constrained rows, but adds: "If you need to display three or more lines of text, avoid tight leading even in areas where height is limited." The WCAG floor for body line spacing is EV-LAYOUT-008.
**Sources:**
- Material Design 3, "Typography: Applying type", Ensuring readability — https://m3.material.io/styles/typography/applying-type
- Apple, "Human Interface Guidelines: Typography", Using system fonts — https://developer.apple.com/design/human-interface-guidelines/typography
**Applies when:** setting line height for headings, list rows and multi-line text: Apple platforms per the HIG; Android and web per Material.

## EV-TYPE-008: Use tabular figures where numbers change or line up in columns
**Strength:** standard
**Claim:** Material: set numbers in tabular (monospaced) figures in tables and in values that update, such as timers, counters and clocks, so digits align and the layout does not shift as values change.
**Evidence:** Material: "Use tabular figures (also known as monospaced numbers) rather than proportional digits in tables or places where values may change often, such as clocks", and "Use tabular numbers to prevent layout shifting when values change". On Roboto Mono it adds that "Monospaced fonts are easier to scan vertically, so are particularly useful for code and keeping numbers aligned."
**Sources:**
- Material Design 3, "Typography: Applying type", Tabular numbers — https://m3.material.io/styles/typography/applying-type
- Material Design 3, "Typography: Fonts", Roboto Mono — https://m3.material.io/styles/typography/fonts
**Applies when:** tables, numeric columns, timers, counters, prices and scores; Android and web per Material.

## EV-TYPE-009: Do not set running text in all caps; letterspace short all-caps labels
**Strength:** standard
**Claim:** Do not capitalise whole sentences or paragraphs. Material says not to use caps blocks and to use sentence case for product text; GOV.UK says not to use block capitals for large amounts of text. Butterick limits all caps to text shorter than one line and adds 5–12% letterspacing when it is used.
**Evidence:** Material: "Avoid using caps blocks altogether; they're not accessible" and "Use sentence case for all product text." GOV.UK: "Do not use block capitals for large amounts of text. It's hard to read and it can be understood as shouting." Butterick (convention): "At standard body text sizes, capital letters—or simply caps—are harder to read than normal lowercase text", caps suit headings shorter than one line and labels, and you should "always add 5–12% extra letterspacing to text in all caps or small caps", which in CSS is letter-spacing of "0.05em to 0.12em".
**Sources:**
- Material Design 3, "Content design: Grammar and punctuation", Don't use caps blocks — https://m3.material.io/foundations/content-design/style-guide/grammar-and-punctuation
- GOV.UK, "Use the right tone", Writing to GOV.UK standards — https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/writing-guidelines/right-tone/
- Matthew Butterick, "All caps", Practical Typography — https://practicaltypography.com/all-caps.html
- Matthew Butterick, "Letterspacing", Practical Typography — https://practicaltypography.com/letterspacing.html
**Applies when:** any text styled uppercase, including headings, labels, buttons and legal or warning text.
