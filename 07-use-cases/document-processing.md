# Document Processing (書類処理)

## El Caso de Uso

Automatizar la extracción de datos de documentos: facturas, contratos, formularios, recibos.

## Dolor del Cliente

- Entrada manual de datos de facturas/recibos (手作業)
- Errores humanos en la transcripción
- Procesamiento lento de grandes volúmenes
- Coste de personal dedicado a data entry
- Facturas de múltiples distribuidores con formatos diferentes — imposible programar un parser por formato

## Por qué LLM y no programar cada formato

Si el cliente tiene facturas de 50+ distribuidores, cada una con un layout diferente, programar un parser por formato es inmantenible:

- Cada distribuidor nuevo = código nuevo
- Un distribuidor cambia su formato = el parser se rompe
- Facturas escaneadas o manuscritas = regex imposible

Un LLM con vision recibe la imagen de la factura y extrae los datos directamente — un solo código para todos los formatos. Distribuidor nuevo = funciona sin cambiar nada.

**Excepción:** si el cliente tiene 3-5 formatos fijos que nunca cambian y procesa miles al día, un parser programado es más barato y rápido.

## Cómo pasar el documento al LLM

Esto es lo más importante. Un modelo más caro no arregla un input malo.

### Texto extraído del PDF (malo para tablas)

```
PDF → librería extrae texto → "Invoice #123\n Total 54,000\n..." → LLM
```

La extracción de texto pierde la estructura visual. Las columnas de una tabla se mezclan y el LLM tiene que adivinar qué es cada número.

```
Lo que el humano ve:          Lo que el LLM recibe:
┌──────────────────────┐      "Product A 3 1000 3000
│ Item   Qty  Price    │       Product B 5 2000 10000
│ Prod A  3   ¥1,000   │       Tax 1300 Total 14300"
│ Prod B  5   ¥2,000   │
│ Tax: ¥1,300          │      → ¿1300 es cantidad, precio o tax?
│ Total: ¥14,300       │
└──────────────────────┘
```

### Imagen del PDF → vision model (recomendado)

```
PDF → convertir página a imagen → LLM con vision
```

El modelo ve la factura como la ve un humano — con la estructura visual, las tablas, las columnas alineadas.

| Tipo de PDF | Texto extraído | Vision | Recomendación |
|---|---|---|---|
| PDF digital bien estructurado | Funciona bien | Funciona bien | Texto (más barato) |
| PDF con tablas complejas | Pierde estructura | Ve las columnas | Vision |
| PDF escaneado | Necesitas OCR primero | Lo lee directo | Vision |
| Factura manuscrita | Imposible | Funciona razonablemente | Vision |

**Para facturas de múltiples distribuidores, usa siempre vision.** Es más robusto y no necesitas distinguir si el PDF es digital o escaneado.

## Implementación

```ts
import { generateObject } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { z } from "zod";
import { fromPath } from "pdf2pic";

// 1. Convertir PDF a imagen
const converter = fromPath(pdfPath, { density: 300, format: "png" });
const pageImage = await converter(1);

// 2. Extraer datos con vision
const invoiceSchema = z.object({
  vendorName: z.string(),
  invoiceNumber: z.string(),
  date: z.string(),
  items: z.array(z.object({
    description: z.string(),
    quantity: z.number(),
    unitPrice: z.number(),
    total: z.number(),
  })),
  subtotal: z.number(),
  tax: z.number(),
  total: z.number(),
  currency: z.enum(["JPY", "USD", "EUR"]),
});

const { object: invoice } = await generateObject({
  model: anthropic("claude-sonnet-4-5-20250514"),
  schema: invoiceSchema,
  messages: [{
    role: "user",
    content: [
      { type: "text", text: "Extract all invoice data from this image." },
      { type: "image", image: fs.readFileSync(pageImage.path) },
    ],
  }],
});
```

## Manejo de alucinaciones

El LLM no es 100% preciso. Con facturas (dinero) no puedes aceptar errores sin más. La solución no es buscar un modelo perfecto, sino **asumir que se va a equivocar y detectarlo**.

### 1. Validación matemática (automática, gratis)

```ts
function validateInvoice(invoice: ExtractedInvoice): string[] {
  const errors: string[] = [];

  // ¿La suma de items cuadra con el subtotal?
  const calculatedSubtotal = invoice.items.reduce((sum, item) => sum + item.total, 0);
  if (Math.abs(calculatedSubtotal - invoice.subtotal) > 1) {
    errors.push(`Subtotal: items sum ${calculatedSubtotal}, says ${invoice.subtotal}`);
  }

  // ¿El tax tiene sentido? (Japón: 10% estándar, 8% alimentos)
  const taxRate = invoice.tax / invoice.subtotal;
  if (taxRate < 0.07 || taxRate > 0.11) {
    errors.push(`Tax rate ${(taxRate * 100).toFixed(1)}% — doesn't match Japanese rates`);
  }

  // ¿subtotal + tax = total?
  if (Math.abs(invoice.subtotal + invoice.tax - invoice.total) > 1) {
    errors.push(`Total doesn't add up`);
  }

  return errors;
}
```

### 2. Cascading: reintentar con modelo mejor si falla validación

```ts
async function extractWithCascading(documentImage: Buffer) {
  // Intento 1: modelo barato
  const first = await extractInvoice(documentImage, "haiku");
  const errors = validateInvoice(first);

  if (errors.length === 0) return first; // OK → guardar

  // Intento 2: modelo mejor, con contexto de qué falló
  const retry = await extractInvoice(documentImage, "sonnet", {
    hint: `Previous extraction had errors: ${errors.join(", ")}. Check carefully.`,
  });
  const retryErrors = validateInvoice(retry);

  if (retryErrors.length === 0) return retry; // OK → guardar

  // Dos modelos fallaron → revisión humana
  return { status: "needs_review", data: retry, errors: retryErrors };
}
```

### 3. Human-in-the-loop (lo que realmente funciona en producción)

El sistema no reemplaza al humano — le ahorra trabajo:

```
Factura entra
  → Haiku extrae (barato)
  → Validación automática
  → ¿Pasa?
      → Sí, importe < ¥100,000 → guardado automático
      → Sí, importe > ¥100,000 → revisión humana (mucho dinero)
      → No → Sonnet reintenta con contexto del error
          → ¿Pasa? → guardado automático
          → No → revisión humana
```

### 4. UI de revisión

Lo más práctico es mostrar la factura original al lado de los datos extraídos:

```
┌─────────────────────┐  ┌──────────────────────┐
│  [Factura original]  │  │  Datos extraídos:    │
│                      │  │  Total: ¥54,000      │
│  imagen/PDF          │  │  Tax: ¥5,400         │
│                      │  │  Items: 3            │
│                      │  │                      │
│                      │  │  ⚠ Tax rate: 11.2%   │
│                      │  │                      │
│                      │  │  [Aprobar] [Corregir]│
└─────────────────────┘  └──────────────────────┘
```

El empleado ve el warning, corrige el campo y sigue. 10 segundos en vez de 2 minutos de extracción manual.

## Ventajas sobre OCR Tradicional

| | OCR Tradicional | LLM Vision |
|--|-----------------|-----------|
| Plantillas | Necesita una por formato | Entiende cualquier formato |
| Japonés + inglés mezclado | Difícil | Nativo |
| Tablas complejas | Falla a menudo | Lo entiende bien |
| Contexto | No entiende qué es cada campo | Entiende semántica |
| Setup | Configuración pesada | Un prompt |

## Pitch para el cliente

No vendas "el LLM extrae facturas automáticamente". Vende:

**"Tu equipo pasa de procesar 100 facturas manualmente a solo revisar las 10-15 que el sistema marca como dudosas. El 85% se procesa automático."**

Honesto, realista, y aun así un ahorro enorme de tiempo y coste de personal.

## Aplicaciones en Japón

- **Facturas (請求書)** — extracción de datos para contabilidad
- **Recibos (領収書)** — automatizar notas de gastos (経費精算)
- **Contratos (契約書)** — extraer fechas, partes, montos, cláusulas clave
- **Formularios gubernamentales** — muchos son PDF/papel todavía

## Fuentes

- [Anthropic — Vision Guide](https://docs.anthropic.com/en/docs/build-with-claude/vision)
- [OpenAI — Vision](https://platform.openai.com/docs/guides/vision)
