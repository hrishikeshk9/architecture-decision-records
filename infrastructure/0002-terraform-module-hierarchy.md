# ADR 0002 — Terraform Module Hierarchy

**Status:** Accepted  
**Date:** 2023-05

---

## Context

Our infrastructure spans multiple environments (dev, staging, prod) and multiple AWS regions (us-east-1 primary, us-west-2 DR). As the codebase grew from ~200 to ~2000 lines of Terraform, several problems emerged:
- Copy-paste drift between environments: prod had a security group rule that staging was missing
- Large, monolithic `main.tf` files that are slow to plan and risky to apply
- No clear ownership of modules shared across teams

We needed a module hierarchy that enforces consistency across environments, enables team-level ownership of shared components, and keeps blast radius small for any single change.

---

## Options Considered

**Option 1: Flat structure — one directory per environment**

```
infra/
  dev/
    main.tf
    variables.tf
  staging/
    main.tf
    variables.tf
  prod/
    main.tf
    variables.tf
```

*Strengths:* Simple. Each environment is self-contained. No module coupling.

*Weaknesses:* Drift between environments is guaranteed over time. A security fix applied to prod must be manually applied to dev and staging. Reviewing a change to "all environments" requires reading three directories. We experienced exactly this problem: a prod IAM boundary that wasn't replicated to staging caused a staging incident that would have been caught if environments were consistent.

**Option 2: Flat modules — reusable modules, environments call modules**

```
infra/
  modules/
    networking/
    eks/
    rds/
  environments/
    dev/
    staging/
    prod/
```

Environments call modules with different variable values.

*Strengths:* Consistency across environments for anything in a module. Changes to a module propagate to all environments via CI/CD.

*Weaknesses:* No clear separation between "module internals" and "module interface." Teams add parameters to modules promiscuously, leading to modules with 40+ variables that are hard to understand and test. No distinction between "this module is stable and owned by platform" vs "this is a one-team module under development."

**Option 3: Three-tier module hierarchy (root / service / primitive)**

```
infra/
  root/
    dev/         # environment roots: call service modules
    staging/
    prod/
  service/
    eks-gpu/     # service modules: compose primitives into deployable units
    llm-serving/
    lakehouse/
  primitive/
    networking/  # primitive modules: single resources or tight resource groups
    iam-role/
    s3-bucket/
    rds-postgres/
```

Root modules instantiate service modules. Service modules compose primitives. Primitives wrap individual AWS resources with a consistent interface.

*Strengths:* Blast radius is bounded at the service level — a change to `service/llm-serving` only affects EKS nodes and the serving stack, not networking or RDS. Primitive modules are stable and reusable; their interface (input/output variables) is versioned. Service modules are team-owned and can iterate without affecting shared primitives.

*Weaknesses:* More directories and indirection. A developer new to the codebase needs to understand three abstraction layers. Passing variables through three layers requires careful planning (avoid threading every config value through root → service → primitive).

---

## Decision

Use the three-tier hierarchy (Option 3).

After 6 months of flat module structure and two drift-related incidents, the investment in a structured hierarchy was justified. The key insight was that "module hierarchy" is primarily a blast radius control: defining what can change together and what is isolated.

**Ownership model:**
- `primitive/` — owned by platform team. Interface (input/output) is considered stable; breaking changes require a version bump and migration notice.
- `service/` — owned by the team that deploys it. Can change the implementation freely; must use primitives for all AWS resources rather than direct `aws_*` resources.
- `root/` — owned by platform team. Only changes when adding/removing an environment or wiring up a new service module.

**Variable threading rule:** Service modules define their own `variables.tf`. Root modules do not pass through all variables — they pass only the values that differ by environment. Defaults in service modules handle the common case.

---

## Consequences

**Positive:**
- Infrastructure changes to `service/llm-serving` plan in <30 seconds vs 3+ minutes for a monolithic state file
- Drift between environments is eliminated for anything in a shared primitive
- Code review is meaningful: a change to `primitive/iam-role` triggers review from the platform team; a change to `service/llm-serving` does not

**Negative:**
- New engineers need 2-3 days to understand the hierarchy before being productive
- Variable threading is verbose — service modules have duplicated variable declarations for values passed from root
- Refactoring an existing flat structure into this hierarchy is a 2-3 week migration

**Mitigations:**
- `infra/ARCHITECTURE.md` documents the hierarchy with a diagram; required reading for new engineers
- Terragrunt was evaluated for DRY variable management but rejected (additional abstraction layer over Terraform adds debugging complexity); we live with the verbosity

---

## Revisit Triggers

- If the team adopts Terraform CDK or Pulumi, the module hierarchy concept still applies but the file structure changes
- If the codebase grows to >20 service modules, evaluate whether the three-tier hierarchy needs a fourth layer (domain-level grouping of service modules)
- If Terraform workspaces become the environment management mechanism (not currently used), revisit the root module structure
