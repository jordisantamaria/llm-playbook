# Document Processing (書類処理)

## The Use Case

Automate data extraction from documents: invoices, contracts, forms, receipts.

## Client Pain Points

- Manual data entry from invoices/receipts (手作業)
- Human errors in transcription
- Slow processing of large volumes
- Cost of dedicated data entry personnel

## How It Works

```
Document (PDF/image)
        ↓
┌─ Multimodal (Vision API) ─────────────────┐
│                                            │
│  Claude receives the image directly        │
│  + extraction prompt                       │
│  + expected JSON schema                    │
│                                            │
│  → Structured output with extracted data   │
└────────────────────────────────────────────┘
        ↓
Validation + storage in DB
```

## Implementation

```ts
import { generateObject } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { z } from "zod";

const invoiceSchema = z.object({
  vendorName: z.string(),
  invoiceNumber: z.string(),
  date: z.string(),
  items: z.array(z.object({
    description: z.string(),
    quantity: z.number(),
    unitPrice: z.number(),
    total: z.number(),
  })),
  subtotal: z.number(),
  tax: z.number(),
  total: z.number(),
  currency: z.enum(["JPY", "USD", "EUR"]),
});

const { object } = await generateObject({
  model: anthropic("claude-sonnet-4-5-20250514"),
  schema: invoiceSchema,
  messages: [{
    role: "user",
    content: [
      { type: "image", image: invoiceImageBuffer },
      { type: "text", text: "Extrae todos los datos de esta factura." },
    ],
  }],
});
```

## Advantages over Traditional OCR

| | Traditional OCR | LLM Vision |
|--|-----------------|-----------|
| Templates | Needs one per format | Understands any format |
| Mixed Japanese + English | Difficult | Native |
| Complex tables | Often fails | Handles well |
| Context | Doesn't understand what each field is | Understands semantics |
| Setup | Heavy configuration | A single prompt |

## Applications in Japan

- **Invoices (請求書)** — data extraction for accounting
- **Receipts (領収書)** — automate expense reports (経費精算)
- **Contracts (契約書)** — extract dates, parties, amounts, key clauses
- **Government forms** — many are still PDF/paper

## Sources

- [Anthropic — Vision Guide](https://docs.anthropic.com/en/docs/build-with-claude/vision)
- [OpenAI — Vision](https://platform.openai.com/docs/guides/vision)
- [Vercel AI SDK — Multi-modal](https://sdk.vercel.ai/docs/ai-sdk-core/multi-modal)
