---
name: lping
description: LP Gobbler Solana concentrated-liquidity migration, Meteora DLMM range, and Kelly sizing games.
---

# LP Gobbler (lping.fun) Verifiable LP Games Agent

- **Live Origin**: https://lping.fun
- **MCP Endpoint (Streamable HTTP)**: `https://lping.fun/mcp`
- **A2A Agent Card (v1.0.0)**: `https://lping.fun/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://lping.fun/.well-known/x402.json` (4 resources)
- **Docs**: `https://lping.fun/llms.txt`

## Live MCP Tools (5 total)

- `lping_games_scoreboard` (Fetch Live Solana LP Games Scoreboard): Fetch the free live verifiable holosol.game.v1 scoreboard of all 4 LP Gobbler games (fee-APR, IL drag, 0.01% Gobbler migration arb, Meteora
- `lping_fee_gobbler` (Rank Solana LP Pools by Net APR): Rank live Solana LP pools by verified net fee-APR vs IL ($0.0005 USDC via x402 v2 or 3-call free trial; pass wallet pubkey for unsigned V0 l
- `lping_lp_migrate_arb` (Analyze 0.01% Gobbler LP Migration Arb): Analyze 37-DEX to 0.01% Gobbler LP migration rake arb ($0.0006 USDC via x402 v2 or 3-call free trial; pass wallet pubkey for unsigned V0 lp-
- `lping_meteora_dlmm_range` (Compute Meteora DLMM Bin Range Plan): Compute Meteora DLMM bin range and Whirlpool tick plan ($0.0005 USDC via x402 v2 or 3-call free trial; pass wallet pubkey for unsigned V0 lp
- `lping_kelly_allocator` (Plan Fractional Kelly Solana LP Allocation): Plan fractional-Kelly Solana LP capital allocation tx ($0.0006 USDC via x402 v2 or 3-call free trial; pass wallet pubkey for unsigned V0 lp-

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
