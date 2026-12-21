# Motion evidence: animation, transitions and moving content

This file covers interface motion: when to animate at all, duration and easing, how frequency and interruption affect motion, spatial consistency, choosing transition patterns, honouring reduced-motion settings, auto-playing and auto-updating content, flashing, and competing animations. Sources are the Apple Human Interface Guidelines, Material Design 3, WCAG 2.2 Understanding documents, the CSS Media Queries Level 5 draft, web.dev and Nielsen Norman Group. Most claims are `standard` because Apple, Material or WCAG state them as guidance or requirements; the one claim resting only on NN/g practitioner advice is `convention`. Where NN/g and Material give different durations, the claim states both. Note that Material 3 is moving its components from easing-and-duration curves to a spring-based "motion physics system"; its transition guidance still uses the older curves.

## EV-MOTION-001: Animate only when the motion tells people something
**Strength:** standard
**Claim:** Use motion to give feedback, show a change of state, explain where something came from or went, or hint how an element can be used. Do not add motion for decoration or delight alone, and do not make motion the only way important information is conveyed.
**Evidence:** Apple says to add motion purposefully: "Don't add motion for the sake of adding motion", warning that gratuitous animation can distract people and make them physically uncomfortable; it also says to make motion optional and "avoid using it as the only way to communicate important information". Material says transitions help users understand how an app works and should be the top priority for motion. NN/g's article on animation purpose lists the useful roles as feedback, state change, spatial metaphors for navigation and signifiers, and says time-filling animations often frustrate participants in usability testing.
**Sources:**
- Apple, "Human Interface Guidelines: Motion" — https://developer.apple.com/design/human-interface-guidelines/motion
- Material Design 3, "Transitions – Transition patterns" — https://m3.material.io/styles/motion/transitions/transition-patterns
- Page Laubheimer, "The Role of Animation and Motion in UX", Nielsen Norman Group, 2020 — https://www.nngroup.com/articles/animation-purpose-ux/
**Applies when:** deciding whether to add any animation or transition, on web and native apps.

## EV-MOTION-002: Keep UI animations short; NN/g and Material differ on how long is too long
**Strength:** standard
**Claim:** Keep most interface animations between about 100ms and 500ms. Use about 100ms for small feedback such as toggles, a few hundred milliseconds for larger changes such as a panel appearing, and scale duration with the distance or area covered. NN/g treats 500ms as already too slow for most cases; Material's suggested pairs go up to 500ms for emphasised transitions that begin and end on screen.
**Evidence:** NN/g says "the duration of most animations should be in the range of 100–500 ms", simple feedback such as a checkbox should be "roughly 100 ms (0.10 seconds)", modal-sized changes suit "200–300 ms", and "At 500ms, animations start to feel like a real drag for users", with 100–400 ms appropriate in most cases. Material's suggested easing and duration pairs range from 200ms to 500ms (for example emphasised easing at 500ms, standard at 300ms, exits at 200ms), and say transitions covering small areas should be short and those crossing large areas long, giving a consistent sense of speed. Material also says transitions "shouldn't be jarringly fast or so slow that people feel as though they're waiting". Apple asks for brevity and precision in feedback animations.
**Sources:**
- Page Laubheimer, "Executing UX Animations: Duration and Motion Characteristics", Nielsen Norman Group, 2020 — https://www.nngroup.com/articles/animation-duration/
- Material Design 3, "Easing and duration – Applying easing and duration" — https://m3.material.io/styles/motion/easing-and-duration/applying-easing-duration
- Apple, "Human Interface Guidelines: Motion" — https://developer.apple.com/design/human-interface-guidelines/motion
**Applies when:** setting durations for transitions, micro-interactions and component animations, on web and native apps.
**Exception:** Material's newer spring-based system defines motion by stiffness and damping rather than fixed durations, with fast, default and slow speeds for small, partial-screen and full-screen motion.

## EV-MOTION-003: Ease motion rather than moving linearly; decelerate on entry, accelerate on exit, and make exits quicker than entrances
**Strength:** standard
**Claim:** Do not animate position or size at a constant speed. Elements entering should start fast and settle (decelerate); elements leaving for good should speed away (accelerate). Give exits a shorter duration than entrances.
**Evidence:** NN/g says "Completely linear motion looks weird and unnatural to users", recommends ease-out for most animations because it feels responsive and lets the eye settle on where the element stops, uses ease-in for elements leaving, and says entering objects usually need slightly longer than exiting ones, for example "a popup window may take 300ms to appear, but only 200 or 250ms to disappear". Material says transitions without easing look stiff and mechanical, assigns decelerate easing to elements entering the screen and accelerate easing to elements exiting permanently, and says exits use shorter durations because "Exit transitions are faster because they require less attention than a person's next task." Material adds that standard easing is the fallback on platforms that do not support its emphasised curves, such as iOS and the web.
**Sources:**
- Page Laubheimer, "Executing UX Animations: Duration and Motion Characteristics", Nielsen Norman Group, 2020 — https://www.nngroup.com/articles/animation-duration/
- Material Design 3, "Easing and duration – Applying easing and duration" — https://m3.material.io/styles/motion/easing-and-duration/applying-easing-duration
**Applies when:** any animated change of position, size or presence: sheets, dialogs, menus, toasts and page transitions.
**Exception:** Material notes an element that exits only temporarily (such as a drawer) uses emphasised easing and rests just off screen, signalling that it can be brought back.

## EV-MOTION-004: The more often people see an animation, the subtler and shorter it should be
**Strength:** standard
**Claim:** Avoid custom animation on interactions people repeat constantly, and keep frequent transitions plain. Save expressive, dramatic motion for rare or "hero" moments.
**Evidence:** Apple says: "In apps, generally avoid adding motion to UI interactions that occur frequently", so people do not spend extra time on unnecessary motion each time. NN/g says the more frequent the animation, the more subtle and shorter it should be. Material says transitions "are not receptive to highly stylized motion" because they are frequent and cover large areas; it reserves the expressive container transform for hero moments, warns that it may feel excessive when used frequently, and says full-width lateral sliding is excessive for high-frequency hierarchical navigation, recommending platform-default forward and backward transitions instead.
**Sources:**
- Apple, "Human Interface Guidelines: Motion" — https://developer.apple.com/design/human-interface-guidelines/motion
- Page Laubheimer, "Executing UX Animations: Duration and Motion Characteristics", Nielsen Norman Group, 2020 — https://www.nngroup.com/articles/animation-duration/
- Material Design 3, "Transitions – Applying transitions" — https://m3.material.io/styles/motion/transitions/applying-transitions
**Applies when:** navigation transitions, list interactions, buttons, toggles and other high-frequency interactions.

## EV-MOTION-005: Never make people wait for an animation; let input interrupt it
**Strength:** standard
**Claim:** Animations must not block interaction. People should be able to act, or reverse direction, while an animation is still running, and the motion should respond smoothly rather than finishing first.
**Evidence:** Apple says: "Let people cancel motion. As much as possible, don't make people wait for an animation to complete before they can do anything, especially if they have to experience the animation more than once." Material's spring-based motion system is described as handling interruption: springs "handle gestures, interruptions, and retargeting animations seamlessly". Nielsen's response-time article adds that animations should be timed by a real-time clock so that faster hardware does not make the interface move too fast to follow.
**Sources:**
- Apple, "Human Interface Guidelines: Motion" — https://developer.apple.com/design/human-interface-guidelines/motion
- Material Design 3, "Motion – Overview: How it works" — https://m3.material.io/styles/motion/overview/how-it-works
- Jakob Nielsen, "Response Times: The 3 Important Limits", Nielsen Norman Group, 1993 (2014 update) — https://www.nngroup.com/articles/response-times-3-important-limits/
**Applies when:** any animated transition, especially menus, sheets, page transitions and gesture-driven motion.

## EV-MOTION-006: Make motion follow the gesture and keep a consistent sense of where things live
**Strength:** standard
**Claim:** Motion should match the gesture or control that caused it, and an element should leave the way it arrived. Enter elements from the edge they belong to, and move grouped content along one main axis so the layout feels like a stable physical space.
**Evidence:** Apple asks for realistic feedback motion that follows people's gestures and expectations: if a view is revealed by sliding it down from the top, people "don't expect to dismiss the view by sliding it to the side". Material says transitions should build a coherent spatial model: components enter from the side related to their position (menus at the top expand downwards, snackbars at the bottom expand upwards, a navigation drawer from the left, sheets from the bottom), and transitions should have a unified direction, with elements grouped along a primary axis rather than moving independently. NN/g describes motion direction as a signifier: a card that rises from the bottom suggests it can be pulled down to close.
**Sources:**
- Apple, "Human Interface Guidelines: Motion" — https://developer.apple.com/design/human-interface-guidelines/motion
- Material Design 3, "Transitions – Transition patterns" — https://m3.material.io/styles/motion/transitions/transition-patterns
- Material Design 3, "Transitions – Applying transitions" — https://m3.material.io/styles/motion/transitions/applying-transitions
- Page Laubheimer, "The Role of Animation and Motion in UX", Nielsen Norman Group, 2020 — https://www.nngroup.com/articles/animation-purpose-ux/
**Applies when:** sheets, drawers, menus, swipeable cards, carousels and navigation transitions.

## EV-MOTION-007: Choose the transition by the relationship between screens, and keep it clean
**Strength:** standard
**Claim:** Pick the transition that matches the navigation: expand an element into its detail view for hero moments, use the platform's default forward and backward transition for hierarchy, slide laterally only between peers, and quickly fade between unrelated top-level destinations. Avoid jump cuts by default, fade old content fully out before fading new content in, and do not use sliding sheet-style transitions to move through a hierarchy.
**Evidence:** Material defines six transition patterns: container transform for hero moments and shallow hierarchies, forward and backward (platform defaults, since Android and iOS differ) for consecutive levels of hierarchy, lateral for peer content such as tabs, a quick fade for top-level destinations because they are not necessarily related, enter and exit for components such as dialogs and sheets, and skeleton loaders. It says jump cuts "should generally be avoided as a default setting since they can be disorienting", though they may be preferred where pure efficiency is the priority. It also says: "Fully fade out content before fading new content in", to avoid messy cross-faded frames, and warns against lateral or enter-and-exit patterns for hierarchical navigation.
**Sources:**
- Material Design 3, "Transitions – Transition patterns" — https://m3.material.io/styles/motion/transitions/transition-patterns
- Material Design 3, "Transitions – Applying transitions" — https://m3.material.io/styles/motion/transitions/applying-transitions
**Applies when:** screen-to-screen and component transitions on Android and the web per Material; Material notes that iOS has its own platform defaults for forward and backward navigation and for enter and exit.

## EV-MOTION-008: Honour the reduced-motion setting by replacing movement with fades, not just shortening it
**Strength:** standard
**Claim:** When the operating system or browser reports a reduced-motion preference, remove or replace non-essential movement: swap slides, zooms and scaling for subtle fades, drop parallax, shape morphing, bounce and blur effects, and reduce automatic and repeating animation. Information carried by motion must still get through. Apple and Material agree.
**Evidence:** Apple's accessibility guidance says that with Reduce Motion on, apps should reduce automatic and repetitive animations, including zooming, scaling and peripheral motion, and lists practices such as "Tightening animation springs to reduce bounce effects", "Replacing transitions in x-, y-, and z-axes with fades to avoid motion" and "Avoiding animating into and out of blurs". Material says that with a reduced animation setting on, transitions should "Use subtle fades instead of intense sliding or scaling animations" and "Disable decorative effects like parallax or shape morphing". WCAG 2.2 SC 2.3.3 Animation from Interactions (Level AAA) requires that interaction-triggered motion can be disabled unless essential, naming parallax and vestibular reactions such as dizziness and nausea, and gives honouring prefers-reduced-motion as an example. Media Queries Level 5 defines the `prefers-reduced-motion: reduce` value as a request for an interface that removes or replaces motion that triggers discomfort for people with vestibular motion sensitivity or distraction for people with attention deficits. web.dev shows how to query the setting from CSS and JavaScript and says JavaScript animations must listen for changes to it.
**Sources:**
- Apple, "Human Interface Guidelines: Accessibility" — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Material Design 3, "Transitions – Applying transitions" — https://m3.material.io/styles/motion/transitions/applying-transitions
- W3C, "Understanding SC 2.3.3: Animation from Interactions", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- W3C, "Media Queries Level 5", Working Draft, 19 February 2026, §12.1 — https://www.w3.org/TR/mediaqueries-5/#prefers-reduced-motion
- Thomas Steiner, "prefers-reduced-motion: Sometimes less movement is more", web.dev, 2019 — https://web.dev/articles/prefers-reduced-motion
**Applies when:** every animated transition, scroll effect, skeleton shimmer and decorative animation on web and native apps. SC 2.3.3 is Level AAA; Apple and Material state it as platform guidance.
**Exception:** WCAG allows animation that is essential to the functionality or information, and treats the movement of content during the user's own scrolling as essential.

## EV-MOTION-009: Give moving, auto-playing and auto-updating content a way to pause, stop or hide it
**Strength:** standard
**Claim:** Anything that starts moving, blinking, scrolling or auto-updating on its own and sits alongside other content (carousels, tickers, background video, animated banners, live feeds) needs a control to pause, stop or hide it, or, for updates, to change how often it updates. For moving content this applies when it lasts more than five seconds; for auto-updating content it applies at any length. Do not autoplay audio or video without controls.
**Evidence:** WCAG 2.2 SC 2.2.2 Pause, Stop, Hide (Level A) requires a pause, stop or hide mechanism for moving, blinking or scrolling information that starts automatically, lasts more than five seconds and is presented in parallel with other content, and for auto-updating information that starts automatically, with no five-second allowance. The Understanding document says stopping an animation only while it has focus does not count, and suggests one control that pauses all such elements together. Apple says: "Avoid autoplaying audio and video content without also providing controls to start and stop it."
**Sources:**
- W3C, "Understanding SC 2.2.2: Pause, Stop, Hide", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html
- Apple, "Human Interface Guidelines: Accessibility" — https://developer.apple.com/design/human-interface-guidelines/accessibility
**Applies when:** web content claiming WCAG conformance at any level, and Apple-platform apps that play media or animate content automatically.
**Exception:** WCAG exempts motion that is essential to the activity, and notes that a loading animation can count as essential if interaction cannot happen during that phase and not showing progress could make people think the content is frozen or broken.

## EV-MOTION-010: Nothing may flash more than three times a second
**Strength:** standard
**Claim:** Do not use content that flashes more than three times in any one-second period unless the flashing stays below the general and red flash thresholds. Treat rapid blinking and hard colour cuts in animations and video as a seizure risk, and respect platform settings that dim flashing lights.
**Evidence:** WCAG 2.2 SC 2.3.1 Three Flashes or Below Threshold (Level A) states that pages must not contain anything that "flashes more than three times in any one second period", or the flash must be below the general and red flash thresholds. The Understanding document says flashing cannot be allowed even briefly, because a seizure could occur faster than a user could turn it off; it measures the threshold area as 341 x 256 CSS pixels and says looping clips such as GIFs should be analysed while looping. Apple warns that fast-moving and blinking animations used in excess can cause dizziness and in some cases epileptic episodes, and asks apps with video playback to respond to the Dim Flashing Lights setting. NN/g notes that hard cuts between colours or flashing can trigger seizures.
**Sources:**
- W3C, "Understanding SC 2.3.1: Three Flashes or Below Threshold", WCAG 2.2 — https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html
- Apple, "Human Interface Guidelines: Accessibility" — https://developer.apple.com/design/human-interface-guidelines/accessibility
- Page Laubheimer, "Executing UX Animations: Duration and Motion Characteristics", Nielsen Norman Group, 2020 — https://www.nngroup.com/articles/animation-duration/
**Applies when:** animations, video, GIFs, attention effects and any rapidly changing content, on web and native apps.

## EV-MOTION-011: Do not run competing animations or use motion to hijack attention
**Strength:** convention
**Claim:** Limit how many things move at once, because simultaneous animations dilute each other and distract. Do not use motion, such as flashing countdowns or pulsing urgency cues, to pull attention away from the task or to pressure people.
**Evidence:** NN/g says people's visual systems are highly sensitive to motion, so irrelevant movement is hard to ignore and degrades the experience. In its example of a flight-search page with several concurrent loading animations, it says "the number of simultaneous animations is overwhelming", so each animation loses its power to draw attention. It describes "using animation to hijack the users' attention or create a fear of loss" as a dark pattern, citing a flashing sale-countdown clock. This is practitioner guidance; the article cites perception research but reports no study of its own.
**Sources:**
- Page Laubheimer, "The Role of Animation and Motion in UX", Nielsen Norman Group, 2020 — https://www.nngroup.com/articles/animation-purpose-ux/
**Applies when:** loading screens, dashboards, promotional banners and any view where several elements could animate at the same time.
