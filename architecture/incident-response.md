# Incident Response Playbook

When an alert fires, follow these steps to ensure rapid resolution.

1. **Alert Reception**
    - Alert sent to **PagerDuty** → team notified.
    - Slack channel `#infra-alerts` receives summary.

2. **Triage**
    - Verify alert context (time, affected service).
    - Check Grafana dashboards (latency, error rates).

3. **Isolation**
    - Identify impacted pods via K8s dashboard.
    - Scale down service if necessary: `kubectl scale deployment orders --replicas=0`.

4. **Root Cause**
    - Inspect logs in Loki: `logstream app=orders`
    - Correlate traces in Tempo.

5. **Mitigation**
    - Apply hot‑fix (e.g., increase rate‑limit, patch external API).
    - If data corruption, run **schema check** & **repair** scripts.

6. **Recovery**
    - Scale service back up: `kubectl scale deployment orders --replicas=3`.
    - Verify health: `kubectl rollout status deployment/orders`.

7. **Post‑mortem**
    - Create Jira ticket `INC-XXXX`.
    - Update runbook with lessons learned.
    - Schedule post‑mortem meeting.

8. **Communication**
    - Send status updates to stakeholders via **StatusPage**.
    - Update customer-facing status page: `https://status.example.com`.
