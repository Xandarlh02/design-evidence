# Accessibility evidence: keyboard focus

This file covers WCAG 2.2 requirements for keyboard operability and focus management. The claims address focus visibility, focus order, the prohibition on keyboard traps, and the requirement that all functionality be reachable by keyboard alone. Each claim cites the relevant W3C Understanding document; EV-A11Y-005 to EV-A11Y-008 are normative Level A or AA requirements under WCAG 2.2. EV-A11Y-021 to EV-A11Y-024 add focus not obscured, focus appearance (Level AAA), platform focus systems and focus movement, drawing also on Apple's Human Interface Guidelines and Material Design 3; all are labelled `standard`.

## EV-A11Y-005: Keyboard focus must be visibly indicated
**Strength:** standard
**Claim:** Any keyboard-operable interface must have a mode in which the focus indicator is visible, showing keyboard users which element will receive their next input.
**Evidence:** WCAG 2.2 SC 2.4.7 Focus Visible (Level AA) requires that there is a mode of operation where the keyboard focus indicator is visible. The criterion applies to all keyboard-operable elements; removing the browser's default outline without providing an equivalent replacement indicator violates this requirement.
**Sources:**
- W3C, "Understanding SC 2.4.7: Focus Visible", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
**Applies when:** all interactive elements reachable by keyboard, including links, buttons, form controls, and custom components.

## EV-A11Y-006: Focus order must follow the meaning and reading order of the page
**Strength:** standard
**Claim:** Focusable components must receive focus in an order that preserves the meaning and operability of the page.
**Evidence:** WCAG 2.2 SC 2.4.3 Focus Order (Level A) requires that sequential keyboard navigation moves through interactive elements in an order consistent with the content's logical relationships. The criterion does not mandate that focus order mirror the visual layout exactly; it requires only that the sequence preserve meaning and allow the user to control the interface effectively. Multiple valid orderings are acceptable provided both conditions are met.
**Sources:**
- W3C, "Understanding SC 2.4.3: Focus Order", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
**Applies when:** any page or view with more than one focusable element, and especially when DOM order diverges from visual order through CSS positioning or dynamic insertion.

## EV-A11Y-007: Keyboard users must never get trapped in a component
**Strength:** standard
**Claim:** If keyboard focus can be moved into a component, it must also be possible to move focus away from that component using only the keyboard. If a non-standard key combination is required to exit, users must be told what it is.
**Evidence:** WCAG 2.2 SC 2.1.2 No Keyboard Trap (Level A) states that focus must be escapable from any component a keyboard user can enter. Exiting via Tab, arrow keys, or standard methods such as Escape requires no additional disclosure. If a non-standard keystroke is needed, the interface must advise users of that method before they become trapped.
**Sources:**
- W3C, "Understanding SC 2.1.2: No Keyboard Trap", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html
**Applies when:** modal dialogs, date pickers, custom select menus, carousels, and any component that captures or constrains keyboard focus.

## EV-A11Y-008: All functionality must be operable by keyboard alone
**Strength:** standard
**Claim:** Every action available via pointer must also be available through a keyboard interface, without requiring specific timing for individual keystrokes.
**Evidence:** WCAG 2.2 SC 2.1.1 Keyboard (Level A) requires that all content functionality be operable through a keyboard interface. The sole exception covers functions whose underlying operation is inherently path-dependent — such as freehand drawing — rather than endpoint-dependent. Tasks such as resizing, dragging to a specific location, and selecting text do not qualify for the exception because they require only endpoint information, not a continuous movement path.
**Sources:**
- W3C, "Understanding SC 2.1.1: Keyboard", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
**Applies when:** all interactive functionality, including drag-and-drop, hover menus, gesture-triggered actions, and any control activated by mouse or touch.
**Exception:** Functions that inherently depend on the path of the user's movement and not just the start and end points — for example, freehand drawing or handwriting input.

## EV-A11Y-021: Sticky headers, footers and banners must not hide the focused element
**Strength:** standard
**Claim:** When an element receives keyboard focus, author-created content such as a sticky header or footer, cookie banner, chat panel, toast or other non-modal overlay must not cover it entirely (Level AA); ideally no part of it should be covered (Level AAA). Use scroll padding, make the overlay push or reflow content, close it when focus leaves or with Escape, or make it modal.
**Evidence:** WCAG 2.2 SC 2.4.11 Focus Not Obscured (Minimum) (Level AA) requires that a focused component "is not entirely hidden due to author-created content"; SC 2.4.12 Focus Not Obscured (Enhanced) (Level AAA) requires that "no part of the component is hidden". The Understanding documents name sticky footers, sticky headers and non-modal dialogs as typical causes, say a cookie banner fails if it entirely obscures the focused component, and list making the banner modal, using scroll padding, displacing or reflowing content, or hiding the overlay when focus leaves it or on Escape as ways to pass; a properly built modal dialog always passes. User-opened persistent content such as a chat window can pass if the user can reveal the focused item without moving focus, for example by pressing Escape. The Reflow Understanding document adds that fixed or sticky content which works at large viewports can obscure focus once the page is zoomed. Material 3 makes the page body shrink when a standard side sheet opens, and asks that snackbars on web not fully cover elements in focus. Focus visibility itself is EV-A11Y-005.
**Sources:**
- W3C, "Understanding SC 2.4.11: Focus Not Obscured (Minimum)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html
- W3C, "Understanding SC 2.4.12: Focus Not Obscured (Enhanced)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-enhanced.html
- W3C, "Understanding SC 1.4.10: Reflow", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
- Google, "Side sheets: Guidelines", Material Design 3 — https://m3.material.io/components/side-sheets/guidelines
- Google, "Snackbar: Guidelines", Material Design 3 — https://m3.material.io/components/snackbar/guidelines
**Applies when:** web pages with sticky or fixed headers, footers, toolbars, side panels, toasts, chat widgets or consent banners; 2.4.11 for AA conformance, 2.4.12 for AAA.
**Exception:** Content the user has repositioned (only initial positions are assessed), and user-opened content that the user can move out of the way without advancing focus.

## EV-A11Y-022: Make custom focus indicators at least as large as a 2 CSS px outline with 3:1 change contrast (WCAG Level AAA)
**Strength:** standard
**Claim:** When you style your own focus indicator, give it an area at least equal to a 2 CSS pixel thick perimeter of the component and a contrast ratio of at least 3:1 between its focused and unfocused pixels. A solid 2 px outline around the component is the simplest way to meet this. This sets a size and contrast level for the visible focus required by EV-A11Y-005.
**Evidence:** WCAG 2.2 SC 2.4.13 Focus Appearance (Level AAA) requires that the visible focus indicator area "is at least as large as the area of a 2 CSS pixel thick perimeter of the unfocused component or sub-component" and "has a contrast ratio of at least 3:1 between the same pixels in the focused and unfocused states". The Understanding document says the simplest way to meet the size requirement is a solid 2 CSS pixel thick outline. Exceptions apply when the user agent determines the indicator or when the author has not modified the default indicator or its background. Material 3 likewise gives focused elements a ring-like keyboard focus indicator, and applies a focus state layer at 10% opacity.
**Sources:**
- W3C, "Understanding SC 2.4.13: Focus Appearance", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance.html
- Material Design 3, "States: Applying states", Focused — https://m3.material.io/foundations/interaction/states/applying-states
- Material Design 3, "States: State layers" — https://m3.material.io/foundations/interaction/states/state-layers
**Applies when:** any web interface that replaces or restyles the browser's default focus indicator; required only for Level AAA conformance.
**Exception:** The focus indicator is determined by the user agent and cannot be adjusted by the author, or neither the indicator nor its background colour has been modified by the author.

## EV-A11Y-023: Follow the platform focus system: Apple native apps rely on system focus effects and Full Keyboard Access; Material gives every interactive component a focus state
**Strength:** standard
**Claim:** In iPadOS and macOS apps, use the system-provided focus effects and support custom focus only for content elements such as list items, text fields and search fields, leaving controls like buttons, sliders and toggles to Full Keyboard Access; in tvOS every element must be focusable. On Android and the web per Material, every interactive component has a focus state with a visible keyboard focus ring. The platforms disagree on whether ordinary controls take part in the app's own focus order.
**Evidence:** Apple's Focus and selection guidance says to "Rely on system-provided focus effects", and that in iPadOS and macOS full keyboard access lets people reach every control, so apps "only need to support focus for content elements" and not controls such as buttons, sliders and toggles, while tvOS apps must let people focus every element. It recommends a focus ring for text and search fields and a highlight for list and collection rows. Apple's Keyboards guidance says iPadOS apps should avoid supporting keyboard navigation for controls and let Full Keyboard Access handle them. Material 3 states "Focus states apply to all interactive components", shows a ring-like keyboard focus indicator when an element is tabbed to, and allows only one focus state at a time in a layout.
**Sources:**
- Apple, "Human Interface Guidelines: Focus and selection" — https://developer.apple.com/design/human-interface-guidelines/focus-and-selection
- Apple, "Human Interface Guidelines: Keyboards", Best practices — https://developer.apple.com/design/human-interface-guidelines/keyboards
- Material Design 3, "States: Applying states", Focused — https://m3.material.io/foundations/interaction/states/applying-states
**Applies when:** native iPadOS, macOS and tvOS apps (Apple) versus Android apps and web interfaces (Material). Web content remains subject to WCAG keyboard and focus requirements (EV-A11Y-005, EV-A11Y-008) regardless of platform conventions.

## EV-A11Y-024: Move focus only in response to the person, and manage it when overlays and panes open and close
**Strength:** standard
**Claim:** Do not move keyboard focus on your own. When a person opens a dialog or modal pane, put focus inside it and return focus to the triggering element when it closes; in multi-pane layouts, make focus order follow the visual arrangement of the panes. Material and Apple differ on overlays that open by themselves.
**Evidence:** Apple's Focus and selection guidance says to "Avoid changing focus without people's interaction", with the exception that when someone is moving focus with discrete directional input and the focused item disappears, focus may move to a nearby item; otherwise hide the indicator. Apple's iPadOS guidance says Tab moves focus between focus groups in reading order, leading to trailing and top to bottom, with arrow keys moving within a group. Material 3's accessibility flow guidance says that when a dialog opens focus moves into it and, on close or cancel, "focus returns to the interactive element that initiated the action". Its pane guidance says co-planar pane focus order should match the visual arrangement, that a modal floating pane receives focus on its first element and returns it to the trigger, and that a pane triggered automatically should still receive focus, with focus moving to the next logical element when it closes. That last case conflicts with Apple's advice against focus changes without interaction. Web dialog roles and focus wrapping are EV-OVERLAY-010.
**Sources:**
- Apple, "Human Interface Guidelines: Focus and selection", Best practices; iPadOS — https://developer.apple.com/design/human-interface-guidelines/focus-and-selection
- Material Design 3, "Designing: Flow", Focus order & key traversal — https://m3.material.io/foundations/designing/flow
- Material Design 3, "Scaffold: Panes", Accessibility considerations — https://m3.material.io/foundations/layout/scaffold/panes
**Applies when:** dialogs, sheets, floating and docked panes, list-detail layouts and any view where content appears or disappears; see EV-A11Y-006 for focus order and EV-A11Y-007 for keyboard traps.
