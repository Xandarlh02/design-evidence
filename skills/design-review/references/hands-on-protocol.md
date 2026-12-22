# Hands-on review protocol

Read this before driving any browser in hands-on mode. It covers what to
test, what you may and may not do, how to measure, and what the driver
hands back. It contains no code: when a check needs a measurement, write
the evaluation yourself at run time, pass it inline or keep it in the run
folder (see `browser-drivers.md` in this folder), and never save it in the
project or in this plugin.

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
crawl. Apps often rate-limit, and a full viewport matrix sends many
requests: pace page loads, and if a response comes back 429 (too many
requests), slow down, note which pages were affected, and list any check
it blocked under "Could not check". A 429 caused by the run's own pace is
not a defect of the app.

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

If the project has its own UI gate or browser test suite, reuse it rather
than duplicate it. Where its latest results, screenshots or isolated test
stack cover part of the scope, use them (say which, and from when) and
spend the run on what it does not cover. Run it only if the user asks or
the project's docs require it before a review. Such a gate is usually
heavy: while it runs, do not start other heavy jobs (image builds, other
test suites, your own browser run), and never edit it.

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

- **Viewport check, first, at every viewport**: read the page's inner
  width and height, its device pixel ratio and the visual viewport scale.
  The inner size must equal the requested viewport, the device pixel ratio
  must equal the scale factor you set (1 if none), and the visual viewport
  scale must be 1. Browser profiles can carry a page zoom (a profile zoomed
  to 90% renders a 1280 px window as about 1422 CSS px). If the inner width
  differs from the requested width, do not measure yet: fix it (a fresh
  browser context with the viewport set explicitly, see
  `browser-drivers.md`, or reset the zoom) and check again. If it cannot be
  fixed, record the actual CSS width and list that viewport under "Could
  not check". One case is the page's fault, not the driver's: in a mobile
  context, a page with no viewport meta tag is laid out about 980 px wide.
  Report that as a finding and measure as rendered.
- **Target size**: the rendered bounding box (width and height in CSS px)
  of each visible interactive element, compared with 24 by 24
  (EV-A11Y-009). Platform sizes of 44pt and 48dp (EV-A11Y-010) are
  platform guidance, applied by analogy, on the web.
  - An input wrapped in, or linked to, a `<label>` is activated by clicking
    the label, so measure the label's box, not only the input's.
  - Spacing exception (EV-A11Y-009, EV-A11Y-011): a target smaller than 24
    by 24 still passes if a 24 px diameter circle centred on its bounding
    box intersects no other target and no other undersized target's circle.
    In practice, for each undersized target: its centre must be at least
    12 px from the nearest point of every other target's box, and at least
    24 px from the centre of every other undersized target. Report the
    distances you measured.
  - Inline exception: a link inside a sentence or paragraph, whose height
    is set by the line height, is exempt. Links in navigation, menus,
    footers, lists of links, and links styled as buttons are not inline;
    measure them like any other target.
- **Horizontal overflow**: the document's scroll width against its client
  width. If the scroll width is larger, record both numbers and find the
  element whose right edge sticks out furthest.
- **Contrast**: the text colour, the background actually behind it, the
  resulting ratio, and the text size and weight, against EV-A11Y-001
  (4.5:1) or EV-A11Y-002 (3:1 for large text). Computed colours alone
  mislead when the text colour or any background behind it is
  semi-transparent, or an ancestor has opacity below 1: blend each layer
  over the one beneath it, from the first opaque backdrop upwards, and use
  the blended colours. When the text sits on a gradient, image or video,
  sample the rendered pixels from a screenshot next to the glyphs and use
  the worst-case pixel. If neither is possible, mark that ratio "Could not
  check"; never estimate it by eye.
- **Focus indicator**: after each Tab press, which element has focus and
  whether its outline, border or shadow visibly differs from its unfocused
  state. Back it with an element screenshot.
- **Touch emulation**: on each touch viewport, whether the "pointer:
  coarse" media query matches, checked in the page before measuring.
  Record the result; `browser-drivers.md` says how to get a context where
  it does.
- **Broken images**: images that finished loading with a natural width of
  zero.

## 6. Evidence discipline

- Take a viewport-sized screenshot of every page at every viewport, plus a
  cropped or element screenshot for each finding. Take a full-page
  screenshot only where a finding needs the whole page (usually on a
  phone viewport, for content far below the fold).
- Measurements run at every viewport; viewing does not have to. View a
  representative sample per page (of the agreed viewports, at least the
  narrowest phone, a tablet and a desktop one, plus any viewport where a
  measurement or console line flagged something) and every screenshot
  behind a finding.
- Never judge a screenshot you have not viewed; it proves nothing. Say in
  the Coverage line which viewports were viewed and which were measured
  only.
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
- Under mobile emulation, a Playwright tap or click can fail claiming that
  another element "intercepts pointer events" when nothing covers the
  target. As with animations, confirm before reporting: scroll the target
  into view, let motion settle, and ask the page which element is at the
  target's centre point (`document.elementFromPoint`). If that is the
  target or something inside it, the message is a driver artefact; activate
  the target another way (keyboard, or a click dispatched on the element)
  and do not report an overlap. Only if another element is on top is it an
  overlap finding, backed by a screenshot.
- Third-party sign-in prompts (for example Google One Tap) behave
  differently in a headless browser with no signed-in account: they may
  not show, or may redirect without feedback. Report the user-visible
  effect as Suspected and note it as a likely test artefact; a headless
  run cannot confirm it.

## 8. Subagent contract

The brief to the driving subagent includes this protocol, the scope, the
environment class, the driver, the run folder and the evidence files to
read. Tell it to stay headless, obey section 2, and report only.

For each page and viewport it returns:

- the viewport check values (inner width, device pixel ratio, "pointer:
  coarse");
- screenshot paths (absolute), marking which ones it viewed;
- the measurements it took, with values;
- console and network lines worth reporting;
- candidate findings, each with lens, proposed severity, evidence and a
  proposed claim ID or project rule (or "opinion — no citation");
- what it could not check, and why.

It ends by confirming it closed its browser and left no process running.
The session that delegated owns final severity, citations and the verdict.

## 9. Inline driving

When you are already running as a subagent, have no subagent tool, or
cannot delegate for another reason, drive the browser yourself with the
same steps, the same scope and the requested viewport matrix (the default
matrix if none was named). Do not shrink the matrix, the pages or the
journeys on your own. If you must shrink (for example the run cannot
finish otherwise), say what you dropped and why under "Could not check"
and in the Coverage line; the verdict rules on coverage still apply.
