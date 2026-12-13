# AGENTS.md

This file provides guidance for AI agents (Claude, Vibe Code, etc.) working in this repository.

## Context

### Repository Overview

A **TypeScript/JavaScript template repository** for modern web applications and libraries.

- **Version Manager**: mise (required)
- **Language**: TypeScript (ESM modules)
- **Runtime**: Node.js v22.16.0+, v24.0.0, or v26.0.0+
- **Package Manager**: pnpm
- **Container Runtime**: Podman (preferred) or Docker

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

# Install dependencies via mise
mise install

# Start development server
pnpm run dev
```

The application serves at http://localhost:3000.
RustFS dashboard runs at http://localhost:9001.

### Developer Commands

| Command | Description |
|---------|-------------|
| `mise install` | Install dependencies |
| `pnpm run dev` | Start development server |
| `pnpm run build` | Build for production |
| `pnpm run test` | Run tests |
| `pnpm run lint` | Run TypeScript type check and the linters |
| `pnpm run fix` | Auto-fix lint issues |
| `pnpm run clean` | Clean build artifacts and containers |
| `pnpm run refresh` | Full refresh: clean, upgrade dependencies, reinstall |

### Container Management

This project uses Podman/Docker:

```bash
# Start Podman daemon before development
podman machine start

# Start Podman containers
podman compose up

# Clean containers
podman compose down --rmi local --volumes --remove-orphans
```

### Troubleshooting
- **"pnpm not found"** - Run `mise install` to ensure pnpm is installed via mise.
- **"Node.js version mismatch"** - Check `engines.node` in package.json and use mise to install correct version.
- **"Podman daemon not running"** - Start with `podman machine start`.
- **"Lint errors"** - Run `pnpm run fix` to auto-fix, or manually fix remaining issues.

## Instructions

### General

- **Respect mise configuration** - Use `mise` commands for Node.js/pnpm management
- Before you push your code to the remote repository, verify the code with `pnpm run test` and `pnpm run lint`

### Coding

- Add unit tests for new functionality.
- Add Playwright E2E test for new pages and end-user features

### Git & GitHub

- Keep commits focused and atomic
- The changes for the following files should be committed separately:
    - The files specified as `linguist-generated` in .gitattributes
    - `**/AGENTS.md` and other AI prompt files/settings

### Documentation & Comments

- Correct or delete stale information in README.md, AGENTS.md, comments, and other documents
- Do not keep the old version information in the documents

## Resources

- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [ESLint Documentation](https://eslint.org/docs/latest/)
- [mise Documentation](https://mise.jdx.dev/)
- [pnpm Documentation](https://pnpm.io/)
- [Podman Documentation](https://docs.podman.io/)
