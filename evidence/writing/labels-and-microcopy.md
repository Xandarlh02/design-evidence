# Writing evidence: labels and microcopy

This file covers the words in an interface: capitalisation, consistent terminology, how to address people, plain language, contractions, punctuation in UI text, and inclusive language. Sources are the Apple Human Interface Guidelines (Writing, Inclusion, Buttons, Alerts), Material Design 3 content design guidance (UX writing best practices, word choice, grammar and punctuation, global writing), GOV.UK content and publishing guidance, and Nielsen Norman Group. All claims are labelled `standard` because each rests on an Apple or Material platform guideline; GOV.UK and NN/g advice is cited alongside as convention-level support, and NN/g's usability findings are reported where they add evidence. Making button and link labels specific to the outcome is covered by EV-FORM-014, and following platform conventions by EV-HEUR-004.

## EV-WRITE-001: Capitalisation: Apple uses title case for buttons and alert-title fragments; Material uses sentence case for everything
**Strength:** standard
**Claim:** Decide the capitalisation style for each type of UI text and apply it everywhere. The platforms disagree: Apple uses title-style capitalisation for button titles and for alert titles that are sentence fragments, sentence case for complete sentences, and otherwise asks each app to pick a style per element type; Material uses sentence case for all UI text, including titles, headings, menus, navigation and buttons, and says not to use title case.
**Evidence:** Apple's Writing page: "Title case is generally considered formal, while sentence case is more casual. Choose a style for each UI element type and use it consistently throughout your app". Apple's Alerts page: "If the title is a complete sentence, use sentence-style capitalization and appropriate ending punctuation. If the title is a sentence fragment, use title-style capitalization", and for buttons, "As with all button titles, use title-style capitalization and no ending punctuation." Apple's Buttons page likewise says "Using title-style capitalization, consider starting the label with a verb", with “Add to Cart” as its example. Material: "All text, including titles, headings, labels, menu items, navigation components, app bars, and buttons should use sentence-style capitalization", and "Don't use title case capitalization. Instead, use sentence case." Material's Buttons guidelines repeat "Use sentence case" for button labels. Button wording and length are EV-CTRL-003. Product and branded terms may be capitalised under Material's rule.
**Sources:**
- Apple, "Human Interface Guidelines: Writing", Best practices — https://developer.apple.com/design/human-interface-guidelines/writing
- Apple, "Human Interface Guidelines: Alerts", Content and Buttons — https://developer.apple.com/design/human-interface-guidelines/alerts
- Apple, "Human Interface Guidelines: Buttons" — https://developer.apple.com/design/human-interface-guidelines/buttons
- Material Design 3, "Buttons: Guidelines" — https://m3.material.io/components/buttons/guidelines
- Material Design 3, "Content design: UX writing best practices", Use sentence case — https://m3.material.io/foundations/content-design/style-guide/ux-writing-best-practices
**Applies when:** any UI text: Apple platforms per the HIG; Android and web per Material. A product following neither platform still needs one rule per element type, applied consistently.

## EV-WRITE-002: Use one term per concept, the same step labels through a flow, and the right verb for the device
**Strength:** standard
**Claim:** Keep a list of the product's terms and use the same word for the same thing everywhere. Label the steps of a multi-step flow consistently from start to finish, describe interactions in terms that fit the device (tap on touch screens, not click), and do not use one word in two senses in the same text.
**Evidence:** Apple: "Create a list of common terms, and reference that list to keep your language consistent"; for flows, begin with language like "Get Started", use "Continue" or "Next" "but be consistent with what you choose", and finish with language like "Done"; "Make sure you describe gestures correctly on each device — for example, not saying 'click' for a touch device like iPhone or iPad where you mean 'tap.'" Apple's Alerts page recommends "a term like choose" when referring to a button, to account for the current device. Material's global writing guidance says words such as "traffic," "filter," and "change" can be nouns or verbs, so "Avoid using both meanings of the word in the same string or body of text", and its alt-text guidance says not to use "antique" in a caption and "vintage" in the alt text. EV-HEUR-004 covers consistency with platform conventions, and EV-NAV-004 identifying components with the same function the same way.
**Sources:**
- Apple, "Human Interface Guidelines: Writing", Getting started and Best practices — https://developer.apple.com/design/human-interface-guidelines/writing
- Apple, "Human Interface Guidelines: Alerts", Content — https://developer.apple.com/design/human-interface-guidelines/alerts
- Material Design 3, "Global writing: Word choice", Clarify ambiguities — https://m3.material.io/foundations/content-design/global-writing/word-choice
- Material Design 3, "Content design: Alt text", Context and nearby text — https://m3.material.io/foundations/content-design/alt-text
**Applies when:** all UI text, help text and onboarding, on any platform.

## EV-WRITE-003: Address people as "you"; do not mix "my" with "your", and do not use an unexplained "we"
**Strength:** standard
**Claim:** Speak to the person directly as "you" rather than "the user". Do not combine first-person ("my") and second-person ("your") forms on one screen, and avoid "we" unless it is clear who "we" is. The sources differ in degree: Apple drops "your" where context makes it redundant and says to avoid "we" altogether on its Writing page, while Material encourages "you" and "your" and keeps "I" for consent statements.
**Evidence:** Apple Inclusion: "It typically works well to use you and your to address people directly. Referring to people indirectly as the user or the player can make your experience feel distant and unwelcoming." Apple Writing: "Use possessive pronouns sparingly", since "'Favorites' conveys the same message as 'Your Favorites'"; "Avoid using we altogether because it may be unclear who the 'we' in question refers to", preferring "Unable to load content" to "We're having trouble loading this content." Material: "Use the second-person pronouns 'you' and 'your'", "Avoid mixing 'me' or 'my' with 'you' or 'your'", use caution with "I" and "we", with an exception for agreements such as "I agree to the terms of service." GOV.UK: "Address the user as 'you' where possible", and use "we" only once the organisation's full name has appeared.
**Sources:**
- Apple, "Human Interface Guidelines: Inclusion", Welcoming language — https://developer.apple.com/design/human-interface-guidelines/inclusion
- Apple, "Human Interface Guidelines: Writing", Best practices — https://developer.apple.com/design/human-interface-guidelines/writing
- Material Design 3, "Content design: Word choice", Pronouns — https://m3.material.io/foundations/content-design/style-guide/word-choice
- GOV.UK, "Use the right tone", Writing to GOV.UK standards — https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/writing-guidelines/right-tone/
**Applies when:** all UI text, notifications and messages, on any platform.
**Exception:** First person ("I agree", "my") suits consent and agreement statements, per Material.

## EV-WRITE-004: Write in plain language with short sentences, common words and few abbreviations; experts prefer it too
**Strength:** standard
**Claim:** Use the simplest familiar word, define any necessary specialist term at first use, spell out abbreviations, and keep sentences and paragraphs short. Text written this way also translates and localises better, and specialists prefer it.
**Evidence:** Apple: "Choose simple, plain language and write with accessibility and localization in mind, avoiding jargon", and "If you can use fewer words, do so"; its Inclusion page says to define specialised terms before using them. Material: "Avoid Latin abbreviations in UI text such as e.g. or etc.", reduce technical jargon, and break text into short sentences because "Other languages average at 1.5 times longer than English". GOV.UK makes plain English mandatory, says "Paragraphs should have no more than 5 sentences each" and "Try to split up sentences that are over 25 words long", prefers "buy" to "purchase", and reports research in which "80% of people preferred sentences written in clear English". NN/g's usability study with domain experts found they also wanted succinct, scannable text and recommends "Sentences should be no more than 15–20 words." EV-HEUR-002 covers using the user's vocabulary; EV-CONV-004 covers scannable layout.
**Sources:**
- Apple, "Human Interface Guidelines: Writing", Getting started — https://developer.apple.com/design/human-interface-guidelines/writing
- Apple, "Human Interface Guidelines: Inclusion", Welcoming language — https://developer.apple.com/design/human-interface-guidelines/inclusion
- Material Design 3, "Content design: UX writing best practices", Use abbreviations sparingly — https://m3.material.io/foundations/content-design/style-guide/ux-writing-best-practices
- Material Design 3, "Global writing: Word choice" — https://m3.material.io/foundations/content-design/global-writing/word-choice
- GOV.UK, "Use clear language", Writing to GOV.UK standards — https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/writing-guidelines/clear-language/
- Hoa Loranger, "Plain Language Is for Everyone, Even Experts", Nielsen Norman Group, 2017 — https://www.nngroup.com/articles/plain-language-experts/
**Applies when:** all UI text, help, onboarding and error copy, on any platform.
**Exception:** A specialist term may be the clearest word for a specialist audience; NN/g and GOV.UK both allow it once the audience is known to understand it or it is explained at first use.

## EV-WRITE-005: Contractions: Material encourages them; GOV.UK avoids negative contractions
**Strength:** standard
**Claim:** Material recommends contractions because they make sentences easier to scan, while keeping "do not" when a caution needs emphasis. GOV.UK keeps positive contractions such as "you'll" but avoids negative ones such as "can't" and "don't", because readers misread them. The sources disagree on negative contractions; pick one rule per product and apply it consistently.
**Evidence:** Material: "Contractions can make a sentence easier to understand and scan. However, sometimes 'do not' can give more emphasis than 'don't' when caution is needed", and "Phrases that aren't contracted can feel stiff or overly formal." GOV.UK (a government style rule, convention-level): "Use contractions like 'you'll', but avoid negative contractions like 'can't' or 'don't'. Many users find negative contractions hard to read, or misread them as the opposite of what they say", and it also avoids "should've", "could've", "would've" and "they've". The Apple pages reviewed (Writing, Inclusion) give no rule on contractions.
**Sources:**
- Material Design 3, "Content design: Grammar and punctuation", Use contractions — https://m3.material.io/foundations/content-design/style-guide/grammar-and-punctuation
- GOV.UK, "Use clear language", Be careful with contractions — https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/writing-guidelines/clear-language/
**Applies when:** UI text, instructions and warnings: Android and web per Material; services written to GOV.UK-style plain English.

## EV-WRITE-006: Punctuate UI text sparingly: no full stop on single-sentence labels, few exclamation marks; Apple and Material disagree on the ellipsis
**Strength:** standard
**Claim:** Leave off ending punctuation on labels, button titles and other single-sentence UI text, but punctuate full sentences and multi-sentence text. On the ellipsis the platforms disagree: Material omits it from buttons and menu items that open a dialog or start a process, while Apple appends it when a menu item or a macOS push button opens a view that needs more input (EV-CTRL-019). Both use an ellipsis to show an action in progress. Keep exclamation marks for real celebrations.
**Evidence:** Material: avoid periods that end single sentences, "particularly in" labels, tooltip text, bulleted lists, dialog body text and hyperlinked text, and use them on multiple or long sentences; "Omit ellipses from menu items or buttons that open a dialog or start a process"; "Use ellipses to indicate an action in progress"; "Exclamation points can come across as shouting or overly friendly", so avoid them "for empty states and common tasks". Apple: button titles take "title-style capitalization and no ending punctuation"; "Append a trailing ellipsis to the title when a push button opens another window, view, or app" (macOS); alert titles that are fragments take no ending punctuation while informative text uses "complete sentences, sentence-style capitalization, and appropriate punctuation"; a button label such as "Checkout" can change to "Checking out…" while an activity indicator shows (EV-CTRL-008).
**Sources:**
- Material Design 3, "Content design: Grammar and punctuation" — https://m3.material.io/foundations/content-design/style-guide/grammar-and-punctuation
- Apple, "Human Interface Guidelines: Alerts", Content and Buttons — https://developer.apple.com/design/human-interface-guidelines/alerts
- Apple, "Human Interface Guidelines: Buttons", iOS, iPadOS — https://developer.apple.com/design/human-interface-guidelines/buttons
**Applies when:** labels, buttons, menu items, tooltips, dialogs and status text: Apple platforms per the HIG; Android and web per Material.

## EV-WRITE-007: Use inclusive language: gender-neutral, people-first, free of idioms and culture-specific references
**Strength:** standard
**Claim:** Avoid needless references to gender, write about disability people-first and never use disability to describe something negative, and replace idioms, colloquialisms and local references with plain words. Consider humour carefully, since it translates poorly and can exclude.
**Evidence:** Apple's Inclusion page rewrites "You can let a subscriber post his or her recipes to your shared folder" as "Subscribers can post recipes to your shared folder", advises "Take a people-first approach when writing about people with disabilities" and avoiding "language that uses a disability to express a negative quality", warns that phrases such as "peanut gallery and grandfathered in" arose from oppressive contexts, and says "Consider carefully before including humor." GOV.UK: "make sure text is gender neutral wherever possible. For example, say 'They can…' rather than 'He or she can…'", and it bans offensive terms about race, disability, gender identity and other characteristics. Material: "References to local places, holidays, and companies won't always make sense to global audiences", and "Idiomatic or colloquial phrases can be confusing if the meaning isn't clear."
**Sources:**
- Apple, "Human Interface Guidelines: Inclusion", Welcoming language, Gender identity and Accessibility — https://developer.apple.com/design/human-interface-guidelines/inclusion
- GOV.UK, "Use the right tone", Writing to GOV.UK standards — https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/writing-guidelines/right-tone/
- Material Design 3, "Global writing: Word choice" — https://m3.material.io/foundations/content-design/global-writing/word-choice
**Applies when:** all UI text, examples, sample data and imagery captions, on any platform; especially products that are localised.
