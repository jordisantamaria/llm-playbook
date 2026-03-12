# Content Generation (コンテンツ生成)

## The Use Case

Generate marketing content, translations, localization, emails, product descriptions.

## Applications

### 1. Translation and Localization JP↔EN

It's not just translating — it's **localizing**: adapting tone, formalities (敬語 levels), and cultural conventions.

```ts
const { object } = await generateObject({
  model: anthropic("claude-sonnet-4-5-20250514"),
  schema: z.object({
    translation: z.string(),
    formalityLevel: z.enum(["casual", "polite", "formal", "honorific"]),
    notes: z.string().optional(),
  }),
  prompt: `Traduce al japonés con nivel de formalidad "formal" (ビジネスメール向け):
"We're excited to announce our new product launch next month."`,
});
```

### 2. Marketing Copy

Generate text variations for A/B testing, adapt messages by audience.

### 3. Product Descriptions

From technical specifications, generate descriptions for e-commerce.

### 4. Email Drafting

Generate business email drafts in Japanese (respecting the formal structure of ビジネスメール).

## Value for Japanese Companies

- **Companies expanding abroad** — need quality English content
- **Foreign companies in Japan** — need natural Japanese localization
- **E-commerce** — product descriptions in multiple languages
- **Marketing** — generate variations quickly

## Important Limitations

- **Always needs human review** — the LLM can generate incorrect content
- **Brand and tone** — the LLM needs context about the brand voice
- **Sensitive data** — don't send confidential client information to external APIs

## Sources

- [Anthropic — Content Generation Use Case](https://docs.anthropic.com/en/docs/about-claude/use-case-guides)
- [DeepL API](https://www.deepl.com/pro-api) — specialized alternative for translation
