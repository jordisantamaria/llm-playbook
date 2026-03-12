# Vector Databases

## What They Do

They store embeddings and let you search for the "most similar" vectors efficiently.

```
Query: "What is the refund policy?"
  → Create embedding of query
  → Search vector DB for closest matches
  → Return top-k most similar document chunks
```

## Options Comparison

### pgvector (PostgreSQL Extension)

**Ideal for: teams already using PostgreSQL (your case with Neon)**

```sql
-- Enable extension
CREATE EXTENSION vector;

-- Create table with vector column
CREATE TABLE documents (
  id SERIAL PRIMARY KEY,
  content TEXT,
  embedding VECTOR(1536)  -- matches your embedding model dimensions
);

-- Insert
INSERT INTO documents (content, embedding)
VALUES ('Refund policy: 30 days...', '[0.023, -0.041, ...]');

-- Search (cosine similarity)
SELECT content, 1 - (embedding <=> $1) AS similarity
FROM documents
ORDER BY embedding <=> $1
LIMIT 5;
```

Pros:
- No extra service — runs on your existing Postgres (Neon supports it)
- SQL you already know
- Transactions, joins, and filtering with regular SQL
- Free (no additional cost beyond Neon)

Cons:
- Not as fast as dedicated vector DBs at massive scale (millions of vectors)
- For most apps, this doesn't matter

### Pinecone

**Ideal for: large-scale vector search as a managed service**

```ts
import { Pinecone } from "@pinecone-database/pinecone";

const pc = new Pinecone({ apiKey: process.env.PINECONE_API_KEY });
const index = pc.index("documents");

// Upsert
await index.upsert([{
  id: "doc-1",
  values: embedding,  // number[]
  metadata: { source: "policy.pdf", page: 3 },
}]);

// Query
const results = await index.query({
  vector: queryEmbedding,
  topK: 5,
  includeMetadata: true,
});
```

Pros:
- Managed service, scales automatically
- Fast at very large scale
- Good metadata filtering

Cons:
- One more service to manage
- Costs money (free tier is limited)
- Data lives outside your main DB

### ChromaDB

**Ideal for: local prototyping and experiments**

- Runs locally, no setup needed
- Good for testing RAG before investing in infrastructure
- Not recommended for production

## Decision Framework

```
Do you already use PostgreSQL? → pgvector
  ↓ No
Need to search millions of vectors? → Pinecone
  ↓ No
Just prototyping? → ChromaDB
```

**For your stack (Neon + Drizzle):** pgvector is the obvious choice. Zero additional infrastructure.

## pgvector with Neon + Drizzle

```ts
// schema.ts
import { pgTable, serial, text, vector } from "drizzle-orm/pg-core";

export const documents = pgTable("documents", {
  id: serial("id").primaryKey(),
  content: text("content").notNull(),
  embedding: vector("embedding", { dimensions: 1536 }),
});
```

## Sources

- [pgvector GitHub](https://github.com/pgvector/pgvector)
- [Neon — pgvector Guide](https://neon.tech/docs/extensions/pgvector)
- [Pinecone Docs](https://docs.pinecone.io/)
- [Supabase — pgvector Guide](https://supabase.com/docs/guides/ai/vector-columns)
- [Drizzle ORM — pgvector](https://orm.drizzle.team/docs/extensions/pg#pg_vector)
