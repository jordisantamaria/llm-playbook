# Function Calling / Tool Use

## What It Is

The LLM doesn't just generate text — it can **decide to call functions** that you define. The LLM chooses which tool to use and what arguments to pass, but YOU are the one who executes the function.

```
User: "What's the weather in Tokyo?"
  → LLM sees available tools → decides to call get_weather(city: "Tokyo")
  → YOU execute get_weather("Tokyo") → return result to LLM
  → LLM: "It's currently 15°C and sunny in Tokyo."
```

**The LLM never executes code.** It only decides what to call and with what parameters.

## Claude API — Tool Use

### 1. Define Tools

```ts
const tools = [
  {
    name: "get_weather",
    description: "Get current weather for a city",
    input_schema: {
      type: "object",
      properties: {
        city: { type: "string", description: "City name (e.g., 'Tokyo', '東京')" },
      },
      required: ["city"],
    },
  },
  {
    name: "search_database",
    description: "Search the product database",
    input_schema: {
      type: "object",
      properties: {
        query: { type: "string" },
        category: { type: "string", enum: ["electronics", "clothing", "food"] },
      },
      required: ["query"],
    },
  },
];
```

### 2. Send Message with Tools

```ts
const message = await anthropic.messages.create({
  model: "claude-sonnet-4-5-20250514",
  max_tokens: 1024,
  tools,
  messages: [{ role: "user", content: "What's the weather in Tokyo?" }],
});
```

### 3. Handle the Tool Use Response

```ts
// The model's response contains a tool_use block
if (message.stop_reason === "tool_use") {
  const toolUse = message.content.find((c) => c.type === "tool_use");
  // toolUse = { type: "tool_use", name: "get_weather", input: { city: "Tokyo" } }

  // Execute the function yourself
  const result = await executeFunction(toolUse.name, toolUse.input);

  // Send the result back to the model
  const finalResponse = await anthropic.messages.create({
    model: "claude-sonnet-4-5-20250514",
    max_tokens: 1024,
    tools,
    messages: [
      { role: "user", content: "What's the weather in Tokyo?" },
      { role: "assistant", content: message.content },
      {
        role: "user",
        content: [{
          type: "tool_result",
          tool_use_id: toolUse.id,
          content: JSON.stringify(result),
        }],
      },
    ],
  });
}
```

## Vercel AI SDK (simpler)

```ts
import { streamText, tool } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { z } from "zod";

const result = streamText({
  model: anthropic("claude-sonnet-4-5-20250514"),
  tools: {
    getWeather: tool({
      description: "Get current weather for a city",
      parameters: z.object({
        city: z.string().describe("City name"),
      }),
      execute: async ({ city }) => {
        // Your actual implementation
        const weather = await fetchWeather(city);
        return weather;
      },
    }),
  },
  messages,
});
```

The SDK handles the tool_use -> execute -> tool_result loop automatically.

## Key Design Principles

1. **Good descriptions matter** — the LLM reads them to decide when to use the tool
2. **Constrain the inputs** — use enums, required fields, descriptions
3. **Handle errors gracefully** — return error messages as tool results, don't throw
4. **Don't expose dangerous operations** — the LLM might call them unexpectedly

## Sources

- [Anthropic — Tool Use Guide](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview)
- [OpenAI — Function Calling](https://platform.openai.com/docs/guides/function-calling)
- [Vercel AI SDK — Tools](https://sdk.vercel.ai/docs/ai-sdk-core/tools-and-tool-calling)
