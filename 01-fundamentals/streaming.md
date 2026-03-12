# Streaming

## Why Streaming Matters

- Without streaming: the user waits 3-10 seconds staring at a spinner
- With streaming: tokens appear as they are generated, feels instantaneous
- **Non-negotiable for any production chat UI**

## How It Works

LLM APIs use **Server-Sent Events (SSE)** -- the server sends chunks of the response as they are generated.

```
Client request → Server starts generating → Token 1 → Token 2 → Token 3 → ... → [DONE]
```

## Vercel AI SDK (Recommended Approach)

The simplest way to implement streaming in Next.js:

### API Route (Server)

```ts
// app/api/chat/route.ts
import { anthropic } from "@ai-sdk/anthropic";
import { streamText } from "ai";

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: anthropic("claude-sonnet-4-5-20250514"),
    system: "You are a helpful assistant.",
    messages,
  });

  return result.toDataStreamResponse();
}
```

### Client Component

```tsx
// components/chat.tsx
"use client";
import { useChat } from "@ai-sdk/react";

export function Chat() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();

  return (
    <div>
      {messages.map((m) => (
        <div key={m.id}>
          <strong>{m.role}:</strong> {m.content}
        </div>
      ))}
      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

That's it. `useChat` takes care of:
- Sending messages to the API route
- Streaming the response token by token
- Managing conversation history
- Loading states

## Switching Providers in 1 Line

```ts
// Change from Claude to OpenAI:
import { openai } from "@ai-sdk/openai";
const result = streamText({
  model: openai("gpt-4o"),  // only this line changes
  // ...
});
```

## Key Takeaways

- Vercel AI SDK abstracts away all the SSE complexity
- The `useChat` hook manages the entire chat lifecycle on the client
- Conversation history is sent automatically with each request
- Works with Claude, OpenAI, Gemini, Mistral -- same code

## Sources

- [Vercel AI SDK - Streaming](https://sdk.vercel.ai/docs/ai-sdk-core/generating-text#streamtext)
- [Vercel AI SDK - useChat](https://sdk.vercel.ai/docs/ai-sdk-ui/chatbot)
- [MDN - Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [Anthropic - Streaming Messages](https://docs.anthropic.com/en/api/messages-streaming)
