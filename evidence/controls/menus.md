# Controls evidence: menus

This file covers menus and the buttons that open them: menu item labels, ordering and grouping, unavailable items, context menus, submenus, the difference between action menus (pull-down buttons) and choice menus (pop-up buttons), destructive items, split buttons, and keyboard and focus behaviour. Sources are the Apple Human Interface Guidelines, Material Design 3 and NN/g. Every claim is labelled `standard` because each rests on Apple or Material guidance; the NN/g articles cited alongside are practitioner convention without controlled studies. Two claims record outright disagreements: whether unavailable items are dimmed or hidden (EV-CTRL-021) and whether context menus show keyboard shortcuts (EV-CTRL-022). General keyboard operability and focus visibility are covered by EV-A11Y-005 to EV-A11Y-008.

## EV-CTRL-019: Write menu items as short verb labels, add an ellipsis when more input follows, and give icons to all items in a group or none
**Strength:** standard
**Claim:** Label each menu item that performs an action with a concise verb or verb phrase, drop articles, and, on Apple platforms, append an ellipsis when choosing the item opens a view that asks for more input; Material says the opposite and omits ellipses from menu items that open a dialog (EV-WRITE-006). Use icons only where they clearly represent the item, and apply them to every item in a group or to none. For an on/off item, either switch the label (Show Map / Hide Map) or show a checkmark.
**Evidence:** Apple's Menus page: "label a menu item that initiates an action using a verb or verb phrase"; "Remove articles like a, an, and the from menu-item labels to save space"; an ellipsis "signals that people need to input information or make additional choices"; "Don’t display an icon if you can’t find one that clearly represents the menu item"; and "provide icons for all menu items in a group, or none of them." For toggled items Apple suggests a changeable label such as Show Map and Hide Map, a verb where the state wording is ambiguous, or a checkmark for attributes in effect. Material's menu accessibility page says the accessible name "should be the same as the menu item text", with the icon marked decorative when the item also has text.
**Sources:**
- Apple, "Human Interface Guidelines: Menus" — https://developer.apple.com/design/human-interface-guidelines/menus
- Material Design 3, "Menus: Accessibility" — https://m3.material.io/components/menus/accessibility
**Applies when:** any menu, including overflow, context, pull-down and app menus, on Apple platforms and on Android and web per Material.

## EV-CTRL-020: Put frequent items first and group related items with separators, keeping groups few
**Strength:** standard
**Claim:** Order menu items so the most important or frequently used come first, where people start reading, and keep logically related commands together in groups divided by a separator or gap. Keep the number of groups small. In a context menu that can open above or below its target, put the most used items nearest the point that opened it.
**Evidence:** Apple: "Prefer listing important or frequently used menu items first", because people scan from the top; group related items with a separator, and keep all related commands in one group "even if the commands don’t all have the same importance." Apple's context-menu guidance says people often read "starting from the part that’s closest to where their finger or pointer revealed it", so the order may need reversing, and "you don’t want more than about three groups in a context menu." NN/g's contextual-menu article recommends listing commands in frequency-of-use order with seldom-used commands low down. Material groups menu items with dividers or gaps and says to "Limit the number of gaps in a menu to one or two".
**Sources:**
- Apple, "Human Interface Guidelines: Menus" — https://developer.apple.com/design/human-interface-guidelines/menus
- Apple, "Human Interface Guidelines: Context menus" — https://developer.apple.com/design/human-interface-guidelines/context-menus
- Nielsen Norman Group, Anna Kaley, "Contextual Menus: Delivering Relevant Tools for Tasks", 2019 — https://www.nngroup.com/articles/contextual-menus/
- Material Design 3, "Menus: Guidelines" — https://m3.material.io/components/menus/guidelines
**Applies when:** any menu with more than a handful of items.
**Exception:** Apple notes that menus of user-defined or dynamically generated content, such as history or bookmarks, can be long and scroll.

## EV-CTRL-021: Dim unavailable menu items rather than remove them, except in Apple context menus, which hide them
**Strength:** standard
**Claim:** In ordinary menus, show an unavailable item dimmed and inactive rather than removing it, so the menu keeps its layout and people can learn that the command exists; keep a menu or submenu openable even when all its items are unavailable. Apple makes the opposite call for context menus: hide unavailable items there. Material and NN/g apply the dim-not-remove rule to all menus, context menus included.
**Evidence:** Apple's Menus page: "An unavailable menu item often appears dimmed and doesn’t respond to interactions", and if every item is unavailable "the menu itself needs to remain available". For the macOS and iPadOS menu bar, Apple says to "Always show the same set of menu items" so people learn what the app supports, disabling rather than hiding unavailable items. Apple's Context menus page: "Hide unavailable menu items, don’t dim them", because a context menu shows only actions relevant to the current selection (macOS Cut, Copy and Paste excepted). Material: "When a menu item can only be used under specific conditions, it should appear disabled rather than be removed", and "Disabled menu items can receive focus but aren't selectable." NN/g's dropdown guidelines say to "Gray out any unavailable options instead of removing them" because removal costs spatial consistency, and its contextual-menu article says to disable irrelevant items rather than hide them so users do not have to hunt for where they went. Tab bars and navigation destinations, which Apple says neither to hide nor disable, are EV-NAV-019.
**Sources:**
- Apple, "Human Interface Guidelines: Menus" — https://developer.apple.com/design/human-interface-guidelines/menus
- Apple, "Human Interface Guidelines: Context menus" — https://developer.apple.com/design/human-interface-guidelines/context-menus
- Apple, "The menu bar", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/the-menu-bar
- Material Design 3, "Menus: Guidelines" — https://m3.material.io/components/menus/guidelines
- Material Design 3, "Menus: Accessibility" — https://m3.material.io/components/menus/accessibility
- Nielsen Norman Group, Angie Li, "Dropdowns: Design Guidelines", 2017 — https://www.nngroup.com/articles/drop-down-menus/
- Nielsen Norman Group, Anna Kaley, "Contextual Menus: Delivering Relevant Tools for Tasks", 2019 — https://www.nngroup.com/articles/contextual-menus/
**Applies when:** menus whose items depend on the current selection or state. Apple's context-menu exception applies to apps on Apple platforms; the dim rule applies to Android and web per Material.

## EV-CTRL-022: Keep context menus short, relevant and duplicated in the visible interface; Apple omits keyboard shortcuts from them, NN/g shows them
**Strength:** standard
**Claim:** A context menu should hold a small set of commands relevant to the item it was opened on, and every one of those commands must also be reachable somewhere visible, because the menu itself is hidden. Support context menus consistently across the app, and give a visible cue (such as an overflow button) where they exist. Apple says not to show keyboard shortcuts in context menus; NN/g recommends showing them.
**Evidence:** Apple: "Prioritize relevancy", "Aim for a small number of menu items", "Support context menus consistently throughout your app", and "Always make context menu items available in the main interface, too"; also "Show keyboard shortcuts in your app’s main menus, not in context menus", since the context menu is already a shortcut. NN/g's contextual-menu article says the commands should be "also available from the application’s main menu", recommends visual signifiers such as ellipsis or down-arrow buttons (not gear or hamburger icons), keeps the list to "fewer than 10–12 items", and advises "Show keyboard shortcuts in contextual menus" to help users learn them. Material describes context menus as opened by a secondary click such as a right-click or two-finger tap.
**Sources:**
- Apple, "Human Interface Guidelines: Context menus" — https://developer.apple.com/design/human-interface-guidelines/context-menus
- Nielsen Norman Group, Anna Kaley, "Contextual Menus: Delivering Relevant Tools for Tasks", 2019 — https://www.nngroup.com/articles/contextual-menus/
- Material Design 3, "Menus: Guidelines" — https://m3.material.io/components/menus/guidelines
**Applies when:** long-press, right-click or overflow menus attached to list items, cards, text or other content, on any platform.

## EV-CTRL-023: Limit submenus to one level, and on small screens consider a bottom sheet instead
**Strength:** standard
**Claim:** Use submenus sparingly and never nest them more than one level deep; name the parent item so people can predict what it contains. If a submenu grows beyond about five items, consider a separate menu. On compact screens, Material suggests replacing a menu with a bottom sheet rather than relying on submenus.
**Evidence:** Apple's Menus page: "Use submenus sparingly", "it’s generally best to restrict them to a single level", and "if a submenu contains more than about five items, consider creating a new menu"; prefer a submenu to indenting items. Apple's Context menus page repeats the one-level limit and asks for "an intuitive title". NN/g warns that submenus in contextual menus disappear easily when the pointer slips and says none of a submenu's options should open another level. Material says submenus "are best used on large screens where there's space" and to "Consider adapting menus into bottom sheets on small screens." When to use a sheet is EV-OVERLAY-012.
**Sources:**
- Apple, "Human Interface Guidelines: Menus" — https://developer.apple.com/design/human-interface-guidelines/menus
- Apple, "Human Interface Guidelines: Context menus" — https://developer.apple.com/design/human-interface-guidelines/context-menus
- Nielsen Norman Group, Anna Kaley, "Contextual Menus: Delivering Relevant Tools for Tasks", 2019 — https://www.nngroup.com/articles/contextual-menus/
- Material Design 3, "Menus: Guidelines" — https://m3.material.io/components/menus/guidelines
**Applies when:** any hierarchical menu; the bottom-sheet alternative applies to compact (phone) layouts per Material.

## EV-CTRL-024: Use an action menu for commands and a choice menu for mutually exclusive options, and do not hide primary actions in either
**Strength:** standard
**Claim:** A button that opens a list of commands (Apple's pull-down button, Material's menu) is for actions related to that button; a button that shows the current value and opens a flat list of mutually exclusive options (Apple's pop-up button, Material's select menu) is for choices. Keep a view's primary actions visible rather than tucked into a menu or More button, and give a choice menu a label so people can predict its options before opening it.
**Evidence:** Apple's Pull-down buttons page: use one for "commands or items that are directly related to the button’s action", use a pop-up button instead for "mutually exclusive choices that aren’t commands", "Avoid putting all of a view’s actions in one pull-down button", list "a minimum of three items" to make opening it worthwhile, and note that a More button "can also hinder discoverability." Apple's Pop-up buttons page: present "a flat list of mutually exclusive options or states", and give people a way "to predict a pop-up button’s options without opening it", such as an introductory label. Material: "Use a menu to show a temporary set of actions. To show actions on screen at all times, use a toolbar instead", with single-select and multi-select menu variants. NN/g's dropdown guidelines distinguish command and navigation menus from form-filling dropdown boxes and say to keep the label in view while the list is open.
**Sources:**
- Apple, "Human Interface Guidelines: Pull-down buttons" — https://developer.apple.com/design/human-interface-guidelines/pull-down-buttons
- Apple, "Human Interface Guidelines: Pop-up buttons" — https://developer.apple.com/design/human-interface-guidelines/pop-up-buttons
- Material Design 3, "Menus: Guidelines" — https://m3.material.io/components/menus/guidelines
- Nielsen Norman Group, Angie Li, "Dropdowns: Design Guidelines", 2017 — https://www.nngroup.com/articles/drop-down-menus/
**Applies when:** toolbars, sort and filter buttons, overflow buttons and select fields, on Apple platforms and on Android and web per Material.

## EV-CTRL-025: Mark destructive menu items, place them last and ask for confirmation
**Strength:** standard
**Claim:** Identify destructive menu items such as Delete or Remove with the platform's destructive styling, list them at the end of the menu, and when one is chosen, confirm it in a separate prompt that requires a deliberate choice. Pair the red text with a clear verb label, as for destructive buttons (EV-CTRL-004).
**Evidence:** Apple's Pull-down buttons page: "Let people know when a pull-down button’s menu item is destructive, and ask them to confirm their intent"; menus show such items in red, and the system shows an action sheet (iOS) or popover (iPadOS) to confirm, which "appears in a different location from the menu and requires deliberate dismissal". Apple's Context menus page says to "list them at the end of the menu and identify them as destructive", where the system can show them in red. The Material menu pages read for this claim give no specific rule for destructive items. When a confirmation is warranted at all, and avoiding a default button in it, are EV-OVERLAY-003 and EV-OVERLAY-008.
**Sources:**
- Apple, "Human Interface Guidelines: Pull-down buttons" — https://developer.apple.com/design/human-interface-guidelines/pull-down-buttons
- Apple, "Human Interface Guidelines: Context menus" — https://developer.apple.com/design/human-interface-guidelines/context-menus
**Applies when:** iOS, iPadOS and visionOS menus and context menus that include destructive commands; the same pattern is a reasonable reading for other platforms but the cited guidance is Apple's.

## EV-CTRL-026: In Material, a split button's menu half should say it offers more options and report whether it is open
**Strength:** standard
**Claim:** Use a split button to pair one main action with a menu of related alternatives. Keep the leading label to one or two words, keep the standard expand/collapse icon on the trailing button, give that trailing button an accessible name such as "More watch options" plus an expanded or collapsed state, give each half its own 48x48dp target, and open the menu aligned with the trailing button.
**Evidence:** Material's split-button guidelines: the leading button "should be brief, just one or two words"; the trailing button "should always have the expand and collapse icon"; and the menu should align with the trailing button and sit "4dp from the split button." Its accessibility page says "Each button in the split button needs a minimum target area of 48x48dp", the trailing button "should have an extra state or similar label indicating that the menu is expanded or collapsed", and, if the main button says "Watch later", the secondary should be "something like "More watch options."" Apple's nearest equivalent is the pull-down button, for example an Add button whose menu specifies what to add (EV-CTRL-024).
**Sources:**
- Material Design 3, "Split button: Guidelines" — https://m3.material.io/components/split-button/guidelines
- Material Design 3, "Split button: Accessibility" — https://m3.material.io/components/split-button/accessibility
- Apple, "Human Interface Guidelines: Pull-down buttons" — https://developer.apple.com/design/human-interface-guidelines/pull-down-buttons
**Applies when:** Android and web interfaces that follow Material and offer a primary action with alternatives.

## EV-CTRL-027: Opening a menu moves focus to its first item; arrows, letters and Escape work inside it
**Strength:** standard
**Claim:** When a menu opens, put focus on the first item; let arrow keys move between items, a typed letter jump to the next item starting with it, Enter or Space choose, and Escape or a tap outside close the menu. Keep the opening button visually unchanged apart from a pressed state, and do not put buttons, switches or other second actions inside a menu item.
**Evidence:** Material's menu accessibility page: "When a menu opens, focus should be placed on the first menu item"; people expect to exit by "Selecting an option", "Tapping Escape or outside of the menu" or the system back button; its key table maps Up and Down arrows to moving focus, "Letters" to "Focus moves to the next menu item starting with letter" and Escape to closing. It warns not to add "buttons, switches, or other direct actions into the menu item" because that "can break keyboard navigation and screen reader functionality". Material's guidelines say the opening button should "remain the same visually, with the addition of a pressed state." NN/g's dropdown guidelines also call for keyboard support, including typing a letter to reach matching options.
**Sources:**
- Material Design 3, "Menus: Accessibility" — https://m3.material.io/components/menus/accessibility
- Material Design 3, "Menus: Guidelines" — https://m3.material.io/components/menus/guidelines
- Nielsen Norman Group, Angie Li, "Dropdowns: Design Guidelines", 2017 — https://www.nngroup.com/articles/drop-down-menus/
**Applies when:** custom menus and dropdowns on Android and web, per Material.
