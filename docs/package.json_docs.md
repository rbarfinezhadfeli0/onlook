# Documentation: package.json

## File Metadata
- **File Path**: `./package.json`
- **File Type**: JSON Configuration - Root Package Manifest
- **File Size**: ~1.4KB
- **Lines**: 56
- **Purpose**: Monorepo configuration and script definitions
- **Package Manager**: Bun 1.3.1

## Original Source

```json
{
    "name": "@onlook/repo",
    "version": "0.0.0",
    "description": "Onlook Monorepo",
    "homepage": "https://onlook.com",
    "license": "Apache-2.0",
    "private": true,
    "type": "module",
    "author": {
        "name": "Onlook",
        "email": "contact@onlook.com"
    },
    "workspaces": [
        "packages/*",
        "apps/*",
        "tooling/*",
        "apps/web/*",
        "docs"
    ],
    "scripts": {
        "build": "bun --filter @onlook/web build:client",
        "start": "bun --filter @onlook/web start:client",
        "dev": "bun --filter @onlook/web dev",
        "test": "bun --filter '*' test",
        "docs": "bun --filter @onlook/docs dev",
        "dev:admin": "bun --filter @onlook/admin dev",
        "backend:start": "bun --filter @onlook/backend start",
        "db:gen": "bun --filter @onlook/db db:gen",
        "db:push": "cd packages/db && bun db:push",
        "db:seed": "cd packages/db && bun db:seed",
        "db:migrate": "cd packages/db && bun db:migrate",
        "db:reset": "cd apps/backend && bun run reset",
        "format": "bun --filter '*' format",
        "lint": "bun --filter '*' lint",
        "typecheck": "bun --filter @onlook/web-client typecheck",
        "clean": "git clean -xdf node_modules",
        "clean:workspaces": "bun --filter '*' clean",
        "setup:env": "cd packages/scripts && bun run start",
        "docker:build": "docker compose build",
        "docker:up": "docker compose up -d",
        "docker:down": "docker compose down",
        "docker:logs": "docker compose logs -f",
        "docker:restart": "docker compose down && docker compose up -d --build"
    },
    "repository": {
        "type": "git",
        "url": "git+https://github.com/onlook-dev/onlook.git"
    },
    "bugs": {
        "url": "https://github.com/onlook-dev/onlook/issues"
    },
    "devDependencies": {
        "@onlook/eslint": "*"
    },
    "packageManager": "bun@1.3.1"
}
```

## Overview

Root package.json for the Onlook monorepo. Defines workspace structure, development scripts, and project metadata. Uses Bun workspaces to manage multiple packages across `packages/*`, `apps/*`, `tooling/*`, and `docs`.

## Workspace Structure

### Defined Workspaces
1. **packages/*** - Shared packages and utilities
2. **apps/*** - Application packages
3. **tooling/*** - Development tooling (eslint, typescript, prettier)
4. **apps/web/*** - Web-specific apps (nested workspace)
5. **docs** - Documentation package

### Package Manager
- **Bun 1.3.1** - Specified via `packageManager` field
- Module type: ES Modules (`"type": "module"`)

## Scripts Reference

### Development Scripts
| Script | Command | Purpose |
|--------|---------|---------|
| `dev` | `bun --filter @onlook/web dev` | Start web client in development mode |
| `dev:admin` | `bun --filter @onlook/admin dev` | Start admin interface in development mode |
| `start` | `bun --filter @onlook/web start:client` | Start production web client |
| `backend:start` | `bun --filter @onlook/backend start` | Start backend services |
| `docs` | `bun --filter @onlook/docs dev` | Start documentation server |

### Build Scripts
| Script | Command | Purpose |
|--------|---------|---------|
| `build` | `bun --filter @onlook/web build:client` | Build web client for production |

### Testing & Quality
| Script | Command | Purpose |
|--------|---------|---------|
| `test` | `bun --filter '*' test` | Run tests across all workspaces |
| `typecheck` | `bun --filter @onlook/web-client typecheck` | Run TypeScript type checking |
| `lint` | `bun --filter '*' lint` | Run linting across all workspaces |
| `format` | `bun --filter '*' format` | Format code across all workspaces |

### Database Scripts
| Script | Command | Purpose |
|--------|---------|---------|
| `db:gen` | `bun --filter @onlook/db db:gen` | Generate database schema/migrations |
| `db:push` | `cd packages/db && bun db:push` | Push schema changes to database |
| `db:seed` | `cd packages/db && bun db:seed` | Seed database with initial data |
| `db:migrate` | `cd packages/db && bun db:migrate` | Run database migrations |
| `db:reset` | `cd apps/backend && bun run reset` | Reset database to clean state |

### Docker Scripts
| Script | Command | Purpose |
|--------|---------|---------|
| `docker:build` | `docker compose build` | Build Docker containers |
| `docker:up` | `docker compose up -d` | Start containers in detached mode |
| `docker:down` | `docker compose down` | Stop and remove containers |
| `docker:logs` | `docker compose logs -f` | Follow container logs |
| `docker:restart` | `docker compose down && docker compose up -d --build` | Rebuild and restart containers |

### Maintenance Scripts
| Script | Command | Purpose |
|--------|---------|---------|
| `clean` | `git clean -xdf node_modules` | Remove all node_modules directories |
| `clean:workspaces` | `bun --filter '*' clean` | Clean all workspace build artifacts |
| `setup:env` | `cd packages/scripts && bun run start` | Initialize environment configuration |

## Key Configuration

### Project Metadata
- **Name**: `@onlook/repo` (scoped package name)
- **Version**: `0.0.0` (monorepo root, version not published)
- **License**: Apache-2.0
- **Homepage**: https://onlook.com
- **Repository**: https://github.com/onlook-dev/onlook.git
- **Issues**: https://github.com/onlook-dev/onlook/issues
- **Private**: `true` (not published to npm)

### Dependencies
- **Dev Dependencies**: `@onlook/eslint: *` (workspace reference)
- No production dependencies at root level (managed in workspaces)

## Usage Examples

### Common Development Workflows

**Start full development environment:**
```bash
bun dev                    # Start web client
bun backend:start          # Start backend (in separate terminal)
```

**Database workflow:**
```bash
bun db:push               # Push schema changes
bun db:seed               # Seed with data
bun db:migrate            # Run migrations
```

**Docker workflow:**
```bash
bun docker:build          # Build containers
bun docker:up             # Start services
bun docker:logs           # Monitor logs
bun docker:down           # Stop services
```

**Code quality:**
```bash
bun lint                  # Check all packages
bun typecheck            # Type check
bun format               # Format code
bun test                 # Run tests
```

## Architecture Notes

### Bun Filter Flag
The `--filter` flag is used extensively to target specific workspaces:
- `--filter @onlook/web` - Targets specific package
- `--filter '*'` - Targets all packages in monorepo

### Workspace Nesting
Note the nested workspace `apps/web/*` in addition to `apps/*`. This allows for sub-packages within the web application directory.

### Documentation Workspace
The `docs` workspace is explicitly included, suggesting documentation is treated as a first-class package in the monorepo.

## Related Files

- [bunfig.toml](bunfig.toml_docs.md) - Bun configuration
- [docker-compose.yml](docker-compose.yml_docs.md) - Docker services definition
- [CLAUDE.md](CLAUDE.md_docs.md) - Repository guidelines
- [packages/db/](packages/db/index.md) - Database package
- [apps/web/](apps/web/index.md) - Web application
- [apps/backend/](apps/backend/index.md) - Backend services
- [tooling/](tooling/index.md) - Development tooling

## Important Notes

### Reserved Commands
Per CLAUDE.md instructions:
- **DO NOT run `db:gen`** - Reserved for maintainers only
- Type checking: `bun run typecheck`
- Database updates: `bun run db:push`
- Testing: `bun test`
- **DO NOT run dev server** in automation contexts

### Package Manager Lock-in
- Project requires **Bun 1.3.1** specifically
- Do not use npm, yarn, or pnpm per CLAUDE.md
- All commands use `bun` not `npm run`

## Keywords

See [package.json_kw.md](package.json_kw.md)

---

**Generated**: 2025-11-15
**Generator Version**: 1.0.0
**Source**: package.json
**Commit**: 74669b8c8d7a2c4f7f44ef5eec223f52051bfcda
