# Onboarding evidence: first run, sign-in and contextual help

This file covers the first-run experience: whether to build a tutorial at all, how to keep any onboarding short and optional, teaching through contextual tips, deferring sign-in until it is needed, and when to ask for ratings. Sources are the Apple Human Interface Guidelines (onboarding, offering help, managing accounts, Sign in with Apple, ratings and reviews), Material Design 3 (tooltips, notifications content design) and Nielsen Norman Group. EV-ONBOARD-001 is labelled `research-backed` because NN/g's cited article reports a quantitative usability study; the other claims are `standard` because each rests on Apple or Material guidance, with NN/g cited as supporting practitioner advice.

## EV-ONBOARD-001: Let people learn by using the product; an upfront tutorial did not improve performance
**Strength:** research-backed
**Claim:** Prefer an interface people can learn by using it over a first-run tutorial. In testing, upfront deck-of-cards tutorials did not make people faster or more successful and made tasks seem harder, so spend the effort on usability and reserve onboarding for necessary setup or genuinely unusual features.
**Evidence:** NN/g ran a between-subjects quantitative usability test with 70 users and 4 iPhone apps that had deck-of-cards tutorials: task success was 91% for those who read the tutorial and 94% for those who skipped it (not significant, p=0.443); the ease rating was 4.92 versus 5.49 on a 7-point scale, significantly lower for tutorial readers (p=0.047); and completion times were 93.49 versus 85.17 seconds (not significant). NN/g's onboarding analysis therefore recommends avoiding onboarding when possible, limiting it to cases where user information is needed to start, the app is highly tailored, or features are unusual. Apple says "Ideally, people can understand your app or game simply by experiencing it", and that any necessary onboarding should be "fast, fun, and optional".
**Sources:**
- Nielsen Norman Group, Alita Kendrick, "Mobile Tutorials: Wasted Effort or Efficiency Boost?", 2020 — https://www.nngroup.com/articles/mobile-tutorials/
- Nielsen Norman Group, Alita Kendrick, "Mobile-App Onboarding: An Analysis of Components and Techniques", 2020 — https://www.nngroup.com/articles/mobile-app-onboarding/
- Apple, "Onboarding", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/onboarding
**Applies when:** first-run experiences of mobile apps (the study used iOS apps; NN/g argues the result likely holds on Android).
**Exception:** The study covered 4 fairly simple apps and NN/g notes it may not generalise; apps with novel interactions, or games, may warrant instruction.

## EV-ONBOARD-002: If onboarding is needed, keep it brief and skippable, do not repeat it, and postpone non-essential setup
**Strength:** standard
**Claim:** Keep any onboarding short and limited to what people need, with a clearly visible Skip. If someone skips it, do not show it again on later launches, but keep it findable in help or settings. Postpone non-essential setup and customisation, such as choosing a theme, behind sensible defaults, and collect personal details up front only when the app cannot start without them, explaining why.
**Evidence:** Apple says to consider making a tutorial optional and, if people skip it, "don’t present it again on subsequent launches" while keeping it easy to find later; it also says "Postpone nonessential setup flows or customization steps" and provide reasonable defaults, and not to teach people how to use the system or device. NN/g says instructional onboarding should be brief and optional, deck-of-cards flows need a highly visible Skip and one concept per card, visual-design customisation does not belong in onboarding, and content customisation should be brief and explain why the data is needed.
**Sources:**
- Apple, "Onboarding", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/onboarding
- Nielsen Norman Group, Alita Kendrick, "Mobile-App Onboarding: An Analysis of Components and Techniques", 2020 — https://www.nngroup.com/articles/mobile-app-onboarding/
**Applies when:** first-run flows, setup wizards and feature tours in apps and web apps.

## EV-ONBOARD-003: Teach in context with short, targeted tips rather than an upfront tour
**Strength:** standard
**Claim:** Explain a feature near the relevant control at the moment it becomes useful, and prefer interactive practice to passive instruction (Apple); NN/g reserves interactive walkthroughs for designs that are new or unfamiliar. Keep each tip to one or two sentences about a simple feature, show it only to people who have not used that feature, space tips out, and make them easy to dismiss.
**Evidence:** Apple says "Teach through interactivity" and "Consider providing a collection of context-specific tips instead of a single onboarding flow", shown near the area they describe. Its offering-help guidance says help should be easy to dismiss, "If a feature requires more than three actions, it’s probably too complicated for a tip", tips should be "one or two sentences", eligibility rules should keep tips from people who already use a feature, and display frequency should be reasonable, for example "once every 24 hours". NN/g recommends contextual help over tutorials, highlighting a feature when it becomes actionable, and timely, unobtrusive overlays. Material 3 allows a persistent rich tooltip on page load to explain a new feature, with a subhead, but not on icon buttons. Apple and Material agree.
**Sources:**
- Apple, "Onboarding", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/onboarding
- Apple, "Offering help", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/offering-help
- Nielsen Norman Group, Alita Kendrick, "Mobile-App Onboarding: An Analysis of Components and Techniques", 2020 — https://www.nngroup.com/articles/mobile-app-onboarding/
- Google, "Tooltips: Guidelines", Material Design 3 — https://m3.material.io/components/tooltips/guidelines
**Applies when:** introducing features to new or existing users in apps and web apps.

## EV-ONBOARD-004: Delay sign-in until an account is needed, and say what it gives people
**Strength:** standard
**Claim:** Let people explore before asking them to sign in or create an account, ask at the point where an account becomes necessary (such as saving or purchasing), and state the benefit briefly. Require an account up front only when core functionality depends on it.
**Evidence:** Apple says "Ask people to create an account only if your core functionality requires it" and "Delay sign-in for as long as possible. People often abandon apps when they’re forced to sign in before they can do anything useful", and asks for a brief description of the benefits in the sign-in view. Its Sign in with Apple page says "Ask people to sign in only in exchange for value" and, in commerce apps, to offer account creation after the purchase. NN/g cites a sign-in modal shown only when a signed-out user tries to save a favourite as an appropriate interruption, because the information is needed to continue the user's own action, while discouraging a login modal that interrupts checkout.
**Sources:**
- Apple, "Managing accounts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/managing-accounts
- Apple, "Sign in with Apple", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple
- Nielsen Norman Group, Therese Fessenden, "Modal & Nonmodal Dialogs: When (& When Not) to Use Them", 2017 — https://www.nngroup.com/articles/modal-nonmodal-dialog/
**Applies when:** apps and websites where some features can be used without an account.

## EV-ONBOARD-005: Ask for ratings only after real engagement, at a natural pause, and rarely
**Strength:** standard
**Claim:** Do not prompt for ratings on first launch or during onboarding, and prefer letting people experience the app before asking for purchases. Wait until a person has completed meaningful tasks, ask at a natural break rather than mid-task, and space requests out; keep other promotional prompts and notifications out of onboarding too.
**Evidence:** Apple says "Avoid asking for a rating on first launch or during onboarding", to avoid interrupting people mid-task, to consider "at least a week or two between requests", and notes that the system prompt is limited to "three occurrences per app within a 365-day period". Its onboarding guidance says to let people experience the app before prompting for ratings or purchases. Material 3's notifications guidance says onboarding-related notifications or emails should not trigger during onboarding.
**Sources:**
- Apple, "Ratings and reviews", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/ratings-and-reviews
- Apple, "Onboarding", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/onboarding
- Google, "Notifications", Material Design 3 content design — https://m3.material.io/foundations/content-design/notifications
**Applies when:** rating, review, upgrade and similar requests in apps; the ratings cap applies to Apple's system prompt.
