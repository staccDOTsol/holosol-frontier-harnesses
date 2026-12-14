# Holosol 16-Domain Frontier Agent Catalogue

All 16 remote services below run live on Streamable HTTP MCP (`2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`), A2A `1.0.0` (`/.well-known/agent-card.json`), x402 v2 exact settlement (`/.well-known/x402.json`), and Agent Skills `0.2.0` (`/.well-known/agent-skills/index.json`).

## Live 16-Domain Service Directory

| Slug | Live Host | MCP Endpoint | Live Tools | x402 Routes | Focus |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `holosol` | [holosol.xyz](https://holosol.xyz) | `https://holosol.xyz/mcp` | 12 | 14 | 14-chain SuperRPC gateway, x402 v2 paywall, Stripe/MPP prepaid packs, and Holosol ecosystem hub. |
| `holosol-rpc` | [rpc.holosol.xyz](https://rpc.holosol.xyz) | `https://rpc.holosol.xyz/mcp` | 12 | 14 | Bare-metal Solana and 14-chain EVM SuperRPC node with free OpenRPC discovery and x402 v2 calls. |
| `holosol-ftl` | [ftl.holosol.xyz](https://ftl.holosol.xyz) | `https://ftl.holosol.xyz/mcp` | 32 | 32 | FTL atomic multi-DEX LP composer and hot pool scanner with 32 MCP tools and SEP-1865 MCP Apps. |
| `aichat-fyi` | [aichat.fyi](https://aichat.fyi) | `https://aichat.fyi/mcp` | 4 | 3 | OpenAI/Anthropic/OpenRouter compatible AI inference API ($0.0001 x402 USDC or Holosol prepaid key). |
| `torosol` | [torosol.fun](https://torosol.fun) | `https://torosol.fun/mcp` | 27 | 9 | toroSOL Up-Only Token-2022 LST on Sanctum SP12tWFx, /wrap launcher, and 27 verifiable MCP tools. |
| `lping` | [lping.fun](https://lping.fun) | `https://lping.fun/mcp` | 5 | 4 | LP Gobbler Solana concentrated-liquidity migration, Meteora DLMM range, and Kelly sizing games. |
| `staccgoldmine` | [staccgoldmine.fun](https://staccgoldmine.fun) | `https://staccgoldmine.fun/mcp` | 8 | 3 | Verifiable Kash L2 prediction-market and parimutuel capital-allocation games on Solana. |
| `noflowers` | [noflowers.fyi](https://noflowers.fyi) | `https://noflowers.fyi/mcp` | 7 | 6 | HyperEVM and Elysium verifiable carry, vault, and spillman capital-allocation games. |
| `surebets` | [surebets.fun](https://surebets.fun) | `https://surebets.fun/mcp` | 5 | 4 | Cross-venue verifiable binary arbitrage, dutch-split, and EV scanner games on Solana. |
| `starswar` | [starswar.holosol.xyz](https://starswar.holosol.xyz) | `https://starswar.holosol.xyz/mcp` | 6 | 5 | On-chain Solana Stars War pot game and toroSOL LST arena with verifiable x402 game mechanics. |
| `gameception` | [gameception.games](https://gameception.games) | `https://gameception.games/mcp` | 5 | 4 | Unified Games-Inside-Games meta-arena aggregating 25 live verifiable EV games across 3 Workers. |
| `staccstake` | [staccstake.fun](https://staccstake.fun) | `https://staccstake.fun/mcp` | 4 | 1 | Unified Solana staking and Up-Only LST hub for toroSOL 0% NAV Sanctum mints and stacSOL telemetry. |
| `dcssquared` | [dcssquared.com](https://dcssquared.com) | `https://dcssquared.com/mcp` | 5 | 1 | Dunn Creative Services firewalled B2B systems, ML quantization, Lean 4 formal audits, and GPU tooling. |
| `marchbreak` | [marchbreak.fun](https://marchbreak.fun) | `https://marchbreak.fun/mcp` | 3 | 1 | Structured forensic Solana evidence dataset query API and archival trace verification tools. |
| `tikpump` | [tikpump.video](https://tikpump.video) | `https://tikpump.video/mcp` | 4 | 2 | Live 9:16 Solana launch velocity feed, Crystal Plum AI trend clips, and 1-tap Solana Actions Blinks. |
| `wakinggames` | [wakinggames.games](https://wakinggames.games) | `https://wakinggames.games/mcp` | 6 | 2 | Verifiable Zoo diploid Mendelian creature hatchery, breeding, and combat duel engine on D1. |

## Operating Rules

1. Prefer free read and telemetry tools before invoking paid x402 endpoints.
2. Never broadcast on-chain transactions autonomously; every DeFi or Blink tool returns an unsigned Solana or EVM transaction for explicit user wallet approval.
3. For authenticated API calls across Holosol, aichat.fyi, and sibling services without per-request x402 signing, pass an optional prepaid token via the `X-Holosol-Session` header (unlocked at https://holosol.xyz/pricing).
4. Never print, log, or commit private keys, seed phrases, or API secrets.
5. Verify on-chain claims directly via returned `verifyCurl` commands or live RPC reads on `holosol.xyz/rpc` and `rpc.holosol.xyz`.
