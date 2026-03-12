# Structured Output

## The Problem

LLMs return free-form text. In production, you need **reliable JSON** that you can parse and store.

```
// You want this, not a wall of text:
{ "company": "Toyota", "amount": 1500000, "currency": "JPY" }
```

## Vercel AI SDK + Zod (Recommended)

The cleanest approach: define a schema with Zod and get typed output:

```ts
import { generateObject } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { z } from "zod";

const { object } = await generateObject({
  model: anthropic("claude-sonnet-4-5-20250514"),
  schema: z.object({
    company: z.string(),
    amount: z.number(),
    currency: z.enum(["JPY", "USD", "EUR"]),
    date: z.string().optional(),
  }),
  prompt: "Extract invoice data: 'Invoice from Toyota Motor Corp. Total: ¥1,500,000 dated 2024-03-15'",
});

// object is fully typed: { company: string, amount: number, currency: "JPY" | "USD" | "EUR", date?: string }
```

## Claude API (Native)

You can force structured output in Claude using `tool_choice` so the model returns data with an exact schema:

```ts
const message = await anthropic.messages.create({
  model: "claude-sonnet-4-5-20250514",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Extract invoice data..." }],
  // Use tool_choice to force structured output
  tools: [{
    name: "extract_invoice",
    description: "Extract structured data from an invoice",
    input_schema: {
      type: "object",
      properties: {
        company: { type: "string" },
        amount: { type: "number" },
        currency: { type: "string", enum: ["JPY", "USD", "EUR"] },
      },
      required: ["company", "amount", "currency"],
    },
  }],
  tool_choice: { type: "tool", name: "extract_invoice" },
});

const data = message.content[0].input; // structured JSON
```

## OpenAI API (Native)

OpenAI has its own mechanism with `response_format` and `json_schema`:

```ts
const completion = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "Extract invoice data..." }],
  response_format: {
    type: "json_schema",
    json_schema: {
      name: "invoice",
      schema: {
        type: "object",
        properties: {
          company: { type: "string" },
          amount: { type: "number" },
        },
        required: ["company", "amount"],
      },
    },
  },
});

const data = JSON.parse(completion.choices[0].message.content);
```

## When to Use Each One

| Approach | Pros | Cons |
|----------|------|------|
| **Vercel AI SDK + Zod** | Type-safe, provider-agnostic, cleanest DX | Extra dependency |
| **Claude tool_choice** | No extra deps, forces exact schema | Claude-specific |
| **OpenAI json_schema** | Native, reliable | OpenAI-specific |

## Key Point for Consulting

Structured output is what makes LLMs useful in production. Without it, you can't reliably:
- Store LLM results in a database
- Use LLM output in downstream logic
- Build reliable pipelines

This is a key differentiator when talking to clients: "AI doesn't just chat, it generates structured data that your systems can consume directly."

## Sources

- [Vercel AI SDK - `generateObject`](https://sdk.vercel.ai/docs/reference/ai-sdk-core/generate-object)
- [Claude - Tool use (structured output)](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [OpenAI - Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Zod - Documentation](https://zod.dev/)
