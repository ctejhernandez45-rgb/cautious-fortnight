# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**Repository:** `ctejhernandez45-rgb/cautious-fortnight`

This repository is newly initialized. As the project grows, update this file to reflect the actual codebase structure, conventions, and workflows.

---

## Project Structure

> Update this section as files and directories are added.

```
cautious-fortnight/
├── CLAUDE.md          # This file — AI assistant guidance
└── ...                # Add structure as the project evolves
```

---

## Development Workflow

### Branch Strategy

- All development happens on feature branches prefixed with `claude/`
- Branch naming: `claude/<short-description>-<session-id>`
- Never push directly to `main`/`master` without a pull request

### Common Commands

> Populate this section with commands specific to the tech stack once established.

```bash
# Example placeholders — replace with actual commands

# Install dependencies
# npm install  |  pip install -r requirements.txt  |  go mod tidy

# Run development server
# npm run dev  |  python app.py  |  go run .

# Run tests
# npm test  |  pytest  |  go test ./...

# Lint / format
# npm run lint  |  ruff check .  |  golangci-lint run
```

### Git Commit Conventions

- Use clear, imperative commit messages (e.g., `Add user authentication`, `Fix null pointer in parser`)
- Reference issue/PR numbers when relevant (e.g., `Fix login bug (#42)`)
- Keep commits focused — one logical change per commit
- Never use `--no-verify` to skip hooks unless explicitly instructed

### Pull Request Process

1. Create a feature branch from `main`
2. Make changes and commit with descriptive messages
3. Push with `git push -u origin <branch-name>`
4. Open a PR with a clear title and summary of changes
5. Ensure all CI checks pass before requesting review

---

## Code Conventions

> Add language/framework-specific conventions here as the stack is decided.

### General Principles

- Prefer clarity over cleverness
- Keep functions small and focused
- Avoid over-engineering — solve the current problem, not hypothetical future ones
- Write self-documenting code; add comments only where logic isn't self-evident
- Validate at system boundaries (user input, external APIs); trust internal code

### Security

- Never commit secrets, credentials, API keys, or `.env` files
- Sanitize all user-supplied input before use
- Avoid common vulnerabilities: SQL injection, XSS, command injection (OWASP Top 10)
- Use environment variables for configuration, not hardcoded values

---

## Testing

> Update this section with the actual test framework and conventions once chosen.

- Write tests for all new functionality
- Tests live alongside source code or in a dedicated `tests/` directory
- Aim for meaningful coverage — focus on edge cases and critical paths
- Tests must pass before merging any PR

---

## AI Assistant Guidelines

These rules apply specifically to Claude Code and other AI assistants working in this repository.

### What to Do

- **Read before editing**: Always read a file before modifying it
- **Minimal changes**: Only change what is necessary to complete the task
- **Verify before deleting**: If you find unexpected files or state, investigate before removing
- **Keep CLAUDE.md current**: Update this file when project structure, tools, or conventions change
- **Follow existing patterns**: Match the style and conventions already present in the codebase

### What to Avoid

- Do not add features, refactors, or "improvements" beyond what was requested
- Do not add docstrings, comments, or type annotations to code you didn't change
- Do not introduce backwards-compatibility shims or dead code
- Do not create new files unless strictly necessary
- Do not use destructive git commands (`reset --hard`, `push --force`, `clean -f`) without explicit user instruction
- Do not skip pre-commit hooks (`--no-verify`) unless the user explicitly asks
- Do not commit `.env` files or anything containing credentials

### Asking for Clarification

When a task is ambiguous or could have significant side-effects, ask the user to clarify before proceeding. It is better to pause and confirm than to take an irreversible action.

---

## Environment Notes

- **Platform:** Linux
- **Shell:** bash/zsh
- **Current date at last update:** 2026-03-11

---

## Updating This File

Whenever you (as an AI assistant) make significant changes to the project — new dependencies, new scripts, structural refactors, updated conventions — update the relevant sections of this file and commit the changes alongside your other work.
