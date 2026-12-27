# KeyRoute

Unified LLM API gateway built for AI coding agents (Claude Code, Codex CLI, Cursor, Cline, OpenCode, Cherry Studio).

- **Website & Console**: [keyroute.dev](https://keyroute.dev)
- **Models & Pricing**: [keyroute.dev/models](https://keyroute.dev/models)
- **Live US-West Status**: [keyroute.dev/status](https://keyroute.dev/status)
- **Docs**: [keyroute.dev/docs](https://keyroute.dev/docs)

### What's live
- **20 frontier models under one key**: Anthropic (Claude 5.6), OpenAI (GPT-6.3 Astra & GPT-6.2 Sol), Google (Gemini 4), DeepSeek (V4.1 Flash 1214 & V4 Pro), xAI (Grok 4.7), Moonshot (Kimi), Z.ai (GLM), Qwen, MiniMax, and StepFun.
- **Native endpoints**: Direct Anthropic (`/v1/messages`) and OpenAI (`/v1/chat/completions`, `/v1/responses`) compatibility.
- **Direct prompt cache passthrough**: Cache reads and writes pass through untouched and appear in response usage and console logs.
- **Simple USD billing**: 0% credit fee, $1.00 free trial on signup, credits never expire, USDT/USDC top-ups across 11 networks (first top-up of $10+ gets +10% bonus).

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
