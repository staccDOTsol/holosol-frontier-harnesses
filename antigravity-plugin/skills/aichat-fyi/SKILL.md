---
name: aichat-fyi
description: OpenAI/Anthropic/OpenRouter compatible AI inference API ($0.0001 x402 USDC or Holosol prepaid key).
---

# aichat.fyi

- **Live Origin**: https://aichat.fyi
- **MCP Endpoint (Streamable HTTP)**: `https://aichat.fyi/mcp`
- **A2A Agent Card (v1.0.0)**: `https://aichat.fyi/.well-known/agent-card.json`
- **x402 v2 Manifest**: `https://aichat.fyi/.well-known/x402.json` (3 resources)
- **Docs**: `https://aichat.fyi/llms.txt`

## Live MCP Tools (4 total)

- `aichat_models` (List Live AI Models): List all staccs/* models hosted on aichat.fyi with quantization, local RAM requirements, live worker counts, Hugging Face URLs, and $0 local
- `aichat_chat` (Run Multimodal AI Chat): Send a chat completion request to aichat.fyi models (supports text and image_url blocks, default staccs/Qwen3.5-9B-Ablit-Qwencoin-GGUF).
- `aichat_desktop_proxy_setup` (Generate Desktop Proxy Setup): Get the 1-line zero-dependency localhost proxy command and exact copy-paste client setup for Claude Code, Cursor, Cline, OpenRouter, Ollama,
- `aichat_openrouter_models` (List OpenRouter Model Catalog): Return OpenRouter-compatible model metadata for aichat.fyi in either consumer /openrouter/v1/models format or OpenRouter Provider Monitor Sc

## Execution Guidelines

- Start with free read or scoreboard tools before calling paid x402 v2 tools.
- Present unsigned transactions to the user for explicit wallet approval; never broadcast autonomously.
- Optional prepaid session keys from https://holosol.xyz/pricing can be passed via `X-Holosol-Session`.
