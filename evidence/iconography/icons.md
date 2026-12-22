# Iconography evidence: icons

This file covers interface icons and app icons: visible labels, recognisable and simple drawing, standard meanings, a consistent style, matching adjacent text, size and grid, state through fill, which parts of an icon need contrast, localisation, and app-icon design. Sources are the Apple Human Interface Guidelines (Icons, SF Symbols, App icons, Branding, Accessibility), Material Design 3 icon guidance, WCAG 2.2 and Nielsen Norman Group. Claims are `standard` because each rests on a platform guideline or WCAG; NN/g's icon research and advice are cited in support. The general 3:1 rule for graphical objects is EV-A11Y-003, accessible names are EV-A11Y-013 and EV-A11Y-014, and target size is EV-A11Y-009 and EV-A11Y-010; icons in dark mode are in EV-COLOR-016.

## EV-ICON-001: Pair icons with a visible text label
**Strength:** standard
**Claim:** Show a text label next to icons, always visible and not revealed on hover, and, following Material, give complex or key-action icons a text label when they are drawn below 20dp. Omit labels only for the few icons whose meaning is unambiguous. Navigation destinations have their own label rules in EV-NAV-018.
**Evidence:** Material 3 says to "Use caution if icons are displayed without labels", that navigation items must have labels for clarity and accessibility, and that complex icons and icons with a key action need a text label below 20dp. NN/g's "Icon Usability" says a label "must be present alongside an icon to clarify its meaning", that labels should be visible at all times, and that hover-revealed labels add interaction cost and fail on touch devices. NN/g reports that only a few icons (home, print, the magnifying glass for search) are widely recognised, and that in one usability study a clock icon used for page history was never clicked by any participant. Where an icon must stand alone, it needs an accessible name that states the action and, on the web, a tooltip (EV-CTRL-005, EV-OVERLAY-024).
**Sources:**
- Material Design 3, "Icons: Applying icons", Accessibility and Localizing icons — https://m3.material.io/styles/icons/applying-icons
- Nielsen Norman Group, Aurora Harley, "Icon Usability", 2014 — https://www.nngroup.com/articles/icon-usability/
**Applies when:** navigation bars, toolbars, action rows and any icon button, on web and native.
**Exception:** Material allows simple symbols such as rating stars to stand alone at any size if they remain identifiable, and allows labels to be omitted where reduced visual impact is necessary, provided the meaning stays unambiguous.

## EV-ICON-002: Draw icons simply, with a familiar metaphor, and test recognition
**Strength:** standard
**Claim:** Reduce each icon to the few shapes needed to recognise one concept, use a metaphor directly related to the action or content, and test that people can name its meaning and remember it.
**Evidence:** Apple's HIG says "Create a recognizable, highly simplified design", and that icons work best with "familiar visual metaphors that are directly related to the actions they initiate or content they represent"; custom SF Symbols should be simple, recognisable, inclusive and directly related to what they represent. Material 3's icon principles say to simplify icons for clarity and legibility, make them graphic and bold, avoid delicate organic shapes, and not be overly literal. NN/g advises schematic designs because intricate details are hard to see at small sizes, a 5-second rule (if an icon takes more than 5 seconds to think of, it is unlikely to communicate), and testing icons for recognisability and memorability.
**Sources:**
- Apple, "Icons", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/icons
- Apple, "SF Symbols", Human Interface Guidelines, Custom symbols — https://developer.apple.com/design/human-interface-guidelines/sf-symbols
- Material Design 3, "Icons: Designing icons", Design principles — https://m3.material.io/styles/icons/designing-icons
- Nielsen Norman Group, Aurora Harley, "Icon Usability", 2014 — https://www.nngroup.com/articles/icon-usability/
**Applies when:** designing or choosing any custom interface icon.

## EV-ICON-003: Use the standard icon for a standard action, and never give it a new meaning
**Strength:** standard
**Claim:** For common actions (search, share, delete, add, close, more) use the platform's standard glyph, and do not reuse a familiar glyph for a different function. Where meaning varies across products (heart, star), label it.
**Evidence:** Apple's Icons page lists the SF Symbols to use for common actions, for example magnifyingglass for Search, square.and.arrow.up for Share, trash for Delete and ellipsis for More, and its Branding page tells designers to "use standard symbols to represent common actions". NN/g reports that heart and star icons are used for favourites, bookmarks, featured items and ratings, so they compete and are hard to interpret, and gives an example of an app using the three-line menu icon to open a list, which differs from its usual navigation meaning. This applies the general conventions heuristic in EV-HEUR-004 to icons. Hiding the main navigation behind the three-line menu icon is a separate question, covered by EV-NAV-016.
**Sources:**
- Apple, "Icons", Human Interface Guidelines, Standard icons — https://developer.apple.com/design/human-interface-guidelines/icons
- Apple, "Branding", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/branding
- Nielsen Norman Group, Aurora Harley, "Icon Usability", 2014 — https://www.nngroup.com/articles/icon-usability/
**Applies when:** any icon for a common action; the SF Symbol names apply to Apple platforms, the principle to web and native.

## EV-ICON-004: Keep one style, stroke weight and perspective across the icon set
**Strength:** standard
**Claim:** Draw or choose every icon in a product with the same style (outlined, filled, rounded or sharp), stroke weight, level of detail and front-facing perspective, and do not mix icon families.
**Evidence:** Apple's HIG says all interface icons, custom or system, "need to use a consistent size, level of detail, stroke thickness (or weight), and perspective", adjusting dimensions where visual weight differs. Material 3 says to "Use and maintain a consistent visual style throughout one icon set" and not to mix styles; it recommends a 2dp stroke or regular weight (400), says not to use the lightest weight at the standard 24dp size (minimum 200), to apply weights consistently, and to make icons face forward rather than tilted or dimensional.
**Sources:**
- Apple, "Icons", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/icons
- Material Design 3, "Icons: Designing icons" — https://m3.material.io/styles/icons/designing-icons
- Material Design 3, "Icons: Applying icons", Weight — https://m3.material.io/styles/icons/applying-icons
**Applies when:** any product with more than one icon, especially when mixing a library set with custom icons.

## EV-ICON-005: Match icon weight and size to the text beside it
**Strength:** standard
**Claim:** When an icon sits next to text, give it the same optical weight and a matching size, and align it optically with the text rather than on the same geometric baseline.
**Evidence:** Apple's HIG says to match the weights of interface icons and adjacent text unless one should be emphasised; SF Symbols comes in nine weights that correspond to the San Francisco font weights and in three scales defined relative to its cap height, so emphasis can change without breaking the weight match. Material 3 says to use the same size and the same optical weight for symbols and text, and to shift the symbol baseline down by approximately 11.5% of the text size. Apple also recommends padding asymmetric icons so they look optically centred.
**Sources:**
- Apple, "Icons", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/icons
- Apple, "SF Symbols", Human Interface Guidelines, Weights and scales — https://developer.apple.com/design/human-interface-guidelines/sf-symbols
- Material Design 3, "Icons: Applying icons", Using Material Symbols with typography — https://m3.material.io/styles/icons/applying-icons
**Applies when:** buttons, list rows, menu items and inline labels that combine an icon with text.

## EV-ICON-006: Draw icons on a standard grid and give them a larger hit area
**Strength:** standard
**Claim:** Design interface icons as vectors on a fixed grid (Material: 24dp with a 20dp live area) and make the tappable area larger than the glyph (Material: 48dp around a 24dp icon). Use the larger optical sizes for prominent actions and the 20dp size mainly in desktop and dense layouts.
**Evidence:** Material 3 displays standard icons at 24dp x 24dp, with additional optical sizes of 20dp (desktop and dense layouts), 40dp and 48dp, and keeps icon content in a 20dp x 20dp live area with 2dp of padding. It says 24dp symbols "should have a target size of 48dp by default", and that with mouse and keyboard a 20dp symbol can use a 40dp target. Apple's HIG asks for custom interface icons in a vector format such as PDF or SVG so the system can scale them for high-resolution displays. Target minimums are in EV-A11Y-009 and EV-A11Y-010.
**Sources:**
- Material Design 3, "Icons: Designing icons", Icon sizes and layout — https://m3.material.io/styles/icons/designing-icons
- Material Design 3, "Icons: Applying icons", Target size — https://m3.material.io/styles/icons/applying-icons
- Apple, "Icons", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/icons
**Applies when:** producing or placing interface icons; the dp values apply to Android and web per Material.

## EV-ICON-007: Show icon state with a fill or variant, not colour alone
**Strength:** standard
**Claim:** Mark selected, active or unavailable states by changing the icon's form (outline to fill, added slash, heavier grade) in addition to any colour change, and follow the platform's default for which variant a container uses.
**Evidence:** Apple's SF Symbols guidance suggests the slash variant to show that an item or action is unavailable and the fill variant to indicate selection, and notes that an iOS tab bar prefers fill while a toolbar takes outline; the Icons page adds that standard bars and buttons update the selected appearance automatically. Material 3 says the fill axis "can be used to convey a state of transition, such as unfilled and filled states", shows navigation with filled symbols for selected items, and recommends a positive grade to emphasise an active icon state. Pairing form with colour also satisfies the colour-only rule in EV-A11Y-004.
**Sources:**
- Apple, "SF Symbols", Human Interface Guidelines, Design variants — https://developer.apple.com/design/human-interface-guidelines/sf-symbols
- Apple, "Icons", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/icons
- Material Design 3, "Icons: Applying icons", Fill and Grade — https://m3.material.io/styles/icons/applying-icons
**Applies when:** tab and navigation bars, toggle buttons (favourite, watchlist, bookmark) and any icon with on/off or selected states.

## EV-ICON-008: Give the parts of an icon that carry its meaning 3:1 contrast, in every rendering mode
**Strength:** standard
**Claim:** Work out which parts of an icon someone must see to recognise it (the whole glyph for a single-colour icon; each distinguishing part of a multi-colour one) and check those parts at 3:1 against what is directly behind them. Re-check whenever the icon is tinted, layered or rendered in a different colour mode.
**Evidence:** The WCAG 2.2 Understanding document for SC 1.4.11 says the term "graphical object" applies to stand-alone icons such as a print icon, that for single-colour icons the entire image is the graphical object, and that only the parts needed to understand the graphic must contrast. Its examples include a white phone icon on an orange circle, which passes at more than 3:1 regardless of what lies behind the circle, and a magnet whose light tips must contrast with its red body, or it reads as a horseshoe. Apple's Accessibility page asks for enough contrast between "foreground text and icons and background colors". Its SF Symbols page offers monochrome, hierarchical, palette and multicolour rendering, and says to confirm each mode works in every context, because size and background contrast affect how well people can make out the symbol's details. This applies the 3:1 rule in EV-A11Y-003 to icon drawing.
**Sources:**
- W3C, "Understanding SC 1.4.11: Non-text Contrast", WCAG 2.2, Graphical Objects — https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- Apple, "Accessibility", Human Interface Guidelines, Vision — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Apple, "SF Symbols", Human Interface Guidelines, Rendering modes — https://developer.apple.com/design/human-interface-guidelines/sf-symbols
**Applies when:** icons on coloured buttons, badges and chips, multi-colour or layered symbols, and status icons without text, on web and native.

## EV-ICON-009: Localise icons: avoid embedded text, mirror for right-to-left, and test across cultures
**Strength:** standard
**Claim:** Keep words and letters out of icons unless they are the concept itself, localise any characters you do use, provide mirrored versions for right-to-left layouts, and check that metaphors and figures read correctly in each market.
**Evidence:** Apple's HIG says to include text in icons only when essential, to localise any characters shown, to supply a flipped version for right-to-left contexts, and to prefer gender-neutral human figures and images recognisable across cultures. Material 3 recommends testing iconography "across age groups, cultures, and languages", translating icons for local markets (a cart, bag or basket for checkout), and minding that symbols such as owls carry different meanings in different cultures. NN/g gives the example that envelopes look the same worldwide while mailboxes do not, making an envelope the more international email icon.
**Sources:**
- Apple, "Icons", Human Interface Guidelines, Best practices — https://developer.apple.com/design/human-interface-guidelines/icons
- Material Design 3, "Icons: Applying icons", Localizing icons — https://m3.material.io/styles/icons/applying-icons
- Nielsen Norman Group, Aurora Harley, "Icon Usability", 2014 — https://www.nngroup.com/articles/icon-usability/
**Applies when:** products shipped in more than one language or region.

## EV-ICON-010: Keep app icons simple and consistent across appearance variants
**Strength:** standard
**Claim:** Build the app icon around one simple idea with few shapes on a plain background, avoid words and photos (and, on watchOS, a black background), and keep the same core features in the default, dark, clear and tinted variants.
**Evidence:** Apple's App icons page says "Embrace simplicity in your icon design", warning that fine features look busy with system effects and are hard to discern at smaller sizes. It says text in icons does not support accessibility or localisation and is often too small to read, recommends "Prefer illustrations to photos", and advises lightening a black background so the icon does not blend into the display. It asks for the same core visual features across default, dark, clear and tinted appearances so people can still find the app, and lists a 1024x1024 px layout size for iOS, iPadOS and macOS icons.
**Sources:**
- Apple, "App icons", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/app-icons
**Applies when:** iOS, iPadOS, macOS and watchOS app icons; Material 3 snapshots used here contain no app-icon guidance.
