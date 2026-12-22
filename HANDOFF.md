# Implementation handoff

Start in [plugin](https://github.com/soulsites/colorandcontext-plugin), then [theme](https://github.com/soulsites/colorandcontext-theme). [Core](https://github.com/soulsites/colorandcontext-core) is a release mirror, not a development dependency. All three are private at handoff. Each has AGENTS.md and CLAUDE.md. The umbrella is public; do not put private operational details here.

## Milestones
- M0: installable plugin and theme, no build, native JS tests, documented PHP/WP compatibility and manual smoke checks.
- M1: numerical foundations (sRGB, XYZ D65, Lab, OKLab, Delta E76, then CIEDE2000 reference vectors).
- M2: accessible CIELAB gamut explorer and Atlas reference entry CS-001; static fallback, orbit, zoom, axes, slice, scientific/exhibition distinction.
- M3: interval lab, rotation/translation/scale, gamut and distance comparisons; no unsupported harmony claims.
- M4: approved stable export to core with provenance and license decision.

ADR 003 is authoritative. Read research/AGENDA.md, research/BIBLIOGRAPHY.md and docs/STYLEGUIDE.md. Keep plugin packages independent of WordPress and numerical modules independent of UI. Agree on component and content contracts before theme integration. No Vite, mandatory build, local-machine dependency or extra server. WP Git Installer is being developed separately; do not modify it or assume theme support is ready. Test via development WordPress when available; production deployment requires approval.

## Suggested first agent prompt
Read AGENTS.md and README.md. Implement only M0 in the plugin, then run available tests and report limitations. Keep the implementation minimal, installable without a build, and consistent with ADR 003. Do not deploy or publish.

Status: documentation handoff only. Hosting, exact supported versions, license, third-party assets and actual integration testing remain open. No executable implementation yet.
