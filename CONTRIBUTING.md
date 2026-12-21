# Contributing

This project accepts new claims, corrections, and better sources. The bar
is the same for maintainers and contributors: no source, no ship.

## The claim format

The claim is the atomic unit: one recommendation, one citation block. Every
claim in `evidence/` uses this structure exactly:

    ## EV-FORM-001: Top-aligned labels outperform left-aligned labels
    **Strength:** research-backed
    **Claim:** Place field labels above inputs, not beside them. Top-aligned
    labels reduce completion time and avoid truncation on narrow viewports.
    **Evidence:** One or two sentences summarizing what the source actually
    found or requires, in your own words.
    **Sources:**
    - Author/Org, "Title", Year — https://example.com/the-actual-page
    **Applies when:** the context where this holds.
    **Exception:** known cases where it does not (omit if none).

Cross-references to other claims go in the Evidence text ("covered by
EV-A11Y-004", "see EV-RESP-016"), not in extra fields.

## Rules

1. Every claim carries at least one working, publicly reachable URL. If the
   best source is paywalled, say so and link the public abstract or summary.
2. Strength is exactly one of:
   - `research-backed` — the cited page itself reports a published study or
     measured data.
   - `standard` — a normative specification or platform guideline (WCAG,
     Apple HIG, Material 3).
   - `convention` — widely adopted practice with no controlled study.
   Do not dress convention up as research. When unsure, label lower. Name
   WCAG Level AAA criteria as such in the Evidence.
3. Claim IDs (`EV-<DOMAIN>-<NNN>`) are stable and never reused. A deleted or
   merged claim leaves a gap in the numbering and is listed under "Retired
   IDs" below. Never renumber.
4. Write evidence text in your own words from the source itself. Read the
   source before citing it; do not cite from memory or from a summary of a
   summary. Quotes are verbatim and short, and every number (pt, dp, px, ms,
   ratios, counts) must appear in the source exactly as written.
5. Qualifying sources: W3C/WAI (WCAG and its Understanding documents, ARIA
   and the ARIA Authoring Practices Guide, WAI tutorials, CSS
   specifications), Apple Human Interface Guidelines and Apple Developer
   docs, Material Design 3 and Android Developers docs, Nielsen Norman
   Group, Baymard Institute free articles, GOV.UK Design System, Service
   Manual and GOV.UK writing guidance, Google Search Central official docs,
   web.dev, WebAIM surveys, published papers, and Butterick's Practical
   Typography (free web book). Secondhand blog posts, Medium, vendor
   marketing and Wikipedia do not qualify.
6. When you add, change, or remove a claim, update `evidence/INDEX.md` in
   the same commit.
7. Prose standard: plain, direct writing. No emoji, no filler.
8. No duplicates. If an existing claim covers the point, extend it or
   cross-reference its ID instead of writing a second claim.

## Platform differences

Where Apple and Material speak to the same question, write one claim that
states each platform's position and cites both. Where they disagree, say so
plainly in the title or the Claim (model: EV-A11Y-019, EV-SEARCH-002). Do
not average the two or pick a winner.

## Honest "Applies when"

"Applies when" names the platform the source speaks for: "iOS and iPadOS
apps" for Apple guidance, "Android and web per Material" for Material.
Claim web applicability only when the source does or WCAG backs it. Skills
that cite native-platform guidance against a web app mark it "platform
guidance, applied by analogy".

## Reading sources that render with JavaScript

- **Apple HIG** pages are JavaScript shells. Cite the human URL
  (`https://developer.apple.com/design/human-interface-guidelines/<slug>`);
  the text is in the JSON at
  `https://developer.apple.com/tutorials/data/design/human-interface-guidelines/<slug>.json`.
- **Material 3** pages are client-rendered. Verify the rendered content and
  cite the final URL after redirects; a plain HTTP 200 proves nothing.
- **w3.org** blocks automated clients. Take verbatim text from the W3C
  GitHub sources (for example w3c/wcag, w3c/wai-tutorials, w3c/aria-practices,
  w3c/csswg-drafts), confirm the live page says the same, and cite the
  w3.org URL. Never change the User-Agent to get past a block.

## Claim ID prefixes

Current highest ID per prefix. New claims take the next number.

| Prefix | Domain | Highest ID |
| --- | --- | --- |
| EV-A11Y | accessibility | EV-A11Y-024 |
| EV-COLOR | colour and dark mode | EV-COLOR-016 |
| EV-CONV | landing-page conversion | EV-CONV-007 |
| EV-CTRL | controls (buttons, selection, menus) | EV-CTRL-027 |
| EV-DATA | data display (lists, cards, tables, charts) | EV-DATA-026 |
| EV-FORM | forms and inputs | EV-FORM-025 |
| EV-HEUR | usability heuristics | EV-HEUR-010 |
| EV-ICON | icons and images | EV-ICON-016 |
| EV-LAYOUT | layout and visual hierarchy | EV-LAYOUT-015 |
| EV-MOTION | motion | EV-MOTION-011 |
| EV-NAV | navigation | EV-NAV-023 |
| EV-ONBOARD | onboarding and permissions | EV-ONBOARD-009 |
| EV-OVERLAY | dialogs, sheets, popovers, snackbars, tooltips, notifications | EV-OVERLAY-027 |
| EV-RESP | responsive layout and input modes | EV-RESP-027 |
| EV-SEARCH | search and filtering | EV-SEARCH-011 |
| EV-SEO | SEO | EV-SEO-010 |
| EV-STATE | feedback, loading and states | EV-STATE-018 |
| EV-TYPE | typography | EV-TYPE-018 |
| EV-WRITE | writing | EV-WRITE-014 |

### Retired IDs

- EV-OVERLAY-020 retired, merged into EV-A11Y-021 (focus not obscured by non-modal overlays).
- EV-RESP-005 retired, merged into EV-NAV-015 (navigation component by window width).
- EV-RESP-021 retired, merged into EV-OVERLAY-025 (content on hover or focus).
- EV-WRITE-010 retired, merged into EV-OVERLAY-004 (confirmation titles) and EV-OVERLAY-005 (dialog button labels).

## What gets a PR rejected

- A claim with no URL, a dead URL, or a URL that does not support the claim.
- Copied text from a paywalled or copyrighted source.
- A `research-backed` label on something that is actually convention.
- Executable code of any kind. This plugin ships no executable code —
  markdown, JSON, and script-free test fixtures only. Files under
  `skills/*/references/` are prose only, and test fixtures stay script-free
  HTML.
