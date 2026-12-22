# Controls evidence: buttons

This file covers how buttons signal importance and behaviour: emphasis levels, how many prominent buttons a screen can carry, label wording, destructive actions, accessible names for text and icon-only buttons, the floating action button, the disabled state, and pressed and in-progress feedback. Sources are the Apple Human Interface Guidelines, Material Design 3, WCAG 2.2 Understanding documents, the GOV.UK Design System and one NN/g article. Every claim is labelled `standard` because each rests on a platform guideline or a WCAG success criterion; supporting GOV.UK and NN/g guidance is practitioner convention and is cited alongside, not as the basis for the label. Where Apple and Material give different answers, the claim says so instead of picking one. Label specificity, the one-primary-action rule and target size are already covered by EV-FORM-014, EV-FORM-015 and EV-FORM-016; this file references them rather than restating them.

## EV-CTRL-001: Limit high-emphasis buttons: Material says one per screen, Apple allows one or two per view
**Strength:** standard
**Claim:** Give the most important action on a screen the highest-emphasis button style and step every other action down through medium- and low-emphasis styles. Material calls for a single prominent button per screen; Apple allows one or two prominent buttons per view. The platforms differ on the ceiling, and neither endorses more than two.
**Evidence:** Material's "All buttons" page sorts its 10 button types into high, medium and low emphasis and states "Each screen should contain a single prominent button for the primary action"; the Buttons guidelines add that the filled style "should be used sparingly, ideally for only one action on a page." Apple's Buttons page says to use a prominent style for the most likely action and to "Keep the number of prominent buttons to one or two per view", because too many prominent buttons increase cognitive load. EV-FORM-015 records the same one-primary rule from GOV.UK; this claim adds the two platform positions.
**Sources:**
- Material Design 3, "All buttons" — https://m3.material.io/components/all-buttons
- Material Design 3, "Buttons: Guidelines" — https://m3.material.io/components/buttons/guidelines
- Apple, "Human Interface Guidelines: Buttons" — https://developer.apple.com/design/human-interface-guidelines/buttons
**Applies when:** any screen or view that shows more than one button. The Material position applies to Android and web per Material; the Apple position applies to apps on Apple platforms.

## EV-CTRL-002: Apple says use style, not size, to mark the preferred option; Material also allows size
**Strength:** standard
**Claim:** When several options are offered as adjacent buttons, Apple says to keep them the same size and mark the preferred one with a more prominent style. Material allows size, as well as colour and shape, to signal the primary action in button groups and icon-button sets. The platforms disagree on size as an emphasis cue; both agree that buttons of equal importance share one size.
**Evidence:** Apple: "Use style — not size — to visually distinguish the preferred choice among multiple options", warning that two buttons of different sizes placed near each other "can make the interface look confusing and inconsistent." Material's Buttons guidelines state that in a button group "Buttons with primary actions should have a higher visual emphasis through size, color, or shape", and the icon-button guidelines say the main action should be most prominent "whether through color or size", while "When buttons have a similar importance, they should be the same size." Material's button-group guidelines restrict mixed sizes: "Only use multiple sizes in a group for hero moments".
**Sources:**
- Apple, "Human Interface Guidelines: Buttons" — https://developer.apple.com/design/human-interface-guidelines/buttons
- Material Design 3, "Buttons: Guidelines" — https://m3.material.io/components/buttons/guidelines
- Material Design 3, "Icon buttons: Guidelines" — https://m3.material.io/components/icon-buttons/guidelines
- Material Design 3, "Button groups: Guidelines" — https://m3.material.io/components/button-groups/guidelines
**Applies when:** two or more buttons placed side by side as a set of choices. Apple's rule applies to apps on Apple platforms; Material's to Android and web per Material.

## EV-CTRL-003: Label buttons with a short verb phrase and keep the whole label visible
**Strength:** standard
**Claim:** Write button labels as a few words, preferably starting with a verb, that say what the button does, and keep the whole label visible. Capitalisation follows the platform (Apple title case, Material sentence case); that disagreement is recorded in EV-WRITE-001.
**Evidence:** Apple's Buttons page says to "write a few words that succinctly describe what the button does" and, "Using title-style capitalization, consider starting the label with a verb", giving “Add to Cart” as the example. Material's Buttons guidelines say label text "should be very brief, ideally 1–3 words" and "Don't truncate or wrap label text." Material's button accessibility page adds that on Android a label should fit "within two lines after the text size is increased to 200%". EV-FORM-014 covers making the wording specific to the outcome, and EV-OVERLAY-005 the labels of dialog buttons.
**Sources:**
- Apple, "Human Interface Guidelines: Buttons" — https://developer.apple.com/design/human-interface-guidelines/buttons
- Material Design 3, "Buttons: Guidelines" — https://m3.material.io/components/buttons/guidelines
- Material Design 3, "Buttons: Accessibility" — https://m3.material.io/components/buttons/accessibility
**Applies when:** any button with a text label, on any platform.

## EV-CTRL-004: Never make a destructive action the default button; mark it with more than red and confirm serious ones
**Strength:** standard
**Claim:** Do not give a destructive action the primary (default) role, even when it is the most likely choice. Use the platform's destructive styling, but make the label state what will happen rather than relying on red, and add a confirmation step before actions that cannot easily be undone. Material keeps destructive actions off the floating action button.
**Evidence:** Apple defines a destructive role whose button "uses the system red color" and says "Don’t assign the primary role to a button that performs a destructive action, even if that action is the most likely choice", because people sometimes choose a primary button "without reading it first." Material's FAB guidelines say "Don’t use FABs for minor, overflow, unclear, or destructive actions"; its icon-button guidelines do list deleting among actions suited to the high-emphasis filled style, so Material does not ban prominence for deletion outright. GOV.UK limits warning buttons to "actions with serious destructive consequences that cannot be easily undone", recommends an extra confirmation step, and says "Do not only rely on the red colour of a warning button". Colour-only signalling in general is covered by EV-A11Y-004; destructive menu items by EV-CTRL-025; when to confirm, and keeping a default button out of destructive confirmations, by EV-OVERLAY-003 and EV-OVERLAY-008.
**Sources:**
- Apple, "Human Interface Guidelines: Buttons" — https://developer.apple.com/design/human-interface-guidelines/buttons
- Material Design 3, "FAB: Guidelines" — https://m3.material.io/components/floating-action-button/guidelines
- Material Design 3, "Icon buttons: Guidelines" — https://m3.material.io/components/icon-buttons/guidelines
- GOV.UK Design System, "Button" — https://design-system.service.gov.uk/components/button/
**Applies when:** buttons that delete, discard, cancel a subscription or otherwise destroy data or state, on any platform.

## EV-CTRL-005: A button's accessible name must contain its visible label; icon-only buttons need a name that states the action
**Strength:** standard
**Claim:** When a button shows text, its accessible name must include that text, ideally at the start, so speech-input users can activate it by saying what they see. An icon-only button needs an accessible name that describes the action, not the icon, and on the web a tooltip that shows that name.
**Evidence:** WCAG 2.2 SC 2.5.3 Label in Name (Level A) requires that "the name contains the text that is presented visually" and notes "A best practice is to have the text of the label at the start of the name"; the Understanding document explains that a mismatch makes a spoken command such as "move to Password" fail and warns that `aria-label` overrides visible text. Material's button accessibility page says the label "should match the visible label text on the button". Material's icon-button accessibility page says the label "describes the action the button is executing, such as Add to favorites" and "On web, icon buttons should display a tooltip with an accessibility label"; its guidelines specify a tooltip "describing its action, rather than the name of the icon itself." Apple advises familiar icons for familiar actions and to "Consider using text when a short label communicates more clearly than an icon." EV-A11Y-013 covers the requirement to have an accessible name at all.
**Sources:**
- W3C, "Understanding Success Criterion 2.5.3: Label in Name", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html
- Material Design 3, "Buttons: Accessibility" — https://m3.material.io/components/buttons/accessibility
- Material Design 3, "Icon buttons: Accessibility" — https://m3.material.io/components/icon-buttons/accessibility
- Material Design 3, "Icon buttons: Guidelines" — https://m3.material.io/components/icon-buttons/guidelines
- Apple, "Human Interface Guidelines: Buttons" — https://developer.apple.com/design/human-interface-guidelines/buttons
**Applies when:** every button. Label in Name is a WCAG Level A requirement for web content; the tooltip guidance is Material's, for Android and web.
**Exception:** WCAG 2.5.3 does not apply where a component has no visible text label, and symbolic characters (such as "B" for Bold) are not treated as a label; their name should describe the function.

## EV-CTRL-006: In Material layouts, use at most one FAB per screen, for a constructive primary action, and remove it rather than disable it
**Strength:** standard
**Claim:** Reserve the floating action button for the single most important constructive action on a screen, such as create or compose. Show no more than one FAB or extended FAB per screen, do not use it for minor or destructive actions, and if its action is unavailable, remove the FAB instead of showing it disabled. Use the extended FAB when an icon alone would be ambiguous.
**Evidence:** Material: "Use a FAB for the most important action on a screen" and "Don't display multiple FABs on a single screen"; the extended FAB guidelines repeat that "only one extended FAB should be used per screen" and that it "can be effective where an icon alone is ambiguous", with a label of "1–2 words at most". Material's FAB accessibility page says "Don't disable the FAB. If the action represented in the FAB is unavailable, the FAB shouldn't appear." The FAB guidelines also note that FABs are not needed on every screen. The Apple Buttons page read for this claim describes no floating action button.
**Sources:**
- Material Design 3, "FAB: Guidelines" — https://m3.material.io/components/floating-action-button/guidelines
- Material Design 3, "Extended FAB: Guidelines" — https://m3.material.io/components/extended-fab/guidelines
- Material Design 3, "FAB: Accessibility" — https://m3.material.io/components/floating-action-button/accessibility
**Applies when:** Android and web interfaces that follow Material and use a floating action button.

## EV-CTRL-007: Use disabled buttons sparingly: Apple endorses disabling Continue until input is complete, GOV.UK advises avoiding them
**Strength:** standard
**Claim:** A disabled control is exempt from contrast requirements and usually cannot take focus, so people can miss it and it cannot explain itself. Apple suggests making a Next or Continue button available only after the required data is entered; GOV.UK advises avoiding disabled buttons unless research shows they help; Material says to remove an unavailable FAB rather than disable it. If you disable a control, make the reason discoverable.
**Evidence:** Apple's Entering data page: "make the button available only after people enter the data you require." GOV.UK: "Disabled buttons have poor contrast and can confuse some users, so avoid them if possible", and "Only use disabled buttons if research shows it makes the user interface easier to understand." Material's states guidance says "Disabled states don't need to meet Material's contrast requirements" and "Disabled components can’t be focused, dragged, or pressed". The WCAG 2.2 SC 1.4.11 Understanding document confirms that inactive components "are not required to meet contrast requirements", using as its example a submit button that "cannot be activated until all the required fields in the form are completed." NN/g's dropdown guidelines suggest a short help message on hover that explains why an option is disabled and how to enable it.
**Sources:**
- Apple, "Human Interface Guidelines: Entering data" — https://developer.apple.com/design/human-interface-guidelines/entering-data
- GOV.UK Design System, "Button" — https://design-system.service.gov.uk/components/button/
- Material Design 3, "States: Applying states" — https://m3.material.io/foundations/interaction/states/applying-states
- Material Design 3, "FAB: Accessibility" — https://m3.material.io/components/floating-action-button/accessibility
- W3C, "Understanding Success Criterion 1.4.11: Non-text Contrast", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- Nielsen Norman Group, Angie Li, "Dropdowns: Design Guidelines", 2017 — https://www.nngroup.com/articles/drop-down-menus/
**Applies when:** any button or control that is unavailable until a condition is met, especially form submit and Continue buttons.

## EV-CTRL-008: Give every button a pressed state and show progress in it when the action takes time
**Strength:** standard
**Claim:** Custom buttons need a visible pressed state so people know their input registered. When an action does not complete instantly, show progress in or near the button, ideally with a label that names what is happening, and, where people are found to send the same request twice, ignore the second click.
**Evidence:** Apple: "Always include a press state for a custom button. Without a press state, a button can feel unresponsive"; on iOS and iPadOS a button can show an activity indicator, and a label such as “Checkout” could change to “Checking out…” while it is visible. Material's states guidance says a pressed state "applies to all interactive components" and that pressed states "should be high-emphasis." GOV.UK reports that users double-click because of slow feedback, habit or tremors, which can send information twice, and advises telling users what is happening on slow connections, "for example, by showing a loading spinner", before enabling its prevent-double-click option.
**Sources:**
- Apple, "Human Interface Guidelines: Buttons" — https://developer.apple.com/design/human-interface-guidelines/buttons
- Material Design 3, "States: Applying states" — https://m3.material.io/foundations/interaction/states/applying-states
- GOV.UK Design System, "Button" — https://design-system.service.gov.uk/components/button/
**Applies when:** custom-styled buttons on any platform, and any button that triggers a network request or other delayed action.
