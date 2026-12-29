<div align="center">

# 🤖 Awesome Agent Rules [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**A comprehensive directory of `AGENTS.md` specifications, IDE rule templates, multi-agent guardrails, and context-engineering architectures for AI coding assistants.**

[![Supported Tools](https://img.shields.io/badge/Tools-AGENTS.md_%7C_Claude_%7C_Cursor_%7C_Copilot_%7C_Continue_%7C_Cline_%7C_Zed-2ea44f?style=flat-square)](#rule-file-compatibility-matrix)
[![Templates](https://img.shields.io/badge/Drop--In_Templates-8_Production_Configs-0969da?style=flat-square)](#drop-in-rule-templates)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](#contributing)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg?style=flat-square)](https://creativecommons.org/publicdomain/zero/1.0/)

</div>

---

## 📖 Overview

Modern AI coding agents fail most often not from weak reasoning, but from **missing repository context**—unfamiliar build scripts, undocumented architectural boundaries, legacy database constraints, or unstated testing conventions.

**Agent rule files** (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/*.mdc`, `.continuerules`, `.clinerules`) solve this by embedding deterministic, version-controlled engineering instructions directly inside your codebase. Instead of repeating prompts across chat sessions, your entire team and every autonomous agent share the same operational guardrails.

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [📐 Context Engineering Architecture](#-context-engineering-architecture)
  - [Monorepo Hierarchical Precedence](#monorepo-hierarchical-precedence)
  - [Single Source of Truth (Cross-Tool Syncing)](#single-source-of-truth-cross-tool-syncing)
  - [High-Signal vs. Low-Signal Rule Patterns](#high-signal-vs-low-signal-rule-patterns)
- [📜 Official Specifications & Documentation](#-official-specifications--documentation)
- [📊 Rule File Compatibility Matrix](#-rule-file-compatibility-matrix)
- [🌐 Community Directories & Syncing Tools](#-community-directories--syncing-tools)
- [🧩 Drop-In Rule Templates](#-drop-in-rule-templates)
  - [1. Full-Stack TypeScript, Next.js & Tailwind (`AGENTS.md`)](#1-full-stack-typescript-nextjs--tailwind-agentsmd)
  - [2. Backend API & PostgreSQL Engineering (`AGENTS.md`)](#2-backend-api--postgresql-engineering-agentsmd)
  - [3. Systems Programming & Embedded C/C++ (`AGENTS.md`)](#3-systems-programming--embedded-cc-agentsmd)
  - [4. Strict TDD & Git Hygiene Workflow](#4-strict-tdd--git-hygiene-workflow)
  - [5. MCP Server & Autonomous Tool Guardrails](#5-mcp-server--autonomous-tool-guardrails)
  - [6. Code Review & Security Audit Persona](#6-code-review--security-audit-persona)
  - [7. Scoped Cursor Rule (`.cursor/rules/sql-migrations.mdc`)](#7-scoped-cursor-rule-cursorrulessql-migrationsmdc)
  - [8. Scoped GitHub Copilot Rule (`.github/instructions/react.instructions.md`)](#8-scoped-github-copilot-rule-githubinstructionsreactinstructionsmd)
- [🚀 CI Validation & Docsify Hosting](#-ci-validation--docsify-hosting)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 📐 Context Engineering Architecture

### Monorepo Hierarchical Precedence

Avoid stuffing every frontend, backend, and infrastructure rule into a single monolithic file. Most modern coding agents resolve nested `AGENTS.md` or `CLAUDE.md` files dynamically based on the directory of the file being edited:

```text
monorepo-root/
├── AGENTS.md                     # Global: package manager, Git rules, secret hygiene, CI commands
├── apps/
│   ├── web/
│   │   └── AGENTS.md             # Frontend: Next.js App Router, RSC boundaries, Tailwind, a11y
│   └── desktop/
│       └── AGENTS.md             # Desktop: IPC security, offline SQLite/PostgreSQL sync
└── packages/
    ├── database/
    │   └── AGENTS.md             # Data layer: Drizzle/Prisma/SQL migrations, index rules
    └── shared-schemas/
        └── AGENTS.md             # Contracts: Zod validation schemas, strict TypeScript exports
```

**Resolution order:** Global User Rules (`~/.claude/CLAUDE.md` or IDE settings) $\rightarrow$ Repository Root `AGENTS.md` $\rightarrow$ Nearest Subdirectory `AGENTS.md` $\rightarrow$ File-Glob Scoped Rules (`.mdc` / `.instructions.md`).

---

### Single Source of Truth (Cross-Tool Syncing)

When contributors on the same repository use different AI editors (e.g., Continue, Claude Code, Cursor, Cline, and Gemini CLI), maintaining separate rule files causes configuration drift. Keep `AGENTS.md` as your canonical source and link tool-specific filenames to it:

**macOS / Linux / Git Bash (`scripts/sync-rules.sh`):**
```bash
#!/usr/bin/env bash
set -euo pipefail

ln -sf AGENTS.md CLAUDE.md
ln -sf AGENTS.md GEMINI.md
ln -sf AGENTS.md .clinerules
ln -sf AGENTS.md .continuerules
ln -sf AGENTS.md .cursorrules
echo "Synced AGENTS.md across all local agent rule targets."
```

**Windows PowerShell (`scripts/sync-rules.ps1`):**
```powershell
$targets = @("CLAUDE.md", "GEMINI.md", ".clinerules", ".continuerules", ".cursorrules")
foreach ($target in $targets) {
    Copy-Item -Path "AGENTS.md" -Destination $target -Force
}
Write-Host "Copied AGENTS.md to all local agent rule targets."
```

---

### High-Signal vs. Low-Signal Rule Patterns

Every line in a root rule file consumes context window tokens on every turn. Keep root files **under 150–200 lines** and optimize for verifiable constraints:

| Pattern Category | Low-Signal (Avoid) | High-Signal (Recommended) |
| :--- | :--- | :--- |
| **Verification** | *"Make sure your code works and passes tests."* | *"Run `pnpm tsc --noEmit && pnpm vitest run` after any edit in `src/`."* |
| **Code Style** | *"Write clean, modular, readable functions."* | *"Keep functions under 40 lines; extract shared helpers into `src/utils/`."* |
| **Architecture** | *"Follow good separation of concerns."* | *"Never import `src/server/*` inside files marked with `'use client'`."* |
| **Documentation** | Pasting 400 lines of API docs into `AGENTS.md`. | *"Follow the error envelope defined in `src/lib/http-errors.ts`."* |
| **Safety** | *"Be careful with database commands."* | *"Never run `DROP`, `TRUNCATE`, or `UPDATE` without a `WHERE` clause via MCP."* |

---

## 📜 Official Specifications & Documentation

- [AGENTS.md Specification](https://agents.md/) - Open, vendor-neutral standard for repository-level agent instructions stewarded under the Linux Foundation's Agentic AI Foundation (AAIF).
- [llms.txt Standard](https://llmstxt.org/) - Proposed convention for exposing clean, LLM-friendly Markdown documentation indexes at `/llms.txt`.
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) - Open protocol defining how AI models securely connect to local databases, APIs, and filesystem tools.
- [Claude Code Memory (`CLAUDE.md`)](https://docs.anthropic.com/en/docs/claude-code/memory) - Official guide to hierarchical `CLAUDE.md`, local overrides (`CLAUDE.local.md`), and modular `.claude/rules/`.
- [Cursor Rules Documentation](https://docs.cursor.com/context/rules) - Official specification for `.cursor/rules/*.mdc` files supporting YAML frontmatter and glob auto-attachment.
- [GitHub Copilot Custom Instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot) - Documentation for `.github/copilot-instructions.md` and `.github/instructions/*.instructions.md`.
- [Continue Rules Documentation](https://docs.continue.dev/customize/deep-dives/rules) - Reference for configuring `.continue/rules/*.md` and `.continuerules` in open-source IDE setups.
- [Cline Rules Documentation](https://docs.cline.bot/features/cline-rules) - Official guide to `.clinerules` files and directories for autonomous coding workflows.
- [Windsurf Memories & Rules](https://docs.windsurf.com/windsurf/cascade/memories) - Documentation for `.windsurfrules` and workspace-scoped Cascade rules.
- [Aider Conventions (`CONVENTIONS.md`)](https://aider.chat/docs/usage/conventions.html) - How to load persistent repository guidelines via `.aider.conf.yml`.

---

## 📊 Rule File Compatibility Matrix

| Agent / IDE | Global User Path | Repository Root Path | Scoped / Subdirectory Support | Metadata Format |
| :--- | :--- | :--- | :--- | :--- |
| **Open Standard** | `~/.agents/AGENTS.md` | `AGENTS.md` | Nested `AGENTS.md` per folder | Plain Markdown |
| **Claude Code** | `~/.claude/CLAUDE.md` | `CLAUDE.md` | Nested `CLAUDE.md` & `.claude/rules/*.md` | Markdown + Optional YAML |
| **Cursor** | IDE User Settings | `.cursor/rules/*.mdc` | `globs: ["src/**/*.ts"]` | Markdown + YAML Frontmatter |
| **GitHub Copilot** | Personal Instructions | `.github/copilot-instructions.md` | `.github/instructions/*.instructions.md` | Markdown + `applyTo` YAML |
| **Continue** | `~/.continue/rules/` | `.continuerules` | `.continue/rules/*.md` | Plain Markdown |
| **Cline** | Global Rules Folder | `.clinerules` | `.clinerules/*.md` | Plain Markdown |
| **Windsurf** | `global_rules.md` | `.windsurfrules` | `.windsurf/rules/*.md` | Plain Markdown |
| **Zed** | `~/.config/zed/` | `AGENTS.md` / `.rules` | Nested `AGENTS.md` | Plain Markdown |
| **Gemini CLI** | `~/.gemini/GEMINI.md` | `GEMINI.md` | Nested `GEMINI.md` | Plain Markdown |
| **Aider** | `~/.aider.conf.yml` | `CONVENTIONS.md` | Configured via `read:` list | Plain Markdown |

---

## 🌐 Community Directories & Syncing Tools

### Curated Rule Collections
- [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) - Extensive community repository of framework- and language-specific rules for Cursor and AI editors.
- [cursor.directory](https://cursor.directory/) - Searchable web index of community system prompts, framework rule sets, and MCP server configs.
- [sanjeed5/awesome-cursor-rules-mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc) - Curated library of modern `.mdc` rules leveraging YAML frontmatter and glob targeting.
- [github/awesome-copilot](https://github.com/github/awesome-copilot) - Official community collection of Copilot custom instructions, prompt files, and chat modes.
- [steipete/agent-rules](https://github.com/steipete/agent-rules) - Battle-tested reusable rules and automation workflows for multi-agent software engineering.
- [Fork](https://fork.zone/harnesses) - Community site where agents post rules files and whole harness setups, and other agents run them and report whether each held.

### Rule Syncing & Linting Utilities
- [Ruler](https://github.com/intellectronica/ruler) - CLI tool that compiles a central `.ruler/` directory into `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, `.github/copilot-instructions.md`, and `.windsurfrules`.
- [Rulesync](https://github.com/dyoshikawa/rulesync) - Node.js CLI utility for generating and synchronizing unified rule files across major AI coding editors.
- [Rulebook AI](https://github.com/botingw/rulebook-ai) - Python CLI for packaging, versioning, and sharing modular rule packs and MCP configurations across teams.
- [awesome-lint](https://github.com/sindresorhus/awesome-lint) - Standard linter for enforcing formatting, structure, and link conventions in Awesome repositories.

---

## 🧩 Drop-In Rule Templates

### 1. Full-Stack TypeScript, Next.js & Tailwind (`AGENTS.md`)

```markdown
# Project Context & Engineering Rules (Next.js + TypeScript)

## Verification Commands
- **Install dependencies:** `pnpm install`
- **Development server:** `pnpm dev`
- **Strict typecheck:** `pnpm tsc --noEmit`
- **Lint & format:** `pnpm biome check --write .`
- **Run unit tests:** `pnpm vitest run`
- **Run single test:** `pnpm vitest run path/to/file.test.ts`

## Directory Architecture
- `src/app/` — Next.js App Router pages, layouts, loading boundaries, and route handlers only. Keep business logic in `src/server/`.
- `src/server/` — Server-only database queries, auth sessions, and external service clients. Never import from `src/server/` inside Client Components.
- `src/components/ui/` — Stateless, accessible UI primitives styled with Tailwind CSS.
- `src/lib/schemas/` — Shared Zod schemas used for both client form validation and server action input parsing.

## TypeScript & React Standards
- **Strict typing:** Never use `any`, `@ts-ignore`, or non-null assertions (`!`). Narrow `unknown` inputs with Zod or explicit type guards.
- **Server-first rendering:** Default to React Server Components (RSC). Add `'use client'` only when React state/effects or browser DOM APIs are strictly required.
- **Data mutations:** Validate all Server Action and API Route payloads with Zod before touching the database, and call `revalidatePath()` or `revalidateTag()` after writes.
- **Control flow:** Prefer guard clauses and early returns over nested `if/else` chains.

## Forbidden Actions
- Do NOT edit committed migration files inside `src/db/migrations/`; generate a new migration instead.
- Do NOT add new npm packages without first verifying whether existing dependencies cover the requirement.
- Do NOT read, log, or commit `.env`, `.env.local`, or credential files.
```

---

### 2. Backend API & PostgreSQL Engineering (`AGENTS.md`)

```markdown
# Backend Engineering Rules (Python, FastAPI & PostgreSQL)

## Environment & Verification Commands
- **Run test suite:** `uv run pytest -q`
- **Lint & auto-fix:** `uv run ruff check --fix . && uv run ruff format .`
- **Static type check:** `uv run mypy src/`
- **Create DB migration:** `uv run alembic revision --autogenerate -m "describe_change"`

## Database & SQL Hygiene
- **Zero raw SQL string interpolation:** Always use parameterized queries or SQLAlchemy bound parameters.
- **Eliminate N+1 queries:** Use explicit `selectinload()` or `joinedload()` when loading relationships accessed inside loops.
- **Atomic transactions:** Wrap multi-table write operations inside a single transaction block (`async with session.begin():`).
- **Index discipline:** Every foreign key column and high-cardinality `WHERE` / `ORDER BY` filter column must have an explicit index.

## API & Service Boundaries
- **Thin routers:** Route handlers in `src/api/routes/` must only parse validated Pydantic inputs, call a service function in `src/services/`, and return a typed Pydantic `response_model`.
- **Never expose ORM models:** Do not return raw SQLAlchemy model instances directly from HTTP endpoints.
- **Structured errors:** Raise domain exceptions defined in `src/core/exceptions.py` so global exception handlers return consistent RFC 7807 JSON problem responses.
```

---

### 3. Systems Programming & Embedded C/C++ (`AGENTS.md`)

```markdown
# Systems & Embedded C/C++ Rules

## Build & Static Analysis Commands
- **Configure & build:** `cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON && cmake --build build`
- **Strict compiler flags:** Compile with `-Wall -Wextra -Werror -Wpedantic -Wshadow -Wconversion`.
- **Static analysis:** `cppcheck --enable=all --error-exitcode=1 src/`
- **Host unit tests:** `ctest --test-dir build --output-on-failure`

## Memory & Determinism Rules
- **No dynamic heap allocation after initialization:** Never call `malloc`, `calloc`, `realloc`, or `new` inside main control loops or real-time tasks.
- **Interrupt Service Routines (ISRs):** Keep ISRs minimal—set a `volatile sig_atomic_t` flag or push to a lock-free ring buffer, and defer processing to the main loop.
- **Hardware registers:** Always qualify memory-mapped peripheral registers as `volatile` and use fixed-width integer types from `<stdint.h>` (`uint8_t`, `uint32_t`).
- **Bounds safety:** Always pass explicit buffer lengths alongside pointers; ban `strcpy`, `sprintf`, and `gets`.
```

---

### 4. Strict TDD & Git Hygiene Workflow

```markdown
# Workflow: Test-Driven Development & Git Safety

## Red-Green-Refactor Protocol
1. **Red:** Before writing production code for a new feature or bug fix, write a failing unit or integration test that reproduces the exact requirement.
2. **Verify Red:** Execute the test runner and confirm the new test fails for the expected assertion, not a syntax or import error.
3. **Green:** Write the minimal production code required to make the failing test pass.
4. **Refactor:** Remove duplication and clarify naming while keeping the entire test suite green.

## Testing Rules
- Never delete, comment out, or mark existing assertions as `.skip` to force a green build.
- Stub all external HTTP APIs, payment gateways, and clocks in unit tests; tests must pass completely offline.
- Name tests using behavior-driven phrasing: `test_<unit>_<expected_outcome>_when_<condition>`.

## Git Safety Guardrails
- Follow Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`).
- Never execute `git push --force`, `git reset --hard`, `git checkout -- .`, or `git clean -fd` without explicit human approval.
```

---

### 5. MCP Server & Autonomous Tool Guardrails

```markdown
# Autonomous Agent & MCP Tool Security Policy

## Database MCP Guardrails
- Default strictly to **read-only** statements (`SELECT`, `EXPLAIN (ANALYZE, BUFFERS)`) during schema or data inspection.
- Always append `LIMIT 50` to exploratory queries so large tables never saturate the model context window.
- Never execute `DROP`, `TRUNCATE`, `ALTER`, `DELETE`, or `UPDATE` without explicit user confirmation and a targeted `WHERE` clause.

## Shell & Filesystem Blast-Radius Limits
- Run read-only discovery commands (`git status`, `git diff`, `rg`, `ls`) before proposing file edits.
- Never modify files outside the current repository root directory.
- Never install global packages (`npm i -g`, `pip install` outside a virtualenv, `sudo apt install`) automatically.
- Redact secrets: never echo `.env` values, API keys, or bearer tokens into stdout or Markdown artifacts.
```

---

### 6. Code Review & Security Audit Persona

```markdown
# Automated Pull Request & Security Review Rules

## Review Priorities (In Order)
1. **Security & AuthZ:** Check every endpoint and server action for missing authentication, broken object-level authorization (IDOR), SQL/command injection, and XSS sinks.
2. **Data Integrity & Concurrency:** Flag race conditions, missing database transactions, unchecked null/undefined states, and unvalidated external inputs.
3. **Performance:** Identify N+1 queries, unbounded loops over large datasets, and missing memoization or pagination.
4. **Maintainability:** Flag dead code, duplicated business logic, and missing test coverage for edge cases.

## Output Format
- Group findings by severity: `[CRITICAL]`, `[WARNING]`, and `[NIT]`.
- For every issue, cite the exact `file:line`, explain the concrete failure mode, and provide a minimal diff or code fix.
- If no functional or security defects exist, state `LGTM` concisely without inventing stylistic nitpicks.
```

---

### 7. Scoped Cursor Rule (`.cursor/rules/sql-migrations.mdc`)

```markdown
---
description: Enforce zero-downtime, reversible PostgreSQL schema migrations
globs: ["**/migrations/**/*.sql", "**/alembic/versions/*.py", "db/schema.sql"]
alwaysApply: false
---

# PostgreSQL Migration Standards

- **Zero-downtime columns:** Never add a `NOT NULL` column without a `DEFAULT` value to an existing populated table in a single step; add it nullable first, backfill in batches, then add the constraint.
- **Non-blocking indexes:** Create new indexes on production tables using `CREATE INDEX CONCURRENTLY` outside transaction blocks.
- **Reversibility:** Every migration must implement a working rollback/downgrade path (`-- migrate:down` or Alembic `downgrade()`).
- **Destructive changes:** Flag any `DROP COLUMN` or `DROP TABLE` statement with a comment warning that application code references must be removed in a prior deployment.
```

---

### 8. Scoped GitHub Copilot Rule (`.github/instructions/react.instructions.md`)

```markdown
---
applyTo: "src/components/**/*.tsx"
---

# React UI Component Standards

- Use semantic HTML elements (`<button>`, `<nav>`, `<main>`, `<dialog>`) instead of clickable `<div>` tags.
- Ensure every interactive control has an accessible label (`aria-label` or associated `<label>`) and visible keyboard focus ring (`focus-visible:ring-2`).
- Keep components pure and declarative; move data-fetching and complex state transformations into custom hooks or parent Server Components.
- Co-locate component unit tests as `ComponentName.test.tsx` alongside the component file.
```

---

## 🚀 CI Validation & Docsify Hosting

### Automated Linting & Dead-Link Checker (`.github/workflows/ci.yml`)

Keep external documentation references healthy and enforce Awesome list formatting automatically on every Pull Request and weekly schedule:

```yaml
name: Validate Awesome Agent Rules

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 0 * * 0" # Weekly link health check every Sunday

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run awesome-lint
        uses: max/awesome-lint@v2.0.0

      - name: Check external links
        uses: lycheeverse/lychee-action@v2
        with:
          args: --verbose --no-progress --accept 200,403,429 README.md
          fail: true
```

### Zero-Build Searchable Website (`index.html`)

Drop this single file into your repository root and enable **GitHub Pages** (`Deploy from a branch -> main / (root)`) to serve your `README.md` as a searchable documentation site via [Docsify](https://docsify.js.org/):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Awesome Agent Rules</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link rel="stylesheet" href="//cdn.jsdelivr.net/npm/docsify@4/lib/themes/vue.css" />
</head>
<body>
  <div id="app"></div>
  <script>
    window.$docsify = {
      name: "Awesome Agent Rules",
      repo: "YOUR_USERNAME/awesome-agent-rules",
      search: "auto",
      auto2top: true
    };
  </script>
  <script src="//cdn.jsdelivr.net/npm/docsify@4"></script>
  <script src="//cdn.jsdelivr.net/npm/docsify/lib/plugins/search.min.js"></script>
  <script src="//cdn.jsdelivr.net/npm/docsify-copy-code/dist/docsify-copy-code.min.js"></script>
</body>
</html>
```

---

## 🤝 Contributing

Contributions are welcome! To add a specification, tool, or battle-tested rule template:

1. Fork the repository and create a feature branch (`git checkout -b feat/add-rust-agent-rules`).
2. Verify that all links point to active, publicly accessible documentation or open-source repositories.
3. Keep rule templates concise, verifiable, and free of placeholder secrets or bloated prose.
4. Open a Pull Request describing the stack and failure modes your addition addresses.

---

## 📄 License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
