<div align="center">

# BDEV Artificial Intelligence Ecosystem 🤖
`bdev-ia.github.io`

**Official GitHub Pages portal for [os.braco.dev](https://os.braco.dev) - AI-Native Developer Tooling, OpenCode Skills, TypeScript Plugins & Automated Code Auditors by BRACODEV (`BDEV`).**

[![Live Site](https://img.shields.io/badge/Portal-ia.braco.dev-22d3ee?style=flat-square)](https://ia.braco.dev)
[![Brand Hub](https://img.shields.io/badge/Brand-braco.dev-a855f7?style=flat-square)](https://braco.dev/es)
[![Org Profile](https://img.shields.io/badge/GitHub-bdev--ia-18181b?style=flat-square&logo=github&logoColor=fafafa)](https://github.com/bdev-ia)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-34d399?style=flat-square)](./LICENSE)

</div>

---

## About BDEV IA

**BDEV IA** (`ia.braco.dev`) is the open-source AI engineering lab of **[BRACODEV (BDEV)](https://braco.dev)**. We build lightweight, deterministic, and high-precision tooling designed to integrate seamlessly into modern AI coding agents (such as **OpenCode**, **Ollama**, and multi-LLM workflows).

This repository hosts the static web portal published at **[https://ia.braco.dev](https://ia.braco.dev)** via GitHub Pages, connecting our AI agent tooling with governance documents and the open-source ecosystem at [os.braco.dev](https://os.braco.dev).

Our ecosystem focuses on eliminating repetitive engineering friction—catching database bottlenecks, environment drift, flaky tests, and unsafe migrations before they reach production.

## Core Ecosystem (`bdev-*`)

| Repository | Type | Description |
| :--- | :--- | :--- |
| [bdev-sql-nplus1-sniffer](https://github.com/bdev-ia/bdev-sql-nplus1-sniffer) | OpenCode Plugin (TS) | Analyzes application logic to detect and resolve SQL N+1 query bottlenecks |
| [bdev-env-drift-auditor](https://github.com/bdev-ia/bdev-env-drift-auditor) | OpenCode Plugin (TS) | Detects discrepancies between environment variables used in source code and `.env.example` templates |
| [bdev-migration-rollback-verifier](https://github.com/bdev-ia/bdev-migration-rollback-verifier) | OpenCode Plugin (TS) | Checks database migrations for valid rollback paths and flags destructive schema operations |
| [bdev-flaky-fix](https://github.com/bdev-ia/bdev-flaky-fix) | AI Agent Skill | Diagnoses non-deterministic test failures and proposes deterministic stabilization fixes |
| [llm-agents-compacts](https://github.com/bdev-ia/llm-agents-compacts) | Ollama / OpenCode | Compact local LLM Modelfiles and helper configurations optimized for coding agents |

## Portal Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Dark-mode landing page aligned with the BRACODEV brand manual (`#09090b`, `#18181b`, `#22d3ee`, `#a855f7`) and JSON-LD metadata |
| `CNAME` | Custom domain configuration pointing to `ia.braco.dev` |
| `robots.txt` | Crawler rules and sitemap pointer |
| `sitemap.xml` | XML sitemap for search engines |
| `llms.txt` | Concise context index for LLM crawlers and agents |
| `manifest.webmanifest` | Web app manifest aligned with `#09090b` / `#22d3ee` theme tokens |
| `.nojekyll` | Disables Jekyll processing on GitHub Pages |
| `LICENSE` | Apache License 2.0 |
| `CHANGELOG.md` | Release history |

## Engineering Standards & Conventions

Every repository under `bdev-ia` adheres to strict quality and maintainability conventions:

- **Modular Architecture:** Clean separation of concerns following SOLID principles.
- **Agent-Ready Design:** Structured Markdown skills, deterministic CLI outputs, and TypeScript plugins.
- **Commit & Naming Conventions:** Commits follow **Conventional Commits** (`feat:`, `fix:`, `docs:`, `chore:`), and files/directories use lowercase `kebab-case`.
- **Bilingual Documentation:** Synchronized `README.md` (English) and `README.es.md` (Spanish).
- **Automated Checks:** Documentation and SEO integrity validated via `pnpm test` (`tests/markdown.test.mjs` and `tests/site.test.mjs`).
- **Open Licensing:** Distributed under **Apache License 2.0** with explicit copyright attribution.

## Deployment

GitHub Pages deploys automatically from the `main` branch using the custom domain configured in `CNAME`:

- DNS `CNAME` record in Cloudflare: `ia` -> `bdev-ia.github.io`
- Custom domain verified under **Settings > Verified and approved domains** (`ia.braco.dev` and `braco.dev`)

## Contact & Collaboration

- **Web & Technical Blog:** [braco.dev](https://braco.dev)
- **General inquiries:** `hi@braco.dev`
- **Development & Security:** `dev@braco.dev`
- **Lead Architect:** Brayan Rincón ([@bracodev](https://github.com/bracodev))