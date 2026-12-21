# Instructions for coding agents

- Keep numerical core framework-independent, deterministic where possible and usable in browser and Node. WordPress belongs only in the website adapter per ADR 002.
- Use strict TypeScript; explicit units, coordinate conventions, white points, gamut and conversion policies.
- Never conflate distance, harmony, preference or accessibility. Geometric invariance is not evidence of aesthetic invariance.
- Cite primary references and label published models, hypotheses and illustrative data separately. Record model versions, assumptions and validation limits. See research/BIBLIOGRAPHY.md.
- Write reference-vector, round-trip, edge-case and property tests before claiming correctness. Report optimization residuals and infeasible constraints.
- Keep requested and mapped colors separately; avoid silent clipping.
- Pin dependencies; avoid runtime CDN imports in core. Prefer small composable modules and versioned public contracts.
- Do not modify ColorGen. Do not rename repositories or publish packages before branding and licensing decisions.
- Do not deploy services, select a license or collect participant data without maintainer approval.
- Record assumptions, test results and limitations in every substantial change.