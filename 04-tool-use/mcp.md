# MCP — Model Context Protocol

## Qué es MCP

Un estándar abierto de Anthropic para conectar LLMs con tools externos, fuentes de datos y servicios. Piensa en ello como **USB-C para IA** — un protocolo estándar para conectar con cualquier cosa.

```
LLM (Claude, GPT, etc.)
  ↕ MCP Protocol
MCP Server (your tools, databases, APIs)
```

## Por qué importa

Sin MCP: cada integración es código custom, acoplado a un solo proveedor.
Con MCP: defines tus tools una vez, y cualquier cliente compatible con MCP puede usarlos.

## Conceptos principales

- **MCP Server:** Expone tools, resources y prompts a través de un protocolo estándar
- **MCP Client:** Cualquier aplicación que se conecta a MCP servers (Claude Desktop, Claude Code, IDEs)
- **Tools:** Funciones que el LLM puede llamar (igual que function calling, pero estandarizado)
- **Resources:** Datos que el LLM puede leer (ficheros, registros de base de datos, respuestas de APIs)

## Limitación clave: MCP es local

MCP requiere que el usuario tenga instalado un cliente compatible (Claude Desktop, Cursor, Claude Code, etc.) y configure los MCP servers manualmente. No es algo que un usuario final acceda desde una web.

```
Lo que MCP NO es (hoy):
  Usuario en claude.ai → pregunta por productos → Claude llama a tu MCP → muestra catálogo
  ❌ No existe. El usuario tendría que instalar y configurar el MCP server.

Lo que MCP SÍ es:
  Empleado con Claude Desktop → pregunta por un cliente → Claude llama al MCP del CRM → muestra datos
  ✅ Funciona. El empleado ya tiene Claude Desktop configurado con el MCP.
```

Esto significa que MCP no sirve para chatbots orientados al cliente final. Para eso, usa un agent con function calling directamente (ver [agents.md](./agents.md)).

## Cuándo usar MCP vs agent custom

| Situación | Recomendación |
|-----------|--------------|
| Chatbot para clientes finales en web | Agent con function calling. MCP no aporta. |
| Equipo de desarrollo que usa Cursor/Claude Code | MCP — ya tienen el cliente, solo añades servers |
| Equipo no-técnico que usa Claude Desktop | MCP — verifica que realmente lo usan |
| Equipo sin herramientas de IA | Construir algo (chatbot, dashboard). MCP no tiene sentido. |
| El cliente quiere poder cambiar de Claude a GPT | MCP — las tools son reutilizables entre proveedores |
| Un solo caso de uso concreto (ej: chatbot FAQ) | Agent directo, más simple |

## El valor real de MCP

**Sin app nueva, sin UI nueva, sin formación** — funciona dentro de lo que el equipo ya usa.

Ejemplo concreto: equipo de soporte que ya usa Claude Desktop.

```
Claude Desktop del empleado
  ├── MCP: CRM (buscar clientes, ver historial)
  ├── MCP: Base de datos de pedidos (consultar estado)
  ├── MCP: Sistema de tickets (crear, actualizar)
  └── MCP: Wiki interna (buscar documentación)
```

El empleado escribe: "dame el historial de pedidos del cliente Tanaka de los últimos 3 meses y crea un ticket de seguimiento" — Claude lo hace llamando a los MCP servers. Sin construir ninguna app.

## Audiencia realista (hoy)

En la práctica, los clientes MCP-compatibles los usan principalmente developers (Cursor, Claude Code, VS Code). Claude Desktop es la excepción para no-técnicos, pero no está extendido en equipos no-técnicos todavía.

| Audiencia del cliente | MCP tiene sentido? |
|---|---|
| Equipo de desarrollo | Sí — ya usan Cursor/Claude Code |
| Equipo no-técnico con Claude Desktop | Sí — pero confirma que realmente lo usan |
| Equipo no-técnico sin herramientas de IA | No — mejor construirles algo (chatbot, dashboard) |

## Construir un MCP Server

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

## Enfoque de consultoría

MCP no es para todo. No lo vendas como solución universal.

**Cuándo hacer pitch de MCP:**
- "Tu equipo ya usa herramientas de IA" → les doy superpoderes conectándolas a vuestros sistemas
- "Tenéis muchos sistemas internos desconectados" → un estándar para acceder a todos desde una sola interfaz
- "No queréis depender de un solo proveedor de IA" → las tools que construya funcionan con cualquier cliente MCP

**Cuándo NO hacer pitch de MCP:**
- El equipo no usa herramientas de IA → construirles un chatbot o dashboard es más práctico
- Solo necesitan un chatbot en su web → agent con function calling, directamente
- Un solo caso de uso simple → MCP añade complejidad innecesaria

## Fuentes

- [MCP Official Docs](https://modelcontextprotocol.io/)
- [MCP GitHub — TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [Anthropic — MCP Announcement](https://www.anthropic.com/news/model-context-protocol)
- [MCP — Example Servers](https://github.com/modelcontextprotocol/servers)
