# ADR 002 — Color & Context WordPress delivery and repository boundaries

Status: **partially superseded by ADR 003** (plugin-first development, repository boundaries and release workflow). Historical decision retained. Custom WordPress delivery, multi-repository strategy and release-oriented workflow approved by maintainer. Supersedes ADR 001's Astro-only recommendation. Retain its SEO and performance goals.

## Identity
Brand: **Color & Context**. Canonical domain: **colorandcontext.com** (registered by maintainer). Umbrella repository: **soulsites/colorandcontext**, renamed from TheColorProject. Technical repository slugs below are proposals, not yet created.

## Architecture
WordPress is a delivery and editorial adapter, not a dependency of the scientific engine. Custom PHP theme and content plugin; no page builder. Server-rendered HTML, full-page caching/CDN, selective loading of locally built web components, static specimen fallbacks, Pixelmate and optional analytics/SEO plugins. Preserve independent TypeScript packages and scientific tests.

## Historical boundaries and proposed names
- `colorandcontext`: public umbrella documentation, research, brand, design and cross-project planning, **already exists**.
- `colorandcontext-core`: TypeScript/pnpm monorepo for numerical packages, generators, visualization, web components, design tokens, playground and documentation. Start here.
- `colorandcontext-website`: private WordPress theme/content plugin, templates and deployment configuration. Start here alongside core.
- `colorandcontext-atlas`: optional future scientific Markdown/JSON/YAML content and metadata; proposed one-way import into WordPress CPTs. Git authoritative for imported scientific fields; WP-specific editorial fields remain separate; validate stable IDs and prevent destructive overwrites.
- `colorandcontext-integrations`: defer until Figma, REST or MCP integrations warrant separation.

At first keep the current `soulsites` owner; a dedicated **GitHub organization** is optional for shared ownership, team permissions, a branded organization profile and organization-level Projects. An organization is a separate owner, not a folder within a user account. Repositories can later be transferred after verifying permissions and integration settings. Teams group people, GitHub Projects coordinate issues and PRs across repositories, and topics label repositories; none creates nested repository folders. Do not transfer or rename repositories without explicit approval.

Public visibility and npm namespace depend on explicit license and availability decisions. Start with core and website; avoid premature repository proliferation.

## Development and delivery
Sibling local checkouts in one IDE workspace. Local package links for development only; committed lockfiles and pinned released versions for CI/staging/production. Core CI runs typecheck, unit/reference tests and builds; website CI builds assets, checks PHP and integration tests. Versioned release artifacts; no Node required on WordPress host. WP Git Installer remains a staging/development deployment mechanism subject to its planned improvements. Production deploy only approved immutable release, with rollback, backup and cache invalidation. Do not commit credentials, production DB dumps, user data or secrets. Store deployment credentials in scoped secrets; never execute arbitrary PR code with deployment privileges. No production edits or automated publishing without approval.

## Open questions
Choose registry, license, package namespace, hosting, content import schema and organization timing. Separate GitHub Projects board is recommended for cross-repository work. WP Git Installer improvements are tracked in https://github.com/soulsites/wp-git-installer/blob/main/ROADMAP.md . No additional repositories, CI pipelines or deployments were created by this decision.