# Color & Context

**The geometry and grammar of color.**

https://colorandcontext.com

An open research initiative towards a mathematical, perceptual and compositional theory of color.

## Mission
Investigate which aesthetic relationships between colors can be formalized and which transformations preserve them. Inspired by the expressive structure of music theory, not by mapping sound frequencies to colors. ColorGen is the original geometric experiment: rotate and scale figures in CIELAB using Delta E76. Its geometric invariants are not yet established aesthetic invariants.

## Product
- **Atlas:** scientific foundations, historical theories and interactive comparisons.
- **Studio:** compose, analyze and transform chromatic intervals and structures.
- **Research:** reproducible experiments, competing models and human validation.
- **Library:** independent TypeScript packages, and later Figma, REST and MCP adapters.

First release: color-space explorer, interval invariance laboratory and gamut-aware geometric composition tool. Distinguish distance, harmony, preference and accessibility.

## Repositories
This is the public umbrella repository for research, design, roadmap and cross-repository decisions. The planned repositories are `colorandcontext-core` (portable algorithms and web components) and `colorandcontext-website` (WordPress theme/content adapter, initially private). Future atlas data or integrations may be separated only when necessary. These names are proposals; see [ADR 002](docs/decisions/002-wordpress-and-development-flow.md).

See [roadmap](ROADMAP.md), [architecture](docs/ARCHITECTURE.md), [research agenda](research/AGENDA.md), [bibliography](research/BIBLIOGRAPHY.md), [styleguide](docs/STYLEGUIDE.md) and [agent instructions](AGENTS.md).

Status: planning, no executable implementation yet. Scientific core independent of WordPress; website uses WordPress per ADR 002. Domain registered by the project owner. Open-source license and package namespace pending.