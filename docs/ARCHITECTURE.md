# Color & Context · Architecture

ADR 002 governs the accepted multi-repository architecture. The umbrella repository `soulsites/colorandcontext` holds research, design, roadmap and decisions. Proposed sibling repositories: `colorandcontext-core`, a standalone TypeScript/pnpm monorepo; and `colorandcontext-website`, the private WordPress delivery adapter. Atlas content and integrations may later split out. Human-facing brand is **Color & Context**; canonical domain **colorandcontext.com**. Repository slugs and package namespace remain subject to availability.

## Core modules
- core: types, validation, serialization
- color-spaces: conversions and adaptation
- color-metrics: distance and contrast
- gamut: boundaries and joint mapping
- harmony: published baselines and explicitly experimental models
- composition: directed intervals, geometry, distance matrices and aesthetic descriptors
- transformations: rigid, perceptual and experimental harmony-preserving optimization
- perception: appearance and contextual models
- generators: constrained composition generation
- visualization, web-components, design-tokens: adapters, not core dependencies
- playground and documentation: Vite, Three.js where justified

Dependencies point toward the numerical core. Keep scene, mathematical and display coordinates distinct. Preserve requested and mapped colors; report constraint residuals and model versions. Version JSON schemas. Pure algorithms do not make network calls. REST, MCP and Figma wrap the same contracts.

Website: custom PHP theme/content plugin, server-rendered HTML, cached delivery, static specimen fallback and selectively loaded components. See ADR 002 and STYLEGUIDE.md. Scientific content remains portable.

Testing: reference vectors, seeded tests, round trips, gamut invariants, transformation residuals, integration contracts and visual regression. Empirical validation is distinct from numerical correctness. License, package namespace and hosting pending.