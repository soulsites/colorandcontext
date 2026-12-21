# Architecture

ADR 002 governs the accepted multi-repository architecture. The umbrella repository holds research and decisions; tcp-core is a standalone TypeScript/pnpm monorepo; tcp-website is the private WordPress delivery adapter. Repository and package names are provisional pending branding. Atlas content and integrations may later split out.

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

Testing: reference vectors, seeded tests, round trips, gamut invariants, transformation residuals, integration contracts and visual regression. Empirical validation is distinct from numerical correctness. License, namespace and hosting pending.