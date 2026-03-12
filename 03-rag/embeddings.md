# Embeddings

## What Are Embeddings

An embedding is a **vector (array of numbers)** that represents the semantic meaning of a text. Similar texts have similar vectors.

```
"Tokyo is the capital of Japan"  →  [0.023, -0.041, 0.089, ...]  (1536 numbers)
"東京は日本の首都です"            →  [0.021, -0.039, 0.091, ...]  (very similar vector)
"I like pizza"                   →  [0.512, 0.103, -0.287, ...]  (very different vector)
```

## How Similarity Works

**Cosine similarity** measures how close two vectors are (0 = unrelated, 1 = identical meaning):

```ts
// pgvector does this for you, but conceptually:
cosineSimilarity("Tokyo is the capital of Japan", "東京は日本の首都です") ≈ 0.95
cosineSimilarity("Tokyo is the capital of Japan", "I like pizza") ≈ 0.12
```

## Embedding Models

| Model | Provider | Dimensions | Price (1M tokens) | Notes |
|-------|----------|------------|-------------------|-------|
| text-embedding-3-small | OpenAI | 1536 | $0.02 | Best price/performance |
| text-embedding-3-large | OpenAI | 3072 | $0.13 | Higher accuracy |
| voyage-3 | Voyage AI | 1024 | $0.06 | Recommended by Anthropic |
| embed-v4.0 | Cohere | 1024 | $0.10 | Good multilingual |

**Note:** Claude/Anthropic does not have its own embedding model. Use OpenAI or Voyage.

## Creating Embeddings

```ts
import OpenAI from "openai";
const openai = new OpenAI();

const response = await openai.embeddings.create({
  model: "text-embedding-3-small",
  input: "Tokyo is the capital of Japan",
});

const vector = response.data[0].embedding; // number[1536]
```

With the Vercel AI SDK:

```ts
import { embed } from "ai";
import { openai } from "@ai-sdk/openai";

const { embedding } = await embed({
  model: openai.embedding("text-embedding-3-small"),
  value: "Tokyo is the capital of Japan",
});
```

## Key Points for Production

- **Use the same model for indexing and querying** — vectors from different models are incompatible
- **Batch embed** when processing many documents (most APIs support batch requests)
- **Japanese text works well** with modern embedding models — no special treatment needed
- **Dimensions matter for storage** — 1536 floats x 4 bytes = ~6KB per embedding

## Sources

- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [Voyage AI Docs](https://docs.voyageai.com/)
- [Vercel AI SDK — Embeddings](https://sdk.vercel.ai/docs/ai-sdk-core/embeddings)
- [What are Embeddings? (Vicki Boykis)](https://vickiboykis.com/what_are_embeddings/)
