# Workflow Automation (業務自動化)

## El Caso de Uso

Automatizar procesos de negocio multi-paso: onboarding de empleados, procesamiento de órdenes, aprobaciones, reporting, notificaciones.

## n8n vs código custom

Antes de construir algo custom, evalúa si **n8n** lo resuelve. n8n es open-source (self-hosted o cloud), tiene 400+ integraciones verificadas (Gmail, Slack, Salesforce, etc.), nodos de AI/LLM, y human-in-the-loop integrado.

Existen alternativas (Make, Zapier, Relevance AI, Dify), pero n8n cubre prácticamente todos los casos: es self-hosteable, tiene nodos de AI, y el human-in-the-loop es nativo (el workflow se pausa, envía un link al revisor, y continúa cuando aprueba/rechaza).

### Ventaja clave: integraciones pre-hechas

Si necesitas conectar con Gmail, Google Calendar, Slack, Salesforce, etc., n8n ya tiene los conectores con OAuth verificado. Hacerlo custom implica:

- Pasar la verificación de OAuth de Google (proceso lento, requiere review)
- Construir y mantener cada conector
- Gestionar tokens, refresh, permisos

Con n8n, configuras tu cuenta y funciona.

### Cuándo usar cada approach

| Situación | Recomendación |
|-----------|--------------|
| Workflow con muchas integraciones (email, CRM, calendario) | n8n — no reinventes conectores |
| Prototipo rápido para validar idea con cliente | n8n — más rápido que código |
| El cliente no tiene equipo técnico para mantenerlo | n8n — visual, mantenible sin devs |
| Lógica lineal y predecible (if/else con reglas fijas) | n8n — no necesitas código |
| Agent con lógica LLM compleja (RAG, conversación, razonamiento) | Custom con API directa |
| Producto con UX propia y streaming | Custom para el LLM, n8n para integraciones |
| Alto volumen, baja latencia | Custom |

### Patrón híbrido: custom + n8n como backend de integraciones

Para productos con UX propia, no es todo-o-nada. Puedes separar las responsabilidades:

```
Tu app (UX custom)
  ├── LLM/Agent → API directa (Claude, OpenAI)
  │   Control total: streaming, RAG, historial, lógica compleja
  │
  └── Integraciones → n8n via webhooks
      Gmail, Slack, CRM, calendario — no reinventas la rueda
```

El LLM decide "necesito enviar un email al cliente con el resumen" → tu app llama a un webhook de n8n → n8n envía por Gmail. Lo mejor de cada mundo.

**Cuándo tiene sentido el híbrido:**
- La complejidad está en el LLM (agent, RAG) pero necesitas conectar con servicios externos
- No quieres mantener 10 conectores con OAuth
- El cliente quiere poder modificar el workflow de integraciones sin tocar código

**Cuándo NO tiene sentido:**
- La integración es simple (un solo servicio) — no añadas n8n por un webhook
- Necesitas latencia mínima — n8n añade un hop extra
- Streaming de respuestas LLM a través de n8n es complicado

## Ejemplo: Procesamiento de órdenes de compra

```
Email de proveedor llega
        ↓
  1. Extrae datos de la orden (LLM structured output)
  2. Valida contra catálogo de productos (search DB)
  3. Verifica presupuesto del departamento (check budget)
  4. Si < ¥50,000 → aprueba automáticamente
  5. Si > ¥50,000 → pausa para aprobación humana
  6. Notifica al solicitante
```

**Con n8n:** si la lógica es lineal (if/else con reglas fijas), n8n lo hace sin código. Nodo LLM extrae datos → nodos de lógica validan → nodo de aprobación humana pausa el workflow → nodo de email notifica.

**Con agent custom:** si la lógica requiere razonamiento (el LLM tiene que decidir qué hacer según el contexto, manejar excepciones, pedir clarificación), un agent con tool use da más flexibilidad.

## Implementación custom con tool use

```ts
const result = await streamText({
  model: anthropic("claude-sonnet-4-5-20250514"),
  system: `Eres un agente que procesa órdenes de compra.
Sigue este flujo:
1. Extrae datos de la orden
2. Valida el producto en el catálogo
3. Verifica el presupuesto
4. Aprueba o escala según el monto`,
  tools: {
    searchCatalog: tool({
      description: "Buscar producto en el catálogo",
      parameters: z.object({ productName: z.string() }),
      execute: async ({ productName }) => db.searchProducts(productName),
    }),
    checkBudget: tool({
      description: "Verificar presupuesto disponible del departamento",
      parameters: z.object({ departmentId: z.string() }),
      execute: async ({ departmentId }) => db.getBudget(departmentId),
    }),
    createApproval: tool({
      description: "Crear solicitud de aprobación para un manager",
      parameters: z.object({
        orderId: z.string(),
        managerId: z.string(),
        amount: z.number(),
      }),
      execute: async (params) => approvalService.create(params),
    }),
  },
  maxSteps: 8,
  messages,
});
```

## Human-in-the-Loop

Para acciones con impacto real (enviar emails, aprobar gastos, modificar datos), **siempre pedir confirmación humana**. Tanto n8n (nodo de aprobación) como custom (UI propia) soportan esto:

```
Agente: "He analizado la orden. El producto existe en el catálogo, el presupuesto
         es suficiente (¥320,000 disponibles). ¿Apruebo la orden de ¥45,000?"
         [Aprobar] [Rechazar] [Modificar]
```

## Aplicaciones en Japón

- **経費精算 (notas de gastos)** — procesar recibos → extraer datos → aprobar/rechazar
- **入社手続き (onboarding)** — automatizar la creación de cuentas, asignación de equipo, notificaciones
- **発注処理 (órdenes de compra)** — flujo completo de validación y aprobación
- **レポート作成 (reporting)** — recopilar datos de múltiples fuentes y generar informes

## Fuentes

- [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [n8n — AI Agents](https://n8n.io/ai)
- [n8n — Human-in-the-Loop](https://n8n.io/features/human-in-the-loop/)
