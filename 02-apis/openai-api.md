# OpenAI API

## Setup

```bash
npm install openai
```

```ts
import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});
```

## Chat Completions (Core)

OpenAI's main API. Note that here the system prompt goes as another message inside the array, not as a separate parameter:

```ts
const completion = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user", content: "Explain RAG in one paragraph" },
  ],
});

console.log(completion.choices[0].message.content);
```

## Streaming

For streaming, you simply add `stream: true` to the call:

```ts
const stream = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "Hello" }],
  stream: true,
});

for await (const chunk of stream) {
  const content = chunk.choices[0]?.delta?.content;
  if (content) process.stdout.write(content);
}
```

## Models & Pricing

| Model | Input (per 1M tokens) | Output (per 1M tokens) | Best for |
|-------|----------------------|------------------------|----------|
| GPT-4o | $2.50 | $10 | General purpose, good balance |
| GPT-4o-mini | $0.15 | $0.60 | Fast/cheap tasks, classification |
| o3 | $10 | $40 | Complex reasoning |

## Embeddings

OpenAI has native embedding models, something Claude does not offer. You use them to convert text into numerical vectors (essential for semantic search and RAG):

```ts
const embedding = await openai.embeddings.create({
  model: "text-embedding-3-small",
  input: "The quick brown fox",
});

const vector = embedding.data[0].embedding; // number[] — 1536 dimensions
```

| Embedding Model | Dimensions | Price (per 1M tokens) |
|----------------|------------|----------------------|
| text-embedding-3-small | 1536 | $0.02 |
| text-embedding-3-large | 3072 | $0.13 |

## Key Differences vs Claude

- The system prompt goes as a message with `role: "system"`, not as a top-level parameter
- The response comes in `choices[0].message.content` (not an array)
- Has native embedding models (Claude does not; use OpenAI or Voyage for embeddings)
- Function calling syntax differs slightly (see structured-output.md)

## Sources

- [OpenAI API official documentation](https://platform.openai.com/docs/api-reference/chat)
- [OpenAI streaming guide](https://platform.openai.com/docs/api-reference/streaming)
- [Embeddings guide](https://platform.openai.com/docs/guides/embeddings)
- [OpenAI pricing](https://openai.com/api/pricing/)
