# Writing evidence: error, empty-state, notification and alt-text copy

This file covers the wording of messages people meet when something goes wrong, is empty or is announced, and the writing of text alternatives for images and charts. Sources are Nielsen Norman Group (tone-of-voice studies, error-message and empty-state guidelines), the Apple Human Interface Guidelines (Writing, VoiceOver) and Material Design 3 (content design, notifications, alt text, dialogs). EV-WRITE-008 is labelled `research-backed` because the NN/g page reports a survey with measured effects; the rest are `standard` because each rests on an Apple or Material guideline, with NN/g convention-level advice cited alongside. What an error message must contain (the problem and how to fix it), colour-only errors, input preservation and error summaries are already covered by EV-FORM-005 to EV-FORM-009 and EV-HEUR-009; whether an image needs alt text at all is EV-A11Y-014. Confirmation-dialog titles and button labels are EV-OVERLAY-004 and EV-OVERLAY-005.

## EV-WRITE-008: Choose the tone deliberately: conversational and clear earns more trust than playful
**Strength:** research-backed
**Claim:** Decide the product's tone on purpose and vary it with the situation, keeping the voice consistent. In NN/g's testing, casual, conversational and moderately enthusiastic tones did best, but a playful, jokey tone in a serious domain was rated less trustworthy, and trust drove willingness to recommend far more than friendliness did.
**Evidence:** In a survey of 100 American adults rating paired copy samples, NN/g found that "52% of the variability in the desirability scores is explained by trustworthiness" while friendliness "only explains an extra 8%". A funny, irreverent car-insurance sample was rated friendlier by "0.3 points ± 0.2" but less trustworthy by "0.3 points"; a casual but serious bank sample was rated friendlier (0.7) and more trustworthy (0.3) than its formal counterpart. NN/g's companion article defines four tone dimensions (formal–casual, serious–funny, respectful–irreverent, matter-of-fact–enthusiastic) and found the differences users perceived were statistically significant at "p < 0.05" but small, "around 0.5–1 point on a 5-point scale". Apple's Writing page says to "Match your tone to the context", contrasting a direct tone for a payment error with a light one for a reached goal.
**Sources:**
- Kate Moran, "The Impact of Tone of Voice on Users' Brand Perception", Nielsen Norman Group, 2016 (reviewed 2024) — https://www.nngroup.com/articles/tone-voice-users/
- Kate Moran, "The Four Dimensions of Tone of Voice", Nielsen Norman Group, 2016 (reviewed 2023) — https://www.nngroup.com/articles/tone-of-voice-dimensions/
- Apple, "Human Interface Guidelines: Writing", Getting started — https://developer.apple.com/design/human-interface-guidelines/writing
**Applies when:** defining a product's voice and reviewing copy, especially in domains where trust matters (money, health, security) and in error and failure messages.
**Exception:** The study measured US respondents' reactions to short marketing excerpts; NN/g recommends testing tone with your own users rather than assuming the effect transfers.

## EV-WRITE-009: Keep error copy neutral: no jokes, interjections or apologies
**Strength:** standard
**Claim:** Write error messages in a calm, matter-of-fact voice. Leave out "Oops" and "Uh-oh", jokes, apologies and alarm words such as "Warning!", and do not hide the cause behind an unexplained "we". NN/g makes one exception: in a rare total outage, an apology combined with something novel can soften the failure.
**Evidence:** Apple: "Interjections like 'oops!' or 'uh-oh' are typically unnecessary and can sound insincere", and "Unable to load content" is "much clearer" than "We're having trouble loading this content." Material: "Avoid polite expressions, such as 'Please,' 'Sorry,' and 'Thank you,' especially in error messages", allowing "please" only when asking for something inconvenient; dialog headlines should "Avoid apologies ('Sorry for the interruption'), alarm ('Warning!'), or ambiguity ('Are you sure?')". NN/g: "Avoid humor since it can become stale if users encounter the error frequently"; its separate guideline "Mitigate total failure with novelty" applies only when the system cannot serve users at all, such as overloaded servers. NN/g's tone articles also warn that a humorous tone may irritate users who arrive at an error frustrated or see it often (EV-WRITE-008). Problem-and-fix content and blame-free phrasing are EV-FORM-006.
**Sources:**
- Apple, "Human Interface Guidelines: Writing", Best practices — https://developer.apple.com/design/human-interface-guidelines/writing
- Material Design 3, "Global writing: Word choice", Avoid idiomatic, colloquial, and polite expressions — https://m3.material.io/foundations/content-design/global-writing/word-choice
- Material Design 3, "Dialogs: Guidelines", Headline — https://m3.material.io/components/dialogs/guidelines
- Tim Neusesser and Evan Sunwall, "Error-Message Guidelines", Nielsen Norman Group, 2023 — https://www.nngroup.com/articles/error-message-guidelines/
**Applies when:** error messages, failure states and blocking dialogs, on any platform.
**Exception:** Catastrophic outages where users can only wait, per NN/g; even then, keep the message clear about what happened.

## EV-WRITE-011: Empty states say what is missing and give the next step, and never claim "no results" while still loading
**Strength:** standard
**Claim:** Never leave a container blank. Tell people what would appear there and how to add it, with a button or link to the action where possible, in plain words without exclamation marks. Do not show a "No records" message before loading has finished, and do not put information people will need later only in an empty state.
**Evidence:** Apple: "Provide clear next steps on any blank screens"; "guide people on actions they can take, and give them a button or link to do so if possible. Remember that empty states are usually temporary, so don't show crucial information that could then disappear." NN/g: totally empty states leave users unsure whether the system is still working or has failed; a message such as "There are no records to display for the selected date range" restores confidence; showing "No records" and then replacing it with content is "particularly harmful"; and a message like "Star your favorites to list them here" teaches the feature, ideally with a direct link to the task. Material: "Avoid using exclamation marks for empty states and common tasks."
**Sources:**
- Apple, "Human Interface Guidelines: Writing", Best practices — https://developer.apple.com/design/human-interface-guidelines/writing
- Kate Kaplan, "Designing Empty States in Complex Applications: 3 Guidelines", Nielsen Norman Group, 2021 — https://www.nngroup.com/articles/empty-state-interface-design/
- Material Design 3, "Content design: Grammar and punctuation", Use exclamation points sparingly — https://m3.material.io/foundations/content-design/style-guide/grammar-and-punctuation
**Applies when:** empty lists, first-use screens, cleared inboxes, zero-result searches and filters, on any platform; search no-results pages also follow EV-SEARCH-007.

## EV-WRITE-012: Keep notification copy within Material's character budgets, and leave out jokes and negative emoji
**Strength:** standard
**Claim:** Material: keep the title under 29 characters, the collapsed body under 40 and the expanded body under 80, with one or two buttons of one or two words. Avoid dynamic text in titles, because it often breaks the limit once translated, and do not use jokes or emoji that accentuate bad news. What to put first, leaving out the app name and naming the day are EV-OVERLAY-026.
**Evidence:** Material: suggested limits "Title: <29 chars", "Collapsed body: <40 chars", "Expanded body: <80 chars" and "Button: 1-2 buttons (1-2 words each)"; "Don't waste characters on app names, niceties, or unimportant information". It adds "Jokes aren't appropriate for notifications" and "don't use emoji to accentuate bad news". Dynamic text (words that change with the user or context) in titles "often breaks character limits, especially in headlines when translated".
**Sources:**
- Material Design 3, "Content design: Notifications" — https://m3.material.io/foundations/content-design/notifications
**Applies when:** push and system notifications; Android per Material.

## EV-WRITE-013: Alt text describes the image's meaning in its context, briefly, without "image of" or a repeat of the caption
**Strength:** standard
**Claim:** Write alt text that conveys what the image means where it appears, not every visible detail. Keep it short, do not start with "image of" or "picture of", do not repeat the caption, and write different alt text for the same image in different contexts. Material's own pages give two length limits, 125 and 140 characters.
**Evidence:** Material's Alt text page: "Describe the context and overall meaning, rather than focusing on the details"; "The recommended length for alt text is 140 characters", since longer text "may be cut off by some screen readers"; screen readers already announce "image", so "image of" makes them say "image, image of"; "Don't repeat the caption in alt text"; and "The same image should have different alt text in different settings." Material's Writing best practices page instead calls alt text "a short label (up to 125 characters)". Apple's VoiceOver page says to "describe only the information the image itself conveys", because VoiceOver also reads nearby captions, and to "Exclude purely decorative images from VoiceOver." When alt text is required and when it should be empty is EV-A11Y-014.
**Sources:**
- Material Design 3, "Content design: Alt text" — https://m3.material.io/foundations/content-design/alt-text
- Material Design 3, "Writing and text: Best practices", Alternative text — https://m3.material.io/foundations/writing/best-practices
- Apple, "Human Interface Guidelines: VoiceOver", Descriptions — https://developer.apple.com/design/human-interface-guidelines/voiceover
**Applies when:** writing alt text or accessibility labels for informative images: Apple platforms per the HIG; Android and web per Material.

## EV-WRITE-014: Chart alt text states the takeaway and key figures, not every data point
**Strength:** standard
**Claim:** For a chart that supports a point, write alt text that summarises the data and the reason it is shown, with the key figures. For a chart meant for open-ended analysis, describe its structure and point to the data rather than imposing one conclusion. Make any interaction with the chart available to screen reader users.
**Evidence:** Material: "A general formula for chart alt text would be: 'Summary of [data type] + [reason for showing the chart].'"; for editorial charts, "highlight the main takeaway and metrics"; for analysis charts, "mention the general structure, and highlight opportunities for more investigation" and "Don't summarize a chart used for analysis"; "Avoid copying data points"; "Link to the data that generated the chart or graph, if it's available." Apple: "Provide a concise description of each infographic that explains what it conveys. If people can interact with the infographic to get more or different information, make these interactions available to people using VoiceOver, too."
**Sources:**
- Material Design 3, "Content design: Alt text", Charts and graphs — https://m3.material.io/foundations/content-design/alt-text
- Apple, "Human Interface Guidelines: VoiceOver", Descriptions — https://developer.apple.com/design/human-interface-guidelines/voiceover
**Applies when:** charts, graphs, infographics and data visualisations: Apple platforms per the HIG; Android and web per Material.
