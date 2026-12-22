# Data display evidence: tables and charts

This file covers data tables and charts: table semantics and captions, numeric alignment, keeping one's place in large tables, tables on small screens, sorting and column control, choosing a chart, describing it, encoding data without relying on colour, axes, and accessible chart interaction. Sources are WCAG 2.2 Understanding documents, the W3C WAI tables and images tutorials, the Apple Human Interface Guidelines, and Nielsen Norman Group articles. Claims resting on WCAG or Apple are `standard`. EV-DATA-018 and EV-DATA-020 are `convention` because the W3C WAI tutorials are non-normative guidance and the NN/g articles report no study data.

## EV-DATA-017: Mark up data tables with header cells and a caption; never use tables for layout
**Strength:** standard
**Claim:** Build data tables with real table markup: header cells as `<th>`, data cells as `<td>`, `scope` or `id`/`headers` where the header direction is unclear, and a `<caption>` that names the table. Do not use table markup for layout.
**Evidence:** WCAG 2.2 SC 1.3.1 Info and Relationships (Level A) requires structure and relationships conveyed through presentation to be programmatically determined or available in text; its Understanding document gives a bus schedule whose stop and bus cells are marked as headers so assistive technology can tell which bus and stop each time belongs to. The W3C WAI tables tutorial says header cells must be marked up with `<th>` and data cells with `<td>`, that complex tables may need `scope`, `id` and `headers`, that "Relying on visual cues alone is not sufficient to create an accessible table", and that screen readers read the associated header cells as people move cell by cell. Its caption page says "A caption functions like a heading for a table" and "A summary is usually only needed for complex tables." The tutorial says tables are not meant for layout.
**Sources:**
- W3C, "Understanding SC 1.3.1: Info and Relationships", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html
- W3C WAI, "Tables Tutorial" — https://www.w3.org/WAI/tutorials/tables/
- W3C WAI, "Caption & Summary", Tables Tutorial — https://www.w3.org/WAI/tutorials/tables/caption-summary/
**Applies when:** any grid of data on a web page, such as schedules, statistics, comparisons and admin tables, including grids built from CSS or divs that look like tables.

## EV-DATA-018: Right-align numbers and left-align text, and align each header with its column
**Strength:** convention
**Claim:** In left-to-right languages, left-align text columns and right-align numeric columns, and give each column header the same alignment as its data. Put each value in its own cell rather than packing several values into one.
**Evidence:** The W3C WAI tables tips say to "Align text to the left and numeric data to the right (in left-to-right languages)", so that people using larger text or smaller screens can find it, and that it helps to give column headers the same alignment as the data below. The same page says each separate piece of data should have its own cell, and warns against using line breaks to fake rows because the pseudo-rows fall out of alignment when text is resized. The tutorial is W3C guidance, not a normative requirement.
**Sources:**
- W3C WAI, "Tips and Tricks", Tables Tutorial — https://www.w3.org/WAI/tutorials/tables/tips/
**Applies when:** tables with numeric columns, such as counts, prices, ratings, durations and statistics, on the web; mirror the alignment for right-to-left languages.

## EV-DATA-019: Help people keep their place in large tables
**Strength:** standard
**Claim:** In wide or long tables, help people track a row across columns with alternating row colours or a highlight on hover and keyboard focus, and keep the header row, and in wide tables the first column, in view as people scroll. Make the first column a human-readable identifier and put the most important columns first.
**Evidence:** Apple's Lists and tables page says, for macOS, to consider alternating row colours in a multicolumn table because they help people track row values across columns, especially in a wide table; its Outline views page says the same for multi-column outline views. The W3C WAI tables tips say styling even and odd rows differently can help people who have reading difficulties or who enlarge text, and suggest highlighting the cell, row or column on mouseover and keyboard focus. NN/g's data-tables article recommends freezing header rows and header columns when the table is larger than the screen, using borders, zebra striping or hover highlighting to keep place, making the default first column a human-readable record identifier rather than a "mystery meat" generated ID, and ordering columns by importance with related columns adjacent.
**Sources:**
- Apple, "Lists and tables", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/lists-and-tables
- Apple, "Outline views", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/outline-views
- W3C WAI, "Tips and Tricks", Tables Tutorial — https://www.w3.org/WAI/tutorials/tables/tips/
- Page Laubheimer, "Data Tables: Four Major User Tasks", Nielsen Norman Group, 2022 — https://www.nngroup.com/articles/data-tables/
**Applies when:** multicolumn tables larger than a screen, on macOS (Apple), the web (W3C) and workplace data tables (NN/g).

## EV-DATA-020: On small screens, never clip a table; show that it scrolls and let people choose what to see
**Strength:** convention
**Claim:** When a table does not fit a small screen, do not cut it off. Let it scroll horizontally with a visible cue that more columns exist, such as a partly cut-off column or arrows, lock the header row and first column, keep the table's structure in every responsive format, and consider letting people choose which columns or groups to show.
**Evidence:** The W3C WAI tables tips say responsive tables often change format on small screens, zoomed views or with enlarged text, and the structural relationship must be available in all formats; they say a table must not be cut off, for example by `overflow: hidden`, and the tutorials wrap tables in an element that scrolls horizontally. NN/g's mobile tables article says sticky column headers help people know what they are looking at, that horizontal scrolling must be apparent, with arrows or cut-off elements working better than dots, that the leftmost column of row headers should be locked when people scroll horizontally, and that letting people pick the rows or columns shown, or grouping attributes in accordions, keeps the view manageable. It notes that for wordy comparison tables only 2 columns may fit legibly on a narrow screen, and that asking people to rotate the phone is a last resort.
**Sources:**
- W3C WAI, "Tips and Tricks", Tables Tutorial — https://www.w3.org/WAI/tutorials/tables/tips/
- Amy Schade, "Mobile Tables: Comparisons and Other Data Tables", Nielsen Norman Group, 2017 — https://www.nngroup.com/articles/mobile-tables/
**Applies when:** data and comparison tables shown in phone-width viewports or at high zoom, on the web and in apps.

## EV-DATA-021: Let people sort by a column heading, resize columns, and see when the data is filtered or columns are hidden
**Strength:** standard
**Claim:** Where sorting helps, let people sort a table by clicking a column heading, reversing the order on a second click, and let them resize columns to reveal clipped data. Write column headings as short nouns. If people can filter the table or hide and reorder columns, make those controls easy to find and show clearly that a filter is active or columns are hidden.
**Evidence:** Apple's Lists and tables page says, for macOS, to let people click a column heading to sort when it provides value and to re-sort in the opposite direction when they click a column that is already sorted, to let people resize columns, and to use descriptive column headings as nouns or short noun phrases with title-style capitalisation and no ending punctuation. Its Outline views page repeats the sort, resize and heading guidance. NN/g's data-tables article says filters need to be discoverable and quick, people should be able to tell easily that they are looking at filtered data, and hiding and reordering columns should be easy, accessible without drag and drop, and shown with a clear state indicator.
**Sources:**
- Apple, "Lists and tables", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/lists-and-tables
- Apple, "Outline views", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/outline-views
- Page Laubheimer, "Data Tables: Four Major User Tasks", Nielsen Norman Group, 2022 — https://www.nngroup.com/articles/data-tables/
**Applies when:** multicolumn tables people work with, on macOS (Apple) and in web data tables (NN/g). Apple's heading capitalisation rule is a macOS convention; follow the product's own capitalisation style elsewhere.

## EV-DATA-022: Use a chart only when it shows something worth seeing; keep it simple, familiar and consistent
**Strength:** standard
**Claim:** Use a chart to highlight something about the data, such as a trend, a current state or a comparison; if people only need the values, offer a list or table they can scroll, search and sort. Prefer common chart types such as bar and line, keep each chart to the data that supports its message, and use the same type and style for charts that serve the same purpose or show the same data.
**Evidence:** Apple's Charting data page says not every collection of data needs a chart, and if you simply need to provide data, consider a list or table people can scroll, search and sort. It says to keep a chart simple and reveal more detail gradually, to prefer common chart types such as bar and line charts because people already know how to read them, to help people learn any novel chart, and to keep charts with a similar purpose consistent, keeping one chart type and consistent colours and annotations when several charts show the same dataset. Apple's Charts page says bar marks suit comparing categories or parts of a whole, line marks show change over time, and point marks show how two properties relate.
**Sources:**
- Apple, "Charting data", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/charting-data
- Apple, "Charts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/charts
**Applies when:** deciding whether and how to visualise data, such as stats pages, dashboards and year-in-review summaries, in Apple platform apps; the advice is platform guidance and not specific to Apple technology.

## EV-DATA-023: Title every chart, state its main message in text, and give it a text alternative
**Strength:** standard
**Claim:** Give each chart a descriptive title and a short text summary of its main takeaway, so people can grasp the point without reading the marks. On the web, give a chart a short text alternative that identifies it and a long description, in the page or linked, that sets out the values and trends it shows.
**Evidence:** Apple's Charts page says to write descriptions that help people understand what a chart does before they view it, which matters especially for VoiceOver users and people with some cognitive disabilities, and to summarise the chart's main message, citing the Weather app's title and subtitle for the next hour's rain. Apple's Charting data page says a descriptive headline or summary helps but does not replace accessibility labels. The W3C WAI images tutorial treats graphs and charts as complex images, for which "a two-part text alternative is required": a short description identifying the image and a long description of its essential information, made available to everyone where possible, and says it is good practice to summarise the chart in the accompanying text. This applies the general alt text rule in EV-A11Y-014 to charts.
**Sources:**
- Apple, "Charts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/charts
- Apple, "Charting data", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/charting-data
- W3C WAI, "Complex Images", Images Tutorial — https://www.w3.org/WAI/tutorials/images/complex/
**Applies when:** any chart or graph, in Apple platform apps (Apple) and on the web (W3C).

## EV-DATA-024: Encode chart series with shape, pattern or direct labels as well as colour, and name legend meanings in text
**Strength:** standard
**Claim:** Do not distinguish chart series or categories by colour alone: add different marker shapes, patterns or direct labels, and put separators between adjacent coloured segments such as stacked bars. Legends and instructions must name what each key means in text, not only refer to a colour or a shape.
**Evidence:** Apple's Charts page says to avoid relying solely on colour to differentiate data or communicate essential information in a chart, to supplement colour with different shapes or patterns, citing the Health app's two point-mark shapes for the two blood pressure components, and to add visual separation between contiguous areas of colour such as stacked bar segments. WCAG 2.2 SC 1.3.3 Sensory Characteristics (Level A) requires that "Instructions provided for understanding and operating content do not rely solely on sensory characteristics of components such as shape, color, size, visual location, orientation, or sound"; its Understanding document fails a schedule table whose key reads that events marked with a blue diamond are on field A and those with a green circle on field B. This is the chart-specific form of EV-A11Y-004; EV-COLOR-005 covers making series colours differ in lightness, and EV-A11Y-003 the 3:1 contrast for chart parts.
**Sources:**
- Apple, "Charts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/charts
- W3C, "Understanding SC 1.3.3: Sensory Characteristics", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/sensory-characteristics.html
**Applies when:** charts, graphs, status maps and tables with coloured or shaped keys, on the web (WCAG) and Apple platforms (Apple).

## EV-DATA-025: Set axis ranges and ticks so values are read correctly
**Strength:** standard
**Claim:** Start the value axis of a bar chart at zero so bar heights can be compared; use a fixed range when the minimum and maximum are meaningful and a dynamic one when values vary widely. Label ticks with familiar steps, and show enough grid lines to estimate values without drowning the data.
**Evidence:** Apple's Charts page says bar charts work well with zero as the lower bound of the Y axis so people can compare bar heights, while a zero lower bound can hide meaningful differences in a chart such as heart rate where the values sit far from zero. It says to use a fixed range when specific minimum and maximum values are meaningful, as with battery charge from 0% to 100%, and a dynamic range when values vary widely. It recommends familiar tick sequences, contrasting "0, 5, 10" with "1, 6, 11", which follows the same rule but makes people work out the interval, and says too many grid lines overwhelm while too few make values hard to estimate. Its best practices say the data should be the most prominent element, with axes and descriptions in support.
**Sources:**
- Apple, "Charts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/charts
**Applies when:** bar, line and point charts with numeric axes, in Apple platform apps; the reasoning is general to chart reading.
**Exception:** Apple notes that a zero baseline can obscure meaningful differences in data that sits far from zero, such as heart rate, and says to choose the lower bound by mark type and chart use.

## EV-DATA-026: Never hide critical values behind chart interaction; make interactive charts easy to target and navigate
**Strength:** standard
**Claim:** Let people interact with a chart to explore details, but show the critical information without interaction. When marks are too small to target, make the whole plot area the target so people can scrub across it; give keyboard and switch users a logical path, such as along the X axis or through subsets; and give each important mark an accessibility label that states the actual value with its context.
**Evidence:** Apple's Charts page says to let people interact with data when it makes sense but not to require interaction to reveal critical information, to consider expanding the hit target to the entire plot area when marks are too small to target, and to give keyboard, Full Keyboard Access and Switch Control users a logical, predictable path or let them move among subsets of values. It says to highlight changes to marks or axes in ways beyond animation so VoiceOver users and people who turn off animations notice them. On labels it says to include context such as the date with each value, to use actual values instead of subjective words such as rapidly or gradually, to write unambiguous formats ("June 6" rather than "6/6", "60 minutes" rather than "60m"), and to describe what a series represents rather than its colour.
**Sources:**
- Apple, "Charts", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/charts
**Applies when:** interactive or data-dense charts in Apple platform apps. Apple's accessibility-label advice can also inform text alternatives for charts on the web (see EV-DATA-023), though Apple does not address the web.
