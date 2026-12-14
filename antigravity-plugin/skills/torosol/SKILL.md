---
name: torosol
description: toroSOL Up-Only Token-2022 LST on Sanctum SP12tWFx, /wrap launcher, and 27 verifiable MCP tools.
---

# torosol.fun (toroSOL Verifiable x402 Capital Games + StakePool Agent)

- **Live Origin**: https://torosol.fun
- **MCP Endpoint (Streamable HTTP)**: `https://torosol.fun/mcp`
- **A2A Agent Card (v1.0.0)**: `https://torosol.fun/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://torosol.fun/.well-known/x402.json` (9 resources)
- **Docs**: `https://torosol.fun/llms.txt`

## Live MCP Tools (27 total)

- `get_protocol_state` (Get Live toroSOL Protocol State): Fetch live toroSOL NAV, live epoch-scheduled fee telemetry, StakePool backing, 24h DEX volume, and Orca pools.
- `list_assets` (List Live toroSOL and Wrap Assets): List all live toroSOL, LaunchedLst, and recursive PR #694 WrapVault assets with 3-rail fees, authorities, and sparklines.
- `get_candles` (Get On-Chain OHLCV Candles): Fetch real on-chain OHLCV candles with monotonic NAV floor overlay and burn markers.
- `list_events` (List Live Protocol Burn Events): Fetch live decoded Anchor emit_cpi! + Token-2022 Burn + Swap + 60/40 Crank events.
- `get_portfolio` (Inspect Wallet toroSOL Portfolio): Inspect a Solana wallet across SOL, toroSOL, LaunchedLsts, and WrapVaults with auto floor gain and holder rank.
- `list_lp_pools` (List Orca Whirlpool LP Pools): List live Orca Whirlpool CLMM pools in the toroSOL Kingmaker fleet with TVL, tick state, and fee rates.
- `list_bounties` (List Live Keeper Searcher Bounties): List live permissionless searcher & keeper bounties (withheld balances, OOR pairs, bounty pools, Dutch auctions, RouterFeeVault).
- `get_tx_status` (Check Solana Transaction Status): Check Solana mainnet confirmation status for a transaction signature.

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
