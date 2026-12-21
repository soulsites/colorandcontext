# ADR 003 — Plugin-first, build-free development

Status: accepted by maintainer, 2026-12-21. Supersedes ADR 002's core-first development, mandatory build workflow and combined website repository; retains WordPress delivery, scientific portability and SEO/performance requirements.

## Decision
Keep repositories under soulsites. Develop directly in colorandcontext-plugin and test on the WordPress development website using WP Git Installer. No mandatory Mac, local development server, Vite, bundler, npm release, or extra hosting service. Native JavaScript ES modules with JSDoc are the initial implementation choice. PHP handles WordPress integration. Use explicit browser-resolvable imports and locally vendored, pinned third-party dependencies only where justified (e.g. Three.js); retain their licenses.

## Boundaries
- colorandcontext: umbrella research and documentation.
- colorandcontext-plugin: authoritative source for portable packages/ and WordPress-specific includes/, blocks and assets. Numerical packages must not import WordPress, DOM or visualization code; visualization is a separate adapter.
- colorandcontext-theme: presentation, templates, typography and layout; plugin works without this specific theme.
- colorandcontext-core: existing private repository, intended for eventual public, versioned standalone exports. No runtime dependency of the plugin.

## Workflow
Edit plugin via GitHub/AI/IDE, commit, sync to development WordPress with WP Git Installer, test. Use native Node.js tests in optional GitHub Actions for numerical modules; browser tests for visual behavior. No Node required on WordPress hosting. Invalidate asset/page caches after sync. Production only approved tested revisions, with backup and rollback; do not use unreviewed development changes in production.

## Export policy
One-way plugin-to-core exports at stable milestones. Copy only explicitly approved portable packages, relevant tests, fixtures, documentation and dependency/license metadata; exclude credentials, WP-specific code, customer data and private research. Record source commit and version; test exported modules independently. Public contributions must be reviewed and incorporated into the authoritative plugin source before the next export. Never overwrite divergent changes blindly. License approval precedes public distribution; no automatic publication. A future scripted export may reduce drift but is not required initially.

## Tradeoffs
Two repositories contain snapshots of some source code, but only one is authoritative. Public releases may lag development. Native modules may create more HTTP requests than bundles; use selective loading, caching and measured performance before adding tooling. Keep dependencies minimal. Revisit only when measured needs justify complexity.

No implementation, repository creation, visibility change or deployment is performed by this ADR.