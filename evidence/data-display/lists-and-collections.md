# Data display evidence: lists and collections

This file covers how to present sets of items: when to use a list and when a grid or collection, how to build a row, selection, row actions, swipe actions and their visible alternatives, dividers, pagination against infinite scrolling, list semantics, and carousels. Sources are the Apple Human Interface Guidelines, Material Design 3 component guidance, WCAG 2.2 Understanding documents and the W3C WAI carousels tutorial, and Nielsen Norman Group articles. Most claims are `standard` because they rest on platform guidelines or WCAG; EV-DATA-007 is `convention` because the NN/g article gives practitioner guidance without study data of its own, and EV-DATA-010 is `research-backed` because Material's carousel page reports its own studies.

## EV-DATA-001: Show text-led items in a list; reserve grids and collections for visual items
**Strength:** standard
**Claim:** Present items that people read and scan, such as titles, names and settings, in a vertical list or table. Use a grid or collection when the items are mainly images, or vary widely in size, and the image itself helps people choose.
**Evidence:** Apple's Lists and tables page says to prefer displaying text in a list or table, because the row format makes text easy to scan and read, and to consider a collection for items that vary widely in size or for a large number of images. Apple's Collections page calls collections ideal for image-based content and suggests a table instead for text, which is simpler to view and digest in a scrollable list. Material describes lists as vertical groups "optimized for reading comprehension" and notes that at larger breakpoints a list can be swapped for cards or a carousel, which use the same elements but take more space. NN/g's article on mobile list thumbnails adds that when list content is primarily visual, such as videos or photographs, images should be prioritised with large thumbnails or a grid.
**Sources:**
- Apple, "Lists and tables", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/lists-and-tables
- Apple, "Collections", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/collections
- Material Design 3, "Lists – Guidelines" — https://m3.material.io/components/lists/guidelines
- Aurora Harley, "List Thumbnails on Mobile: When to Use Them and Where to Place Them", Nielsen Norman Group, 2015 — https://www.nngroup.com/articles/mobile-list-thumbnail/
**Applies when:** choosing the layout for any set of items, such as search results, libraries, settings and catalogues, on Apple platforms, Android and the web.
**Exception:** EV-DATA-012 covers cards, which suit browsing mixed content types rather than scanning one type.

## EV-DATA-002: Give every row the same anatomy; Material always anchors visuals at the leading edge, NN/g puts secondary thumbnails on the trailing side
**Strength:** standard
**Claim:** Put the same kind of content in the same position in every row, keep label text short, and keep supporting text to one to three lines, truncating rather than letting rows balloon. On thumbnails the sources disagree: Material puts supporting visuals at the leading edge of every row, while NN/g puts a thumbnail first only when the image is what people choose by, and on the trailing side when it is secondary or not every item has one.
**Evidence:** Material says to place supporting visuals and primary text in the same position in each list item and not to vary the position of elements within a list; it says to keep label text brief and to "Limit supporting text to one to three lines", and cautions against placing visuals in the centre of a row. Material's do example reads: "Place supporting visuals, like thumbnails, at the leading edge of a row to improve scannability". Apple says to keep item text succinct to minimise truncation and wrapping, suggests listing only item titles when each item has a lot of text, and notes that an ellipsis in the middle of text can keep both the beginning and the end recognisable. NN/g advises placing a thumbnail on the left (in left-to-right languages) only if the image is essential for choosing, on the right if it is secondary to the text, and on the right when images are not available for every item so that the text stays left-aligned and scannable; it also says to drop thumbnails that are too small or generic to help people decide.
**Sources:**
- Material Design 3, "Lists – Guidelines" — https://m3.material.io/components/lists/guidelines
- Apple, "Lists and tables", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/lists-and-tables
- Aurora Harley, "List Thumbnails on Mobile: When to Use Them and Where to Place Them", Nielsen Norman Group, 2015 — https://www.nngroup.com/articles/mobile-list-thumbnail/
**Applies when:** designing list rows on Android and the web (Material), Apple platforms (Apple), and mobile lists generally (NN/g). The thumbnail-placement disagreement matters for lists where some items lack an image or the image is secondary.

## EV-DATA-003: Show selection clearly, with a cue that is more than colour
**Strength:** standard
**Claim:** When people select a list item, give feedback that matches what selection does: a lasting highlight when the row opens a level in a hierarchy, a checkmark or control when it toggles an option. Mark the selected state with at least two cues, such as a checkmark plus a fill, never colour alone.
**Evidence:** Apple says a table that helps people navigate a hierarchy persistently highlights the selected row to clarify the path, while a table that lists options often highlights a row only briefly before adding an image such as a checkmark. Material says the selected state applies to the entire list item, says not to rely on colour as the only visual cue, and suggests radio buttons or checkboxes, leading or trailing icons, or a non-colour style; its example caption reads "Use two visual cues to show a list item is selected, like a leading checkmark and filled color". This is a list-specific application of the colour-only rule in EV-A11Y-004.
**Sources:**
- Apple, "Lists and tables", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/lists-and-tables
- Material Design 3, "Lists – Guidelines" — https://m3.material.io/components/lists/guidelines
- Material Design 3, "Lists – Accessibility" — https://m3.material.io/components/lists/accessibility
**Applies when:** any selectable list, such as option pickers, multi-select lists, and navigation lists in a split view, on Apple platforms, Android and the web.

## EV-DATA-004: Give a row one primary action area and at most a few trailing actions
**Strength:** standard
**Claim:** Let the main part of a row carry its primary action and put secondary actions, two or three at most, at the trailing end. A trailing icon that only shows status should not look or act like a button, and a row that is a single action or a selection should not also hold nested actions.
**Evidence:** Material says the primary action should take up most of the space in the leading and content positions, secondary actions such as a bookmark or menu go in the trailing position, and to "Limit trailing actions to two or three." It says a trailing icon shows status, such as locked or pinned, and is not interactive, so a trailing action should use an icon button; single-select, multi-select and single-action list items cannot have secondary nested actions. Apple says, for iOS, iPadOS and visionOS, to use an info button only to reveal more information about a row and a disclosure indicator to drill into a row's subviews, and to avoid an alphabetical index on a table whose rows have trailing controls, because the two sit on the same side and are easy to hit by mistake. NN/g's data-tables article adds that inline row actions work for one or two actions, but more become crowded and unlabelled or hidden behind hover or a generic Actions menu.
**Sources:**
- Material Design 3, "Lists – Guidelines" — https://m3.material.io/components/lists/guidelines
- Apple, "Lists and tables", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/lists-and-tables
- Page Laubheimer, "Data Tables: Four Major User Tasks", Nielsen Norman Group, 2022 — https://www.nngroup.com/articles/data-tables/
**Applies when:** list rows and table rows that carry actions besides opening the item, on Android and the web (Material), iOS, iPadOS and visionOS (Apple's accessory rules), and data tables (NN/g).

## EV-DATA-005: Never make swipe the only way to reach a row action
**Strength:** standard
**Claim:** Any action revealed by swiping a list item or card must also be available through a single-pointer alternative, such as a visible more button, a tap or a long-press menu. When swipe is offered, keep the item identifiable while its actions show, confirm or allow undo for destructive actions, and give the gesture one consistent meaning.
**Evidence:** Material says swipeable list items "should include alternative ways to access hidden actions, such as a more icon", lists single tap, double tap, long press or other single-point interactions as alternatives, and says a full swipe triggers the primary action, which must be the final end-aligned option. Material's cards accessibility page says that to meet its accessibility standards any dragging and swiping interaction needs a single-pointer alternative, such as choosing the same action from a menu. NN/g reports that contextual swipe lacks signifiers, can hide the content being acted on, and is often used inconsistently; it recommends keeping the item in view, asking for confirmation before a destructive action or offering a salient undo, limiting swipe to destructive actions, and keeping its meaning consistent across the app. EV-STATE-010 applies the same alternative rule to pull-to-refresh.
**Sources:**
- Material Design 3, "Lists – Guidelines" — https://m3.material.io/components/lists/guidelines
- Material Design 3, "Lists – Accessibility" — https://m3.material.io/components/lists/accessibility
- Material Design 3, "Cards – Accessibility" — https://m3.material.io/components/cards/accessibility
- Angie Li, "Using Swipe to Trigger Contextual Actions", Nielsen Norman Group, 2017 — https://www.nngroup.com/articles/contextual-swipe/
**Applies when:** any list item or card with swipe-to-reveal or swipe-to-dismiss actions, on Android per Material and on touch interfaces generally per NN/g.

## EV-DATA-006: Separate list items with space first; use dividers sparingly and to show hierarchy
**Strength:** standard
**Claim:** Separate items in a contained list with gaps or plain margin, and add divider lines only when an uncontained or complex list needs stronger separation. Where dividers are used, use full-width lines between unrelated sections and inset lines between related items, so the lines reinforce the hierarchy.
**Evidence:** Material's lists guidance says to use gaps for contained lists and to "Limit dividers to uncontained or complex lists, only when a stronger visual separation is necessary." Its divider guidance says to use full-width dividers for larger sections of unrelated content and inset dividers for related content within a section, notes that "Too many divider lines will make an interface look cluttered", and says list items with repetitive formats may not need an inset divider, the margin between items being enough. Apple's Boxes page makes the same point for grouping boxes: nesting boxes to define subgroups can make an interface feel busy, so use padding and alignment for further grouping. This extends EV-LAYOUT-005 to lists.
**Sources:**
- Material Design 3, "Lists – Guidelines" — https://m3.material.io/components/lists/guidelines
- Material Design 3, "Divider – Guidelines" — https://m3.material.io/components/divider/guidelines
- Apple, "Boxes", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/boxes
**Applies when:** separating list items and groups on Android and the web (Material) and grouping content in boxes on Apple platforms.
**Exception:** dense data tables, where row rules or alternating rows help people track values across columns (see EV-DATA-019).

## EV-DATA-007: Choose pagination, Load More or infinite scroll by task, and keep people's place
**Strength:** convention
**Claim:** Avoid plain infinite scrolling when people look for a specific item, compare items far apart, or only need the top results; use pagination or a Load More button there. Where infinite scrolling or Load More is used, show that more content is loading, keep the footer reachable, and return people to the same position in the list when they come back from an item.
**Evidence:** NN/g lists the drawbacks of infinite scrolling: content is hard to find again, an "illusion of completeness" when there is no sign that more is loading, an unreachable footer, a long tab path for keyboard users, and slower loading. It says sites that do not save the user's place make people scroll back through content they have seen after pressing Back. A Load More button restores access to the footer and signals that more content exists, at the cost of an extra click. NN/g does not recommend infinite scrolling for finding something specific, comparing items in a long list, or inspecting only the top items, and says it suits browsing homogeneous items with no particular goal, such as feeds. The article cites published studies but reports no data of its own, and notes there is no user-testing data yet for infinite scrolling with integrated pagination. EV-STATE-008 covers where to place the loading indicator for new items.
**Sources:**
- Tim Neusesser, "Infinite Scrolling: When to Use It, When to Avoid It", Nielsen Norman Group, 2022 — https://www.nngroup.com/articles/infinite-scrolling-tips/
**Applies when:** long listing pages such as search results, catalogues, feeds and libraries, on the web and in apps.

## EV-DATA-008: Mark up collections as lists, and use ordered markup when the order carries meaning
**Strength:** standard
**Claim:** Build a visual list or grid of items with real list markup so its structure survives when the presentation changes. When the order carries meaning, as in a ranking or a sequence, use an ordered list or table, and keep the programmatic order the same as the visual order.
**Evidence:** WCAG 2.2 SC 1.3.1 Info and Relationships (Level A) requires that "Information, structure, and relationships conveyed through presentation can be programmatically determined or are available in text"; its Understanding document lists bulleted, indented list items among the visual structures this covers. SC 1.3.2 Meaningful Sequence (Level A) requires a correct reading sequence to be programmatically determinable when the sequence affects meaning, and its Understanding document states: "Tables and ordered lists are meaningful sequences, but unordered lists are not." The W3C WAI carousels tutorial says a collection of content items is "typically best represented as unordered lists", which lets a carousel be shown as a plain list of articles on a mobile device.
**Sources:**
- W3C, "Understanding SC 1.3.1: Info and Relationships", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- W3C, "Understanding SC 1.3.2: Meaningful Sequence", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/meaningful-sequence.html
- W3C WAI, "Carousel Structure", Carousels Tutorial — https://www.w3.org/WAI/tutorials/carousels/structure/
**Applies when:** any web page that shows a set of items, such as card grids, search results, rankings, top-N lists and carousels.

## EV-DATA-009: Give every carousel a non-swipe route to all its items and make it fully operable; Material and NN/g disagree on where its controls go
**Strength:** standard
**Claim:** On a vertically scrolling page, give each carousel a way to see all its items without horizontal scrolling, such as a Show all button or a header arrow that opens a vertical page. Put the carousel in a labelled region, make every function work by keyboard, announce which item is shown, let people pause any movement, and do not move focus when they press previous or next. On control placement the sources disagree: Material advises placing buttons above or below the carousel and avoiding them in or beside it, while NN/g says navigation controls belong inside the carousel, not below it.
**Evidence:** Material says that on vertically scrolling pages carousels require an accessible way to view all items without horizontal scrolling and recommends "a Show all button below the carousel", or an arrow icon button of 48dp next to the header; it says the label reads out the total amount of items and the current item in focus, initial focus goes to the first item rather than the container, and "Avoid adding buttons into the carousel container or beside it. Place any buttons above or below the carousel." The W3C WAI carousels tutorial says users must be able to pause carousel movement, all functionality must be keyboard-operable, and changes must be communicated to screen reader users; it uses a polite live region announcing "Item x of y", asks for every carousel to be in a labelled region, and says not to move keyboard focus when the previous or next buttons are used. NN/g's carousel article says to ensure navigation controls appear inside the carousel, not below it or separated by a fold, and to put important carousel content elsewhere in the site too.
**Sources:**
- Material Design 3, "Carousel – Accessibility" — https://m3.material.io/components/carousel/accessibility
- Material Design 3, "Carousel – Guidelines" — https://m3.material.io/components/carousel/guidelines
- W3C WAI, "Carousels Tutorial" — https://www.w3.org/WAI/tutorials/carousels/
- W3C WAI, "Carousel Functionality", Carousels Tutorial — https://www.w3.org/WAI/tutorials/carousels/functionality/
- W3C WAI, "Carousel Structure", Carousels Tutorial — https://www.w3.org/WAI/tutorials/carousels/structure/
- Kara Pernice, "Carousel Usability: Designing an Effective UI for Websites with Content Overload", Nielsen Norman Group, 2013 (last reviewed 2026) — https://www.nngroup.com/articles/designing-effective-carousels/
**Applies when:** any horizontally scrolling row or rotating set of items, such as poster rows, featured-content heroes and image galleries, on Android (Material) and the web (W3C, NN/g).
**Exception:** Material's Show-all requirement does not apply to full-screen carousels.

## EV-DATA-010: Show that a carousel holds more, and where people are in it; keep the item count small
**Strength:** research-backed
**Claim:** Let the next item peek in, partly visible or reduced, so people can tell a carousel scrolls, and show their position when the set is paged. Keep the number of items small enough to count and remember: Material's participants expected around 10 in a multi-item carousel, Apple says more than about 10 page dots are hard to count, and NN/g advises 5 or fewer frames for a one-at-a-time hero carousel.
**Evidence:** Material reports two studies, one quantitative and one qualitative, "with over 200 participants" comparing five carousel designs; it found that "A previewed or squished item strongly indicated that there was more content to swipe through" and that "Participants expected around 10 items in a carousel that scrolled multiple items at once". Apple's Page controls page says page controls suit an ordered, flat set of pages and that "More than about 10 dots are hard to count at a glance", suggesting a grid instead for more pages. NN/g recommends including "5 or fewer frames" in a hero carousel, indicating how many frames there are and which is shown, and bleeding part of the next image to signal more; it says dots are a poor cue on mobile because people often do not notice them.
**Sources:**
- Material Design 3, "Carousel – Overview" (Research) — https://m3.material.io/components/carousel/overview
- Apple, "Page controls", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/page-controls
- Kara Pernice, "Carousel Usability: Designing an Effective UI for Websites with Content Overload", Nielsen Norman Group, 2013 (last reviewed 2026) — https://www.nngroup.com/articles/designing-effective-carousels/
**Applies when:** horizontally scrolling rows of items and one-at-a-time hero carousels, on Android (Material), iOS and iPadOS page controls (Apple), and websites (NN/g). The research finding comes from Material's own studies; the counts from Apple and NN/g are guidance, not measured results.
