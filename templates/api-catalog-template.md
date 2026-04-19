# {Service Name} — API Catalog

> **Service Description**: {One-paragraph description of this service's responsibilities}

## Service Info

| Property | Value |
|----------|-------|
| **Service Name** | `{spring.application.name}` |
| **Base URL** | `{base-url}` |
| **Port** | `{server.port}` |
| **Context Path** | `{server.servlet.context-path}` |
| **API Version** | {v1, v2, etc.} |
| **Authentication** | {JWT / OAuth2 / API Key / None} |

---

## Endpoints Summary

| # | Method | Path | Description | Auth Required |
|---|--------|------|-------------|---------------|
| 1 | `GET` | `/api/v1/resource` | {description} | Yes/No |
| 2 | `POST` | `/api/v1/resource` | {description} | Yes/No |
| 3 | `PUT` | `/api/v1/resource/{id}` | {description} | Yes/No |
| 4 | `DELETE` | `/api/v1/resource/{id}` | {description} | Yes/No |

---

## REST API Endpoints

---

### 1. `{METHOD} {path}`

> {Brief description of what this endpoint does}

**Controller**: `{ControllerClassName.methodName()}`  
**Service Layer**: `{ServiceClassName.methodName()}`

#### Request

**Headers:**

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | Bearer JWT token |
| `Content-Type` | Yes | `application/json` |

**Path Variables:**

| Variable | Type | Description |
|----------|------|-------------|
| `{id}` | `Long` | Resource identifier |

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `page` | `int` | No | `0` | Page number |
| `size` | `int` | No | `20` | Page size |
| `sort` | `String` | No | `createdAt,desc` | Sort criteria |

**Request Body:**

```json
{
  "field1": "string",
  "field2": 0,
  "field3": true,
  "nestedObject": {
    "innerField1": "string",
    "innerField2": ["item1", "item2"]
  }
}
```

**Validation Rules:**

| Field Path | Type | Constraints | Description |
|------------|------|-------------|-------------|
| `field1` | `String` | `@NotBlank`, `@Size(max=255)` | {description} |
| `field2` | `Integer` | `@NotNull`, `@Min(0)`, `@Max(999999)` | {description} |
| `field3` | `Boolean` | `@NotNull` | {description} |
| `nestedObject` | `Object` | `@NotNull`, `@Valid` | {description} |
| `nestedObject.innerField1` | `String` | `@NotBlank` | {description} |
| `nestedObject.innerField2` | `List<String>` | `@NotEmpty`, `@Size(min=1, max=10)` | {description} |

**Custom Validation:**

| Validator Class | Target | Rule Description |
|----------------|--------|-----------------|
| `{CustomValidator}` | `{field or class}` | {Detailed description of the custom validation logic from isValid() method} |

#### Response

**Success (200 OK):**

```json
{
  "id": 1,
  "field1": "value",
  "field2": 100,
  "status": "ACTIVE",
  "createdAt": "2024-01-01T00:00:00Z",
  "updatedAt": "2024-01-01T00:00:00Z"
}
```

**Error Responses:**

| Status | Error Code | Message | When |
|--------|-----------|---------|------|
| `400` | `VALIDATION_ERROR` | Field-specific messages | Request validation fails |
| `401` | `UNAUTHORIZED` | Invalid or missing token | Authentication fails |
| `403` | `FORBIDDEN` | Insufficient permissions | Authorization fails |
| `404` | `NOT_FOUND` | Resource not found | Entity doesn't exist |
| `409` | `CONFLICT` | Resource already exists | Duplicate key |
| `500` | `INTERNAL_ERROR` | Internal server error | Unexpected exception |

---

### 2. `{METHOD} {path}`

{... repeat structure for each endpoint ...}

---

## SOAP Endpoints

> *Include this section only if the service exposes SOAP APIs*

---

### SOAP Operation: `{operationName}`

**WSDL**: `{wsdl-location}`  
**Namespace**: `{namespace-uri}`

**Request (XML):**
```xml
<{requestElementName} xmlns="{namespace}">
  <field1>string</field1>
  <field2>integer</field2>
</{requestElementName}>
```

**Response (XML):**
```xml
<{responseElementName} xmlns="{namespace}">
  <resultCode>string</resultCode>
  <data>
    <item>string</item>
  </data>
</{responseElementName}>
```

**Validation Rules:**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `field1` | `String` | Required, maxLength=100 | {description} |

---

## GraphQL Operations

> *Include this section only if the service exposes GraphQL APIs*

---

### Query: `{queryName}`

**Resolver**: `{ResolverClassName.methodName()}`

**Schema:**
```graphql
type Query {
  queryName(input: InputType!): ResponseType!
}

input InputType {
  field1: String!
  field2: Int
}

type ResponseType {
  id: ID!
  name: String!
  items: [ItemType!]!
}
```

**Validation Rules:**

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `input.field1` | `String!` | Required, max 255 chars | {description} |

---

## Common Models

### {ModelName}

> Used in: {list of endpoints using this model}

```java
public class ModelName {
    private Long id;
    private String name;
    private StatusEnum status;
    // ...
}
```

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `id` | `Long` | No | Unique identifier |
| `name` | `String` | No | Display name |
| `status` | `StatusEnum` | No | Current status |

### Enums

#### `{EnumName}`

| Value | Description |
|-------|-------------|
| `VALUE_1` | {description} |
| `VALUE_2` | {description} |

---

## Error Handling

### Global Exception Handler

**Class**: `{GlobalExceptionHandlerClass}`

| Exception | HTTP Status | Error Code | Default Message |
|-----------|-------------|------------|-----------------|
| `{ExceptionClass}` | `{status}` | `{code}` | `{message}` |
| `MethodArgumentNotValidException` | `400` | `VALIDATION_ERROR` | Field-level messages |
| `EntityNotFoundException` | `404` | `NOT_FOUND` | `{entity} not found` |

### Error Response Format

```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "status": 400,
  "error": "VALIDATION_ERROR",
  "message": "Validation failed",
  "details": [
    {
      "field": "field1",
      "message": "must not be blank",
      "rejectedValue": null
    }
  ],
  "path": "/api/v1/resource"
}
```

---

## Notes

- {Any important notes about the API}
- {Rate limiting, throttling information}
- {Deprecation notices}
