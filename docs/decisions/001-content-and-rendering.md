# ADR 001 — Static-first content and rendering (superseded)

Status: **superseded by ADR 002**. Historical proposal retained for decision traceability, not the current implementation plan.

The earlier proposal favored Astro, TypeScript, content collections and static HTML without WordPress. The maintainer subsequently chose WordPress as the editorial/delivery layer while preserving an independent mathematical engine. Do not implement the Astro-only architecture based on this ADR.

Retained requirements for Color & Context:
- Strong semantic HTML, canonical URLs, sitemap, robots, hreflang where translated, Open Graph and appropriate JSON-LD.
- Accessible static previews and meaningful content without client-side JavaScript.
- Explicit content metadata: stable ID, slug, locale, title, description, authors, citations, related IDs, scientific parameters, review status.
- Performance goals (targets, not measurements): p75 LCP <=1.5s, INP <=150ms, CLS <=0.05; initial Atlas route JavaScript target <=30 KiB compressed excluding deferred specimen code.
- Reserved viewport dimensions, local subset fonts, optimized posters, lazy-loaded 3D, offscreen pause, reduced motion, workers for expensive calculations; Lighthouse CI and real-user metrics when available.
- Scientific content remains versioned and portable; user accounts, saved projects or research participant data require explicit privacy and persistence decisions.

See [ADR 002](002-wordpress-and-development-flow.md) for accepted implementation and repository flow.