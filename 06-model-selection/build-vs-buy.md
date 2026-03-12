# Build vs Buy

## API directa vs Plataformas cloud

La API directa (Claude API, OpenAI API) es más barata, tiene los modelos más recientes antes, y da más control. Para la mayoría de proyectos es la mejor opción.

Las plataformas cloud (Bedrock, Azure OpenAI, Vertex AI) existen por **compliance y política corporativa**, no por ventaja técnica. Empresas grandes las usan porque no les permiten usar otra cosa.

## Cuándo usar cada opción

| Cliente | Recomendación | Por qué |
|---------|--------------|---------|
| Startup, equipo pequeño | API directa | Más barata, sin burocracia, últimos modelos al instante |
| Enterprise con AWS + requisitos de compliance | AWS Bedrock | No porque sea mejor, sino porque la empresa exige que todo esté en su VPC |
| Enterprise japonés con contrato Microsoft | Azure OpenAI | Lo pide el departamento de seguridad/compras |
| Enterprise con Google Cloud | Vertex AI | Misma razón |

## Por qué un enterprise no puede usar la API directa

No es decisión técnica, es política corporativa. Requisitos típicos en empresas japonesas grandes:

- **"Los datos no pueden salir de nuestra VPC"** → no puedes llamar a api.openai.com, pero sí a Bedrock dentro de su AWS
- **"Solo servicios aprobados por seguridad"** → Bedrock/Azure están aprobados, la API directa de Anthropic no
- **"Facturación centralizada por nuestro contrato cloud"** → todo tiene que ir por AWS/Azure, no pueden pagar a Anthropic aparte
- **"Los datos tienen que quedarse en Japón"** → Bedrock tiene región Tokyo (ap-northeast-1), la API directa puede que no lo garantice
- **"Necesitamos SLA contractual"** → su contrato con Azure incluye SLAs, soporte y penalizaciones. La API directa no

## Las opciones

### API directa (Claude API, OpenAI API)

**Pros:**
- Control total sobre prompts, modelos, pipeline
- Coste más bajo (sin margen de intermediario)
- Features del proveedor disponibles de inmediato (prompt caching de Claude, extended thinking)
- Últimos modelos disponibles desde el día 1

**Contras:**
- Tú gestionas rate limiting, reintentos, failover
- No cumple los requisitos de compliance de enterprises grandes

### AWS Bedrock

Múltiples modelos (Claude, Llama, Mistral) a través de AWS.

**Pros:**
- Los datos se quedan en AWS (VPC, private endpoints)
- Claude disponible en región Tokyo
- Integración con IAM, CloudWatch, VPC
- Una sola factura de AWS

**Contras:**
- Modelos nuevos llegan con delay (semanas o meses)
- Pricing más alto que la API directa
- No todas las features del proveedor están disponibles (ej: prompt caching puede no estar)

### Azure OpenAI

Modelos de OpenAI alojados en infraestructura de Azure.

**Pros:**
- Compliance empresarial (residencia de datos, SLAs)
- Clientes enterprise japoneses a menudo ya tienen contrato Azure
- Misma API que OpenAI, fácil de migrar
- Private endpoints, VNet

**Contras:**
- Modelos nuevos llegan con delay
- Complejidad de suscripción de Azure
- Coste más alto que la API directa

### Google Vertex AI

Gemini y otros modelos a través de Google Cloud.

**Pros:**
- Modelos Gemini, integración con Google Search
- Grounding con Google Search

**Contras:**
- Selección de modelos más pequeña que Bedrock
- Menos adopción enterprise en Japón comparado con Azure/AWS

## Enfoque de consultoría

En Japón, la decisión casi siempre la determina la infraestructura existente del cliente:

- **SIer / Enterprise tradicional:** Azure (relación con Microsoft)
- **Empresas web:** AWS
- **Startups:** API directa

El cliente valora que le digas "basándonos en tu infraestructura y requisitos de compliance, te recomiendo X" en vez de solo saber usar la API directa. Conocer las tres opciones y sus tradeoffs es lo que diferencia a un consultor de un developer.

## Fuentes

- [Azure OpenAI Service](https://azure.microsoft.com/en-us/products/ai-services/openai-service)
- [AWS Bedrock](https://aws.amazon.com/bedrock/)
- [Google Vertex AI](https://cloud.google.com/vertex-ai)
- [Anthropic — Claude on AWS](https://www.anthropic.com/claude/aws-bedrock)
