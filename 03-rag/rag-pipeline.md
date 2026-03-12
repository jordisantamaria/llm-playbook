# RAG Pipeline

## Qué es RAG

**Retrieval Augmented Generation** — le das al LLM contexto relevante de tus propios datos antes de que responda.

Sin RAG: el LLM solo sabe lo de su training data (puede alucinar sobre la empresa del cliente)
Con RAG: el LLM responde basándose en documentos reales

## Pipeline completo

```
┌─────────────────── INDEXING (one-time) ──────────────────┐
│                                                           │
│  Documents → Extract text → Chunk → Embed → Store in DB  │
│  (PDF, web)   (parsing)    (split)  (vectors)  (vector DB)│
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

## Implementación ejemplo (Node.js + pgvector + Claude)

Este es un ejemplo con un stack concreto. Los conceptos son los mismos independientemente de la vector DB o el LLM que use el cliente.

### 1. Indexing: Ingestar documentos

```ts
import OpenAI from "openai";
import { db } from "./db";
import { documents } from "./schema";

const openai = new OpenAI();

async function indexDocument(content: string, source: string) {
  // 1. Chunk the document
  const chunks = chunkByRecursive(content, { size: 1000, overlap: 200 });

  // 2. Embed each chunk
  for (const chunk of chunks) {
    const response = await openai.embeddings.create({
      model: "text-embedding-3-small",
      input: chunk,
    });

    // 3. Store in vector DB
    await db.insert(documents).values({
      content: chunk,
      source,
      embedding: response.data[0].embedding,
    });
  }
}
```

### 2. Retrieval: Encontrar chunks relevantes

```ts
async function findRelevantChunks(query: string, topK = 5) {
  // 1. Embed the query (mismo modelo que en indexing)
  const response = await openai.embeddings.create({
    model: "text-embedding-3-small",
    input: query,
  });
  const queryEmbedding = response.data[0].embedding;

  // 2. Search for similar chunks
  // Con pgvector (SQL):
  //   SELECT content, 1 - (embedding <=> $1) AS similarity
  //   FROM documents ORDER BY embedding <=> $1 LIMIT $2
  //
  // Con Pinecone:
  //   index.query({ vector: queryEmbedding, topK })
  //
  // Con ChromaDB:
  //   collection.query({ query_embeddings: [queryEmbedding], n_results: topK })

  const results = await vectorDB.search(queryEmbedding, topK);
  return results;
}
```

### 3. Generation: Responder con contexto

```ts
import Anthropic from "@anthropic-ai/sdk";

const anthropic = new Anthropic();

async function generateAnswer(question: string) {
  // 1. Retrieve relevant chunks
  const chunks = await findRelevantChunks(question);

  // 2. Build context
  const context = chunks
    .map((c) => `[Source: ${c.source}]\n${c.content}`)
    .join("\n\n---\n\n");

  // 3. Generate answer with context
  const response = await anthropic.messages.create({
    model: "claude-sonnet-4-5-20250514",
    max_tokens: 1024,
    system: `You are a helpful assistant. Answer questions based on the provided context.
If the context doesn't contain relevant information, say so.
Always cite which source document you used.

<context>
${context}
</context>`,
    messages: [{ role: "user", content: question }],
  });

  return response.content[0].text;
}
```

### Adaptación a otros stacks

El pipeline es el mismo, cambia la implementación concreta:

| Componente | Opciones |
|-----------|----------|
| **Embedding** | OpenAI, Voyage AI, Cohere, modelos locales (sentence-transformers) |
| **Vector DB** | pgvector, Pinecone, ChromaDB, Qdrant, Weaviate (ver [vector-databases.md](./vector-databases.md)) |
| **LLM** | Claude, GPT-4, Gemini, modelos locales (Ollama) |
| **Framework** | Next.js, FastAPI, Express, Spring Boot, o cualquier backend |

## Mejoras de calidad

| Technique | What it does |
|-----------|-------------|
| **Reranking** | Después del retrieval, usa un modelo cross-encoder para re-puntuar resultados y mejorar la precisión |
| **Hybrid search** | Combina búsqueda vectorial (semántica) + búsqueda por keywords (BM25) para lo mejor de ambos mundos |
| **Query expansion** | Reformula la pregunta del usuario para mejorar el retrieval |
| **Metadata filtering** | Filtra por fuente, fecha o categoría antes de la búsqueda vectorial |
| **Citation** | Incluye referencias a las fuentes en la respuesta para que los usuarios puedan verificar |

## Errores comunes

1. **Sin overlap en los chunks** — se pierde contexto en los límites
2. **Chunks demasiado grandes** — retrieval ruidoso, contenido irrelevante mezclado
3. **Chunks demasiado pequeños** — no hay suficiente contexto para una buena respuesta
4. **Modelo de embedding equivocado en la query** — usar un modelo diferente al del indexing
5. **Sin citación** — los usuarios no pueden verificar las respuestas, se pierde confianza

## Fuentes

- [Anthropic — RAG Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/retrieval-augmented-generation)
- [OpenAI — RAG Guide](https://platform.openai.com/docs/guides/optimizing-llm-accuracy/retrieval-augmented-generation-rag)
- [LangChain — RAG Concepts](https://js.langchain.com/docs/concepts/rag)
- [Pinecone — RAG Guide](https://www.pinecone.io/learn/retrieval-augmented-generation/)
