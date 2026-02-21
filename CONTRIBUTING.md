# Contributing to blog-web-nextjs

## Branching Strategy

- `main` — production-ready, protected (PR only)
- Feature branches: `feat/<description>`
- Bug fixes: `fix/<description>`

## Workflow

1. Create a feature branch from `main`
2. Make changes with clear commit messages (Conventional Commits)
3. Open a PR — fill out the PR template
4. Pass CI checks (lint, type-check, test, build)
5. Get approval and squash merge

## Commit Convention

```
feat(auth): add Email+OTP login page
fix(ui): correct mobile layout on auth screen
docs(readme): update local setup instructions
```

## Local Setup

See [README.md](./README.md) for installation instructions.

## Code Style

- ESLint + Prettier enforced
- TypeScript strict mode
- Run `npm run lint` before committing

## Questions?

Open a GitHub issue or check [blog-docs](https://github.com/learn-claude/blog-docs).
