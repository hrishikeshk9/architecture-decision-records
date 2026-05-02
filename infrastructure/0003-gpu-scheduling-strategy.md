# ADR 0003 — GPU Scheduling Strategy on EKS

**Status:** Accepted  
**Date:** 2023-07

---

## Context

Our EKS cluster runs two types of GPU workloads with very different resource profiles:
1. **Training jobs:** High memory, multi-GPU, runs 2-8 hours, bursty (2-3 jobs/week)
2. **LLM serving:** Moderate memory, multi-GPU for tensor parallelism, runs 24/7

These workloads have conflicting scheduling needs: training jobs need to claim multiple GPUs simultaneously (gang scheduling), while the serving stack needs a stable, always-available GPU allocation. Running both on the same node group creates resource contention that causes training jobs to starve or serving latency to spike.

---

## Options Considered

**Option 1: Single GPU node group, priority classes**

One GPU node group. Kubernetes PriorityClass assigns higher priority to serving pods. Training jobs get lower priority and are preempted when serving needs resources.

*Strengths:* Simplest architecture. One node group to manage. GPU utilization maximized — no reserved capacity.

*Weaknesses:* Preemption of training jobs causes checkpoint loss (if not implemented carefully). Multi-GPU training jobs cannot use gang scheduling (Volcano) with preemption safely. Serving latency spikes when training jobs consume GPUs before being preempted. We tested this and found serving p99 latency spiked 3x during training job startup (before preemption kicked in).

**Option 2: Separate node groups — serving (reserved) + training (spot)**

- Serving node group: on-demand g5.12xlarge, not scaled down, minimum 1 node always running
- Training node group: spot p3.8xlarge or g5.12xlarge, scaled to 0 when idle via Karpenter

*Strengths:* Serving workload is fully isolated from training. Spot instances for training reduce cost significantly (~70%). Karpenter provision-on-demand means training jobs start on a fresh node with no residual resource contention.

*Weaknesses:* Reserved on-demand serving nodes are expensive when underutilized overnight/weekends. Two node groups to configure, monitor, and maintain. Training jobs on spot instances can be interrupted mid-run; requires checkpoint and resume logic in training code.

**Option 3: Separate node groups + NVIDIA MPS for serving**

As Option 2, but the serving node group uses NVIDIA Multi-Process Service (MPS) to allow multiple small inference workloads to share a single GPU's compute resources (not just memory partitions).

*Strengths:* Improves GPU utilization on the serving node group — small model inference workloads (8B models) can share GPU cores that would otherwise be idle while waiting for batch completion.

*Weaknesses:* MPS adds operational complexity: MPS daemon must run on the node, errors in one process can affect others, debugging GPU errors in MPS context is harder. Not worth the complexity unless GPU utilization on serving nodes is measurably low.

---

## Decision

Use separate node groups (Option 2) without MPS (Option 3 deferred).

MPS evaluation deferred because GPU utilization on serving nodes is 60-80% sustained — the headroom doesn't justify the operational complexity.

**Node group configuration:**

```
serving-gpu:
  instance_types: [g5.12xlarge]  # 4x A10G, 96GB VRAM total
  min_size: 1
  max_size: 2
  on_demand: true
  taints: [dedicated=serving:NoSchedule]
  labels: {workload-type: serving}

training-gpu:
  instance_types: [g5.12xlarge, p3.8xlarge]  # Karpenter selects cheapest spot
  min_size: 0
  max_size: 4
  spot: true
  taints: [dedicated=training:NoSchedule]
  labels: {workload-type: training}
```

**Scheduling:**
- Serving pods have `tolerations: [{key: dedicated, value: serving}]` and `nodeSelector: {workload-type: serving}`
- Training jobs (submitted via Kubeflow Pipelines) have `tolerations: [{key: dedicated, value: training}]`
- Volcano batch scheduler handles gang scheduling for multi-GPU training jobs: all pods in a job are scheduled simultaneously or none are (prevents partial allocation deadlock)

**Checkpoint and resume:**
Training code checkpoints every 30 minutes. Spot interruption handler (2-minute warning) flushes the current checkpoint. Kubeflow Pipeline retries interrupted steps from the last checkpoint.

---

## Consequences

**Positive:**
- Serving latency is fully isolated from training job scheduling events
- Spot instance training reduces GPU cost from ~$1,800/month (on-demand) to ~$540/month
- Gang scheduling via Volcano eliminates partial-GPU-allocation deadlocks that plagued the single-node-group approach

**Negative:**
- Serving node group has a minimum 1 on-demand node running 24/7 (~$900/month even when traffic is low)
- Training jobs on spot can be interrupted; checkpoint resume adds ~5 minutes to training time per interruption
- Two node groups to upgrade, monitor, and secure

**Mitigations:**
- Spot interruption rate on g5.12xlarge in us-east-1 is historically <5%; we accept the occasional interruption overhead
- During business hours (9am-6pm), a second serving node scales up automatically (traffic-based HPA) and scales down overnight — reduces the 24/7 cost of Option 2 vs Option 1

---

## Revisit Triggers

- If serving GPU utilization drops below 40% sustained, evaluate MPS (Option 3) to pack more serving workloads onto fewer nodes
- If training job frequency increases to daily, evaluate reserved spot instances or savings plans for the training node group
- If NVIDIA Time-Slicing or MIG becomes stable and production-ready for our workload profile, evaluate replacing the node group isolation model with a single node group using hardware partitioning
