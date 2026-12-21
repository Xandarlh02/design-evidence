# Hands-on report format

Use this for hands-on mode only. Static mode keeps the output format in
the skill's `SKILL.md`, one folder up. `browser-drivers.md` is in this
folder.

## Severity

Judge severity by impact on the user, not by which rule was broken.

- **Blocker**: a core journey cannot be completed; data is lost or wrong; a
  page is unusable at a requested viewport; or keyboard or
  assistive-technology users are locked out of a core path.
- **Major**: the journey completes, but with real friction, confusion or
  wrong feedback; primary content is overlapped, clipped or off-screen at a
  mainstream viewport; or a WCAG AA failure sits on a core path.
- **Minor**: noticeable but local, with an easy workaround, off the core
  path.
- **Polish**: a cosmetic inconsistency.

## Verdict

Apply the rules mechanically, then add one sentence of judgement.

- **Not ready**: one or more Confirmed Blockers.
- **Ship with fixes**: no Blockers, one or more Majors.
- **Ship**: no Blockers and no Majors.
- **No verdict, coverage insufficient**: a core journey, or more than half
  of the requested page and viewport matrix, could not be checked. This
  overrides the three above.

Suspected findings never set the verdict on their own. List them, marked
Suspected, at the severity they would have if confirmed.

## Ranking and length

- Rank by severity, then breadth (how many pages times viewports), then
  position on the core journey (earlier first).
- At most 10 findings in the body. Put the rest under "Also noted", one
  line each.
- No padding and no restating of rules. Each finding says what happens,
  where, and what backs it.
- A citation follows the hard rules in `SKILL.md`: a claim ID you read this
  session with its source, a project rule, or "opinion — no citation".
  Platform claims cited against a web app carry "platform guidance, applied
  by analogy".
- When you read an evidence file, note each claim you may cite with its ID
  and source name. At report time cite from those notes; you need not
  re-open the files. `evidence/INDEX.md` confirms that an ID exists and
  which file holds it, but it carries no source names: an ID you have seen
  only in the INDEX is not citable until you read its file. Never fill in a
  source from memory.

## Template

If a visible browser was used under the exception in `browser-drivers.md`,
the Tested line says "headless: no" followed by the browser used and the
reason. End the report with a short footer for run notes: where the run
folder is and either that it will be deleted (screenshot paths stop
working after cleanup) or that the artefacts are kept at the user's
request, and any `.playwright-mcp/` folder that is not gitignored.

**Several targets in one run** (for example two apps, or a production and
a test URL): open with one combined summary (one line per target with its
verdict, then any finding shared by all targets), then one full section
per target built from the template below, each with its own Verdict,
Tested, Coverage and Could not check lines. The footer comes once, at the
end. Verdicts are never merged across targets.

```
# Hands-on review: <app> (<url>)
Verdict: <Ship | Ship with fixes | Not ready | No verdict, coverage insufficient>. <one sentence why>
Tested: <date>, <driver>, headless: yes, touch emulation: <yes|no>, environment: <production read-only | local/test>
Coverage: <pages> x <viewports> (viewed by eye: <viewports>; measured only: <viewports>); journeys: <list>; signed in: <yes|no>
Project rules used: <files, or none found>; project gate results reused: <which, from when | none>

## Findings
### 1. [Blocker|Major|Minor|Polish] <short title> (Confirmed|Suspected)
Where: <page/route>, <viewport(s)>, <element>, <file:line if known>
What: <what happens, with the measured value or console line>
Why it matters: <EV-XXX-NNN, Source> | <project rule: file#section> | opinion — no citation
Evidence: <absolute screenshot path>

## Also noted
- [Minor] <one line> (<citation or opinion — no citation>) <screenshot>

## Could not check
- <what>, <why>

## What already works
- <one line, cited the same way> (optional, max 5)
```

If every check ran, write "Could not check: none." rather than dropping the
section.

Footer, after the template:

```
Run notes: run folder <absolute path>, <deleted after this report | kept at your request>; <.playwright-mcp/ not gitignored, if so>
```
