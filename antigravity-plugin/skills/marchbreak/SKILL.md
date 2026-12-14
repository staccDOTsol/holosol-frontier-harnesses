---
name: marchbreak
description: Structured forensic Solana evidence dataset query API and archival trace verification tools.
---

# March Break Forensic Evidence Agent

- **Live Origin**: https://marchbreak.fun
- **MCP Endpoint (Streamable HTTP)**: `https://marchbreak.fun/mcp`
- **A2A Agent Card (v1.0.0)**: `https://marchbreak.fun/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://marchbreak.fun/.well-known/x402.json` (1 resource)
- **Docs**: `https://marchbreak.fun/llms.txt`

## Live MCP Tools (3 total)

- `marchbreak_evidence_summary` (Get March Break forensic evidence summary): Free summary of the Pump.fun Q1 & April 2024 Solana mempool cutover forensic archive, Zenodo DOI 10.5281/zenodo.25105435, and PubPeer link.
- `marchbreak_evidence_files` (List downloadable March Break evidence files): Free list of all 13 verified CSV, JSON, Markdown, Python, PNG, and ZIP artifacts under /evidence/*.
- `marchbreak_evidence_query` (Query filtered Pump.fun Q1 and April evidence): Paid ($0.001 USDC via x402 v2 at POST https://marchbreak.fun/api/x402/evidence-query) structured filtered queries over pumpfun-q1-rates.csv,

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
