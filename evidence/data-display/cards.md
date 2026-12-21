# Data display evidence: cards

This file covers cards: a card as one subject, when cards beat lists and when they do not, whether the whole card or the controls inside it are the target, keyboard and screen reader behaviour, content hierarchy on a card, and card gestures and scrolling. Sources are Material Design 3 card guidance and Nielsen Norman Group articles. Claims resting on Material are `standard`; EV-DATA-012 is `convention` because the NN/g articles give practitioner guidance and mention eyetracking observations without reporting study data.

## EV-DATA-011: Make each card about one subject, and do not box content that needs no box
**Strength:** standard
**Claim:** Use a card to show the content and actions for one subject, as a short summary that leads to more detail. Do not wrap content in cards when spacing, headings or dividers would give a simpler hierarchy.
**Evidence:** Material says to "Use a card to display content and actions on a single topic", that cards can serve as entry points to deeper detail, and, as a don't: "Don't force content into cards when spacing, headlines, or dividers would create a simpler visual hierarchy". NN/g defines a card as "A container for a few short, related pieces of information" intended as a linked, short representation of a conceptual unit, and says a card usually offers an entry point to further details rather than the full details. NN/g adds that a photo gallery does not need cards, because the images are self-contained and opening one yields only a larger version.
**Sources:**
- Material Design 3, "Cards – Guidelines" — https://m3.material.io/components/cards/guidelines
- Page Laubheimer, "Cards: UI-Component Definition", Nielsen Norman Group, 2016 — https://www.nngroup.com/articles/cards-component/
**Applies when:** deciding whether to use a card, and what goes in it, on Android, the web and any card-based layout.

## EV-DATA-012: Use cards for browsing mixed content; use a list or table when people search or compare
**Strength:** convention
**Claim:** Cards suit browsing collections of different kinds of content, such as dashboards and mixed feeds. When the items are all of one type and people need to find a specific one or compare them, a vertical list or a table is easier to scan and compare.
**Evidence:** NN/g says cards are better suited to browsing than searching, because card layouts play down ranking, are less scannable than lists since element positions vary, and take more space so fewer items fit on screen; it recommends a standard vertical list, or an image grid, for homogeneous items such as products or similar articles. It says cards are a poor choice for comparison because items are not structured predictably, noting that its eyetracking showed people looking back and forth between items when comparing. NN/g's data-tables article says a card presentation of multivariate data makes people reorient spatially from card to card, making comparison "cognitively effortful and slow". Material similarly suggests swapping cards for lists on compact screens, where lists show images and text more compactly.
**Sources:**
- Page Laubheimer, "Cards: UI-Component Definition", Nielsen Norman Group, 2016 — https://www.nngroup.com/articles/cards-component/
- Page Laubheimer, "Data Tables: Four Major User Tasks", Nielsen Norman Group, 2022 — https://www.nngroup.com/articles/data-tables/
- Material Design 3, "Cards – Guidelines" — https://m3.material.io/components/cards/guidelines
**Applies when:** choosing between cards, lists, grids and tables for a collection, on any platform.

## EV-DATA-013: Decide whether the card or its controls are the target; Material says not to put actions on an actionable card, NN/g accepts a whole-card link with secondary buttons
**Strength:** standard
**Claim:** Material makes a card either directly actionable with no buttons or links inside, or a plain container whose buttons and links are the only targets, and says an action should not be placed on an actionable surface. NN/g describes the common web pattern of a card that opens its detail page when clicked anywhere, with a few secondary buttons or links inside, and credits the large target for better usability. Pick one model per card and make the result clear to every input method.
**Evidence:** Material's cards accessibility page says a card can be a non-actionable container holding buttons and links, or directly actionable without any, to avoid stacking actionable elements, and that an action should not be placed on an actionable surface; actionable cards ripple and show a hover state, non-actionable cards do not. Material's guidelines also say a card "can be one large touch target triggering an expanded detail screen". NN/g says that in most implementations clicking or tapping anywhere on a card goes to a details page, some cards also include secondary call-to-action buttons or links, and the larger touch zone substantially improves usability on touch and mouse devices, citing Fitts' Law.
**Sources:**
- Material Design 3, "Cards – Accessibility" — https://m3.material.io/components/cards/accessibility
- Material Design 3, "Cards – Guidelines" — https://m3.material.io/components/cards/guidelines
- Page Laubheimer, "Cards: UI-Component Definition", Nielsen Norman Group, 2016 — https://www.nngroup.com/articles/cards-component/
**Applies when:** any clickable card, such as media posters, product tiles and article teasers, on Android and the web (Material) and websites (NN/g).

## EV-DATA-014: Give actionable cards one tab stop and a role; let non-actionable cards pass focus to their controls
**Strength:** standard
**Claim:** A directly actionable card is one tab stop and can take a button or link role, depending on what it does. A non-actionable card is not a tab stop and has no role; every button and link inside it is, and all of them are visited before focus moves to the next card. Screen readers should hear the card's content in a sensible order, with decorative images hidden.
**Evidence:** Material says all interactive elements of cards need a tab stop, directly actionable cards are tab stops, and for non-actionable cards every actionable element in the card is a tab stop, so they are all visited before focus moves to the next card. It says directly actionable cards can have the button or link role, non-actionable cards are purely containers that need no role, a decorative image should be hidden from screen readers, and gives an example reading order of heading, image, body text, primary button, secondary button. Space or Enter performs the action or opens a secondary action such as a menu.
**Sources:**
- Material Design 3, "Cards – Accessibility" — https://m3.material.io/components/cards/accessibility
**Applies when:** building card grids, lists and carousels on Android and the web per Material; the keyboard behaviour also matters for WCAG keyboard operability (see EV-A11Y-008).

## EV-DATA-015: Lead with a headline, and keep each field in the same place on every card
**Strength:** standard
**Claim:** Order card content by importance, with a headline naming the subject, and put each kind of information, such as a price or a date, in the same place on every card so people can scan and compare. Text or icons placed on a card image follow EV-ICON-012.
**Evidence:** Material says text and images on a card should be placed to show a clear hierarchy, that the headline often communicates the card's subject, and that content can have different levels of emphasis depending on importance. NN/g notes that people struggle to find information such as price in card layouts that are not predictably arranged, and recommends a consistent visual treatment for items people will compare. Material's advice against text or icons on images, with a scrim or bounding shape where unavoidable, is recorded with the other text-over-image guidance in EV-ICON-012.
**Sources:**
- Material Design 3, "Cards – Guidelines" — https://m3.material.io/components/cards/guidelines
- Page Laubheimer, "Cards: UI-Component Definition", Nielsen Norman Group, 2016 — https://www.nngroup.com/articles/cards-component/
**Applies when:** laying out the content of any card, on Android and the web.

## EV-DATA-016: Give a card at most one swipe action, nothing swipeable inside it, and expand it rather than scrolling inside it on mobile
**Strength:** standard
**Claim:** Assign at most one swipe action to a card, such as dismiss or archive, and do not put swipeable content such as an image carousel or pagination inside a card. To show more of a card's content, expand the card; on mobile do not make card content scroll inside the card.
**Evidence:** Material says "A card should only have one swipe action assigned to it", and that cards should not contain content that can be swiped, such as an image carousel or pagination. It says content taller than the maximum card height is truncated and does not scroll but can be shown by expanding the card, and that on mobile cards cannot scroll internally because that could produce two scroll bars; on desktop, card content can expand and scroll within the card. When a card is picked up to reorder it, its elevation increases and it should not push other elements aside. The swipe action still needs a single-pointer alternative (EV-DATA-005).
**Sources:**
- Material Design 3, "Cards – Guidelines" — https://m3.material.io/components/cards/guidelines
**Applies when:** cards in lists, grids and feeds with gestures or expandable content, on Android and mobile web per Material.
**Exception:** on desktop, Material allows card content to expand and scroll within the card.
