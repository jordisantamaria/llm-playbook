# Model Routing

## El concepto

No todas las peticiones necesitan tu modelo más caro. Enruta las peticiones al tier de modelo apropiado:

```
User request
    ↓
Classifier (cheap model)
    ↓
┌───────────────────────────────┐
│ Simple? → Haiku ($0.80/1M)    │  "What are your hours?" → FAQ lookup
│ Medium? → Sonnet ($3/1M)      │  "Explain my billing" → needs reasoning
│ Complex? → Opus ($15/1M)      │  "Analyze this contract" → deep analysis
└───────────────────────────────┘
```

## Implementación

```ts
import { generateObject, generateText } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { z } from "zod";

// Step 1: Classify with cheap model
const { object: classification } = await generateObject({
  model: anthropic("claude-haiku-4-5-20241022"),
  schema: z.object({
    complexity: z.enum(["simple", "medium", "complex"]),
    reasoning: z.string(),
  }),
  prompt: `Classify this user request complexity:
- simple: factual lookup, FAQ, yes/no questions
- medium: requires some reasoning or explanation
- complex: multi-step analysis, document review, nuanced advice

Request: "${userMessage}"`,
});

// Step 2: Route to appropriate model
const models = {
  simple: anthropic("claude-haiku-4-5-20241022"),
  medium: anthropic("claude-sonnet-4-5-20250514"),
  complex: anthropic("claude-opus-4-20250514"),
};

const { text } = await generateText({
  model: models[classification.complexity],
  messages,
});
```

## Impacto en costes

La clasificación con Haiku se hace en **cada petición**, así que hay que incluirla en el cálculo.

Distribución típica (chatbot de atención al cliente):
- 100% clasificación -> Haiku: 100% x $0.80 = $0.80 (se paga siempre)
- 60% queries simples -> Haiku: 60% x $0.80 = $0.48
- 30% queries medias -> Sonnet: 30% x $3 = $0.90
- 10% queries complejas -> Opus: 10% x $15 = $1.50
- **Coste combinado: ~$3.68/1M** vs $15/1M si usas Opus para todo = **~75% de ahorro**

El coste de clasificación ($0.80) es fijo y se paga en cada petición. Aun así, el ahorro compensa con creces. Pero si tu baseline es Sonnet ($3/1M) en vez de Opus, el ahorro baja a ~$0.12/1M — en ese caso el routing puede no merecer la pena y es mejor usar Sonnet para todo.

## Alternativa: Cascading

Empieza con modelo barato. Si el usuario no queda satisfecho, escala a uno mejor.

```
Pregunta 1 → Haiku (barato)
  → Usuario contento → fin
  → Usuario insiste / reformula / dice "eso no es correcto" → Sonnet (mejor)
    → Usuario contento → fin
    → Usuario sigue insatisfecho → Opus (el mejor)
```

La mejor señal de que la respuesta no fue suficiente es **el propio usuario**, no el modelo evaluándose a sí mismo.

```ts
// Track failed attempts per conversation
function selectModel(conversation: Message[]) {
  const retries = countUserRetries(conversation); // user rephrased, said "that's wrong", etc.

  if (retries === 0) return anthropic("claude-haiku-4-5-20241022");
  if (retries === 1) return anthropic("claude-sonnet-4-5-20250514");
  return anthropic("claude-opus-4-20250514");
}

const { text } = await generateText({
  model: selectModel(messages),
  messages,
});
```

**Ventaja:** no pagas llamada de clasificación extra. El 80%+ de peticiones se resuelven con Haiku y solo escalas cuando realmente hace falta.

**Nota:** detectar que el usuario "insiste" puede ser tan simple como contar mensajes consecutivos sobre el mismo tema, o detectar frases como "eso no es lo que pregunté", "no entiendo", "puedes explicar mejor", etc.

## Fuentes

- [Anthropic — Model Selection](https://docs.anthropic.com/en/docs/about-claude/models)
- [Martian — LLM Router](https://withmartian.com/blog/router)
- [Not Diamond — Model Routing](https://www.notdiamond.ai/)
