# Chunking Strategies

## Why Chunking

Documents are too long to fit in a single embedding or context window. You split them into smaller pieces (chunks) that can be embedded and retrieved individually.

## Strategy Comparison

### Fixed Size (the simplest)

Split every N characters/tokens with overlap:

```ts
function chunkBySize(text: string, size = 1000, overlap = 200): string[] {
  const chunks: string[] = [];
  for (let i = 0; i < text.length; i += size - overlap) {
    chunks.push(text.slice(i, i + size));
  }
  return chunks;
}
```

- **Pros:** Simple, predictable chunk sizes
- **Cons:** Can cut mid-sentence, loses context
- **Use when:** Quick prototyping, uniform text

### By Paragraph / Section

Split at natural boundaries (line breaks, headers):

```ts
function chunkByParagraph(text: string): string[] {
  return text
    .split(/\n\n+/)
    .filter((chunk) => chunk.trim().length > 50);
}
```

- **Pros:** Preserves natural context
- **Cons:** Uneven chunk sizes
- **Use when:** Well-structured documents (markdown, articles)

### Recursive Character Splitting

Tries multiple separators in priority order:

```
Separators: ["\n\n", "\n", ". ", " "]
1. Try splitting by double newline (paragraphs)
2. If chunks are still too big, split by single newline
3. If still too big, split by sentence
4. Last resort: split by word
```

- **Pros:** Best balance between context preservation and size control
- **Cons:** More complex to implement
- **Use when:** Production RAG systems
- This is what LangChain's `RecursiveCharacterTextSplitter` does

### Semantic Chunking

Uses embeddings to find the natural boundaries of each topic:

- Embed sliding windows of text
- When the similarity between consecutive windows drops, that's a chunk boundary
- **Pros:** Higher quality chunks
- **Cons:** Expensive (you need to embed everything twice), slow
- **Use when:** High-value documents where precision matters

## Parameters

| Parameter | Typical Value | Effect |
|-----------|--------------|--------|
| **Chunk size** | 500-1500 chars | Smaller = more precise retrieval, larger = more context |
| **Overlap** | 10-20% of chunk size | Prevents losing context at boundaries |
| **Top-k** | 3-10 chunks | How many chunks to retrieve per query |

## Key Rules

1. **Overlap matters** — without it, you lose context at chunk boundaries
2. **Include metadata** — store the source file, page number, and section title with each chunk
3. **Test with real queries** — the best chunking strategy depends on your documents and queries
4. **Japanese text:** use character-based splitting, not word-based (Japanese has no spaces)

## Sources

- [Chunking Strategies for LLM Applications (Pinecone)](https://www.pinecone.io/learn/chunking-strategies/)
- [LangChain — Text Splitters](https://js.langchain.com/docs/modules/data_connection/document_transformers/)
- [Evaluating Chunking Strategies (Unstructured.io)](https://unstructured.io/blog/chunking-for-rag-best-practices)
