# Cost Estimation (コスト見積もり)

## How to Estimate API Costs for a Client

The question they always ask: "How much will it cost per month?"

## Base Formula

```
Monthly cost = (tokens_input × price_input + tokens_output × price_output) × requests/month
```

## Quick Estimates by Use Case

### Support Chatbot (Claude Sonnet 4.5)

| Parameter | Typical value |
|-----------|-------------|
| System prompt | ~500 tokens |
| History (last 10 messages) | ~2,000 tokens |
| User message | ~100 tokens |
| RAG context (5 chunks) | ~2,500 tokens |
| **Total input** | **~5,100 tokens/request** |
| Model response | ~500 tokens |
| **Total output** | **~500 tokens/request** |

For 5,000 conversations/month:
```
Input:  5,100 × $3/1M × 5,000 = $76.50
Output: 500 × $15/1M × 5,000  = $37.50
Total: ~$114/month ≈ ¥17,000/month
```

### Document Extraction (Claude Haiku 4.5)

| Parameter | Typical value |
|-----------|-------------|
| Document image | ~1,500 tokens |
| Extraction prompt | ~200 tokens |
| **Total input** | **~1,700 tokens/request** |
| Structured output | ~300 tokens |
| **Total output** | **~300 tokens/request** |

For 2,000 documents/month:
```
Input:  1,700 × $0.80/1M × 2,000 = $2.72
Output: 300 × $4/1M × 2,000     = $2.40
Total: ~$5/month ≈ ¥750/month
```

### RAG Indexing (OpenAI Embeddings)

| Parameter | Typical value |
|-----------|-------------|
| 500 documents × 10 pages × 4 chunks/page | 20,000 chunks |
| ~500 tokens/chunk | 10M tokens total |

```
Initial indexing: 10M × $0.02/1M = $0.20 (one-time)
Monthly re-indexing (10% of docs change): ~$0.02/month
```

## Quick Reference Table

| Use case | Model | Volume | Cost/month |
|-------------|--------|---------|-----------|
| Support chatbot | Sonnet 4.5 | 5K conv | ~¥17,000 |
| Support chatbot | With routing (70% Haiku) | 5K conv | ~¥6,000 |
| Document extraction | Haiku 4.5 | 2K docs | ~¥750 |
| Knowledge base | Sonnet 4.5 | 2K queries | ~¥5,000 |
| Email classification | Haiku 4.5 | 10K emails | ~¥1,500 |

## Infrastructure Costs (In Addition to API)

| Service | Cost/month | Notes |
|---------|-----------|-------|
| Neon PostgreSQL (Pro) | $19 | Includes pgvector |
| Vercel (Pro) | $20 | App deployment |
| Upstash Redis | $0-10 | Response cache |
| **Total infra** | **~$40-50/month** | |

## How to Present to the Client

Don't just say "¥17,000/month." Compare it with the human cost:

```
AI cost: ¥17,000/month
Cost of 1 support person: ¥300,000/month
If AI handles 60% of queries: savings of ¥180,000/month
ROI: ¥180,000 - ¥17,000 = ¥163,000/month in net savings
```

## Sources

- [Anthropic — Pricing](https://www.anthropic.com/pricing)
- [OpenAI — Pricing](https://openai.com/api/pricing/)
- [Anthropic — Token Counting](https://docs.anthropic.com/en/docs/build-with-claude/token-counting)
