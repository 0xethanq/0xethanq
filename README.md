<div align="center">

# 0xethanq

**Self-hosted crypto quant infrastructure & commit-pinned AI agent trading tooling**

[AstraQuant (`astraquant.top`)](https://astraquant.top/) · [TradeSkill (`tradeskill.si`)](https://tradeskill.si/)

</div>

---

## Ecosystem Architecture

A two-layer open ecosystem built for interactive and unattended crypto trading — **deterministic risk boundaries, local-first credentials, and reproducible builds**.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│  Layer 1 · Interactive AI Agent Skills (IDE / CLI)                      │
│  TradeSkill · https://tradeskill.si                                     │
│  110 bundled skills · 164 catalog entries · 16 CEXs & DEXs              │
│  Keyless funding scanner · Claude Code / Cursor / Codex / Windsurf      │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ Research, CLI ops & skill workflows
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  Layer 2 · 24/7 Self-Hosted Quant Terminals (v1.0.2 GA)                 │
│  AstraQuant · https://astraquant.top                                    │
│  V3 Multi-Playbook + 62 Fail-Closed Risk Guardrails + Backtest Workbench│
│  Single-venue isolation: OKX V5 · Gate.io V4 · Binance USDⓈ-M           │
└─────────────────────────────────────────────────────────────────────────┘
```

## Core Projects

| Project | Role | Live | Repository |
|---|---|---|---|
| **AstraQuant · OKX V5** | Self-hosted OKX perpetuals AI quant terminal (`v1.0.2 GA`) | [okx.astraquant.top](https://okx.astraquant.top/) | [`0xethanq/astra-quant-agent`](https://github.com/0xethanq/astra-quant-agent) |
| **AstraQuant · Gate V4** | Self-hosted Gate.io V4 USDT-M quant terminal | [gate.astraquant.top](https://gate.astraquant.top/) | [`0xethanq/astra-quant-gate`](https://github.com/0xethanq/astra-quant-gate) |
| **AstraQuant · Binance** | Self-hosted Binance USDⓈ-M quant terminal | [bn.astraquant.top](https://bn.astraquant.top/) | [`0xethanq/astra-quant-binance`](https://github.com/0xethanq/astra-quant-binance) |
| **TradeSkill** | 110 bundled / 164 catalog AI agent skills across 16 venues | [tradeskill.si](https://tradeskill.si/) | [`0xethanq/crypto-trading-skills`](https://github.com/0xethanq/crypto-trading-skills) |

## Quick Start

```sh
# Install official exchange & DEX skills for Claude Code, Cursor, Codex, or Windsurf
npx skills add 0xethanq/crypto-trading-skills

# Scan live cross-exchange perpetual funding rates & basis without API keys
python3 skills/tradeskill/scripts/funding_scanner.py --symbols BTC,ETH,SOL,HYPE
```

## Engineering Principles

- **Hypothesis vs. Enforcement**: Models analyze structure and veto risk; deterministic Python enforces 62 risk guardrails, position sizing, R:R floors, leverage caps, and exchange-side cloud stops.
- **Single-Venue Isolation**: Separate editions for OKX V5, Gate V4, and Binance USDⓈ-M eliminate cross-exchange margin-mode and order-lifecycle ambiguity.
- **Local-First Security**: API keys, passphrases, and private keys stay strictly on your own host or local official CLIs — never hosted on third-party servers.
- **Reproducible & Auditable**: Commit-pinned skills, SHA-256 package digests, manifest-verified releases, and fail-closed paper-trading defaults.

---

<div align="center">
<sub>Code over hype.</sub>
</div>
