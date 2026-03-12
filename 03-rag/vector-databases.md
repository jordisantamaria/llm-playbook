# Vector Databases

## Qué hacen

Almacenan embeddings y permiten buscar los vectores "más similares" de forma eficiente.

```
Query: "What is the refund policy?"
  → Create embedding of query
  → Search vector DB for closest matches
  → Return top-k most similar document chunks
```

## Comparación de opciones

### pgvector (PostgreSQL Extension)

**Ideal para: clientes que ya usan PostgreSQL**

```sql
-- Enable extension
CREATE EXTENSION vector;

-- Create table with vector column
CREATE TABLE documents (
  id SERIAL PRIMARY KEY,
  content TEXT,
  embedding VECTOR(1536)
);

-- Search (cosine similarity)
SELECT content, 1 - (embedding <=> $1) AS similarity
FROM documents
ORDER BY embedding <=> $1
LIMIT 5;
```

Pros:
- Sin servicio extra — corre en el Postgres existente
- SQL estándar, fácil de integrar con el stack del cliente
- Transacciones, joins y filtrado con SQL normal
- Soportado por Neon, Supabase, RDS, Cloud SQL, etc.

Contras:
- No es tan rápido como las vector DBs dedicadas a escala masiva (>1M vectores)
- Para la mayoría de apps (<500K vectores), el rendimiento es suficiente

### Pinecone

**Ideal para: búsqueda vectorial a gran escala como servicio gestionado**

```ts
import { Pinecone } from "@pinecone-database/pinecone";

const pc = new Pinecone({ apiKey: process.env.PINECONE_API_KEY });
const index = pc.index("documents");

// Upsert
await index.upsert([{
  id: "doc-1",
  values: embedding,
  metadata: { source: "policy.pdf", page: 3 },
}]);

// Query
const results = await index.query({
  vector: queryEmbedding,
  topK: 5,
  includeMetadata: true,
});
```

Pros:
- Servicio gestionado, escala automáticamente
- Rápido a muy gran escala
- Buen filtrado por metadata
- Serverless tier disponible

Contras:
- Un servicio más que gestionar y pagar
- Los datos viven fuera de la DB principal
- Vendor lock-in

### ChromaDB

**Ideal para: prototipado rápido y apps de tamaño pequeño-medio**

```python
import chromadb

# Local — sin setup, sin servidor
client = chromadb.Client()
collection = client.create_collection("docs")

collection.add(
    documents=["Refund policy: 30 days..."],
    ids=["doc-1"]
)

results = collection.query(
    query_texts=["refund policy"],
    n_results=5
)
```

Modos de ejecución:
- **In-memory**: para tests y prototipado rápido
- **Persistente local**: `chromadb.PersistentClient(path="./data")` — persiste en disco
- **Servidor**: `chroma run --path ./data` — modo cliente/servidor para producción
- **Cloud**: Chroma Cloud (servicio gestionado)

Pros:
- Setup instantáneo — `pip install chromadb` y a funcionar
- Genera embeddings automáticamente (usa modelos internos o puedes traer los tuyos)
- Bueno para validar ideas antes de invertir en infraestructura
- Puede usarse en producción en modo servidor para cargas moderadas

Contras:
- Menos maduro que Pinecone o pgvector para escala grande
- Ecosistema más pequeño
- No tiene las garantías transaccionales de PostgreSQL

### Qdrant

**Ideal para: producción con alto rendimiento y filtrado avanzado**

```ts
import { QdrantClient } from "@qdrant/js-client-rest";

const client = new QdrantClient({ url: "http://localhost:6333" });

await client.upsert("documents", {
  points: [{
    id: 1,
    vector: embedding,
    payload: { content: "Refund policy...", source: "policy.pdf" },
  }],
});

const results = await client.search("documents", {
  vector: queryEmbedding,
  limit: 5,
  filter: {
    must: [{ key: "source", match: { value: "policy.pdf" } }],
  },
});
```

Pros:
- Escrito en Rust — muy rápido
- Filtrado avanzado con condiciones complejas
- Self-hosted (Docker) o Qdrant Cloud
- API REST + gRPC + SDKs en múltiples lenguajes

Contras:
- Un servicio más que operar si es self-hosted
- Menor comunidad que Pinecone

### Weaviate

**Ideal para: búsqueda híbrida (vectorial + keyword) nativa**

Pros:
- Búsqueda híbrida integrada (no necesitas configurarla aparte)
- Módulos de vectorización automática (puede embeber por ti)
- GraphQL API
- Self-hosted o Weaviate Cloud

Contras:
- Más complejo de configurar que las alternativas
- Consumo de memoria alto
- GraphQL puede ser overkill para casos simples

## Framework de decisión

```
¿El cliente ya usa PostgreSQL?
  → Sí → pgvector (cero infraestructura extra)
  → No ↓

¿Necesita escalar a millones de vectores?
  → Sí → Pinecone (gestionado) o Qdrant (self-hosted)
  → No ↓

¿Necesita búsqueda híbrida (vectorial + keyword)?
  → Sí → Weaviate
  → No ↓

¿Está en fase de prototipo/validación?
  → Sí → ChromaDB (setup instantáneo)
  → No → Qdrant o Pinecone según preferencia de operación
```

### Factores a evaluar con el cliente

| Factor | Preguntas |
|--------|-----------|
| **Infraestructura existente** | ¿Ya usan PostgreSQL? ¿Tienen equipo de DevOps? ¿Prefieren servicios gestionados? |
| **Escala** | ¿Cuántos documentos? ¿Cuántas queries/segundo? ¿Crecimiento esperado? |
| **Presupuesto** | ¿Hay presupuesto para servicios gestionados o prefieren open-source? |
| **Latencia** | ¿Cuánto tiempo de respuesta es aceptable? ¿Es una app en tiempo real? |
| **Región** | ¿Dónde están los usuarios? ¿Hay requisitos de residencia de datos? (importante en Japón) |

## Fuentes

- [pgvector GitHub](https://github.com/pgvector/pgvector)
- [Pinecone Docs](https://docs.pinecone.io/)
- [ChromaDB Docs](https://docs.trychroma.com/)
- [Qdrant Docs](https://qdrant.tech/documentation/)
- [Weaviate Docs](https://weaviate.io/developers/weaviate)
