# Onboarding evidence: permission requests

This file covers requests for access to protected data and device capabilities such as location, camera, contacts and notifications: when to ask, how to explain the request, what a pre-permission screen may contain, and how to handle denial. Sources are the Apple Human Interface Guidelines (privacy, onboarding), Android Developers permission documentation, and Nielsen Norman Group. Material Design 3 has no permissions page among the sources read, so Google's position comes from Android Developers. EV-ONBOARD-007 is labelled `research-backed` because NN/g reports measured results from a published study; the rest are `standard` because they rest on Apple and Android platform guidance. Apple and Android disagree on whether a pre-permission screen may offer a way out (EV-ONBOARD-008).

## EV-ONBOARD-006: Request a permission in context, when the person starts the feature that needs it
**Strength:** standard
**Claim:** Ask for access to location, camera, contacts, notifications and similar resources at the moment the person starts using a feature that needs it, and request only what that feature needs. Do not ask for everything at first launch; ask at launch only when the app cannot function without the access.
**Evidence:** Apple says "Request access only to data that you actually need", "Ideally, wait to request permission until people actually use an app feature that requires access", and "Avoid requesting permission at launch unless the data or resource is required for your app to function". Android says "Ask for a permission in context, when the user starts to interact with the feature that requires it" and "Request permissions as late into the flow of your app's use cases as possible"; for notifications it suggests triggering the request from a user action (tapping a bell, following someone, placing an order) or waiting until "the third or fourth time" the app is launched. NN/g criticises an app that showed 5 permission requests in a row at install and recommends asking for core permissions at first launch and others only when needed.
**Sources:**
- Apple, "Privacy", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/privacy
- Google, "Request runtime permissions", Android Developers — https://developer.android.com/training/permissions/requesting
- Google, "Permissions on Android", Android Developers — https://developer.android.com/guide/topics/permissions/overview
- Google, "Notification runtime permission", Android Developers — https://developer.android.com/develop/ui/compose/notifications/notification-permission
- Nielsen Norman Group, Maria Rosala, "3 Design Considerations for Effective Mobile-App Permission Requests", 2019 — https://www.nngroup.com/articles/permission-requests/
- Apple, "Onboarding", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/onboarding
**Applies when:** runtime permission requests in iOS, iPadOS, macOS and Android apps.
**Exception:** Apple's Onboarding page notes that an app needing protected data before it can function at all may integrate the request into onboarding, where it can show why the access is needed.

## EV-ONBOARD-007: Explain why you need the permission, in terms of the person's benefit
**Strength:** research-backed
**Claim:** State specifically what the app will do with the access and what the person gains, in one active, plain sentence. Vague justifications ("for a better experience") and bare instructions without a reason undermine trust. On iOS this goes in the purpose string; on Android, where the system prompt does not say why, show the rationale in your own interface first when needed.
**Evidence:** NN/g reports a CHI 2014 study by Tan and colleagues in which, across 15 mobile apps, users were "12% more likely" to grant a request when given a reason, and the most compelling wording for a contacts request produced an "81% lift" in grants over the least compelling; NN/g suggests the pattern "[app] would like to access your [resource] so that you can [benefit/task]". Apple asks for a purpose string that is "a brief, complete sentence that’s straightforward, specific", in active voice, and flags "Microphone access is needed for a better experience." as a vague example. Android says its system dialog "says what permission your app wants, but doesn't say why", that "Research shows that users are much more comfortable with permissions requests if they know why the app needs them", and that apps should show an educational UI when the system indicates a rationale is needed.
**Sources:**
- Nielsen Norman Group, Maria Rosala, "3 Design Considerations for Effective Mobile-App Permission Requests", 2019 — https://www.nngroup.com/articles/permission-requests/
- Apple, "Privacy", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/privacy
- Google, "Request runtime permissions", Android Developers — https://developer.android.com/training/permissions/requesting
**Applies when:** writing iOS purpose strings and Android rationale screens for any runtime permission.

## EV-ONBOARD-008: Apple and Android disagree on whether a pre-permission screen may offer a way out
**Strength:** standard
**Claim:** Both platforms allow a custom explanation screen before the system prompt, but they differ on its controls. Apple says it should have a single button, titled "Continue" or "Next" rather than "Allow", that opens the system alert, with no close or cancel option (unless an extra action is needed to obtain legal consent); Android says never to block the user and always to offer a way to cancel an educational rationale flow. Follow the platform you build for.
**Evidence:** Apple's privacy guidance says "Include only one button and make it clear that it opens the system alert", to use a term like "Continue" or "Next", and "don’t provide a way for people to leave the screen or window without viewing the system alert — like offering an option to close or cancel"; for tracking requests it lists prohibited designs such as offering incentives, imitating a request, or showing an image of the alert. Android's basic principles say "Don't block the user. Always provide the option to cancel an educational UI flow, such as a flow that explains the rationale for requesting permissions." NN/g separately warns against dark patterns that disguise a permission request as an informational dialogue with no direct way to decline.
**Sources:**
- Apple, "Privacy", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/privacy
- Google, "Request runtime permissions", Android Developers — https://developer.android.com/training/permissions/requesting
- Nielsen Norman Group, Maria Rosala, "3 Design Considerations for Effective Mobile-App Permission Requests", 2019 — https://www.nngroup.com/articles/permission-requests/
**Applies when:** custom screens shown before a system permission prompt in Apple platform apps (Apple rule) and Android apps (Android rule).

## EV-ONBOARD-009: When a permission is denied, keep the app working and explain what is missing where it matters
**Strength:** standard
**Claim:** After a denial, keep everything usable that can work without the access, explain at the point of use which feature is unavailable and why, offer a direct route to the setting that changes it, and do not block the interface or nag. Because Android treats a second denial as permanent, ask only when the feature is actually needed.
**Evidence:** Android says to "gracefully degrade your app" when a permission is denied, to "Minimize functionality loss", to "Be specific. Don't display a generic message.", not to show a full-screen warning that blocks the app, and that "persistent nagging to reconsider is not respectful of their choice"; if the user taps Deny more than once, the system treats it as a permanent denial and stops showing the dialog. NN/g recommends explaining why a feature is unavailable instead of reporting an error, and linking to the exact place in device settings where the permission can be turned on. Apple notes that people can review a request's description and change their choice in Settings.
**Sources:**
- Google, "Request runtime permissions", Android Developers — https://developer.android.com/training/permissions/requesting
- Nielsen Norman Group, Maria Rosala, "3 Design Considerations for Effective Mobile-App Permission Requests", 2019 — https://www.nngroup.com/articles/permission-requests/
- Apple, "Privacy", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/privacy
**Applies when:** any feature that depends on a runtime permission the person may decline or revoke, on Android and Apple platforms.
