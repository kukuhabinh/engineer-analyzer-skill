# {Flow Name}

> **Business Purpose**: {One-paragraph description of what this flow accomplishes from a business perspective}

## Overview

| Property | Value |
|----------|-------|
| **Trigger** | {What initiates this flow: API call / Scheduled job / Message event} |
| **Entry Point** | {Service name and endpoint, e.g., `Order Service: POST /api/v1/orders`} |
| **Services Involved** | {Comma-separated list of services} |
| **Databases Affected** | {Comma-separated list of databases and tables} |
| **Message Topics** | {Comma-separated list of Kafka topics / RabbitMQ queues} |
| **Estimated Complexity** | {Low / Medium / High} |

---

## Activity Diagram

```mermaid
flowchart TD
    subgraph SVC1["Service Name 1"]
        A[Action description] --> B{Decision point}
        B -->|Condition 1| C[Action if condition 1]
        B -->|Condition 2| D[Action if condition 2]
    end

    subgraph DB1["Service 1 DB"]
        C --> E[(DB operation: table_name)]
    end

    subgraph SVC2["Service Name 2"]
        E -.->|Kafka: topic.name| F[Consume event]
        F --> G[Process business logic]
    end

    subgraph DB2["Service 2 DB"]
        G --> H[(DB operation: table_name)]
    end

    style SVC1 fill:#7B68EE,color:#fff
    style DB1 fill:#2E8B57,color:#fff
    style SVC2 fill:#E8912D,color:#fff
    style DB2 fill:#2E8B57,color:#fff
```

---

## Step-by-Step Description

### Step 1: {Action Name}
- **Service**: {Service Name}
- **Component**: `{ClassName.methodName()}`
- **Action**: {Detailed description of what happens}
- **Input**: {What data comes in}
- **Output**: {What data goes out}

### Step 2: {Action Name}
- **Service**: {Service Name}
- **Component**: `{ClassName.methodName()}`
- **Action**: {Detailed description}
- **Input**: {Input data}
- **Output**: {Output data}

{... repeat for all steps ...}

---

## APIs Involved

### API 1: `{HTTP_METHOD} {path}`

**Service**: {Service Name}

**Request:**

| Parameter | Location | Type | Required | Validation | Description |
|-----------|----------|------|----------|------------|-------------|
| {param}   | {path/query/body/header} | {type} | {yes/no} | {rules} | {description} |

<details>
<summary>Request Body Schema</summary>

```json
{
  "field1": "string",
  "field2": 0,
  "nestedObject": {
    "innerField": "string"
  }
}
```
</details>

**Validation Rules:**

| Field | Annotation | Rule | Error Message |
|-------|-----------|------|---------------|
| `field1` | `@NotBlank` | Must not be blank | {message} |
| `field1` | `@Size(max=100)` | Max 100 characters | {message} |
| `field2` | `@Min(0)` | Must be >= 0 | {message} |

**Response:**

| Status Code | Description | Body |
|-------------|-------------|------|
| `200 OK` | Success | `{ResponseDTO}` |
| `400 Bad Request` | Validation failed | `{ErrorResponse}` |
| `404 Not Found` | Resource not found | `{ErrorResponse}` |
| `500 Internal Server Error` | Server error | `{ErrorResponse}` |

<details>
<summary>Success Response Schema</summary>

```json
{
  "id": "string",
  "status": "string",
  "createdAt": "2024-01-01T00:00:00Z"
}
```
</details>

---

### API 2: `{HTTP_METHOD} {path}`

{... repeat for all APIs ...}

---

## Message Topics Involved

### Topic: `{topic.name}`

| Property | Value |
|----------|-------|
| **Broker** | Kafka / RabbitMQ |
| **Producer** | {Service Name} — `{ProducerClass.method()}` |
| **Consumer** | {Service Name} — `{ConsumerClass.method()}` |
| **Consumer Group** | {group-id} |
| **Message Type** | `{JavaClassName}` |
| **Serialization** | JSON / Avro / Protobuf |

<details>
<summary>Message Schema</summary>

```json
{
  "eventType": "ORDER_CREATED",
  "timestamp": "2024-01-01T00:00:00Z",
  "payload": {
    "orderId": "string",
    "amount": 0.00
  }
}
```
</details>

---

## Database Operations

| Step | Service | Operation | Table/Collection | Description |
|------|---------|-----------|-----------------|-------------|
| {#} | {Service} | INSERT/UPDATE/SELECT/DELETE | `{table_name}` | {description} |

---

## Error Handling

### Error Path 1: {Error Scenario Name}

- **Trigger**: {What causes this error}
- **Detection Point**: Step {#} — `{ClassName.methodName()}`
- **Error Type**: `{ExceptionClass}`
- **HTTP Status**: {status code}
- **Error Response**:
```json
{
  "error": "ERROR_CODE",
  "message": "Human readable message"
}
```
- **Compensation**: {Any rollback or compensating transaction, or "None"}
- **Retry**: {Retry configuration if applicable, or "None"}

### Error Path 2: {Error Scenario Name}

{... repeat for all error paths ...}

---

## Data Flow Summary

```
{Input Data} 
  → [Service 1] Transform to {Entity/DTO} 
  → [DB 1] Persist 
  → [Kafka: topic] Publish event 
  → [Service 2] Consume & process 
  → [DB 2] Persist 
  → {Output/Response}
```

---

## Notes & Assumptions

- {Any assumptions made during analysis}
- {Known limitations or areas requiring further investigation}
- {Links to related flows}
