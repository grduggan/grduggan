# Greg Duggan — Principal AI Systems Architect

> *"Creating systems to create systems"* — 30 years of software engineering, legacy-to-web modernization, and Fortune 500 quantitative research applied to production multi-agent AI harnesses and zero-cold-start edge systems.

![Focus](https://img.shields.io/badge/Focus-Multi--Agent%20Systems%20%26%20Edge%20AI-0f172a?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-Python%203%20%7C%20TypeScript%20%7C%20Cloudflare%20Workers-1d4ed8?style=flat-square)
![Discipline](https://img.shields.io/badge/Architecture-Zero--Dependency%20Control%20Planes-047857?style=flat-square)
![Availability](https://img.shields.io/badge/Availability-Remote%20(US%20PT)%20%C2%B7%20Principal%201099-7c3aed?style=flat-square)

---

### System Architecture

```text
                        ┌────────────────────────────────────┐
                        │        Human Architect (ME)        │
                        │    Hard Gates · ADRs · Reviews     │
                        └─────────────────┬──────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    agent-factory-harness (Python 3)                     │
│   Generator–Evaluator Isolation · POSIX flock Leases · Secret Scanners  │
│   Anti-Goodhart Tamper Checks · Deterministic Eval Loops (14/14 tests)  │
└──────────────┬───────────────────────────────────────────┬──────────────┘
               │                                           │
               ▼                                           ▼
┌──────────────────────────────┐            ┌──────────────────────────────┐
│     Local Execution & QA     │            │    Cloudflare Edge Fleet     │
│  • ollama-wave-pacer         │            │  • af-pocket-radar (PWA)     │
│    Wave-paced local LLM ops  │            │  • af-fleet-studio (Control) │
│  • playwright-visual-gate    │            │  • edge-agent-studio (DO)    │
│    390px + 1440px QA gate    │            │  • squatchart-web (Edge)     │
└──────────────────────────────┘            └──────────────────────────────┘
```

---

### Featured Open-Source Repositories

| Repository | Stack | Engineering Focus |
| :--- | :--- | :--- |
| **[`agent-factory-harness`](https://github.com/grduggan/agent-factory-harness)** | Python 3 (stdlib) · Git Hooks · POSIX `flock` | Zero-dependency multi-agent control plane with Generator–Evaluator isolation, secret scanning, Anti-Goodhart tamper checks, TTL concurrency leases (**14/14 tests**), and deterministic eval loops. |
| **[`edge-agent-studio`](https://github.com/grduggan/edge-agent-studio)** | Cloudflare Workers · SQLite Durable Objects · React 19 · TS | Stateful mobile-first AI studio with cryptographic RS256 Cloudflare Access JWT verification, pluggable multi-provider AI adapter, deterministic HTML/CSS safety gate, 1-tap rollback, and hard USD spend caps (**13/13 Vitest**). |
| **[`af-pocket-radar`](https://github.com/grduggan/af-pocket-radar)** | Cloudflare Workers · Durable Objects · PWA · TS | Mobile-first telemetry cockpit for real-time AI agent fleet monitoring, task routing, and live Git Ops audit status with zero-LLM-token background sync. |
| **[`af-fleet-studio`](https://github.com/grduggan/af-fleet-studio)** | Cloudflare Workers · TS · DevTools | Multi-agent & edge site fleet studio for orchestrating autonomous web deployments and runtime diagnostics across Cloudflare Workers. |
| **[`ollama-wave-pacer`](https://github.com/grduggan/ollama-wave-pacer)** | Python 3 (stdlib) · `urllib` · POSIX | Zero-dependency wave-paced Ollama HTTP client with adaptive cooldown, circuit breaking, and persistent JSONL wave telemetry ledger. |
| **[`playwright-visual-gate`](https://github.com/grduggan/playwright-visual-gate)** | Python 3 · Playwright | Zero-LLM-token headless visual QA gate enforcing mobile (`390×844`) and desktop (`1440×900`) layout integrity, overflow detection, and screenshot receipts. |
| **[`squatchart-web`](https://github.com/grduggan/squatchart-web)** | Cloudflare Workers · Static Assets · TS | High-throughput edge storefront and art gallery built on Cloudflare Workers with zero-cold-start asset delivery. |

---

### Background

- **Dec 2025–Present · Terrapin Moon Studio** — Full-time frontier agentic systems architecture: 11 ADRs, 9 sovereign operational pipelines, stateful edge AI PWAs, and a 16-domain Cloudflare Workers edge fleet (`$0/mo` static edge hosting).
- **2001–2015 · Enterprise Modernization & Founder** — 12 years as Senior Web Developer leading legacy CLI-to-web modernization at **CfMC Research Software** (`2001–2013`); Co-Founder & CEO of **DnS Software Inc.** (`2001–2011`, multi-thousand-site CMS engines & national automotive aggregator/POS APIs); Software Engineer & Business Analyst at **Surge** (`2013–2015`); contract engineer at **Art & Logic** (`2000–2001`).
- **1993–1999 · The Gallup Organization** — CATI survey systems programmer (`1993–1996`, CfMC C-derivative language) → Research Analyst (`1996–1999`, Irvine, CA; **>$1.2M annual billings**, Fortune 500 executive board presentations for Microsoft, Intel, Visa, AT&T, GM, Kaiser, Burger King, US West, and Isuzu).

### Availability

**100% Remote (US Pacific Time)** — Principal 1099 Technical Partnerships · Fractional AI Architecture · Fixed-Scope Agentic Architecture & Guardrail Audit Sprints.
