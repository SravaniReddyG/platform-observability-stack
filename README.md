# 📊 Platform Observability Stack

Prometheus + Grafana + OpenTelemetry deployed as shared services on EKS. Reduced MTTD by 48% at Cloudthread and MTTR by 40% at Uber Technologies.

[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus)](https://prometheus.io)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana)](https://grafana.com)

## Features
- Prometheus + kube-prometheus-stack via Helm
- Grafana dashboards for infrastructure, SLO, cost, application
- OpenTelemetry collector for distributed tracing
- SLO/error budget burn-rate alerts
- PagerDuty intelligent routing
- Chaos engineering runbooks via AWS FIS

## Impact
| Metric | Result |
|--------|--------|
| MTTD (Cloudthread) | Reduced 48% |
| MTTR (Uber) | Reduced 40% |
| Blast radius detection | Under 3 minutes |

## Stack
Prometheus, Grafana, OpenTelemetry, PagerDuty, ELK Stack, Helm, AWS FIS

---
*[Sravani Gokula](https://sravanigokula.github.io) — Platform Engineer*
