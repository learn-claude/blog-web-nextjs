# blog-web-nextjs

Next.js web frontend for the **Authenticated Blog Platform**.

## Overview

This repository contains the Next.js 14 web application that provides:
- Authentication UI (Apple Sign-In, Google Sign-In, Email+OTP)
- Blog listing and detail pages
- User profile management
- SSR/SSG for optimal performance

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Auth | NextAuth.js |
| API Client | React Query + Axios |
| Testing | Vitest + Playwright |
| Cloud | Azure Static Web Apps |

## Prerequisites

- Node.js 20 LTS
- npm 10+

## Installation

```bash
git clone https://github.com/learn-claude/blog-web-nextjs.git
cd blog-web-nextjs
npm install
cp .env.local.example .env.local
# Edit .env.local with your values
npm run dev
```

## Usage

- Local: http://localhost:3000
- Connects to Strapi API at `NEXT_PUBLIC_API_URL`

## Development

```bash
npm run dev        # Development server
npm test           # Unit tests (Vitest)
npm run test:e2e   # E2E tests (Playwright)
npm run lint       # ESLint
npm run build      # Production build
```

## Deployment

Deployed to Azure Static Web Apps via GitHub Actions.
See `docs/DEPLOYMENT.md`.

## Architecture

- [Authentication HLD](https://github.com/learn-claude/blog-docs/blob/main/architecture/authentication-hld.md)
- [API Specification](https://github.com/learn-claude/blog-docs/blob/main/api-specs/authentication-api-v1.yaml)

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

MIT
