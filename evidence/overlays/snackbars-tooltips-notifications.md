# Overlays evidence: snackbars, tooltips and notifications

This file covers transient and peripheral messages: snackbars (toasts) and how long they stay, how status messages reach assistive technology, tooltips and other content shown on hover or focus, and the content and frequency of system notifications. Sources are Material Design 3 (snackbar, tooltips, notifications content design), the Apple Human Interface Guidelines (notifications, managing notifications, offering help), WCAG 2.2 Understanding documents for SC 1.4.13, 2.2.1 and 4.1.3, and Nielsen Norman Group's tooltip guidelines. Every claim is labelled `standard` because each rests on a platform guideline or a WCAG success criterion; NN/g guidance is cited as supporting practitioner advice. Apple's HIG has no snackbar component, so the snackbar claims are Material-only; on notifications and tooltips Apple and Material agree.

## EV-OVERLAY-021: Use a snackbar only for low-priority feedback: one at a time, one action, never over navigation
**Strength:** standard
**Claim:** Use a snackbar (toast) for a brief, low-priority update about something the app has done or will do, which people can ignore. Show one at a time, give it at most one text action, and place it at the bottom in front of content but not over navigation, floating action buttons or frequently used controls. Anything that needs a decision belongs in a dialog.
**Evidence:** Material 3 says snackbars "shouldn't interrupt the user experience", that "Only one snackbar may be displayed at a time" and that "A snackbar can contain a single action"; its comparison table marks snackbars low priority with optional action and dialogs high priority with required action. It advises against icons and inline links in snackbars, says snackbars should not be the only way to reach a core use case, places them at the bottom and above floating action buttons, says to avoid placing them in front of frequently used touch targets or navigation, and says consecutive snackbars must appear one at a time and never stack.
**Sources:**
- Google, "Snackbar: Guidelines", Material Design 3 — https://m3.material.io/components/snackbar/guidelines
**Applies when:** transient feedback messages in Android apps and web interfaces per Material.

## EV-OVERLAY-022: Keep actionable snackbars on screen; on the web, repeat auto-dismissing messages inline
**Strength:** standard
**Claim:** A snackbar with an action should stay until the person acts on it or dismisses it. One without an action may disappear after 4–10 seconds, but on the web the same information must also be available somewhere that does not vanish, such as an updated button label, so that the disappearance does not impose a time limit.
**Evidence:** Material 3 says "Snackbars without actions can auto-dismiss after 4–10 seconds, depending on platform", that snackbars with actions remain until acted on or dismissed, and that on web auto-dismissing snackbars "are inaccessible for people with low vision or who require additional time"; it asks for inline feedback near the triggering control (for example changing "Save" to "Saved") or an actionable snackbar instead. WCAG 2.2 SC 2.2.1 Timing Adjustable, Level A, requires content time limits to be turned off, adjusted or extended unless an exception applies; its Understanding document says a toast that disappears "after 5 seconds" does not set a time limit when users can find the same information another way, otherwise each message must meet the criterion. Errors must never rely on a self-dismissing message (EV-STATE-014); confirming success in place, such as "Save" becoming "Saved", is EV-STATE-013, and in-button progress labels EV-CTRL-008.
**Sources:**
- Google, "Snackbar: Guidelines", Material Design 3 — https://m3.material.io/components/snackbar/guidelines
- Google, "Snackbar: Accessibility", Material Design 3 — https://m3.material.io/components/snackbar/accessibility
- W3C, "Understanding SC 2.2.1: Timing Adjustable", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html
**Applies when:** auto-dismissing snackbars and toasts, especially on the web.

## EV-OVERLAY-023: Announce snackbars and status messages without moving focus
**Strength:** standard
**Claim:** Expose toasts, "Saved" confirmations, result counts and similar status messages to assistive technology through a polite live region or status role, without moving or trapping focus. Offer a documented shortcut to reach an actionable snackbar, and when it closes return focus to the triggering element or the next logical one.
**Evidence:** WCAG 2.2 SC 4.1.3 Status Messages, Level AA, requires that status messages "can be programmatically determined through role or properties such that they can be presented to the user by assistive technologies without receiving focus"; the Understanding document gives "18 results returned" as an example. Material 3's snackbar accessibility guidance says "announce the message but don't move focus", "Don't trap focus in the snackbar", use a live region with a polite announcement on Android and web, provide a documented web shortcut (such as Alt+G) to move focus to snackbars with actions, and return focus to the triggering element or the next logical element afterwards. Live-region mechanics are covered in EV-A11Y-016.
**Sources:**
- W3C, "Understanding SC 4.1.3: Status Messages", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
- Google, "Snackbar: Accessibility", Material Design 3 — https://m3.material.io/components/snackbar/accessibility
**Applies when:** any web or app message that reports success, progress, waiting state or errors without a change of context.

## EV-OVERLAY-024: Use tooltips to label icon-only controls; never hide essential information in one
**Strength:** standard
**Claim:** A tooltip should be a brief label or explanation for a control, typically an icon button without visible text. Do not put information people need to finish a task (such as password rules) or critical warnings in a tooltip; keep that on screen or use a dialog. Do not add a tooltip that merely repeats a visible label.
**Evidence:** Material 3 says plain tooltips are "best used for labelling UI elements with no text, like icon-only buttons", are not needed when the element already has label text, and "Don't hide critical information within tooltips as it’s easy to miss. Use an interruptive dialog instead." Apple's guidance on macOS and visionOS tooltips says to describe only the control people indicate, begin with a verb, avoid repeating the control's name, and limit content to "60 to 75 characters". NN/g says "Don’t use tooltips for information that is vital to task completion", citing password requirements hidden in a tooltip, and criticises a tooltip that repeated its button's label. Apple and Material agree. Where it fits, a visible text label is preferred to an icon-only control (EV-ICON-001); the accessible name of an icon-only button is EV-CTRL-005.
**Sources:**
- Google, "Tooltips: Guidelines", Material Design 3 — https://m3.material.io/components/tooltips/guidelines
- Apple, "Offering help", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/offering-help
- Nielsen Norman Group, Alita Kendrick, "Tooltip Guidelines", 2019 — https://www.nngroup.com/articles/tooltip-guidelines/
**Applies when:** tooltips on Android and web per Material and on Mac and visionOS apps per Apple.

## EV-OVERLAY-025: Hover and focus content must be keyboard-reachable, dismissible, hoverable and persistent
**Strength:** standard
**Claim:** Content that appears on pointer hover should also appear on keyboard focus (the Understanding document points to SC 2.1.1 Keyboard for this), and must stay visible while the pointer moves onto it, remain until the person moves away, dismisses it or it stops being valid, and be dismissible (for example with Escape) without moving hover or focus. Show only one tooltip at a time.
**Evidence:** WCAG 2.2 SC 1.4.13 Content on Hover or Focus, Level AA, requires such content to be dismissible, hoverable and persistent; it names custom tooltips, sub-menus and other non-modal popups as covered, exempts browser tooltips from the HTML title attribute, and notes that hover-triggered content should also be triggerable by keyboard focus. Dismissal is not required when the content communicates an input error or does not obscure or replace other content. The Understanding document explains that screen magnifier users and people with large pointers can otherwise lose the content or be unable to see the page beneath it. Material 3 says tooltips show on hover on desktop or tap-and-hold on mobile, disappear "1.5 seconds after navigating away from the target region", that triggering a new tooltip closes any open one, and that focus must not be trapped in rich tooltips. NN/g says to support both mouse and keyboard hover and notes that tooltips are not normally available on touchscreens. Keyboard operability in general is EV-A11Y-008; never relying on hover at all is EV-RESP-020.
**Sources:**
- W3C, "Understanding SC 1.4.13: Content on Hover or Focus", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html
- Google, "Tooltips: Guidelines", Material Design 3 — https://m3.material.io/components/tooltips/guidelines
- Google, "Tooltips: Accessibility", Material Design 3 — https://m3.material.io/components/tooltips/accessibility
- Nielsen Norman Group, Alita Kendrick, "Tooltip Guidelines", 2019 — https://www.nngroup.com/articles/tooltip-guidelines/
**Applies when:** custom tooltips, hover cards, sub-menus and other non-modal popups on web content claiming WCAG 2.1 or 2.2 AA conformance.
**Exception:** WCAG exempts content whose visual presentation is controlled by the user agent and not modified by the author, such as the native title tooltip; modal dialogs are out of scope because they take focus.

## EV-OVERLAY-026: Lead notifications with the key information and leave out the app name
**Strength:** standard
**Claim:** Make each notification short and specific: put the most important words first, do not repeat the app name or icon the system already shows, keep private details out of the visible text, and use the day of the week rather than "today" or "tomorrow".
**Evidence:** Apple says "Provide concise, informative notifications", to avoid including the app name or icon because the system shows them, to keep sensitive or personal information out of notifications, and to supply generic text for when previews are hidden. Material 3's notifications content guidance says to put the most important information at the beginning, not to waste characters on app names, and asks for day names because "About 20% of users don’t see notifications on the day they’re sent". Apple and Material agree. Material's character budgets and tone rules for notification copy are EV-WRITE-012.
**Sources:**
- Apple, "Notifications", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/notifications
- Google, "Notifications", Material Design 3 content design — https://m3.material.io/foundations/content-design/notifications
**Applies when:** push and system notifications in iOS, macOS and Android apps; the sources do not address web push.
**Exception:** Relative day words are acceptable when the notification auto-dismisses at a specific timestamp, per Material.

## EV-OVERLAY-027: Send fewer notifications, state urgency honestly, and get consent for marketing
**Strength:** standard
**Claim:** Notify people only about things that matter to them, do not repeat notifications for the same item, assign urgency truthfully, never send promotional notifications without explicit opt-in, and let people opt out in context and change their choice inside the app.
**Evidence:** Apple says to avoid multiple notifications for the same thing because people may turn off all notifications from the app, to "Build trust by accurately representing the urgency of each notification", to use the Time Sensitive level only for events happening now or within an hour, and "Don’t use notifications to send marketing or promotional content unless people explicitly agree"; it also requires an in-app settings screen for changing notification choices. Material 3 says notifications should "Give users easy controls to opt out", should "Not be used to send unsolicited ads", should offer opt-out in context, and should not fire during onboarding. Apple and Material agree.
**Sources:**
- Apple, "Notifications", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/notifications
- Apple, "Managing notifications", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/managing-notifications
- Google, "Notifications", Material Design 3 content design — https://m3.material.io/foundations/content-design/notifications
**Applies when:** deciding what to notify, how often and at what urgency, in iOS, macOS and Android apps.
