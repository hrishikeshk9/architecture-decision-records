# architecture-decision-records

A library of Architecture Decision Records (ADRs) from LLM platform, MLOps, infrastructure, and data system work. Written to capture the reasoning behind decisions — not just what was decided, but what was considered, what was given up, and when to revisit.

ADRs are the primary artifact that distinguishes an engineer who implements from one who architects. Knowing that vLLM was chosen over TGI is table stakes. Knowing why, given your specific multi-tenancy constraints, latency requirements, and team capabilities — that is the decision.

---

## How to Read These

Each ADR follows this structure:

1. **Context** — the problem space and constraints at the time of the decision
2. **Options considered** — realistic alternatives evaluated, with honest assessments
3. **Decision** — what was chosen and the key factors
4. **Consequences** — what we gained, what we gave up, mitigations for the downsides
5. **Revisit triggers** — specific conditions under which this decision should be re-evaluated

These are not post-hoc justifications. They are decision records written close to the decision point.

---

## ADR Index

### LLM Platform

| ADR | Title | Status |
|---|---|---|
| [0001](llm-platform/0001-vllm-vs-tgi-vs-sagemaker.md) | vLLM vs TGI vs SageMaker for self-hosted inference | Accepted |
| [0002](llm-platform/0002-multi-tenant-isolation-model.md) | Multi-tenant LLM serving isolation model | Accepted |
| [0003](llm-platform/0003-prompt-versioning-strategy.md) | Prompt versioning and environment promotion | Accepted |
| [0004](llm-platform/0004-llm-gateway-vs-direct-calls.md) | LLM gateway vs direct provider calls | Accepted |

### RAG

| ADR | Title | Status |
|---|---|---|
| [0001](rag/0001-hybrid-vs-pure-vector-retrieval.md) | Hybrid BM25+vector vs pure-vector retrieval | Accepted |
| [0002](rag/0002-rerank-model-selection.md) | Rerank model selection | Accepted |
| [0003](rag/0003-chunking-strategy.md) | Document chunking strategy | Accepted |

### MLOps

| ADR | Title | Status |
|---|---|---|
| [0001](mlops/0001-mlflow-vs-wandb.md) | MLflow vs W&B for experiment tracking | Accepted |
| [0002](mlops/0002-feature-store-build-vs-buy.md) | Feature store: build vs buy | Accepted |
| [0003](mlops/0003-model-promotion-gates.md) | Model promotion gates | Accepted |

### Infrastructure

| ADR | Title | Status |
|---|---|---|
| [0001](infrastructure/0001-eks-vs-ecs-for-ml.md) | EKS vs ECS for ML workloads | Accepted |
| [0002](infrastructure/0002-terraform-module-hierarchy.md) | Terraform module hierarchy | Accepted |
| [0003](infrastructure/0003-gpu-scheduling-strategy.md) | GPU scheduling strategy on EKS | Accepted |

### Data

| ADR | Title | Status |
|---|---|---|
| [0001](data/0001-iceberg-vs-delta-vs-hudi.md) | Iceberg vs Delta vs Hudi for the lakehouse | Accepted |
| [0002](data/0002-streaming-vs-batch-cdc.md) | Streaming vs batch CDC for feature freshness | Accepted |

---

## Template

[template.md](template.md) — use this for new ADRs.

---

## Related

- [rag-reference-architecture](https://github.com/hrishikeshk9/rag-reference-architecture) — the RAG system these decisions describe
- [terraform-aws-llm-platform](https://github.com/hrishikeshk9/terraform-aws-llm-platform) — the infrastructure these infra ADRs describe
- [llm-eval-harness](https://github.com/hrishikeshk9/llm-eval-harness) — the eval system the MLOps ADRs reference
