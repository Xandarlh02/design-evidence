# Accessibility evidence: touch targets

This file covers the requirements and platform guidance for pointer and touch target sizing. The claims address the WCAG 2.2 AA minimum size, the larger targets recommended by Apple and Google, and the spacing mechanism that allows undersized targets to pass the criterion when surrounded by sufficient clearance.

## EV-A11Y-009: Interactive targets must be at least 24x24 CSS px (WCAG AA minimum)
**Strength:** standard
**Claim:** Every target for pointer input must be at least 24 by 24 CSS pixels in both dimensions, or be surrounded by sufficient spacing so that a 24-pixel-diameter circle centred on the target does not overlap any other target.
**Evidence:** WCAG 2.2 SC 2.5.8 Target Size (Minimum) is a Level AA requirement. It states that the size of the target for pointer inputs must be at least 24 by 24 CSS pixels; where a target falls short of that size it may still pass if a 24 CSS pixel diameter circle centred on the target's bounding box does not intersect any other target or circle. Exceptions include inline targets within a run of text, user-agent-controlled elements, and targets where an equivalent control on the same page meets the criterion.
**Sources:**
- W3C, "Understanding SC 2.5.8: Target Size (Minimum)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
**Applies when:** all pointer-operable UI components on web interfaces claiming WCAG 2.2 AA conformance.
**Exception:** Inline targets within sentences or blocks of text where the target size is constrained by line-height; elements whose size and position are entirely controlled by the user agent; targets that have an equivalent control elsewhere on the page that meets the criterion; and targets where size is essential to conveying the information (such as map pins at geographic locations).

## EV-A11Y-010: Platform guidelines recommend larger targets: 44x44pt (Apple), 48x48dp (Material)
**Strength:** standard
**Claim:** Apple's Human Interface Guidelines list 44 by 44 points as the default control size on iOS and iPadOS, with 28 by 28 points as the minimum (see EV-A11Y-019); Material Design guidelines recommend a minimum touch target of 48 by 48 density-independent pixels.
**Evidence:** Apple's Accessibility page gives a table of control sizes per platform, with 44x44 pt as the iOS and iPadOS default control size and 28x28 pt as the minimum (EV-A11Y-019). Material Design 2's accessibility page says to "consider making touch targets at least 48 x 48 dp" and adds "Note that on iOS, 44 x 44 pt is the recommended touch target." Google's Android accessibility help page states that interactive elements should have "a width and height of at least 48dp, as described in the Material Design Accessibility guidelines," and recommends making "touch targets at least 48x48dp, separated by 8dp of space or more." The Material 48dp target produces a physical size of about 9mm regardless of screen size. The W3C Understanding document for SC 2.5.5 links to both Apple and Material Design guidance in its Related Resources section but does not quote their specific measurements. Current Material 3 targets are in EV-A11Y-018. Apple's former "UI Design Tips" page, which this claim used to quote for a 44 point minimum, now redirects to the Human Interface Guidelines and is no longer cited.
**Sources:**
- Apple, "Human Interface Guidelines: Accessibility" — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Material Design 2, "Accessibility: Layout and typography" — https://m2.material.io/design/usability/accessibility.html
- Google, "Make apps more accessible — Android Accessibility Help" — https://support.google.com/accessibility/android/answer/7101858
- Material Design 3, "Designing: Structure", Target sizes — https://m3.material.io/foundations/designing/structure
**Applies when:** iOS and iPadOS interfaces (Apple 44pt default control size) and Android interfaces (Material 48dp guideline).

## EV-A11Y-011: Provide spacing between adjacent small targets so mis-taps hit nothing rather than the wrong thing
**Strength:** standard
**Claim:** When interactive targets cannot reach 24 by 24 CSS pixels in size, place them far enough apart that a 24-pixel-diameter circle centred on each target does not overlap any neighbouring target or its own spacing circle.
**Evidence:** The spacing mechanism in SC 2.5.8 permits undersized targets to pass if they are sufficiently separated: for each undersized target, an imaginary 24 CSS pixel diameter circle is drawn centred on the target's bounding box, and the criterion passes only if that circle does not intersect another target or the spacing circle of any other adjacent undersized target. This means adequate clearance channels mis-taps into inactive space rather than triggering an adjacent control.
**Sources:**
- W3C, "Understanding SC 2.5.8: Target Size (Minimum)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
**Applies when:** any row or cluster of closely spaced interactive controls — icon-only toolbars, pagination controls, inline action links — where individual target dimensions fall below 24 by 24 CSS pixels.
**Exception:** If the target meets the 24 by 24 CSS pixel size requirement directly, no spacing analysis is needed; the spacing mechanism is only required for genuinely undersized targets.

## EV-A11Y-017: Aim for 44x44 CSS px targets, especially for frequent, hard-to-undo or edge-placed controls (WCAG Level AAA)
**Strength:** standard
**Claim:** Where possible, make pointer targets at least 44 by 44 CSS pixels, and treat this larger size as the target for important controls even when only Level AA conformance is claimed. Unlike the 24 px minimum in EV-A11Y-009, this enhanced criterion has no spacing exception.
**Evidence:** WCAG 2.2 SC 2.5.5 Target Size (Enhanced) is Level AAA and requires targets of "at least 44 by 44 CSS pixels", with exceptions only for an equivalent control that meets the size, inline targets in text, user-agent-controlled targets and essential presentation. Its Understanding document recommends sizes larger than the minimum when the control is used frequently, its result cannot be easily undone, it is hard to reach or near the screen edge, or it is part of a sequential task. The SC 2.5.8 Understanding document explains that the Working Group set the AA minimum at 24 by 24 CSS pixels because that criterion covers all pointer inputs, not just touch, whereas touch-focused research and guidelines suggest larger sizes; it encourages aiming for 2.5.5 for important links and controls.
**Sources:**
- W3C, "Understanding SC 2.5.5: Target Size (Enhanced)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html
- W3C, "Understanding SC 2.5.8: Target Size (Minimum)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
**Applies when:** web interfaces, particularly touch-first and mobile layouts; required only for Level AAA conformance.
**Exception:** Inline targets within sentences, targets with an equivalent 44 px control on the same page, user-agent-controlled targets, and targets whose size is essential.

## EV-A11Y-018: Material 3 sets 48x48dp touch targets, 44x44dp pointer targets and 8dp spacing; for the web this exceeds WCAG's minimums
**Strength:** standard
**Claim:** Following current Material 3, make touch targets at least 48 by 48dp (the visible icon can be smaller, with padding making up the target), pointer targets at least 44 by 44dp, and separate targets by at least 8dp. Do not let density settings shrink targets below 48 by 48 by default. For web pages, Material and web.dev express this as roughly 48 CSS px, which is stricter than WCAG's 24 px AA (EV-A11Y-009) and 44 px AAA (EV-A11Y-017) thresholds; the sources differ, so state which one a review applies.
**Evidence:** Material 3's accessibility Structure page says "For most platforms, consider making touch targets at least 48 x 48dp", that this gives a physical size of about 9mm, that the recommended size for touchscreen elements is 7-10mm, that an icon may look 24 x 24dp while padding forms the full 48 x 48dp target, "Consider making pointer targets minimums 44 x 44dp", and that targets separated by 8dp of space or more balance density and usability; it notes iOS recommends 44 x 44dp. Material's density guidance says "The default target size should be at least 48x48 CSS pixels" and not to apply component density by default if it would put a target below that size. Its state-layer guidance gives a 40dp state layer inside a 48dp interactive target. web.dev, as practitioner guidance, recommends a touch target of "around 48 device independent pixels", about 9mm, spaced about 8 pixels apart.
**Sources:**
- Material Design 3, "Designing: Structure", Target sizes — https://m3.material.io/foundations/designing/structure
- Material Design 3, "Grids & spacing: Density", Targets — https://m3.material.io/foundations/layout/grids-spacing/density
- Material Design 3, "States: State layers" — https://m3.material.io/foundations/interaction/states/state-layers
- web.dev, "Accessible tap targets" — https://web.dev/articles/accessible-tap-targets
**Applies when:** Android apps and web interfaces following Material, and mobile web pages (web.dev); pointer target guidance applies to mouse and stylus input.

## EV-A11Y-019: Apple sets a default and a smaller minimum control size per platform (iOS and iPadOS: 44x44pt default, 28x28pt minimum)
**Strength:** standard
**Claim:** On Apple platforms, aim for each platform's default control size and try not to go below its minimum: iOS and iPadOS 44x44 pt default and 28x28 pt minimum; macOS 28x28 pt and 20x20 pt; tvOS 66x66 pt and 56x56 pt; visionOS 60x60 pt and 28x28 pt; watchOS 44x44 pt and 28x28 pt. Apple's iOS minimum of 28 pt is well below Material's 48dp touch target (EV-A11Y-018); the platforms disagree on the floor.
**Evidence:** Apple's Accessibility guidance, under Mobility, tells designers to "Offer sufficiently sized controls" and to strive to meet the recommended minimum control size for each platform, giving a table with a default and a minimum control size per platform (the values above). On a Mac with a touch display, Apple's Gestures guidance says to make tap targets bigger rather than the controls themselves, keeping layout and control size unchanged for keyboard and pointer users. EV-A11Y-010 sets the 44 point default beside Material's 48dp target.
**Sources:**
- Apple, "Human Interface Guidelines: Accessibility", Mobility — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Apple, "Human Interface Guidelines: Gestures", macOS — https://developer.apple.com/design/human-interface-guidelines/gestures
**Applies when:** iOS, iPadOS, macOS, tvOS, visionOS and watchOS apps.

## EV-A11Y-020: Leave space around targets: Apple pads 12pt or 24pt around each control; Material and web.dev separate targets by 8dp or 8px
**Strength:** standard
**Claim:** Treat spacing between targets as part of target size. Apple recommends about 12 points of padding around bezelled controls and about 24 points around borderless ones (and button centres at least 60 points apart in visionOS); Material 3 recommends at least 8dp between targets, and web.dev about 8 pixels. The platforms measure differently (padding around each element versus the gap between targets), so the numbers are not interchangeable; for WCAG's own spacing test see EV-A11Y-011.
**Evidence:** Apple's Accessibility guidance says "Consider spacing between controls as important as size" and that "about 12 points of padding around elements that include a bezel" works well, with about 24 points around the visible edges of elements without a bezel. Apple's Pointing devices guidance repeats the same 12 and 24 point figures for iPadOS pointer hit regions, warns that hit regions that are too large make it effortful to pull the pointer away, and asks for contiguous hit regions between adjacent bar buttons. Apple's Layout guidance for visionOS gives placing buttons so their centres are at least 60 points apart. Material 3 says targets "separated by 8dp of space or more" promote balanced density and usability, and web.dev says touch targets should be spaced about 8 pixels apart horizontally and vertically.
**Sources:**
- Apple, "Human Interface Guidelines: Accessibility", Mobility — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Apple, "Human Interface Guidelines: Pointing devices", Standard pointers and effects — https://developer.apple.com/design/human-interface-guidelines/pointing-devices
- Apple, "Human Interface Guidelines: Layout", visionOS — https://developer.apple.com/design/human-interface-guidelines/layout
- Material Design 3, "Designing: Structure", Target spacing — https://m3.material.io/foundations/designing/structure
- web.dev, "Accessible tap targets" — https://web.dev/articles/accessible-tap-targets
**Applies when:** toolbars, icon rows, chip groups and lists of adjacent controls: Apple platforms (Apple), Android and web (Material), mobile web (web.dev).
