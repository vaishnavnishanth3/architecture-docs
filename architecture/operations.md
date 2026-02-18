# Operations & Monitoring

This section covers **monitoring**, **logging**, **alerting**, and **incident response**.

## 6.1 Logging Pipeline

1. **Application logs** via Winston.
2. Winston writes to **Loki** via `logstash` exporter.
3. Loki ingests logs into **Grafana** dashboards.

## 6.2 Metrics

| Service    | Metric                    | Export                         |
| ---------- | ------------------------- | ------------------------------ |
| **API**    | `http_requests_total`     | `prom-client`                  |
| **DB**     | `db_connections`          | `node-postgres` exporter       |
| **Cache**  | `redis_commands_total`    | `prom-client`                  |
| **Events** | `rabbitmq_queue_messages` | `prometheus-rabbitmq-exporter` |

## 6.3 Alerts

| Alert         | Trigger                                                                   | Resolution |
| ------------- | ------------------------------------------------------------------------- | ---------- |
| High latency  | `avg_over_time(http_request_duration_seconds{service="orders"}[5m]) > 2s` | Slack DM   |
| 5xx errors    | `sum(rate(http_requests_total{status=~"5.."}[1m])) > 5`                   | PagerDuty  |
| Disk pressure | `node_filesystem_avail_bytes < 10%`                                       | Auto‑scale |

> Alerts are defined in `alertmanager.yml` and forwarded to Slack via webhook.

## 6.4 Incident Playbooks

- **API Outage** – Verify Ingress TLS, Keycloak health, K8s nodes.
- **DB Lag** – Check WAL replay, partition health, vacuum status.
- **Cache Spikes** – Inspect Redis memory, eviction patterns.

## 6.5 Chaos Testing

```bash
# Simulate node failure
kube-ops-view: node <node-name> --pause
# Wait for HPA to scale
# Verify auto‑recovery
```

## 6.6 Security Hardening Checklist

- [x] TLS 1.3 Everywhere
- [x] OIDC with Keycloak
- [x] Vault integration
- [x] Input validation
- [x] Rate limiting
