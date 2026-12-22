# Colour evidence: colour in practice

This file covers how to apply colour once contrast minimums are met: choosing colours by semantic role, pairing foreground and background roles, keeping one meaning per colour, restrained accent use, colour-blind-safe and culture-aware distinctions, Material's boundary-contrast rules, and colour derived from content. Sources are the Apple Human Interface Guidelines, Material Design 3, WCAG 2.2 Understanding documents and Nielsen Norman Group. Most claims are `standard` because they rest on platform guidelines or WCAG; NN/g material is cited as supporting practitioner guidance. Contrast thresholds themselves are in EV-A11Y-001 to EV-A11Y-004 and are not restated here.

## EV-COLOR-001: Choose colours by semantic role, never by their appearance
**Strength:** standard
**Claim:** Name and apply colours by what they are for (background, label, separator, primary action, error) rather than by hue or hex value, and do not borrow a role for a purpose it was not defined for. Custom components should map to the same set of roles as standard ones.
**Evidence:** Apple's dynamic system colours are each "semantically defined by its purpose, rather than its appearance or color values", and the HIG tells designers not to redefine those meanings, giving the examples of using the separator colour for text or a secondary label colour as a background. Material 3 describes colour roles as the "numbers" in a paint-by-number canvas: 26 standard roles are mapped to its components, and custom components "need to be properly mapped to this set of color roles". Material also says to apply roles rather than static or tonal-palette values, because fixed values break with light and dark themes and contrast controls.
**Sources:**
- Apple, "Color", Human Interface Guidelines, System colors — https://developer.apple.com/design/human-interface-guidelines/color
- Material Design 3, "Color roles" — https://m3.material.io/styles/color/roles
- Material Design 3, "Advanced customizations: Apply colors" — https://m3.material.io/styles/color/advanced/apply-colors
**Applies when:** defining a palette or design tokens for any product; the Apple API names apply to Apple platforms and the Material roles to Android and web per Material, but the role-based approach is the same on both.

## EV-COLOR-002: Put text and icons only on their paired "on" colour
**Strength:** standard
**Claim:** Use colours only in the foreground/background pairs the system defines (for example on-primary text on a primary fill), and never place text or icons on a container role without its matching "on" role. Improvised pairs can pass in one theme and fail in another.
**Evidence:** Material 3 builds its scheme on accessible pairings that "provide an accessible minimum 3:1 contrast", and states that roles starting with "on-" are guaranteed to have sufficient contrast with their parent role, while other role pairs may not meet its 4.5:1 (small text) and 3:1 (large text) requirements. Container roles are fill colours and "should not be used for text or icons". Material's own do/don't example shows buttons mapped to proper pairs staying legible as the contrast level changes, and improperly mapped buttons becoming illegible.
**Sources:**
- Material Design 3, "Color roles" — https://m3.material.io/styles/color/roles
- Material Design 3, "Advanced customizations: Apply colors" — https://m3.material.io/styles/color/advanced/apply-colors
**Applies when:** Android and web interfaces built on a Material-style role system, and any token system with paired foreground and background tokens.

## EV-COLOR-003: Give each colour one meaning across the whole product
**Strength:** standard
**Claim:** Once a colour signals something (interactive, warning, selected, a call to action), use it for that meaning everywhere and for nothing else. Do not style non-interactive text in the colour that marks interactive elements.
**Evidence:** Apple's HIG opens its best practices with "Avoid using the same color to mean different things", and gives the example that if the brand colour marks a borderless button as interactive, using a similar colour for non-interactive text is confusing. NN/g's colour guidance says that if bright blue marks calls to action on one screen it should mark them everywhere, and that a colour used for warnings on one screen should not mean something different elsewhere. NN/g presents this as practitioner guidance, not a measured result. This complements the general consistency heuristic in EV-HEUR-004.
**Sources:**
- Apple, "Color", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/color
- Nielsen Norman Group, Kelley Gordon, "Using Color to Enhance Your Design", 2021 — https://www.nngroup.com/articles/color-enhance-design/
**Applies when:** any interface that uses colour to mark status, interactivity or importance.

## EV-COLOR-004: Reserve the accent colour for primary actions and status
**Strength:** standard
**Claim:** Use the brand or accent colour sparingly, on the most important action and on status indicators, and keep the rest of the interface neutral. Colouring many controls dilutes the accent and makes labels harder to read.
**Evidence:** Apple's Branding page says using the brand colour too broadly "can overwhelm your interface and dilute its impact", and advises minimising it on controls in favour of primary actions or status indicators such as unread badges or the selected tab icon. The Color page tells designers to apply colour sparingly to Liquid Glass and to avoid colouring the background of multiple controls. Material 3 assigns its primary roles to "the most important elements", such as the FAB, and secondary and tertiary roles to elements needing less emphasis. NN/g suggests the 60-30-10 split, with the 10% accent reserved for what should stand out most, such as the primary call to action. See also EV-LAYOUT-003 on matching prominence to priority.
**Sources:**
- Apple, "Branding", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/branding
- Apple, "Color", Human Interface Guidelines, Liquid Glass color — https://developer.apple.com/design/human-interface-guidelines/color
- Material Design 3, "Color roles", Accent color roles — https://m3.material.io/styles/color/roles
- Nielsen Norman Group, Kelley Gordon, "Using Color to Enhance Your Design", 2021 — https://www.nngroup.com/articles/color-enhance-design/
**Applies when:** choosing where brand and accent colours appear on any screen.
**Exception:** Apple notes that in apps whose content and backgrounds are mostly monochrome, using the brand colour as the app accent colour can work well.

## EV-COLOR-005: Make colour pairs distinguishable by lightness, not hue alone
**Strength:** standard
**Claim:** When two colours must be told apart (status, chart series, valid and invalid), make them differ clearly in lightness as well as hue, and add a shape, icon or label whenever the user must recognise which specific colour is shown. Avoid relying on red-green or blue-orange hue differences.
**Evidence:** Apple's accessibility guidance notes that people who are colour blind "may have particular difficulty with pairings such as red-green and blue-orange", and recommends distinct shapes or icons in addition to colour, plus letting people customise colour schemes such as chart colours. The WCAG 2.2 Understanding document for SC 1.4.1 counts a lightness difference giving a contrast ratio of 3:1 or greater as an additional visual distinction, but states that if the user must identify a particular colour, such as a green valid outline against a red invalid one, an extra indicator is needed regardless of contrast. This refines, and does not replace, the colour-only rule in EV-A11Y-004.
**Sources:**
- Apple, "Accessibility", Human Interface Guidelines, Vision — https://developer.apple.com/design/human-interface-guidelines/accessibility
- W3C, "Understanding SC 1.4.1: Use of Color", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
**Applies when:** status colours, data visualisation, validation states, rating or availability badges, on web and native.

## EV-COLOR-006: Do not assume a colour carries the same meaning in every culture
**Strength:** standard
**Claim:** Do not depend on a colour's emotional or symbolic meaning to communicate; check the intended meaning with the target audience and back it with text or iconography.
**Evidence:** Apple's HIG notes that red communicates danger in some cultures but has positive connotations in others. Material 3 says some locales use red as a warning colour while others use green, and that white signifies purity in many western cultures but mourning in some eastern cultures. NN/g states there is "little real research" proving a universal effect of a colour on emotions, gives money (red in China, green in the USA) as an example, and recommends user testing if a design depends on a colour's interpretation.
**Sources:**
- Apple, "Color", Human Interface Guidelines, Inclusive color — https://developer.apple.com/design/human-interface-guidelines/color
- Material Design 3, "Icons: Applying icons", Cultural influence of colors and symbols — https://m3.material.io/styles/icons/applying-icons
- Nielsen Norman Group, Kelley Gordon, "Using Color to Enhance Your Design", 2021 — https://www.nngroup.com/articles/color-enhance-design/
**Applies when:** products with an international or culturally mixed audience, and any use of colour to signal good, bad, gain or loss.

## EV-COLOR-007: Give clustered controls a 3:1 container contrast; keep weak outlines for decoration (Material)
**Strength:** standard
**Claim:** When several buttons or chips sit together, give each container at least 3:1 contrast with the background so they can be told apart; a lone, prominent element such as a FAB does not need it. Use the stronger outline colour for boundaries that identify a control, and the weaker outline variant only for decorative dividers or where the content inside already provides contrast.
**Evidence:** Material 3's colour-contrast guidance says clustered elements "benefit from 3:1 contrast" between themselves and the background, while standalone components such as FABs are already distinguishable by prominence and do not need to meet that minimum. Its colour roles define outline for important boundaries such as a text field outline and outline variant for decorative elements such as dividers, and say not to use outline variant to define the visual boundary of targets; chips and buttons may use outline variant only when their icons and text meet 4.5:1. WCAG SC 1.4.11 likewise does not require a boundary for a control whose visible text or icon identifies it (see EV-A11Y-003), so Material's cluster rule is a platform practice beyond the WCAG minimum.
**Sources:**
- Material Design 3, "Designing: Color & contrast" — https://m3.material.io/foundations/designing/color-contrast
- Material Design 3, "Color roles", Outline — https://m3.material.io/styles/color/roles
- W3C, "Understanding SC 1.4.11: Non-text Contrast", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
**Applies when:** button groups, chip rows, segmented controls, outlined text fields and dividers on Android and web per Material.

## EV-COLOR-008: Derive colour from content only in bounded areas, and keep semantic colours fixed
**Strength:** standard
**Claim:** When colouring part of the interface from an image (album art, a poster, a photo), confine that colour to an area near its source, combine at most two colour schemes from different source types on a screen, and keep error, success and other semantic colours static. Adjust nearby interface colours when artwork changes so the interface neither overpowers nor disappears.
**Evidence:** Material 3 recommends keeping the source of content-based colour visible on screen, avoiding content colour where the content itself is not visible, and limiting a screen "to two color schemes from different source types". It warns against replacing semantic colours, such as a red error or green positive action, with content-based colour, and its error roles stay static in every dynamic scheme while still adapting to light and dark themes; extra semantic colours such as success can be defined as static colours. Apple's HIG notes that variations in artwork sometimes warrant changes to nearby colours, citing Maps switching to a dark scheme in satellite mode.
**Sources:**
- Material Design 3, "Advanced customizations: Apply colors" — https://m3.material.io/styles/color/advanced/apply-colors
- Material Design 3, "Advanced customizations: Define new colors" — https://m3.material.io/styles/color/advanced/define-new-colors
- Material Design 3, "Color roles", Error — https://m3.material.io/styles/color/roles
- Apple, "Color", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/color
**Applies when:** media, catalogue or gallery interfaces that tint controls or backgrounds from images; Material's dynamic-colour mechanics apply to Android and web per Material.
