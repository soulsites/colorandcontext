# Color & Context · Style guide

Status: approved initial visual direction, not a production implementation.

## Identity
**Brand:** Color & Context. **Domain:** colorandcontext.com. **Wordmark:** “Color & Context”, with ampersand in display text; “Color and Context” in prose when an ampersand is unsuitable; `colorandcontext` for technical identifiers.

**Editorial line:** The geometry and grammar of color.

**Art direction:** Chromatic Quietism / Digital Scientific Archive: historical scientific atlas, Japanese restraint, contemporary interactive museum. The interface is nearly achromatic; color belongs to the specimens. English-first editorial design.

## Tokens
Mist #E9EAE8; Porcelain #F4F5F2; Shadow #DCE1DD; Line #C5CDC7; Ink #414744. Secondary text must meet WCAG contrast requirements; adjust tokens where needed. Specimen accents: sage #A6C4B6, lavender #C9B8D5, rose #DFB5B1, blue #A9BFD5, sand #DFD2A4.

Typography: Cormorant Garamond titles 56–72px desktop, Newsreader headings 24–32px and body 15–16px, Inter archive labels 10–11px, IBM Plex Mono coordinates 11–12px. Responsive sizes, accessible zoom, local subset WOFF2; confirm font licenses. Fine 1px rules, generous whitespace, subtle inset shadows on interactive surfaces only, restrained radii. Avoid card-heavy layouts and decorative gradients outside specimens.

## Atlas entry
Header: Color & Context wordmark, Atlas / Studio / Research / Library. Breadcrumb and archive ID; title, italic subtitle, short abstract; large recessed specimen viewport with figure number; controls; facts strip; editorial explanation and coordinate legend; citations and related entries. CIELAB CS-001 is the reference design: 1976, three dimensions, explicitly chosen D65 reference white for the sRGB visualization (not a universal Lab white point). Controls: orbit, zoom, reset, gamut, wireframe, cross-section, axes and L* slider. Responsive layout, keyboard alternatives and textual fallback.

## Specimens
Soft pastel glow and subtle depth in Exhibition Mode; Scientific Mode uses faithful displayable colors without decorative color alteration. Clearly label modes, gamut, reference white and limitations. Geometry must be derived from numerical color data, not decorative approximations. Prefer Three.js on demand; static poster with dimensions reserved. Respect reduced motion; pause offscreen and render only when needed. No glow that compromises scientific color judgment. Provide accessible labels, focus, contrast and keyboard interaction.

## Design system
Shared CSS custom properties, reusable specimen shell, archive labels, editorial grid, controls and figure captions. No UI dependency in mathematical packages. Initial design is a specification; validate responsive layout, contrast and performance before release.