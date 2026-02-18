# Runbook Summary

| Task              | Commands                                                        | Notes          |
| ----------------- | --------------------------------------------------------------- | -------------- |
| Deploy new image  | `fluxctl sync --git-path infra/helm/orders`                     | Flux will sync |
| View logs         | `kubectl logs -n app -l app=orders`                             |                |
| Check DB health   | `pg_isready -h $DB_HOST -p $DB_PORT`                            |                |
| Restart service   | `kubectl rollout restart deployment/orders`                     |                |
| Backup DB         | `pg_basebackup -D ./backup -Ft -z -P -x -F c -l "Backup $DATE"` |                |
| Clear Redis cache | `redis-cli FLUSHALL`                                            |                |
