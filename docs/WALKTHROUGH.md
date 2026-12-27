# Engineering Walkthrough & Technical Proof — MCP Agent Watchdog

This walkthrough presents sanitized technical contracts, live watchdog telemetry samples, honest paper-trading journal numbers, and verification gate outputs.

---

## 1. Sanitized MCP Tool Contract (`quick_triage` & `evaluate_crypto_setup`)

Instead of forcing an LLM to chain 8–12 separate market queries per wakeup, high-frequency tools aggregate pre-computed risk, ratchet, and catalyst state into a single compact JSON response:

```json
{
  "tool": "quick_triage",
  "arguments": {
    "symbols": "ASSET_A,ASSET_B",
    "side": "auto",
    "account_equity": 10000.0,
    "leverage": 3.0,
    "venue": "liquid_paper",
    "refresh_ratchets": true,
    "refresh_news": false
  },
  "response_excerpt": {
    "paper_only": true,
    "circuit_breaker": {
      "status": "ALLOW",
      "consecutive_losses": 1,
      "size_multiplier": 1.0,
      "daily_realized_dd_pct": -0.42
    },
    "active_ratchets": [
      {
        "symbol": "ASSET_A",
        "side": "long",
        "stage": "INITIAL",
        "continuation_score": 67,
        "recommended_action": "hold_under_watchdog"
      }
    ],
    "sniper_candidates": [
      {
        "symbol": "ASSET_B",
        "grade": "A",
        "l2_spread_bps": 2.4,
        "funding_carry_ok": true,
        "macro_blackout": false,
        "split_exit": { "tp1_pct": 50.0, "atr_1h_trail_mult": 1.35 }
      }
    ]
  }
}
```

---

## 2. Live Zero-Token Watchdog Telemetry & Wake Events (Sanitized)

Every `5s` (accelerating to `1s` near stops), the deterministic watchdog appends a telemetry snapshot to `data/watchdog_telemetry.jsonl` and writes a structured wake packet to `data/wake_events.jsonl` only when an exit or exhaustion threshold fires:

```json
{"ts":"2026-12-27T10:39:27+00:00","equity":9697.79,"open_pnl":-25.52,"avg_continuation_score":59.0,"per_symbol":{"ASSET_A":{"score":67.0,"pnl":-5.02,"stage":"INITIAL"},"ASSET_B":{"score":75.0,"pnl":-8.90,"stage":"INITIAL"},"ASSET_C":{"score":35.0,"pnl":-11.60,"stage":"INITIAL"}}}
```

```json
{
  "emitted_at": "2026-12-26T22:42:03+00:00",
  "event": "TRIPWIRE_WAKE_LLM",
  "reason": "rest_polling_interval",
  "wake_llm": true,
  "active_ratchets": 3,
  "ratchet_alerts": [
    {
      "ratchet_id": "asset_a_r_049c3f",
      "symbol": "ASSET_A",
      "side": "long",
      "event": "momentum_exhaustion_wake",
      "severity": "medium",
      "stage": "INITIAL",
      "continuation_score": 1,
      "exhaustion_streak": 13,
      "recommended_action": "check_news_and_evaluate_early_exit"
    }
  ]
}
```

---

## 3. Honest Paper-Trading Journal Snapshot

All results below are **paper-trading only**. The broker paper journal has not achieved positive net realized P&L yet — which is why `paper_only: true` remains locked.

- **Journal Records:** `58` paper trades (`52` closed), `51` equity snapshots.
- **Realized Paper P&L:** **`-$299.83`** (net negative, `$121.90` modeled fees).
- **Key Diagnostic Findings:** Post-trade MFE/MAE auto-audits exposed stop-breach clustering on volatile pairs, fee drag on short holding windows (`16–19 bps` round-trip), and simulator trailing-stop mismatches — directly driving the shift to wider `1.2x–1.5x` 1h ATR trails, maker-entry planning, and Python-enforced ratchets.

---

## 4. Verification & Test Suite Proof

```text
# Core MCP Server & Watchdog Suite (30,423 LOC: 19,162 src + 11,261 tests)
$ uv run pytest -q
351 passed in 7.3s

# Static Analysis & Architecture Caps
$ uv run ruff check src tests
All checks passed! (0 errors; every src module <= 300 lines)
```

---

## 5. What Is Intentionally Excluded

To keep this showcase clean and privacy-safe, source code, `.env` keys, live SQLite databases (`data/*.db`), raw JSONL logs, and local LAN IPs are excluded.
