# Controls evidence: selection controls

This file covers controls that set a value or state rather than trigger an action: choosing between checkboxes, radio buttons and switches, when a selection takes effect, where switches belong on each platform, how to label binary controls, default selections, radio layout, mixed checkbox states, segmented controls and connected button groups, sliders and steppers, and chips. Sources are the Apple Human Interface Guidelines, Material Design 3, WCAG 2.2, the GOV.UK Design System and NN/g. Every claim is labelled `standard` because each rests on Apple or Material guidance or a WCAG success criterion; the NN/g and GOV.UK guidance cited alongside is practitioner convention. Several claims record disagreements, between the platforms or between a platform and GOV.UK or NN/g, without choosing a side. Contrast for control boundaries and states is covered by EV-A11Y-003 and colour-only signalling by EV-A11Y-004; target sizes by EV-A11Y-009 to EV-A11Y-011.

## EV-CTRL-009: Choose the control by the selection rule: radios for exactly one, checkboxes for any number, a switch or single checkbox for one on/off setting
**Strength:** standard
**Claim:** Use radio buttons when the user must pick exactly one of several mutually exclusive options, checkboxes when they may pick any number including none, and a single checkbox or a switch for one setting that is on or off. Do not use selection controls as action buttons, and do not use a switch to choose between two opposing options such as list view and map view.
**Evidence:** NN/g states the long-standing rule: radio buttons are for "two or more options that are mutually exclusive and the user must select exactly one choice", checkboxes let the user "select any number of choices, including zero, one, or several", and "A stand-alone checkbox is used for a single option"; it also says to use both "only to change settings, not as action buttons". Material's checkbox and switch guidelines assign checkboxes to multiple related options, radio buttons to a single option and switches to "standalone or more verbose options in a list, like settings"; they add "A switch can't replace a button" and "Avoid using switches to toggle between opposing options", directing those to a connected button group. Apple says to "Prefer a set of radio buttons to present mutually exclusive options" and to use checkboxes when people can choose several, and that a toggle "always lets people manage the state of something", so choosing from a list needs a different component.
**Sources:**
- Nielsen Norman Group, Jakob Nielsen, "Checkboxes vs. Radio Buttons", 2004 — https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/
- Material Design 3, "Checkbox: Guidelines" — https://m3.material.io/components/checkbox/guidelines
- Material Design 3, "Switch: Guidelines" — https://m3.material.io/components/switch/guidelines
- Apple, "Human Interface Guidelines: Toggles" — https://developer.apple.com/design/human-interface-guidelines/toggles
**Applies when:** any form or settings screen. Apple's radio button and checkbox guidance sits in its macOS section; Material's applies to Android and web.

## EV-CTRL-010: Switches take effect immediately; for checkboxes and radios, NN/g waits for submit while Material acts at once
**Strength:** standard
**Claim:** A switch must apply its change immediately, with no Save or Submit step. If the change cannot be immediate, or the setting sits in a form that has a submit button, use a checkbox or radio buttons instead. For checkboxes and radio buttons the sources differ: NN/g says the change should not take effect until the user presses the command button, whereas Material says an on/off checkbox acts immediately and radio buttons take effect immediately unless they sit in a dialog or page that must be saved.
**Evidence:** NN/g's toggle guidelines: switches "should take immediate effect and should not require the user to click Save or Submit", toggles should not be mixed into long forms that need a Submit button, and designers should "Separate controls that produce instant results from those that require clicking a command button." Material's switch guidelines agree: "The effects of a switch should start immediately, without needing to save", and "Avoid using a switch to select multiple options that require people to save." NN/g's checkbox article says changed settings "should not take effect until the user clicks the command button". Material's checkbox guidelines say "If used to turn something on or off, the action should be immediately executed", and its radio guidelines say "Radio buttons should take effect immediately, unless they're in a dialog or page that needs to be saved".
**Sources:**
- Nielsen Norman Group, Alita Kendrick, "Toggle-Switch Guidelines", 2018 — https://www.nngroup.com/articles/toggle-switch-guidelines/
- Nielsen Norman Group, Jakob Nielsen, "Checkboxes vs. Radio Buttons", 2004 — https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/
- Material Design 3, "Switch: Guidelines" — https://m3.material.io/components/switch/guidelines
- Material Design 3, "Checkbox: Guidelines" — https://m3.material.io/components/checkbox/guidelines
- Material Design 3, "Radio button: Guidelines" — https://m3.material.io/components/radio-button/guidelines
**Applies when:** settings screens and forms that contain binary or single-choice controls, on any platform.

## EV-CTRL-011: Place switches where the platform expects them and show their state with more than colour
**Strength:** standard
**Claim:** On iOS and iPadOS, use the switch style only in list rows; elsewhere use a button that toggles. On macOS, prefer a checkbox for a single on/off setting and keep switches for settings that deserve emphasis. Material uses switches for settings on mobile and lists checkboxes for on/off on desktop. On every platform, the on and off states must differ in more than colour.
**Evidence:** Apple: "Use the switch toggle style only in a list row" and, "Outside of a list, use a button that behaves like a toggle, not a switch"; on macOS, "Prefer a switch for settings that you want to emphasize", "In general, don’t replace a checkbox with a switch", and "To present a single setting that can be on or off, prefer a checkbox." Apple also says "Avoid relying solely on different colors to communicate state". Material notes "Switches are commonly used on mobile to turn settings on or off" and lists "Turn an item on or off in a desktop environment" as a checkbox use; its switch shows the on state with "a larger handle size", and its toggle icon buttons must show selection "through at least two properties, rather than just color." NN/g advises a high-contrast colour for the state change and, if state words are used, both Off and On on either side of the switch.
**Sources:**
- Apple, "Human Interface Guidelines: Toggles" — https://developer.apple.com/design/human-interface-guidelines/toggles
- Material Design 3, "Switch: Guidelines" — https://m3.material.io/components/switch/guidelines
- Material Design 3, "Checkbox: Guidelines" — https://m3.material.io/components/checkbox/guidelines
- Material Design 3, "Icon buttons: Guidelines" — https://m3.material.io/components/icon-buttons/guidelines
- Nielsen Norman Group, Alita Kendrick, "Toggle-Switch Guidelines", 2018 — https://www.nngroup.com/articles/toggle-switch-guidelines/
**Applies when:** any binary setting. Placement rules are platform-specific (iOS/iPadOS, macOS, Android and web per Material); the more-than-colour rule applies everywhere (see EV-A11Y-004).

## EV-CTRL-012: Label a switch or checkbox with what the "on" state does, in positive words
**Strength:** standard
**Claim:** Give every switch and checkbox a short, adjacent label that names what is true when it is on. Avoid questions, neutral wording and negations such as "Don't send me more email"; if one label cannot make both states clear, use a pair of labelled radio buttons instead.
**Evidence:** Material: "Switches should always be paired with an inline label", and "A label should describe what the control does when the switch is on"; label text should not be placed inside the switch. NN/g's toggle guidelines say labels "should describe what the control will do when the switch is on; they should not be neutral or ambiguous", suggest testing a label by appending "on/off", and advise against phrasing labels as questions. NN/g's checkbox article asks for "positive and active wording" and labels that tell users what happens both when a box is checked and when it is left unchecked, otherwise two radio buttons. Apple likewise allows a pair of radio buttons where "a single checkbox doesn’t clearly communicate the opposing states". Material's filter-chip guidance also says to avoid negative phrases.
**Sources:**
- Material Design 3, "Switch: Guidelines" — https://m3.material.io/components/switch/guidelines
- Nielsen Norman Group, Alita Kendrick, "Toggle-Switch Guidelines", 2018 — https://www.nngroup.com/articles/toggle-switch-guidelines/
- Nielsen Norman Group, Jakob Nielsen, "Checkboxes vs. Radio Buttons", 2004 — https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/
- Apple, "Human Interface Guidelines: Toggles" — https://developer.apple.com/design/human-interface-guidelines/toggles
- Material Design 3, "Chips: Guidelines" — https://m3.material.io/components/chips/guidelines
**Applies when:** any switch, checkbox or toggle with a text label.
**Exception:** Apple says an iOS switch in a list row needs no separate label because the row content supplies the context.

## EV-CTRL-013: Preselect sensible defaults for settings; for questions, sources disagree on preselecting radios
**Strength:** standard
**Claim:** For a setting, preselect the option most people want. For a question the user must answer, GOV.UK says not to preselect any radio option, while NN/g and Material's radio guidelines say a radio group should always have one option selected; Material's own accessibility page allows a group to start with none. Whichever applies, offer an explicit "None" or "Not applicable" option where opting out is valid, and leave opt-in checkboxes unticked.
**Evidence:** NN/g: "Always offer a default selection for radio button lists", plus a "None" option when users may want to refrain; for a marketing opt-in checkbox it recommends "leave the checkbox blank by default". Material's radio guidelines: "Radio buttons should always have one option pre-selected"; its radio accessibility page says "A radio group can start with one radio button selected, or none selected" and recommends a Not applicable option or a Clear selection control. GOV.UK: "Do not pre-select radio options" because users are then more likely to miss the question or "submit the wrong answer"; its select guidance allows a preselected option for settings but not for questions "in case it influences users’ answers". Apple's pop-up button guidance says "Provide a useful default selection."
**Sources:**
- Nielsen Norman Group, Jakob Nielsen, "Checkboxes vs. Radio Buttons", 2004 — https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/
- Material Design 3, "Radio button: Guidelines" — https://m3.material.io/components/radio-button/guidelines
- Material Design 3, "Radio button: Accessibility" — https://m3.material.io/components/radio-button/accessibility
- GOV.UK Design System, "Radios" — https://design-system.service.gov.uk/components/radios/
- GOV.UK Design System, "Select" — https://design-system.service.gov.uk/components/select/
- Apple, "Human Interface Guidelines: Pop-up buttons" — https://developer.apple.com/design/human-interface-guidelines/pop-up-buttons
**Applies when:** radio groups, select menus and pop-up buttons in settings and forms.

## EV-CTRL-014: Use radio buttons for up to about five options, stacked vertically, with the label as part of the target
**Strength:** standard
**Claim:** Show radio buttons when there are about five options or fewer, one per line, and let a tap or click on the label select the option. Beyond about five options, Apple and Material suggest a pop-up or drop-down menu, accepting that it hides the options and adds steps. Lay radios out horizontally only for two short options.
**Evidence:** Material: "Use radio buttons when there are five or fewer options"; a drop-down menu saves space but drop-downs "require additional steps for a person"; "Avoid using horizontal radio button lists"; and a radio is selected by tapping "either the radio button icon or the label", as is a checkbox per its accessibility page. Apple's macOS guidance says radio buttons are "Typically displayed in groups of two to five" and "If you need to present more than about five options, consider using a component like a pop-up button instead." NN/g: "Lay out your lists vertically, with one choice per line", prefer radio buttons to drop-downs because visible options lower cognitive load, and make the label clickable since a bigger target is faster to hit. GOV.UK allows inline radios only when "the question only has two options" and "both options are short".
**Sources:**
- Material Design 3, "Radio button: Guidelines" — https://m3.material.io/components/radio-button/guidelines
- Material Design 3, "Checkbox: Accessibility" — https://m3.material.io/components/checkbox/accessibility
- Apple, "Human Interface Guidelines: Toggles" — https://developer.apple.com/design/human-interface-guidelines/toggles
- Nielsen Norman Group, Jakob Nielsen, "Checkboxes vs. Radio Buttons", 2004 — https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/
- GOV.UK Design System, "Radios" — https://design-system.service.gov.uk/components/radios/
**Applies when:** single-choice questions and settings on web, Android and macOS (iOS has no radio button control in the Apple guidance read).

## EV-CTRL-015: A parent checkbox shows a mixed state when only some of its children are checked
**Strength:** standard
**Claim:** When one checkbox controls a group of subordinate checkboxes, show it as checked when all children are checked, unchecked when none are, and mixed (indeterminate) when only some are. Checking the mixed parent checks every child. Use indentation to show the hierarchy, and use checkboxes rather than switches for it.
**Evidence:** Apple's macOS checkbox guidance describes a checkbox that "can contain a dash when the button’s state is mixed", says to "show a mixed state when the subordinate checkboxes have different states", and recommends "a checkbox instead of a switch if you need to present a hierarchy of settings", using alignment and indentation to show dependencies. Material's checkbox guidelines set the same parent-child rules: checking the parent checks all children, unchecking it unchecks them, and partial selection makes the parent indeterminate; "Checking an indeterminate checkbox checks all child items."
**Sources:**
- Apple, "Human Interface Guidelines: Toggles" — https://developer.apple.com/design/human-interface-guidelines/toggles
- Material Design 3, "Checkbox: Guidelines" — https://m3.material.io/components/checkbox/guidelines
**Applies when:** "select all" checkboxes and nested settings lists on macOS, Android and web.

## EV-CTRL-016: Keep segmented controls to about five segments of one content type (Material now prefers connected button groups)
**Strength:** standard
**Claim:** Use a segmented control for a small set of closely related choices or views: Apple says no more than about five segments on iPhone and five to seven in a wide interface; Material says two to five. In one control, use either text or icons, not a mix, keep labels short and of similar length, and do not mix segments that perform actions with segments that show a selection. Material's expressive update replaces segmented buttons with connected button groups, which are only for options that can be selected.
**Evidence:** Apple: "Aim for no more than about five to seven segments in a wide interface and no more than about five segments on iPhone"; "Prefer using either text or images — not a mix of both"; "Use nouns or noun phrases for segment labels"; and "Keep control types consistent within a single segmented control". On iOS, a segmented control switches closely related subviews, and a tab bar handles separate sections. Material: "Segmented buttons can have 2-5 segments", with chips suggested for more; "Avoid mixing icon-only labels with text labels"; "Don’t allow segments to wrap onto a new line". Material notes that segmented buttons "are no longer recommended in the Material 3 expressive update" in favour of the connected button group, which is for "single or multi-select patterns that use toggle buttons"; "Avoid using a connected group when none of the buttons can be toggled."
**Sources:**
- Apple, "Human Interface Guidelines: Segmented controls" — https://developer.apple.com/design/human-interface-guidelines/segmented-controls
- Material Design 3, "Segmented buttons: Guidelines" — https://m3.material.io/components/segmented-buttons/guidelines
- Material Design 3, "Button groups: Guidelines" — https://m3.material.io/components/button-groups/guidelines
**Applies when:** view switchers, filters and small single- or multi-choice sets on Apple platforms and on Android and web per Material.

## EV-CTRL-017: Sliders and steppers give immediate feedback, run minimum to maximum in reading direction, and offer exact entry
**Strength:** standard
**Claim:** A slider should show the effect of its value while it moves, with the minimum on the leading side. Where exact values matter or the range is wide, pair the slider or stepper with a text field that stays in sync, and on the web make sure the value can be set without dragging, by tapping the track or typing. A stepper must sit next to a visible value.
**Evidence:** Apple: people expect "minimum values on the leading side and maximum values on the trailing side" for horizontal sliders; "Consider supplementing a slider with a corresponding text field and stepper"; on macOS, "Consider giving live feedback as the value of a slider changes." For steppers: "Make the value that a stepper affects obvious" and "Consider pairing a stepper with a text field when large value changes are likely." Material: "Changes made with sliders must take effect immediately"; a separate text field can show the value, the two "should automatically update to match each other", and people should be able to tab to it directly after the slider; arrow keys, Home and End adjust the value. WCAG 2.2 SC 2.5.7 Dragging Movements (Level AA) requires dragging functionality to be achievable "by a single pointer without dragging"; its Understanding document names clicking the track and an adjacent text input as acceptable alternatives for a slider. The general non-dragging requirement for all drag interactions is EV-RESP-023.
**Sources:**
- Apple, "Human Interface Guidelines: Sliders" — https://developer.apple.com/design/human-interface-guidelines/sliders
- Apple, "Human Interface Guidelines: Steppers" — https://developer.apple.com/design/human-interface-guidelines/steppers
- Material Design 3, "Sliders: Guidelines" — https://m3.material.io/components/sliders/guidelines
- Material Design 3, "Sliders: Accessibility" — https://m3.material.io/components/sliders/accessibility
- W3C, "Understanding Success Criterion 2.5.7: Dragging Movements", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html
**Applies when:** range inputs such as volume, price filters, ratings or quantities. WCAG 2.5.7 applies to web content; the Apple and Material guidance to their platforms.
**Exception:** WCAG 2.5.7 does not apply where dragging is essential or the dragging behaviour is supplied by the user agent and not modified by the author.

## EV-CTRL-018: In Material layouts, use chips for secondary choices and filters, with short noun labels and one selection behaviour per page
**Strength:** standard
**Claim:** Use buttons for primary actions and chips for secondary choices such as refining results. Write filter chips as short nouns naming what to include, keep labels to 20 characters or fewer, use chips in sets rather than alone, and make every chip set on a page behave the same way (all single-select or all multi-select). Keep chips 8dp apart with 48x48dp targets.
**Evidence:** Material's chip guidelines: "Use buttons for primary choices, like starting or ending tasks. Use chips for secondary choices, like refining results"; filter chips should use "nouns that describe the category to include" and "Avoid negative phrases like Exclude images"; "All chip sets on a page should be either single-select or multi-select"; "Avoid using filter chips to present only a single option"; labels "should be 20 characters or fewer"; and "Keep an 8dp gap between chips, and maintain 48x48dp target sizes." In the expressive update, Material replaces single-action assist and suggestion chips with extra-small buttons and keeps filter and input chips. Placing filter chips by a search field and search tokens are EV-SEARCH-008.
**Sources:**
- Material Design 3, "Chips: Guidelines" — https://m3.material.io/components/chips/guidelines
**Applies when:** filter bars, tag inputs and suggestion rows in Android and web interfaces that follow Material.
