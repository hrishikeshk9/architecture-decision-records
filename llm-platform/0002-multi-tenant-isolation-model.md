# ADR 0002 — Multi-Tenant LLM Serving Isolation Model

**Status:** Accepted  
**Date:** 2024-09

---

## Context

Our LLM platform serves multiple internal tenants (business units, product teams) from a shared GPU fleet. Tenants have different:
- **Model versions:** Some teams pin to a specific checkpoint; others track latest
- **LoRA adapters:** Fine-tuned on team-specific data (some containing confidential information)
- **Rate limits:** Engineering teams have higher burst allowances than reporting tools
- **Compliance requirements:** One tenant handles PII-adjacent data and requires request logging isolation

The question is how strongly to isolate tenants: shared everything, soft quotas, or hard process/instance isolation.

---

## Options Considered

**Option 1: Shared serving instance, namespace isolation via API key**

Single vLLM instance serves all tenants. API key identifies tenant. Rate limiting and logging at the gateway layer. No process isolation.

*Strengths:* Maximum GPU utilization — one KV cache pool, continuous batching across all tenants. Simplest to operate. No cold-start latency for tenants. Lowest cost.

*Weaknesses:* A single tenant's runaway request load can saturate the KV cache and degrade all other tenants. No hard memory isolation between tenant-specific LoRA adapters. Compliance requirement for PII-adjacent tenants cannot be met without process isolation — audit logs for all tenants would be in the same stream, requiring downstream filtering (risky). One OOM crash affects everyone.

**Option 2: Per-tenant vLLM instance, dedicated GPU allocation**

Each tenant gets a dedicated vLLM process on dedicated GPU(s). Full isolation.

*Strengths:* Hard fault isolation. Simple compliance story — tenant logs are completely separate. KV cache OOM on one tenant does not affect others.

*Weaknesses:* GPU utilization collapses. Most tenants have bursty, low-average usage. A tenant with 10 req/min average needs dedicated GPUs that sit 80% idle. At 8 tenants, this multiplies GPU cost 4-6x compared to shared infrastructure.

**Option 3: Tiered isolation — shared pool for standard tenants, isolated instance for regulated tenant**

Default: shared vLLM instance with per-tenant rate limits enforced at the gateway. LoRA adapters for each tenant are registered but only loaded dynamically on first request (vLLM's `--max-lora-rank` controls memory reservation). One isolated vLLM instance for the PII-adjacent tenant.

Rate limiting uses a token-bucket algorithm at the gateway: each tenant has a `requests_per_minute` allowance and a `burst` ceiling. Burst does not borrow from other tenants' headroom.

*Strengths:* Good GPU utilization for standard tenants. Hard compliance isolation for the regulated tenant without paying the isolation cost for everyone. Gateway-enforced rate limiting provides soft resource protection.

*Weaknesses:* Noisy-neighbor problem is mitigated but not eliminated at the vLLM level — a burst from a high-limit tenant can still delay lower-priority tenants' requests in the queue. Requires gateway logic to route regulated traffic to the isolated instance.

---

## Decision

Use tiered isolation (Option 3).

The compliance requirement for the PII-adjacent tenant made Option 1 non-viable without significant log infrastructure investment. Option 2's cost profile was unacceptable — our GPU budget at the time of the decision could not support dedicated instances for 8 tenants.

Tiered isolation gives us hard compliance isolation where required and soft resource isolation (gateway rate limits) for the rest, at approximately 1.4x the cost of pure shared infrastructure (one extra isolated instance).

**Implementation details:**
- Gateway routes on `X-Tenant-ID` header
- Standard tenant pool: 1x vLLM instance on g5.12xlarge (4x A10G), max 8 concurrent LoRA adapters
- Regulated tenant: 1x dedicated vLLM instance on g5.2xlarge (1x A10G) — lower throughput needs
- Token-bucket rate limiter at gateway: configurable per tenant via `tenants.yaml`
- All request logs include tenant ID; regulated tenant logs shipped to a separate CloudWatch log group with restricted IAM access

---

## Consequences

**Positive:**
- Compliance isolation for regulated tenant without process isolation for all tenants
- GPU utilization ~70% on shared pool vs ~20% for fully isolated model
- Per-tenant rate limits prevent single tenant from degrading shared pool

**Negative:**
- Gateway routing logic is a critical path — gateway failure affects all tenants
- Noisy-neighbor is reduced but not eliminated; a burst from a high-limit tenant can queue behind them
- LoRA adapter eviction under memory pressure is non-deterministic; cold LoRA load adds 200-400ms to first request after eviction

**Mitigations:**
- Gateway is stateless and horizontally scaled behind ALB; single-instance failure does not cause outage
- Noisy-neighbor monitoring: alert if p99 latency for any tenant exceeds 2x the p50 of the shared pool
- LRU eviction for LoRA adapters; warm-up cron pre-loads the top-3 adapters by recent usage before business hours

---

## Revisit Triggers

- If regulated tenant usage grows to require more than 1 GPU, evaluate whether a shared GPU with CUDA MPS provides sufficient isolation vs dedicated hardware
- If all tenants develop compliance requirements, move to dedicated instances per tenant and renegotiate GPU budget
- If vLLM introduces built-in per-tenant KV cache quotas (tracked upstream), drop gateway-level rate limiting for KV cache controls
- If tenant count grows beyond 12, re-evaluate whether a single shared vLLM instance can support that many concurrent LoRA adapters
