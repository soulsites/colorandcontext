# Color & Context · Style guide

Status: approved initial visual direction, not a production implementation.

## Identity
**Brand:** Color & Context. **Domain:** colorandcontext.com. **Wordmark:** “Color & Context”, with ampersand in display text; “Color and Context” in prose when an ampersand is unsuitable; `colorandcontext` for technical identifiers.

**Editorial line:** The geometry and grammar of color.

**Art direction:** Chromatic Quietism / Digital Scientific Archive: historical scientific atlas, Japanese restraint, contemporary interactive museum. The interface is nearly achromatic; color belongs to the specimens. English-first editorial design.

## Tokens
Porcelain #F4F5F2; Canvas #F0F1EE; Mist #E9EAE8; Recessed #DFE3DF; Line #CDD2CD; Ink #414744; Muted #78817B for lines and icons, #5C6761 for small text. CSS names start with `--cc-`; the [theme style guide](https://github.com/soulsites/colorandcontext-theme/blob/main/docs/STYLEGUIDE.md) lists all of them. Secondary text must meet WCAG contrast requirements; adjust tokens where needed. Specimen accents: sage #A6C4B6, lavender #C9B8D5, rose #DFB5B1, blue #A9BFD5, sand #DFD2A4.

Typography: Cormorant Garamond titles and section headings, Inter controls and labels, IBM Plex Mono coordinates and values, all as local WOFF2 under the OFL. Editorial copy is set in Georgia; Newsreader remains a target. Responsive sizes, accessible zoom. Fine 1px rules, generous whitespace, subtle inset shadows on interactive surfaces only, restrained radii. Avoid card-heavy layouts and decorative gradients outside specimens.

## Atlas entry
Header: Color & Context wordmark, Atlas / Studio / Research / Library. Breadcrumb and archive ID; title, italic subtitle, short abstract; large recessed specimen viewport with figure number; controls; facts strip; editorial explanation and coordinate legend; citations and related entries. CIELAB CS-001 is the reference design: 1976, three dimensions, explicitly chosen D65 reference white for the sRGB visualization (not a universal Lab white point). Controls stay inside the specimen card, in the panels Display, Gamut and Color, which are closed at first and never cover the specimen. The figure reacts to touch at once, and a swipe that starts up or down still scrolls the page. Views: solid, hybrid, wireframe, points and cross-section. Responsive layout, keyboard alternatives and textual fallback.

## Studio
One specimen on a large, nearly neutral stage, lighter in the center, with a floating instrument panel beside it. Serif for titles and panel sections, sans for controls, monospace for values. On small screens the stage fills the page, with a navigation at the bottom and one panel at a time in a sheet that never covers the specimen. It is always visible whether gestures change the view or the figure. Controls are recessed surfaces instead of outlined boxes, numbers can be edited directly. Interface styling never changes calculated colors. Details and reasons: [theme style guide](https://github.com/soulsites/colorandcontext-theme/blob/main/docs/STYLEGUIDE.md#studio).

## Specimens
Soft pastel glow and subtle depth in Exhibition Mode; Scientific Mode uses faithful displayable colors without decorative color alteration. Clearly label modes, gamut, reference white and limitations. Geometry must be derived from numerical color data, not decorative approximations. Prefer Three.js on demand; static poster with dimensions reserved. Respect reduced motion; pause offscreen and render only when needed. No glow that compromises scientific color judgment. Provide accessible labels, focus, contrast and keyboard interaction.

## Design system
Shared CSS custom properties, reusable specimen shell, archive labels, editorial grid, controls and figure captions. No UI dependency in mathematical packages. Initial design is a specification; validate responsive layout, contrast and performance before release.