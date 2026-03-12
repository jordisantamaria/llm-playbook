# Code Assistant (コードアシスタント)

## El Caso de Uso

Herramientas AI que ayudan a equipos de desarrollo a ser más productivos.

## Lo que ya existe (no construyas esto)

Para tareas estándar de desarrollo, ya hay herramientas maduras. No tiene sentido construir algo custom:

| Tarea | Herramientas existentes |
|-------|------------------------|
| Code review de PRs | GitHub Copilot, CodeRabbit, Claude Code (`/review-pr`) |
| Autocompletado | GitHub Copilot, Cursor, Cody |
| Generación de tests | Claude Code, Cursor, Copilot |
| Refactoring | Claude Code, Cursor |
| Documentación inline | Copilot, Cursor |

Estas herramientas se instalan y configuran en minutos. No necesitan desarrollo custom.

## Dónde SÍ hay valor de consultoría

### 1. Chatbot sobre el codebase (RAG sobre código)

Indexar el repositorio del cliente y permitir preguntas en lenguaje natural: "¿Dónde se gestiona la autenticación?", "¿Cómo funciona el pipeline de pagos?", "¿Qué hace este módulo?"

Esto sí tiene valor porque:
- Las herramientas genéricas no conocen el contexto de negocio del cliente
- Puedes incluir documentación interna, wikis y tickets junto al código
- Es especialmente útil para onboarding de desarrolladores nuevos

### 2. Documentación de legacy code

Muy valioso en Japón donde hay mucho legacy code (COBOL, Java antiguo). El LLM lee el código y genera documentación explicativa.

Esto no lo resuelve un Copilot porque:
- Necesitas contexto del negocio (qué hace cada módulo en el flujo de la empresa)
- A menudo el código está en repositorios viejos sin integración con herramientas modernas
- Puede requerir procesamiento batch de miles de ficheros

### 3. Integración con herramientas internas

Conectar el workflow de desarrollo del cliente con LLMs via MCP o agents:
- Consultar tickets de Jira/Backlog desde el IDE
- Buscar en documentación interna desde Claude Desktop
- Automatizar tareas repetitivas específicas del workflow del equipo

## Propuesta para empresas japonesas

El legacy code es un problema enorme en Japón. Muchas empresas tienen:
- Sistemas COBOL/Java que nadie entiende
- Documentación desactualizada o inexistente
- Desarrolladores senior que se jubilan (2025年問題)

**Propuesta:** "Indexo su codebase y documentación interna para que los desarrolladores nuevos puedan entender el sistema sin depender de los seniors."

**No vendas:** "Les construyo un code reviewer" — eso ya existe y es gratis/barato.

## Fuentes

- [Anthropic — Coding Use Cases](https://docs.anthropic.com/en/docs/about-claude/use-case-guides/coding-agent)
- [GitHub Copilot](https://github.com/features/copilot)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [CodeRabbit](https://coderabbit.ai/)
- [Cursor](https://cursor.com/)
