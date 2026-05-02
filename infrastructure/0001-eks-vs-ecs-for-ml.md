# ADR 0001 — EKS vs ECS for ML Workloads

**Status:** Accepted  
**Date:** 2023-04

---

## Context

We are building a new ML platform on AWS. The orchestration layer for training jobs, batch inference, and model serving needs to run containerized Python workloads on a mix of CPU and GPU instances. The team has 3 engineers with infrastructure experience; none have deep Kubernetes expertise at the start.

The primary question: adopt EKS (Kubernetes) or ECS (AWS-native container orchestration)?

---

## Options Considered

**Option 1: Amazon ECS (Fargate + EC2 launch types)**

AWS-native container orchestration. Deeply integrated with AWS services (ALB, CloudWatch, IAM, ECR).

*Strengths:* Simpler operational model than Kubernetes. No control plane to manage. IAM task roles are a clean permission model. AWS support covers the orchestration layer. Fargate removes node management for CPU workloads. Native GPU support via EC2 launch type.

*Weaknesses:* GPU instance management on ECS requires EC2 launch type and ECS Container Instances — node management is manual or via Auto Scaling Groups with a custom AMI. No native equivalent to Kubernetes operators for ML workloads (Kubeflow, Volcano, KFTO). Autoscaling GPU nodes for training jobs is less flexible than Karpenter. If we want to adopt Kubeflow or Ray in the future, we're on Kubernetes anyway.

**Option 2: Amazon EKS with managed node groups**

Kubernetes on AWS. AWS manages the control plane. Managed node groups handle node lifecycle.

*Strengths:* Rich ecosystem for ML: Kubeflow Pipelines, Ray on Kubernetes, Volcano for batch job scheduling, Karpenter for node autoscaling. Standard Kubernetes APIs mean the team's knowledge transfers across clouds. GPU node group management via Karpenter is more flexible than ECS Auto Scaling Groups for spot-instance-heavy training workloads.

*Weaknesses:* Higher operational complexity. Kubernetes learning curve for the team. Control plane is managed by AWS but still requires configuration (add-ons, CNI, RBAC). Debugging Kubernetes failures requires broader context than ECS.

**Option 3: EKS with Karpenter from day one**

As Option 2, but with Karpenter for node autoscaling from the start rather than managed node groups.

*Strengths:* Karpenter provides much better GPU node autoscaling for training workloads — it can provision the right GPU instance type for a pending pod within 60-90 seconds and de-provision it when done, enabling near-zero cost for infrequent training runs.

*Weaknesses:* Karpenter adds configuration complexity on top of EKS. Starting with both EKS and Karpenter multiplies the learning curve.

---

## Decision

Use EKS with Karpenter (Option 3).

The ML workload ecosystem is Kubernetes-native. Adopting ECS would mean either forgoing those tools or running them on Kubernetes anyway (which some teams do by running EKS alongside ECS, creating a two-orchestrator problem). Starting on Kubernetes positions us correctly for the 3-year horizon.

The learning curve is real but manageable: we invested 2 weeks in Kubernetes fundamentals and used the AWS EKS Workshop to ramp the team. Terraform modules for EKS + Karpenter are well-maintained; we did not write them from scratch.

Karpenter from day one was the right call because our primary training workload is bursty and GPU-intensive: runs for 2-6 hours, then idle for days. Karpenter's bin-packing and deprovisioning reduced our GPU cost by ~65% compared to a fixed node group sized for peak.

---

## Consequences

**Positive:**
- Karpenter GPU node provisioning within 90 seconds; jobs are not blocked on node availability
- Spot instance support for training jobs via Karpenter provisioners; ~70% cost reduction on p3.8xlarge vs on-demand
- Kubeflow Pipelines and Ray can be adopted without infrastructure changes

**Negative:**
- Kubernetes learning curve cost the team ~2 weeks of full productivity
- Karpenter misconfigurations caused two incidents in the first 3 months (node deprovisioning mid-job; fixed with pod disruption budgets)
- EKS add-on management (CoreDNS, kube-proxy, VPC CNI) requires attention on version upgrades

**Mitigations:**
- Pod disruption budgets on all training jobs prevent node deprovisioning mid-run
- EKS upgrade schedule: quarterly, with staging cluster upgrade 2 weeks before production
- Karpenter NodePool configurations are tested in staging before production changes

---

## Revisit Triggers

- If team size shrinks to <3 infrastructure engineers and Kubernetes operational overhead becomes unsustainable, evaluate ECS with simplified tooling for the serving layer (keeping EKS for training where Kubernetes tooling is irreplaceable)
- If AWS introduces a Kubernetes-native managed ML platform (beyond SageMaker HyperPod), evaluate migration
- If Ray becomes the primary workload and Ray on Kubernetes operational complexity exceeds value, evaluate Anyscale managed platform
