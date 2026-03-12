# Internal Knowledge Base (社内ナレッジベース)

## The Most In-Demand Use Case in Japan

Every Japanese company has the same problem: internal documents scattered across Confluence, SharePoint, Google Drive, internal wikis, PDFs in shared folders. Employees waste hours searching for information.

**Pitch:** A chatbot that understands and answers questions about the company's internal documentation.

## Client Pain Points

- "新入社員が情報を見つけるのに時間がかかる" (new employees take too long to find information)
- Outdated and scattered manuals
- Knowledge lives in the heads of senior people who are retiring
- The Confluence/SharePoint search doesn't find what they need

## Architecture

```
Data sources                      Indexing pipeline
┌──────────────┐
│ Confluence   │──┐
│ SharePoint   │──┤   Extract text → Chunking → Embeddings → pgvector
│ Google Drive │──┤
│ Local PDFs   │──┘
└──────────────┘

User query
┌──────────────────────────────────────────┐
│ "What is the approval process for        │
│  expenses over 10万円?"                  │
│                                          │
│  → Embed query → Search in pgvector      │
│  → Top 5 relevant chunks                 │
│  → Send to Claude with context           │
│  → Response + source citation            │
└──────────────────────────────────────────┘
```

## Features That Impress in the 商談

1. **Source citation** — "According to the Expense Manual (p.12), the limit is..."
2. **Native Japanese support** — works with JP documents without extra configuration
3. **Access control** — only shows information the user has permission to see
4. **Incremental updates** — when a document is updated, only that one is re-indexed
5. **Feedback loop** — thumbs up/down on responses to improve quality

## Suggested Stack

- **Frontend:** Next.js + Vercel AI SDK (streaming chat)
- **LLM:** Claude Sonnet 4.5 (good quality/cost balance)
- **Embeddings:** OpenAI text-embedding-3-small
- **Vector DB:** pgvector on Neon
- **Ingestion:** Unstructured.io or LlamaIndex for parsing PDFs/Office docs
- **Deploy:** Vercel (or client's infrastructure)

## Cost Estimation for the Client

For a company with 500 internal documents, 100 users, ~2000 queries/month:

| Component | Monthly cost |
|-----------|--------------|
| Claude Sonnet (2K input + 500 output × 2000) | ~$27 |
| Embeddings (occasional re-indexing) | ~$2 |
| Neon PostgreSQL | $19 (Pro plan) |
| Vercel | $20 |
| **Total** | **~$68/month** |

Compare with: time saved per employee × number of employees. If 100 people save 30 min/week = 200 hours/month. At ¥3,000/hour = **¥600,000/month in savings**.

## Questions for the 商談

- "Where are your internal documents currently stored?"
- "Approximately how many documents do you have?"
- "What language(s) are they in?"
- "Do you have access control? Are there documents that only certain employees can see?"
- "How frequently are the documents updated?"
- "What is the biggest problem your employees have finding information?"

## Sources

- [Anthropic — RAG Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/retrieval-augmented-generation)
- [Neon — Build a RAG App](https://neon.tech/guides/rag)
- [Unstructured.io — Document Parsing](https://docs.unstructured.io/)
- [LlamaIndex — Document Loaders](https://docs.llamaindex.ai/en/stable/module_guides/loading/)
