# AGENTS.md

This file provides guidance for AI agents (Claude, Vibe Code, etc.) working in this repository.

## Context

### Local Development Environment

#### Prerequisites

Ensure these are installed before development:

- [mise](https://mise.jdx.dev) - for Node.js/pnpm version management
- [Podman](https://podman.io) or Docker - container runtime
- Git

#### Setup

```bash
# Clone and enter repository
cd /path/to/repository

# Copy example environment file
cp .env.example .env

# Install the tools and dependencies
mise install
mise exec -- pnpm install

# Start development servers, including the application server and containers (database and object storage)
mise exec -- pnpm run dev
```

The application serves at http://localhost:4321.
RustFS dashboard runs at http://localhost:9001.

#### Using commands installed via mise

The commands installed via mise, such as `node` and `pnpm`, may need `mise exec -- ` prefix.

```bash
# Fail
$ pnpm run lint

# Success
$ mise exec -- pnpm run lint
```

## Instructions

### General

- Before you commit, run the following commands for the every commit:
  - `pnpm run fix` to auto-fix the lint error
  - `pnpm run format` to format the code
  - `pnpm run lint` to detect lint errors. Fix them before you commit.

### Coding

- Add unit tests for new functionality.
- Add Playwright E2E test for new pages and end-user features
- Add visual regression test with Playwright for new pages

### Git & GitHub

- Separate commits by the work steps
- The changes for the following files should be committed separately:
  - The files specified as `linguist-generated` in .gitattributes
  - `**/AGENTS.md` and other AI prompt files/settings
  - document files

### Documentation & Comments

Follow the instructions below for the README.md, AGENTS.md, comments, and other documents and prompts:

- Correct or delete stale information
- Do not keep the old version information in the documents
- Avoid overly verbose descriptions or unnecessary details.

## Resources

- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [ESLint Documentation](https://eslint.org/docs/latest/)
- [mise Documentation](https://mise.jdx.dev/)
- [pnpm Documentation](https://pnpm.io/)
- [Podman Documentation](https://docs.podman.io/)
