# Browser drivers

Read this before opening any browser in hands-on mode.

## Headless only

Headless is the default and the only standard path. Never open a visible
browser window. A driver whose headless setting you cannot confirm is
treated as visible and is not launched.

## Preference order

1. **Playwright MCP tools**: tool names containing "playwright" and
   "browser_", for example `mcp__plugin_playwright_playwright__browser_navigate`.
   Use them only if the server is confirmed headless BEFORE the first call:
   the arguments in its launch configuration (the `.mcp.json` or MCP
   settings that start it) include `--headless`, or the environment sets
   `PLAYWRIGHT_MCP_HEADLESS`. If you cannot confirm either, do not call any
   of its tools; move to option 2. The server shares one browser between
   all callers, so only one subagent may drive it at a time; never split
   the page matrix across parallel subagents on this driver.
2. **The project's own Playwright**, from its `node_modules` or its e2e
   setup. Set headless explicitly at launch, and use a touch and mobile
   context for touch viewports. Throwaway scripts go in the run folder,
   never in the project and never in this plugin.
3. **Neither available**: stop and say so, and offer a static review
   instead. Do not install packages or browsers unless the user asks.

## The exception: a visible browser

A headed browser, or a browser extension that drives the user's own
browser, is an exception, not a fallback. Use one only when all of these
hold:

- a specific check cannot be done headless (for example, the user
  explicitly asks to test a flow in their real signed-in session);
- you have told the user which check needs it and why;
- the user has said yes in this conversation.

The report's "Tested" line then states which visible browser was used and
why. "The headless driver is missing" or "it would be quicker" are not
reasons; in that case follow option 3.

## Loading tools

If the browser tools are deferred, load every one you expect to need in a
single ToolSearch call.

## Run folder and artefacts

- Create one run folder under the OS temp directory or the session
  scratchpad: `design-review/<host>-<yyyymmdd-hhmm>/`.
- Name screenshots `<page>__<w>x<h>[__<state>].png` and record each by its
  absolute path.
- Never write into the repository under review.
- Playwright MCP may drop snapshot and console files into a
  `.playwright-mcp/` folder in the working directory. Check whether that
  folder is gitignored; if it is not, say so in the report footer. Do not
  edit the user's `.gitignore`.

## Per-driver notes

- **Playwright MCP**: resizing sets the window size only; it does not make
  the page a touch device. On each touch viewport, run the "pointer:
  coarse" check from the protocol and record the result in the report's
  "touch emulation" field.
- **Project Playwright**: create a context with the touch and mobile flags
  set and a device scale factor (2 or 3 for phones), so touch-only styles
  and pointer media queries apply.

## Teardown

- Close every page, context and browser the run opened, including any the
  subagent opened.
- Confirm that no browser process started by the run is still running.
  Stop only processes the run started.
- Delete the run folder after the report is delivered, unless the user
  wants it kept. If they might want the screenshots, tell them the folder
  path before deleting it.
