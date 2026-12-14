---
name: noflowers
description: HyperEVM and Elysium verifiable carry, vault, and spillman capital-allocation games.
---

# NOFLOWERS Verifiable Games Agent

- **Live Origin**: https://noflowers.fyi
- **MCP Endpoint (Streamable HTTP)**: `https://noflowers.fyi/mcp`
- **A2A Agent Card (v1.0.0)**: `https://noflowers.fyi/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://noflowers.fyi/.well-known/x402.json` (6 resources)
- **Docs**: `https://noflowers.fyi/llms.txt`

## Live MCP Tools (7 total)

- `noflowers_games_scoreboard` (Live NOFLOWERS Games Scoreboard): Fetch the free live holosol.game.v1 verifiable scoreboard for all NOFLOWERS / Elysium 99901 games (carry, mYIELD, fee-keeper, arcade, NGU-EV
- `noflowers_carry_mixtape` (Hyperliquid x Montra Carry EV): Compute live Hyperliquid x Montra delta-neutral carry EV bps, capital-adjusted net APR after 2:1 split-margin haircut, 24h 86,400-block liqu
- `noflowers_myield` (Elysium mYIELD Vault & Staking): Compute live Elysium 99901 mYIELD vault AUM, sale-vs-marked spread, real on-chain MONTRA staking APR, NOFLOWERS inclusion radar, and unsigne
- `noflowers_fee_keeper` (NOFLOWERS FeeSplitter Keeper Bounty): Query live NOFLOWERS pushBountyBps, holder pot HYPE, FeeSplitter.distribute() staticcall diff, gas breakeven, and unsigned keeper calldata o
- `noflowers_obsidian_arcade` (ElysiumSpillman Channel & Sniper Tax): Build unsigned Quarter-402 ElysiumSpillman (0x0bb924396a717843e3ae28c546b55f35d69b9688) channel calldata, live LaunchHook sniper-tax decay a
- `noflowers_ngu_evm` (NGU Monotonic Floor Vaults): Evaluate 5/6 LIVE Elysium 99901 NGU monotonic-floor vaults (UndyingMemeWrap uNOFLOWERS 0x1b58...e320, FloorRatchetHook 0x36b3...b7c6, Apprec
- `noflowers_kelly_allocator` (Quarter-Kelly Multi-Game Allocator): Compute deterministic quarter-Kelly capital allocation across all positive-EV playable NOFLOWERS / Elysium games, allocating $0 to 0-bps uti

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
