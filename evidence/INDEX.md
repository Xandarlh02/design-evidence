# Evidence index

Skills read this file first, then open only the files relevant to the task.
One line per file: path, scope, claim IDs.

## Forms and conversion

- evidence/forms/labels.md — label placement, placeholder usage (search-field exception), label visibility, required/optional marking — EV-FORM-001, EV-FORM-002, EV-FORM-003, EV-FORM-004
- evidence/forms/validation.md — inline validation timing, error message content, color-only errors, input preservation, error summaries — EV-FORM-005, EV-FORM-006, EV-FORM-007, EV-FORM-008, EV-FORM-009
- evidence/forms/inputs.md — field width, keyboard and input types, autocomplete/autofill, not asking twice, passwords and paste, choices versus typing, date entry, units and length limits, no change of context on focus or input — EV-FORM-017, EV-FORM-018, EV-FORM-019, EV-FORM-020, EV-FORM-021, EV-FORM-022, EV-FORM-023, EV-FORM-024, EV-FORM-025
- evidence/forms/checkout.md — guest checkout, cost transparency, form field count, single-column layout — EV-FORM-010, EV-FORM-011, EV-FORM-012, EV-FORM-013
- evidence/forms/cta.md — button label specificity, primary/secondary action hierarchy, minimum target size — EV-FORM-014, EV-FORM-015, EV-FORM-016

## Accessibility

- evidence/accessibility/contrast.md — colour contrast for text, UI components, and graphical objects; prohibition on colour-only communication — EV-A11Y-001, EV-A11Y-002, EV-A11Y-003, EV-A11Y-004
- evidence/accessibility/focus.md — focus visibility, focus order, no keyboard trap, full keyboard operability, focus not obscured by sticky content or non-modal overlays, focus appearance (AAA), Apple versus Material focus systems, managing focus for overlays and panes — EV-A11Y-005, EV-A11Y-006, EV-A11Y-007, EV-A11Y-008, EV-A11Y-021, EV-A11Y-022, EV-A11Y-023, EV-A11Y-024
- evidence/accessibility/touch-targets.md — WCAG 2.2 minimum and enhanced (AAA) target size, Apple and Material platform recommendations (Apple default versus minimum sizes, Material 48dp/44dp), spacing exception and spacing around targets — EV-A11Y-009, EV-A11Y-010, EV-A11Y-011, EV-A11Y-017, EV-A11Y-018, EV-A11Y-019, EV-A11Y-020
- evidence/accessibility/aria.md — native HTML over ARIA, programmatic labels, image alt text, heading hierarchy, live regions — EV-A11Y-012, EV-A11Y-013, EV-A11Y-014, EV-A11Y-015, EV-A11Y-016

## Layout and visual hierarchy

- evidence/layout/hierarchy.md — visual hierarchy, single focal point, prominence matches task priority, top and leading placement and right-to-left mirroring — EV-LAYOUT-001, EV-LAYOUT-002, EV-LAYOUT-003, EV-LAYOUT-013
- evidence/layout/spacing.md — proximity grouping, whitespace over borders, consistent spacing scale, Material 8dp scale and container padding, layouts that grow with enlarged text — EV-LAYOUT-004, EV-LAYOUT-005, EV-LAYOUT-006, EV-LAYOUT-014, EV-LAYOUT-015
- evidence/layout/typography.md — readable line length, line spacing, limited type scale — EV-LAYOUT-007, EV-LAYOUT-008, EV-LAYOUT-009
- evidence/layout/scanning.md — F-pattern scanning, front-loading key words, left-alignment over justified — EV-LAYOUT-010, EV-LAYOUT-011, EV-LAYOUT-012

## Typography

- evidence/typography/type-scales.md — platform default and minimum text sizes, named text styles, light weights, number of typefaces, custom fonts and Dynamic Type, fallback scripts, leading by role, tabular figures, all caps — EV-TYPE-001, EV-TYPE-002, EV-TYPE-003, EV-TYPE-004, EV-TYPE-005, EV-TYPE-006, EV-TYPE-007, EV-TYPE-008, EV-TYPE-009
- evidence/typography/legibility-and-scaling.md — text enlargement to 200%, what scales with text, restacking at large sizes, truncation, text-spacing overrides, images of text, rem units on the web, right-to-left text and digits — EV-TYPE-010, EV-TYPE-011, EV-TYPE-012, EV-TYPE-013, EV-TYPE-014, EV-TYPE-015, EV-TYPE-016, EV-TYPE-017, EV-TYPE-018

## Colour

- evidence/color/color-in-practice.md — semantic colour roles, on-colour pairs, one meaning per colour, accent restraint, lightness differences for colour-blind users, cultural meaning, Material container contrast, content-derived colour — EV-COLOR-001, EV-COLOR-002, EV-COLOR-003, EV-COLOR-004, EV-COLOR-005, EV-COLOR-006, EV-COLOR-007, EV-COLOR-008
- evidence/color/dark-mode.md — following the system appearance, in-app theme switch (Apple versus Android), building the dark palette, tonal elevation, contrast in both schemes and contrast preferences, polarity research, translucent materials, icons and images in both appearances — EV-COLOR-009, EV-COLOR-010, EV-COLOR-011, EV-COLOR-012, EV-COLOR-013, EV-COLOR-014, EV-COLOR-015, EV-COLOR-016

## Iconography and images

- evidence/iconography/icons.md — visible labels with icons, simple familiar metaphors, standard icons for standard actions, one icon style, matching text weight, grid and hit area, state by fill, 3:1 contrast for meaningful parts, localising icons, app icons — EV-ICON-001, EV-ICON-002, EV-ICON-003, EV-ICON-004, EV-ICON-005, EV-ICON-006, EV-ICON-007, EV-ICON-008, EV-ICON-009, EV-ICON-010
- evidence/iconography/images.md — image scale factors and formats, text over images (worst-case contrast, scrims), task-relevant imagery, image size, safe areas for cropping, tappable images as buttons — EV-ICON-011, EV-ICON-012, EV-ICON-013, EV-ICON-014, EV-ICON-015, EV-ICON-016

## Navigation and search

- evidence/navigation/structure.md — shallow hierarchy, multiple ways to find pages, consistent navigation and identification, skip links, current location, page titles, breadcrumbs, Back behaviour, local navigation, list-detail panes — EV-NAV-001, EV-NAV-002, EV-NAV-003, EV-NAV-004, EV-NAV-005, EV-NAV-006, EV-NAV-007, EV-NAV-008, EV-NAV-009, EV-NAV-010, EV-NAV-011, EV-NAV-012
- evidence/navigation/bars-and-tabs.md — bottom bar destination counts, navigation versus actions, choosing bar/rail/sidebar by window width, hidden (hamburger) navigation, keeping navigation visible, destination labels, stable destinations, per-section state, in-page tabs, side navigation, sparse top bars — EV-NAV-013, EV-NAV-014, EV-NAV-015, EV-NAV-016, EV-NAV-017, EV-NAV-018, EV-NAV-019, EV-NAV-020, EV-NAV-021, EV-NAV-022, EV-NAV-023
- evidence/search/search-and-filtering.md — search prominence and placement (Apple versus Material on phones), hint text, suggestions, first-query success, scope, no-results pages, filter chips and search tokens, filter categories, applying filters, mobile filter trays — EV-SEARCH-001, EV-SEARCH-002, EV-SEARCH-003, EV-SEARCH-004, EV-SEARCH-005, EV-SEARCH-006, EV-SEARCH-007, EV-SEARCH-008, EV-SEARCH-009, EV-SEARCH-010, EV-SEARCH-011

## Controls

- evidence/controls/buttons.md — high-emphasis button count (Apple versus Material), style versus size for emphasis, verb labels, destructive buttons, accessible names and icon-only buttons, FAB, disabled buttons, pressed and in-progress states — EV-CTRL-001, EV-CTRL-002, EV-CTRL-003, EV-CTRL-004, EV-CTRL-005, EV-CTRL-006, EV-CTRL-007, EV-CTRL-008
- evidence/controls/selection.md — checkbox/radio/switch choice, when selections apply, switch placement and state, positive labels, defaults, radio layout, mixed checkbox state, segmented controls and button groups, sliders and steppers, chips — EV-CTRL-009, EV-CTRL-010, EV-CTRL-011, EV-CTRL-012, EV-CTRL-013, EV-CTRL-014, EV-CTRL-015, EV-CTRL-016, EV-CTRL-017, EV-CTRL-018
- evidence/controls/menus.md — menu item labels, ordering and grouping, unavailable items (dim versus hide), context menus, submenus, action versus choice menus, destructive items, split buttons, menu keyboard behaviour — EV-CTRL-019, EV-CTRL-020, EV-CTRL-021, EV-CTRL-022, EV-CTRL-023, EV-CTRL-024, EV-CTRL-025, EV-CTRL-026, EV-CTRL-027

## Data display

- evidence/data-display/lists-and-collections.md — list versus grid, row anatomy, selection, row actions, swipe alternatives, dividers, pagination versus infinite scroll, list semantics, carousels — EV-DATA-001, EV-DATA-002, EV-DATA-003, EV-DATA-004, EV-DATA-005, EV-DATA-006, EV-DATA-007, EV-DATA-008, EV-DATA-009, EV-DATA-010
- evidence/data-display/cards.md — one subject per card, cards versus lists, card versus control as target, card keyboard behaviour, card content order, card gestures and scrolling — EV-DATA-011, EV-DATA-012, EV-DATA-013, EV-DATA-014, EV-DATA-015, EV-DATA-016
- evidence/data-display/tables-and-charts.md — table semantics, numeric alignment, keeping place in large tables, tables on small screens, sorting and columns, when to chart, chart titles and text alternatives, encoding beyond colour, axes, interactive charts — EV-DATA-017, EV-DATA-018, EV-DATA-019, EV-DATA-020, EV-DATA-021, EV-DATA-022, EV-DATA-023, EV-DATA-024, EV-DATA-025, EV-DATA-026

## Feedback and states

- evidence/feedback/loading-and-progress.md — response-time thresholds, moving indicators, determinate versus indeterminate, honest progress, cancelling long tasks, skeletons and layout stability, indicator placement, naming what is loading, refresh and pull-to-refresh, launch screens — EV-STATE-001, EV-STATE-002, EV-STATE-003, EV-STATE-004, EV-STATE-005, EV-STATE-006, EV-STATE-007, EV-STATE-008, EV-STATE-009, EV-STATE-010, EV-STATE-011
- evidence/feedback/empty-error-success-offline.md — passive status, success confirmation, errors that must not vanish, failures and stalls, offline behaviour, multi-channel feedback and haptics, not updating content under the reader — EV-STATE-012, EV-STATE-013, EV-STATE-014, EV-STATE-015, EV-STATE-016, EV-STATE-017, EV-STATE-018

## Overlays

- evidence/overlays/dialogs-and-alerts.md — when to interrupt, dialogs at launch, confirmations and undo, dialog titles, dialog button labels, button count (Apple versus Material) and order, destructive defaults, Cancel and Escape, web dialog semantics and focus, unsaved-work confirmation — EV-OVERLAY-001, EV-OVERLAY-002, EV-OVERLAY-003, EV-OVERLAY-004, EV-OVERLAY-005, EV-OVERLAY-006, EV-OVERLAY-007, EV-OVERLAY-008, EV-OVERLAY-009, EV-OVERLAY-010, EV-OVERLAY-011
- evidence/overlays/sheets-and-popovers.md — when to use sheets, one modal layer, modal versus nonmodal, sheet dismissal, resizable sheets, overlay type by window size, popovers, iOS action sheets — EV-OVERLAY-012, EV-OVERLAY-013, EV-OVERLAY-014, EV-OVERLAY-015, EV-OVERLAY-016, EV-OVERLAY-017, EV-OVERLAY-018, EV-OVERLAY-019
- evidence/overlays/snackbars-tooltips-notifications.md — snackbar use and timing, announcing status messages, tooltips, content on hover or focus (WCAG 1.4.13), notification content and frequency — EV-OVERLAY-021, EV-OVERLAY-022, EV-OVERLAY-023, EV-OVERLAY-024, EV-OVERLAY-025, EV-OVERLAY-026, EV-OVERLAY-027

## Responsive and input

- evidence/responsive/breakpoints-and-panes.md — window size not device, Material breakpoints versus Apple size classes, pane counts and sizes, same functionality at every size, canonical layouts, adapting live to resizing, using large windows (navigation swap by width is in navigation/bars-and-tabs.md) — EV-RESP-001, EV-RESP-002, EV-RESP-003, EV-RESP-004, EV-RESP-006, EV-RESP-007, EV-RESP-008, EV-RESP-009
- evidence/responsive/margins-safe-areas-reach.md — window margins, safe areas, edge-to-edge drawing, thumb reach, desktop bottom edge, orientation, reflow at 320 CSS px, viewport and zoom, nested scrolling — EV-RESP-010, EV-RESP-011, EV-RESP-012, EV-RESP-013, EV-RESP-014, EV-RESP-015, EV-RESP-016, EV-RESP-017, EV-RESP-018
- evidence/responsive/input-modes.md — input method not inferred from size, never hover-only, gesture and dragging alternatives, pointer cancellation, system gestures, pointer feedback and cursors, keyboard conventions (hover/focus content is in overlays/snackbars-tooltips-notifications.md) — EV-RESP-019, EV-RESP-020, EV-RESP-022, EV-RESP-023, EV-RESP-024, EV-RESP-025, EV-RESP-026, EV-RESP-027

## Motion

- evidence/motion/motion.md — purposeful motion, duration (NN/g versus Material), easing, frequency, interruptible animation, spatial consistency, transition choice, reduced motion, pause/stop/hide, flashing, competing animations — EV-MOTION-001, EV-MOTION-002, EV-MOTION-003, EV-MOTION-004, EV-MOTION-005, EV-MOTION-006, EV-MOTION-007, EV-MOTION-008, EV-MOTION-009, EV-MOTION-010, EV-MOTION-011

## Writing

- evidence/writing/labels-and-microcopy.md — capitalisation (Apple versus Material), consistent terminology, addressing the user, plain language, contractions, punctuation, inclusive language — EV-WRITE-001, EV-WRITE-002, EV-WRITE-003, EV-WRITE-004, EV-WRITE-005, EV-WRITE-006, EV-WRITE-007
- evidence/writing/error-and-status-copy.md — tone of voice research, neutral error copy, empty-state copy, notification character budgets, alt text, chart alt text — EV-WRITE-008, EV-WRITE-009, EV-WRITE-011, EV-WRITE-012, EV-WRITE-013, EV-WRITE-014

## Onboarding and permissions

- evidence/onboarding/onboarding.md — learning by doing versus tutorials, brief skippable onboarding, contextual tips, deferred sign-in, rating prompts — EV-ONBOARD-001, EV-ONBOARD-002, EV-ONBOARD-003, EV-ONBOARD-004, EV-ONBOARD-005
- evidence/onboarding/permissions.md — asking in context, explaining the benefit, pre-permission screens (Apple versus Android), handling denial — EV-ONBOARD-006, EV-ONBOARD-007, EV-ONBOARD-008, EV-ONBOARD-009

## Usability heuristics

- evidence/ux-heuristics/heuristics.md — Nielsen's 10 usability heuristics as a whole-screen review lens — EV-HEUR-001, EV-HEUR-002, EV-HEUR-003, EV-HEUR-004, EV-HEUR-005, EV-HEUR-006, EV-HEUR-007, EV-HEUR-008, EV-HEUR-009, EV-HEUR-010

## SEO and marketing

- evidence/seo/on-page.md — page titles, meta descriptions, heading outline, semantic landmarks, descriptive link text — EV-SEO-001, EV-SEO-002, EV-SEO-003, EV-SEO-004, EV-SEO-005
- evidence/seo/technical.md — mobile-friendliness, Core Web Vitals, image alt/optimisation, structured data, canonicalisation — EV-SEO-006, EV-SEO-007, EV-SEO-008, EV-SEO-009, EV-SEO-010
- evidence/conversion/landing.md — value proposition above the fold, message match, single primary CTA, scannable copy, social proof, directional cues, form friction — EV-CONV-001, EV-CONV-002, EV-CONV-003, EV-CONV-004, EV-CONV-005, EV-CONV-006, EV-CONV-007
