# AiCite — Architecture

> **Document Version:** 1.2  
> **Last Updated:** 29 December 2026  
> **Scope:** This document defines HOW AiCite is designed and structured. It describes the current implementation (a minimal CLI that copies versioned templates) and planned distribution options. It covers architectural components, design decisions, technology stack, scalability, security, and maintenance plans.  
> **Out of scope:** Requirement statements, code-level implementation, API payloads, schema DDL, test cases, deploy procedures.

---

## Document Index

- [Overview of the Architecture](#overview-of-the-architecture)
- [Solution Architecture](#solution-architecture)
- [Design Decisions and Rationale](#design-decisions-and-rationale)
- [Technology Stack](#technology-stack)
- [Deployment Strategy](#deployment-strategy)
- [Scalability and Performance Considerations](#scalability-and-performance-considerations)
- [Security Measures](#security-measures)
- [Maintenance and Monitoring Plans](#maintenance-and-monitoring-plans)
- [Tracker Status](#tracker-status)

---

## Overview of the Architecture

AiCite is an **open-source specs-driven development (SDD) framework** for AI agent alignment. It bootstraps shared documentation and assistant guidance in minutes, creating a version-controlled context for both humans and AI agents.

**Key architectural characteristics:**
- **Local scaffolding system**: A CLI (`aicite setup`) copies a curated set of documentation and assistant guidance templates into the user’s repository
- **Agent skill**: `skills/aicite/` instructs the user's own AI agent to understand the workspace and create or update tailored docs, using the same templates as a reference
- **No backend service**: No database, and no network dependency during CLI setup
- **Multi-tool support**: Generates guidance for GitHub Copilot, KiloCode, Cursor IDE, Claude Code, and other tools (extensible)
- **Specs-driven approach**: Documentation includes status indicators for requirements, architecture, development, and deployment, enabling real-time project tracking

**Primary users** are developers and architects who want AI agents from different tools/vendors to operate from the same “source of truth” documents and consistent project guidance.

**Relationship to agents.md:** AiCite generates an `AGENTS.md` aligned with the [agents.md](https://github.com/agentsmd/agents.md) cross-tool convention. AiCite does not compete with that convention — it supplies the content model behind it. `AGENTS.md` stays a thin router; `docs/` (requirements → architecture → development → testplan → deployment, each with its own scope and status tracking) is the payload it points to.

**Core architectural pattern (CLI):** deterministic template generation (filesystem copy) with safe defaults (skip existing files unless `--force`).

---

## Solution Architecture

| Component | Location | Responsibility |
|---|---|---|
| Repo root (non-package) | `README.md`, `docs/`, `templates/`, `npx/`, `uvx/` | Holds source templates + documentation; the publishable npm and Python packages live under `npx/` and `uvx/` respectively.
| npm CLI package | `npx/` | Publishable package that provides the `aicite` binary for JavaScript environments.
| JavaScript CLI entrypoint | `npx/bin/aicite.js` | Parses args; resolves templates; filters targets; writes files; prints summary.
| Python CLI package | `uvx/` | Publishable package that provides the `aicite` binary for Python environments.
| Python CLI entrypoint | `uvx/aicite/cli.py` | Parses args; resolves templates; filters targets; writes files; prints summary.
| Template source (repo) | `templates/basic/` | Intended “source of truth” template set under version control. Contains per-tool adapters (`.github/`, `.cursor/`, `.kilocodemodes`, `CLAUDE.md`), `AGENTS.md`, and `docs/` (README, requirements, architecture, development, testplan, deployment).
| Templates shipped with npm package | `npx/templates/basic/` | Template set bundled into the published npm package.
| Templates shipped with Python package | `uvx/templates/basic/` | Template set bundled into the published PyPI package.
| JavaScript template sync script | `npx/scripts/sync-templates.js` | Copies repo templates into `npx/templates/` during `prepack`.
| Python template sync script | `uvx/scripts/sync-templates.py` | Copies repo templates into `uvx/templates/` during build.
| Agent skill | `skills/aicite/SKILL.md` | Instructions for the docs loop, run by the user's AI agent. Reads `templates/basic/` from the plugin or from GitHub.
| Plugin manifests | `.claude-plugin/` | Make this repo installable as a Claude Code plugin and marketplace.

### Component Interactions (CLI runtime flow)

1. User runs `npx aicite@latest setup` (or `aicite setup` when installed).
2. CLI parses options:
	- `--only copilot,kilocode,cursor,claude,docs` (always includes `docs`)
	- or convenience flags `--copilot`, `--kilocode`, `--cursor`, `--claude`, `--docs` (always includes `docs`)
	- `--force` to overwrite existing files
3. CLI resolves the template directory:
	- prefers templates inside the npm package (`npx/templates/basic` when running from this repo/package)
	- falls back to repo root templates (useful when templates are not bundled, or in certain dev setups)
4. CLI enumerates template files recursively, filters by target (first path segment), and copies into the current working directory.
	- Files under `.github/`, `.kilocode/` (incl. `.kilocodemodes`), and `.cursor/` are gated by their respective `copilot`/`kilocode`/`cursor` targets.
	- `CLAUDE.md` is gated by the `claude` target.
	- `AGENTS.md` and everything under `docs/` are gated by the `docs` target — which is unconditional today, since every code path (`--only`, explicit flags, or no flags) always adds `docs` to the target set.
5. CLI prints a summary (targets chosen, wrote/skipped counts) and exits.

### Skill Flow

Understand the folder → compare it with its docs, or ask its purpose if there are none → suggest the smallest useful update → get approval → write and check.

| Folder | What the skill maintains |
|---|---|
| One project | `AGENTS.md` and the template docs it has content for |
| Several related projects | One shared `docs/` at the top and a short `AGENTS.md` per project; separate docs only for projects owned or released separately |
| Overseeing other projects | `docs/README.md` with expected and actual state per project; tracked projects are read-only |

**Keeping docs in the loop:** the skill loads only when relevant, so the rules for every task live in the generated `AGENTS.md`. These are instructions to the agent, not technical enforcement; running the skill again catches what gets missed.

---

## Design Decisions and Rationale

| Decision | Description | Rationale |
|---|---|---|
| Minimal, dependency-free Node CLI | CLI uses built-in Node modules only | Small footprint, fast install, reduced supply-chain risk.
| Templates are first-class artifacts | Ship versioned templates with the package | Makes behavior deterministic and offline-friendly.
| Safe-by-default file writing | Skip existing files unless `--force` is used | Avoid accidental clobbering of user content.
| “Docs always generated” rule | `docs/` is forcibly included in targets | Ensures there is a central documentation baseline in every setup.
| Prepack template sync | `prepack` copies repo templates into package templates | Keeps publish output consistent without manual steps.
| One agent persona per tool | A single `AiCite-Agent` covers the full lifecycle | Users forgot to switch between separate architecture and development modes.
| `AGENTS.md` holds the shared rules | `CLAUDE.md` and the Copilot and Cursor agent files only point to it | One copy of the rules cannot drift between tools.
| Skill alongside the CLI | One interactive skill, with the CLIs unchanged | The skill tailors content; the CLI stays predictable and scriptable.
| Skill references templates | Read from the plugin, or fetched from the public repo | One source of truth. Without the plugin, setup needs internet access and uses the latest `main`; if the fetch fails, the skill continues from its own guidance.
| Fixed doc set | Content evolves; the number of files does not | More files scatter information and create competing sources of truth.
| One skill with modes | `setup`, `review`, and `cleanup` share one `SKILL.md` | Separate skills would each need a copy of the same rules.
| User owns intent | The skill flags conflicts and never settles them | Agents build from the docs, so expectations must not drift to match the code.

---

## Technology Stack

| Category | Technology | Version | Purpose |
|---|---|---|---|
| Language/Runtime | Node.js | `>=18` | Run the JavaScript CLI reliably across environments.
| Language/Runtime | Python | `>=3.8` | Run the Python CLI reliably across environments.
| Packaging | npm | N/A | Publish `aicite` and run via `npx`.
| Packaging | PyPI | N/A | Publish `aicite` and run via `uvx`.
| JavaScript Package Management | npm | N/A | Manage dependencies and scripts for the JavaScript CLI.
| Python Package Management | Poetry | N/A | Manage dependencies and scripts for the Python CLI.
| Repo structure | Standalone npm package in `npx/` and Python package in `uvx/` | N/A | Keep dependencies and build artifacts scoped to respective directories.

---

## Deployment Strategy

### Distribution

- **Primary:** publish the `npx/` package as the `aicite` npm package (supports `npx aicite@latest setup`).
- **Secondary:** publish the `uvx/` package as the `aicite` PyPI package (supports `uvx aicite setup`).
- **Agent skill:** installed directly from this repo with `npx skills add hmv-workspace/aicite` or as a Claude Code plugin.

### Environments

AiCite itself is an SDD framework delivered via CLI installers, not a server application, so it does not have runtime environments to manage.

| Environment | Purpose | Deployment Method |
|---|---|---|
| Developer machine | Run `aicite setup` to scaffold a target repo | `npx aicite@latest setup` (JavaScript) or `uvx aicite setup` (Python).

---

## Scalability and Performance Considerations

The system scales primarily with **template tree size** (number of files/directories). Runtime is dominated by local disk IO.

- **Time complexity:** roughly $O(n)$ over the number of template files.
- **Space complexity:** bounded by file copy buffers and in-memory path lists.

No long-running processes, queues, caches, or concurrency controls are currently needed.

---

## Security Measures

| Security Aspect | Design Approach | Notes |
|---|---|---|
| Data exfiltration | No network calls in CLI setup | The CLI uses the local filesystem only. The skill runs inside the user's AI agent, whose model provider sees what the agent reads. It may download templates from GitHub and sends no project information.
| Safe writes | Skip existing files unless `--force` | Reduces risk of destructive actions.
| Output containment | Destinations are within the current working directory | Paths are derived from template relative paths.
| Supply-chain risk | Avoid runtime deps | Uses built-in Node modules.

---

## Maintenance and Monitoring Plans

AiCite is not a running service, so monitoring is primarily **release and quality monitoring** rather than runtime observability.

### Maintenance

- Version templates alongside CLI releases.
- Keep `npx/templates/` in sync via `prepack`.
- Template changes on `main` reach skill users immediately, so keep template paths stable.
- Keep CLI flags stable; treat changes as breaking only when required.

### Monitoring (quality signals)

- Track CLI smoke test status (`cd npx && npm run smoke`).
- Track template correctness by running setup in a scratch repo and checking generated file tree.

---

## Tracker Status

| Section | Status | Notes |
|---|---|---|
| Overview | ✅ Complete | Captures current scaffold-only architecture, including the `claude` target and `AGENTS.md` (2026-08-07).
| Key Components | ✅ Complete | Based on repo structure and CLI implementation, including `CLAUDE.md`/`AGENTS.md` (2026-08-07).
| Design Decisions | ✅ Complete | Derived from code and package scripts.
| Technology Stack | ✅ Complete | Node >=18; standalone npm package under `npx/`; Python >=3.8 package under `uvx/`.
| Deployment Strategy | ✅ Complete | Both npm and uvx/PyPI distribution paths are implemented.
| Scalability/Performance | ✅ Complete | Time complexity O(n) over number of template files; bounded by local disk IO.
| Security | ✅ Complete | Offline, safe writes, minimal deps.
| Maintenance/Monitoring | ✅ Complete | Version templates alongside releases; track CLI smoke test and template correctness.