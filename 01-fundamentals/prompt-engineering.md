# Prompt Engineering

## System Prompts

The system prompt defines the model's behavior throughout the entire conversation.

```ts
const response = await anthropic.messages.create({
  model: "claude-sonnet-4-5-20250514",
  system: "You are a customer support agent for Acme Corp. Answer only questions about our products. If the question is unrelated, politely redirect.",
  messages: [{ role: "user", content: "..." }],
});
```

**Best practices:**
- Be specific about the role, constraints, and output format
- Put the most important instructions first
- Use XML tags to structure complex prompts (Claude handles them very well)

## Few-Shot Prompting

Provide examples of the input/output pattern you want:

```
Extract the company name and amount from this invoice.

Example 1:
Input: "Invoice from Toyota Motor Corp. Total: ¥1,500,000"
Output: {"company": "Toyota Motor Corp.", "amount": 1500000, "currency": "JPY"}

Example 2:
Input: "Bill to: Sony Group. Amount due: ¥850,000"
Output: {"company": "Sony Group", "amount": 850000, "currency": "JPY"}

Now extract from:
Input: "Payment request from Rakuten Inc. for ¥2,300,000"
```

## Chain-of-Thought (CoT)

Ask the model to think step by step before answering:

```
Analyze this customer complaint and recommend an action.
Think step by step:
1. What is the customer's core issue?
2. What is the severity level?
3. What department should handle this?
4. What is the recommended response?
```

- Improves accuracy on complex reasoning tasks
- Useful for: classification, analysis, multi-step decisions
- Claude supports "extended thinking" natively -- dedicated reasoning before answering

## Prompting Patterns for Production

| Pattern | When to use |
|---------|-------------|
| **Role assignment** | Always -- defines behavior boundaries |
| **Output format specification** | When you need structured data (JSON, markdown) |
| **Few-shot examples** | When the task is ambiguous or highly domain-specific |
| **Chain-of-thought** | Complex reasoning, analysis, multi-step tasks |
| **Constraints** | "Do NOT answer questions about...", "Always respond in Japanese" |
| **XML tags** | Complex prompts with Claude -- `<context>`, `<instructions>`, `<examples>` |

## Sources

- [Anthropic - Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [OpenAI - Prompt Engineering Best Practices](https://platform.openai.com/docs/guides/prompt-engineering)
- [Anthropic - Extended Thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)
- [Learn Prompting](https://learnprompting.org/)
