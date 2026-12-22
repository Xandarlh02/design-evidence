# Overlays evidence: sheets and popovers

This file covers bottom sheets, side sheets, iOS sheets and action sheets, and popovers: when to use them, modal versus nonmodal presentation, stacking, dismissal, resizing, and how they adapt across window sizes. Non-modal overlays that must not hide keyboard focus (WCAG 2.4.11) are covered by EV-A11Y-021. Sources are the Apple Human Interface Guidelines (sheets, modality, popovers, action sheets), Material Design 3 bottom-sheet and side-sheet guidance, and Nielsen Norman Group's bottom-sheet guidelines. Every claim is labelled `standard` because each rests on a platform guideline; NN/g's observations from its own studies are cited as supporting practitioner evidence without published measurements. Where Apple and Material both speak to a question in this file, they agree.

## EV-OVERLAY-012: Use sheets for short, scoped tasks, not for complex flows or page-to-page navigation
**Strength:** standard
**Claim:** A sheet suits a brief task or extra detail closely tied to the current screen. Long, multi-step or browse-heavy content belongs in a full-screen view or its own page, and a sheet should not host a hierarchy that people navigate through.
**Evidence:** Apple describes a sheet as helping people "perform a scoped task that’s closely related to their current context", suggests alternatives for complex or prolonged flows, and in its modality guidance says "Aim to keep modal tasks simple, short, and streamlined" and to avoid a modal experience that feels like an app within your app. Material 3 recommends modal bottom sheets for menus and long lists of actions, and for more complex tasks on larger screens suggests "a non-transient surface such as a floating sheet". NN/g says bottom sheets should be used only for short interactions and writes: "We strongly recommend not using a bottom sheet to replace typical page-to-page user flows", citing a product-detail page opened in a sheet. Replacing menus and submenus with a bottom sheet on small screens is EV-CTRL-023.
**Sources:**
- Apple, "Sheets", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sheets
- Apple, "Modality", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/modality
- Google, "Bottom sheets: Guidelines", Material Design 3 — https://m3.material.io/components/bottom-sheets/guidelines
- Nielsen Norman Group, Page Laubheimer, "Bottom Sheets: Definition and UX Guidelines", 2023 — https://www.nngroup.com/articles/bottom-sheet/
**Applies when:** choosing between a sheet, a full-screen view and a separate page in mobile apps; the cited sources do not address the web.

## EV-OVERLAY-013: Show one modal layer at a time
**Strength:** standard
**Claim:** Do not stack sheets, popovers or dialogs on top of one another; close the current one before opening the next. The routine exception is a single alert or confirmation over the current surface, and never more than one alert at once.
**Evidence:** Apple's modality guidance says "Let people dismiss a modal view before presenting another one", allows an alert to appear over other modal views, and says "you never want to display more than one alert at the same time". Apple's sheets page says "Display only one sheet at a time from the main interface", and its popovers page says "Never show a cascade or hierarchy of popovers" and that nothing should display on top of a popover except an alert. Material 3 says full-screen dialogs "are the only dialogs over which other dialogs can appear". NN/g reports that in its studies users struggle with stacked bottom sheets, and warns that they may confuse the Back button that closes one sheet with the X that closes the whole stack. Apple and Material agree.
**Sources:**
- Apple, "Modality", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/modality
- Apple, "Sheets", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sheets
- Apple, "Popovers", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/popovers
- Google, "Dialogs: Guidelines", Material Design 3 — https://m3.material.io/components/dialogs/guidelines
- Nielsen Norman Group, Page Laubheimer, "Bottom Sheets: Definition and UX Guidelines", 2023 — https://www.nngroup.com/articles/bottom-sheet/
**Applies when:** any flow where an overlay could open another overlay, on Apple platforms, Android and web.
**Exception:** Material allows basic dialogs and simple menus above a full-screen dialog, which resets the app's perceived elevation.

## EV-OVERLAY-014: Choose modal or nonmodal presentation by whether people must keep using the content behind
**Strength:** standard
**Claim:** Use a modal sheet, with a scrim over the background, when the task must be completed or dismissed before continuing. Use a nonmodal (standard) sheet when people need to keep interacting with the main content alongside it, such as filters, formatting tools or a media player.
**Evidence:** Apple says that in iOS and iPadOS a sheet can be modal or nonmodal, that a nonmodal sheet lets people affect the parent view without dismissing it (Notes uses one for text formatting), and that a nonmodal view suits supplementary items that affect the main task. Material 3 says standard bottom sheets "co-exist with the screen’s main UI region", while modal bottom sheets, like dialogs, disable other app functionality and sit above a scrim; standard side sheets are mostly for medium and expanded breakpoints and modal side sheets are preferred on compact screens. NN/g describes the same split: modal sheets block the background behind a dark scrim, nonmodal sheets let people interact with background content, and expandable sheets often become modal when expanded. Apple and Material agree.
**Sources:**
- Apple, "Sheets", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sheets
- Google, "Bottom sheets: Guidelines", Material Design 3 — https://m3.material.io/components/bottom-sheets/guidelines
- Google, "Side sheets: Guidelines", Material Design 3 — https://m3.material.io/components/side-sheets/guidelines
- Nielsen Norman Group, Page Laubheimer, "Bottom Sheets: Definition and UX Guidelines", 2023 — https://www.nngroup.com/articles/bottom-sheet/
**Applies when:** bottom sheets, side sheets and iOS sheets in mobile apps; the cited sources do not address the web.

## EV-OVERLAY-015: Give sheets a visible close control as well as swipe, scrim-tap and Back dismissal
**Strength:** standard
**Claim:** Let people dismiss a sheet in the ways they expect on the platform (swiping down, tapping the scrim, the system Back action) and also provide a visible Close button, because the grabber and swipe gesture are easy to miss and unusable for some people.
**Evidence:** Material 3 lists the ways to dismiss a modal bottom sheet (tapping an item, tapping the scrim, swiping down, or a close affordance), asks for a close affordance in a full-screen modal bottom sheet, and states that "Material requires that a close affordance, such as a close icon button, is always present within a side sheet." Apple says "Always give people an obvious way to dismiss a modal view", that iOS users expect a button in the top toolbar or a downward swipe, and "Support swiping to dismiss a sheet." NN/g recommends a visible Close (X) button rather than relying on the grab handle alone, noting that a vertical swipe can open the notification drawer instead and needs precision, and recommends supporting Back to dismiss a sheet. Apple and Material agree.
**Sources:**
- Google, "Bottom sheets: Guidelines", Material Design 3 — https://m3.material.io/components/bottom-sheets/guidelines
- Google, "Side sheets: Accessibility", Material Design 3 — https://m3.material.io/components/side-sheets/accessibility
- Apple, "Modality", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/modality
- Apple, "Sheets", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sheets
- Nielsen Norman Group, Page Laubheimer, "Bottom Sheets: Definition and UX Guidelines", 2023 — https://www.nngroup.com/articles/bottom-sheet/
**Applies when:** modal and expandable bottom sheets, side sheets and iOS sheets.

## EV-OVERLAY-016: Make resizable sheets adjustable without dragging; Material opens modal bottom sheets at no more than half height
**Strength:** standard
**Claim:** If a sheet can be resized, include a visible drag handle (grabber) that can be focused and activated to cycle through preset heights, so people who cannot drag or cannot see the screen can resize it. Following Material, open a modal bottom sheet at no more than half the screen height; Apple offers a medium detent of about half height but does not require it.
**Evidence:** Material 3's accessibility guidance says the top "48dp" of a resizable sheet with a drag handle is interactive, that the handle is focusable in the tab order and toggles heights with Space or Enter, that it is labelled with the button role, and to "Include a single-pointer alternative for any action that can be completed by dragging". Its guidelines cap the initial position of a modal bottom sheet at "50% of the screen height", and its specs give a full-width sheet up to a 640dp maximum. Apple says "Include a grabber in a resizable sheet", notes that people can tap it to cycle through detents and that it works with VoiceOver, and describes the system medium detent as "about half of the fully expanded height", which it suggests supporting on iPhone for progressive disclosure, while noting that some sheets, such as the compose sheets in Messages and Mail, display only at full height. Apple and Material agree on the grabber; only Material sets a height cap.
**Sources:**
- Google, "Bottom sheets: Accessibility", Material Design 3 — https://m3.material.io/components/bottom-sheets/accessibility
- Google, "Bottom sheets: Guidelines", Material Design 3 — https://m3.material.io/components/bottom-sheets/guidelines
- Google, "Bottom sheets: Specs", Material Design 3 — https://m3.material.io/components/bottom-sheets/specs
- Apple, "Sheets", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sheets
**Applies when:** resizable bottom sheets on Android per Material, and resizable sheets in iPhone apps per Apple.

## EV-OVERLAY-017: Change the overlay type with the window size
**Strength:** standard
**Claim:** Overlays should change form between compact and wide layouts. On phones, prefer full-width bottom sheets, sheets or full-screen dialogs; on tablets and desktops, use popovers, side sheets, centred dialogs or width-capped bottom sheets.
**Evidence:** Apple says "Avoid displaying popovers in compact views", reserving popovers for wide views and using a sheet or other full-screen modal view in compact ones. Material 3 says full-screen dialogs "are for compact breakpoints only" and that medium and expanded breakpoints use a basic dialog; bottom sheets span the width on compact screens, get a default maximum width on larger ones (with 56dp margins once the window exceeds 640dp) and can be swapped for a side sheet at expanded breakpoints; modal side sheets are preferred on compact screens. Apple and Material agree on the direction of the change.
**Sources:**
- Apple, "Popovers", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/popovers
- Google, "Dialogs: Guidelines", Material Design 3 — https://m3.material.io/components/dialogs/guidelines
- Google, "Bottom sheets: Guidelines", Material Design 3 — https://m3.material.io/components/bottom-sheets/guidelines
- Google, "Bottom sheets: Specs", Material Design 3 — https://m3.material.io/components/bottom-sheets/specs
- Google, "Side sheets: Guidelines", Material Design 3 — https://m3.material.io/components/side-sheets/guidelines
**Applies when:** apps and responsive web interfaces that run on both phone-sized and wide windows.

## EV-OVERLAY-018: Keep popovers small, anchored to their trigger, and lossless when dismissed by an outside tap
**Strength:** standard
**Claim:** Use a popover for a small amount of related information or functionality. Point it at the control that opened it without covering that control, let a tap or click outside close it, and save changes when it closes that way instead of discarding them. Do not use a popover for warnings.
**Evidence:** Apple says "Use a popover to expose a small amount of information or functionality", that its arrow should point as directly as possible to the element that revealed it and ideally not cover that element, and that a popover generally closes when people click or tap outside it or select an item. It adds "Always save work when automatically closing a nonmodal popover", discarding work only on an explicit Cancel, and "Avoid using a popover to show a warning", because people can miss or accidentally close it; an alert is the right component for a warning.
**Sources:**
- Apple, "Popovers", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/popovers
**Applies when:** popovers in iPadOS, macOS and visionOS apps; no web-specific source was found for the save-on-dismiss rule.

## EV-OVERLAY-019: On iOS, use an action sheet for choices that follow an intentional action
**Strength:** standard
**Claim:** When a person's own action needs a clarifying choice, such as discarding or saving a draft, present an action sheet rather than an alert. Keep its title to one line, put destructive choices at the top in the destructive style, put Cancel at the bottom, and avoid so many buttons that it scrolls.
**Evidence:** Apple says "Use an action sheet — not an alert — to offer choices related to an intentional action", explaining that an alert is usually unexpected and offers no extra choices. It asks for titles short enough for a single line, says "Make destructive choices visually prominent" by placing them at the top, places Cancel at the bottom, and says "Avoid letting an action sheet scroll"; for watchOS it says "Avoid displaying more than four buttons in an action sheet, including the Cancel button." Material's nearest equivalent is the modal bottom sheet, which it recommends instead of inline menus or simple dialogs on mobile when offering a long list of actions.
**Sources:**
- Apple, "Action sheets", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/action-sheets
- Google, "Bottom sheets: Guidelines", Material Design 3 — https://m3.material.io/components/bottom-sheets/guidelines
**Applies when:** iOS, iPadOS and watchOS apps (action sheets); Android apps per Material (modal bottom sheet).
