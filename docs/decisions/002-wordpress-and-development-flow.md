# ADR 002 — WordPress delivery and repository boundaries

Status: WordPress custom-theme direction accepted by maintainer; repository split and deployment workflow accepted by maintainer. Supersedes ADR 001's Astro-only delivery recommendation. Retain its SEO and performance goals.

## Architecture
WordPress is a delivery and editorial adapter, not a dependency of the scientific engine. Custom PHP theme and content plugin; no page builder. Server-rendered HTML, full-page caching/CDN, selective loading of locally built web components, static specimen fallbacks, Pixelmate and optional analytics/SEO plugins. Preserve independent TypeScript packages and scientific tests.

## Approved repository strategy
- TheColorProject: umbrella documentation and cross-project planning.
- tcp-core: pnpm monorepo for numerical packages, generators, visualization, web components, design tokens, playground and documentation.
- tcp-website: private WordPress theme/content plugin and deployment configuration.
- tcp-atlas: versioned scientific Markdown/JSON/YAML and metadata; proposed one-way import into WordPress CPTs. Git is authoritative for imported scientific fields; WP-specific editorial fields remain separate. Validate stable IDs and prevent destructive overwrites.
- tcp-integrations: defer until Figma, REST or MCP integrations warrant separation.

Public visibility and npm namespace depend on explicit license and availability decisions. Start with core and website; avoid premature repository proliferation.

## Development and delivery
Sibling local checkouts in one IDE workspace. Local package links for development only; committed lockfiles and pinned released versions for CI/staging/production. Core CI runs typecheck, unit/reference tests and builds; website CI builds assets, checks PHP and integration tests. Versioned release artifacts; no Node required on WordPress host. WP-Git-Sync may remain staging deployment mechanism subject to inspection of its capabilities. Production deploy only approved immutable release, with rollback, backup and cache invalidation. Do not commit credentials, production DB dumps, user data or secrets. Store deployment credentials in scoped secrets; never execute arbitrary PR code with deployment privileges. No production edits or automated publishing without approval.

## Open questions
Inspect WP-Git-Sync for theme support, tag/commit pinning, artifacts, authentication, rollback and staging isolation. Choose registry, licenses, namespace, hosting and content import schema. No repositories or CI pipelines created by this decision.

## Maintainer approval
Repository split and development workflow approved. WP Git Installer improvements are tracked in https://github.com/soulsites/wp-git-installer/blob/main/ROADMAP.md . Start with core and website repositories; no deployment or implementation has been performed yet.
