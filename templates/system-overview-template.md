# System Overview

> **System Description**: {High-level description of the entire system, its business domain, and what it accomplishes}
>
> **Analysis Date**: {YYYY-MM-DD}
> **Total Services**: {count}
> **Total Databases**: {count}
> **Total E2E Flows Identified**: {count}

---

## System Architecture Diagram

```mermaid
flowchart LR
    subgraph EXT["External Clients"]
        WEB[Web Application]
        MOB[Mobile App]
        TPP[Third-Party Partners]
    end

    subgraph GW["API Gateway"]
        APIGW[API Gateway Service]
    end

    subgraph CORE["Core Services"]
        SVC1[Service 1]
        SVC2[Service 2]
        SVC3[Service 3]
    end

    subgraph MSG["Message Broker"]
        KAFKA[Kafka Cluster]
    end

    subgraph DATA["Data Stores"]
        DB1[(Service 1 DB)]
        DB2[(Service 2 DB)]
        DB3[(Service 3 DB)]
    end

    WEB --> APIGW
    MOB --> APIGW
    TPP --> APIGW

    APIGW --> SVC1
    APIGW --> SVC2

    SVC1 --> DB1
    SVC1 -.->|publish| KAFKA
    KAFKA -.->|consume| SVC2
    SVC2 --> DB2
    SVC2 --> SVC3
    SVC3 --> DB3

    style EXT fill:#6C757D,color:#fff
    style GW fill:#4A90D9,color:#fff
    style CORE fill:#7B68EE,color:#fff
    style MSG fill:#DC143C,color:#fff
    style DATA fill:#2E8B57,color:#fff
```

---

## Service Catalog

| # | Service Name | Description | Port | Tech Stack | Database | Status |
|---|-------------|-------------|------|------------|----------|--------|
| 1 | `{service-name}` | {description} | `{port}` | {Spring Boot X.X, Java XX} | {PostgreSQL / MySQL / MongoDB} | Active |
| 2 | `{service-name}` | {description} | `{port}` | {tech stack} | {db type} | Active |

### Detailed Service Descriptions

#### 1. {Service Name}

- **Artifact ID**: `{artifactId}`
- **Spring Boot Version**: `{version}`
- **Java Version**: `{version}`
- **Description**: {Detailed description of the service's responsibilities and domain}
- **Key Dependencies**:
  - `{dependency-1}` — {purpose}
  - `{dependency-2}` — {purpose}
- **API Documentation**: [API Catalog](./api/01-service-name-api.md)

#### 2. {Service Name}

{... repeat for each service ...}

---

## Database Catalog

| # | Database Name | Type | Service Owner | Key Tables/Collections | Description |
|---|--------------|------|---------------|----------------------|-------------|
| 1 | `{db_name}` | PostgreSQL | {Service Name} | `table1`, `table2` | {description} |
| 2 | `{db_name}` | MongoDB | {Service Name} | `collection1` | {description} |

### Entity Relationship Overview

#### {Service Name} Database

```mermaid
erDiagram
    TABLE_A ||--o{ TABLE_B : "has many"
    TABLE_A {
        bigint id PK
        varchar name
        timestamp created_at
    }
    TABLE_B {
        bigint id PK
        bigint table_a_id FK
        varchar status
        decimal amount
    }
    TABLE_B ||--|| TABLE_C : "belongs to"
    TABLE_C {
        bigint id PK
        varchar type
    }
```

{... repeat for each service's database ...}

---

## Message Broker Catalog

### Kafka Topics

| # | Topic Name | Producer(s) | Consumer(s) | Message Type | Partitions | Description |
|---|-----------|-------------|-------------|-------------|------------|-------------|
| 1 | `{topic.name}` | {Service A} | {Service B, Service C} | `{EventClass}` | {count} | {description} |
| 2 | `{topic.name}` | {Service B} | {Service D} | `{EventClass}` | {count} | {description} |

### RabbitMQ Exchanges & Queues

| # | Exchange | Type | Queue | Routing Key | Producer(s) | Consumer(s) | Description |
|---|---------|------|-------|-------------|-------------|-------------|-------------|
| 1 | `{exchange}` | {direct/topic/fanout} | `{queue}` | `{key}` | {Service} | {Service} | {description} |

### Message Flow Diagram

```mermaid
flowchart LR
    subgraph Producers
        PA[Service A]
        PB[Service B]
    end

    subgraph Kafka["Kafka Topics"]
        T1[topic.1]
        T2[topic.2]
    end

    subgraph Consumers
        CA[Service C]
        CB[Service D]
    end

    PA -->|produce| T1
    PB -->|produce| T2
    T1 -->|consume| CA
    T1 -->|consume| CB
    T2 -->|consume| CA

    style Kafka fill:#DC143C,color:#fff
```

---

## Inter-Service Communication Map

| # | Source Service | Target Service | Method | Endpoint / Topic | Purpose |
|---|--------------|----------------|--------|-----------------|---------|
| 1 | {Service A} | {Service B} | REST (Feign) | `GET /api/v1/resource/{id}` | {purpose} |
| 2 | {Service A} | {Service C} | Kafka | `topic.name` | {purpose} |
| 3 | {Service B} | {Service D} | SOAP | `operationName` | {purpose} |
| 4 | {Service C} | {Service E} | GraphQL | `query queryName` | {purpose} |
| 5 | {Service D} | {Service A} | RabbitMQ | `exchange → queue` | {purpose} |

---

## E2E Flows Index

| # | Flow Name | Trigger | Services Involved | Complexity | Document |
|---|-----------|---------|-------------------|------------|----------|
| 1 | {Flow Name} | {API / Schedule / Event} | {A → B → C} | {Low/Med/High} | [Link](./flows/01-flow-name.md) |
| 2 | {Flow Name} | {trigger} | {services} | {complexity} | [Link](./flows/02-flow-name.md) |

---

## Cross-Cutting Concerns

### Authentication & Authorization

- **Mechanism**: {JWT / OAuth2 / API Key}
- **Identity Provider**: {Keycloak / Auth0 / Custom}
- **Token Validation**: {Where and how tokens are validated}
- **Role-Based Access**: {Description of roles and permissions}

### Logging & Monitoring

- **Logging Framework**: {Logback / Log4j2}
- **Correlation ID**: {How requests are traced across services, e.g., MDC, Sleuth}
- **Monitoring**: {Prometheus / Grafana / ELK}

### Error Handling Patterns

- **Global Exception Handler**: {How errors are handled consistently}
- **Retry Strategy**: {Spring Retry / Resilience4j configuration}
- **Circuit Breaker**: {If used, which library and fallback strategy}
- **Dead Letter Queue**: {DLQ configuration for failed messages}

---

## Configuration Notes

### Environment-Specific Properties

| Property | Description | Example Value |
|----------|-------------|---------------|
| `{property.name}` | {description} | `{value}` |

### Feature Flags

| Flag | Description | Default |
|------|-------------|---------|
| `{flag.name}` | {description} | `{true/false}` |

---

## Appendix

### Glossary

| Term | Definition |
|------|-----------|
| {term} | {definition} |

### References

- {Link to source repositories}
- {Link to Confluence/Wiki pages}
- {Link to external API documentation}
