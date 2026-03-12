# Code Assistant (コードアシスタント)

## The Use Case

AI tools that help development teams: code review, automatic documentation, test generation, legacy code explanation.

## Practical Applications

### 1. Automatic Code Review

The LLM reviews PRs and suggests improvements before the human review.

```ts
const review = await generateObject({
  model: anthropic("claude-sonnet-4-5-20250514"),
  schema: z.object({
    issues: z.array(z.object({
      severity: z.enum(["critical", "warning", "suggestion"]),
      file: z.string(),
      line: z.number().optional(),
      description: z.string(),
      suggestion: z.string(),
    })),
    summary: z.string(),
  }),
  prompt: `Revisa este diff de código y encuentra problemas:
\`\`\`diff
${gitDiff}
\`\`\``,
});
```

### 2. Automatic Legacy Code Documentation

Very valuable in Japan where there is a lot of legacy code (COBOL, old Java).

### 3. Test Generation

The LLM generates unit tests from existing code.

### 4. Codebase Chatbot (RAG over code)

Index the repository and allow questions: "Where is authentication handled?", "How does the payment pipeline work?"

## Pitch for Japanese Companies

Legacy code is a huge problem in Japan. Many companies have:
- COBOL/Java systems that nobody understands
- Outdated or nonexistent documentation
- Senior developers who are retiring (2025年問題)

**Pitch:** "I'll put a chatbot on top of your codebase so that new developers can understand the system without depending on the seniors."

## Sources

- [Anthropic — Coding Use Cases](https://docs.anthropic.com/en/docs/about-claude/use-case-guides/coding-agent)
- [GitHub Copilot](https://github.com/features/copilot) — market reference
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — Anthropic's coding agent
