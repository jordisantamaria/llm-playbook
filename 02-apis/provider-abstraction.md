# Provider Abstraction

## The Problem

If you hardcode a single provider, the cost of switching is high. Clients ask things like: "What if OpenAI raises prices?" or "Can we switch to Claude?"

## Vercel AI SDK — The Solution

A single interface, any provider:

```bash
npm install ai @ai-sdk/anthropic @ai-sdk/openai @ai-sdk/google
```

```ts
import { generateText } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { openai } from "@ai-sdk/openai";
import { google } from "@ai-sdk/google";

// Same function, different model — swap in 1 line
const { text } = await generateText({
  model: anthropic("claude-sonnet-4-5-20250514"),
  // model: openai("gpt-4o"),
  // model: google("gemini-2.5-pro"),
  prompt: "Hello",
});
```

## What It Abstracts

| Feature | Works across all providers |
|---------|--------------------------|
| `generateText` | Text generation |
| `streamText` | Streaming |
| `generateObject` | Structured output (Zod) |
| `streamObject` | Streaming structured output |
| `useChat` (React) | Full chat UI hook |
| Tool calling | Define once, works everywhere |

## Provider Switching by Environment

A very useful pattern: define model tiers and switch between them without touching business logic:

```ts
// lib/ai.ts
import { anthropic } from "@ai-sdk/anthropic";
import { openai } from "@ai-sdk/openai";

const models = {
  fast: anthropic("claude-haiku-4-5-20241022"),
  balanced: anthropic("claude-sonnet-4-5-20250514"),
  reasoning: openai("o3"),
} as const;

export function getModel(tier: keyof typeof models) {
  return models[tier];
}
```

```ts
// Usage — swap models without changing business logic
const { text } = await generateText({
  model: getModel("balanced"),
  prompt: "...",
});
```

## Value for Consulting

In the sales meeting: "The architecture I build is provider-agnostic. If today Claude is better for your use case but tomorrow you need to switch to GPT or Gemini, it's a configuration change, not a rewrite."

This is a real concern for Japanese enterprise clients: they don't want vendor lock-in.

## Sources

- [Vercel AI SDK - Documentation](https://sdk.vercel.ai/docs)
- [Vercel AI SDK - Providers](https://sdk.vercel.ai/docs/foundations/providers-and-models)
- [Vercel AI SDK - `generateText`](https://sdk.vercel.ai/docs/reference/ai-sdk-core/generate-text)
- [Vercel AI SDK - `streamText`](https://sdk.vercel.ai/docs/reference/ai-sdk-core/stream-text)
