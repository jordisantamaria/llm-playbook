# Workflow Automation (業務自動化)

## The Use Case

AI agents that automate multi-step business processes: employee onboarding, order processing, approvals, reporting.

## Example: Purchase Order Processing

```
Supplier email arrives
        ↓
Agent:
  1. Extracts order data (structured output)
  2. Validates against product catalog (tool: search DB)
  3. Checks department budget (tool: check budget)
  4. If < ¥50,000 → approves automatically
  5. If > ¥50,000 → sends for human approval (tool: create approval request)
  6. Notifies the requester (tool: send notification)
```

## Implementation with Tool Use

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

## Pattern: Human-in-the-Loop

For actions with real impact (sending emails, approving expenses, modifying data), **always request human confirmation**:

```
Agent: "I've analyzed the order. The product exists in the catalog, the budget
         is sufficient (¥320,000 available). Should I approve the ¥45,000 order?"
         [Approve] [Reject] [Modify]
```

## Applications in Japan

- **経費精算 (expense reports)** — process receipts → extract data → approve/reject
- **入社手続き (onboarding)** — automate account creation, equipment assignment, notifications
- **発注処理 (purchase orders)** — complete validation and approval flow
- **レポート作成 (reporting)** — gather data from multiple sources and generate reports

## Sources

- [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Vercel AI SDK — Multi-Step Tool Calls](https://sdk.vercel.ai/docs/ai-sdk-core/tools-and-tool-calling#multi-step-calls)
