# Instructions for coding agents

- Keep the numerical core framework-independent, deterministic where possible and usable in browser and Node.
- Use strict TypeScript; explicit units, coordinate conventions, white points, gamut and conversion policies.
- Never conflate distance, harmony, preference or accessibility. Label hypotheses and cite primary references.
- Write reference-vector, round-trip, edge-case and property tests before claiming correctness.
- Keep requested and mapped colors separately; avoid silent clipping.
- Pin dependencies and avoid runtime CDN imports in the core.
- Prefer small composable modules, documented public contracts and backwards-compatible changes.
- Do not introduce WordPress dependencies or modify ColorGen.
- Do not publish packages, deploy services, select a license or collect participant data without maintainer approval.
- Record assumptions, test results and limitations in every substantial change.
