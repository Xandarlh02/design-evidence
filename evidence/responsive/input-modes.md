# Responsive evidence: input modes

This file covers designing for touch, pointer and keyboard at every window size: not inferring input from screen size, never relying on hover, alternatives to gestures and dragging, pointer cancellation, respecting system gestures, pointer feedback, and keyboard conventions. Content that appears on hover or focus (WCAG 1.4.13) is EV-OVERLAY-025. Sources are WCAG 2.2 Understanding documents, Apple's Human Interface Guidelines, Material Design 3, Android Developers and web.dev. All claims are labelled `standard` because each rests on WCAG or a platform guideline; web.dev and Android Developers material is cited as support where it agrees.

## EV-RESP-019: Do not infer the input method from screen size; support touch, pointer and keyboard at every size
**Strength:** standard
**Claim:** Assume any window size may be used with touch, a mouse or trackpad, or a physical keyboard, and that people switch between them. Detect pointer capabilities where needed rather than guessing from width, and do not restrict which input people can use.
**Evidence:** web.dev says it is tempting to equate small screens with touch and large screens with pointers, but "Instead of trying to infer the input mechanism from screen size, use media features in CSS." Material 3 says designs should be built with all inputs in mind, touch, pointer and physical keyboard, and its desktop guidance states "All input types are equally important". Apple's iPadOS guidance says people often combine multiple input modes, and its Pointing devices page asks for a consistent experience whether people use gestures, eyes, a pointing device or a keyboard. WCAG 2.2 SC 2.5.6 Concurrent Input Mechanisms (Level AAA) says web content must not restrict input modalities available on a platform unless essential, required for security or required to respect user settings.
**Sources:**
- web.dev, "Interaction", Learn Responsive Design — https://web.dev/learn/design/interaction
- Material Design 3, "Layout overview: Adaptive design" — https://m3.material.io/foundations/layout/layout-overview/adaptive-design
- Material Design 3, "Design for desktop: Overview" — https://m3.material.io/foundations/desktop/overview
- Apple, "Human Interface Guidelines: Designing for iPadOS" — https://developer.apple.com/design/human-interface-guidelines/designing-for-ipados
- Apple, "Human Interface Guidelines: Pointing devices", Best practices — https://developer.apple.com/design/human-interface-guidelines/pointing-devices
- W3C, "Understanding SC 2.5.6: Concurrent Input Mechanisms", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/concurrent-input-mechanisms.html
**Applies when:** all web pages and apps; SC 2.5.6 is Level AAA, the platform guidance applies to Android, web, iPadOS and macOS.

## EV-RESP-020: Never make hover the only way to reach an action or information
**Strength:** standard
**Claim:** Controls or details revealed on hover must also be reachable by touch and keyboard, for example by showing them on focus, on tap, or in a context menu. Do not hide important information or controls behind hover at all.
**Evidence:** Material 3's desktop guidance allows secondary actions to appear when a cursor hovers but says not to use hover "as the only way to access these actions", and says carousel next and previous buttons should appear when the carousel is hovered or focused. web.dev advises combining hover and focus styles so keyboard users get the same reveal, and says "Don't use hover to hide important information or an important interface element." Apple's macOS guidance says controls revealed only on pointer hover need another way to appear on touch, recommends revealing them when someone taps their general location, and recommends making essential hidden controls available in a context menu; it reserves this touch support for essential controls and says not to add it for static information such as tooltips. Content that does appear on hover or focus must also meet WCAG 1.4.13 (EV-OVERLAY-025).
**Sources:**
- Material Design 3, "Design for desktop: Interaction", Secondary actions — https://m3.material.io/foundations/desktop/interaction
- Material Design 3, "Design for desktop: Components", Carousels — https://m3.material.io/foundations/desktop/components
- web.dev, "Interaction", Hover — https://web.dev/learn/design/interaction
- Apple, "Human Interface Guidelines: Pointing devices", Touch support for hidden controls — https://developer.apple.com/design/human-interface-guidelines/pointing-devices
**Applies when:** toolbars, row actions, card actions, carousels and any control shown on mouse-over: web and Android per Material and web.dev; macOS apps per Apple.

## EV-RESP-022: Give every gesture a simple single-pointer alternative, such as a button
**Strength:** standard
**Claim:** Anything done with a swipe, pinch, multi-finger gesture or other path-based movement must also be possible with a single pointer and no path-based gesture, for example by tapping a button. Custom gestures may be shortcuts but never the only route.
**Evidence:** WCAG 2.2 SC 2.5.1 Pointer Gestures (Level A) requires that functionality using multipoint or path-based gestures "can be operated with a single pointer without a path-based gesture" unless the gesture is essential; keyboard operability alone does not satisfy it, and the alternative cannot rely only on dragging. Apple's Accessibility guidance says to offer onscreen alternatives, for example a button as well as a swipe to dismiss a view, and its Gestures guidance says a custom gesture must not be "the only way to perform an important action" and that shortcut gestures should supplement, not replace, standard controls such as a Back button. Material 3's desktop guidance recommends dedicated + and - buttons as a single-pointer zoom alternative and a dedicated refresh button.
**Sources:**
- W3C, "Understanding SC 2.5.1: Pointer Gestures", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html
- Apple, "Human Interface Guidelines: Accessibility", Mobility — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Apple, "Human Interface Guidelines: Gestures", Custom gestures — https://developer.apple.com/design/human-interface-guidelines/gestures
- Material Design 3, "Design for desktop: Interaction" — https://m3.material.io/foundations/desktop/interaction
**Applies when:** swipe-to-delete rows, swipeable carousels, pinch-zoom maps and images, pull-to-refresh and any custom gesture on web or native apps.
**Exception:** WCAG exempts gestures that are essential, such as entering a signature, and gestures provided by the operating system, user agent or assistive technology.

## EV-RESP-023: Provide a non-dragging way to do anything that can be done by dragging
**Strength:** standard
**Claim:** Reordering, moving, resizing and slider adjustment must also work with single taps or clicks, for example by selecting an item and then its destination, clicking a slider track, or typing a value. A keyboard alternative alone is not enough.
**Evidence:** WCAG 2.2 SC 2.5.7 Dragging Movements (Level AA) requires that functionality using dragging "can be achieved by a single pointer without dragging" unless dragging is essential or the user agent controls it. The Understanding document gives clicking a slider track and a text input beside a slider as alternatives, and says keyboard equivalence does not meet the criterion unless its controls can also be clicked or tapped. Material 3's desktop guidance says "All drag-and-drop actions should include a single-click alternative", such as a + icon button opening a menu. Slider-specific guidance (track click, synced text field) is EV-CTRL-017.
**Sources:**
- W3C, "Understanding SC 2.5.7: Dragging Movements", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html
- Material Design 3, "Design for desktop: Interaction", Drag & drop — https://m3.material.io/foundations/desktop/interaction
**Applies when:** sortable lists, kanban boards, file drop zones, sliders, resizable panes and maps on web content claiming WCAG 2.2 AA, and Material-based apps.
**Exception:** Dragging that is essential, and scrolling or dragging provided by the user agent rather than implemented by the content.

## EV-RESP-024: Complete pointer actions on release so people can slide off to cancel
**Strength:** standard
**Claim:** Trigger single-pointer actions on the up-event (finger lift or mouse release), not the down-event, so someone who touches the wrong control can move away before letting go. For drag-style actions, offer a way to abort or undo.
**Evidence:** WCAG 2.2 SC 2.5.2 Pointer Cancellation (Level A) requires that for single-pointer functionality at least one is true: the down-event does not execute any part of the function; completion is on the up-event with a way to abort or undo; the up-event reverses the down-event; or down-event completion is essential. The Understanding document says "The most accessible way to incorporate pointer cancellation is to make activation occur on the up-event" and notes that the JavaScript click event already fires on release. Keyboard and piano emulation are given as essential down-event cases.
**Sources:**
- W3C, "Understanding SC 2.5.2: Pointer Cancellation", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/pointer-cancellation.html
**Applies when:** custom buttons, toggles, drag-and-drop and any script that listens to pointer or touch down events, on web content claiming WCAG 2.1 or 2.2 Level A.
**Exception:** Functions where completing on the down-event is essential, such as emulating a keyboard or a musical instrument.

## EV-RESP-025: Do not override system gestures or put targets in system gesture areas
**Strength:** standard
**Claim:** Leave operating-system gestures, such as edge swipes for Back or Home and systemwide trackpad gestures, working as people expect, and keep tap and drag targets out of the screen areas reserved for them.
**Evidence:** Apple's Gestures guidance says to avoid custom gestures that conflict with gestures that access system UI, and its Pointing devices guidance says to avoid redefining systemwide trackpad gestures. Apple's full-screen guidance says to retain the familiar single swipe to exit where possible, deferring system gestures only if it causes unexpected exits in a full-screen app or game. Android Developers says to "Avoid adding tap gestures or drag targets under system insets" because they conflict with gesture navigation, which uses swipes from the left or right edge to go back and from the bottom to go home.
**Sources:**
- Apple, "Human Interface Guidelines: Gestures", Custom gestures — https://developer.apple.com/design/human-interface-guidelines/gestures
- Apple, "Human Interface Guidelines: Pointing devices", Best practices — https://developer.apple.com/design/human-interface-guidelines/pointing-devices
- Apple, "Human Interface Guidelines: Going full screen", iOS, iPadOS — https://developer.apple.com/design/human-interface-guidelines/going-full-screen
- Android Developers, "Edge-to-edge design" — https://developer.android.com/design/ui/mobile/guides/layout-and-content/edge-to-edge
- Android Developers, "Android system bars", Gesture navigation — https://developer.android.com/design/ui/mobile/guides/foundations/system-bars
**Applies when:** native iOS, iPadOS, macOS and Android apps, especially edge-to-edge layouts, full-screen media and games.
**Exception:** Apple allows deferring system gestures in full-screen games or apps where accidental exits are a real problem.

## EV-RESP-026: Give pointer users hover feedback, meaningful cursor shapes and a secondary-click menu
**Strength:** standard
**Claim:** When a mouse or trackpad is in use, show a hover state on interactive elements, use the expected cursor shapes (pointing hand for links, I-beam for text, resize arrows on resizable edges, not-allowed for invalid drops), and open a context menu on secondary click. Apple and Material agree.
**Evidence:** Material 3's Inputs guidance says a cursor should be shown whenever an external mouse is used, that hover state changes help people discover interactive objects, that the cursor should be a hand for links, an I-beam over text and resize arrows on resizable boundaries, and that the secondary button "should activate a context menu". Its desktop guidance adds a prohibitive cursor over invalid drop targets. Apple's iPadOS guidance says to prefer system-provided pointer effects (highlight, lift, hover) for elements that behave like standard ones, notes the pointer becomes an I-beam over text entry, and its macOS table lists the pointing hand for links, I-beam for text and operation-not-allowed for invalid drops; Apple's macOS gestures table maps secondary click to opening a context menu.
**Sources:**
- Material Design 3, "Inputs" — https://m3.material.io/foundations/interaction/inputs
- Material Design 3, "Design for desktop: Interaction", Drag & drop — https://m3.material.io/foundations/desktop/interaction
- Apple, "Human Interface Guidelines: Pointing devices", iPadOS; macOS — https://developer.apple.com/design/human-interface-guidelines/pointing-devices
- Apple, "Human Interface Guidelines: Gestures", macOS trackpad and touch display gestures — https://developer.apple.com/design/human-interface-guidelines/gestures
**Applies when:** Android apps used with a mouse or trackpad and web per Material; iPadOS and macOS apps per Apple.

## EV-RESP-027: Honour platform keyboard conventions: Tab moves focus, Enter acts, Escape dismisses, standard shortcuts keep their meaning
**Strength:** standard
**Claim:** With a physical keyboard, let Tab move focus in a logical order, Enter perform the obvious action, and Escape close menus, dialogs and sheets. Do not repurpose standard shortcuts, keep custom shortcuts to frequent actions, and use two-key combinations by default. This extends the keyboard operability requirement in EV-A11Y-008.
**Evidence:** Material 3's Inputs guidance says that with a physical keyboard people should be able to perform any action the virtual keyboard provides, that Enter typically sends, that Tab focus must follow a logical order with a visible focus ring, and that "The Escape key should dismiss any visible modal elements like menus, dialogs, or bottom sheets". Material's accessibility flow guidance says keyboard shortcuts should use two or more keys by default and that single-key shortcuts need a way to remap, limit to focus, or turn them off. Apple's Keyboards guidance says to support Full Keyboard Access, respect standard keyboard shortcuts, not repurpose them for custom actions, define custom shortcuts only for the most frequently used commands, and prefer Command as the main modifier while avoiding Control.
**Sources:**
- Material Design 3, "Inputs", Physical keyboard — https://m3.material.io/foundations/interaction/inputs
- Material Design 3, "Designing: Flow", Keyboard shortcuts — https://m3.material.io/foundations/designing/flow
- Apple, "Human Interface Guidelines: Keyboards" — https://developer.apple.com/design/human-interface-guidelines/keyboards
**Applies when:** web apps, Android apps used with a keyboard (Material), and iPadOS, macOS and visionOS apps (Apple).
