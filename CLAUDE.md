# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Workflow

All development happens inside Docker containers. Use the `bin/loci` helper to run commands without typing `docker compose exec workspace` each time:

```bash
# Initial setup
./scripts/setup-env.sh
docker compose up -d

# Run any command inside the workspace container
bin/loci <command>
```

## Common Commands

All commands below should be run via `bin/loci` (or inside the workspace container directly):

```bash
# Lint, format, and type-check all packages
bin/loci pnpm turbo check

# Fix lint/format issues
bin/loci pnpm turbo check:fix

# Run all unit tests
bin/loci pnpm turbo test

# Run tests for a single app
bin/loci pnpm turbo test --filter=api
bin/loci pnpm turbo test --filter=www

# Watch mode for a single app
bin/loci pnpm turbo test:watch --filter=api

# Build all packages
bin/loci pnpm turbo build

# Run E2E tests (www)
docker compose --profile e2e up --exit-code-from www-e2e www-e2e
```

## Architecture

This is a **pnpm monorepo** using **Turborepo** for builds and **Nx** exclusively for releases (versioning, tagging, changelog generation).

### Apps

- **`apps/api`** — NestJS backend API (Node.js 24, TypeScript). Standard NestJS module/controller/service structure.
- **`apps/www`** — Next.js 16 marketing site (React 19, Tailwind CSS v4, shadcn/ui components). Unit tests use Jest + Testing Library; E2E tests use Playwright.

### Packages

- **`packages/config`** — Shared configuration: base `tsconfig.json`, `biome.json`, and `jest.config.ts` extended by all apps.

### Key conventions

- **Linting & formatting**: Biome (not ESLint/Prettier). Run `biome check` to validate both.
- **Commit messages**: Conventional Commits enforced by commitlint. Valid types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. Subject must be lower-case, no trailing period.
- **Branching**: Trunk-based development — every push to `main` auto-deploys to production via GitHub Actions.
- **Architecture decisions**: Documented as ADRs in `docs/architecture/decisions/`. Read them before making significant structural changes.
