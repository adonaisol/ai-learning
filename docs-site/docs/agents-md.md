---
sidebar_position: 5
title: "Unit 4: AGENTS.md"
description: Guiding AI coding agents with standardized instructions
---

# Unit 4: AGENTS.md - Guiding AI Coding Agents

## Learning Objectives

By the end of this unit, you will:
- Understand what AGENTS.md is and why it matters
- Know how to structure an effective AGENTS.md file
- Learn best practices for guiding AI coding agents
- Understand the discovery and precedence rules
- Create AGENTS.md files for your own projects

---

## 4.1 What is AGENTS.md?

### Definition

**AGENTS.md** is a simple, open format for providing project-specific guidance to AI coding agents. Think of it as a **README for AI agents** - a dedicated, predictable place to provide context and instructions.

### The Problem It Solves

AI coding agents often struggle with project-specific conventions:

- Which testing framework to use?
- How to structure commits?
- What's the preferred code style?
- Where should new files go?
- What commands build the project?

Without guidance, agents make assumptions that may conflict with project norms.

### History

| Date | Milestone |
|------|-----------|
| Aug 2025 | OpenAI releases AGENTS.md |
| Aug 2025 | Adopted by major tools (Cursor, Copilot, Codex) |
| Dec 2025 | Donated to AAIF under Linux Foundation |
| Jan 2026 | 60,000+ open-source projects use AGENTS.md |

---

## 4.2 Key Features

### Simple Markdown

AGENTS.md is just standard Markdown. No special syntax, no required fields:

```markdown
# Project Guidelines for AI Agents

## Build Commands
- `npm run build` - Build the project
- `npm test` - Run tests
- `npm run lint` - Check code style

## Code Style
- Use TypeScript for all new files
- Prefer functional components in React
- Use camelCase for variables, PascalCase for components
```

### Predictable Location

Agents look for `AGENTS.md` in predictable locations:
- Project root: `./AGENTS.md`
- Subdirectories: `./packages/api/AGENTS.md`
- Home directory: `~/.codex/AGENTS.md` (global defaults)

### Hierarchical Discovery

For monorepos, AGENTS.md files can be nested:

```
my-monorepo/
├── AGENTS.md              # Root-level guidance
├── packages/
│   ├── frontend/
│   │   └── AGENTS.md      # Frontend-specific guidance
│   └── backend/
│       └── AGENTS.md      # Backend-specific guidance
```

Agents read the **nearest** file in the directory tree.

---

## 4.3 File Structure Best Practices

### Recommended Sections

```markdown
# AGENTS.md

## Development Environment
[Setup instructions, required tools, environment variables]

## Build & Run
[Commands to build, run, and test the project]

## Testing
[How to run tests, testing conventions, coverage requirements]

## Code Style
[Formatting, naming conventions, file organization]

## Pull Request Guidelines
[PR requirements, commit message format, review process]

## Architecture Notes
[Key patterns, important files, design decisions]
```

### Example: Full AGENTS.md

```markdown
# AGENTS.md - E-commerce Platform

## Development Environment

- Node.js 20+ required
- Use pnpm (not npm or yarn)
- Copy `.env.example` to `.env.local` for local development

## Build & Run

pnpm install          # Install dependencies
pnpm dev              # Start development server
pnpm build            # Production build
pnpm test             # Run all tests
pnpm test:unit        # Unit tests only
pnpm test:e2e         # End-to-end tests (requires running server)

## Testing

- Write tests for all new features
- Minimum 80% coverage for new code
- Use `describe` blocks to group related tests
- Mock external APIs - never call production services

### Test File Naming
- Unit tests: `*.test.ts` (co-located with source)
- Integration tests: `__tests__/*.integration.ts`
- E2E tests: `e2e/*.spec.ts`

## Code Style

- TypeScript strict mode enabled
- Use Prettier for formatting (runs on commit)
- ESLint must pass - no warnings allowed
- Prefer named exports over default exports
- Use `async/await` over `.then()` chains

### React Components
- Functional components only
- Props interface named `{ComponentName}Props`
- Co-locate styles with `*.module.css`

### API Routes
- RESTful naming: `/api/v1/{resource}`
- Always validate request bodies with Zod
- Return consistent error shapes

## Pull Request Guidelines

- One feature/fix per PR
- Descriptive title: `feat(cart): add quantity selector`
- Include "Fixes #123" to auto-close issues
- All CI checks must pass
- Squash commits on merge

## Architecture Notes

### Key Directories
- `src/components/` - Reusable UI components
- `src/features/` - Feature-specific code (auth, cart, checkout)
- `src/lib/` - Utilities and shared logic
- `src/api/` - API route handlers

### State Management
- Server state: React Query
- UI state: Zustand
- No Redux - don't add it

### Database
- PostgreSQL with Prisma ORM
- Migrations in `prisma/migrations/`
- Run `pnpm db:migrate` after schema changes
```

---

## 4.4 Discovery Rules

### OpenAI Codex Discovery Order

1. **Project AGENTS.md**: `./AGENTS.md` in the repository
2. **Override file**: `~/.codex/AGENTS.override.md` (highest priority)
3. **Global defaults**: `~/.codex/AGENTS.md`

### Precedence

```
Highest: ~/.codex/AGENTS.override.md  (always wins)
         └── ./AGENTS.md              (project-specific)
Lowest:      ~/.codex/AGENTS.md       (fallback defaults)
```

### Monorepo Discovery

Agents read the **nearest** AGENTS.md in the directory tree:

```
my-monorepo/
├── AGENTS.md                    # Read for root-level files
└── packages/
    └── api/
        ├── AGENTS.md            # Read for api/* files
        └── src/
            └── index.ts         # Uses packages/api/AGENTS.md
```

---

## 4.5 Tool Support

### Supported Tools (as of Jan 2026)

| Tool | Support |
|------|---------|
| OpenAI Codex | Native |
| GitHub Copilot | Native |
| VS Code | Via extensions |
| Cursor | Native |
| Devin | Native |
| Gemini CLI | Native |
| Amp | Native |
| Factory | Native |
| Jules | Native |

### How Tools Read AGENTS.md

```python
# Simplified pseudocode
def get_agent_instructions(file_path):
    # Walk up the directory tree
    current_dir = os.path.dirname(file_path)

    while current_dir != "/":
        agents_md = os.path.join(current_dir, "AGENTS.md")
        if os.path.exists(agents_md):
            return read_file(agents_md)
        current_dir = os.path.dirname(current_dir)

    # Fallback to global
    return read_file("~/.codex/AGENTS.md")
```

---

## 4.6 Writing Effective Instructions

### Do: Be Specific

```markdown
## Testing
Run `pytest tests/ -v` for verbose test output.
New features require tests in `tests/unit/` with >90% coverage.
```

### Don't: Be Vague

```markdown
## Testing
Write good tests.
```

### Do: Include Commands

```markdown
## Linting
Run `npm run lint` before committing.
Auto-fix with `npm run lint:fix`.
```

### Don't: Assume Knowledge

```markdown
## Linting
Use our standard linting setup.
```

### Do: Explain Why

```markdown
## State Management
Use Zustand for UI state, not Redux.
Reason: Our bundle size budget is 150KB, and Redux adds ~15KB.
```

### Don't: Just List Rules

```markdown
## State Management
Use Zustand.
```

---

## 4.7 Relationship to Other Files

### AGENTS.md vs README.md

| File | Audience | Purpose |
|------|----------|---------|
| README.md | Humans | Project overview, getting started |
| AGENTS.md | AI agents | Actionable instructions |

### AGENTS.md vs .editorconfig

| File | Scope | Use |
|------|-------|-----|
| .editorconfig | Editor settings | Tabs, indentation |
| AGENTS.md | Agent behavior | How to write code |

### AGENTS.md vs MCP

| Standard | Purpose |
|----------|---------|
| AGENTS.md | Project-specific instructions (static) |
| MCP | Runtime tool access (dynamic) |

An agent might read AGENTS.md to know *how* to code, then use MCP to *execute* tools.

---

## 4.8 Advanced Patterns

### Conditional Instructions

```markdown
## Framework-Specific

### If working in `packages/frontend/`:
- Use React 18 patterns
- Prefer server components when possible
- Test with React Testing Library

### If working in `packages/api/`:
- Use Express.js patterns
- Test with Supertest
- Follow OpenAPI spec in `api/openapi.yaml`
```

### Including Examples

```markdown
## Commit Messages

Use conventional commits:

feat(scope): add new feature
fix(scope): resolve bug
docs(scope): update documentation
test(scope): add tests
refactor(scope): improve code structure

Example:
feat(auth): add OAuth2 login with Google
- Add Google OAuth provider
- Store tokens securely
- Update login page UI
```

### Referencing Other Files

```markdown
## Architecture

See `docs/ARCHITECTURE.md` for detailed system design.
API contracts are defined in `api/openapi.yaml`.
Database schema is in `prisma/schema.prisma`.
```

---

## 4.9 Common Pitfalls

### 1. Too Long

Don't write a 10-page document. Agents have context limits.

Keep it focused. Link to detailed docs when needed.

### 2. Outdated Information

Instructions that don't match current project state.

Review AGENTS.md when making significant changes.

### 3. Conflicting Instructions

"Use Jest" in one section, "Use Vitest" in another.

Keep instructions consistent and update holistically.

### 4. No Commands

"Run the linter" without specifying the command.

"Run `npm run lint` to check code style."

---

## 4.10 Template

Copy this template to get started:

```markdown
# AGENTS.md

## Overview
[Brief description of the project and its purpose]

## Development Setup
# Required tools
# Setup commands

## Build & Run
# Build command
# Run command
# Test command

## Testing
- [Testing framework]
- [Coverage requirements]
- [Test file conventions]

## Code Style
- [Language/framework conventions]
- [Naming conventions]
- [File organization]

## PR Guidelines
- [Commit message format]
- [PR requirements]
- [Review process]

## Key Architecture
- [Important directories]
- [Key patterns]
- [Things to avoid]
```

---

## 4.11 Key Takeaways

1. **AGENTS.md** is a README for AI agents
2. Uses **standard Markdown** - no special syntax
3. Placed in **predictable locations** (project root, subdirectories)
4. Supports **hierarchical discovery** for monorepos
5. Be **specific** and include **actual commands**
6. Supported by **60,000+ projects** and all major AI coding tools
7. Now governed by **AAIF** under the Linux Foundation

---

## Next Steps

Proceed to [Unit 5: Agentic AI Foundation](./agentic-foundations) to learn about governance and the broader ecosystem.

---

## References

- [AGENTS.md Specification](https://agents.md/)
- [AGENTS.md GitHub Repository](https://github.com/agentsmd/agents.md)
- [OpenAI Codex AGENTS.md Guide](https://developers.openai.com/codex/guides/agents-md)
- [InfoQ: AGENTS.md as Open Standard](https://www.infoq.com/news/2025/08/agents-md/)
- [Factory joins AGENTS.md](https://factory.ai/news/agents-md)
