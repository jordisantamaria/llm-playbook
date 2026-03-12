# Cost Optimization

## Understanding LLM Costs

You pay per token. Every API call has:
- **Input tokens:** system prompt + history + user message + context (RAG chunks)
- **Output tokens:** model response (typically 2-5x more expensive than input)

## Quick Cost Estimation

```
Monthly cost = (avg_input_tokens × input_price + avg_output_tokens × output_price) × requests_per_month
```

Example: customer support chatbot with Claude Sonnet 4.5
- Average input: 2,000 tokens (system prompt + history + user message)
- Average output: 500 tokens
- 10,000 conversations/month

```
Input:  2,000 × $3/1M × 10,000 = $60/month
Output: 500 × $15/1M × 10,000 = $75/month
Total: ~$135/month
```

## Optimization Strategies

### 1. Model Routing (Highest Impact)

Use cheap models for simple tasks and expensive ones for complex tasks:

```ts
function selectModel(task: string) {
  // Classification, simple Q&A → cheap model
  if (taskIsSimple(task)) return "claude-haiku-4-5-20241022";  // $0.80/1M input
  // Complex reasoning → expensive model
  return "claude-sonnet-4-5-20250514";  // $3/1M input
}
```

A cheap model handling 80% of requests saves you ~70% in costs.

### 2. Prompt Caching (Claude)

Claude caches repeated prompt prefixes, and you pay 90% less for cached tokens:

```ts
const response = await anthropic.messages.create({
  model: "claude-sonnet-4-5-20250514",
  system: [
    {
      type: "text",
      text: longSystemPrompt, // This gets cached after first request
      cache_control: { type: "ephemeral" },
    },
  ],
  messages,
});
```

- First request: normal price
- Subsequent requests (within 5 min): 90% discount on the cached portion
- Huge savings when the system prompt is large (e.g., RAG context)

### 3. Reduce Context Size

- **Trim conversation history** -- keep only the last N messages, not the entire history
- **Summarize old messages** -- use a cheap model to compress the history
- **Better RAG retrieval** -- return fewer but more relevant chunks
- **Shorter system prompts** -- every token costs money on every request

### 4. Response Caching

Cache LLM responses for identical or similar queries:

```ts
import { Redis } from "@upstash/redis";
const redis = new Redis({ url: process.env.UPSTASH_URL, token: process.env.UPSTASH_TOKEN });

async function cachedGenerate(prompt: string) {
  const cacheKey = `llm:${hashPrompt(prompt)}`;
  const cached = await redis.get(cacheKey);
  if (cached) return cached;

  const result = await generateText({ model, prompt });
  await redis.set(cacheKey, result.text, { ex: 3600 }); // cache 1 hour
  return result.text;
}
```

Ideal for: FAQ responses, repeated queries, document summaries.

### 5. Batching

Process multiple items in a single API call instead of one by one:

```ts
// Bad: 100 API calls
for (const email of emails) {
  await classify(email);
}

// Good: 1 API call
await classifyBatch(emails); // "Classify each of these emails: [...]"
```

## Sources

- [Anthropic — Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Anthropic — Pricing](https://www.anthropic.com/pricing)
- [OpenAI — Pricing](https://openai.com/api/pricing/)
- [Vercel AI SDK — Caching](https://sdk.vercel.ai/docs/ai-sdk-core/settings#experimental_providermetadata)
