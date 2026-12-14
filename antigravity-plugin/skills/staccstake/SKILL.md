---
name: staccstake
description: Unified Solana staking and Up-Only LST hub for toroSOL 0% NAV Sanctum mints and stacSOL telemetry.
---

# staccstake.fun Up-Only LST & Staking Hub Agent

- **Live Origin**: https://staccstake.fun
- **MCP Endpoint (Streamable HTTP)**: `https://staccstake.fun/mcp`
- **A2A Agent Card (v1.0.0)**: `https://staccstake.fun/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://staccstake.fun/.well-known/x402.json` (1 resource)
- **Docs**: `https://staccstake.fun/llms.txt`

## Live MCP Tools (4 total)

- `staccstake_live_telemetry` (Live toroSOL & stacSOL Mainnet Telemetry): Free live Solana mainnet read of toroSOL and stacSOL Sanctum SP12tWFx StakePools, NAV floors, backing SOL, withheld Token-2022 fees, epoch p
- `staccstake_games_scoreboard` (staccstake Verifiable Scoreboard (holosol.game.v1)): Free holosol.game.v1 scoreboard exposing live verifiable staking carry metrics, on-chain accounts, and verifyCurl commands.
- `staccstake_torosol_mint_blink` (toroSOL 0% NAV Mint Solana Action v2.4 Card): Free Solana Actions v2.4 Blink card and endpoint details for non-custodial 0% direct NAV toroSOL minting on Sanctum SP12tWFx.
- `staccstake_stake_carry` (Up-Only LST Stake-Carry & Kelly Sizing ($0.0005 x402)): Paid x402 v2 ($0.0005 USDC) deterministic carry comparison across native SOL stake, toroSOL 0% NAV Sanctum mint, and stacSOL 6.9% burn pool,

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
