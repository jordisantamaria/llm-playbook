# When NOT to Use an LLM

## The Key Question

"Can this be solved with deterministic rules or traditional code?"
If the answer is yes, don't use an LLM.

LLMs are expensive, slow, and non-deterministic. Use them only when you need **language understanding**.

## Don't Use an LLM For

| Task | Better Alternative |
|------|--------------------|
| **Keyword search** | Full-text search (PostgreSQL tsvector, Elasticsearch) |
| **Data validation** | Zod schemas, regex, business rules |
| **Simple classification** (3-5 categories with clear rules) | If/else, decision tree, regex |
| **Filling templates** | String interpolation |
| **Calculations** | Code |
| **Fetching data** | SQL queries, API calls |
| **Sorting/filtering** | Database queries |
| **Exact matching** | WHERE clause |

## Do Use an LLM For

| Task | Why LLM? |
|------|----------|
| **Understanding intent** | "Cancel my order" vs "What's the cancellation policy?" |
| **Summarization** | Condensing 10 pages into 3 bullet points |
| **Unstructured text extraction** | Pulling data from emails, PDFs, free-form text |
| **Translation/localization** | Context-aware translation |
| **Semantic search** | Finding relevant content by meaning, not keywords |
| **Generation** | Drafting emails, reports, responses |
| **Complex classification** | Sentiment, tone, many categories, ambiguous inputs |

## Hybrid Approach (Best Practice)

```
User: "Show me orders from last week over ¥100,000"
  ↓
LLM extracts intent + parameters:
  { action: "search_orders", dateRange: "last_week", minAmount: 100000 }
  ↓
Traditional code executes the query:
  SELECT * FROM orders WHERE created_at > NOW() - INTERVAL '7 days' AND amount > 100000
  ↓
LLM formats the response:
  "You had 3 orders last week over ¥100,000: ..."
```

The LLM handles the language. The database handles the data. Each does what it does best.

## Consulting Angle

This knowledge is crucial for client meetings. Many clients think "AI can do everything." You add value by saying: "This part doesn't need AI -- a simple database query is faster, cheaper, and more reliable. We use AI here, where you actually need language understanding."

This saves the client money and builds trust.

## Sources

- [Anthropic — When to Use Claude](https://docs.anthropic.com/en/docs/about-claude/use-case-guides)
- [Eugene Yan — When NOT to Use LLMs](https://eugeneyan.com/writing/llm-patterns/)
