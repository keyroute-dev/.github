# KeyRoute

Unified LLM API gateway built for coding agents (Claude Code, Codex CLI, Cursor, Cline, OpenCode) and SDKs.

- **Website & Console**: [keyroute.dev](https://keyroute.dev)
- **Models & Pricing**: [keyroute.dev/models](https://keyroute.dev/models)
- **Live US-West Status**: [keyroute.dev/status](https://keyroute.dev/status)
- **Docs**: [keyroute.dev/docs](https://keyroute.dev/docs)
- **Copy-Paste Agent Configs & Cache Check Script**: [keyroute-dev/keyroute-examples](https://github.com/keyroute-dev/keyroute-examples)

### What's live
- **20 frontier models under one key**: Anthropic (Claude 5.6), OpenAI (GPT-6.3 Astra & GPT-6.2 Sol), Google (Gemini 4), DeepSeek (V4.1 Flash 1214 & V4 Pro), xAI (Grok 4.7), Moonshot (Kimi), Z.ai (GLM), Qwen, MiniMax, and StepFun.
- **Native endpoints**: Direct Anthropic (`/v1/messages`) and OpenAI (`/v1/chat/completions`, `/v1/responses`) compatibility.
- **Direct prompt cache passthrough**: Cache reads and writes pass through untouched and appear in response usage and console logs.
- **Simple USD billing**: 0% credit fee, $1.00 free trial credit on sign-up (no card needed), credits never expire. Pay by Visa/Mastercard, Apple Pay, Google Pay, Pix, UPI, PayPay, KakaoPay, and local wallets ($5–$100 packs, 14-day refund on unused credit), or USDT/USDC across 11 networks (from $5; +10% bonus on first $10+ crypto top-up).

### Guides
- [Coding agent setup (Claude Code, Codex, Cline, OpenCode)](https://keyroute.dev/guides/coding-agents)
- [OpenRouter fee & billing comparison](https://keyroute.dev/guides/openrouter-alternative)
- [Pay for API access without a US card](https://keyroute.dev/guides/pay-without-us-card)

### Quick setup (Claude Code)
```bash
export ANTHROPIC_BASE_URL="https://api.keyroute.dev"
export ANTHROPIC_AUTH_TOKEN="sk-..."
export ANTHROPIC_MODEL="claude-sonnet-5-6"
claude
```

### Quick setup (OpenAI / Codex)
```bash
export OPENAI_BASE_URL="https://api.keyroute.dev/v1"
export OPENAI_API_KEY="sk-..."
```

Questions or edge cases: `support@keyroute.dev` or [@owen_infra](https://x.com/owen_infra).
