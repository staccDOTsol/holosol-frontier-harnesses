---
name: holosol-rpc
description: Bare-metal Solana and 14-chain EVM SuperRPC node with free OpenRPC discovery and x402 v2 calls.
---

# Holosol Bare-Metal SuperRPC Agent

- **Live Origin**: https://rpc.holosol.xyz
- **MCP Endpoint (Streamable HTTP)**: `https://rpc.holosol.xyz/mcp`
- **A2A Agent Card (v1.0.0)**: `https://rpc.holosol.xyz/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://rpc.holosol.xyz/.well-known/x402.json` (14 resources)
- **Docs**: `https://rpc.holosol.xyz/llms.txt`

## Live MCP Tools (12 total)

- `holosol_claim_session` (Claim Universal 14-Chain RPC Session): Verify a confirmed deposit (native gas, USDC, USDT, USDG, or NOFLOWERS on any of 14 chains) and mint universal Zero-SDK plain RPC URLs (/s/<
- `holosol_chains` (List 14 Supported Blockchain Networks): List all 14 supported Solana + EVM chains (incl. Robinhood 4663) with endpoints, CAIP-2 IDs, and uncapped methods.
- `holosol_quote` (Quote Dynamic RPC Credit Price): Compute an exact live dynamic x402 v2 quote for any Solana or EVM JSON-RPC method and params.
- `holosol_funnel` (Inspect Live x402 Conversion Funnel): Fetch live x402 conversion funnel stages, structured drop-off reasons, and rolling /hr PMF rates.
- `holosol_rpc_call` (Execute 14-Chain JSON-RPC Call): Run free probe methods (getHealth, getVersion, eth_chainId, rpc.discover) directly or return live x402 v2 payment quote for any paid RPC met
- `holosol_pricing` (Get Live RPC Pricing & API Keys): Get live real-time dynamic break-even pricing, Stripe/USDC $1/$9/$29/$99 prepaid key packs, per-method multipliers, and uncapped method spec
- `holosol_fleet_stats` (Read Live Bare-Metal Fleet Telemetry): Get live Holosol fleet telemetry, burn vs revenue, and 3-tier bare-metal promotion progress.
- `holosol_arena_games` (List Live Positive-EV Ecosystem Games): Fetch live verifiable positive-EV games, /wrap up-only wrapper launchpad (torosol.fun/wrap, 62sN5ruW/Fwd8W2RJ/SP12tWFx + ETZVHjJs), active g

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
