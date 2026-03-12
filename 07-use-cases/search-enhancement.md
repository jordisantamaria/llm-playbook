# Search Enhancement (検索の強化)

## The Use Case

Improve an application's existing search with semantic search. Instead of searching by exact keywords, search by meaning.

## The Problem

Keyword search (traditional):
```
Query: "return product"
Results: only documents containing the words "return" AND "product"
Doesn't find: "refund policy", "return policy", "返品について"
```

Semantic search (with embeddings):
```
Query: "return product"
Results: "refund policy", "return policy", "返品について", "return process"
Finds documents by MEANING, not by exact words
```

## Implementation: Hybrid Search

The best practice is to combine both types:

```sql
-- pgvector: semantic + keyword search in a single query
WITH semantic AS (
  SELECT id, content, 1 - (embedding <=> $1) AS semantic_score
  FROM documents
  ORDER BY embedding <=> $1
  LIMIT 20
),
keyword AS (
  SELECT id, content, ts_rank(to_tsvector('japanese', content), plainto_tsquery('japanese', $2)) AS keyword_score
  FROM documents
  WHERE to_tsvector('japanese', content) @@ plainto_tsquery('japanese', $2)
  LIMIT 20
)
SELECT
  COALESCE(s.id, k.id) AS id,
  COALESCE(s.content, k.content) AS content,
  (COALESCE(s.semantic_score, 0) * 0.7 + COALESCE(k.keyword_score, 0) * 0.3) AS combined_score
FROM semantic s
FULL OUTER JOIN keyword k ON s.id = k.id
ORDER BY combined_score DESC
LIMIT 10;
```

## When to Propose It to the Client

- "Our users complain that the search doesn't find what they're looking for"
- "We have content in Japanese and English and the search doesn't connect them"
- "Users don't know the exact terms to search for"

## Advantages over Elasticsearch/Algolia

| | Keyword (Algolia/ES) | Semantic (pgvector) | Hybrid |
|--|---------------------|---------------------|--------|
| Exact search | Excellent | Mediocre | Excellent |
| Search by meaning | No | Excellent | Excellent |
| Multi-language | Needs configuration | Native | Native |
| Additional cost | Algolia/ES pricing | Already included in Postgres | Already included |

## Sources

- [Neon — Semantic Search with pgvector](https://neon.tech/docs/extensions/pgvector)
- [Supabase — Hybrid Search](https://supabase.com/docs/guides/ai/hybrid-search)
- [pgvector GitHub](https://github.com/pgvector/pgvector)
- [PostgreSQL Full Text Search](https://www.postgresql.org/docs/current/textsearch.html)
