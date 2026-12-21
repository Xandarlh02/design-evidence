# design-evidence

A Claude Code plugin for UI/UX work that can show its sources.

Most design advice from AI tools is confident and unsourced. This plugin
takes the opposite approach: it ships a curated library of design best
practices in which every claim carries a citation to a real, publicly
reachable source — Apple's Human Interface Guidelines, Material Design 3,
Android Developers, WCAG and other W3C WAI material (ARIA Authoring
Practices, WAI tutorials, CSS specifications), Nielsen Norman Group,
Baymard Institute, the GOV.UK Design System and GOV.UK writing guidance,
Google Search Central, web.dev, WebAIM and Butterick's Practical
Typography. Claims are labeled honestly: `research-backed` when there is
published data, `standard` when a spec or platform guideline requires it,
and `convention` when it is common practice with no study behind it. Where
Apple and Material disagree, the claim says so instead of picking a winner.

## What you get

- **evidence/** — the knowledge base: over 300 claims, each with a stable ID
  (like `EV-FORM-003`), a strength label, and sources you can check
  yourself. Domains covered: forms and inputs, accessibility, layout,
  typography, colour and dark mode, icons and images, navigation, search,
  controls, data display, feedback and loading states, overlays, responsive
  layout and input modes, motion, writing, onboarding and permissions,
  usability heuristics, SEO, and landing-page conversion.
- **design-review** — a skill that reviews UI code, screens, or mockups and
  cites the evidence behind every finding. Recommendations it cannot back
  up are labeled as opinion. In hands-on mode it tests a running app or URL
  in a headless browser through four lenses (does it work, does it look
  right, is it usable, is it responsive), by default at 360, 390, 430, 768,
  1024, 1280 and 1920 px wide, and returns a report with a verdict and a severity per
  finding. It uses the project's own UI checklist as a second yardstick. It
  only reports; it never edits, fixes or commits.
- **seo-helper** — a skill that either audits an existing marketing or landing
  page for SEO and conversion problems (with citations), or generates a
  self-contained HTML landing-page mockup with every structural choice
  annotated by its backing claim. Generated pages are throwaway mockups, not
  production code.

## Install

```
/plugin marketplace add xandarlh02/design-evidence
/plugin install design-evidence
```

Hands-on mode needs a headless browser you already have: Playwright MCP
configured headless (`--headless` in its args, or `PLAYWRIGHT_MCP_HEADLESS`
set), or Playwright in the project under review. Without one, the skill
offers a static review instead.

## Security posture

The plugin contains no executable code — no scripts, no dependencies, no
build step. It installs markdown, JSON, and script-free HTML test fixtures
you can read. Hands-on mode drives a headless browser you already have and
installs nothing unless you ask. Any measurement code it needs is written at
run time into a temporary folder, never into your repository. Production
URLs are treated as read-only.

## Contributing

Claims live or die by their sources. See CONTRIBUTING.md for the claim
format and the bar a pull request has to meet.
