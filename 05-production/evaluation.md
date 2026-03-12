# Evaluation

## The Problem

How do you know if the LLM is giving good answers? You can't write unit tests for non-deterministic output.

## Evaluation Approaches

### 1. LLM-as-Judge

Use a (more powerful) LLM to evaluate the output of another LLM:

```ts
const evaluation = await generateObject({
  model: anthropic("claude-sonnet-4-5-20250514"),
  schema: z.object({
    relevance: z.number().min(1).max(5).describe("How relevant is the answer to the question?"),
    accuracy: z.number().min(1).max(5).describe("How factually accurate is the answer?"),
    completeness: z.number().min(1).max(5).describe("Does the answer fully address the question?"),
    reasoning: z.string().describe("Brief explanation of scores"),
  }),
  prompt: `Evaluate this Q&A pair:
Question: ${question}
Context provided: ${context}
Answer: ${answer}

Score each dimension from 1-5.`,
});
```

- Cheap and scalable
- Not perfect, but catches obvious failures
- Good for regression testing (run it on a test set after every change)

### 2. Ground Truth Comparison

Maintain a set of question-answer pairs:

```ts
const testCases = [
  {
    question: "What is the refund policy?",
    expectedAnswer: "30-day money-back guarantee",
    context: "Our refund policy allows returns within 30 days...",
  },
  // ... more test cases
];

for (const testCase of testCases) {
  const answer = await rag.query(testCase.question);
  const score = await evaluateWithLLM(testCase.question, testCase.expectedAnswer, answer);
  console.log(`${testCase.question}: ${score}/5`);
}
```

### 3. Retrieval Evaluation (for RAG)

Test that the correct chunks are being retrieved:

```ts
const retrievalTests = [
  {
    query: "refund policy",
    expectedSources: ["terms-of-service.pdf"],
  },
];

for (const test of retrievalTests) {
  const chunks = await findRelevantChunks(test.query);
  const sources = chunks.map((c) => c.source);
  const recall = test.expectedSources.filter((s) => sources.includes(s)).length / test.expectedSources.length;
  console.log(`Retrieval recall: ${recall}`);
}
```

### 4. Human Evaluation

For high-stakes applications:
- Sample N conversations per week
- Have humans evaluate quality
- Track trends over time
- Most accurate but doesn't scale

## What to Measure

| Metric | What it measures | How |
|--------|-----------------|-----|
| **Relevance** | Does it answer the question? | LLM-as-judge |
| **Faithfulness** | Is it grounded in the provided context? (no hallucinations) | LLM-as-judge |
| **Retrieval recall** | Are the correct documents being retrieved? | Ground truth |
| **Latency** | Response time | Automated |
| **User satisfaction** | Thumbs up/down | In-app feedback |

## Practical Setup

1. **Create a test set** -- 50-100 representative questions with expected answers
2. **Run evals on every change** -- new prompt, new model, new chunking strategy
3. **Track scores over time** -- catch regressions before users do
4. **A/B test in production** -- compare model versions with real traffic

## Sources

- [Anthropic — Evaluating AI Models](https://docs.anthropic.com/en/docs/build-with-claude/develop-tests)
- [Langfuse — LLM Evaluation](https://langfuse.com/docs/scores/overview)
- [RAGAS — RAG Evaluation Framework](https://docs.ragas.io/)
- [Braintrust — Evals](https://www.braintrust.dev/docs/guides/evals)
