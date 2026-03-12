# Customer Support (カスタマーサポート)

## The Use Case

A chatbot that answers frequently asked customer questions and escalates to a human agent when it can't resolve the issue.

## Client Pain Points

- Support team overwhelmed with repetitive questions
- Limited hours (not 24/7)
- Slow response time
- High cost per human agent

## Architecture

```
Customer sends message
        ↓
┌─ Classifier (Haiku) ────────────────────────┐
│                                                │
│  Simple FAQ? → RAG over knowledge base         │
│  Account query? → Tool use (search DB)         │
│  Complaint/complex? → Escalate to human        │
│  Out of scope? → "I can't help with that"      │
└────────────────────────────────────────────────┘
```

## Key Features

### 1. Classification + Routing

```ts
const { object } = await generateObject({
  model: anthropic("claude-haiku-4-5-20241022"),
  schema: z.object({
    category: z.enum(["faq", "account_query", "complaint", "out_of_scope"]),
    confidence: z.number(),
    language: z.enum(["ja", "en"]),
  }),
  prompt: `Clasifica este mensaje de soporte: "${userMessage}"`,
});
```

### 2. Escalation to Human

Criteria for escalation:
- Classifier confidence < 0.7
- The user asks to speak with a person
- Complaint or negative tone
- After 3 unsatisfactory responses (detected via feedback)

### 3. Multi-language

Claude handles Japanese and English natively. A single bot for both without extra configuration.

## Metrics for the Client

| Metric | Without AI | With AI |
|---------|--------|--------|
| First response time | 2-4 hours | Instant |
| Resolution without human | 0% | 60-70% |
| Cost per query | ¥500-1000 | ¥5-20 |
| Availability | 9:00-18:00 | 24/7 |

## Sources

- [Anthropic — Customer Support Use Case](https://docs.anthropic.com/en/docs/about-claude/use-case-guides/customer-support-agent)
- [Intercom — AI Customer Service](https://www.intercom.com/ai-bot)
- [Vercel AI SDK — Chatbot Guide](https://sdk.vercel.ai/docs/guides/multi-step-chats)
