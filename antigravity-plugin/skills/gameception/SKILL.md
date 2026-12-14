---
name: gameception
description: Unified Games-Inside-Games meta-arena aggregating 25 live verifiable EV games across 3 Workers.
---

# Gameception Verifiable Meta-Arena

- **Live Origin**: https://gameception.games
- **MCP Endpoint (Streamable HTTP)**: `https://gameception.games/mcp`
- **A2A Agent Card (v1.0.0)**: `https://gameception.games/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://gameception.games/.well-known/x402.json` (4 resources)
- **Docs**: `https://gameception.games/llms.txt`

## Live MCP Tools (5 total)

- `gameception_scoreboard` (Live Cross-Arena Verifiable Game Scoreboard): Return live aggregated EV bps, playable status, and chain telemetry across Wave 0, Qwencoin, and Holosol Combos (free).
- `gameception_meta_allocator` (Cross-Arena Quarter-Kelly Meta Allocator): Compute deterministic quarter-Kelly allocation across all live positive-EV verifiable games aggregated from Wave 0, Qwencoin, and Holosol Co
- `gameception_wave0_eval` (Evaluate Live Wave 0 EVM & Solana Game): Evaluate any live Wave 0 + Wave 2 immutable EVM or Solana contract (StacHYPE, JACKPOT, Protected-v4, ZooPass, cc-vrf, DlpVault) with Kelly s
- `gameception_qwencoin_eval` (Evaluate Qwencoin QWork & Inference Arb): Evaluate live Qwencoin QWork/1 PoW mining, aichat.fyi micro-PoW inference arbitrage, and Hashfun dual-curve SHA-256 fork mining EV. (x402 $0
- `gameception_combo_quote` (Quote Cross-Game Atomic Intercomposition): Evaluate live cross-game atomic Solana + DeFi intercomposition combos from Holosol Combos with exact post-fee net EV bps and sizing. (x402 $

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
