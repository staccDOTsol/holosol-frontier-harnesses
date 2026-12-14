---
name: wakinggames
description: Verifiable Zoo diploid Mendelian creature hatchery, breeding, and combat duel engine on D1.
---

# Waking Games Zoo Agent

- **Live Origin**: https://wakinggames.games
- **MCP Endpoint (Streamable HTTP)**: `https://wakinggames.games/mcp`
- **A2A Agent Card (v1.0.0)**: `https://wakinggames.games/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://wakinggames.games/.well-known/x402.json` (2 resources)
- **Docs**: `https://wakinggames.games/llms.txt`

## Live MCP Tools (6 total)

- `zoo_hatch_starter` (Hatch Free Starter Egg): Hatch a free deterministic 10-locus Mendelian starter creature persisted to Waking Games Zoo D1.
- `zoo_leaderboard` (Get Zoo Arena Leaderboard): Fetch the live D1 creature arena leaderboard ranked by duel wins and total stats.
- `zoo_get_creature` (Inspect Creature Phenotype and Lineage): Read a creature's 10-locus diploid genotype, derived 6 stats, rarity tier, and recursive lineage tree.
- `zoo_breed_preview` (Compute Mendelian Breed Outcome): Preview deterministic Mendelian inheritance and derived stats for two parent creatures without mutating D1.
- `zoo_duel_x402` (Run Paid Arena Duel via x402): Paid x402 v2 endpoint ($0.01 USDC) resolving a verifiable 6-round arena duel and updating D1 leaderboard rankings.
- `zoo_breed_x402` (Run Paid AI Phenotype Fusion via x402): Paid x402 v2 endpoint ($0.01 USDC) breeding two parents with Mendelian genetics and aichat.fyi fusion lore persisted to D1.

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
