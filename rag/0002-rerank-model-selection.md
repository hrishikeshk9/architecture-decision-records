# ADR 0002 — Rerank Model Selection

**Status:** Accepted  
**Date:** 2024-11

---

## Context

After hybrid BM25 + vector retrieval produces a merged ranked list, a reranker re-scores the top-N candidates against the query before passing them to the LLM. Reranking improves precision by scoring the full (query, passage) pair rather than relying on embedding-space proximity.

The reranker sits on the critical path. Its quality directly determines what the LLM sees. Its latency directly adds to end-to-end response time.

---

## Options Considered

**Option 1: Cohere Rerank API (v3)**

Managed reranking service. Call with (query, passages[]) → ranked list with relevance scores.

*Strengths:* Strong benchmark performance (BEIR, MTEB reranking tracks). No infrastructure to run. Fast iteration — API updates improve quality without any deployment work on our side.

*Weaknesses:* $0.20/1k queries at scale. Data leaves our infrastructure for each call (non-starter for the regulated tenant). Latency is API-call dependent: p50 ~150ms, p99 ~400ms, with occasional spikes during provider load.

**Option 2: Self-hosted cross-encoder (e.g., `cross-encoder/ms-marco-MiniLM-L-6-v2`)**

Run a cross-encoder model locally on CPU or GPU.

*Strengths:* Data stays in-house. Predictable latency. No per-call cost. Can fine-tune on domain-specific data.

*Weaknesses:* Quality is below Cohere v3 on most benchmarks. CPU inference for a cross-encoder with 20 passages is ~200ms; GPU is ~50ms but requires allocating GPU memory. MiniLM models are weaker on long passages (>256 tokens) — our enterprise documents frequently have long passages.

**Option 3: BGE-Reranker-v2 (self-hosted)**

`BAAI/bge-reranker-v2-m3` — stronger self-hosted alternative to MiniLM cross-encoders.

*Strengths:* Competitive with Cohere v2 on BEIR benchmarks. Multilingual. Apache-2.0 license. GPU inference ~70ms for 20 passages on A10G.

*Weaknesses:* Requires GPU allocation — shares the g5 node group with vLLM and must be sized carefully. Quality still slightly below Cohere v3 on our internal benchmarks (NDCG@10: 0.71 vs 0.76).

---

## Decision

Use Cohere Rerank API for standard tenants; self-hosted BGE-Reranker-v2 for the regulated tenant where data must stay in-house.

This is the same tiered isolation model as [ADR 0002 in llm-platform](../llm-platform/0002-multi-tenant-isolation-model.md) applied to the reranker.

Quality difference (Cohere v3 vs BGE-v2 on our golden set): NDCG@10 0.76 vs 0.71. The 5-point gap is accepted for the regulated tenant because the alternative (no reranking) produces a much larger quality drop (0.71 vs 0.58).

**Cost calculation for standard tenants at 100k queries/month:**
- Cohere Rerank v3: $20/month at $0.20/1k queries
- BGE-v2 on g4dn.xlarge dedicated: ~$105/month
- BGE-v2 on shared g5 node: ~$25/month (amortized, shared with other inference workloads)

At current volume, Cohere API is cheaper than dedicated GPU. The crossover is ~500k queries/month.

---

## Consequences

**Positive:**
- Best-in-class reranking quality for standard tenants with minimal infrastructure overhead
- Regulated tenant gets in-house reranking that meets data residency requirements
- Can migrate all tenants to self-hosted reranker at any time without client-side changes

**Negative:**
- Cohere API latency has variance; our p99 SLA has a dependency on a third-party service
- Two different reranker implementations to maintain and monitor

**Mitigations:**
- Circuit breaker on Cohere API: if p99 exceeds 600ms for 60 seconds, fall back to BGE-v2 for standard tenants temporarily
- Quality parity monitored via weekly eval run on both paths

---

## Revisit Triggers

- At >500k queries/month, BGE-v2 on shared GPU is cheaper than Cohere API; migrate standard tenants
- If Cohere Rerank v4 significantly widens the quality gap over BGE-v2, defer the migration
- If a stronger open-source reranker emerges that closes the quality gap (watch `BAAI/bge-reranker-v2-gemma` benchmarks)
