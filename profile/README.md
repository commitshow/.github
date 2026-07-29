# LegitShow

> Every launched service, tested. A directory of launched software, each carrying an
> objective production-readiness benchmark measured from the public surface.

**[legit.show](https://legit.show)** is the public, front-facing product — a directory of launched web apps, SaaS, AI tools and MCP servers, each with an objective **7-Frame production-readiness benchmark** measured deterministically from the public surface, plus reproducible "according to Legit.Show" data reports. **commit.show** is the open-source audit engine behind those measurements.

[commit.show](https://commit.show) scores AI-assisted projects (Claude Code, Cursor, Windsurf, Lovable, etc.) on three pillars — production maturity, scout forecast, and community signal — and surfaces the top concerns alongside the strengths. Same engine, three surfaces:

| Surface | What it does | Install |
|---|---|---|
| **Web** | Open [legit.show](https://legit.show) — browse the tested directory, or paste a URL to audit one | nothing |
| **CLI** | Run audits locally; agent-friendly `--json` output for Claude Code, Cursor, etc. | `npx commitshow@latest audit` |
| **GitHub Action** | Posts the score as a sticky comment on every pull request | `uses: commitshow/audit-action@v1` |

## Repositories

The open-source engine lives in these public repos; the hosted product **[legit.show](https://legit.show)** keeps its application source private.

- [**cli**](https://github.com/commitshow/cli) — `commitshow` on npm. Audit any repo from your terminal; wraps the audit API and the marketplace installer.
- [**audit-action**](https://github.com/commitshow/audit-action) — GitHub Action published on the Marketplace as `commit.show audit`.
- [**template-saas-starter**](https://github.com/commitshow/template-saas-starter) — minimal repo template with `audit-action` pre-wired; fork to start a new project with audits running on day one.

## What "vibe coding" means here

Building software primarily through AI assistants — describing intent in natural language, letting the agent write the patches, iterating on the result. The audit engine is calibrated for this workflow: it weighs `CLAUDE.md` depth, `.cursorrules` quality, prompt-pack reuse, and production maturity equally with traditional signals like test coverage and Lighthouse scores.

## Status

V1 launching with three audit surfaces (web, CLI, Action) and a small Library of installable skills (`commitshow install <slug>`). The `supabase-resend-auth` skill is the first imperative pack — installable into any project that wants Resend wired in as the Supabase Auth email sender. More to follow.

## Links

- [legit.show](https://legit.show) — the public directory + 7-Frame production-readiness benchmark (front-facing product)
- [commit.show](https://commit.show) — site
- [/audit](https://commit.show/audit) — full scoring rubric, open source
- [/library](https://commit.show/library) — installable skills + cursor rules
- [@Legit_Show on X](https://x.com/Legit_Show) — release notes and weekly highlights

---

MIT licensed where applicable. Contributions welcome on each repo's issues page.
