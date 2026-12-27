# Autonomous AI-Agent MCP Tool Suite, Zero-Token Watchdog & Codex A/B Evaluation Harness

> **Project Status:** Personal Build (Dec 2026) — **Paper-trading only.** Private source code; public architecture, telemetry, and engineering walkthrough showcase.
> **Honest Performance Disclosure:** Realized paper P&L is **net negative** (`-$299.83` across `52` closed paper trades on the broker journal; the controlled `$100` Codex A/B forward checkpoint is also net negative across a small sample). The engineering value of this system is **risk guardrails, LLM cost discipline, 24/7 zero-token watchdog reliability, and honest evaluation** before risking live capital.

An event-driven Python 3.12 MCP tool suite (`57` stdio tools, `30,423` LOC) paired with a zero-token `5s` adaptive monitoring watchdog, a pure-SVG LAN phone dashboard, a SQLite trade and AI-cost ledger, and a controlled `systemd`-scheduled A/B evaluation harness comparing a deterministic rules bot against **OpenAI Codex**.

![MCP Watchdog Architecture](assets/01_mcp_watchdog_architecture.png)

---

## Why This Exists

Running an LLM in a tight polling loop over live market data burns token budgets on noise and hallucinates trades without execution guardrails. This project separates deterministic monitoring from AI judgment:

1. **Zero-Token Python Watchdog (`$0/day`):** Polls public REST feeds every `5s` (`2s` warm, `1s` turbo near stops), enforces hard-stop and monotonic profit-ratchet checks, and emits structured JSONL wake events only when a real threshold triggers.
2. **57-Tool MCP Server (`stdio`):** Gives AI agents (`Antigravity` and `OpenAI Codex`) deterministic math for fee/funding-aware risk gates, L2 spread checks, circuit breakers, trailing-stop splits, correlation caps, and 1-call compact briefings.
3. **Honest Evaluation & Cost Accounting:** Every AI decision logs token spend to SQLite (`llm_costs`), scoring strategy viability on `true_net_pnl = net_pnl - llm_cost` and keeping `paper_only: true` locked until out-of-sample expectancy is positive.

---

## Verified Snapshot & Metrics

| Metric | Verified Value |
| :--- | :--- |
| **MCP Server Codebase** | **`30,423` LOC** (`19,162` src + `11,261` tests; strict `300`-line file cap) |
| **Exposed MCP Tools** | **`57` stdio tools** (risk gate, circuit breaker, ratchet, scanner, news, triage, journal) |
| **Core Automated Tests** | **`351 / 351` passing `pytest` tests** (`ruff` clean, zero cache poisoning) |
| **A/B Evaluation Harness** | **`107 / 107` passing `pytest` tests** (`Rules 5m` vs. `OpenAI Codex 15m` via `systemd`) |
| **SQLite Paper Journal** | **`58` paper trades**, **`51` equity snapshots**, post-trade MFE/MAE auto-audits |
| **Realized Paper P&L (Honest)** | **`-$299.83`** across `52` closed paper trades; A/B checkpoint: Rules `-$2.47` vs. Codex `-$1.15` |
| **Watchdog Reliability** | **`0` failed polls / `0` quote gaps** across `181` rules scans and `59` Codex reviews |

---

## Controlled A/B Forward Evaluation (Rules vs. OpenAI Codex)

![Codex A/B Evaluation Summary](assets/02_codex_ab_evaluation.png)

Both profiles run as independent Linux `systemd --user` services against identical live Hyperliquid public feeds, `$100` simulated capital (`6 × $16.67` slots), `5 bps` execution buffer, `6.5/9.5 bps` maker/taker fees, `+2%` net target, `-1%` net stop, and a 5-hour maximum hold — each writing to its own isolated SQLite ledger and AI cost table.

---

## Core Engineering Highlights

- **Deterministic Pre-Trade Risk Gate & Circuit Breaker:** Blocks trades that fail fee/funding carry, L2 order-book slippage, or macro calendar blackouts; cuts sizing to `0.5x` after `2` consecutive losses and halts new entries at `3+` losses or `-2.0%` daily realized drawdown.
- **4-Stage Monotonic Profit Ratchet:** Tracks open positions through `INITIAL → PESSIMISTIC_LOCKED → TP1_50PCT_BANKED` with a deterministic `0–100` continuation score, `50/50` split exits, and a `15m` profit-stall guard.
- **Pure-SVG LAN Phone Dashboard:** Served on `0.0.0.0:8787` with `3.5s` polling, inline SVG equity and watchdog confidence curves, and zero external CDN or `http(s)://` asset requests (verified by automated test).
- **Blind-Replay & Post-Trade Auto-Auditor:** Runs `70/30` in-sample / out-of-sample walk-forward checks and audits closed trades for MFE/MAE and 2-hour post-exit drift (`trail_too_tight`, `stop_too_tight`, `well_timed`, `good_avoidance`).

---

## Documentation

- [**System Architecture (`docs/ARCHITECTURE.md`)**](docs/ARCHITECTURE.md) — MCP tool boundaries, watchdog state machine, risk gate math, SQLite schema, and `systemd` A/B isolation.
- [**Engineering Walkthrough & Proof (`docs/WALKTHROUGH.md`)**](docs/WALKTHROUGH.md) — Sanitized MCP tool schemas, live watchdog JSONL telemetry, A/B ledger breakdown, and `pytest` verification evidence.

---

## Author & Role

**Abdur Rahman** — Systems Builder & Developer.
Architected the 57-tool MCP server, zero-token Python watchdog, pure-SVG LAN dashboard, and `systemd` A/B evaluation harness; enforced strict `300`-line modular ceilings and honest paper-only verification gates across `458` passing automated tests.
