# How LLMs Work

## Tokens

- LLMs don't read text directly -- they read **tokens** (subword units)
- ~1 token = ~4 characters in English, ~1-2 characters in Japanese
- Each API call has **input tokens** (what you send) and **output tokens** (what the model generates)
- You pay per token -- this is the main cost factor

## Context Window

- The maximum number of tokens the model can process in a single request
- Includes: system prompt + conversation history + user message + model response
- If you exceed the limit, the oldest messages get truncated or the request fails

| Model | Context Window |
|-------|---------------|
| Claude Sonnet 4.5 | 200K tokens |
| Claude Opus 4 | 200K tokens |
| GPT-4o | 128K tokens |
| Gemini 2.5 Pro | 1M tokens |

## Temperature

- Controls the randomness of the output (0.0 to 1.0+)
- `temperature: 0` -- deterministic, same input = (almost) same output. Use for: data extraction, classification, structured output
- `temperature: 0.7` -- balanced creativity. Use for: chatbots, general conversation
- `temperature: 1.0+` -- very creative/random. Use for: brainstorming, creative writing

## Top-p (Nucleus Sampling)

- An alternative to temperature for controlling randomness
- `top_p: 0.9` -- the model considers the tokens that make up 90% of the probability mass
- In general: use temperature OR top-p, not both at the same time
- In practice, temperature is more intuitive and more commonly used

## Key Mental Model

```
User prompt (tokens) → Model processes → Output tokens (streamed or complete)
                        ↑
              System prompt + history
              (all counts against context window)
```

## Practical Implications

- **Long system prompts eat into your context window** -- keep them concise
- **Japanese text uses ~2x more tokens** than English for the same content -- keep this in mind for cost estimates with JP clients
- **Context window ≠ memory** -- the model has no memory between requests, you have to resend the conversation history every time

## Sources

- [Anthropic - Tokens](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching#token-counting)
- [OpenAI - Tokenizer](https://platform.openai.com/tokenizer)
- [Anthropic - Model comparison](https://docs.anthropic.com/en/docs/about-claude/models)
- [OpenAI - API Reference (temperature, top_p)](https://platform.openai.com/docs/api-reference/chat/create)
