---
name: tikpump
description: Live 9:16 Solana launch velocity feed, Crystal Plum AI trend clips, and 1-tap Solana Actions Blinks.
---

# TikPump Live Launch Feed

- **Live Origin**: https://tikpump.video
- **MCP Endpoint (Streamable HTTP)**: `https://tikpump.video/mcp`
- **A2A Agent Card (v1.0.0)**: `https://tikpump.video/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://tikpump.video/.well-known/x402.json` (2 resources)
- **Docs**: `https://tikpump.video/llms.txt`

## Live MCP Tools (4 total)

- `tikpump_feed_live` (Read Live 9:16 Solana Launch Feed): Read the live TikPump vertical feed combining playable Solana launches on torosol.fun, Crystal Plum R2 AI trend clips, and live Holosol Puls
- `tikpump_trends_velocity` (Rank Live Trend Velocity Derivatives): Compute d1 velocity, d2 acceleration, d3 jerk, inflection flags, and Mayhem early curve gates across live launches and AI trend clips.
- `tikpump_clip_card` (Synthesize 9:16 AI Trend Clip Card): Generate a crisp 9:16 SVG vertical trend clip card, art prompt, launch metadata JSON, and unsigned Solana Action Blink URL.
- `tikpump_launch_blink` (Get Solana Action Blink For Clip): Return the live Solana Actions v2.4 Blink URL and preselected 0.25 SOL trade disclosure for any playable clip mint.

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
