# Hands-on review protocol

Read this before driving any browser in hands-on mode. It covers what to
test, what you may and may not do, how to measure, and what the driver
hands back. It contains no code: when a check needs a measurement, write
the evaluation yourself at run time, keep any script in the run folder (see
`browser-drivers.md` in this folder), and never save it in the project or
in this plugin.

## 1. Scope

Settle these before the first page load. Ask for anything the request does
not make clear.

- **Target URL**, and whether it is a local or test stack or production.
- **Journeys**: the real tasks to walk end to end (for example "search,
  open a result, add it to a list"). Without any, use the app's evident
  core journey and say which one you chose.
- **Viewports**. Default matrix: 360x800, 390x844, 430x932 and 768x1024
  as touch viewports; 1024x768, 1280x800 and 1920x1080 as pointer
  viewports. If the user names fewer or different sizes, use exactly those.
- **Signed in or not.** Signed-out is the default.

## 2. Environment and safety

Classify the target before acting:

- **Local or test stack**: localhost, a private IP address, or a hostname
  the project's own docs call test, staging or preview. Journeys may write
  data here.
- **Everything else is production** and is read-only.

On production, do not sign up, submit a login with a real account, post,
send messages, buy, delete, submit any form that persists data, or make
consent choices beyond what viewing the page requires, unless the user has
explicitly allowed that specific action in this conversation. Stop at the
submit step, report what you would have tested, and list it under "Could
not check".

Signed-in journeys run only against a local or test stack, using the
project's documented dev or test login. Never ask for real credentials and
never type them. If no such login exists, review signed-out and say so.

Keep the request rate moderate: one page at a time, no parallel hammering.
Visit only the agreed pages and the pages the journeys lead to; do not
crawl.

## 3. Project assets

Look for these and read what exists. List the files you used in the
report's "Project rules used" line, or "none found".

- `CLAUDE.md`, `AGENTS.md`, `README*` at the project root.
- UI, design, style and checklist docs: `docs/**/*` with UI, ui, design,
  Design, style or checklist in the name.
- Test setup: `**/playwright.config.*`, `**/e2e/**`, and files with "gate"
  in the name. These name the pages that matter and often the viewports.
- Local stack and login: `**/*dev-login*`, `docker-compose*.yml`, and the
  scripts in `package.json`.
- Design tokens and theme files (colours, spacing scale, type scale).

A project's own UI checklist is a second yardstick. Cite a violation of it
as "project rule: <file>#<section>", kept separate from EV claims. A
project rule never replaces an EV citation and an EV claim never overrides
a project rule; report both when both apply.

## 4. The four lenses

Apply every lens to every agreed page.

**(a) Works.**
- Walk each journey end to end, the way a user would.
- Activate every primary control on each visited page (within the safety
  rules above). Look for dead buttons, links that go nowhere or to "#",
  broken flows and dead ends.
- After every action that should change state (added, saved, toggled,
  counted), re-read the page to confirm the change appeared. Never assume
  it did.
- Record console errors and warnings (name hydration warnings as such),
  uncaught exceptions, and failed requests (4xx, 5xx, blocked).

**(b) Looks right.**
- Spacing rhythm and alignment to a common edge.
- Consistent typography: sizes, weights, line lengths.
- Overlapping elements, clipped or truncated text, broken images.
- Horizontal overflow (see Measurements).
- Consistency with the app's own style: its tokens and its checklist.

**(c) Usable.**
- The Nielsen lens (EV-HEUR-001..010) over each page and journey.
- A keyboard-only pass: tab order follows reading order, focus is always
  visible, nothing traps focus, Escape closes overlays (EV-A11Y-005..008).
- Target sizes by measurement, not by eye.
- Contrast by computed colours on any text that looks weak.
- Every input and control has a visible label and an accessible name.
- With reduced motion requested, large or looping motion stops or is
  replaced.

**(d) Responsive.**
- Every agreed page at every agreed viewport.
- Document width against viewport width at each size.
- How the navigation transforms (for example a menu button on phones) and
  whether it still works.
- Whether the primary action is reachable without hunting.
- Content that disappears or changes order between sizes, and whether that
  loses anything the user needs.

## 5. Measurements

Describe each value you report with the number and its unit.

- **Target size**: the rendered bounding box (width and height in CSS px)
  of each visible interactive element. Compare with 24 by 24 and the
  spacing exception (EV-A11Y-009, EV-A11Y-011). Platform sizes of 44pt and
  48dp (EV-A11Y-010) are platform guidance, applied by analogy, on the web.
  Ignore inline links inside running text, as the claim's exception does.
- **Horizontal overflow**: the document's scroll width against its client
  width. If the scroll width is larger, record both numbers and find the
  element whose right edge sticks out furthest.
- **Contrast**: the computed text colour and the first opaque background
  behind it, the resulting ratio, and the text size and weight, against
  EV-A11Y-001 (4.5:1) or EV-A11Y-002 (3:1 for large text). If the text sits
  on an image or gradient, take a screenshot and mark the ratio "could not
  check".
- **Focus indicator**: after each Tab press, which element has focus and
  whether its outline, border or shadow visibly differs from its unfocused
  state. Back it with an element screenshot.
- **Touch emulation**: on each touch viewport, whether the "pointer:
  coarse" media query matches. Record the result.
- **Broken images**: images that finished loading with a natural width of
  zero.

## 6. Evidence discipline

- Take a full-page screenshot of every page at every viewport, plus a
  cropped or element screenshot for each finding.
- View every screenshot before judging it. A screenshot you have not
  looked at proves nothing.
- Every finding needs an artefact: a screenshot path, a measured value or a
  console or network line.
- Reproduce a finding once before calling it Confirmed. If it does not
  reproduce, or you could only reach it once, call it Suspected.

## 7. Headless gotchas

- Animations and transitions can stall or be caught mid-frame. Request
  reduced motion or wait for animations to finish, and wait for the network
  to go idle and fonts to be ready before measuring or capturing.
- Lazy-loaded images appear only after they are scrolled into view; scroll
  the page first.
- Test stacks often lack images or third-party data. Report that as a
  "test-stack artefact", not a defect.
- Sticky and fixed headers can repeat down a full-page screenshot. That is
  the capture, not the page; confirm in a viewport screenshot.
- Cookie banners cover content. Note it, but it is not a defect unless it
  blocks a journey or cannot be dismissed.
- Without a real touch context, styles conditional on pointer type do not
  apply. If "pointer: coarse" does not match on a touch viewport and the app
  uses pointer media queries, its target-size results at that viewport are
  "could not check".

## 8. Subagent contract

The brief to the driving subagent includes this protocol, the scope, the
environment class, the driver, the run folder and the evidence files to
read. Tell it to stay headless, obey section 2, and report only.

For each page and viewport it returns:

- screenshot paths (absolute);
- the measurements it took, with values;
- console and network lines worth reporting;
- candidate findings, each with lens, proposed severity, evidence and a
  proposed claim ID or project rule (or "opinion — no citation");
- what it could not check, and why.

It ends by confirming it closed its browser and left no process running.
The main session owns final severity, citations and the verdict.

## 9. Inline fallback

Without a subagent tool, the main session follows the same steps itself.
The default matrix shrinks to three viewports (390x844, 768x1024 and
1280x800) unless the user asks for all of them; say so in the report's
Coverage line.
