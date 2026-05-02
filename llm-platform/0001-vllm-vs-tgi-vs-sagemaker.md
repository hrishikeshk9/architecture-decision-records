# ADR 0001 — vLLM vs TGI vs SageMaker for Self-Hosted Inference

**Status:** Accepted  
**Date:** 2024-09

---

## Context

We run a multi-tenant LLM serving platform for internal use across engineering teams. Requirements:
- Serve Llama 3.1 70B and 8B, with occasional Mistral 7B experiments
- Multi-tenant: different teams may need different model versions concurrently
- Throughput target: 200 requests/minute sustained, 500 burst
- Latency target: p50 <1.5s, p99 <4s for 500-token responses
- GPU fleet: 4x A10G (g5.12xlarge), with spot instance support for batch workloads
- Team has strong Python engineering capability but no CUDA expertise

The alternative to self-hosted is API-only (OpenAI/Anthropic), which we evaluated and rejected for cost reasons at our usage volume (~2M tokens/day at steady state, where self-hosted breaks even at ~3 months).

---

## Options Considered

**Option 1: vLLM**

High-throughput LLM serving with PagedAttention for KV cache management. Python-native. OpenAI-compatible API. Active development velocity, strong community.

*Strengths:* PagedAttention dramatically improves memory efficiency and throughput under concurrent load. Continuous batching is well-implemented. OpenAI-compatible API means zero client changes. LoRA adapter support (critical for team-specific fine-tunes). Multi-GPU tensor parallelism. Prometheus metrics built in.

*Weaknesses:* Memory management complexity — misconfiguring `--gpu-memory-utilization` causes OOM crashes that are hard to diagnose. Quantization support (GPTQ, AWQ) was less mature than TGI at the time of decision. Streaming reliability had known issues in 0.3.x (fixed by 0.5.x).

**Option 2: Text Generation Inference (TGI) by Hugging Face**

Production inference server from HuggingFace. Used in production at HF itself.

*Strengths:* Excellent quantization support (GPTQ, EETQ, bitsandbytes). FlashAttention-2 integration is more mature than vLLM at the time. Good flash-decoding performance on A10G. Strong Safetensors integration.

*Weaknesses:* API format is HF-specific, not OpenAI-compatible (adds migration burden for internal clients). Multi-LoRA serving (multiple adapters simultaneously) was not supported at the time of decision. Rust-based server adds debugging friction for a Python team. Metrics are less comprehensive than vLLM's Prometheus export.

**Option 3: SageMaker Real-Time Inference**

AWS-managed model hosting. Pay per endpoint-hour. Handles instance management, scaling, and health monitoring.

*Strengths:* Zero infrastructure management. Auto-scaling built in. Integrated with AWS IAM, VPC, CloudWatch. Reduces operational burden significantly.

*Weaknesses:* At our usage level (~2M tokens/day), SageMaker endpoint cost is ~$4,200/month vs ~$1,800/month for self-hosted on reserved g5.12xlarge. Cost difference grows with scale. Container startup latency (cold start) is 5-8 minutes for large models — unacceptable for our burst scenarios. Customization of serving logic (multi-LoRA routing, batching tuning) is constrained by SageMaker's container contract.

---

## Decision

Use vLLM (Option 1).

Key factors:
1. **Multi-LoRA requirement.** Teams need per-tenant fine-tuned adapters. vLLM's `--enable-lora` with multiple simultaneously loaded adapters was the only option that met this requirement without running separate serving instances per adapter (which would multiply GPU cost).
2. **OpenAI-compatible API.** Internal tooling was already built against the OpenAI SDK. Zero client migration cost.
3. **Cost.** At our scale, self-hosted is ~57% cheaper than SageMaker.
4. **Throughput benchmarks.** On our target workload (500-token outputs, 10 concurrent requests), vLLM with PagedAttention achieved 1.4x the throughput of TGI on the same hardware profile.

The TGI quantization advantage did not apply because we are serving full-precision BF16 models. If we move to quantized serving, this decision warrants revisiting.

---

## Consequences

**Positive:**
- Multi-LoRA serving enables per-team fine-tuned adapters without multiplying infrastructure
- OpenAI-compatible API eliminates client migration work
- Prometheus metrics feed into existing Grafana dashboards

**Negative:**
- Team owns vLLM operations including GPU memory configuration, upgrades, and incident response
- OOM debugging requires understanding PagedAttention internals — documented in our runbook
- vLLM API surface has changed significantly across minor versions; pin versions carefully

**Mitigations:**
- GPU memory utilization is set conservatively (0.80 vs default 0.90) to leave headroom
- Version pinned in Dockerfile; upgrades tested in staging with load test before production rollout
- Custom health check validates KV cache allocation at startup, fails fast before traffic is routed

---

## Revisit Triggers

- If quantized serving (GPTQ, AWQ) becomes a cost requirement, re-benchmark TGI vs vLLM on quantized workloads
- If the team grows CUDA expertise and performance-critical tuning justifies TGI's lower-level control
- If SageMaker introduces first-class multi-LoRA support and cold start latency improves to <60s
- If usage volume drops below the break-even threshold (~1M tokens/day), re-evaluate managed APIs
