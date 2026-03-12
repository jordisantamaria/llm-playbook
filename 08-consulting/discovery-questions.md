# Discovery Questions (商談での質問)

## Goal

In the first meeting, your job is not to sell — it's to **understand the problem**. The right questions position you as a consultant, not as a developer looking for work.

## Questions about the Problem

### Understanding the Current Pain

- "What is the manual process that takes the most time in your team?"
- "How many people are currently dedicated to this task?"
- "How much time do they spend per week/month?"
- "What errors occur most frequently in this process?"

### Understanding the Data

- "What type of documents/data do you handle?" (PDFs, emails, CSVs, databases)
- "What language(s) are the data in?"
- "What volume do you process?" (documents/month, queries/day)
- "Where are they currently stored?" (SharePoint, S3, local databases)
- "Is there sensitive data that cannot leave your infrastructure?"

### Understanding the Expected Output

- "What would the ideal solution look like?"
- "Who would use this tool?" (internal employees, end customers)
- "Do you need it to work in Japanese, English, or both?"
- "What level of accuracy do you need?" (is 90% acceptable? do you need 99%?)

## Technical Questions

### Infrastructure

- "What cloud do you use?" (AWS, Azure, GCP, on-premise)
- "Do you have security or compliance restrictions?" (ISMS, Pマーク, SOC2)
- "Can you use external APIs or do you need everything on-premise?"
- "Do you have an internal development team?"

### Previous Experience with AI

- "Have you tried any AI solution before?"
- "What worked and what didn't?"
- "Do you have specific expectations about which model to use?" (sometimes the client already has an opinion)

## Business Questions

### Budget and Timeline

- "Do you have a defined budget for this project?"
- "What is the ideal timeline?" (MVP in 1 month, production in 3 months)
- "Do you prefer a quick MVP to validate or a complete project?"

### Success

- "How would you measure the success of this project?"
- "What KPIs are important?" (time saved, errors reduced, customer satisfaction)

## Tricky Questions the Client May Ask

| Client question | How to respond |
|---------------------|---------------|
| "Can AI replace our employees?" | "AI works better as a tool that assists your team, not as a replacement. It automates repetitive tasks so your team can focus on higher-value work." |
| "Can we just use ChatGPT directly?" | "ChatGPT is excellent for individual use, but to integrate AI into your business processes you need a custom solution that connects to your data and systems." |
| "How much does the OpenAI/Claude API cost?" | Give a concrete example with their estimated volume. "For 10,000 queries/month, we estimate ~¥10,000/month in API costs." |
| "Is it safe to send our data?" | "Claude and OpenAI APIs don't train on your data. Additionally, we can use Azure OpenAI or AWS Bedrock where data doesn't leave your infrastructure." |

## Meeting Framework

```
1. Listen to the problem (15 min)
   → Don't interrupt, take notes

2. Clarification questions (15 min)
   → Use the questions above

3. Initial high-level proposal (10 min)
   → "Based on what you're telling me, I think we could..."
   → Don't be too specific yet

4. Next steps (5 min)
   → "I'll prepare a detailed proposal with cost estimation and timeline"
```

## Sources

- [Anthropic — Use Case Guide](https://docs.anthropic.com/en/docs/about-claude/use-case-guides)
- [The Mom Test (book)](https://www.momtestbook.com/) — how to ask questions that reveal the truth
