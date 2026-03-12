# Claude API

## Setup

```bash
npm install @anthropic-ai/sdk
```

```ts
import Anthropic from "@anthropic-ai/sdk";

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});
```

## Messages API (Core)

Claude's main API is message-based. You pass it a model, a system prompt, and an array of messages:

```ts
const message = await anthropic.messages.create({
  model: "claude-sonnet-4-5-20250514",
  max_tokens: 1024,
  system: "You are a helpful assistant.",
  messages: [
    { role: "user", content: "Explain RAG in one paragraph" },
  ],
});

console.log(message.content[0].text);
```

## Streaming

For real-time responses (ideal for chat UIs), use streaming:

```ts
const stream = anthropic.messages.stream({
  model: "claude-sonnet-4-5-20250514",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello" }],
});

for await (const event of stream) {
  if (event.type === "content_block_delta" && event.delta.type === "text_delta") {
    process.stdout.write(event.delta.text);
  }
}
```

## Models & Pricing

| Model | Input (per 1M tokens) | Output (per 1M tokens) | Best for |
|-------|----------------------|------------------------|----------|
| Opus 4 | $15 | $75 | Complex reasoning, coding |
| Sonnet 4.5 | $3 | $15 | Best balance of speed/quality |
| Haiku 4.5 | $0.80 | $4 | Fast tasks, classification, routing |

## Multi-modal (Vision)

Claude can process images directly. You pass the image in base64 along with your text prompt:

```ts
const message = await anthropic.messages.create({
  model: "claude-sonnet-4-5-20250514",
  max_tokens: 1024,
  messages: [{
    role: "user",
    content: [
      {
        type: "image",
        source: { type: "base64", media_type: "image/png", data: base64Image },
      },
      { type: "text", text: "Extract all text from this invoice" },
    ],
  }],
});
```

## Extended Thinking

Extended thinking allows the model to reason internally before giving you the final response:

```ts
const message = await anthropic.messages.create({
  model: "claude-sonnet-4-5-20250514",
  max_tokens: 16000,
  thinking: {
    type: "enabled",
    budget_tokens: 10000,
  },
  messages: [{ role: "user", content: "Analyze this complex problem..." }],
});
```

- The model reasons internally before responding
- Works well for complex analysis, math, and multi-step reasoning
- You also pay for thinking tokens, so use it judiciously

## Key Differences vs OpenAI

- Claude uses `system` as a top-level parameter, not as a message role
- Claude returns `content` as an array (can contain text + tool use)
- Claude understands XML tags natively, which is very useful for structured prompts
- Extended thinking is exclusive to Claude

## Sources

- [Claude API official documentation](https://docs.anthropic.com/en/api/messages)
- [Claude streaming guide](https://docs.anthropic.com/en/api/streaming)
- [Extended thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)
- [Vision (multi-modal)](https://docs.anthropic.com/en/docs/build-with-claude/vision)
- [Anthropic pricing](https://www.anthropic.com/pricing)
