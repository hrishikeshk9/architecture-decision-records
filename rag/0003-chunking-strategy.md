# ADR 0003 — Document Chunking Strategy

**Status:** Accepted  
**Date:** 2024-11

---

## Context

Retrieval quality in RAG is as dependent on how documents are chunked as on the retrieval algorithm itself. A chunk that splits a key fact across two pieces means no single retrieved chunk contains the full answer. A chunk that is too large dilutes the relevant signal with irrelevant context, confusing the reranker and the LLM.

We chunk enterprise documents including: PDFs (reports, contracts), Word documents (specs, policies), and structured HTML (internal wikis, runbooks). These vary significantly in structure and vocabulary density.

---

## Options Considered

**Option 1: Fixed-size character splitting**

Split every document into chunks of N characters with M character overlap.

*Strengths:* Simple. No parsing dependencies. Uniform chunk sizes make indexing predictable.

*Weaknesses:* Splits on arbitrary character boundaries, often mid-sentence or mid-paragraph. Semantic coherence is accidental. Performance on Q&A benchmarks is consistently the weakest option. "N characters" ignores token count, which is what actually matters for LLM context windows.

**Option 2: Recursive character splitting with token-aware sizing**

Split on structural separators (paragraph breaks, sentence ends) recursively until chunks are within a token budget. With overlap to preserve context across boundaries.

*Strengths:* Respects natural text structure. Token-aware (uses tiktoken). Simple to implement and maintain. Good baseline performance.

*Weaknesses:* Paragraph boundaries in PDFs are often artifacts of PDF parsing rather than semantic boundaries. A "paragraph" in a financial report may be a table row or a section heading, not a logical unit of meaning. Overlap helps but doesn't solve the fundamental issue.

**Option 3: Semantic chunking (embedding-based boundary detection)**

Embed sentences individually. Detect semantic shifts (sudden drop in cosine similarity between adjacent sentence embeddings). Split at semantic shift points rather than at character boundaries.

*Strengths:* Chunks are semantically coherent by construction. Outperforms fixed-size chunking on Q&A benchmarks, especially for long documents with dense structure.

*Weaknesses:* Requires embedding every sentence at ingest time (~50ms per page on CPU). Inconsistent chunk sizes — semantic shifts vary, so some chunks are very short (a list item) and some very long (a dense technical section). Short chunks lack context; long chunks dilute retrieval.

**Option 4: Hybrid — recursive split with semantic boundary adjustment**

Two-pass approach: (1) recursive splitting for token-aware sizing, (2) semantic boundary adjustment to move split points to the nearest semantic shift within a ±3 sentence window. Clip minimum chunk size to avoid very short chunks.

*Strengths:* Combines token-aware sizing (predictable index behavior) with semantic coherence (boundary alignment). Chunk sizes are more uniform than pure semantic chunking.

*Weaknesses:* Adds ingest latency (~50ms/page for semantic pass). More complex to implement and tune (two parameters: chunk size and boundary window). Harder to debug — split points are not predictable without running the semantic pass.

---

## Decision

Use Option 4 (recursive split with semantic boundary adjustment) for enterprise PDF and document corpora. Use Option 2 (recursive character splitting) for structured markup content (HTML wikis, markdown docs) where semantic boundaries align reasonably with HTML/markdown structure.

The 50ms/page ingest overhead is acceptable — ingest is a background pipeline, not on the query path. Documents are re-ingested only when content changes.

**Parameters:**
- Chunk size: 512 tokens (embedding model context window is 8192; we leave room for query and other context)
- Chunk overlap: 64 tokens
- Min chunk size: 50 tokens (discard smaller chunks as noise)
- Semantic boundary window: ±3 sentences

**Document type routing:**
- `.pdf`, `.docx`, `.pptx` → semantic chunker
- `.html`, `.md`, `.txt` → recursive character splitter

---

## Consequences

**Positive:**
- Recall@5 improved +8pp over pure recursive splitting on our golden set
- Chunk size variance is reduced compared to pure semantic chunking (fewer outlier short/long chunks)
- Document type routing means the ingest pipeline automatically applies the right strategy

**Negative:**
- Ingest is slower for PDF/DOCX corpora (~50ms/page additional)
- Debugging retrieval failures requires understanding which chunk boundaries are in play — semantic chunks are not at predictable offsets
- Semantic boundary adjustment depends on `sentence-transformers` — adds a dependency and version pinning requirement

**Mitigations:**
- Chunk ID is stored with document ID and character offset; boundary inspection is possible via debug endpoint
- Ingest pipeline logs chunk size distribution per document; p5/p95 alert flags abnormal splits (likely PDF parsing artifacts)

---

## Revisit Triggers

- If document types expand to include highly structured data (tables, code, spreadsheets), evaluate purpose-built parsers (e.g., `unstructured.io`, `llmsherpa`) before applying generic chunking
- If ingest throughput becomes a bottleneck, profile whether the semantic boundary pass dominates and consider disabling it for bulk re-ingestion
- If a future embedding model natively handles longer contexts (>4096 tokens) without quality degradation, increase chunk size and reduce the need for splitting precision
