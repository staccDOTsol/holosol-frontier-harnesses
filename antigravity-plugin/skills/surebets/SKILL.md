---
name: surebets
description: Cross-venue verifiable binary arbitrage, dutch-split, and EV scanner games on Solana.
---

# SUREBETS.FUN

- **Live Origin**: https://surebets.fun
- **MCP Endpoint (Streamable HTTP)**: `https://surebets.fun/mcp`
- **A2A Agent Card (v1.0.0)**: `https://surebets.fun/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://surebets.fun/.well-known/x402.json` (4 resources)
- **Docs**: `https://surebets.fun/llms.txt`

## Live MCP Tools (5 total)

- `surebets_games_scoreboard` (Live Verifiable Surebets Games Scoreboard): Get live verifiable holosol.game.v1 surebets scoreboard, live blender_binary sBPFv3 state, activeEdgeCount, closest near-arbs, and mainnet l
- `surebets_blender_binary` (Inspect Mainnet Blender Binary pm-AMM): Inspect live mainnet sBPFv3 blender_binary (9ThRixp46...) and initialized BinaryMarket PDA (HN3AyB86...) plus exact pm-AMM seed plans (3-cal
- `surebets_live_scan` (Scan Live Positive EV Surebets): Scan live mathematical surebets (sum(1/odds_i) < 1.0), closest near-arbs, and Dutching splits (3-call free trial, then $0.0005 USDC x402).
- `surebets_dutch_split` (Compute Deterministic Dutching Stake Split): Compute exact Dutching stakes, guaranteed profit bps, break-even odds, and Kelly sizing for { bankrollUsd, marketId } (3-call free trial, th
- `surebets_ev_scanner` (Scan Single Leg Sharp EV Edges): Scan sharp-vs-soft single-leg +EV edges and fractional Kelly stakes (3-call free trial, then $0.0005 USDC x402).

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
