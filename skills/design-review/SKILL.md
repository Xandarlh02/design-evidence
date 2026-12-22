---
name: design-review
description: Use when reviewing UI code, screens, mockups, or design decisions for usability, conversion, and accessibility problems, or when testing a running app or URL hands-on in a headless browser (does it work, does it look right, is it usable, is it responsive) - reports findings backed by cited evidence from this plugin's evidence library, never invents sources, and only reports, never edits
---

# Design Review

Review UI against the evidence library in this plugin. Every finding you
report must either cite a claim from the library or be labeled as opinion.

## Hard rules

- NEVER invent a claim ID, a source, a statistic, or a study. If the
  library has no claim for a finding, label the finding
  "opinion — no citation" and say so plainly.
- Cite claims by ID and source name, e.g. "(EV-FORM-002, NN/g)". Only cite
  IDs you have actually read in this session.
- Do not dump every rule you read. Report what is wrong with THIS UI,
  ordered by user impact.
- Report only. Never edit, fix or commit anything in the project under
  review.
- Never guess. Anything you did not observe goes under "Could not check",
  with the reason.
- When a claim's "Applies when" names a native platform (iOS, Android) and
  you cite it against a web app, mark the citation "platform guidance,
  applied by analogy".

## Two modes

- **Static**: you have code, a screenshot, a mockup, or a description.
- **Hands-on**: a running app or URL is available and the user asks you to
  test, try or check it (for example on mobile, or for responsiveness).
  If a URL is given and the mode is unclear, ask once which is wanted.

## Static workflow

1. Identify what you are reviewing: what kind of UI is it (form, checkout,
   dashboard, landing page, navigation), and in what form (code files, a
   screenshot, a description)? If you were not told what to review, ask.
2. Read `${CLAUDE_PLUGIN_ROOT}/evidence/INDEX.md` (the environment variable points at this plugin's installed root). Pick the evidence files whose scope matches the UI, typically 2–6. When you are reviewing a whole screen or page (not a single isolated component), also read the `evidence/layout/` files and `evidence/ux-heuristics/heuristics.md`, because layout and heuristics apply to the page as a whole. Read those files fully using their full path under `${CLAUDE_PLUGIN_ROOT}/evidence/`. Do not read evidence files that are irrelevant to the UI at hand, and never cite a file you have not read.
3. **Whole-view layout pass (full pages only).** Before component-level checks, evaluate the screen as a whole: is there a clear visual hierarchy and a single dominant focal point (EV-LAYOUT-001, EV-LAYOUT-002)? Are related elements grouped and is spacing consistent (EV-LAYOUT-004, EV-LAYOUT-006)? Does the reading/scan order match task priority (EV-LAYOUT-003, EV-LAYOUT-010, EV-LAYOUT-011)? Run the Nielsen-10 lens (EV-HEUR-001..010) over the screen and note any heuristic the UI violates. Report these with the same citation rules as everything else; a layout problem with no supporting claim is still "opinion — no citation".
4. Examine the UI systematically against each claim you read: labels,
   validation, layout, actions, contrast, keyboard access, semantics,
   target sizes. For code, read the actual markup and styles; do not guess.
5. Write the review (see Output format).

## Hands-on workflow

References are in `${CLAUDE_PLUGIN_ROOT}/skills/design-review/references/`;
read each in full at its step. Browsers run headless only: never open a
visible window unless `browser-drivers.md` allows the exception, you have
told the user why, and they have agreed in this conversation.

1. **Scope and safety.** Read `hands-on-protocol.md`. Settle URL, journeys,
   viewports, signed-in state; classify the environment (production: read-only).
2. **Assets.** Read the project's own docs, checklists, test config and
   dev-login notes as the protocol lists, then `evidence/INDEX.md` and the
   evidence files that match the app.
3. **Driver.** Read `browser-drivers.md` and pick a headless driver. If none
   is available, stop, say so, and offer static mode.
4. **Delegate the driving** to one subagent, with its model set explicitly.
   Follow any user or project instruction that names the model for browser
   or visual checks; otherwise use the most capable vision model available.
   Brief it per the protocol's subagent contract. If you are already a
   subagent, or cannot delegate for any other reason, drive it yourself
   with the same scope and viewport matrix (the protocol's "Inline
   driving"). Never shrink scope silently.
5. **Re-check.** View the screenshot behind every Blocker and Major,
   confirm each claim ID exists and you read it this session (your reading
   notes suffice; see `report-format.md`), then set final severities and
   the verdict.
6. **Report** as `report-format.md` specifies.
7. **Clean up.** Close every browser, context and process the run opened,
   the subagent's included, and confirm none is still running. Delete the
   run folder and any file the run created elsewhere unless the user asked
   to keep them; if they may want the screenshots, say where they are first
   (report paths die with cleanup).

## Output format

**Static mode.** A readable review, not a rule dump:

- One short paragraph: what was reviewed and the overall state.
- Findings ordered by user impact, each with: what is wrong, where
  (file:line for code), what to do instead, and the citation
  "(EV-XXXX-NNN, Source)". A finding with no supporting claim is labeled
  "opinion — no citation".
- If something is done well and a claim supports it, one short "what's
  already right" list at the end — cited the same way.

Keep the whole review proportionate: a small component gets a short
review. Do not pad.

**Hands-on mode.** Follow `report-format.md` (template, severity, verdict).
