# CLAUDE.md

This file provides guidance to AI assistants (Claude, Copilot, etc.) working in this repository.

## Repository Overview

This is the `testrsapp` repository owned by `sarahama-hai`. The repository is currently being initialized. As the codebase grows, this file should be updated to reflect the actual structure, conventions, and workflows in place.

---

## Git Workflow

### Branching Strategy

- `main` — stable, production-ready code. Never commit directly to `main`.
- `develop` — integration branch for completed features (if used).
- `feature/<short-description>` — new features or enhancements.
- `fix/<short-description>` — bug fixes.
- `claude/<task-description>` — branches created by AI assistants for specific tasks.

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<optional scope>): <short summary>

[optional body]
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`.

Examples:
```
feat(auth): add JWT refresh token support
fix(api): handle null response from upstream service
docs: update CLAUDE.md with project structure
```

### Pull Requests

- Always open a PR to merge into `main` (or `develop`).
- Include a clear description of what changed and why.
- Link related issues when applicable.
- Do not merge your own PRs without review.

---

## Development Setup

> Update this section once the stack is decided.

### Prerequisites

- Node.js (version TBD) — or the relevant runtime for this project.
- Package manager: `npm` / `yarn` / `pnpm` (TBD).
- Any required environment variables (see `.env.example` once created).

### Getting Started

```bash
# Clone the repo
git clone https://github.com/sarahama-hai/testrsapp.git
cd testrsapp

# Install dependencies
npm install

# Copy environment template and fill in values
cp .env.example .env

# Start the development server
npm run dev
```

---

## Project Structure

> Update this section as the project is built out.

```
testrsapp/
├── CLAUDE.md          # This file
├── README.md          # Human-facing documentation
├── .env.example       # Environment variable template
├── package.json       # Project metadata and scripts
├── src/               # Application source code
│   ├── index.ts       # Entry point
│   ├── routes/        # HTTP route handlers
│   ├── services/      # Business logic
│   ├── models/        # Data models / schemas
│   └── utils/         # Shared utilities
├── tests/             # Test files (mirror src/ structure)
└── .github/
    └── workflows/     # CI/CD pipelines
```

---

## Key Commands

> Fill in once `package.json` is established.

| Command           | Description                        |
|-------------------|------------------------------------|
| `npm run dev`     | Start development server           |
| `npm run build`   | Compile / bundle for production    |
| `npm test`        | Run the full test suite            |
| `npm run lint`    | Run linter                         |
| `npm run format`  | Auto-format code                   |

---

## Code Conventions

### General

- Prefer explicit, readable code over clever one-liners.
- Functions should do one thing. Keep them short.
- Avoid commented-out code — delete it; git history preserves it.
- Do not add speculative abstractions or over-engineer for hypothetical future needs.

### Naming

- Variables and functions: `camelCase`
- Classes and types: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Files: `kebab-case` (e.g., `user-service.ts`)

### Error Handling

- Validate input at system boundaries (API endpoints, CLI args).
- Do not add defensive checks for internal invariants that cannot be violated.
- Propagate errors with meaningful context; avoid swallowing exceptions silently.

### Testing

- Place tests alongside source files or in a top-level `tests/` directory mirroring `src/`.
- Name test files `*.test.ts` (or `*.spec.ts`).
- Aim for high coverage on business logic; unit-test pure functions, integration-test I/O boundaries.
- Do not mock what you don't own unnecessarily.

---

## Environment Variables

- Never commit secrets or `.env` files.
- Maintain a `.env.example` with placeholder values and comments for every required variable.
- Document all variables in this section once established.

---

## CI / CD

> Update once GitHub Actions workflows are added.

Expected pipeline stages:
1. **Lint** — enforce code style.
2. **Type-check** — catch type errors at compile time (if using TypeScript).
3. **Test** — run the full test suite.
4. **Build** — verify the project compiles cleanly.
5. **Deploy** — deploy to staging/production (on merge to `main`).

---

## AI Assistant Instructions

When working in this repository as an AI assistant, follow these rules:

1. **Read before editing.** Always read existing files before modifying them.
2. **Minimal changes.** Only change what is necessary to complete the task. Do not refactor unrelated code.
3. **No speculative features.** Do not add functionality that was not requested.
4. **No secrets.** Never commit API keys, passwords, or tokens.
5. **Conventional commits.** Use the commit message format described above.
6. **Branch discipline.** Develop on the designated feature branch; never push directly to `main`.
7. **Update this file.** When you add a significant new component, pattern, or workflow, update `CLAUDE.md` accordingly.
8. **Ask when uncertain.** If the task is ambiguous or a change could have broad impact, surface it to the user before proceeding.
