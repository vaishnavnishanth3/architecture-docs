# Architecture Overview

This document gives a bird‑eye view of the whole system.
All components are container‑orchestrated (K8s) and deployed via GitOps.

```mermaid
graph TD
    subgraph "Client Layer"
        UI[React 18 + Next.js (App Router)]
        Mobile[React Native (Expo)]
    end

    subgraph "Edge / CDN"
        CloudFront[AWS CloudFront]:::cdn
    end

    subgraph "API Gateway"
        NG[NGINX Ingress]:::gateway
    end

    subgraph "Backend Services"
        Auth[Auth Service]:::service
        User[User Service]:::service
        Product[Product Service]:::service
        Order[Order Service]:::service
        Notification[Notification Service]:::service
    end

    subgraph "Data Layer"
        DB[PostgreSQL]:::db
        Cache[Redis]:::cache
        Search[ElasticSearch]:::search
        MQ[RabbitMQ]:::mq
    end

    subgraph "Observability"
        Prom[Prometheus]:::ops
        Graf[Grafana]:::ops
        Loki[Loki]:::ops
        Tempo[Tempo]:::ops
    end

    UI --> CloudFront
    Mobile --> CloudFront
    CloudFront --> NG
    NG -->|REST| Auth
    NG -->|REST| User
    NG -->|REST| Product
    NG -->|REST| Order
    NG -->|REST| Notification
    Auth -->|JWT| NG
    Auth -->|DB| DB
    User -->|DB| DB
    Product -->|DB| DB
    Order -->|DB| DB
    Notification -->|MQ| MQ
    Order -->|MQ| MQ
    Order -->|DB| DB
    Search -->|DB| DB
    Cache -->|DB| DB
    Prom -->|Metrics| Auth
    Prom -->|Metrics| User
    Prom -->|Metrics| Product
    Prom -->|Metrics| Order
    Prom -->|Metrics| Notification
    Loki -->|Logs| Auth
    Loki -->|Logs| User
    Loki -->|Logs| Product
    Loki -->|Logs| Order
    Loki -->|Logs| Notification
    Tempo -->|Traces| Auth
    Tempo -->|Traces| User
    Tempo -->|Traces| Product
    Tempo -->|Traces| Order
    Tempo -->|Traces| Notification

    classDef service fill:#cce5ff,stroke:#004085;
    classDef db fill:#d4edda,stroke:#155724;
    classDef cache fill:#ffeeba,stroke:#856404;
    classDef search fill:#e2e3e5,stroke:#383d41;
    classDef mq fill:#f8d7da,stroke:#721c24;
    classDef gateway fill:#b8daff,stroke:#004085;
    classDef cdn fill:#fff3cd,stroke:#856404;
    classDef ops fill:#d1ecf1,stroke:#0c5460;
```

### Key Points

| Layer | Technology | Why |
|-------|------------|-----|
| **Presentation** | React 18 + Next.js (App Router), Tailwind CSS, Radix UI | SSR, ISR, edge rendering, modern UI |
| **API Gateway** | NGINX Ingress + OpenAPI | Single entry point, rate‑limiting, caching |
| **Auth** | Keycloak (OIDC) + OAuth 2.0 | SSO, PKCE for mobile, admin UI |
| **Backend** | NestJS (TypeScript) | Opinionated, modular, built‑in GraphQL & REST support |
| **Data Store** | PostgreSQL 15 (primary) + TimescaleDB (metrics) | ACID, rich extensions |
| **Cache / Session** | Redis 7 (Cluster) | Low‑latency key‑value store |
| **Search** | ElasticSearch 8 | Full‑text, analytics |
| **Messaging** | RabbitMQ 3.12 | Reliable pub/sub |
| **Observability** | Prometheus, Grafana, Loki, Tempo | Metrics, logs, traces |
| **CI/CD** | GitHub Actions + ArgoCD | GitOps, automated rollouts |
| **Infra** | Terraform + Helm + Kustomize | Declarative infra |

> **Deploy** – Use `./scripts/deploy.sh` (Terraform + Helm) to push everything to the cluster.