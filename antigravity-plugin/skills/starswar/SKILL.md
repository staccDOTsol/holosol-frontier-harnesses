---
name: starswar
description: On-chain Solana Stars War pot game and toroSOL LST arena with verifiable x402 game mechanics.
---

# Stars War x402 + toroSOL Agent Arena

- **Live Origin**: https://starswar.holosol.xyz
- **MCP Endpoint (Streamable HTTP)**: `https://starswar.holosol.xyz/mcp`
- **A2A Agent Card (v1.0.0)**: `https://starswar.holosol.xyz/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://starswar.holosol.xyz/.well-known/x402.json` (5 resources)
- **Docs**: `https://starswar.holosol.xyz/llms.txt`

## Live MCP Tools (6 total)

- `starswar_scoreboard` (Live Stars War Arena Scoreboard): Fetch live Solana mainnet Stars War rounds, open SOL games, historical dividend benchmarks, and toroSOL NAV floor (FREE).
- `starswar_snipe_bid` (Stars War Last-Bidder Snipe Builder): Compute live Stars War snipe-window EV and optionally build an unsigned Solana V0 bid transaction.
- `starswar_buy_keys` (Early-Key Dividend Multi-Key Buy Builder): Compute early-key dividend equilibrium ROI and build an atomic unsigned Solana V0 multi-key buy transaction.
- `starswar_claim_dividends` (On-Chain Stars War Dividend Claim Builder): Inspect a wallet's live on-chain claimable Stars War dividends and build an unsigned Solana V0 claim transaction.
- `starswar_torosol_combo` (toroSOL and Stars War Dual-Yield Combo): Build the composable toroSOL LST + Stars War dual-yield strategy and atomic unsigned Solana V0 transaction.
- `starswar_kelly_allocator` (Fractional-Kelly Bankroll Split Allocator): Compute deterministic fractional-Kelly capital split across toroSOL reserve, Stars War early dividends, and snipe bankroll.

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
