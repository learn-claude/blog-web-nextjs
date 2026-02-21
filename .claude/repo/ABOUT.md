# About: blog-web-nextjs

## Purpose
Next.js 14 web frontend for the authenticated blog platform.

## Key Responsibilities
- Authentication UI (Apple Sign-In, Google Sign-In, Email+OTP)
- Blog listing and detail pages with SSR/SSG
- User profile management
- Responsive design (mobile-first)

## Related Repos
- `blog-docs` — Architecture, ADRs, API spec
- `blog-api-strapi` — Backend API consumed by this app
- `blog-infra-azure` — Hosting infrastructure

## Key Files
- `app/` — Next.js App Router pages and layouts
- `app/auth/` — Authentication flow components
- `components/` — Shared UI components
- `lib/api.ts` — Strapi API client
- `.github/workflows/` — CI/CD pipelines

## Relevant ADRs
- ADR-002: JWT Authentication strategy
- ADR-003: Provider integration
