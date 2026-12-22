# nex-store — System Architecture & Case Study

> A bilingual (FA/EN, RTL) AI-agent commerce SaaS for small merchants who sell through Telegram and cannot hire a dev team. The owner talks, the agent drafts a plan, the owner approves, the server executes. Built solo over eleven months.

**Status:** engineering complete, pre-launch in operation — no traffic, no users yet. Not a live product; a verified engineering case study.

**Proof:** [mahan-fakhimi-case-study.pdf](./mahan-fakhimi-case-study.pdf) — full 10-page technical case study, tagged PDF, every metric traced to the repository.

## Why it exists

Small shop owners in Iran sell through Telegram and cannot hire a dev team. nex-store gives them a store that runs itself: the owner describes what they want in natural language, the agent plans, the owner approves, and the server executes safely. The hard problem was not "calling an LLM" — it was making an agent that can mutate money, inventory, and customer data without ever acting unilaterally, and proving that claim with reproducible evidence rather than assertions. Core commerce (products, orders, stock, customers, settings) runs with zero model dependency.

## What is in this repository

The source code is private by design (proprietary business logic, data security). This repository is the public proof of the system's scale, safety, and engineering depth:

| Artifact | Description |
|---|---|
| `mahan-fakhimi-case-study.pdf` | 10-page tagged case study: architecture, safety runtime, money safety, testing, trade-offs, and the Vercel AI SDK bug I root-caused and fixed upstream. |
| `README.md` | This file — summary, decisions, verification pointers. |

Everything else (commits, tests, evals) is evidenced inside the PDF with `file:line` and `git` references.

## Stack and key decisions

- **Backend:** NestJS (Node.js/TypeScript) on Fastify, PostgreSQL, Redis, Drizzle.
- **Agent orchestration:** hybrid LangChain + LangGraph (stateful graphs, human-in-the-loop approval).
- **Transport/UI:** Vercel AI SDK (streaming, tool calling), React 19, Next.js, bilingual FA/EN with RTL.
- **Safety:** a governed tool-contract registry — 100 tools (98 domain + 2 meta), each declaring access type, risk tier, and confirmation requirement.
- **Monorepo:** pnpm 11.8 + Turborepo 2.10 — 2 apps (`server`, `store-admin`) and 7 shared packages (incl. `ui`, `contracts`).

Decisions I would defend in an interview:

1. **Agent proposes, server disposes.** The model never executes a state-mutating action. Every mutation goes through a server-side gate with 13 hard-deny rules and risk scoring. Trade-off: more latency and code, but a hallucination cannot move money.
2. **Tools as contracts, not functions.** Each tool declares its schema, risk, and side effects in one `defineTool()` call; the registry enforces them. Trade-off: more boilerplate, but 100 tools stay auditable.
3. **Money-path tamper resistance.** The order tool accepts only a user and an address; Persian amounts are parsed in bigint fractions (never through JS number) and no amount field exists in the model's attack surface. Disclosed gaps: the total is still accumulated as a JS number above the parser, there is no idempotency key on the order path yet, and no payment gateway is integrated yet (COD + manual card-to-card). Trade-off: slower iteration, but a hallucination cannot set a price.

## Architecture (high level)

```mermaid
flowchart LR
  Owner["Shop owner (Telegram)"] -->|natural language| Agent["Agent (LangGraph)"]
  Agent -->|drafts plan| Gate["Safety gate (13 hard-deny rules, risk scoring, PII)"]
  Gate -->|approved plan| Server["NestJS server (tool contracts)"]
  Server -->|mutations| DB[(PostgreSQL + Redis)]
  Server -->|streams| UI["Generative UI (27 components)"]
  Agent -.->|transport| VAI["Vercel AI SDK"]
```

The agent proposes; the server disposes. PII detection (38 detectors) and redaction run before any output leaves the system.

## Scale and verification

All numbers below were computed from the repository (`git`, `rg`, `tokei`, `wc -l`), with the method stated next to each in the case study.

| Metric | Value | Source |
|---|---|---|
| TypeScript/TSX lines | ~230K (~140K prod / ~90K test) | `git ls-files` + `wc -l` |
| Registered tools | 100 (98 domain + 2 meta) | governed registry |
| State-mutating tools with hard-deny rules | 51 handlers / 13 rules | safety runtime |
| PII detectors | 38 | safety runtime |
| Generative UI components | 27 (26 model-visible + 1 system-only) | UI layer |
| Unit + integration test cases | 3,500+ (619 files) | `rg` count |
| End-to-end tests | 220+ | Playwright |
| Eval scenarios | 169 | eval suite |
| State channels | 22 | LangGraph state schema |
| Commits / active days | 990 / 188 | `git log`, single author |
| Development window | 2026-01-30 → 2026-12-22 | `git log` |

## Testing and verification

- Unit, integration, and e2e tests run in CI (GitHub Actions).
- 169 eval scenarios cover agent behavior, tool routing, and safety decisions.
- Every metric on the cover was recomputed from the repo; the method is stated next to each number.
- The one claim that leaves this machine is a click away: I root-caused and fixed an event-ordering bug in Vercel's `@ai-sdk/langchain` (issue #21548 → PR #21552, merged, shipped in 3.0.119 + v6 backport 2.0.302 — about 44.5 hours from report to release).

## Limitations and next steps

- **Not in production.** No traffic, no users. "Production-oriented in engineering" means the code is built and tested to production standards; it is not a claim of live operation.
- **Solo build.** Bus factor of one; no second reviewer on most decisions.
- **No public demo.** The code is private, so the case study PDF is the reproducible evidence. A 3-minute architecture walkthrough video is the highest-leverage next step.
- **Deferred work:** public hosting of the resume PDFs, and a hosted read-only demo of the agent loop.

## Authorship

Built solo by Mahan Fakhimi (Tehran, Iran, UTC+3:30) over eleven months (2026-01-30 → 2026-12-22), 990 commits across 188 active days, single author. Independent contractor (B2B). Contact: dev.mahanfakhimi@gmail.com · Telegram @mahan_fk_dev · https://github.com/mahan-fk

## License

Source code is private. The case study PDF in this repository is provided for review and evaluation purposes. All rights reserved unless stated otherwise.
