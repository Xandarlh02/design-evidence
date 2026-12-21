# Overlays evidence: dialogs and alerts

This file covers when a modal dialog or alert is justified, how to write its title and buttons, how many buttons to offer and in what order, how to guard destructive actions, and how dialogs are dismissed and made accessible. Sources are the Apple Human Interface Guidelines (alerts, modality, sheets), Material Design 3 dialog guidance, the W3C ARIA Authoring Practices Guide (APG), and Nielsen Norman Group articles. Every claim is labelled `standard` because each rests on at least one platform guideline (Apple HIG or Material 3); the NN/g and APG material cited alongside is practitioner or authoring guidance and adds no controlled study. Apple and Material disagree on the maximum number of buttons (EV-OVERLAY-006) and agree on button order (EV-OVERLAY-007).

## EV-OVERLAY-001: Interrupt with a dialog only for critical information or a required decision
**Strength:** standard
**Claim:** Use a modal dialog or alert only when people must receive critical information or make a decision before they can continue. Present low- or medium-priority and purely informational messages in the flow of the page or in a non-blocking component such as a snackbar.
**Evidence:** Apple's HIG says "Use alerts sparingly" and warns that people dislike an alert that is "informative, but not actionable", suggesting an in-context indicator instead. Material 3 calls dialogs "purposefully interruptive", says not to use them for "low- or medium-priority information" and to use a snackbar instead; its accessibility guidance adds that dialogs disrupt screen reader users and should be reserved for critical information. NN/g lists the costs of modal dialogs (lost context, an extra goal of dismissing the dialog, hidden background content) and concludes they become problematic when used for noncritical activities. Apple and Material agree. Passive status indicators are EV-STATE-012; snackbars are EV-OVERLAY-021.
**Sources:**
- Apple, "Alerts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/alerts
- Google, "Dialogs: Guidelines", Material Design 3 — https://m3.material.io/components/dialogs/guidelines
- Google, "Dialogs: Accessibility", Material Design 3 — https://m3.material.io/components/dialogs/accessibility
- Nielsen Norman Group, Therese Fessenden, "Modal & Nonmodal Dialogs: When (& When Not) to Use Them", 2017 — https://www.nngroup.com/articles/modal-nonmodal-dialog/
**Applies when:** deciding whether any message should be presented modally; Apple guidance targets Apple platforms, Material guidance targets Android and web.

## EV-OVERLAY-002: Do not open a dialog at launch or for content unrelated to the current task
**Strength:** standard
**Claim:** Avoid presenting an alert or modal the moment an app or page opens, and do not use a modal for promotional or nonessential content unrelated to what the person is doing, such as newsletter sign-ups. If something must be communicated at start-up, make it discoverable within the interface instead.
**Evidence:** Apple says "Avoid showing an alert when your app starts"; for start-up problems such as a missing network connection it suggests cached or placeholder data with a nonintrusive label. NN/g's guidelines say not to use modal dialogs for nonessential information unrelated to the current flow, report hearing "visceral disdain" in a usability study for newsletter sign-up modals, and criticise one that appeared "within the first 3 seconds" of landing; NN/g also advises against unwarranted modals inside high-stakes flows such as checkout.
**Sources:**
- Apple, "Alerts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/alerts
- Nielsen Norman Group, Therese Fessenden, "Modal & Nonmodal Dialogs: When (& When Not) to Use Them", 2017 — https://www.nngroup.com/articles/modal-nonmodal-dialog/
**Applies when:** app launch, page load and multi-step flows such as checkout, on any platform.
**Exception:** see EV-ONBOARD-006 for launch-time permission requests.

## EV-OVERLAY-003: Confirm only uncommon, consequential actions that cannot be undone; prefer undo
**Strength:** standard
**Claim:** Ask for confirmation before actions with serious consequences, especially ones that cannot be undone, but not for routine or easily reversed actions; where possible provide undo instead of a confirmation. Reserve heavier confirmations, such as typing a word, for the rarest and most dangerous operations.
**Evidence:** Apple says "Avoid displaying alerts for common, undoable actions, even when they’re destructive", while an uncommon destructive action that cannot be undone warrants an alert in case it was triggered by accident. NN/g's confirmation-dialog guidelines say to confirm actions with serious consequences, not to confirm routine actions because over-use teaches people to click through without reading, and to go to great lengths to provide undo; for particularly dangerous operations NN/g suggests a nonstandard response such as typing a word, kept rare so it does not become automatic. This refines EV-HEUR-005 (error prevention); destructive buttons and menu items are EV-CTRL-004 and EV-CTRL-025.
**Sources:**
- Apple, "Alerts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/alerts
- Nielsen Norman Group, Jakob Nielsen, "Confirmation Dialogs Can Prevent User Errors — If Not Overused", 2018 — https://www.nngroup.com/articles/confirmation-dialog/
**Applies when:** delete, overwrite, send, purchase and other committing actions in any interface.

## EV-OVERLAY-004: Write a short, specific dialog title; never "Are you sure?" or "Error"
**Strength:** standard
**Claim:** Give a dialog a brief title that states the specific situation or question, and restate what will happen to which item and whether it can be undone, without pressuring the choice. Avoid vague titles ("Are you sure?", "Error", error codes), apologies and alarm, and keep the text short enough that the dialog does not scroll.
**Evidence:** Apple asks for a title that "clearly and succinctly describes the situation", warns against titles such as "Error" or "Error 329347 occurred" and against titles "that wrap to more than two lines", and advises avoiding alerts that scroll. Material 3 says headlines should avoid apologies, alarm ("Warning!") and ambiguity ("Are you sure?"), that most dialog content should avoid scrolling, and that on Android a headline should fit "within four lines" when text size is increased to 200%; its style guide says "Tell users what will happen if they take an action and how they can undo it" without trying to "influence a user's decision". NN/g says "Be specific and inform users about the consequence of their action. Do not ask Are you sure you want to do this? Instead, explain what this is", because a bare "Are you sure?" invites an automatic yes. Error-copy tone is EV-WRITE-009.
**Sources:**
- Apple, "Alerts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/alerts
- Google, "Dialogs: Guidelines", Material Design 3 — https://m3.material.io/components/dialogs/guidelines
- Google, "Dialogs: Accessibility", Material Design 3 — https://m3.material.io/components/dialogs/accessibility
- Material Design 3, "Content design: UX writing best practices", Explain consequences — https://m3.material.io/foundations/content-design/style-guide/ux-writing-best-practices
- Nielsen Norman Group, Jakob Nielsen, "Confirmation Dialogs Can Prevent User Errors — If Not Overused", 2018 — https://www.nngroup.com/articles/confirmation-dialog/
**Applies when:** alerts, confirmation dialogs and error dialogs on any platform.

## EV-OVERLAY-005: Label dialog buttons with the action they perform, not Yes/No or OK
**Strength:** standard
**Claim:** Title each dialog button with a short verb or verb phrase that names its result, such as "Delete" and "Keep file". Reserve "OK" for purely informational alerts, avoid "Yes" and "No", and title the cancelling button "Cancel".
**Evidence:** Apple says "Aim for a one- or two-word title that describes the result of selecting the button", and "Avoid using OK as the default button title unless the alert is purely informational", since "A specific button title like "Erase," "Convert," "Clear," or "Delete" helps people understand the action they're taking"; "In informational alerts only, you can use "OK" for acceptance, avoiding "Yes" and "No." Always use "Cancel" to title a button that cancels the alert's action." NN/g says "Instead of Yes/No answers, provide response options that summarize what will happen for each possible response", for example "Delete file and Keep file". Material 3 asks that a full-screen dialog's confirming action say what happens next, like Send or Create, and to avoid "vague terms like Done, OK, or Close". This applies EV-FORM-014 to dialogs; general button wording is EV-CTRL-003 and destructive buttons EV-CTRL-004.
**Sources:**
- Apple, "Alerts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/alerts
- Nielsen Norman Group, Jakob Nielsen, "Confirmation Dialogs Can Prevent User Errors — If Not Overused", 2018 — https://www.nngroup.com/articles/confirmation-dialog/
- Google, "Dialogs: Guidelines", Material Design 3 — https://m3.material.io/components/dialogs/guidelines
**Applies when:** every button in an alert, confirmation or full-screen dialog: Apple platforms per the HIG; Android and web per Material.
**Exception:** Purely informational alerts with a single acknowledgement button may use "OK" (Apple) or a single acknowledgement action (Material).

## EV-OVERLAY-006: Apple and Material disagree on the maximum number of dialog buttons
**Strength:** standard
**Claim:** Apple alerts may carry up to three buttons; Material 3 dialogs should carry at most two, one confirming and one dismissing, or a single acknowledgement. Material allows a single button only for acknowledgement; Apple says a single default button should be titled Done, not Cancel. Follow the limit of the platform you are designing for.
**Evidence:** Apple's alerts page says alerts on all platforms display "a title, optional informative text, and up to three buttons", and that a single button that is also the default should be titled Done, not Cancel. Material 3 says "Dialogs should contain a maximum of two actions", that a single action "must be an acknowledgement action", and that a third action such as Learn more is not recommended because it navigates away and leaves the dialog task unfinished. The platforms disagree on the count; on iOS, choices related to an action the person started belong in an action sheet (EV-OVERLAY-019).
**Sources:**
- Apple, "Alerts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/alerts
- Google, "Dialogs: Guidelines", Material Design 3 — https://m3.material.io/components/dialogs/guidelines
**Applies when:** alerts on Apple platforms (Apple limit); dialogs on Android and web per Material (Material limit).

## EV-OVERLAY-007: Put the confirming button on the trailing side and Cancel on the leading side
**Strength:** standard
**Claim:** In a row of dialog buttons, place the confirming or most likely choice at the trailing edge and the cancelling choice on the leading side; when buttons are stacked, put the confirming choice on top. Apple and Material agree on this order, and Material mirrors it for right-to-left languages.
**Evidence:** Apple says to place the button people are most likely to choose "on the trailing side in a row of buttons or at the top in a stack of buttons", with Cancel "typically on the leading side of a row or at the bottom of a stack". Material 3 says "The confirmation button is always closest to the edge", that dismissive actions go to the left of confirming actions, that in stacked layouts "Confirming actions appear above dismissive actions", and that in right-to-left languages the confirmation button aligns to the left edge. Apple's iOS action sheet is the exception, with destructive choices at the top and Cancel at the bottom (EV-OVERLAY-019).
**Sources:**
- Apple, "Alerts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/alerts
- Google, "Dialogs: Guidelines", Material Design 3 — https://m3.material.io/components/dialogs/guidelines
**Applies when:** two-button alerts and dialogs on Apple platforms, Android and web.

## EV-OVERLAY-008: Avoid a default button in a destructive confirmation
**Strength:** standard
**Claim:** In a dialog that confirms a dangerous action, do not make the destructive or "Yes" option the default response; on the web, consider placing initial focus on the least destructive control. Reserve destructive styling for a destructive outcome the person did not deliberately choose.
**Evidence:** Apple says not to make Cancel the default and, "If you want to encourage people to read an alert and not just automatically press Return to dismiss it, avoid making any button the default button"; it applies the destructive style only to a destructive action "people didn’t deliberately choose", not to one such as Empty Trash that carries out the person's own intent. NN/g says "Avoid giving confirmation dialogs a default Yes answer" and that it is probably best to have no default at all. The APG modal dialog pattern says that for a final step that is not easily reversible "it may be advisable to set focus on the least destructive action". Destructive button styling and roles are EV-CTRL-004.
**Sources:**
- Apple, "Alerts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/alerts
- Nielsen Norman Group, Jakob Nielsen, "Confirmation Dialogs Can Prevent User Errors — If Not Overused", 2018 — https://www.nngroup.com/articles/confirmation-dialog/
- W3C WAI, "Dialog (Modal) Pattern", ARIA Authoring Practices Guide — https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
**Applies when:** confirmations of delete, erase, overwrite, payment and other irreversible actions.

## EV-OVERLAY-009: Offer a safe way out of any dialog that proposes an action: a Cancel button and the Escape key
**Strength:** standard
**Claim:** Give every dialog that proposes an action a visible way to close it without acting, such as a Cancel or close button that is never disabled, plus the platform's quick-cancel route such as the Escape key on a keyboard. A dialog with a single acknowledgement button is the exception.
**Evidence:** Apple says that when there is a destructive action, include a Cancel button "to give people a clear, safe way to avoid the action", and supports cancelling with Escape or Command-Period on an attached keyboard. Material 3 says "Dismissive actions are never disabled" and maps Escape to closing the dialog. The APG modal dialog pattern maps Escape to close and strongly recommends that every dialog's tab sequence include a visible button that closes it. An Escape route also satisfies the no-keyboard-trap requirement in EV-A11Y-007.
**Sources:**
- Apple, "Alerts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/alerts
- Google, "Dialogs: Guidelines", Material Design 3 — https://m3.material.io/components/dialogs/guidelines
- Google, "Dialogs: Accessibility", Material Design 3 — https://m3.material.io/components/dialogs/accessibility
- W3C WAI, "Dialog (Modal) Pattern", ARIA Authoring Practices Guide — https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
**Applies when:** all alerts and modal dialogs, on every platform.

## EV-OVERLAY-010: On the web, give modal dialogs dialog semantics and manage focus in and back out
**Strength:** standard
**Claim:** Mark a web dialog container with role `dialog` (or `alertdialog` for a brief, urgent message that needs a response; Material goes further and gives every basic dialog the alert dialog role on the web), `aria-modal="true"` and an accessible name from its visible title. Move focus inside when it opens, keep Tab and Shift+Tab cycling within it, and return focus to the control that opened it when it closes. Initial focus usually goes to the first interactive element, but long or structured content may warrant focusing a static element at the top.
**Evidence:** The APG modal dialog pattern says windows under a modal dialog are inert, focus moves into the dialog on open, Tab wraps from the last to the first tabbable element, focus returns to the invoking element on close unless that element no longer exists, and the container has role dialog, aria-modal true and either aria-labelledby or aria-label; for long content it advises focusing a static element at the top so the beginning does not scroll out of view. Material 3 says focus "should automatically land on the first interactive element", Tab cycles through the dialog, the dialog's label is typically its headline, and on web basic dialogs should have the alert dialog role. The APG alert dialog pattern describes that role as a modal dialog that "interrupts the user's workflow to communicate an important message and acquire a response". Focus management for overlays and panes on all platforms, including where Apple and Material differ, is EV-A11Y-024.
**Sources:**
- W3C WAI, "Dialog (Modal) Pattern", ARIA Authoring Practices Guide — https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
- W3C WAI, "Alert and Message Dialogs Pattern", ARIA Authoring Practices Guide — https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/
- Google, "Dialogs: Accessibility", Material Design 3 — https://m3.material.io/components/dialogs/accessibility
**Applies when:** modal dialogs and alert dialogs built in HTML.

## EV-OVERLAY-011: Confirm before a dismiss gesture or Close discards unsaved work
**Strength:** standard
**Claim:** If closing a dialog or sheet would lose content the person entered, ask before discarding it and offer a way to save or keep editing. Do not add a confirmation when nothing would be lost.
**Evidence:** Apple's modality guidance says that if closing a modal view "could result in the loss of user-generated content", explain the situation and give people ways to resolve it, for example an action sheet with a save option; Apple's sheets guidance applies the same rule when someone starts swiping a sheet away with unsaved changes. Material 3 says that when a full-screen dialog is dismissed with unsaved changes, a basic dialog should confirm that the changes will be discarded, and that the confirming action itself should not trigger an extra dialog unless it fails. Apple and Material agree.
**Sources:**
- Apple, "Modality", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/modality
- Apple, "Sheets", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sheets
- Google, "Dialogs: Guidelines", Material Design 3 — https://m3.material.io/components/dialogs/guidelines
**Applies when:** editing dialogs, compose sheets and full-screen dialogs that hold unsaved input.
