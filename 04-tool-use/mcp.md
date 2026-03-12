# MCP — Model Context Protocol

## What Is MCP

An open standard from Anthropic for connecting LLMs with external tools, data sources, and services. Think of it as **USB-C for AI** — a standard protocol for connecting to anything.

```
LLM (Claude, GPT, etc.)
  ↕ MCP Protocol
MCP Server (your tools, databases, APIs)
```

## Why It Matters

Without MCP: every integration is custom code, coupled to a single provider.
With MCP: you define your tools once, and any MCP-compatible client can use them.

## Core Concepts

- **MCP Server:** Exposes tools, resources, and prompts through a standard protocol
- **MCP Client:** Any application that connects to MCP servers (Claude Desktop, Claude Code, IDEs)
- **Tools:** Functions the LLM can call (same as function calling, but standardized)
- **Resources:** Data the LLM can read (files, database records, API responses)

## Building an MCP Server

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({
  name: "my-company-tools",
  version: "1.0.0",
});

// Define a tool
server.tool(
  "search_products",
  "Search the product catalog",
  {
    query: z.string().describe("Search query"),
    category: z.string().optional().describe("Product category"),
  },
  async ({ query, category }) => {
    const results = await db.searchProducts(query, category);
    return {
      content: [{ type: "text", text: JSON.stringify(results) }],
    };
  }
);

// Start server
const transport = new StdioServerTransport();
await server.connect(transport);
```

## Consulting Angle

MCP is valuable for enterprise clients because:

1. **Integration with internal tools** — connect LLMs to Slack, Jira, internal DBs
2. **Standardized** — you're not locked into a single AI provider
3. **Secure** — tools run on the client's infrastructure, data doesn't leave
4. **Composable** — add/remove capabilities without changing the LLM code

Example pitch: "I can build MCP servers that connect Claude/GPT to your internal systems — CRM, database, ticketing — so your team can query company data in natural language."

## Sources

- [MCP Official Docs](https://modelcontextprotocol.io/)
- [MCP GitHub — TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [Anthropic — MCP Announcement](https://www.anthropic.com/news/model-context-protocol)
- [MCP — Example Servers](https://github.com/modelcontextprotocol/servers)
