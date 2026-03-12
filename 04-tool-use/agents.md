# Agents

## What Is an Agent

An agent is an LLM in a **loop** that can use tools, observe results, and decide what to do next — until the task is complete.

```
          ┌──────────────────────────────────┐
          │                                  │
User  →  LLM decides action  →  Execute tool  →  Observe result
          │                                  │
          │  Task complete? ──── No ─────────┘
          │       │
          │      Yes
          │       ↓
          └──  Final answer
```

A chatbot answers questions. An agent **completes tasks**.

## Agent Loop (conceptual)

```ts
async function agentLoop(userMessage: string, maxSteps = 10) {
  const messages = [{ role: "user", content: userMessage }];

  for (let step = 0; step < maxSteps; step++) {
    const response = await anthropic.messages.create({
      model: "claude-sonnet-4-5-20250514",
      max_tokens: 4096,
      tools,
      messages,
    });

    // Add assistant response to history
    messages.push({ role: "assistant", content: response.content });

    // If the model wants to use a tool
    if (response.stop_reason === "tool_use") {
      const toolUse = response.content.find((c) => c.type === "tool_use");
      const result = await executeTool(toolUse.name, toolUse.input);

      // Add tool result to history
      messages.push({
        role: "user",
        content: [{ type: "tool_result", tool_use_id: toolUse.id, content: JSON.stringify(result) }],
      });
      continue; // LLM decides next step
    }

    // Model responded with text — task is done
    return response.content[0].text;
  }

  return "Max steps reached";
}
```

## Vercel AI SDK — maxSteps

The SDK handles the agent loop for you:

```ts
const result = streamText({
  model: anthropic("claude-sonnet-4-5-20250514"),
  tools: {
    searchDB: tool({ /* ... */ }),
    sendEmail: tool({ /* ... */ }),
    createTicket: tool({ /* ... */ }),
  },
  maxSteps: 5, // LLM can chain up to 5 tool calls
  messages,
});
```

## Agent Patterns

### ReAct (Reasoning + Acting)

The model thinks, then acts, then observes:

```
Thought: The user wants to find orders from last week. I need to search the database.
Action: searchOrders({ dateFrom: "2024-03-01", dateTo: "2024-03-07" })
Observation: Found 3 orders: [...]
Thought: I have the orders. The user also asked about total revenue. I need to calculate.
Action: calculateTotal({ orders: [...] })
Observation: Total: ¥450,000
Thought: I have all the information needed.
Answer: Last week you had 3 orders totaling ¥450,000.
```

### Human-in-the-Loop

The agent proposes actions, the human approves before execution:

```ts
// Agent suggests sending an email
if (toolUse.name === "send_email") {
  // Show to user for approval before executing
  const approved = await askUserApproval(toolUse.input);
  if (!approved) {
    // Return rejection as tool result
    messages.push({
      role: "user",
      content: [{ type: "tool_result", tool_use_id: toolUse.id, content: "User rejected this action." }],
    });
    continue;
  }
}
```

**Critical for production** — you never want an agent sending emails or modifying data without approval.

## Key Considerations

| Concern | Solution |
|---------|----------|
| **Runaway loops** | Set maxSteps, implement timeout |
| **Dangerous actions** | Human-in-the-loop for writes/sends |
| **Cost control** | Each step = API call = tokens = money |
| **Error handling** | Return the error as a tool result, let the LLM adapt |
| **Observability** | Log each step: tool called, input, output, time |

## Sources

- [Anthropic — Building Agents](https://docs.anthropic.com/en/docs/build-with-claude/agentic)
- [Vercel AI SDK — Multi-Step Calls](https://sdk.vercel.ai/docs/ai-sdk-core/tools-and-tool-calling#multi-step-calls)
- [ReAct Paper](https://arxiv.org/abs/2210.03629)
- [Anthropic — Agent Design Patterns](https://www.anthropic.com/engineering/building-effective-agents)
