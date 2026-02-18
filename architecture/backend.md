# Backend Architecture

The backend is **service‑oriented** (micro‑services) but built on a **shared framework** (NestJS) to keep DX high.

## 2.1 Project Structure

```
backend/
├─ apps/
│  ├─ auth/
│  ├─ user/
│  ├─ product/
│  ├─ order/
│  └─ notification/
├─ libs/
│  ├─ common/
│  ├─ prisma/
│  ├─ shared-interfaces/
│  └─ logger/
├─ tools/
│  ├─ prisma/
│  └─ migrations/
└─ docker-compose.yml
```

- **apps/** – Each micro‑service is an independent NestJS app.
- **libs/** – Shared modules (e.g., logger, error handling, authentication guards).
- **tools/** – Scripts for Prisma, database migrations, code generation.

## 2.2 Core Technologies

| Component          | Tech                    | Version | Notes                                        |
| ------------------ | ----------------------- | ------- | -------------------------------------------- |
| **Runtime**        | Node.js                 | 20.x    | LTS, native ESM                              |
| **Framework**      | NestJS                  | 10.x    | DI, modules, GraphQL & REST adapters         |
| **Language**       | TypeScript              | 5.x     | Strict mode, type‑safe code                  |
| **API**            | GraphQL (Apollo Server) | 3.x     | Code‑first via `@nestjs/graphql`             |
| **HTTP**           | REST (Fastify)          | 4.x     | Optional; used for legacy endpoints          |
| **Database ORM**   | Prisma                  | 5.x     | Type‑safe, migrations, data‑model generation |
| **Caching**        | Redis (ioredis)         | 5.x     | In‑memory cache, rate‑limit store            |
| **Messaging**      | RabbitMQ (amqplib)      | 0.8.x   | Queue for events (Order → Notification)      |
| **Authentication** | Keycloak OIDC           | 24.x    | JWT validation, role‑based access            |
| **Logging**        | Winston + DailyRotate   | 3.x     | Structured logs to Loki                      |
| **Tracing**        | OpenTelemetry           | 1.x     | Export to Tempo                              |
| **Testing**        | Jest                    | 29.x    | Unit + integration                           |
| **CI**             | GitHub Actions          | —       | Code‑cov, E2E via Cypress                    |

## 2.3 Micro‑service Patterns

| Pattern               | Description                                         | Example                                     |
| --------------------- | --------------------------------------------------- | ------------------------------------------- |
| **Service Discovery** | Static via Helm + K8s Service                       | `http://user-service:3000`                  |
| **API Composition**   | GraphQL Gateway (`@nestjs/apollo` + `graphql-mesh`) | Single endpoint for UI                      |
| **Event Sourcing**    | Domain events in RabbitMQ                           | `OrderCreatedEvent` triggers `EmailService` |
| **CQRS**              | Read‑model for Order analytics                      | `orders_read` view in PostgreSQL            |
| **Bulk‑head**         | `p-limit` + queue for external API calls            | Stripe webhook retries                      |

## 2.4 Security

| Layer                | Measures                                      |
| -------------------- | --------------------------------------------- |
| **Transport**        | TLS 1.3 via Ingress + cert-manager            |
| **Auth**             | Keycloak OIDC, PKCE for mobile                |
| **Authorization**    | Guard + Roles (`@Roles('ADMIN')`)             |
| **Secrets**          | HashiCorp Vault + K8s Secrets Store CSI       |
| **Rate‑Limiting**    | Redis‑backed `express-rate-limit`             |
| **Input Validation** | `class-validator` + `class-transformer`       |
| **OpenAPI**          | Auto‑generated docs, secured via OAuth2 flows |

## 2.5 Deployment & Scaling

- **Container** – Dockerfile (multi‑stage, `dist` folder).
- **Service** – Helm chart with autoscaling (`HPA`) based on CPU & custom metrics (`Prometheus`).
- **Rollout** – Canary deployments (`--revision=1`), automated rollback on health‑check failures.

## 2.6 Observability

| Tool             | Role                      | Export                             |
| ---------------- | ------------------------- | ---------------------------------- |
| **Prometheus**   | Metrics (uptime, latency) | `@nestjs/terminus` + `prom-client` |
| **Grafana**      | Dashboards                | Prometheus + Loki + Tempo          |
| **Loki**         | Logs                      | Winston + `logstash` exporter      |
| **Tempo**        | Traces                    | OpenTelemetry SDK                  |
| **Jaeger**       | Optional peer tracing     | In‑cluster deployment              |
| **Alertmanager** | Alerts                    | Slack, PagerDuty                   |

## 2.7 Development Workflow

```bash
# Local dev
docker-compose up -d
# Spin up a service
cd apps/auth
npm run start:dev

# Generate Prisma client
npm run prisma:generate

# Run migrations
npm run prisma:migrate

# Test
npm run test:watch
```

## 2.8 Code Samples

### `order.service.ts`

```ts
@Injectable()
export class OrderService {
    constructor(
        @Inject("ORDER_REPOSITORY") private readonly repo: OrderRepository,
        private readonly eventBus: EventBus,
    ) {}

    async createOrder(dto: CreateOrderDto): Promise<Order> {
        const order = await this.repo.create(dto);
        await this.eventBus.publish(
            new OrderCreatedEvent(order.id, dto.userId),
        );
        return order;
    }
}
```
