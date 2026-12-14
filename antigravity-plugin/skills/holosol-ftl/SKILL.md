---
name: holosol-ftl
description: FTL atomic multi-DEX LP composer and hot pool scanner with 32 MCP tools and SEP-1865 MCP Apps.
---

# FTL Atomic LP & Composer Agent

- **Live Origin**: https://ftl.holosol.xyz
- **MCP Endpoint (Streamable HTTP)**: `https://ftl.holosol.xyz/mcp`
- **A2A Agent Card (v1.0.0)**: `https://ftl.holosol.xyz/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://ftl.holosol.xyz/.well-known/x402.json` (32 resources)
- **Docs**: `https://ftl.holosol.xyz/llms.txt`

## Live MCP Tools (32 total)

- `ftl_lp_zap_in` (Build atomic 1-tx Solana LP zap-in via lp-zap v4): Builds an unsigned single-transaction atomic Solana LP Zap-In (SOL swap + pool deposit) composed via mainnet lp-zap v4 (ETZVHjJsKTN6xdByfuEm
- `ftl_lp_zap_out` (Build 1-tx atomic Solana LP zap-out to SOL or USDC): Withdraws a Solana LP position and atomically swaps output token leg(s) back to SOL or USDC in a single unsigned transaction composed via ma
- `ftl_lp_rebalance` (Rebalance Solana CLMM or DLMM LP range atomically): Plans and compiles a single-transaction atomic CLMM/DLMM concentrated liquidity range rebalance through FTL lp-zap (ETZVHjJsKTN6xdByfuEmaNmx
- `ftl_lp_migrate` (Migrate Solana LP atomically across 37 DEX venues): Plan and build an atomic cross-venue Solana LP migration transaction via mainnet lp-zap v4 (ETZVHjJsKTN6xdByfuEmaNmxmYDzpp8LmiTzpNqX4AnQ, 1
- `ftl_composer_intent` (Compile Solana intent into simulated atomic lp-zap v0 tx): Compiles a natural-language Solana intent into an unsigned V0 atomic transaction composed via mainnet lp-zap (ETZVHjJsKTN6xdByfuEmaNmxmYDzpp
- `ftl_composer_batch` (Compose up to 8 Solana CPI steps with live delta patching): Wraps 1 to 8 Solana instructions into a single atomic mainnet lp-zap v4 CPI instruction (ETZVHjJsKTN6xdByfuEmaNmxmYDzpp8LmiTzpNqX4AnQ, 1 bp
- `ftl_composer_learn` (Analyze Solana programs via IDL and live transactions): Greedy and optimistic Solana program reverse-engineer. Runs parallel Anchor or shipped IDL inflate, ProgramData ELF metadata inspection, and
- `ftl_composer_diagnose` (Diagnose failed Solana transactions with repair hints): Forensic analysis for failed Solana transactions by signature, serialized base64 tx, RPC error/logs, or instruction steps. Decodes runtime,

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
