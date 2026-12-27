# System Architecture — Autonomous AI Trading Desk & Watchdog

This document details the modular architecture, safety boundaries, watchdog state machine, and SQLite ledger topology of the paper-trading MCP platform.

---

## 1. Design Principle: Deterministic Guardrails Around an AI Brain

LLMs excel at synthesizing breaking news, macro context, and conflicting market signals, but they are expensive to poll continuously and unreliable at arithmetic. The codebase enforces a strict boundary:

- **Python (`$0` tokens, 24/7):** Fetches public REST market data, computes indicators and L2 slippage, enforces hard stops, manages trailing-stop ratchets, writes SQLite journals, and wakes the AI only on verified state transitions.
- **AI Agent (`Google Antigravity` / MCP Client):** Consumes compact, pre-validated MCP briefings (`quick_triage`, `desk_digest`, `evaluate_crypto_setup`), evaluates catalysts/news, and issues structured decisions gated by deterministic risk checks.
- **Hard Paper Lock:** `paper_only: true` is enforced in `config/risk_limits.json`; no unattended live-money execution path is enabled.

---

## 2. Codebase Topology (`30,423` LOC)

Every source module under `src/stock_trader/` adheres to a `<= 300`-line ceiling (`19,162` source LOC + `11,261` test LOC across `351` `pytest` tests):

| Subsystem | Key Modules | Responsibility |
| :--- | :--- | :--- |
| **MCP Server (`57` tools)** | `mcp_server.py`, `mcp_crypto_tools.py`, `mcp_crypto_v2_tools.py`, `mcp_crypto_v3_tools.py` | Stdio MCP transport (zero `stdout` pollution), exposing equities, perp risk, setup snipers, ratchets, news, triage, and journal tools. |
| **Risk & Circuit Breaker** | `risk.py`, `crypto_risk.py`, `circuit_breaker.py`, `crypto_correlation.py` | Fee/funding/liquidation gate, grade-weighted ATR sizing (`A+ 0.50%`, `A 0.35%`, `B 0.25%`), consecutive-loss throttling, daily `-2.0%` DD halt, and correlation book caps. |
| **Watchdog & Ratchet** | `crypto_watcher.py`, `tripwire_alerts.py`, `profit_ratchet.py`, `ratchet_enforcer.py` | Adaptive `5s`/`2s`/`1s` REST polling, mark-price hard-stop checks, closed-candle anti-fakeout, monotonic profit floor, and `0–100` continuation score. |
| **Setup & Strategy Engines** | `crypto_setup.py`, `maker_entry.py`, `levels_map.py`, `ng5_engines.py`, `crypto_scanner.py` | `4h+1h+15m` confluence, L2 spread veto, passive maker planning, round-number walls, and Top-50 universe scanning with `1D` regime + Dual `KER(14)`. |
| **Providers (Zero-Key REST)** | `hyperliquid.py`, `hl_tradfi.py`, `crypto_derivatives.py`, `macro_calendar.py`, `news_intel.py` | Public Hyperliquid `/info` (crypto + HIP-3 TradFi), cross-venue OI/liquidations (OKX/Bybit/Binance), Faireconomy macro shield, and multi-lane news feeds. |
| **Observability & Ledgers** | `journal.py`, `cost_ledger.py`, `trade_auditor.py`, `dashboard_server.py`, `dashboard_ui.py` | SQLite trade/equity/audit/LLM-cost tables and pure-SVG LAN dashboard (`0.0.0.0:8787`, zero external assets). |

---

## 3. Adaptive Zero-Token Watchdog Loop

Because local proxies can reject WebSockets (`HTTP 403`), the watchdog runs cleanly over HTTPS REST with adaptive sleep intervals:

```mermaid
flowchart TD
    POLL["REST Mark & Candle Poll<br/>(5s calm / 2s warm / 1s turbo)"] --> STOP{"Hard-Stop or Trail Breached?"}
    STOP -->|"Yes"| WAKE["Emit TRIPWIRE_WAKE_LLM<br/>to data/wake_events.jsonl"]
    STOP -->|"No"| RATCHET["Update 4-Stage Profit Ratchet<br/>& Continuation Score (0-100)"]
    RATCHET --> STALL{"15m Stall or Exhaustion Streak?"}
    STALL -->|"Yes"| WAKE
    STALL -->|"No"| TELEM["Append 240-Point Snapshot<br/>to watchdog_telemetry.jsonl"]
    TELEM --> DASH["Serve Pure-SVG LAN Phone Dashboard<br/>(0.0.0.0:8787 · 3.5s Cache)"]
    WAKE --> AI["Wake AI Agent -> 1-Call quick_triage<br/>MCP Tool Payload"]

    classDef watch fill:#14453d,stroke:#34d399,color:#f8fafc,stroke-width:2px
    classDef dec fill:#5c340a,stroke:#fbbf24,color:#f8fafc,stroke-width:2px
    classDef wake fill:#5c1926,stroke:#fb7185,color:#f8fafc,stroke-width:2px
    classDef ai fill:#3b1f5e,stroke:#c084fc,color:#f8fafc,stroke-width:2px
    classDef ui fill:#1e3a5f,stroke:#60a5fa,color:#f8fafc,stroke-width:2px
    classDef store fill:#1e293b,stroke:#94a3b8,color:#f8fafc,stroke-width:2px

    class POLL,RATCHET watch
    class STOP,STALL dec
    class WAKE wake
    class AI ai
    class DASH ui
    class TELEM store
```

- **State Durability:** Live ratchet state writes atomically to `data/ratchet_live_state.json`; telemetry streams to `data/watchdog_telemetry.jsonl`; wake triggers append to `data/wake_events.jsonl`.
- **Token Conservation:** On calm cycles, LLM spend is exactly `$0.00`. When woken, the agent calls `quick_triage` once to receive active ratchets, up to 3 trimmed setup readouts, and the latest 3 catalysts in a single compact payload.

---

## 4. SQLite Data Model & Verification Constraints

- **Broker Journal (`journal.py`):** Stores `trades` (`58` paper trades), `equity_snapshots` (`51` snapshots), `trade_audits` (MFE/MAE and 2-hour post-exit diagnostics), and `llm_costs` (per-call model pricing and 30-day rollups).
- **Blind-Replay Evaluation:** Runs `70/30` in-sample / out-of-sample walk-forward checks and post-trade MFE/MAE auto-audits so parameter changes are evaluated honestly before promotion.
- **No Cache Poisoning:** Automated test suites run exclusively against temporary databases and mocked HTTP fixtures; production `data/` files are never mutated during `pytest`.
- **Zero-CDN Dashboard:** The LAN dashboard HTML is verified by automated tests to contain zero external `http(s)://` links, rendering all equity and watchdog curves via inline SVG.
