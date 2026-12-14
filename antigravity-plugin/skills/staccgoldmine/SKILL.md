---
name: staccgoldmine
description: Verifiable Kash L2 prediction-market and parimutuel capital-allocation games on Solana.
---

# STACC GOLDMINE (Verifiable Kash L2 Games Agent)

- **Live Origin**: https://staccgoldmine.fun
- **MCP Endpoint (Streamable HTTP)**: `https://staccgoldmine.fun/mcp`
- **A2A Agent Card (v1.0.0)**: `https://staccgoldmine.fun/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://staccgoldmine.fun/.well-known/x402.json` (3 resources)
- **Docs**: `https://staccgoldmine.fun/llms.txt`

## Live MCP Tools (8 total)

- `goldmine_games_scoreboard` (Kash Verifiable Games Scoreboard): Fetch live holosol.game.v1 verifiable stats scoreboard: active Kash pots, exact L2 and UI EV bps, positive-EV thresholds, and mainnet receip
- `goldmine_game_ev_calc` (Kash L2 Curve EV Calculator): Compute exact BigInt Kash L2 curve payout multiplier, honest L2/UI/custom EV bps, break-even win probability, positive-EV pot threshold, and
- `goldmine_game_kelly_allocator` (Slippage Aware Kelly Capital Allocator): Compute slippage-aware fractional Kelly capital allocation across live active Kash markets for a given bankrollUsdc and priorMode.
- `goldmine_game_play_tx` (Unsigned Solana Kash Play Builder): Build an unsigned non-custodial Solana Kash buy or sell transaction with mainnet simulation diff (never broadcasts, never targets closed mon
- `goldmine_hot_plays` (Live Mainnet Kash Hot Plays): Fetch live Solana mainnet Kash prediction market plays, true payout multipliers ($5/$25/$100), reserve pots, and edge deltas.
- `goldmine_beacon` (Unsigned Opportunity Beacon Feed): Fetch the ranked unsigned-tx opportunity beacon, live Solana slot, and on-chain capability flags.
- `goldmine_rpc_health` (Solana Multi RPC Pool Health): Check live multi-RPC pool health across Holosol SuperRPC primary and fallback endpoints (zero keys exposed).
- `goldmine_tx_catalog` (Unsigned Solana Transaction Action Catalog): List supported non-custodial unsigned Solana transaction action templates available on POST /api/tx/build.

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
