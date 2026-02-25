# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

**Name:** Switch
**Repository:** `seitzsamuel-lang/Switch`
**Status:** Early initialization — project structure and tech stack are not yet defined.

The project is currently a blank slate. When a tech stack, language, or framework is chosen, update this file to reflect the actual development conventions.

---

## Repository Structure

```
Switch/
├── README.md       # Project title placeholder
└── CLAUDE.md       # This file
```

As the project grows, update this section with an accurate directory map and descriptions.

---

## Git Workflow

### Branch Naming

- **Main branch:** `master`
- **Claude Code branches:** `claude/<session-id>` (e.g., `claude/claude-md-mm22ch224soo4l7n-mFI2Z`)
- Feature branches should follow: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`

### Commit Conventions

- Commits are **SSH-signed** automatically (key: `/home/claude/.ssh/commit_signing_key.pub`)
- Write clear, imperative commit messages (e.g., "Add user authentication module")
- Keep commits focused and atomic
- Never use `--no-verify` or `--no-gpg-sign` to bypass signing

### Push Rules

- Always push with: `git push -u origin <branch-name>`
- Claude Code branches **must** follow the `claude/` prefix convention
- **Never** force-push to `master`
- On network failure, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

### Pull Request Workflow

1. Develop on a feature or `claude/` branch
2. Commit changes with descriptive messages
3. Push branch to origin
4. Open a PR targeting `master`

---

## Development Guidelines

### General Principles

- **Keep it simple.** Avoid over-engineering. Only implement what is asked.
- **Don't add unrequested features**, refactoring, extra error handling, or speculative abstractions.
- **Read before editing.** Understand existing code before modifying it.
- **Prefer editing over creating.** Modify existing files instead of creating new ones unless necessary.
- **No dead code.** Don't leave unused variables, imports, or commented-out blocks.

### Code Quality

- Write secure code. Avoid OWASP Top 10 vulnerabilities (XSS, SQL injection, command injection, etc.)
- Validate only at system boundaries (user input, external APIs); trust internal logic.
- Don't add comments or docstrings to code you didn't change.
- Only add comments where logic is non-obvious.

### Environment & Setup

No specific environment requirements exist yet. When they are established, document them here:

```
# Example (update when applicable):
# Language version: Node.js 20.x / Python 3.12 / Rust 1.78
# Install dependencies: npm install / pip install -r requirements.txt / cargo build
# Run tests: npm test / pytest / cargo test
# Run linter: npm run lint / ruff check . / cargo clippy
```

---

## For AI Assistants

### When Analyzing This Repo

- The project is in its infancy — no source code, dependencies, or build system exist yet.
- Confirm the desired tech stack with the user before making structural decisions.
- Update this CLAUDE.md whenever meaningful conventions are established.

### When Implementing Changes

1. Work on the designated branch (check task instructions for the exact branch name).
2. Use the `TodoWrite` tool to track multi-step tasks.
3. Commit and push when implementation is complete.
4. Never commit sensitive files (`.env`, credentials, private keys).
5. Don't create documentation files unless explicitly requested.

### Risky Actions — Always Confirm First

- Deleting files or branches
- Force-pushing
- Modifying CI/CD pipelines
- Pushing to `master` directly
- Actions visible to others (PRs, issue comments, external service calls)

---

## Updating This File

Keep CLAUDE.md current as the project evolves. Update relevant sections when:

- A tech stack or language is chosen
- Build/test commands are established
- Linting or formatting tools are added
- CI/CD is configured
- New conventions are agreed upon
