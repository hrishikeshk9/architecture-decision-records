# ADR 0004 — LLM Gateway vs Direct Provider Calls

**Status:** Accepted  
**Date:** 2024-10

---

## Context

As LLM usage spreads across teams in the organization, each team is independently calling LLM APIs — directly hitting OpenAI, Anthropic, or our internal vLLM endpoint. This pattern creates:
- Cost opacity: no central view of spend per team or feature
- No fallback: if OpenAI is down, all teams are down
- Duplicate retry/backoff logic across every service
- No rate limit management: teams hit provider rate limits and implement their own queuing independently
- No audit trail: PII entering prompts is invisible to the platform team

The question is whether to introduce a gateway that all LLM calls route through, or to provide a shared SDK with these concerns handled client-side.

---

## Options Considered

**Option 1: No gateway — shared SDK**

Distribute a Python/TypeScript library that wraps provider clients, implements retry, cost tagging, and logging. Teams integrate the SDK and call providers directly.

*Strengths:* No central service to operate. SDK is distributed in-process, so no added latency hop. Teams can customize behavior per-call.

*Weaknesses:* SDK adoption is voluntary and enforcement is social, not technical. Each team's deployed binary has its own SDK version — coordinating a change (e.g., adding a new required cost tag) requires rolling out an SDK update across all services. A "required" SDK tag is still bypassable. No runtime control: if a team's usage spikes, you cannot throttle them without an SDK update + deployment. Cost visibility still requires teams to properly tag their SDK calls, which they won't.

**Option 2: Central gateway (proxy)**

All LLM calls route through a central gateway service. The gateway handles: authentication (team API keys), routing (to OpenAI/Anthropic/vLLM based on policy), retry, fallback chains, rate limiting, cost tracking, and audit logging.

*Strengths:* Cost visibility is automatic — every call passes through. Rate limiting is enforced at the gateway, not by SDK convention. Fallback chains (OpenAI → Anthropic → vLLM) are configured once in the gateway, not per-service. Adding a new capability (e.g., prompt caching, request deduplication) is deployed once and benefits all teams. Audit logging of all prompts and responses is possible for compliance.

*Weaknesses:* Gateway is a critical path single point of failure — it must be highly available. Adds ~20-30ms of latency per call (network hop + routing logic). Gateway team owns one more service. Configuration complexity: routing rules, fallback chains, and per-team rate limits must be managed.

**Option 3: Sidecar model (per-service gateway)**

Each service runs a local sidecar container that acts as a local gateway. Sidecars register with a central control plane for configuration, but requests route sidecar → provider (no centralized request path).

*Strengths:* No single gateway failure point. Low latency (local network). Centralized configuration and observability via control plane.

*Weaknesses:* Operationally complex — a sidecar must be deployed and upgraded alongside every service that calls LLMs. Configuration changes propagate through the control plane with eventual consistency. For our team size (10 engineers), this is significant operational overhead for a non-differentiating concern.

---

## Decision

Use a central gateway (Option 2).

At our scale (10-20 services, 8 teams, 2-3 LLM providers), the gateway operational overhead is manageable and the benefits outweigh the single-hop latency cost. For LLM calls where generation latency is already 300ms-2s, 25ms of gateway overhead is <5% of total latency.

**Gateway responsibilities:**
- Team authentication via API key (header `X-Team-ID`)
- Cost tracking: every call tagged with team, feature, model, and token counts → written to CloudWatch
- Rate limiting: per-team token-bucket, configured in `teams.yaml`
- Retry with exponential backoff and jitter on 429/500
- Fallback chain: configurable per team (default: `openai → anthropic → internal-vllm`)
- Request/response logging to S3 (with PII scan before storage)
- Prompt caching: SHA-256 hash of system+user prompt; cache hit returns stored response for identical prompts

**Not in scope for gateway (v1):**
- A/B routing to different models (handled by feature flags in application code)
- Prompt transformation or injection (done at application layer)

---

## Consequences

**Positive:**
- Zero-code cost attribution — every call is tagged automatically
- Provider fallback is operational from day one for all teams
- Rate limit changes take effect immediately without service redeployments
- Compliance team has a single audit log stream for all LLM calls

**Negative:**
- Gateway is a critical path dependency — its availability directly determines LLM availability for all teams
- 25ms per-call overhead
- Gateway team (initially 1-2 engineers) owns upgrades, incidents, and capacity planning for a service other teams depend on

**Mitigations:**
- Gateway runs on 3 replicas behind ALB; losing one instance does not cause outage
- Circuit breaker: if gateway latency exceeds 500ms for 30 seconds, teams' services can optionally bypass to direct provider calls (emergency path, requires explicit opt-in)
- SLA for gateway: 99.9% uptime, <50ms p99 routing latency

---

## Revisit Triggers

- If team count grows beyond 30 and the centralized rate limit configuration (`teams.yaml`) becomes unmanageable, move to a self-service API for team quota management
- If any team has a latency requirement below 100ms total LLM call latency, evaluate the sidecar model for that specific service
- If a managed gateway service (Kong AI Gateway, Portkey, LiteLLM proxy) matures to the point where self-building is clearly inferior, migrate to it
