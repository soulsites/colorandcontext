# ADR 001 — Static-first content and rendering

Status: proposed technical decision pending maintainer confirmation.

Use Astro, TypeScript, pnpm workspaces, Vite, Three.js and Vitest. No WordPress or headless WordPress. Astro static HTML for Atlas, editorial pages and tool landing pages; isolated interactive components loaded on demand. Optional Svelte for complex tools only if justified. Content collections with validated MDX, JSON and YAML in Git; build-time loaders abstract source so a Git-based editor (e.g. Keystatic) or headless CMS can be added later. No initial database. PostgreSQL only when accounts, saved projects or consented research require persistence. Keep API/MCP and mathematical packages independent of site runtime. CDN hosting provider TBD.

Content schema: stable ID, slug, locale, title, description, category, dates, authors, citations, related IDs, specimen ID, scientific parameters and review status. Validate references and unique IDs at build. Use semantic URLs, canonical, sitemap, robots, hreflang when translations exist, Open Graph and appropriate JSON-LD. Full meaningful HTML without JS; accessible static specimen previews. Static search index (Pagefind candidate). Git review for editorial and scientific changes.

Performance targets (not measurements): p75 LCP <=1.5s, INP <=150ms, CLS <=0.05; initial Atlas route JS target <=30 KiB compressed excluding deferred specimen code. Reserve viewport dimensions, local subset fonts, optimized posters, lazy load 3D, pause offscreen, reduced motion, workers for expensive calculations. Lighthouse CI and real-user metrics when available. No ranking guarantees. Official references: https://docs.astro.build/en/concepts/islands/ and https://docs.astro.build/guides/content-collections/ .

Tradeoffs: Git editorial workflow initially technical; builds needed for content changes; static hosting does not replace dynamic API infrastructure. Revisit when actual editorial or persistence needs arise.
