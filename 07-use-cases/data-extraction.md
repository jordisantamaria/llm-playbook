# Data Extraction (データ抽出)

## The Use Case

Convert unstructured data (emails, PDFs, web pages, free text) into structured data that can be stored in a database.

## Difference from Document Processing

- **Document processing** = extract data from visual documents (invoices, forms)
- **Data extraction** = extract data from any text (emails, logs, web scraping, messy CSVs)

## Example: Email Extraction

```ts
const emailSchema = z.object({
  sender: z.string(),
  intent: z.enum(["inquiry", "order", "complaint", "information"]),
  products: z.array(z.string()),
  urgency: z.enum(["low", "medium", "high"]),
  requestedAction: z.string().optional(),
});

const { object } = await generateObject({
  model: anthropic("claude-haiku-4-5-20241022"), // Haiku is sufficient for extraction
  schema: emailSchema,
  prompt: `Extrae información estructurada de este email de cliente:
"${emailContent}"`,
});

// Save to DB
await db.insert(customerRequests).values(object);
```

## Example: Web Scraping + Structuring

```ts
// 1. Scrape (with Cheerio, Playwright, etc.)
const rawHtml = await fetchPage(url);

// 2. Extract data with LLM
const { object } = await generateObject({
  model: anthropic("claude-haiku-4-5-20241022"),
  schema: z.object({
    companyName: z.string(),
    industry: z.string(),
    employees: z.number().optional(),
    location: z.string(),
    description: z.string(),
  }),
  prompt: `Extrae información de esta empresa a partir de su web:
${rawText}`,
});
```

## Applications in Japan

- **Lead generation** — extract company data from web directories
- **Email processing** — classify and extract data from inquiries
- **Legacy data ETL** — convert messy CSVs/Excel files into clean data
- **Feedback analysis** — extract themes and sentiment from free-text surveys

## Cost

Haiku is sufficient for most extractions → very cheap (~$0.80/1M input tokens).
10,000 emails/month ≈ $5-10/month.

## Sources

- [Anthropic — Text Extraction](https://docs.anthropic.com/en/docs/about-claude/use-case-guides)
- [Vercel AI SDK — generateObject](https://sdk.vercel.ai/docs/ai-sdk-core/generating-structured-data)
