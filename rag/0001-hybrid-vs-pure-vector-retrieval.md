# ADR 0001 — Hybrid BM25+Vector vs Pure-Vector Retrieval

**Status:** Accepted  
**Date:** 2024-11

---

## Context

See [rag-reference-architecture ADR 0001](https://github.com/hrishikeshk9/rag-reference-architecture/blob/main/adr/0001-hybrid-retrieval.md) for the full decision record specific to the RAG reference system.

This ADR captures the broader principle, applicable across RAG systems for enterprise documents.

---

## Decision Summary

For enterprise document Q&A, hybrid BM25 + vector retrieval with RRF fusion outperforms pure-vector retrieval. The performance gap is most pronounced on:
- Technical specification queries (exact terminology matters)
- Policy/compliance lookups (legal vocabulary)
- Named entity queries (product names, internal project codenames)

The trade-off: hybrid adds operational complexity (two indexes to maintain) and retrieval latency (+80ms for the BM25 path). This is acceptable when hallucination risk is high — an incorrect retrieval leads directly to a wrong answer.

For conversational / general knowledge Q&A where exact terminology is less critical, pure-vector may suffice and is operationally simpler.

## Empirical Data

On a 200-example golden set of enterprise document Q&A:

| Corpus type | Dense-only Recall@5 | Hybrid Recall@5 | Delta |
|---|---|---|---|
| Technical specs | 0.54 | 0.78 | +24pp |
| Policy/compliance | 0.63 | 0.82 | +19pp |
| General business docs | 0.70 | 0.76 | +6pp |

The gain is domain-dependent. General business documents benefit less from hybrid retrieval.

## When to Use Dense-Only

- Conversational assistants where exact terminology rarely matters
- Corpora with consistent, non-specialist vocabulary
- Latency-critical paths where the extra BM25 hop is not acceptable
- Small corpora (<10k chunks) where retrieval quality is uniformly high
