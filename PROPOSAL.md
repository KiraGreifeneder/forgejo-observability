# Project Proposal: Observing a Self-Hosted Forgejo on Kubernetes

We operate an existing service, the Forgejo git forge, on a local multi-node Kubernetes cluster (k3d) and build a monitoring stack around it with Prometheus, Alertmanager and Grafana.
Forgejo's native Prometheus endpoint (/metrics, token-protected) is the application-level data source.
Because that endpoint exposes mostly state counters (users, repositories, issues, build info) and not request latency or error rates, we complement it with Kubernetes-level metrics (kube-state-metrics, cAdvisor) and blackbox probes for HTTP and SSH reachability. 
Dashboards, scrape configuration and alert rules are versioned in the repository and deployed reproducibly. 
In the live demo we inject controlled failures into the running system and show detection (alert firing), diagnosis (dashboard signal) and recovery.

We do not implement Forgejo or any exporter ourselves. The project is about operating and observing a real service with cloud-native tooling.

## Goals

- G1: Deploy Forgejo (+ database) on a local Kubernetes cluster via Helm (probably)
- G2: Collect application, dependency, and cluster metrics with Prometheus
- G3: Define alert rules (Alertmanager)
- G4: Grafana dashboards (Forgejo application, platform/availability) are provisioned from ConfigMaps
- G5: Reproduce failure scenarios and show detection and recovery

**Out of scope:**
- Implementing or modifying Forgejo itself, or writing a custom exporter.
- Latency, request-rate or error-rate SLOs for the application. Forgejo's native endpoint does not provide these series, and we do not add a tracing or ingress-metrics pipeline.
- Managed cloud deployment (the cluster runs locally in Docker) (?? idk if that's okay or if we should do cloud deployment)

## Architecture

```mermaid
flowchart LR
  subgraph k3d["k3d cluster (1 server, 2 agents)"]
    subgraph app["namespace: forgejo"]
      F[Forgejo] --> DB[("PostgreSQL")]
      F --- PVC[("PVC: repository data")]
    end
    subgraph mon["namespace: monitoring"]
      P[Prometheus] --> AM[Alertmanager]
      G[Grafana] --> P
      KSM[kube-state-metrics]
      BB[blackbox-exporter]
    end
    P -- "scrape /metrics, bearer token" --> F
    P --> KSM
    P -- "kubelet / cAdvisor" --> N[("Nodes")]
    P --> BB
    BB -- "HTTP + TCP probe" --> F
  end
  LG["Load and failure scripts"] -- "git, REST API, kubectl" --> F
```

## Technology Choices

| Concern | Choice | Reason |
|---|---|---|
| Local cluster | k3d (k3s in Docker), config in `k3d-config.yaml` | Starts in seconds, supports multi-node, ships a default StorageClass |
| Packaging | Helm for third-party software, with versions pinned in the repository | Charts are the standard distribution format for kube-prometheus-s |
| Monitoring stack | kube-prometheus-stack (Prometheus Operator, Alertmanager, Grafana, kube-state-metrics) | Operator model gives declarative scrape and rule management |
| Application | Forgejo (official Helm chart) with PostgreSQL | Real stateful workload with a native metrics endpoint |
| Probing | prometheus-blackbox-exporter | External availability signal for HTTP and SSH |


## Milestones

| Date | Milestone |
|---|---|
| Dec 9 | Forgejo running on cluster, metrics scraped |
| Dec 16 | Dashboards + alert rules |
| Dec 23 | Failure scenarios scripted |
| Jan 3  | README, tutorial verified from clean checkout |
| Jan 6  | Final submission |

## Responsibilities

| Member | Work package |
|---|---|
| A | Cluster + Forgejo deployment |
| B | Prometheus, exporters, alert rules |
| C | Grafana dashboards, SLO definitions |
| D | Load/failure scripts, README tutorial |
