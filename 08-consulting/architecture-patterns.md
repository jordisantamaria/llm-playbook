# Architecture Patterns (アーキテクチャパターン)

## Common Patterns in AI Applications

### 1. RAG (Retrieval Augmented Generation)

The most common pattern. The LLM responds based on the client's documents.

```
Documents → Embeddings → Vector DB
                                ↓
User question → Embed → Search → Top-k chunks → LLM → Response
```

**When to use it:** Internal knowledge base, document Q&A, customer support
**See:** [03-rag/rag-pipeline.md](../03-rag/rag-pipeline.md)

### 2. Agent Loop

The LLM decides what actions to take in a loop until the task is completed.

```
User request → LLM → Tool call → Observe → LLM → Tool call → ... → Final answer
```

**When to use it:** Workflow automation, multi-step tasks, when the LLM needs to interact with systems
**See:** [04-tool-use/agents.md](../04-tool-use/agents.md)

### 3. Classification + Routing

A cheap model classifies the request and sends it to the appropriate pipeline.

```
Input → Classifier (Haiku) → Route A: Simple → Fast response
                            → Route B: Complex → RAG pipeline
                            → Route C: Action → Agent loop
                            → Route D: Escalate → Human
```

**When to use it:** Customer support, any system that handles different types of requests

### 4. Human-in-the-Loop

The agent proposes actions, a human approves before execution.

```
Input → LLM proposes action → Show to user → [Approve/Reject] → Execute
```

**When to use it:** Any action with real impact (sending emails, modifying data, approving expenses)
**Rule:** In production, everything that has side-effects needs human approval.

### 5. Map-Reduce (Batch Processing)

Process many items in parallel, then combine results.

```
100 documents → Map: Summarize each one (in parallel) → Reduce: Combine summaries → Final summary
```

**When to use it:** Processing large volumes of documents, massive data analysis

### 6. Prompt Chain

Chain multiple LLM calls where the output of one is the input of the next.

```
Step 1: Extract data → Step 2: Validate → Step 3: Classify → Step 4: Format
```

**When to use it:** Complex tasks that are better divided into specialized steps.
Each step can use a different prompt optimized for that subtask.

## How to Choose

```
Does the LLM need access to client data? → RAG
Does the LLM need to execute actions? → Agent Loop
Are there different types of requests? → Classification + Routing
Do the actions have real impact? → Human-in-the-Loop
Do you need to process many items? → Map-Reduce
Does the task have clear sequential steps? → Prompt Chain
```

In practice, most apps combine several patterns. A typical customer support bot uses Classification + RAG + Human-in-the-Loop.

## Sources

- [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [LangChain — Architecture Patterns](https://js.langchain.com/docs/concepts/)
- [Vercel AI SDK — Patterns](https://sdk.vercel.ai/docs/guides)
