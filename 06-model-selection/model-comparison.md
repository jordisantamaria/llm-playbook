# Model Comparison

## Quick Decision Matrix

| Need | Best Model | Why |
|------|-----------|-----|
| Best overall quality | Claude Opus 4 | Strongest reasoning, best for complex tasks |
| Best speed/quality balance | Claude Sonnet 4.5 or GPT-4o | Fast, capable, reasonable cost |
| Cheapest for simple tasks | Claude Haiku 4.5 or GPT-4o-mini | Classification, routing, extraction |
| Longest context | Gemini 2.5 Pro (1M tokens) | Huge documents, many files |
| Complex reasoning | Claude Opus 4 or o3 | Math, logic, planning |
| Code generation | Claude Sonnet 4.5 / Opus 4 | Top on code benchmarks |
| Image understanding | Claude Sonnet 4.5 or GPT-4o | Both strong, Claude better for documents |
| Japanese language | Claude Sonnet 4.5 or GPT-4o | Both handle Japanese well |
| Embeddings | OpenAI text-embedding-3-small | Best price/performance, Claude has no embedding model |

## Detailed Comparison

### Claude (Anthropic)

| Model | Context | Input $/1M | Output $/1M | Strengths |
|-------|---------|-----------|-------------|-----------|
| Opus 4 | 200K | $15 | $75 | Best reasoning, complex analysis |
| Sonnet 4.5 | 200K | $3 | $15 | Best balance, great for production |
| Haiku 4.5 | 200K | $0.80 | $4 | Fast and cheap, classification |

- Best at: following complex instructions, document analysis, code, safety
- Unique: extended thinking, prompt caching (90% savings), XML tag understanding
- Limitation: no embedding model (use OpenAI or Voyage)

### OpenAI

| Model | Context | Input $/1M | Output $/1M | Strengths |
|-------|---------|-----------|-------------|-----------|
| GPT-4o | 128K | $2.50 | $10 | General purpose, good vision |
| GPT-4o-mini | 128K | $0.15 | $0.60 | Extremely cheap |
| o3 | 200K | $10 | $40 | Deep reasoning, math |

- Best at: broad knowledge, ecosystem (largest community), Azure integration
- Unique: native embedding models, JSON mode, DALL-E integration
- Limitation: smaller context than Gemini, reasoning below Claude Opus on complex tasks

### Google Gemini

| Model | Context | Input $/1M | Output $/1M | Strengths |
|-------|---------|-----------|-------------|-----------|
| Gemini 2.5 Pro | 1M | $1.25-$2.50 | $5-$10 | Huge context, multimodal |
| Gemini 2.5 Flash | 1M | $0.15 | $0.60 | Very cheap, fast |

- Best at: extremely long context (entire codebases), multimodal (video, audio)
- Unique: 1M token context, Google Search grounding
- Limitation: less consistent quality than Claude/GPT for complex instructions

## How to Recommend to Clients

**"Which model should we use?"** -- the most common client question.

Response framework:
1. **What's the task?** -- determines the required capability
2. **What's the volume?** -- determines cost sensitivity
3. **What's the latency requirement?** -- determines the speed needed
4. **What's the accuracy requirement?** -- determines the model tier

Example: "For your customer support chatbot processing 10K messages/month, I'd use Claude Sonnet 4.5 for quality at a reasonable cost (~$135/month). For the simple FAQ routing layer, Haiku at ~$10/month."

## Sources

- [Anthropic Pricing](https://www.anthropic.com/pricing)
- [OpenAI Pricing](https://openai.com/api/pricing/)
- [Google AI Pricing](https://ai.google.dev/pricing)
- [Chatbot Arena Leaderboard](https://lmarena.ai/) -- crowdsourced model rankings
- [Artificial Analysis](https://artificialanalysis.ai/) -- independent benchmarks and pricing
