# Build vs Buy

## Direct API vs Platforms

### Direct API (Claude API, OpenAI API)

You call the API directly from your code.

**Pros:**
- Full control over prompts, models, pipeline
- Lowest cost (no intermediary markup)
- Provider-specific features (Claude's prompt caching, extended thinking)

**Cons:**
- You build and maintain everything
- You need to handle rate limiting, retries, failover yourself

**Ideal for:** custom applications, startups, when you need full control

### Azure OpenAI

OpenAI models hosted on Azure infrastructure.

**Pros:**
- Enterprise compliance (data residency, SLAs)
- Japanese enterprise clients often require Azure
- Same API as OpenAI, easy to migrate
- VNet integration, private endpoints

**Cons:**
- Slightly behind on latest models (deployment delay)
- Azure subscription complexity
- Higher cost than direct API

**Ideal for:** Japanese enterprise clients with existing Azure contracts

### AWS Bedrock

Multiple models (Claude, Llama, Mistral) through AWS.

**Pros:**
- All models through a single AWS API
- Data stays in AWS (important for compliance)
- Works with existing AWS infrastructure (IAM, VPC, CloudWatch)
- Claude is available on Bedrock

**Cons:**
- Not always the latest model versions immediately
- AWS pricing is per-token, can be higher
- Another AWS service to manage

**Ideal for:** companies heavily invested in AWS

### Google Vertex AI

Gemini and other models through Google Cloud.

**Pros:**
- Gemini models, Google Search integration
- Good if the client uses Google Cloud
- Grounding with Google Search

**Cons:**
- Smaller model selection than Bedrock
- Less enterprise adoption in Japan compared to Azure/AWS

## Client Decision Framework

```
Client has Azure contract?
  → Azure OpenAI (they'll want this for compliance)

Client has AWS infrastructure?
  → AWS Bedrock (keep everything in one cloud)

Client is a startup / small team?
  → Direct API (fastest to build, cheapest)

Client needs multiple models?
  → AWS Bedrock or direct APIs with Vercel AI SDK

Client has strict data residency requirements?
  → Azure OpenAI or AWS Bedrock (private endpoints)
```

## Consulting Angle

In Japan, the build-vs-buy question is often answered based on the client's existing cloud provider:
- **Traditional SIer / Enterprise:** Azure (Microsoft relationship)
- **Web companies:** AWS
- **Startups:** Direct API

Know all three options so you can advise. Clients value someone who says "based on your infrastructure, I recommend X" over "I only know how to use the direct API."

## Sources

- [Azure OpenAI Service](https://azure.microsoft.com/en-us/products/ai-services/openai-service)
- [AWS Bedrock](https://aws.amazon.com/bedrock/)
- [Google Vertex AI](https://cloud.google.com/vertex-ai)
- [Anthropic — Claude on AWS](https://www.anthropic.com/claude/aws-bedrock)
