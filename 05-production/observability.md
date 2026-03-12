# Observability

## Why It Matters

LLMs are non-deterministic. You need to know:
- What prompts are being sent
- What the model responds
- How long it takes
- How much it costs
- When it fails or hallucinates

## What to Log

| Field | Why |
|-------|-----|
| Timestamp | Debugging, usage patterns |
| User ID | Per-user analytics, abuse detection |
| Model used | Cost tracking, quality comparison |
| Input tokens | Cost calculation |
| Output tokens | Cost calculation |
| Latency (ms) | Performance monitoring |
| Prompt (system + user) | Debugging, quality improvement |
| Response | Quality review, compliance |
| Tool calls | Agent debugging |
| Error (if any) | Reliability monitoring |

## Simple Logging Approach

```ts
async function trackedGenerate(params: GenerateParams) {
  const start = Date.now();

  try {
    const result = await generateText(params);

    await log({
      model: params.model,
      inputTokens: result.usage.promptTokens,
      outputTokens: result.usage.completionTokens,
      latencyMs: Date.now() - start,
      // Be careful with PII
      promptHash: hash(params.prompt),
      success: true,
    });

    return result;
  } catch (error) {
    await log({
      model: params.model,
      latencyMs: Date.now() - start,
      success: false,
      error: error.message,
    });
    throw error;
  }
}
```

## Managed Platforms

For production, use a dedicated LLM observability platform:

| Platform | What it does | Pricing |
|----------|-------------|---------|
| **Langfuse** | Open-source LLM observability, traces, evals | Free self-hosted, cloud from $0 |
| **Helicone** | Proxy-based logging, caching, rate limiting | Free tier available |
| **Braintrust** | Evals + logging | Free tier available |

### Langfuse Integration (Recommended -- Open Source)

```ts
import { Langfuse } from "langfuse";

const langfuse = new Langfuse({
  publicKey: process.env.LANGFUSE_PUBLIC_KEY,
  secretKey: process.env.LANGFUSE_SECRET_KEY,
});

// Trace a generation
const trace = langfuse.trace({ name: "chat", userId });
const generation = trace.generation({
  name: "llm-call",
  model: "claude-sonnet-4-5-20250514",
  input: messages,
});

const result = await generateText({ model, messages });

generation.end({ output: result.text, usage: result.usage });
```

## Key Metrics Dashboard

Track these weekly:
- **Total cost** -- are we within budget?
- **Cost per conversation** -- is it going up?
- **P95 latency** -- are users waiting too long?
- **Error rate** -- is the API failing?
- **Top queries** -- what are users asking? (this informs product decisions)

## Sources

- [Langfuse Docs](https://langfuse.com/docs)
- [Helicone Docs](https://docs.helicone.ai/)
- [Vercel AI SDK — Telemetry](https://sdk.vercel.ai/docs/ai-sdk-core/telemetry)
- [Braintrust Docs](https://www.braintrust.dev/docs)
