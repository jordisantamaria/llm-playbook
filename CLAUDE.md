# LLM Playbook

## Contexto
Repositorio de conocimiento sobre desarrollo con LLMs. Cubre fundamentos, APIs, RAG, tool use, producción, selección de modelos y casos de uso para consultoría IT.

## Stack y preferencias
- Documentación en **español**
- Formato: Markdown con tablas, diagramas ASCII, y secciones "Tips para el examen/proyecto"
- Orientado a **consultoría**: cada tema debe explicar cuándo y por qué usarlo en un proyecto real
- Código de ejemplo en Python

## Estructura
```
01-fundamentals/    → Conceptos base de LLMs
02-apis/            → Integración con APIs (OpenAI, Anthropic, etc.)
03-rag/             → Retrieval Augmented Generation
04-tool-use/        → Function calling, MCP, agentes
05-production/      → Deployment, seguridad, costes
06-model-selection/ → Elegir el modelo correcto, build vs buy
07-use-cases/       → Casos de uso reales
08-consulting/      → Framework para proyectos de consultoría LLM
projects/           → Proyectos de ejemplo
```

## Convenciones
- Cada sección tiene un README.md como documento principal
- Los archivos .md adicionales profundizan en subtemas
- Siempre incluir: qué es, cuándo usarlo, trade-offs, ejemplo práctico
- No crear archivos vacíos ni placeholders

## Relación con otros repos
- `ai-engineering-lab`: ML/DL puro (cuando LLMs no son la solución)
- `aws-solutions-architect-lab`: infraestructura cloud para deployment
