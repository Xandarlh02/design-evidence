# Forms evidence: text inputs and data entry

This file covers how individual inputs should be built so people can enter data quickly and accurately: field width, keyboard type, declaring input purpose for autofill, not asking for the same information twice, authentication that does not depend on memory or transcription, when to offer choices instead of typing, date and time entry, units and length limits, and keeping context stable when a field gets focus or changes value. Sources are WCAG 2.2 Understanding documents, the Apple Human Interface Guidelines, Material Design 3, the GOV.UK Design System, web.dev and NN/g. Every claim is labelled `standard` because each rests on a WCAG success criterion or platform guidance; GOV.UK, web.dev and NN/g guidance cited alongside is convention. Label placement and placeholders are covered by EV-FORM-001 to EV-FORM-004, validation timing and error messages by EV-FORM-005 to EV-FORM-009, and programmatic labels by EV-A11Y-013.

## EV-FORM-017: Size each text field to the input it expects, and do not stretch fields across wide screens
**Strength:** standard
**Claim:** Make a text field's width reflect the length of the expected answer, so its size hints at what to enter: short for a postcode or year, longer for an email address. Fields may span the full width on phones, but on wider layouts constrain them with columns, panes or a maximum width. Use a multi-line field when a long answer is expected.
**Evidence:** Apple: "match the size of a text field to the quantity of anticipated text", because "The size of a text field helps people visually gauge the amount of information to provide"; a text field is for a small amount of information and a text view for larger amounts. GOV.UK: help users understand what to enter "by making text inputs the right size for the content they’re intended for." Material: text fields "should only span full-width on compact windows" and "shouldn’t span the full width of expanded, large, or extra-large breakpoints, as it impacts readability"; it offers multi-line and fixed-height layouts for longer responses.
**Sources:**
- Apple, "Human Interface Guidelines: Text fields" — https://developer.apple.com/design/human-interface-guidelines/text-fields
- GOV.UK Design System, "Text input" — https://design-system.service.gov.uk/components/text-input/
- Material Design 3, "Text fields: Guidelines" — https://m3.material.io/components/text-fields/guidelines
**Applies when:** any form with text inputs, on Apple platforms, Android and the web.

## EV-FORM-018: Bring up the keyboard that matches the data, and avoid number inputs for values that are not quantities
**Strength:** standard
**Claim:** Tell the system what kind of data a field takes so touch devices show the right keyboard: email, telephone, URL, a numeric keypad for whole numbers, a decimal keypad for amounts. On the web, use `inputmode="numeric"` on a text input for codes, PINs and account numbers rather than `type="number"`, which adds increment behaviour that can change values by accident.
**Evidence:** Apple: "Choose a keyboard that matches the type of content people are editing"; when a field declares its semantic meaning, the system can provide a matching keyboard and refine its corrections, and a search field can use a search Return key. GOV.UK: for whole numbers "set the inputmode attribute to numeric", for decimals "set inputmode to decimal", and "Do not use <input type="number"> unless your user research shows that there’s a need for it", because users can increment a number by accident while scrolling and get no feedback on invalid entries. web.dev: use `type="email"` and `type="tel"` for the right keyboard, `inputmode="numeric"` for PINs, and do not use `type="number"` "for numbers that aren't meant to be incremented, such as IDs and account numbers."
**Sources:**
- Apple, "Human Interface Guidelines: Virtual keyboards" — https://developer.apple.com/design/human-interface-guidelines/virtual-keyboards
- Apple, "Human Interface Guidelines: Text fields" — https://developer.apple.com/design/human-interface-guidelines/text-fields
- GOV.UK Design System, "Text input" — https://design-system.service.gov.uk/components/text-input/
- web.dev, Sam Dutton, "Sign-in form best practices" — https://web.dev/articles/sign-in-form-best-practices
**Applies when:** fields for numbers, codes, email addresses, phone numbers, URLs and search on touch devices (iOS, iPadOS, Android and mobile web).
**Exception:** GOV.UK notes that some devices cannot enter negative values on the numeric keypad; where negatives are allowed, use a plain text input without `inputmode`.

## EV-FORM-019: Declare the purpose of personal-data fields so browsers and assistive technology can autofill them
**Strength:** standard
**Claim:** For fields that collect information about the user, such as name, email, phone, address, birthday, username and password, mark the purpose in code (on the web, the `autocomplete` attribute with the standard token) so it can be autofilled and presented in other forms. Distinguish a new password from the current one so password managers behave correctly.
**Evidence:** WCAG 2.2 SC 1.3.5 Identify Input Purpose (Level AA) requires that the purpose of each input "collecting information about the user can be programmatically determined" where the purpose is in WCAG's list and the technology supports it; the Understanding document says browser heuristics alone are "not sufficient", and that autofill relieves the user of typing, which helps people "with memory issues, dyslexia, and other disabilities". GOV.UK recommends `autocomplete` on text inputs, such as `postal-code`, and `bday-day`, `bday-month` and `bday-year` on a date of birth. web.dev recommends `autocomplete="username"` on the sign-in email field, `autocomplete="new-password"` for a new password and `autocomplete="current-password"` for an existing one. Apple notes that declaring a field's semantic content type lets the system refine keyboard suggestions.
**Sources:**
- W3C, "Understanding Success Criterion 1.3.5: Identify Input Purpose", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/identify-input-purpose.html
- GOV.UK Design System, "Text input" — https://design-system.service.gov.uk/components/text-input/
- GOV.UK Design System, "Date input" — https://design-system.service.gov.uk/components/date-input/
- web.dev, Sam Dutton, "Sign-in form best practices" — https://web.dev/articles/sign-in-form-best-practices
- Apple, "Human Interface Guidelines: Virtual keyboards" — https://developer.apple.com/design/human-interface-guidelines/virtual-keyboards
**Applies when:** web forms that ask for the user's own details (WCAG Level AA); the Apple guidance applies to text fields on Apple platforms.
**Exception:** SC 1.3.5 covers only information about the user; a field for someone else's details need not expose its purpose.

## EV-FORM-020: Do not ask for the same information twice in one process; prefill it or let people select it
**Strength:** standard
**Claim:** Within a single process, information the user has already given must be filled in for them or offered for selection, for example a "billing address is the same as delivery address" checkbox. Do not make people re-type an email address or password to confirm it; web.dev advises against confirmation fields, although WCAG permits re-entry of a new password as a security exception.
**Evidence:** WCAG 2.2 SC 3.3.7 Redundant Entry (Level A) requires previously entered information that is needed again in the same process to be "auto-populated, or" "available for the user to select", unless re-entry is essential, needed for security, or the earlier information is no longer valid. The Understanding document says browser autocomplete "is not considered sufficient" because the site itself must supply the data, gives the same-as-shipping checkbox as an example, and allows re-validation of a newly created password. web.dev's "Don't double up inputs" says forcing users to enter emails or passwords twice "causes extra work for all users, and increases abandonment rates", and recommends email confirmation and easy password reset instead. Apple suggests prefilling fields with reasonable defaults to minimise decisions and speed entry.
**Sources:**
- W3C, "Understanding Success Criterion 3.3.7: Redundant Entry", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html
- web.dev, Sam Dutton, "Sign-in form best practices" — https://web.dev/articles/sign-in-form-best-practices
- Apple, "Human Interface Guidelines: Entering data" — https://developer.apple.com/design/human-interface-guidelines/entering-data
**Applies when:** multi-step forms, checkouts and sign-up flows (WCAG Level A for web content).
**Exception:** WCAG excepts re-entry that is essential (such as a memory game), required for security, or needed because the earlier information is no longer valid. The criterion does not require storing data between sessions.

## EV-FORM-021: Let password managers and paste work in sign-in, mask passwords with a show option, and never prefill them
**Strength:** standard
**Claim:** Sign-in must not depend on memorising or transcribing anything unless an alternative or an assisting mechanism exists. In practice: allow password managers to fill username and password fields, allow pasting into every authentication field including one-time codes, use a masked password field with a Show password control, and never prefill a password.
**Evidence:** WCAG 2.2 SC 3.3.8 Accessible Authentication (Minimum) (Level AA) forbids a cognitive function test "for any step in an authentication process" unless an alternative, an assisting mechanism, object recognition or personal content is offered; its examples of mechanisms are password-manager support and "copy and paste to reduce the cognitive burden of re-typing". The Understanding document says blocking autofill or paste fails the criterion and shows a one-time-code entry split across separate digit fields, where pasting fills only the first. GOV.UK: "Users often need to copy and paste information into a text input, so do not stop them from doing this." Apple: "Always use a secure text field when your app asks for sensitive data" and "Never prepopulate a password field." web.dev: password inputs should use `type="password"`, and "You should add a Show password toggle".
**Sources:**
- W3C, "Understanding Success Criterion 3.3.8: Accessible Authentication (Minimum)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html
- GOV.UK Design System, "Text input" — https://design-system.service.gov.uk/components/text-input/
- Apple, "Human Interface Guidelines: Text fields" — https://developer.apple.com/design/human-interface-guidelines/text-fields
- Apple, "Human Interface Guidelines: Entering data" — https://developer.apple.com/design/human-interface-guidelines/entering-data
- web.dev, Sam Dutton, "Sign-in form best practices" — https://web.dev/articles/sign-in-form-best-practices
**Applies when:** sign-in, multi-factor and account-recovery screens (WCAG Level AA for web content); the Apple guidance applies to apps on Apple platforms.
**Exception:** WCAG 3.3.8 does not cover creating an account, and at Level AA it excepts tests that ask the user to recognise objects or identify content they supplied.

## EV-FORM-022: Offer choices for constrained values, but let people type data they know by heart
**Strength:** standard
**Claim:** Where the valid answers are a limited, unfamiliar set, let people pick rather than type: Apple says choosing is usually easier than typing. Where people know the answer well, such as their state, quantity or date of birth, typing is faster than hunting through a long list; GOV.UK treats a select menu as a last resort. Match the control to list length: following Apple, a short list suits a pull-down button, a medium-to-long list a picker, and a very large set a list or table.
**Evidence:** Apple's Entering data page: "When possible, offer choices instead of requiring text entry", because choosing is usually easier "even when a keyboard is conveniently available". Apple's Pickers page suits pickers to "medium-to-long lists", a pull-down button to a short list, a list or table to a very large set, and asks for "predictable and logically ordered values". NN/g: "Avoid dropdown boxes when typing may be faster", such as US states, and "Avoid dropdown boxes for data that is highly familiar to your users, such as the day, month, or year of their birth." GOV.UK: the select component "should only be used as a last resort in public-facing services because research shows that some users find selects very difficult to use", listing problems such as trying to type into the select or not realising it scrolls.
**Sources:**
- Apple, "Human Interface Guidelines: Entering data" — https://developer.apple.com/design/human-interface-guidelines/entering-data
- Apple, "Human Interface Guidelines: Pickers" — https://developer.apple.com/design/human-interface-guidelines/pickers
- Nielsen Norman Group, Angie Li, "Dropdowns: Design Guidelines", 2017 — https://www.nngroup.com/articles/drop-down-menus/
- GOV.UK Design System, "Select" — https://design-system.service.gov.uk/components/select/
**Applies when:** deciding between a text field and a picker, select, menu or radio group. Apple's preference is stated for its platforms; the NN/g and GOV.UK guidance is for the web.

## EV-FORM-023: Let people type dates and times, and do not make them scroll a calendar to a distant date such as a birthday
**Strength:** standard
**Claim:** Every date or time picker should also accept typed entry. For dates people already know or can look up, such as a date of birth or a passport issue date, offer text fields (GOV.UK uses separate day, month and year fields with a numeric keypad) rather than a calendar that must be paged back through years. Do not make a calendar-only picker the sole route to a distant date, and reduce minute granularity where exact minutes are not needed.
**Evidence:** Material: "Don’t use a modal date picker to prompt for dates in the distant past or future, such as a date of birth", using a modal date input or docked picker instead; the docked picker makes keyboard entry and the calendar "immediately available". Material's time pickers "are built to toggle to input time pickers to ensure accessible time entry", and "An icon button must be present" for that toggle. Apple's iOS date picker works "using touch, a keyboard, or a pointing device", and its wheels style "supports data entry through built-in or external keyboards"; minute intervals can be increased as long as the interval "divides evenly into 60". GOV.UK: use the date input "when you’re asking users for a date they’ll already know, or can look up without using a calendar"; its examples use three text fields with `inputmode="numeric"`.
**Sources:**
- Material Design 3, "Date pickers: Guidelines" — https://m3.material.io/components/date-pickers/guidelines
- Material Design 3, "Time pickers: Guidelines" — https://m3.material.io/components/time-pickers/guidelines
- Apple, "Human Interface Guidelines: Pickers" — https://developer.apple.com/design/human-interface-guidelines/pickers
- GOV.UK Design System, "Date input" — https://design-system.service.gov.uk/components/date-input/
**Applies when:** any form that asks for a date or time, on Apple platforms, Android and the web.
**Exception:** GOV.UK says not to use the date input when users are unlikely to know the exact date of the event being asked about.

## EV-FORM-024: Show units as prefixes or suffixes and length limits as counters; do not silently truncate input
**Strength:** standard
**Claim:** Put fixed context such as a currency symbol, unit or email domain in a prefix or suffix beside the input rather than expecting people to type it. If a field has a length limit, show a character or word counter and say what the limit is; avoid hard limits that cut off pasted text without telling the user. Format numbers for the user's locale.
**Evidence:** Material: "Use prefix and suffix text to show entry limits and what kind of information is required", and "Use character or word counters when text fields have length limits"; its accessibility page says a counter's label should state current and allowed characters. GOV.UK: "Use prefixes and suffixes to help users enter things like currencies and measurements"; using `maxlength` gives "no feedback to users that their text input is truncated", especially for pasted text, and if a limit must be enforced, "inform the user of the limit in the hint, but allow them to provide more information." Apple recommends a number formatter for numeric fields but warns "Don’t assume the actual presentation of data", since formatting varies by locale.
**Sources:**
- Material Design 3, "Text fields: Guidelines" — https://m3.material.io/components/text-fields/guidelines
- Material Design 3, "Text fields: Accessibility" — https://m3.material.io/components/text-fields/accessibility
- GOV.UK Design System, "Text input" — https://design-system.service.gov.uk/components/text-input/
- Apple, "Human Interface Guidelines: Text fields" — https://developer.apple.com/design/human-interface-guidelines/text-fields
**Applies when:** fields for money, measurements, domains and any field with a length limit, on any platform.

## EV-FORM-025: Focusing a field or changing its value must not change the context without warning
**Strength:** standard
**Claim:** Moving focus into a field must never submit a form, open a new window or move focus elsewhere. Changing a control's value, by ticking a checkbox, typing, or picking an option in a select or radio group, must not navigate to a new page or otherwise change context unless the user was told beforehand; let a separate submit button trigger the change instead.
**Evidence:** WCAG 2.2 SC 3.2.1 On Focus (Level A): "When any user interface component receives focus, it does not initiate a change of context", with examples including forms submitted on focus and new windows. SC 3.2.2 On Input (Level A): "Changing the setting of any user interface component does not automatically cause a change of context unless the user has been advised of the behavior before using the component"; the Understanding document counts checking a checkbox, entering text and changing a list selection as changing a setting, and lists a submit button as a sufficient technique. Revealing extra fields in the same form is not a change of context in its examples. NN/g's checkbox article calls it "jarring" when a site moves users to the next page as soon as they select an option.
**Sources:**
- W3C, "Understanding Success Criterion 3.2.1: On Focus", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/on-focus.html
- W3C, "Understanding Success Criterion 3.2.2: On Input", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/on-input.html
- Nielsen Norman Group, Jakob Nielsen, "Checkboxes vs. Radio Buttons", 2004 — https://www.nngroup.com/articles/checkboxes-vs-radio-buttons/
**Applies when:** all web forms and controls (WCAG Level A), including select menus used for navigation and auto-advancing code or phone-number fields.
**Exception:** Auto-advancing between fields can meet SC 3.2.2 if the behaviour is described to the user before they use the fields, as in the Understanding document's phone-number example.
