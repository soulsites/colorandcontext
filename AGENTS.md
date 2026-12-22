# Instructions for coding agents

- Project name for all human-readable copy: **Color & Context**. Canonical domain: **colorandcontext.com**; GitHub umbrella repository: **soulsites/colorandcontext**. Use lower-case slugs for technical names.
- Keep numerical core framework-independent, deterministic where possible and usable in browser and Node. WordPress belongs only in adapter code outside packages/ per ADR 003. The plugin packages are the authoritative development source; core receives one-way tested exports.
- Use native JavaScript ES modules and JSDoc; no required transpiler, bundler, local dev server or npm publishing; explicit units, coordinate conventions, white points, gamut and conversion policies.
- Never conflate distance, harmony, preference or accessibility. Geometric invariance is not evidence of aesthetic invariance.
- Cite primary references and label published models, hypotheses and illustrative data separately. Record model versions, assumptions and validation limits. See research/BIBLIOGRAPHY.md.
- Write reference-vector, round-trip, edge-case and property tests before claiming correctness. Report optimization residuals and infeasible constraints.
- Keep requested and mapped colors separately; avoid silent clipping.
- Pin dependencies; avoid runtime CDN imports in core. Prefer small composable modules and versioned public contracts.
- Do not modify ColorGen. Do not rename or transfer repositories, select a license, or publish packages without maintainer approval.
- Do not deploy services or collect participant data without maintainer approval.
- Record assumptions, test results and limitations in every substantial change.
- Read HANDOFF.md for implementation milestones and repository entry points. ADR 003 takes precedence over earlier decisions. WP Git Installer is maintained separately; do not modify it as part of this project.
