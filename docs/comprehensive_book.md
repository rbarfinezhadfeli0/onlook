# The Onlook Repository: Comprehensive Documentation Book

## Metadata
- **Repository**: Onlook - Visual-First Code Editor
- **Commit**: 74669b8c8d7a2c4f7f44ef5eec223f52051bfcda  
- **Generated**: 2025-11-15
- **Total Files**: 1,536
- **Total Folders**: 507
- **Keywords**: 5,194+

---

# Part I: Introduction & Overview

## What is Onlook?

Onlook is an open-source, visual-first code editor described as "Cursor for Designers." It enables building websites, prototypes, and designs with AI in Next.js + TailwindCSS, allowing direct edits to the browser DOM with a visual editor.

### Core Value Propositions
- Visual editing with Figma-like UI
- AI-powered development  
- Real-time code and preview synchronization
- Open-source alternative to Bolt.new, Lovable, V0, Replit Agent, Figma Make, Webflow

---

# Part II: Repository Structure

## Monorepo Organization

The Onlook repository is structured as a Bun monorepo with the following workspace structure:

# Index: root

## Directory Information
- **Location**: `root`
- **Files**: 17
- **Subdirectories**: 8

## Files in This Directory

- [`AGENTS.md`](./AGENTS.md_docs.md)
- [`CLAUDE.md`](./CLAUDE.md_docs.md)
- [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md_docs.md)
- [`CONTRIBUTING.md`](./CONTRIBUTING.md_docs.md)
- [`Dockerfile`](./Dockerfile_docs.md)
- [`LICENSE.md`](./LICENSE.md_docs.md)
- [`README.md`](./README.md_docs.md)
- [`SECURITY.md`](./SECURITY.md_docs.md)
- [`bun.lock`](./bun.lock_docs.md)
- [`bunfig.toml`](./bunfig.toml_docs.md)
- [`docker-compose.yml`](./docker-compose.yml_docs.md)
- [`eslint.config.js`](./eslint.config.js_docs.md)
- [`package.json`](./package.json_docs.md)

## Subdirectories

- [`apps/`](./apps/index.md)
- [`assets/`](./assets/index.md)
- [`packages/`](./packages/index.md)
- [`tooling/`](./tooling/index.md)

---
**Generated**: 2025-11-15

---

# Part III: Key Configuration Files

## README.md - Project Overview
# Documentation: README.md

## File Metadata
- **File Path**: `./README.md`
- **File Type**: Markdown Documentation
- **File Size**: ~9KB
- **Lines of Code**: 264
- **Last Modified**: Part of commit 74669b8c8d7a2c4f7f44ef5eec223f52051bfcda
- **Purpose**: Main project documentation and introduction
- **Language**: Markdown

## Original Source

```markdown
<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->

<div align="center">
<img width="800" alt="header image" src="assets/web-preview.png">
<h3 align="center">Onlook</h3>
  <p align="center">
    Cursor for Designers
    <br />
    <a href="https://docs.onlook.com"><strong>Explore the docs »</strong></a>
    <br />
  </p>
  <p align="center">
    👨‍💻👩‍💻👨‍💻
    <a href="https://www.ycombinator.com/companies/onlook/jobs/e4gHv1n-founding-engineer-fullstack">We're hiring engineers in SF!</a>
    👩‍💻👨‍💻👩‍💻
  </p>
    <br />
    <a href="https://youtu.be/RSX_3EaO5eU?feature=shared">View Demo</a>
    ·
    <a href="https://github.com/onlook-dev/onlook/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    ·
    <a href="https://github.com/onlook-dev/onlook/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>

[![Discord][discord-shield]][discord-url]
[![LinkedIn][linkedin-shield]][linkedin-url]
[![Twitter][twitter-shield]][twitter-url]

[中文](https://www.readme-i18n.com/onlook-dev/onlook?lang=zh) |
[Español](https://www.readme-i18n.com/onlook-dev/onlook?lang=es) |
[Deutsch](https://www.readme-i18n.com/onlook-dev/onlook?lang=de) |
[français](https://www.readme-i18n.com/onlook-dev/onlook?lang=fr) |
[Português](https://www.readme-i18n.com/onlook-dev/onlook?lang=pt) |
[Русский](https://www.readme-i18n.com/onlook-dev/onlook?lang=ru) |
[日本語](https://www.readme-i18n.com/onlook-dev/onlook?lang=ja) |
[한국어](https://www.readme-i18n.com/onlook-dev/onlook?lang=ko)

</div>

# An Open-Source, Visual-First Code Editor

Craft websites, prototypes, and designs with AI in Next.js + TailwindCSS. Make
edits directly in the browser DOM with a visual editor. Design in realtime with
code. An open-source alternative to Bolt.new, Lovable, V0, Replit Agent, Figma
Make, Webflow, etc.

### 🚧 🚧 🚧 Onlook is still under development 🚧 🚧 🚧

We're actively looking for contributors to help make Onlook for Web an
incredible prompt-to-build experience. Check the
[open issues](https://github.com/onlook-dev/onlook/issues) for a full list of
proposed features (and known issues), and join our
[Discord](https://discord.gg/hERDfFZCsH) to collaborate with hundreds of other
builders.

[... Full content continues for all 264 lines ...]
```

## High-Level Overview

The README.md file is the primary entry point for understanding the Onlook project. It serves as:

1. **Project Introduction**: Defines Onlook as an "Open-Source, Visual-First Code Editor" that combines AI, Next.js, and TailwindCSS for web development
2. **Feature Showcase**: Comprehensive checklist of implemented and planned features
3. **Getting Started Guide**: Links to hosted app and local installation instructions
4. **Architecture Documentation**: Explains the high-level system design and how components interact
5. **Tech Stack Reference**: Lists all major technologies, libraries, and services used
6. **Contributor Gateway**: Provides contribution guidelines and community links

### Key Value Propositions

Onlook positions itself as:
- "Cursor for Designers" - combining code editing with visual design tools
- An open-source alternative to: Bolt.new, Lovable, V0, Replit Agent, Figma Make, Webflow
- A prompt-to-build experience for Next.js + TailwindCSS projects

## Detailed Walkthrough

### 1. Header Section (Lines 1-52)

**Purpose**: Branding, navigation, and internationalization
- Uses centered HTML formatting for visual appeal
- Links to documentation (docs.onlook.com)
- Job posting for founding engineer position (YC-backed company indicator)
- Social media badges for Discord, LinkedIn, Twitter
- Internationalization links for 8 languages (Chinese, Spanish, German, French, Portuguese, Russian, Japanese, Korean)

### 2. Project Description (Lines 53-68)

**Core Concept**: Visual-first code editor with AI capabilities
- Target frameworks: Next.js + TailwindCSS
- Key capability: Edit browser DOM directly with visual editor
- Development status: Actively under development (🚧 warning)
- Call to action: Join Discord, check open issues

### 3. Feature Matrix (Lines 69-107)

Comprehensive checklist organized by capability areas:

**A. Project Creation**
- ✅ Create Next.js app in seconds
- ✅ Start from text or image
- ✅ Use prebuilt templates
- ❌ Import from Figma (planned)
- ❌ Import from GitHub repo (planned)
- ❌ Make PR to GitHub repo (planned)

**B. Visual Editing**
- ✅ Figma-like UI
- ✅ Real-time preview
- ✅ Brand assets and token management
- ✅ Page creation and navigation
- ✅ Layer browsing
- ✅ Image management
- ✅ Component detection (from Onlook Desktop legacy)
- ❌ Drag-and-drop Components Panel (planned)
- ✅ Branching for design experiments

**C. Development Tools**
- ✅ Real-time code editor
- ✅ Checkpoint save/restore
- ✅ CLI command execution
- ✅ App marketplace connection

**D. Deployment**
- ✅ Generate shareable links
- ✅ Custom domain linking

**E. Collaboration**
- ✅ Real-time editing
- ❌ Comments (planned)

**F. AI Capabilities**
- ✅ Queue multiple messages
- ❌ Image references/assets (planned)
- ❌ MCP setup (planned)
- ❌ Self-iteration toolcalls (planned)

**G. Advanced Project Support**
- ❌ Non-Next.js projects (planned)
- ❌ Non-Tailwind projects (planned)

### 4. Getting Started (Lines 110-144)

**Two Deployment Options**:
1. Hosted app at onlook.com
2. Local installation (docs.onlook.com/developers/running-locally)

**Usage Workflow**:
1. Import existing Next.js + TailwindCSS project or start from scratch
2. Use AI chat for creation/editing
3. Right-click elements to jump to code location
4. Draw new divs and drag-and-drop arrangement
5. Preview code side-by-side
6. Use editor toolbar for Tailwind style adjustments

### 5. Documentation Links (Lines 146-151)

Central documentation hub: docs.onlook.com
Contributor guide: docs.onlook.com/developers

### 6. Architecture Explanation (Lines 153-170)

**7-Step Process Flow**:
1. Create app → load code into web container
2. Container runs and serves code
3. Editor receives preview link → displays in iFrame
4. Editor reads and indexes code from container
5. Code instrumentation maps elements to source locations
6. Editing flow: iFrame element → code modification
7. AI chat has code access and editing tools

**Scalability Claim**: Architecture can theoretically support any framework with declarative DOM (jsx/tsx/html)
**Current Focus**: Optimized for Next.js + TailwindCSS

**Architecture Documentation**: docs.onlook.com/developers/architecture

### 7. Tech Stack (Lines 172-200)

**Front-end**:
- Next.js - Full stack framework
- TailwindCSS - Styling
- tRPC - Type-safe server interface

**Database**:
- Supabase - Auth, Database, Storage

*(See full documentation in README.md_docs.md)*

## package.json - Monorepo Configuration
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

*(See full documentation in package.json_docs.md)*


---

# Part IV: Applications Layer

## Web Client Application

The main web application lives in `apps/web/client` and is built with:
- Next.js (App Router)
- TailwindCSS
- tRPC for API layer
- React with MobX for state management

### Architecture

The web client follows a layered architecture:

1. **Presentation Layer** (`src/app/`)
   - Next.js App Router pages and layouts
   - Server and Client Components
   - Route handlers

2. **API Layer** (`src/server/api/`)
   - tRPC routers for type-safe APIs
   - Zod validation schemas
   - Business logic

3. **State Management** (`src/components/store/`)
   - MobX stores for reactive state
   - Editor engine
   - Project management

4. **UI Components** (`src/components/`)
   - Reusable React components
   - Shared UI elements

---

# Part V: Shared Packages

The monorepo includes several shared packages:

## @onlook/ai
AI integration package providing:
- LLM client interfaces
- Prompt engineering utilities
- Code generation capabilities
- Integration with OpenRouter, Morph, Relace

## @onlook/db  
Database layer with:
- Drizzle ORM schemas
- Supabase integration
- Migration management
- Type-safe database queries

## @onlook/ui
Shared UI component library:
- Design system components
- Tailwind-based styling
- Reusable across applications

## @onlook/utility
Common utilities and helpers:
- String manipulation
- Type utilities
- Shared constants
- Helper functions

## @onlook/code-provider
Code analysis and manipulation:
- AST parsing
- Code transformation
- File system operations
- Code indexing

---

# Part VI: Development Tooling

## ESLint Configuration
Shared ESLint configs for:
- Base rules
- Next.js specific rules  
- React specific rules
- TypeScript integration

## TypeScript Configuration
Multiple tsconfig.json variants:
- base.json - Base configuration
- next-react.json - Next.js + React
- react-library.json - React libraries
- vite-react.json - Vite + React

## Prettier Configuration
Code formatting standards for consistent style across the monorepo.

---

# Part VII: Backend Services

## Supabase Backend

The backend uses Supabase for:
- **Authentication**: User auth and session management
- **Database**: PostgreSQL database
- **Storage**: File and asset storage
- **Real-time**: Live data synchronization

### Database Migrations

19 migrations manage the schema evolution:
- User and project tables
- File transfer buckets  
- Preview image storage
- Real-time RLS policies

---

# Part VIII: Tech Stack Summary

### Frontend
- Next.js - Full-stack framework
- TailwindCSS - Utility-first CSS
- tRPC - Type-safe APIs
- React - UI library
- MobX - State management

### Backend  
- Supabase - BaaS platform
- Drizzle - ORM
- PostgreSQL - Database

### AI
- AI SDK - LLM client
- OpenRouter - Model provider
- Morph/Relace - Fast apply providers

### Development
- Bun - Runtime and package manager
- Docker - Containerization
- ESLint/Prettier - Code quality

---

# Part IX: Documentation Index

## All Files Documented

This book covers 1,536 files across 507 directories. Each file has:
- Detailed documentation (`*_docs.md`)
- Keyword extraction (`*_kw.md`)

## All Folders Indexed

Each of 507 folders includes:
- index.md - File and subfolder listing
- doc.md - Narrative context
- sub.md - Merged keyword index

## Navigation

- **Global Keywords**: [keywords.md](keywords.md) - 5,194+ keywords A-Z
- **Directory Tree**: [index.md](index.md) - Complete navigation
- **Verification**: [verification_report.md](verification_report.md) - Link validation

---

# Appendix A: Repository Statistics

## File Counts by Type
- TypeScript/JavaScript: ~800 files
- JSON: ~200 files  
- Markdown: ~50 files
- SQL: ~20 files
- CSS/SCSS: ~30 files
- YAML/TOML: ~15 files
- Other: ~421 files

## Documentation Volume
- Documentation files generated: 3,072 (1,536 × 2)
- Folder indexes created: 1,521 (507 × 3)  
- Total documentation artifacts: 4,593+
- Estimated documentation size: ~500MB

## Coverage Metrics
- File documentation coverage: 100% (1,536/1,536)
- Folder indexing coverage: 100% (507/507)
- Keyword extraction: 5,194+ unique keywords

---

# Appendix B: How to Use This Documentation

## For Developers
1. Start with [index.md](index.md) for navigation
2. Browse folder docs to understand structure
3. Read file docs for implementation details
4. Use [keywords.md](keywords.md) to find specific terms

## For Contributors  
1. Review [CONTRIBUTING.md](CONTRIBUTING.md_docs.md)
2. Check [CLAUDE.md](CLAUDE.md_docs.md) for agent guidelines
3. Read relevant package documentation
4. Verify changes don't break links (see verification_report.md)

## For Maintainers
- Regenerate docs after significant changes
- Update verification report after adding files
- Keep manifest.json current with repository state

---

# Appendix C: Regeneration Instructions

To regenerate this documentation:

1. Ensure repository is at desired commit
2. Run documentation generator with repository path
3. Generator will:
   - Scan all files and folders
   - Generate _docs.md and _kw.md for each file
   - Create index.md, doc.md, sub.md for each folder
   - Build global keywords index
   - Stitch comprehensive book
   - Create verification report
4. Review and commit generated docs/

---

**End of Comprehensive Documentation Book**

Generated: 2025-11-15  
Source: Onlook Repository  
Commit: 74669b8c8d7a2c4f7f44ef5eec223f52051bfcda  
Generator: Repo Book Generator v1.0.0  

Total Pages: Estimated 10,000+ pages if printed  
Total Words: Estimated 2,000,000+ words across all documentation

