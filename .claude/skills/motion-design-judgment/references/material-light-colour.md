# Material, Light and Colour

Material and light decide whether a piece looks premium or cheap, more than any single animation choice. Their rule is restraint in service of the subject.

## Material

- **Glass and layered translucency.** Frosted panels, subtle refraction, fine bright edges and soft inner gradients make surfaces feel physical and modern. They work because they show depth through what is behind them. Keep the blur strong enough that text on the glass stays legible.
- **Highlights along edges.** A thin specular line or gradient border on panels and controls catches light and defines form. A moving highlight can sell a camera move or a reveal. Keep it narrow and fairly contrasty. Broad, faint moving sheens tend to band and look muddy.
- **Shadows** ground objects and separate layers. Use soft and large shadows for floating panels, and tight shadows for contact. A missing shadow makes elements look pasted on.
- **Grain and texture** add warmth and hide banding, and can define a style (print-like dots, halftone, film grain). Treat them as a stylistic choice and apply them consistently.
- **Specific over generic.** Materials should suit the brand and the subject. A default "glassmorphism" applied to everything reads as a template.

## Light

- **Light directs attention.** A pool of light behind the subject, or a brighter zone where the action happens, guides the eye without any motion.
- **Glow is a spice.** Coloured halos around rings, cards or icons quickly look artificial and cheap. They blur the edges the product depends on and lower contrast. A faint glow can help in a close-up, where it reads as light on a material. As a general atmosphere it usually hurts. Prefer edge highlights, environmental light and contrast.
- **Light beams, lens flares and bloom** date fast and pull focus. Use one, motivated by something in the scene, or none.
- **Ambient light motion**, meaning slow-drifting soft colour fields in the background, keeps a frame alive cheaply and adds atmosphere without competing.

## Colour

- **A restrained palette with one accent.** A neutral base, one or two supporting tones and one accent used sparingly for the thing that matters. The accent becomes a cue: wherever it appears, the eye goes. Spread it everywhere and it stops working.
- **Respect the product's colours.** Interface colours are part of recognition. Environmental grading must not wash them out, and post-processing must not shift them. Compare against the source.
- **Saturation and "cheap".** Fully saturated, pure hues, especially a default electric blue or purple, read as stock. Slightly shifted, less saturated hues with a considered lightness relationship read as designed. When something looks cheap, adjust the hue and saturation first, before adding effects.
- **Dark environments.** For dark interfaces, a pure black void flattens everything and makes the product look dull. Use deep, slightly tinted darks with layered, airy gradients and gentle light, so the interface separates from the background and its colours stay vivid.
- **Light environments.** Use soft gradients with enough tonal variation to separate white surfaces. Pure white on pure white loses every edge.

## Technical hazards that read as poor taste

- **Banding.** Wide, subtle gradients on dark backgrounds band visibly after 8-bit encoding, especially while moving. Mitigate with fine dithering or grain, narrower and more contrasty gradients, and checking the encoded file with raised brightness.
- **Muddy motion.** Large soft moving sheens and low-contrast moving gradients smear under compression.
- **Colour drift between scenes.** The same element in a slightly different colour in two shots breaks continuity more than most viewers can articulate.
- **Halo artefacts** from blur or glow on dark backgrounds.

These are craft failures, not style choices. Check for them in the final encoded output, in motion.
