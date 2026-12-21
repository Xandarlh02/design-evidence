# Iconography evidence: images

This file covers photos and other raster or vector images in an interface: resolution and format, text placed over images, which images people actually look at, showing images large enough to recognise, keeping essential content clear of cropping, and making tappable images real controls. Sources are the Apple Human Interface Guidelines (Images, Image views, App icons, Color), Material Design 3 carousel and card guidance, WCAG 2.2 and Nielsen Norman Group. Most claims are `standard` because they rest on platform guidelines or WCAG; EV-ICON-013 is `research-backed` because the cited NN/g article reports eyetracking measurements. Alt text is covered by EV-A11Y-014, web image optimisation by EV-SEO-008, and images in dark mode by EV-COLOR-016.

## EV-ICON-011: Supply images at every scale factor, in the format that suits them
**Strength:** standard
**Claim:** Provide bitmap images at each pixel density the target devices use, use vector files for flat artwork and icons, use JPEG or HEIC for photos and PNG for other raster work, embed a colour profile, and check the results on real devices.
**Evidence:** Apple's Images page asks for high-resolution assets for every bitmap image and lists scale factors by platform: @2x and @3x for iOS, @2x for iPadOS and watchOS, @1x and @2x for macOS and tvOS. Its format table recommends de-interlaced PNG for bitmap work, JPEG or HEIC for photos, and PDF or SVG for flat icons and other flat artwork that needs high-resolution scaling. It says "Include a color profile with each image" and "Always test images on a range of actual devices", because images can look pixelated, stretched or compressed. The Color page recommends sRGB for accurate colour on most displays and, for wide colour, Display P3 at 16 bits per pixel (per channel) exported as PNG. For responsive images on the web, see EV-SEO-008.
**Sources:**
- Apple, "Images", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/images
- Apple, "Color", Human Interface Guidelines, Color management — https://developer.apple.com/design/human-interface-guidelines/color
**Applies when:** preparing image assets for iOS, iPadOS, macOS, tvOS and watchOS apps.

## EV-ICON-012: Check text over an image against the worst part of the image
**Strength:** standard
**Claim:** When text sits on a photo or illustration, measure contrast against the area of the image most like the text colour, across every image the slot may show, and add an overlay, blur, scrim gradient, shadow or solid backing until the worst case passes. Keep such text short when the background is busy.
**Evidence:** WCAG failure F83 applies when text over a background image lacks contrast; it requires sufficient contrast "between the text and those parts of the image that are most like the text and behind the text", with a quick check against the darkest (for dark text) or lightest (for light text) area. NN/g's "Ensure High Contrast for Text Over Images" recommends darkening overlays, blurs and a darkening gradient at the bottom of the photo, shows a redesign that raised a box's opacity to 50% instead of 30% to pass, and says to design for "the worst-case background image and text placement". Apple's Image views page says to ensure overlaid text contrasts well, for example with a text shadow or background layer. Material 3's carousel guidance says to avoid more than two lines of text on carousel items at compact breakpoints unless the background is simple, like a single colour, and its card guidance says placing text or icons on images is not recommended and, if necessary, to ensure sufficient contrast by adding a translucent scrim or bounding shape beneath them. The thresholds are in EV-A11Y-001 and EV-A11Y-002.
**Sources:**
- W3C, "F83: Failure of Success Criteria 1.4.3 and 1.4.6 due to using background images that do not provide sufficient contrast with foreground text (or images of text)" — https://www.w3.org/WAI/WCAG22/Techniques/failures/F83
- Nielsen Norman Group, Aurora Harley, "Ensure High Contrast for Text Over Images", 2015 — https://www.nngroup.com/articles/text-over-images/
- Apple, "Image views", Human Interface Guidelines, Content — https://developer.apple.com/design/human-interface-guidelines/image-views
- Material Design 3, "Carousel: Guidelines", Item text — https://m3.material.io/components/carousel/guidelines
- Material Design 3, "Cards – Guidelines" — https://m3.material.io/components/cards/guidelines
**Applies when:** hero banners, poster or backdrop cards, carousel items and any caption or headline overlaid on imagery, on web and native.

## EV-ICON-013: Use images that carry task-relevant information; decorative filler gets ignored
**Strength:** research-backed
**Claim:** Spend image space on pictures that help the task (the actual product, the real people, the item being chosen) and cut generic decorative or stock imagery, which users skip.
**Evidence:** NN/g's eyetracking studies, reported in "Photos as Web Content", found that big feel-good decorative images and stock photos of generic people were ignored, while product photos and photos of real people were scrutinised. On one team page a user spent 10% more time on the portrait photos than on the biographies, which took 316% more space. On an ecommerce category page where thumbnails did not help tell products apart, only 18% of viewing time went to the photos and 82% to the text (0.9 fixations per thumbnail against 4.4 per description). How to mark decorative images for assistive technology is covered in EV-A11Y-014.
**Sources:**
- Nielsen Norman Group, Jakob Nielsen, "Photos as Web Content", 2010 (last reviewed 2026) — https://www.nngroup.com/articles/photos-as-web-content/
**Applies when:** choosing imagery for content pages, product or catalogue listings and team or profile pages on the web.

## EV-ICON-014: Show images large enough to recognise, and make enlargements substantially bigger
**Strength:** standard
**Claim:** Do not shrink images, such as carousel items or thumbnails, below the size at which their subject is recognisable; reduce the number shown at once instead. When people ask for a bigger view, show a much larger image, not a slightly larger one.
**Evidence:** Material 3's carousel guidance says large items "must remain big enough to be easy to understand and recognize", warns against items so small the image cannot be recognised, and says compact layouts should show up to three items if they carry text, with more only if they are easy to understand. NN/g's "Photos as Web Content" criticises enlargements that are maybe 20% larger and says an enlarged photo "should be at least twice as big, preferably more", noting that users liked alternate views and clicked to enlarge product photos.
**Sources:**
- Material Design 3, "Carousel: Guidelines" — https://m3.material.io/components/carousel/guidelines
- Nielsen Norman Group, Jakob Nielsen, "Photos as Web Content", 2010 (last reviewed 2026) — https://www.nngroup.com/articles/photos-as-web-content/
**Applies when:** thumbnails, carousels, galleries and product or media detail images; Material carousel layouts apply to Android per Material.

## EV-ICON-015: Keep essential image content clear of areas the system crops or masks
**Strength:** standard
**Claim:** Where images are scaled, masked or reflowed into different widths, keep faces, titles and other essential content inside a safe zone away from the edges, and shorten or drop overlaid text on smaller sizes rather than letting it be cut off.
**Evidence:** Apple's Images page says to "Leave a safe zone around the foreground layers of your image" because focused tvOS images are cropped as they scale and move, and to keep text in the foreground layer. Its App icons page asks for a safe zone so the system does not crop content, and its Icons page says to avoid important content in the top-right corner of a macOS document icon, where the system masks the fill. Material 3's carousel items change width with layout; Material says text "should always be understandable at each size", suggests brief labels on smaller items, and recommends the uncontained layout when text must not be masked or cropped.
**Sources:**
- Apple, "Images", Human Interface Guidelines, tvOS — https://developer.apple.com/design/human-interface-guidelines/images
- Apple, "App icons", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/app-icons
- Apple, "Icons", Human Interface Guidelines, macOS document icons — https://developer.apple.com/design/human-interface-guidelines/icons
- Material Design 3, "Carousel: Guidelines" — https://m3.material.io/components/carousel/guidelines
**Applies when:** layered tvOS artwork, app and document icons, and carousel or card images that resize across breakpoints.

## EV-ICON-016: Make a tappable image a real button, and use a symbol rather than an image for icons
**Strength:** standard
**Claim:** If tapping an image does something, present it through a button control rather than adding tap behaviour to a plain image view, and display interface icons as symbols or template icons that take the system's colours rather than as fixed bitmaps.
**Evidence:** Apple's Image views page says to use an image view when its purpose is simply to display an image and, where an image must be interactive, to "configure a system-provided button to display the image instead of adding button behaviors to an image view"; on macOS it recommends an image button for a clickable image. It also says to consider a symbol or interface icon instead of an image view for icons, since symbols and template icons can take the accent colours people choose. Material 3's carousel accessibility guidance likewise treats image items as focusable controls that Tab or the arrow keys move between and Space or Enter activates.
**Sources:**
- Apple, "Image views", Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/image-views
- Material Design 3, "Carousel: Accessibility", Keyboard navigation — https://m3.material.io/components/carousel/accessibility
**Applies when:** posters, thumbnails or photos that open detail views, on Apple platforms (image views and buttons) and Android per Material (carousel items).
