# Autonomous AI Trading Desk & Zero-Token Watchdog (Paper-Only)

> **Project Status:** Personal Build (Dec 2026) — **Paper-trading only.** Private source code; public architecture, telemetry, and engineering walkthrough showcase.
> **Honest Performance Disclosure:** Realized paper P&L is **net negative** (`-$299.83` across `52` closed paper trades on the broker paper journal). The engineering value of this system is **risk guardrails, LLM cost discipline, 24/7 zero-token watchdog reliability, and honest evaluation** before risking live capital.

An event-driven Python 3.12 Model Context Protocol (MCP) tool suite (`57` stdio tools, `30,423` LOC) paired with a zero-token `5s` adaptive monitoring watchdog, a pure-SVG LAN phone dashboard, a blind-replay evaluation harness, and a SQLite trade and AI-cost ledger.

```mermaid
flowchart LR
    subgraph AI["1. On-Demand AI Agent & Evals"]
        AG["Google Antigravity MCP Client<br/>1-Call quick_triage & desk_digest<br/>Zero Polling Spend on Calm Cycles"]
        EVAL["Blind-Replay & Auto-Auditor<br/>70/30 IS/OOS Walk-Forward<br/>Post-Trade MFE/MAE & 2h Drift"]
    end

    subgraph MCP["2. 57-Tool MCP Server & Guardrails (Python 3.12)"]
        RISK["Pre-Trade Risk Gate<br/>Fee/Funding Veto · L2 Slippage<br/>Macro Blackout · paper_only: true"]
        CB["Circuit Breaker<br/>2 Losses -> 0.5x Size<br/>3+ Losses / -2.0% DD -> Halt"]
        RATCH["Trailing-Stop & 4-Stage Ratchet<br/>50/50 TP1 · 1.2x-1.5x ATR<br/>Monotonic Floor + 0-100 Score"]
        FEEDS["Zero-Key Public REST Feeds<br/>Hyperliquid /info · OKX/Bybit OI<br/>Macro Calendar & News Lanes"]
    end

    subgraph WATCH["3. Zero-Token 5s Watchdog & LAN UI ($0 LLM)"]
        LOOP["Adaptive Polling Doorbell<br/>5s Calm / 2s Warm / 1s Turbo<br/>Emits wake_events.jsonl"]
        DASH["Pure-SVG LAN Phone Dashboard<br/>0.0.0.0:8787 · 3.5s Refresh<br/>Zero External CDN Assets"]
    end

    subgraph STORE["4. Persistent SQLite Ledgers"]
        DB[("SQLite Paper & AI Cost Ledger<br/>58 Paper Trades · 51 Snapshots<br/>true_net_pnl = net_pnl - llm_cost")]
    end

    AG <-->|"Stdio JSON-RPC (57 Tools)"| RISK
    RISK --> CB --> RATCH
    FEEDS --> RISK
    FEEDS --> LOOP
    LOOP -->|"High-Signal Wake Event"| AG
    LOOP --> RATCH
    LOOP --> DASH
    RATCH --> DB
    EVAL <--> DB

    classDef ai fill:#3b1f5e,stroke:#c084fc,color:#f8fafc,stroke-width:2px
    classDef mcp fill:#1e3a5f,stroke:#60a5fa,color:#f8fafc,stroke-width:2px
    classDef guard fill:#5c340a,stroke:#fbbf24,color:#f8fafc,stroke-width:2px
    classDef watch fill:#14453d,stroke:#34d399,color:#f8fafc,stroke-width:2px
    classDef store fill:#1e293b,stroke:#94a3b8,color:#f8fafc,stroke-width:2px

    class AG,EVAL ai
    class RISK,RATCH,FEEDS mcp
    class CB guard
    class LOOP,DASH watch
    class DB store

    style AI fill:none,stroke:#c084fc,stroke-width:2px,stroke-dasharray:5 5
    style MCP fill:none,stroke:#60a5fa,stroke-width:2px,stroke-dasharray:5 5
    style WATCH fill:none,stroke:#34d399,stroke-width:2px,stroke-dasharray:5 5
    style STORE fill:none,stroke:#94a3b8,stroke-width:2px,stroke-dasharray:5 5
```

---

## Why This Exists

Running an LLM in a tight polling loop over live market data burns token budgets on noise and hallucinates trades without execution guardrails. This project separates deterministic monitoring from AI judgment:

1. **Zero-Token Python Watchdog (`$0/day`):** Polls public REST feeds every `5s` (`2s` warm, `1s` turbo near stops), enforces hard-stop and monotonic profit-ratchet checks, and emits structured JSONL wake events only when a real threshold triggers.
2. **57-Tool MCP Server (`stdio`):** Gives AI agents deterministic math for fee/funding-aware risk gates, L2 spread checks, circuit breakers, trailing-stop splits, correlation caps, and 1-call compact briefings.
3. **Honest Evaluation & Cost Accounting:** Logs AI token spend to SQLite (`llm_costs`), scores strategy viability on `true_net_pnl = net_pnl - llm_cost`, and keeps `paper_only: true` locked until out-of-sample expectancy is positive.

---

## Verified Snapshot & Metrics

| Metric | Verified Value |
| :--- | :--- |
| **MCP Server Codebase** | **`30,423` LOC** (`19,162` src + `11,261` tests; strict `300`-line file cap) |
| **Exposed MCP Tools** | **`57` stdio tools** (risk gate, circuit breaker, ratchet, scanner, news, triage, journal) |
| **Automated Test Suite** | **`351 / 351` passing `pytest` tests** (`ruff` clean, zero cache poisoning) |
| **SQLite Paper Journal** | **`58` paper trades**, **`51` equity snapshots**, post-trade MFE/MAE auto-audits |
| **Realized Paper P&L (Honest)** | **`-$299.83`** across `52` closed paper trades (paper-only lock active) |
| **Observability** | Zero-CDN inline SVG LAN dashboard (`0.0.0.0:8787`, `3.5s` refresh) + 240-point JSONL telemetry |

---

## Core Engineering Highlights

- **Deterministic Pre-Trade Risk Gate & Circuit Breaker:** Blocks trades that fail fee/funding carry, L2 order-book slippage, or macro calendar blackouts; cuts sizing to `0.5x` after `2` consecutive losses and halts new entries at `3+` losses or `-2.0%` daily realized drawdown.
- **4-Stage Monotonic Profit Ratchet:** Tracks open positions through `INITIAL → PESSIMISTIC_LOCKED → TP1_50PCT_BANKED` with a deterministic `0–100` continuation score, `50/50` split exits, and a `15m` profit-stall guard.
- **Pure-SVG LAN Phone Dashboard:** Served on `0.0.0.0:8787` with `3.5s` polling, inline SVG equity and watchdog confidence curves, and zero external CDN or `http(s)://` asset requests (verified by automated test).
- **Blind-Replay & Post-Trade Auto-Auditor:** Runs `70/30` in-sample / out-of-sample walk-forward checks and audits closed trades for MFE/MAE and 2-hour post-exit drift (`trail_too_tight`, `stop_too_tight`, `well_timed`, `good_avoidance`).

---

## Documentation

- [**System Architecture (`docs/ARCHITECTURE.md`)**](docs/ARCHITECTURE.md) — MCP tool boundaries, watchdog state machine, risk gate math, and SQLite schema.
- [**Engineering Walkthrough & Proof (`docs/WALKTHROUGH.md`)**](docs/WALKTHROUGH.md) — Sanitized MCP tool schemas, live watchdog JSONL telemetry, honest paper journal breakdown, and `pytest` verification evidence.

---

## Author & Role

**Abdur Rahman** — Systems Builder & Developer.
Architected the 57-tool MCP server, zero-token Python watchdog, pure-SVG LAN dashboard, and blind-replay evaluation suite; enforced strict `300`-line modular ceilings and honest paper-only verification gates across `351` passing automated tests.
