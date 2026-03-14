# CLAUDE.md — Life Planner

This file provides context for AI assistants working on the Life Planner project.

## Project Overview

Life Planner is a personal planning and productivity application. The repository is in its initial setup phase.

## Repository Structure

```
lifeplanner/
├── CLAUDE.md          # AI assistant guidance (this file)
```

> This file will be updated as the project grows. When adding new top-level directories or significantly changing the architecture, update this document.

## Development Workflow

### Getting Started

1. Clone the repository
2. Check out your feature branch
3. Install dependencies (once a package manager is configured)

### Branch Conventions

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-generated branches: `claude/<description>-<session-id>`

### Commit Messages

- Use imperative mood: "Add feature" not "Added feature"
- Keep the subject line under 72 characters
- Reference issue numbers where applicable

### Code Quality

- Run linting and tests before committing
- Do not commit secrets, credentials, or `.env` files
- Keep functions small and focused

## Key Conventions

### General Principles

- Prefer simplicity over cleverness
- Write self-documenting code; add comments only where intent isn't obvious
- Follow the existing patterns in the codebase when adding new code
- Avoid premature abstraction — duplicate code is acceptable until a clear pattern emerges

### File Organization

- Group related files by feature/domain rather than by file type
- Keep test files co-located with the code they test, or in a parallel `tests/` directory
- Configuration files belong in the project root

## Testing

> Testing framework and conventions will be documented once established.

- All new features should include tests
- Tests should be deterministic and not depend on external services
- Prefer unit tests for business logic; use integration tests for workflows

## Environment & Configuration

- Environment-specific configuration should use environment variables
- Never commit `.env` files — use `.env.example` as a template
- Document all required environment variables in `.env.example`

## Useful Commands

> Commands will be added as the project build system is configured.

## Notes for AI Assistants

- Read this file at the start of every session
- Do not create files unless necessary — prefer editing existing ones
- Run tests after making changes to verify nothing is broken
- When unsure about a convention, follow the patterns already present in the codebase
- Keep changes minimal and focused on the task at hand
