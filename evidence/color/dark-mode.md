# Colour evidence: dark mode and materials

This file covers light and dark appearances: following the system setting, whether to offer an in-app switch, building the dark palette, showing elevation with tonal surfaces, contrast in both schemes and under contrast preferences, the reading-performance research on polarity, translucent materials, and icons and images in both appearances. Sources are the Apple Human Interface Guidelines, Material Design 3, Android Developers documentation, the W3C Media Queries Level 5 draft, WCAG 2.2, web.dev and Nielsen Norman Group. Most claims are `standard` because they rest on platform guidelines or W3C specifications; EV-COLOR-014 is `research-backed` because the cited NN/g article reviews published studies. General contrast minimums are in EV-A11Y-001 to EV-A11Y-003.

## EV-COLOR-009: Follow the system light/dark setting by default
**Strength:** standard
**Claim:** Start in whichever appearance the person has chosen at system level and switch with it, including while the app is open. On the web, read `prefers-color-scheme` and declare the supported schemes with `color-scheme` so browser-drawn parts follow too.
**Evidence:** Apple's Dark Mode page says people "generally expect all apps and games to respect their preference", and that the Auto setting can switch appearance during the day while an app is running. On Android, inheriting from a DayNight theme ties the app theme to the system night-mode flags. The W3C Media Queries Level 5 draft defines `prefers-color-scheme` (values `light` and `dark`) to reflect the user's wish for a light or dark theme, set through the operating system or the user agent; web.dev explains that the `color-scheme` property and meta tag opt a page into theme-specific user-agent defaults for "form controls, scroll bars, as well as CSS system colors". NN/g likewise advises using an operating system's dark-mode API where one exists.
**Sources:**
- Apple, "Dark Mode", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/dark-mode
- Android Developers, "Implement dark theme" — https://developer.android.com/develop/ui/views/theming/darktheme
- W3C, "Media Queries Level 5", Working Draft 19 February 2026, §12.5 prefers-color-scheme — https://www.w3.org/TR/mediaqueries-5/#prefers-color-scheme
- web.dev, Thomas Steiner, "Improve dark mode default with color-scheme and a meta tag", 2020 — https://web.dev/articles/color-scheme
- Nielsen Norman Group, Raluca Budiu, "Dark Mode vs. Light Mode: Which Is Better?", 2020 — https://www.nngroup.com/articles/dark-mode/
**Applies when:** any app or site that ships both appearances, on Apple platforms, Android and the web.
**Exception:** Apple allows a permanently dark interface in rare cases, such as an app for immersive media viewing where the UI should recede behind the content.

## EV-COLOR-010: Apple advises against an in-app appearance switch; Android permits one
**Strength:** standard
**Claim:** Apple advises against an app-specific light/dark setting; Android's documentation allows an in-app switch and, where one is offered, recommends the options Light, Dark and System default, with System default as the default. On the web, web.dev and NN/g favour following the system signal and letting people override it. Decide per platform and, where a switch exists, default it to the system setting.
**Evidence:** Apple's HIG says "Avoid offering an app-specific appearance setting", because people then have to adjust more than one setting and may think the app is broken when it ignores their system choice. Android Developers lists Light, Dark and "System default (the recommended default option)" as the recommended in-app choices. web.dev recommends to "initially adhere to the signal the browser sends through prefers-color-scheme, but to then optionally allow users to override their system-level setting", and NN/g recommends that designers "allow users to switch to dark mode if they want to", ideally across every screen.
**Sources:**
- Apple, "Dark Mode", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/dark-mode
- Android Developers, "Implement dark theme", Change themes in-app — https://developer.android.com/develop/ui/views/theming/darktheme
- web.dev, Thomas Steiner, "prefers-color-scheme: Hello darkness, my old friend", 2019 — https://web.dev/articles/prefers-color-scheme
- Nielsen Norman Group, Raluca Budiu, "Dark Mode vs. Light Mode: Which Is Better?", 2020 — https://www.nngroup.com/articles/dark-mode/
**Applies when:** deciding whether a settings screen should include a theme control; iOS/iPadOS/macOS apps (Apple position), Android apps (Android position), websites (web.dev and NN/g).

## EV-COLOR-011: Build the dark palette from adaptive variants, not inversion or hard-coded values
**Strength:** standard
**Claim:** Give every colour a light and a dark value (and, on Apple platforms, an increased-contrast value) through adaptive tokens or theme attributes, and design the dark values as their own set: dimmer backgrounds and brighter foregrounds, not a mechanical inversion. Never hard-code a colour that is only right in one appearance.
**Evidence:** Apple's Dark Mode page says the dark palette uses dimmer backgrounds and brighter foregrounds, and that while many colours are inverted, some are not; it recommends adaptive semantic colours or a Color Set with bright and dim variants, and its Color page asks for an increased-contrast option for each variant. Android Developers says "Avoid using hardcoded colors or icons intended for use under a light theme" and lists pitfalls such as assuming the background is always light and hard-coding text colours. Material 3 assigns dark-theme colours automatically from the same colour roles. web.dev cites research by Szpiro et al. in which all interviewed low-vision users disliked inverted images while many preferred light text on a dark background.
**Sources:**
- Apple, "Dark Mode", Human Interface Guidelines, Dark Mode colors — https://developer.apple.com/design/human-interface-guidelines/dark-mode
- Apple, "Color", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/color
- Android Developers, "Implement dark theme" — https://developer.android.com/develop/ui/views/theming/darktheme
- Material Design 3, "Color system: How the system works" — https://m3.material.io/styles/color/system/how-the-system-works
- web.dev, Thomas Steiner, "prefers-color-scheme: Hello darkness, my old friend", 2019 — https://web.dev/articles/prefers-color-scheme
**Applies when:** any product with both appearances, on Apple platforms, Android and the web.

## EV-COLOR-012: Show elevation in dark mode with tonal surface differences, not shadows alone
**Strength:** standard
**Claim:** Separate layered surfaces in dark interfaces by giving the raised surface a different tone (on Apple platforms, the brighter elevated background), and keep shadows for cases where tone is not enough. Material says overlapping containment areas should use different colour roles.
**Evidence:** Apple's Dark Mode page describes two background sets in iOS and iPadOS: "The base colors are dimmer, making background interfaces appear to recede, and the elevated colors are brighter, making foreground interfaces appear to advance"; the system switches a popover or sheet to the elevated colour automatically, so custom backgrounds can hide that cue. Material 3 states that its surfaces use tonal difference to indicate separation by default, that overlapping containment areas "should have different color roles", and that shadows should be used only for extra protection against a busy background or to encourage interaction. Material's surface container roles are not tied to elevation levels; they replaced the earlier approach of surfaces at +1 to +5 elevation.
**Sources:**
- Apple, "Dark Mode", Human Interface Guidelines, iOS, iPadOS — https://developer.apple.com/design/human-interface-guidelines/dark-mode
- Material Design 3, "Elevation: Applying elevation" — https://m3.material.io/styles/elevation/applying-elevation
- Material Design 3, "Elevation" overview — https://m3.material.io/styles/elevation/overview
- Material Design 3, "Color system" overview, What's new — https://m3.material.io/styles/color/system/overview
**Applies when:** dialogs, sheets, menus, cards and navigation areas layered over a dark background; Apple's base/elevated colours apply to iOS/iPadOS, Material's roles to Android and web per Material.

## EV-COLOR-013: Verify contrast in both schemes and honour contrast preferences
**Strength:** standard
**Claim:** Check every foreground/background pair in light and dark appearances, aim higher than the minimum for custom colours, and respond to a request for more (or less) contrast with a stronger (or softer) palette rather than one fixed set.
**Evidence:** Apple's Dark Mode page sets a floor of 4.5:1 and says to "strive for a contrast ratio of 7:1, especially in small text" for custom colours, and warns that Increase Contrast and Reduce Transparency in Dark Mode can expose dark text on dark backgrounds; its Accessibility page asks for a higher-contrast scheme when Increase Contrast is on and a contrast check in both appearances. That page's contrast table, which Apple says takes its values "from WCAG Level AA", allows 3:1 for bold text of any size, whereas WCAG allows 3:1 for bold text only from 14 point (EV-A11Y-002); on the web, apply the WCAG threshold. Material 3 offers standard, medium (minimum 3:1) and high (7:1) contrast levels, applied automatically to light and dark themes. The W3C Media Queries Level 5 draft defines `prefers-contrast` with `more` and `less` values, and calls an unqualified query that imposes high-contrast styles "incorrect and user-hostile" because it also hits people who asked for less. WCAG's 7:1 figure is SC 1.4.6 (Level AAA), chosen to compensate for vision loss of about 20/80.
**Sources:**
- Apple, "Dark Mode", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/dark-mode
- Apple, "Accessibility", Human Interface Guidelines, Vision — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Material Design 3, "Color system: How the system works", Color roles support three levels of contrast — https://m3.material.io/styles/color/system/how-the-system-works
- W3C, "Media Queries Level 5", Working Draft 19 February 2026, §12.3 prefers-contrast — https://www.w3.org/TR/mediaqueries-5/#prefers-contrast
- W3C, "Understanding SC 1.4.6: Contrast (Enhanced)", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/contrast-enhanced.html
**Applies when:** any product with a dark appearance or user contrast settings, on Apple platforms, Android and the web.

## EV-COLOR-014: Light mode reads better for most people; offer dark rather than forcing it
**Strength:** research-backed
**Claim:** For text-heavy products aimed at the general population, do not make dark the only or default appearance on legibility grounds; offer it as an option, because it helps some low-vision users and some people simply prefer it.
**Evidence:** NN/g's literature review reports that Piepenbrock et al. (2013) found light mode better for both visual-acuity and proofreading tasks in young (18 to 33) and older (60 to 85) adults, with the advantage growing as font size shrank, and that Dobres et al. (2017) found light mode better under simulated night-time lighting with no significant difference in simulated daytime. In Legge's study, each of 7 participants with cloudy ocular media (such as cataract) had better reading rates in dark mode. NN/g concludes that light mode gives better performance most of the time for normal vision, does not recommend dark by default for a general audience, and recommends letting people switch, especially in long-form reading products.
**Sources:**
- Nielsen Norman Group, Raluca Budiu, "Dark Mode vs. Light Mode: Which Is Better?", 2020 — https://www.nngroup.com/articles/dark-mode/
**Applies when:** choosing the default appearance of reading-heavy websites and apps.
**Exception:** NN/g notes that larger text and bright ambient light can erase some of the light-mode advantage, and that some low-vision users do better in dark mode.

## EV-COLOR-015: Keep translucent materials legible with thicker material or a dimming layer
**Strength:** standard
**Claim:** When controls sit on a translucent layer over content, pick a more opaque material (or add a dimming layer) where the content behind is bright or busy, use the system's vibrant label colours on it, and keep glass effects to the navigation and control layer. Over colourful content, keep toolbar and tab-bar labels monochrome.
**Evidence:** Apple's Materials page says "Thicker materials, which are more opaque, can provide better contrast for text and other elements with fine features", advises against quaternary vibrancy on thin and ultra-thin materials "because the contrast is too low", and suggests "a dark dimming layer of 35% opacity" behind clear Liquid Glass over bright content. It tells designers to keep Liquid Glass out of the content layer and to use it sparingly. Apple's Color page recommends a monochromatic appearance for toolbars and tab bars over colourful content, and a legible resting state at the top of scrolling content. Material 3 dims what lies beneath modals and expanded navigation with a scrim, using the scrim colour role "at an opacity of 32%".
**Sources:**
- Apple, "Materials", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/materials
- Apple, "Color", Human Interface Guidelines, Liquid Glass color — https://developer.apple.com/design/human-interface-guidelines/color
- Material Design 3, "Elevation: Applying elevation", Scrims — https://m3.material.io/styles/elevation/applying-elevation
**Applies when:** blurred or translucent bars, sheets and overlays; Apple material names apply to Apple platforms, the Material scrim to Android and web per Material.

## EV-COLOR-016: Check every icon and image in both appearances
**Strength:** standard
**Claim:** Tint icons with adaptive colours, provide separate light and dark assets where an edge or outline disappears, soften glaring white areas in images, and do not invert photographs. Light-on-dark icons may need a slightly lighter stroke to look the same size.
**Evidence:** Apple's Dark Mode page recommends SF Symbols tinted with dynamic colours, separate interface icons where needed (a full-moon icon may need a dark outline on light backgrounds only), separate light and dark assets when one asset works in only one mode, and slightly darkening content images with white backgrounds so they do not glow. Android Developers lists "Using a drawable icon that is a static color" as a dark-theme pitfall. web.dev reports that most people it surveyed preferred slightly less vibrant images in dark mode, that research shows people dislike inversion for photos though it works for most icons, and suggests a slightly darker white than pure white, such as rgb(250, 250, 250), to prevent glowing against dark content. Material 3 sets the symbol grade to 0 for a dark icon on a light background and -25 for a light icon on a dark background to offset visual bleed.
**Sources:**
- Apple, "Dark Mode", Human Interface Guidelines, Icons and images — https://developer.apple.com/design/human-interface-guidelines/dark-mode
- Android Developers, "Implement dark theme", Best practices — https://developer.android.com/develop/ui/views/theming/darktheme
- web.dev, Thomas Steiner, "prefers-color-scheme: Hello darkness, my old friend", 2019 — https://web.dev/articles/prefers-color-scheme
- Material Design 3, "Icons: Applying icons", Grade — https://m3.material.io/styles/icons/applying-icons
**Applies when:** icons, logos, illustrations and photos shown in a product with both appearances, on Apple platforms, Android and the web.
