# RAG Pipeline

## What Is RAG

**Retrieval Augmented Generation** — you give the LLM relevant context from your own data before it responds.

Without RAG: the LLM only knows what's in its training data (it can hallucinate about your company)
With RAG: the LLM responds based on your actual documents

## Full Pipeline

```
┌─────────────────── INDEXING (one-time) ──────────────────┐
│                                                           │
│  Documents → Extract text → Chunk → Embed → Store in DB  │
│  (PDF, web)   (parsing)    (split)  (vectors)  (pgvector) │
│                                                           │
└───────────────────────────────────────────────────────────┘

┌─────────────────── QUERYING (per request) ────────────────┐
│                                                            │
│  User question → Embed query → Search DB → Top-k chunks   │
│                                              ↓             │
│  LLM ← System prompt + retrieved chunks + user question   │
│   ↓                                                        │
│  Answer (grounded in your documents)                       │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

## Implementation (Next.js + pgvector + Claude)

### 1. Indexing: Ingest Documents

```ts
import { embed } from "ai";
import { openai } from "@ai-sdk/openai";
import { db } from "@/lib/db";
import { documents } from "@/lib/schema";

async function indexDocument(content: string, source: string) {
  // 1. Chunk the document
  const chunks = chunkByRecursive(content, { size: 1000, overlap: 200 });

  // 2. Embed each chunk
  for (const chunk of chunks) {
    const { embedding } = await embed({
      model: openai.embedding("text-embedding-3-small"),
      value: chunk,
    });

    // 3. Store in pgvector
    await db.insert(documents).values({
      content: chunk,
      source,
      embedding,
    });
  }
}
```

### 2. Retrieval: Find Relevant Chunks

```ts
import { cosineDistance, desc, sql } from "drizzle-orm";

async function findRelevantChunks(query: string, topK = 5) {
  // 1. Embed the query
  const { embedding } = await embed({
    model: openai.embedding("text-embedding-3-small"),
    value: query,
  });

  // 2. Search pgvector for similar chunks
  const similarity = sql<number>`1 - (${cosineDistance(documents.embedding, embedding)})`;

  const results = await db
    .select({
      content: documents.content,
      source: documents.source,
      similarity,
    })
    .from(documents)
    .orderBy(desc(similarity))
    .limit(topK);

  return results;
}
```

### 3. Generation: Respond with Context

```ts
import { streamText } from "ai";
import { anthropic } from "@ai-sdk/anthropic";

export async function POST(req: Request) {
  const { messages } = await req.json();
  const lastMessage = messages[messages.length - 1].content;

  // 1. Retrieve relevant chunks
  const chunks = await findRelevantChunks(lastMessage);

  // 2. Build context
  const context = chunks
    .map((c) => `[Source: ${c.source}]\n${c.content}`)
    .join("\n\n---\n\n");

  // 3. Generate answer with context
  const result = streamText({
    model: anthropic("claude-sonnet-4-5-20250514"),
    system: `You are a helpful assistant. Answer questions based on the provided context.
If the context doesn't contain relevant information, say so.
Always cite which source document you used.

<context>
${context}
</context>`,
    messages,
  });

  return result.toDataStreamResponse();
}
```

## Quality Improvements

| Technique | What it does |
|-----------|-------------|
| **Reranking** | After retrieval, uses a cross-encoder model to re-score results and improve precision |
| **Hybrid search** | Combines vector search (semantic) + keyword search (BM25) for the best of both worlds |
| **Query expansion** | Reformulates the user's question to improve retrieval |
| **Metadata filtering** | Filters by source, date, or category before vector search |
| **Citation** | Includes source references in the response so users can verify |

## Common Mistakes

1. **No overlap in chunks** — context is lost at boundaries
2. **Chunks too large** — noisy retrieval, irrelevant content mixed in
3. **Chunks too small** — not enough context for a good answer
4. **Wrong embedding model for the query** — using a different model than the one used for indexing
5. **No citation** — users can't verify answers, trust is lost

## Sources

- [Vercel AI SDK — RAG Guide](https://sdk.vercel.ai/docs/guides/rag-chatbot)
- [Anthropic — RAG Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/retrieval-augmented-generation)
- [Neon — Build a RAG App](https://neon.tech/guides/rag)
- [LangChain — RAG Concepts](https://js.langchain.com/docs/concepts/rag)
