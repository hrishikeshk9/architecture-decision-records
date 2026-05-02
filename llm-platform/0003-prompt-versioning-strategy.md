# ADR 0003 — Prompt Versioning and Environment Promotion

**Status:** Accepted  
**Date:** 2024-10

---

## Context

Production LLM systems treat prompts as configuration, but teams initially treat them as code comments — changed inline, not tracked, not reviewable. This creates incidents: a prompt change that seemed benign in manual testing degrades production quality for a week before anyone notices, with no clear rollback path.

We needed a prompt management strategy that matches the rigor of code deployment: version tracking, review gates, environment promotion, and rollback capability.

---

## Options Considered

**Option 1: Prompts in code (string literals or constants)**

Prompts are string constants in the application codebase. Changes go through standard code review and deployment.

*Strengths:* Zero additional infrastructure. Prompts are versioned with git. Changes are reviewable in PRs. Rollback is a git revert + deployment.

*Weaknesses:* Changing a prompt requires a full service deployment cycle. In practice, PMs and product teams who want to iterate on prompts cannot do so without involving engineering for every change. Prompt tuning iteration loops become slow (hours per cycle). Different environments (dev, staging, prod) must be managed through environment-specific code branches or feature flags — clunky.

**Option 2: Database-backed prompt registry with UI**

Prompts stored in a database. A management UI allows non-engineers to edit prompts. Changes take effect on next request.

*Strengths:* Fast iteration. Non-engineers can tune prompts without code deployments. Easy A/B testing by serving different prompt versions to different user segments.

*Weaknesses:* Prompts that change at runtime are not auditable via git. Quality regressions from a prompt change are disconnected from the deployment history that engineers look at. If a database-stored prompt causes a quality incident, the "what changed?" investigation starts from scratch rather than from a diff. The UI can be edited by anyone with access — no formal review gate.

**Option 3: Git-based prompt registry with environment promotion**

Prompts stored as files in a dedicated `prompt-registry` directory (or separate repository). Environment is specified by directory or branch (`dev/`, `staging/`, `prod/`). Promotion from dev → staging → prod is a PR with a required eval gate that must pass before merge.

Changes take effect on next deployment (not at runtime), but deployment of prompt changes is decoupled from service deployments via a lightweight "prompt deployment" job that publishes the registered prompts to a Redis cache read by the serving layer.

*Strengths:* Full git history for every prompt change. PR review gate means no prompt reaches production without review. Eval gate (run on the golden set) blocks promotion if quality degrades. Rollback is a git revert. Non-engineers can submit PRs (draft prompt changes) without needing to understand the service deployment pipeline.

*Weaknesses:* Iteration loops are longer than database-backed (minutes vs seconds). Requires engineering to merge and deploy prompt changes even if authored by non-engineers. Runtime Redis cache introduces a consistency surface — serving layer must handle cache miss gracefully.

---

## Decision

Use git-based prompt registry with environment promotion (Option 3), implemented as a directory within the application repository (not a separate repo — that adds too much operational friction for the team size).

**Structure:**
```
prompts/
  dev/
    rag_system.txt
    summarization.txt
  staging/
    rag_system.txt
    summarization.txt
  prod/
    rag_system.txt
    summarization.txt
  versions/
    rag_system_v1.txt   # pinned historical versions
    rag_system_v2.txt
```

**Promotion flow:**
1. Author edits `prompts/dev/<prompt>.txt`
2. PR triggers eval gate: eval runner compares dev prompt scores against golden set baseline
3. On pass, merge to `staging` is unblocked
4. Staging runs for 24 hours under shadow traffic evaluation
5. Promotion to `prod` requires second PR with sign-off from the owning team

**Runtime resolution:**
Serving layer reads prompt from Redis key `prompt:{env}:{name}:{version_hash}`. A GitHub Actions workflow publishes to Redis on each merge to main. Cache TTL is 5 minutes; serving falls back to disk on cache miss.

The `version_hash` in the Redis key is the git SHA of the prompt file. This means a cache miss triggers a fallback to the disk-resident prompt file, which is always available (it's part of the deployed container). No runtime failure is possible from cache unavailability.

---

## Consequences

**Positive:**
- Every prompt change is reviewable and reversible
- Eval gate catches quality regressions before prod promotion
- Git history makes incident investigation straightforward ("what changed between when quality was good and when it wasn't?")

**Negative:**
- Iteration loops are longer than a database-backed approach
- Promotion requires engineering involvement for merge and deployment
- Redis cache adds an operational dependency, even if the fallback makes failures non-critical

**Mitigations:**
- Shadow traffic eval in staging reduces the risk of a prompt passing the golden set gate but failing on real traffic distribution
- Prompt change deployments are separated from service deployments: a lightweight GitHub Actions job publishes to Redis in ~30 seconds, without a full container rebuild

---

## Revisit Triggers

- If team grows to include dedicated prompt engineers or ML scientists who need faster iteration loops, layer a database-backed draft environment on top (below dev, informal, no eval gate) for rapid experimentation
- If prompt complexity grows to require templating, parameter injection, or few-shot example management, evaluate Langfuse or Weights & Biases Prompts as a managed registry
- If the eval gate becomes too slow (~5 minutes per eval run is acceptable; >15 minutes kills the flow), invest in a faster eval subset or parallel eval execution
