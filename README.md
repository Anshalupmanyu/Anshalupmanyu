# Hey, I'm Anshal 👋

**DevOps · Site Reliability Engineering · Platform Engineering**

I build and break services in my Kubernetes homelab. My favorite part is figuring out how much of the investigation I can automate before someone has to open a dashboard.

[LinkedIn](https://www.linkedin.com/in/anshal-upmanyu/) · [Email](mailto:anshalupmanyuuu@gmail.com)

## What I'm building

### [Homelab Reliability Platform](https://github.com/Anshalupmanyu/homelab-reliability-platform)

I run a FastAPI service, a Redis queue, a Python worker, and the monitoring stack on a single k3s node in WSL2. The whole lab has **7.4 GiB of RAM** to work with, so I keep a close eye on memory limits and how long I store telemetry.

**What happens when Redis goes down?** Here's one drill you can follow through the code.

1. **[Trigger the outage](https://github.com/Anshalupmanyu/homelab-reliability-platform/blob/main/chaos/trigger-redis-outage.sh)** — A Bash script scales Redis to zero, keeps sending jobs to the API, then brings Redis back.
2. **[Catch the symptom](https://github.com/Anshalupmanyu/homelab-reliability-platform/blob/main/deploy/k8s/observability/alert-rules.yaml)** — Prometheus watches the API's 5xx rate. When the threshold is breached, Alertmanager calls my Python incident analyzer.
3. **[Investigate the failure](https://github.com/Anshalupmanyu/homelab-reliability-platform/blob/main/services/incident-analyzer/correlator.py)** — The analyzer combines metrics, Loki logs, and Kubernetes events into a report. For this drill, it flags Redis as a likely cause and suggests checking its pods and endpoints.

I also use the lab to [simulate memory leaks, CPU throttling, and worker failures](https://github.com/Anshalupmanyu/homelab-reliability-platform/tree/main/chaos).

## How I run the lab

| Area | Tools and implementation |
| --- | --- |
| Infrastructure | [Terraform and Helm](https://github.com/Anshalupmanyu/homelab-reliability-platform/tree/main/deploy/terraform) install the observability stack on Kubernetes. |
| CI/CD | [GitHub Actions](https://github.com/Anshalupmanyu/homelab-reliability-platform/blob/main/.github/workflows/ci-pipeline.yml) runs lint checks and unit tests, then builds and publishes Docker images. [Flux](https://github.com/Anshalupmanyu/homelab-reliability-platform/blob/main/deploy/k8s/flux/gitops-sync.yaml) keeps the cluster in sync with Git. |
| Observability | I use [Grafana](https://github.com/Anshalupmanyu/homelab-reliability-platform/blob/main/deploy/k8s/observability/golden-signals-dashboard.yaml) to explore Prometheus metrics, Loki logs, and distributed traces from OpenTelemetry and Tempo. |
| Automation | I write [Python collectors](https://github.com/Anshalupmanyu/homelab-reliability-platform/tree/main/services/incident-analyzer/collectors) for incident reports and Bash scripts for repeatable failure drills. |

If you're working on developer platforms or on-call tooling, [I'd love to compare notes](https://www.linkedin.com/in/anshal-upmanyu/). What do you wish your alerts told you before you opened a terminal?
