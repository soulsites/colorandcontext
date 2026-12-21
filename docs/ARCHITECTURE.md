# Color & Context · Architecture

ADR 003 governs plugin-first development. The umbrella repository `soulsites/colorandcontext` holds research, design, roadmap and decisions. `colorandcontext-plugin` contains the authoritative portable packages and WordPress adapter; `colorandcontext-theme` handles presentation. `colorandcontext-core` receives periodic tested, versioned exports, initially private. Native JavaScript ES modules and JSDoc; no mandatory build or additional server. Brand: **Color & Context**; domain **colorandcontext.com**.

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
- playground and documentation: native browser modules, locally vendored pinned Three.js where justified

Dependencies point toward the numerical core. Keep scene, mathematical and display coordinates distinct. Preserve requested and mapped colors; report constraint residuals and model versions. Version JSON schemas. Pure algorithms do not make network calls. REST, MCP and Figma wrap the same contracts.

Website: custom PHP theme/content plugin, server-rendered HTML, cached delivery, static specimen fallback and selectively loaded components. See ADR 003 and STYLEGUIDE.md. Use explicit relative module imports or a deliberately configured import map; no unresolved bare npm imports in browser delivery. Load modules only where needed and invalidate cached assets on deployment. Scientific content remains portable.

Testing: reference vectors, seeded tests, round trips, gamut invariants, transformation residuals, integration contracts and visual regression. Empirical validation is distinct from numerical correctness. License, package namespace and hosting pending.