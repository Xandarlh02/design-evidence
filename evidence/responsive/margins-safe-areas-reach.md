# Responsive evidence: margins, safe areas and reach

This file covers the edges and ergonomics of a responsive layout: window margins and pane spacers, safe areas and system bars, edge-to-edge drawing, where controls are easy to reach on handheld and desktop devices, orientation support, reflow at 320 CSS pixels, the viewport and zoom on the web, and avoiding two-dimensional and nested scrolling. Sources are WCAG 2.2 Understanding documents, Apple's Human Interface Guidelines, Material Design 3, Android Developers and web.dev. Claims backed by WCAG or a platform guideline are labelled `standard`; EV-RESP-017 rests on web.dev practitioner guidance alone and is labelled `convention`.

## EV-RESP-010: Use Material's fixed window margins (16dp compact, 24dp wider), or Apple's system-defined margins
**Strength:** standard
**Claim:** On Android and the web per Material, inset content 16dp from the leading and trailing window edges at compact widths and 24dp at medium and wider breakpoints, with a 24dp spacer between panes. On Apple platforms, use the system's layout margins and guides rather than a fixed number. The platforms differ in method: Material publishes values, Apple defers to the system (and publishes numbers only for tvOS).
**Evidence:** Material 3 states that compact margins "are 16dp from the leading and trailing edge of the window", that medium layouts "have margins of 24dp" with a 24dp spacer between panes, and that expanded, large and extra-large layouts also use 24dp margins and a 24dp spacer. Apple's Layout page says an adaptable interface respects "system-defined safe areas, margins, and guides", and that predefined layout guides apply standard margins and restrict text width for readability. For tvOS only, Apple specifies insetting primary content 60 points from the top and bottom and 80 points from the sides.
**Sources:**
- Material Design 3, "Breakpoints: Compact" — https://m3.material.io/foundations/layout/breakpoints/compact
- Material Design 3, "Breakpoints: Medium" — https://m3.material.io/foundations/layout/breakpoints/medium
- Material Design 3, "Breakpoints: Expanded" — https://m3.material.io/foundations/layout/breakpoints/expanded
- Material Design 3, "Breakpoints: Large & extra-large" — https://m3.material.io/foundations/layout/breakpoints/large-extra-large
- Apple, "Human Interface Guidelines: Layout", Adaptability; Guides and safe areas; tvOS — https://developer.apple.com/design/human-interface-guidelines/layout
**Applies when:** setting outer page margins and gaps between panes: Android and web per Material; iOS, iPadOS, macOS and tvOS apps per Apple.

## EV-RESP-011: Keep content and controls inside the safe area, clear of system bars and hardware cutouts
**Strength:** standard
**Claim:** Do not let the status bar, navigation or gesture bar, camera housing or other system UI cover content or controls. Lay out primary content within the platform's safe area or insets.
**Evidence:** Apple defines the safe area as the part of a window not covered by hardware features or bars, and says "Respecting the safe area is essential" so that system UI and hardware such as the Dynamic Island do not obstruct content and controls; on macOS it also advises against content behind the camera housing. Material 3 places bars next to safety regions that contain system UI, says the safety region should not contain primary content, and provides bar and safety rulers so actionable content like app bars is not covered by system UI. Android Developers says to use WindowInsets so content is not obscured, to inset critical UI using display cutout insets, and lists placing critical UI at the very edge of the screen as a Don't.
**Sources:**
- Apple, "Human Interface Guidelines: Layout", Guides and safe areas — https://developer.apple.com/design/human-interface-guidelines/layout
- Material Design 3, "Scaffold: Bars" — https://m3.material.io/foundations/layout/scaffold/bars
- Material Design 3, "Grids & spacing: Grids", Bar & safety rulers — https://m3.material.io/foundations/layout/grids-spacing/grids
- Android Developers, "Edge-to-edge design" — https://developer.android.com/design/ui/mobile/guides/layout-and-content/edge-to-edge
- Android Developers, "Android system bars" — https://developer.android.com/design/ui/mobile/guides/foundations/system-bars
**Applies when:** iOS, iPadOS and macOS apps (Apple) and Android apps (Material and Android Developers), especially full-screen and edge-to-edge layouts.

## EV-RESP-012: Draw backgrounds edge to edge, but inset text and controls
**Strength:** standard
**Claim:** Let background colour, imagery and scrolling content extend under system bars and toolbars, while keeping text, buttons and other interactive elements inset away from system UI. Apple and Android give the same direction.
**Evidence:** Android Developers' edge-to-edge guidance says to "Draw background and scrolling content underneath system bars" and that, in general, "backgrounds and divider lines should also draw edge-to-edge while content like text and buttons should be inset". Its system bars page says to keep the status and navigation bars transparent or translucent and notes that edge-to-edge is enforced on Android 15. Apple's Layout page says full-screen background content should extend underneath sidebars, toolbars and tab bars to fill the window, and to use a scroll edge effect rather than a solid background beneath controls.
**Sources:**
- Android Developers, "Edge-to-edge design" — https://developer.android.com/design/ui/mobile/guides/layout-and-content/edge-to-edge
- Android Developers, "Android system bars" — https://developer.android.com/design/ui/mobile/guides/foundations/system-bars
- Apple, "Human Interface Guidelines: Layout", Visual hierarchy — https://developer.apple.com/design/human-interface-guidelines/layout
**Applies when:** native Android apps and iOS, iPadOS and macOS apps with full-bleed backgrounds, images or scrolling lists.

## EV-RESP-013: On handheld touch devices, put frequent controls within thumb reach
**Strength:** standard
**Claim:** On phones, place frequently used controls and navigation in the middle or lower part of the screen. On tablets and unfolded foldables held in landscape, keep essential interactions out of the top quarter, and do not crowd them against the very bottom edge either. Apple and Material agree on the lower and middle regions.
**Evidence:** Apple's iOS guidance says it is easier and more comfortable to reach a control "located in the middle or bottom area of the display", and therefore important to let people swipe to navigate back or act on list rows. Material 3's compact guidance says to place navigation near the bottom of a compact window so it is easy to reach. Its medium-breakpoint reachability guidance says that on horizontal tablets and unfolded foldables "the top 25% of the screen is likely out of reach" unless the grip changes, advises limiting interactions there, and warns against placing essential interactive elements too close to the bottom edge.
**Sources:**
- Apple, "Human Interface Guidelines: Designing for iOS", Best practices — https://developer.apple.com/design/human-interface-guidelines/designing-for-ios
- Material Design 3, "Breakpoints: Compact" — https://m3.material.io/foundations/layout/breakpoints/compact
- Material Design 3, "Breakpoints: Medium", Reachability — https://m3.material.io/foundations/layout/breakpoints/medium
**Applies when:** iPhone apps (Apple) and Android phone, tablet and foldable layouts (Material) used by hand; not desktop windows (see EV-RESP-014).

## EV-RESP-014: In desktop windows, keep critical controls away from the bottom edge
**Strength:** standard
**Claim:** On desktop, do not put essential controls or information at the bottom of a window, and consider replacing bottom sheets with menus, side sheets or dialogs. This is the opposite of the handheld advice in EV-RESP-013; Apple states the bottom-edge rule and Material's bottom-sheet guidance points the same way.
**Evidence:** Apple's Layout page says for macOS to avoid placing controls or critical information at the bottom of a window because people often move windows so the bottom edge is below the screen; its Windows page likewise advises against critical information or actions in a bottom bar. Material 3's desktop guidance says bottom sheets on desktop "often require excessive cursor travel and can obstruct primary content", recommends context menus, side sheets or dialogs instead, and notes that attention on desktop is focused higher on the screen; a bottom sheet used on desktop must be detached from the bottom edge.
**Sources:**
- Apple, "Human Interface Guidelines: Layout", macOS — https://developer.apple.com/design/human-interface-guidelines/layout
- Apple, "Human Interface Guidelines: Windows", macOS — https://developer.apple.com/design/human-interface-guidelines/windows
- Material Design 3, "Design for desktop: Components" — https://m3.material.io/foundations/desktop/components
**Applies when:** macOS apps (Apple) and Android desktop windows and web at desktop sizes (Material).

## EV-RESP-015: Support both portrait and landscape; do not lock orientation
**Strength:** standard
**Claim:** Let content display and work in whichever orientation the person's device is in. Some people have devices mounted in a fixed orientation. Apple and Material also expect layouts to adapt when orientation changes.
**Evidence:** WCAG 2.2 SC 1.3.4 Orientation (Level AA) requires that content "does not restrict its view and operation to a single display orientation" unless a specific orientation is essential; the Understanding document cites users with devices mounted on the arm of a power wheelchair. Apple's Layout page says that even an app locked to one orientation should resize well across devices and window sizes, and its iOS guidance lists adapting seamlessly to device orientation as a best practice. Material 3 notes that rotating a device often changes the breakpoint, so a layout may show two panes in landscape and one in portrait.
**Sources:**
- W3C, "Understanding SC 1.3.4: Orientation", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/orientation.html
- Apple, "Human Interface Guidelines: Layout", Adaptability — https://developer.apple.com/design/human-interface-guidelines/layout
- Apple, "Human Interface Guidelines: Designing for iOS", Best practices — https://developer.apple.com/design/human-interface-guidelines/designing-for-ios
- Material Design 3, "Breakpoints: Overview" — https://m3.material.io/foundations/layout/breakpoints/overview
**Applies when:** web content claiming WCAG 2.1 or 2.2 AA conformance (do not lock orientation); iOS and iPadOS apps should adapt to orientation, though Apple accepts orientation-locked apps such as landscape-only games; Android and web layouts (Material).
**Exception:** WCAG exempts content where a specific orientation is essential, giving a bank check, a piano application, slides for a projector or television, and virtual reality as examples.

## EV-RESP-016: Content must reflow at a width of 320 CSS px without two-dimensional scrolling
**Strength:** standard
**Claim:** Vertically scrolling web content must be usable at a viewport 320 CSS pixels wide (horizontally scrolling content at 256 CSS pixels tall) without loss of information or functionality and without scrolling in both directions. Content that genuinely needs two dimensions, such as a data table or map, may scroll both ways, preferably inside its own container; the rest of the content must still reflow.
**Evidence:** WCAG 2.2 SC 1.4.10 Reflow (Level AA) requires presentation without scrolling in two dimensions for "Vertical scrolling content at a width equivalent to 320 CSS pixels" and horizontal scrolling content at a height equivalent to 256 CSS pixels; 320 CSS pixels equals a 1280 CSS pixel viewport at 400% zoom. The exception covers images needed for understanding (maps, diagrams), video, games, presentations, data tables and interfaces that must keep toolbars in view. The Understanding document says the exception applies only to that section: a table rendered in its own scrollable container passes, while paragraphs forced into horizontal scrolling by it fail. It also strongly suggests that sticky or fixed toolbars, navigation and sidebars become static, or user-toggleable, at smaller viewport sizes.
**Sources:**
- W3C, "Understanding SC 1.4.10: Reflow", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
**Applies when:** web pages and web apps claiming WCAG 2.1 or 2.2 AA conformance, tested by narrowing the viewport or zooming to 400%.
**Exception:** Parts of the content that require two-dimensional layout for usage or meaning; individual cells and surrounding headings, search and pagination are not exempt.

## EV-RESP-017: Set the viewport to the device width, never disable zoom, and size content to fit it
**Strength:** convention
**Claim:** Include a meta viewport tag with width=device-width and initial-scale=1, do not use attributes that stop people zooming, and make images and layout fit the viewport so people scroll only vertically. This complements the mobile-friendliness claim EV-SEO-006 and the reflow requirement EV-RESP-016.
**Evidence:** web.dev says pages optimised for a variety of devices must include a meta viewport tag; without one, mobile browsers render at a desktop width "usually about 980px" and scale down. It does not recommend minimum-scale, maximum-scale or user-scalable because they can prevent zooming and cause accessibility issues. It notes users are used to scrolling vertically but not horizontally, recommends giving images a max-width of 100%, and recommends width and height attributes on images to prevent layout shifts. This is practitioner guidance without a cited study.
**Sources:**
- web.dev, "Responsive web design basics", Set the viewport; Size content to the viewport — https://web.dev/articles/responsive-web-design-basics
**Applies when:** every web page intended to be viewed on phones and tablets.

## EV-RESP-018: Do not nest scroll areas that scroll in the same direction
**Strength:** standard
**Claim:** Avoid placing a scrolling region inside another that scrolls the same way. A horizontal strip such as a carousel inside a vertically scrolling page is acceptable, provided each item fits the viewport so its own content needs scrolling in one direction only. Make it visible when a region scrolls.
**Evidence:** Apple's Scroll views guidance says to avoid putting a scroll view inside another scroll view with the same orientation because it "can create an unpredictable interface that's difficult to control", while a horizontal scroll view inside a vertical one is fine; it also recommends showing partial content at the edge so people can tell more content exists. The WCAG 2.2 Reflow Understanding document treats a horizontally scrolling carousel on a vertically scrolling page as passing when each panel fits within a 320 CSS pixel viewport, and as failing when a panel does not.
**Sources:**
- Apple, "Human Interface Guidelines: Scroll views", Best practices — https://developer.apple.com/design/human-interface-guidelines/scroll-views
- W3C, "Understanding SC 1.4.10: Reflow", WCAG 2.2, Carousels and carousel-like widgets — https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
**Applies when:** iOS, iPadOS, macOS and visionOS apps (Apple) that combine scrolling lists, carousels or panels; for web pages WCAG addresses only the horizontal-carousel case.
