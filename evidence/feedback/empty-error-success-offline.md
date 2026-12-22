# Feedback evidence: empty, error, success and offline states

This file covers the states a screen shows once a wait is over or something has changed: passive status, success confirmation, errors that must not vanish, failures and stalls, offline behaviour, multi-channel feedback, and updates that arrive while someone is reading. Sources are WCAG 2.2 Understanding documents, the Apple Human Interface Guidelines, Material Design 3, Nielsen Norman Group and web.dev. Claims backed by WCAG, Apple or Material are `standard`; the claim that rests only on web.dev practitioner guidance is `convention`, because that page reports no controlled study. Form-field validation is covered in evidence/forms/validation.md and live-region mechanics in EV-A11Y-016; neither is repeated here.

## EV-STATE-012: Show routine status passively, next to the thing it describes
**Strength:** standard
**Claim:** Put ongoing status (unread counts, last-updated times, connection or sync state) in the interface near the item it concerns, where people can glance at it when they want, rather than announcing it with an interruption. Keep such indicators conditional: show them only when something has changed or needs attention.
**Evidence:** Apple's Feedback page says the most effective feedback matches the significance of the information to how it is delivered, and that status often works well displayed passively. It advises integrating status near the items it describes, citing Mail showing the latest update and the unread count in the mailbox toolbar. Apple's Alerts page gives the example of Mail showing an indicator people can choose to learn more about when a server connection is unavailable, instead of an alert. NN/g describes indicators as contextual (shown close to the element), conditional (appearing only under certain conditions) and passive (requiring no action), and warns that too many indicators add noise. When an interruption is justified at all is EV-OVERLAY-001.
**Sources:**
- Apple, "Human Interface Guidelines: Feedback" — https://developer.apple.com/design/human-interface-guidelines/feedback
- Apple, "Human Interface Guidelines: Alerts" — https://developer.apple.com/design/human-interface-guidelines/alerts
- Kim Flaherty, "Indicators, Validations, and Notifications: Pick the Correct Communication Option", Nielsen Norman Group, 2024 — https://www.nngroup.com/articles/indicators-validations-notifications/
**Applies when:** lists, inboxes, feeds, dashboards and toolbars that carry changing status, on web and native apps.

## EV-STATE-013: Confirm success for significant actions, where the person is looking
**Strength:** standard
**Claim:** Confirm completion when an action matters (a payment, a submission, a save that is not otherwise visible), and put the confirmation near the control that triggered it, for example changing "Save" to "Saved". Do not confirm every routine success; people expect actions to work.
**Evidence:** Apple's Feedback page says to confirm that a significant action has completed, such as an Apple Pay transaction, but to reserve such confirmation for sufficiently important activities because people typically expect success: "they only need to know when it doesn't". Material's snackbar guidance for the web asks for inline feedback near the action that triggered the snackbar, giving the example of updating a "Save" button label to "Saved". NN/g notes that add-to-cart notifications placed far from the button are sometimes missed, and that shoppers may then add items more than once or break off to check the cart. WCAG lists providing success feedback when data is submitted (technique G199) as a sufficient technique for status messages, with "Your form was successfully submitted" as an example.
**Sources:**
- Apple, "Human Interface Guidelines: Feedback" — https://developer.apple.com/design/human-interface-guidelines/feedback
- Material Design 3, "Snackbar – Guidelines" — https://m3.material.io/components/snackbar/guidelines
- Kim Flaherty, "Indicators, Validations, and Notifications: Pick the Correct Communication Option", Nielsen Norman Group, 2024 — https://www.nngroup.com/articles/indicators-validations-notifications/
- W3C, "Understanding SC 4.1.3: Status Messages", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
**Applies when:** saves, submissions, purchases, add-to-list and add-to-cart actions, and any action whose result is not otherwise visible.

## EV-STATE-014: Never report an error only in a message that disappears on its own
**Strength:** standard
**Claim:** Errors and failures must stay on screen until the person has seen them and can act. Do not deliver them in a toast or snackbar that times out; show them in place, or in a message that waits for an explicit dismissal. Apple discourages timed, self-dismissing elements in general.
**Evidence:** Apple's accessibility guidance says to minimise time-boxed elements because views that auto-dismiss on a timer are problematic for people who need longer to process information or who use assistive technology: "Prefer dismissing views with an explicit action." NN/g says a toast, while appropriate for passive notifications, is a bad way to show an error message, and describes a mobile user who waited 5 minutes for content because she missed an error toast that faded after 5 seconds. WCAG 2.2 SC 2.2.1 Timing Adjustable (Level A) accepts a toast that disappears after 5 seconds only when users can get the same information another way; if they cannot, the message itself must meet the time-limit requirements. Snackbar timing and inline repetition of auto-dismissing messages are EV-OVERLAY-022.
**Sources:**
- Apple, "Human Interface Guidelines: Accessibility" — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Kim Flaherty, "Indicators, Validations, and Notifications: Pick the Correct Communication Option", Nielsen Norman Group, 2024 — https://www.nngroup.com/articles/indicators-validations-notifications/
- W3C, "Understanding SC 2.2.1: Timing Adjustable", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html
**Applies when:** failed loads, failed saves or sends, rejected actions and any error not tied to a form field, on web and native apps.

## EV-STATE-015: When something cannot be done or stalls, say what happened and what the person can do
**Strength:** standard
**Claim:** If a command cannot be carried out, a process stalls, or a connection fails, show a message that explains the cause in plain terms (including whether the problem is on the service's side or the person's) and what to do next. For problems found at startup, show cached or placeholder content with a non-intrusive label rather than an alert.
**Evidence:** Apple's Feedback page says to show people when a command can't be carried out and help them understand why, citing Maps explaining that it cannot route from a location to the same location. Apple's progress guidance says that if a process stalls, give feedback that helps people understand the problem and what they can do about it. Apple's Alerts page says that if an app detects a problem at startup such as no network connection, it can "show cached or placeholder data and a nonintrusive label that describes the problem". web.dev advises making clear whether a connection problem is on your end ("The network is down") or theirs ("You are disconnected"). Error-message wording in general is covered by EV-FORM-006 and EV-HEUR-009, and its tone by EV-WRITE-009; avoiding an alert at launch is EV-OVERLAY-002.
**Sources:**
- Apple, "Human Interface Guidelines: Feedback" — https://developer.apple.com/design/human-interface-guidelines/feedback
- Apple, "Human Interface Guidelines: Progress indicators" — https://developer.apple.com/design/human-interface-guidelines/progress-indicators
- Apple, "Human Interface Guidelines: Alerts" — https://developer.apple.com/design/human-interface-guidelines/alerts
- Mustafa Kurtuldu and Thomas Steiner, "Offline UX design guidelines", web.dev, 2016 — https://web.dev/articles/offline-ux-design-guidelines
**Applies when:** failed requests, unavailable commands, stalled uploads or syncs, and loss of connectivity, on web and native apps.

## EV-STATE-016: When the connection drops, keep the product usable: say what still works, queue actions and show sync state
**Strength:** convention
**Claim:** On a poor or lost connection, tell people the app's state and what they can still do, let them keep browsing, and queue their actions to sync later rather than blocking the screen with a loading modal. Make clear whether their work is saved only on the device or already synced, using plain words rather than jargon such as "offline" alone.
**Evidence:** web.dev's offline UX guidelines say to tell users both the application's state and the actions they can still take during a network failure, giving the example "Messages will be sent when the network is restored". They advise against intrusive loading modals that cannot be escaped on an unstable network ("Avoid network requests that block content") and recommend queuing tasks to sync when the connection improves. They suggest visibly different feedback for work saved offline that will sync later, telling users what state their data is in, and say non-technical audiences often misunderstand the word "offline". The page is practitioner guidance from Google developer relations, not a study.
**Sources:**
- Mustafa Kurtuldu and Thomas Steiner, "Offline UX design guidelines", web.dev, 2016 — https://web.dev/articles/offline-ux-design-guidelines
**Applies when:** web apps and PWAs used on mobile or unreliable networks, especially those that create or edit content.
**Exception:** web.dev notes that apps prioritising current information, such as weather or stock trackers, should auto-update and tell the user as soon as the connection improves.

## EV-STATE-017: Deliver important feedback through more than one channel; use haptics to complement, consistently
**Strength:** standard
**Claim:** Do not rely on a single sense for important feedback: pair visual changes with text, and on devices that support it, with sound or haptics. Use haptic patterns consistently for the same meaning, keep them short and occasional in apps, and let people turn them off.
**Evidence:** Apple's Feedback page says to make all feedback accessible by using several channels, such as colour, text, sound and haptics, so people receive it whether the device is silenced, they look away, or they use VoiceOver. Apple's Playing haptics page says to use system haptic patterns according to their documented meanings, use haptics consistently so each one has a clear cause and effect, prefer haptics that complement other feedback, avoid overuse, prefer short haptics for discrete events in most apps, and make haptics optional. Apple's accessibility guidance says to pair audio cues with matching haptics for people who cannot hear them. web.dev similarly advises expressing app states with language, colour and visual components together. Colour alone is already ruled out by EV-A11Y-004.
**Sources:**
- Apple, "Human Interface Guidelines: Feedback" — https://developer.apple.com/design/human-interface-guidelines/feedback
- Apple, "Human Interface Guidelines: Playing haptics" — https://developer.apple.com/design/human-interface-guidelines/playing-haptics
- Apple, "Human Interface Guidelines: Accessibility" — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Mustafa Kurtuldu and Thomas Steiner, "Offline UX design guidelines", web.dev, 2016 — https://web.dev/articles/offline-ux-design-guidelines
**Applies when:** success, failure and warning feedback in any interface; the haptics guidance applies to iOS, watchOS and macOS devices that support haptics.

## EV-STATE-018: Do not change content under someone who is reading it; let them postpone non-urgent updates
**Strength:** standard
**Claim:** New content that arrives while someone is reading should not reflow or replace what they are looking at. Offer a "new items, tap to update" prompt or a setting to postpone updates, and reserve unprompted interruptions for emergencies such as possible data loss or loss of connection.
**Evidence:** WCAG 2.2 SC 2.2.4 Interruptions (Level AAA) states: "Interruptions can be postponed or suppressed by the user, except interruptions involving an emergency." Its Understanding document counts warnings of data loss and loss of connection as emergencies, and notes that screen reader and low-vision users otherwise risk having content update while they are viewing it, so they may start reading one topic and finish in another. web.dev's offline guidelines say news apps can show a tap-to-update notification because auto-updating an article would make users lose their place.
**Sources:**
- W3C, "Understanding SC 2.2.4: Interruptions", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/interruptions.html
- Mustafa Kurtuldu and Thomas Steiner, "Offline UX design guidelines", web.dev, 2016 — https://web.dev/articles/offline-ux-design-guidelines
**Applies when:** feeds, chat, notifications, live dashboards and any view that receives server updates while open. SC 2.2.4 is Level AAA, so it is best practice rather than an AA conformance requirement.
**Exception:** Per web.dev (this is not a WCAG exception), apps that prioritise current information, such as stock or weather trackers, should update automatically; for moving or auto-updating regions that start on their own, the Level A requirement in EV-MOTION-009 also applies.
