# Architecture

Proposed monorepo: TypeScript + pnpm workspaces, Vite, Three.js and Vitest. WebGPU only when justified by profiling.

- apps/studio, apps/documentation, apps/playground
- packages/core: types, validation, serialization
- packages/color-spaces: conversion and chromatic adaptation
- packages/color-metrics: distance and contrast
- packages/gamut: boundaries and mapping
- packages/harmony: explicit geometric hypotheses
- packages/perception: appearance and contextual models
- packages/composition: area, adjacency and layout
- packages/generators: optimization and design tokens
- packages/visualization: rendering adapters
- integrations/figma, integrations/rest-api, integrations/mcp-server
- research/theories, experiments, datasets, benchmarks

Dependencies point toward the core; UI and adapters never become core dependencies. Keep mathematical coordinates distinct from scene coordinates and display values. Preserve original and mapped colors. Use typed inputs, versioned JSON schemas and explicit errors. REST and MCP should wrap the same library functions, e.g. convert_color, compare_colors, generate_palette, analyze_composition. Figma consumes the same contracts. Avoid network calls in pure algorithms.

Testing: published reference vectors, seeded random tests, gamut invariants, round-trip tolerances, integration contract tests and visual regression. Architectural previews must disclose limitations of uncalibrated screens and material/light simulation. Decide package namespace, licensing and hosting before release.
