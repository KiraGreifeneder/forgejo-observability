# Project Proposal: Observing a Self-Hosted Forgejo on Kubernetes

We operate an existing service, the Forgejo git forge, on a local multi-node Kubernetes cluster (k3d) and build a monitoring stack around it with Prometheus, Alertmanager and Grafana.
Forgejo's native Prometheus endpoint (/metrics, token-protected) is the application-level data source for state metrics (users, repositories, issues, build info).
Because that endpoint does not expose request latency or error rates, we route all HTTP traffic to Forgejo through the Traefik ingress controller that ships with k3s and enable its Prometheus metrics. This gives us per-service request rate, error rate (HTTP status codes) and latency histograms.
We complement both with Kubernetes-level metrics (kube-state-metrics, cAdvisor, node-exporter) and blackbox probes for HTTP and SSH reachability.
Dashboards, scrape configuration and alert rules are versioned in the repository and deployed reproducibly. 
In the live demo we inject controlled failures into the running system and show detection (alert firing), diagnosis (dashboard signal) and recovery.

We do not implement Forgejo or any exporter ourselves. The project is about operating and observing a real service with cloud-native tooling.

## Goals

- G1: Deploy Forgejo (+ database) on a local Kubernetes cluster via Helm (probably)
- G2: Collect application (Forgejo /metrics), ingress (Traefik request rate, errors, latency), dependency and cluster metrics with Prometheus
- G3: Define alert rules (Alertmanager)
- G4: Grafana dashboards (Forgejo application, platform/availability) are provisioned from ConfigMaps
- G5: Reproduce failure scenarios and show detection and recovery
- G6: Define SLOs for the Forgejo web/API path and visualize them (SLI, target, error budget) in Grafana

**Out of scope:**
- Implementing or modifying Forgejo itself, or writing a custom exporter.
- Distributed tracing (e.g. OpenTelemetry/Jaeger). Request-level visibility comes from ingress metrics, not from traces inside Forgejo.
- Request metrics for git-over-SSH. SSH traffic bypasses the HTTP ingress, so we cover it with availability probes only.
- Managed cloud deployment (the cluster runs locally in Docker)

## Service Level Objectives

SLIs are computed from Traefik and blackbox metrics. Targets are initial values and will be calibrated against baseline measurements on our local cluster. Because the cluster only runs during development and demos, we evaluate the SLOs over 1-hour rolling windows, not the usual 30 days.

| SLO | SLI (source) | Target |
|---|---|---|
| Availability (HTTP) | Share of successful blackbox HTTP probes (`probe_success`) | ≥ 99 % |
| Availability (SSH) | Share of successful blackbox TCP probes on the SSH port | ≥ 99 % |
| Error rate | Share of 5xx responses among all requests (`traefik_service_requests_total`) | ≤ 1 % |
| Latency | 95th percentile request duration (`traefik_service_request_duration_seconds_bucket`) | ≤ 500 ms |

Alert rules are derived from these SLOs: an alert fires when an SLI violates its target over a sustained period.

## Architecture

```mermaid
flowchart LR
  subgraph k3d["k3d cluster (1 server, 2 agents)"]
    subgraph sys["namespace: kube-system"]
      T[Traefik ingress]
    end
    subgraph app["namespace: forgejo"]
      F[Forgejo] --> DB[("PostgreSQL")]
      F --- PVC[("PVC: repository data")]
    end
    subgraph mon["namespace: monitoring"]
      P[Prometheus] --> AM[Alertmanager]
      G[Grafana] --> P
      KSM[kube-state-metrics]
      BB[blackbox-exporter]
      NE[node-exporter]
    end
    T -- "HTTP routing" --> F
    P -- "scrape /metrics, bearer token" --> F
    P -- "scrape /metrics" --> T
    P --> KSM
    P --> NE
    P -- "kubelet / cAdvisor" --> N[("Nodes")]
    NE --- N
    P --> BB
    BB -- "HTTP probe" --> T
    BB -- "TCP probe (SSH)" --> F
  end
  LG["Load and failure scripts"] -- "HTTP: web, REST API, git" --> T
  LG -- "git over SSH" --> F
  LG -- "kubectl (failure injection)" --> app
```

## Technology Choices

| Concern                   | Choice                                                                                        | Reason                                                                                                                       |
| ------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Local cluster             | k3d (k3s in Docker), config in `k3d-config.yaml`                                              | Starts in seconds, supports multi-node, ships a default StorageClass                                                         |
| Packaging                 | Helm for third-party software, with versions pinned in the repository                         | Charts are the standard distribution format for kube-prometheus-s                                                            |
| Monitoring stack          | kube-prometheus-stack (Prometheus Operator, Alertmanager, Grafana, kube-state-metrics)        | Operator model gives declarative scrape and rule management                                                                  |
| Application               | Forgejo (official Helm chart) with PostgreSQL                                                 | Real stateful workload with a native metrics endpoint                                                                        |
| Probing                   | prometheus-blackbox-exporter                                                                  | External availability signal for HTTP and SSH                                                                                |
| Ingress + request metrics | Traefik (bundled with k3s), metrics enabled via `HelmChartConfig`, scraped via ServiceMonitor | Already part of the cluster; provides request rate, status codes and latency histograms per service without changing Forgejo |

## Milestones

| Date   | Milestone                                     |
| ------ | --------------------------------------------- |
| Dec 9  | Forgejo running on cluster, metrics scraped   |
| Dec 16 | Dashboards + alert rules                      |
| Dec 23 | Failure scenarios scripted                    |
| Jan 3  | README, instructions verified from clean checkout |
| Jan 6  | Final submission                              |
| Jan 13 | Final presentation                            |

## Responsibilities

| Member                   | Matr-Nr   | Work package                                                   |
| ------------------------ | --------- | -------------------------------------------------------------- |
| Kira Lin-Lee Greifeneder | k12242829 | Cluster + Forgejo deployment                                   |
| Imanuel Leibovitz        | k12312104 | Prometheus, exporters, alert rules                             |
| Igor Medi©               | k12342318 | Grafana dashboards, SLO definitions and SLO dashboard          |
| Elias Reiner             | k11908761 | Load/failure scripts, README instructions for reproducibility  |
