# RepoMap-CLI — Implementation Plan

> **Source Reference:** `RepoMap-CLI (Automated Codebase Serializer for AI).pdf`  
> **Mentors:** Shashank S, Vivek Kashyap  
> **Budget:** INR 0 / Nil (100% open-source runtime, tooling, and public npm distribution)

---

## 1. What is RepoMap-CLI?

### Problem Statement
When developers use AI coding agents on large codebases, feeding raw source files directly into the model rapidly exhausts context windows and inflates API costs. While AI tools sometimes generate behavioral memory files (such as `CLAUDE.md`) to store high-level instructions and conventions, those files do not provide a structural map of the actual codebase.

### Solution
**RepoMap-CLI** bridges this gap by acting as an automated, syntax-driven structural data engine. Distributed as a public npm package (`npx repomap-cli update`), this standalone command-line utility:
1. Scans a local repository while automatically respecting `.gitignore` (and custom ignore) rules.
2. Parses source files into **Abstract Syntax Trees (ASTs)** using **Tree-sitter** (`node-tree-sitter` / WASM bindings).
3. Strips away internal execution blocks and implementation bodies.
4. Emits a lightweight, portable text architecture manifest file (**`REPOMAP.md`**) containing only structural signatures and project metadata.

With a single command—or automatically via a Git hook—developers supply AI coding agents with accurate architectural awareness at a tiny fraction of the usual token cost.

### Competitor Distinctions
- **vs. Full-Content Dumpers (e.g., Repomix):** Instead of copying raw source files verbatim and wasting tokens on implementation bodies, RepoMap-CLI performs true **syntax-driven compression**.
- **vs. Editor-Tied Solutions (e.g., Aider's built-in repo map):** Instead of locking the codebase map inside a single tool's software loop, RepoMap-CLI is **ecosystem-agnostic** and generates a standalone, portable `REPOMAP.md` file that can be dropped into any AI IDE, agent, or chat interface.

### Core Deliverables
- **Public npm Package:** Published to the public npm registry (`repomap-cli`).
- **Ecosystem-Agnostic CLI:** Standalone terminal tool invoked via `npx repomap-cli update`.
- **Automated Git Hook:** Built-in setup option that silently updates `REPOMAP.md` on Git commits with zero manual upkeep.
- **Performance Benchmark Report:** Tabular evaluation proving concrete token-reduction percentages across **5 test codebases**.

---

## 2. What Goes Into the `REPOMAP.md` Blueprint

Running `npx repomap-cli update` generates (or refreshes) `REPOMAP.md` in the repository root. Every item included is chosen to maximize architectural clarity per token while strictly protecting secrets and omitting implementation noise.

### A. Repository Overview & Metadata
- **Header:** Repository name, generation timestamp / short Git commit SHA, total scanned file count, and detected programming languages.
- **Compact Directory Tree:** A condensed tree of the repository structure after applying `.gitignore` and ignore filters so AI agents immediately understand module boundaries and layout.

### B. Project & Infrastructure Metadata
- **Package / Project Manifest Summaries:** Extracted from `package.json`, `pyproject.toml`, `Cargo.toml`, or `go.mod`:
  - Core dependencies and devDependencies (package names and versions, never lockfiles)
  - Entry points (`main`, `module`, `bin`, `exports`)
  - Runnable scripts (`build`, `test`, `lint`, `dev`, etc.)
- **Environment Variable Names (Never Values):**
  - Collected from template files (`.env.example`, `.env.sample`, `.env.template`) and static AST references in source code (`process.env.<NAME>`, `import.meta.env.<NAME>`, `os.getenv("<NAME>")`, `os.environ["<NAME>"]`).
  - **Security rule:** Real `.env*` files (`.env`, `.env.local`, `.env.production`) are **never read** and literal secret values are **never emitted**.
- **Data & API Schemas (when present):**
  - Model, table, message, and type definitions extracted from `schema.prisma`, `.graphql` / `.gql`, `.proto`, or SQL schema/migration files.

### C. Per-File Code Blueprints (AST-Extracted)
For every supported source file, Tree-sitter extracts only the structural surface area:
- **Relative File Path:** Normalized POSIX-style path (`src/parser/engine.ts`).
- **Module Imports:** External package imports and relative local imports so the AI can trace cross-file dependencies.
- **Exports & Re-Exports:** Named exports, default exports, and barrel re-exports (`export * from './auth'`).
- **Functions & Arrow Functions:** Function name, modifiers (`export`, `async`, `generator`), typed parameters, return type, and source line-number anchor (e.g., `[L42]`).
- **Classes, Structs, Traits & Interfaces:** Name, `extends` / `implements` heritage, typed fields/properties, and constructor/method signatures with visibility and modifiers (`public`, `private`, `protected`, `static`, `async`, `readonly`).
- **Type Aliases & Enums:** TypeScript `type` / `interface` / `enum`, Rust `enum` / `struct`, Go `struct` / `interface`, Python `TypedDict` / `dataclass` / `Enum`.
- **Top-Level Exported Constants:** Identifier name and type annotation (omitting large literal arrays/objects).
- **API Routes & Decorators / Annotations:** Framework decorators (`@Controller`, `@Get('/users')`) and route registrations (`app.post('/login', ...)`).
- **Optional One-Line Doc Summaries (`--docs` flag):** First sentence of JSDoc/TSDoc or Python docstrings for public symbols when explicitly requested.

### D. Explicit Exclusions (What Is Stripped or Ignored)
- All function, method, and control-flow **implementation bodies** and inline comments.
- Matches from `.gitignore`, `.repomapignore`, and built-in defaults: `.git/`, `node_modules/`, `dist/`, `build/`, `.next/`, `out/`, `__pycache__/`, `.venv/`, `target/`, `coverage/`.
- Lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `Cargo.lock`, `poetry.lock`).
- Binary, media, font, and archive files; minified bundles (`*.min.js`, `*.min.css`); source maps (`*.map`); and large data fixtures (`*.csv`, large raw `.json`).
- Sensitive files: `.env`, `.env.*` (except `.env.example`/`.sample`/`.template`), `*.pem`, `*.key`, `*.p12`, credentials files.

### E. Sample `REPOMAP.md` Output Format

````markdown
# RepoMap: my-api-service
> Generated: 2026-12-08T10:00:00Z | Commit: `a1b2c3d` | Files: 14 | Languages: TypeScript

## Directory Structure
```text
src/
  index.ts
  config/env.ts
  routes/users.ts
  services/user-service.ts
package.json
```

## Project Manifest (`package.json`)
- **Entry:** `dist/index.js` | **Bin:** `my-api`
- **Scripts:** `build`, `dev`, `test`, `lint`
- **Dependencies:** `express`, `zod`, `pg`

## Environment Variables (Names Only)
- `DATABASE_URL`, `JWT_SECRET`, `PORT`

## File Blueprints

### `src/services/user-service.ts`
- **Imports:** `pg` (`Pool`), `../config/env` (`env`)
- **Types:**
  - `export interface UserRecord { id: string; email: string; role: 'admin' | 'member'; }` `[L3]`
- **Classes:**
  - `export class UserService` `[L9]`
    - `constructor(pool: Pool)` `[L10]`
    - `async findById(id: string): Promise<UserRecord | null>` `[L14]`
    - `async createUser(email: string, role?: UserRecord['role']): Promise<UserRecord>` `[L26]`

### `src/routes/users.ts`
- **Imports:** `express` (`Router`, `Request`, `Response`), `../services/user-service` (`UserService`)
- **Exports / Functions:**
  - `export function createUsersRouter(service: UserService): Router` `[L5]`
- **Routes:** `GET /:id`, `POST /`
````

---

## 3. Proposed Technical Architecture & Directory Layout

### Technology Stack
| Layer | Choice | Notes |
| :--- | :--- | :--- |
| **Language & Runtime** | TypeScript (strict) on Node.js `>= 18` | Async file I/O (`fs/promises`), modern ESM/CJS compatibility |
| **AST Parsing** | Tree-sitter (`node-tree-sitter` / `web-tree-sitter`) | PDF specifies `node-tree-sitter`; Phase 1 evaluates `web-tree-sitter` WASM grammars to prevent `node-gyp` native build failures on Windows/macOS/Linux during `npx` runs |
| **Ignore Engine** | `ignore` | Spec-compliant `.gitignore` rule parsing including negation and nested scopes |
| **CLI Framework** | `commander` | Clean subcommand and flag parsing (`update`, `init`, `stats`) |
| **Token Counting** | `gpt-tokenizer` | Pure-JS token estimation for CLI summaries and the 5-repo benchmark suite |
| **Build & Test** | `tsup`, `vitest`, `eslint` | Fast zero-config bundling with CLI shebang + snapshot/unit/integration tests |

### CLI Command Interface
- **`npx repomap-cli update`** *(primary command)*  
  Scans the repository, parses ASTs, writes `REPOMAP.md` in the project root, and prints a concise summary (files scanned, skipped, output path, estimated token reduction).  
  **Flags:**
  - `--out <path>` — write to a custom output file instead of `REPOMAP.md`
  - `--stdout` — print blueprint to stdout instead of writing a file (for piping)
  - `--docs` — include one-line JSDoc/docstring summaries
  - `--no-tree` — omit the top-level directory tree section
  - `--config <path>` — path to a `.repomaprc.json` config file
- **`npx repomap-cli init`**  
  Configures the automated Git `pre-commit` hook (and optionally scaffolds `.repomapignore` / `.repomaprc.json`).
- **`npx repomap-cli stats`**  
  Measures raw codebase token count vs. generated `REPOMAP.md` token count and outputs compression metrics.

### Proposed Source Tree
```text
repomap-cli/
├── package.json
├── tsconfig.json
├── tsup.config.ts
├── vitest.config.ts
├── src/
│   ├── cli.ts                       # CLI entrypoint & command routing
│   ├── config.ts                    # Defaults, CLI flags, .repomaprc.json loader
│   ├── scanner/
│   │   ├── walker.ts                # Bounded-concurrency async directory traversal
│   │   ├── ignore.ts                # Nested .gitignore + .repomapignore + default rules
│   │   └── file-filter.ts           # Binary detection, size cap, secret-file guard
│   ├── parser/
│   │   ├── engine.ts                # Tree-sitter initialization & grammar cache
│   │   ├── registry.ts              # File extension -> language adapter mapping
│   │   └── queries/
│   │       ├── typescript.ts        # TS / TSX AST extraction queries
│   │       ├── javascript.ts        # JS / JSX AST extraction queries
│   │       ├── python.ts            # Python AST extraction queries
│   │       ├── go.ts                # Go AST extraction queries (extensible)
│   │       └── rust.ts              # Rust AST extraction queries (extensible)
│   ├── extractors/
│   │   ├── code-extractor.ts        # Normalizes AST captures into FileBlueprint IR
│   │   ├── env-extractor.ts         # .env.example + AST env var name extraction
│   │   ├── manifest-extractor.ts    # package.json, pyproject.toml, Cargo.toml, go.mod
│   │   └── schema-extractor.ts      # Prisma, GraphQL, Protobuf, SQL summaries
│   ├── serializer/
│   │   ├── tree-builder.ts          # Compact ASCII directory tree generator
│   │   └── markdown-serializer.ts   # Deterministic REPOMAP.md formatter
│   ├── hooks/
│   │   └── git-hook.ts              # Safe pre-commit hook installer & Husky detector
│   └── metrics/
│       ├── token-counter.ts         # Raw vs. blueprint token counting
│       └── benchmark.ts             # Multi-repo benchmark runner & report table
└── tests/
    ├── unit/                        # Parser, ignore, env, serializer tests
    ├── integration/                 # End-to-end CLI & Git hook tests
    └── fixtures/                    # Mock codebases & edge-case repositories
```

---

## 4. Phase-by-Phase Implementation Plan

Aligned with the 8-week timeline in `RepoMap-CLI (Automated Codebase Serializer for AI).pdf`, plus post-release stretch goals.

### Phase 1 (Weeks 1–2): Literature Survey, Environment Setup & AST Prototyping
**Objective:** Establish the TypeScript/Node.js project foundation, validate Tree-sitter grammar packaging across platforms, and prove AST body-stripping on test code segments.

- **1.1 Repository & Tooling Setup**
  - Initialize Git repo, `package.json` (with `"bin": { "repomap-cli": "./dist/cli.js" }`), strict `tsconfig.json`, ESLint/Prettier, and `vitest`.
- **1.2 Tree-Sitter Runtime Evaluation**
  - Benchmark `node-tree-sitter` (native N-API bindings) vs. `web-tree-sitter` (WASM grammars) on Windows, macOS, and Linux.
  - Lock in the loading strategy so `npx repomap-cli update` executes reliably without requiring end users to have C++ build tools (`node-gyp`) installed.
- **1.3 File Stream Buffering & Directory Traversal Research**
  - Prototype bounded-concurrency async file scanning, UTF-8/binary byte-sniffing, and large-file skipping.
- **1.4 AST Parsing Prototypes**
  - Write prototype Tree-sitter queries against sample TypeScript, JavaScript, and Python snippets to isolate imports, exports, classes, interfaces, and function signatures while discarding function bodies.
- **Exit Criteria:** Passing prototype unit tests demonstrating accurate body-stripped structural output for TS, JS, and Python test snippets.

---

### Phase 2 (Weeks 3–5): Core Methodology Development & CLI Implementation
**Objective:** Build the full scanning, parsing, extraction, serialization, CLI, and automated Git hook pipeline.

- **2.1 Scanner & Ignore Engine (`src/scanner/`)**
  - Implement recursive async traversal respecting root and nested `.gitignore` files, `.repomapignore`, and built-in exclusion patterns (`.git`, `node_modules`, `dist`, lockfiles).
  - Enforce hard security exclusions for real `.env*` files, private keys, and binary files.
- **2.2 AST Extraction Pipeline (`src/parser/`, `src/extractors/code-extractor.ts`)**
  - Build a language registry mapping file extensions (`.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.py`, plus extensible slots for `.go`, `.rs`) to Tree-sitter grammars.
  - Normalize extracted AST nodes into a language-agnostic Intermediate Representation (`FileBlueprint`: imports, exports, types/interfaces/enums, classes/methods, functions, exported constants, routes/decorators, line numbers, optional one-line docs).
  - Add graceful error recovery: if a file has syntax errors, log a non-fatal warning and record the file path without crashing the CLI run.
- **2.3 Metadata, Env & Schema Extractors (`src/extractors/`)**
  - **Env Extractor:** Parse variable names only from `.env.example`/`.env.template` and AST `process.env.*` / `os.getenv(...)` nodes.
  - **Manifest Extractor:** Summarize `package.json`, `pyproject.toml`, `Cargo.toml`, and `go.mod` (dependencies, entry points, scripts).
  - **Schema Extractor:** Extract model/table/type outlines from `schema.prisma`, `.graphql`, `.proto`, or SQL schemas.
- **2.4 Deterministic `REPOMAP.md` Serializer (`src/serializer/`)**
  - Normalize all paths to `/` and sort files and symbols lexicographically so `REPOMAP.md` produces clean, deterministic Git diffs across Windows and POSIX machines.
  - Render the directory tree, metadata sections, and per-file blueprints to `REPOMAP.md` (or `--stdout` / `--out <path>`).
- **2.5 CLI & Automated Git Hook (`src/cli.ts`, `src/hooks/git-hook.ts`)**
  - Implement `repomap-cli update`, `repomap-cli init`, and `repomap-cli stats`.
  - Implement `init` Git hook installation: write a `.git/hooks/pre-commit` script (or append a delimited `# >>> repomap-cli` block to an existing hook / detect Husky `core.hooksPath`) that silently runs `repomap-cli update` and runs `git add REPOMAP.md` if updated.
- **Exit Criteria:** Running `npx repomap-cli update` inside any local repo generates a valid, deterministic `REPOMAP.md`; committing triggers the Git hook and keeps `REPOMAP.md` updated automatically.

---

### Phase 3 (Weeks 6–7): Testing, Benchmarking & Performance Optimization
**Objective:** Validate correctness, security, and cross-platform determinism, and produce the 5-codebase token-reduction benchmark report.

- **3.1 Mock Repository Test Matrix (`tests/fixtures/`)**
  - Build 5 representative test codebases / fixtures:
    1. TypeScript + React frontend application
    2. Node.js + Express/Fastify REST API
    3. Python FastAPI / service repository
    4. Multi-package TypeScript monorepo
    5. Edge-case stress repo (syntax errors, nested `.gitignore`, symlinks, binaries, `.env` with fake secrets)
- **3.2 Integration, Snapshot & Security Tests**
  - Snapshot-test `REPOMAP.md` output across all fixtures.
  - Assert that Windows (`\`) and POSIX (`/`) paths produce identical output.
  - Write explicit **secret-leak regression tests** confirming no `.env` values or function implementation strings ever appear in `REPOMAP.md`.
- **3.3 Token Reduction Benchmark Suite (`src/metrics/`)**
  - Run `repomap-cli` across all 5 test codebases.
  - Measure raw source bytes/tokens vs. `REPOMAP.md` bytes/tokens, percentage token reduction, and execution time.
  - Generate a clean Markdown/CSV tabular benchmark report for inclusion in the final documentation/paper.
- **3.4 Performance Optimization**
  - Tune async I/O concurrency limits, reuse initialized Tree-sitter parser/grammar instances across files, and optionally cache per-file AST results by content hash for rapid incremental updates on Git commits.
- **Exit Criteria:** Full test suite passes with high coverage; 5-codebase benchmark table generated and verified.

---

### Phase 4 (Week 8): Build Configuration, Documentation & npm Publication
**Objective:** Package, cross-platform verify, document, and publish `repomap-cli` to the public npm registry.

- **4.1 Production Build & Packaging**
  - Configure `tsup` (or `tsc`) to emit clean ESM/CJS bundle with `#!/usr/bin/env node` shebang and TypeScript declarations.
  - Define a strict `"files"` whitelist in `package.json` (`dist/`, `README.md`, `LICENSE`, WASM assets if bundled) and inspect the tarball with `npm pack --dry-run`.
- **4.2 Cross-Platform CI Verification**
  - Set up GitHub Actions matrix (Ubuntu, macOS, Windows; Node 18, 20, 22) running tests, `npm pack`, and fresh `npx` smoke tests.
- **4.3 Documentation & Public Release**
  - Author comprehensive `README.md` (overview, quickstart, CLI flags, sample `REPOMAP.md`, Git hook guide, competitor comparison, and 5-codebase benchmark results table).
  - Finalize SemVer versioning (`v1.0.0`), `CHANGELOG.md`, and MIT/Apache-2.0 license.
  - Publish package to the public npm registry (`npm publish --access public`) and verify `npx repomap-cli update` from a clean environment.
- **Exit Criteria:** `npx repomap-cli update` installs and executes cleanly from public npm across Windows, macOS, and Linux.

---

### Phase 5 (Stretch Goals — Post-Release Extensions)
- **5.1 Native Model Context Protocol (MCP) Server (`repomap-cli mcp`):** Expose live MCP tools (`get_repomap`, `get_file_outline`, `search_symbols`) so AI agents can query codebase structure over real-time streams without loading the entire manifest.
- **5.2 Watch Mode & Local Desktop/IDE Extensions:** Add `repomap-cli watch` for live regeneration on file save and lightweight VS Code / desktop extension integrations.
- **5.3 Import Graph Ranking & Token Budgets:** Build an internal dependency graph and rank central files/symbols to support `--max-tokens <n>` budgets on massive monorepos.

---

## 5. Key Engineering Risks & Mitigations

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| **Native `node-tree-sitter` compilation failures** on Windows or newer Node versions when run via `npx` | CLI fails to install or run for end users | Evaluate `web-tree-sitter` (WASM) in Phase 1 so the package ships zero-compile, cross-platform grammars |
| **Accidental secret exposure** in `REPOMAP.md` | Credentials leaked into AI context or committed to Git | Hardcode `.env` / keyfile exclusions, only read `.env.example`-style templates, never emit literal string values, and enforce secret-leak tests in CI |
| **Non-deterministic diffs** across OSes or runs | Noisy Git commits from the automated hook | Normalize all file paths to `/`, sort files and extracted symbols lexicographically, and make timestamps optional (`--no-timestamp` or commit-SHA header) |
| **Git hook clobbering existing hooks** (e.g., Husky, lint-staged) | Breaks user's existing pre-commit workflow | Inspect `core.hooksPath` and existing `.git/hooks/pre-commit`; append inside delimited `# >>> repomap-cli` markers instead of overwriting |
