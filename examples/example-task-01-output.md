# Example Output — E-Commerce Order Placement Flow

> This is an **example output** demonstrating the expected format and quality when the Java Code Analyzer skill processes a microservice-based e-commerce system.

---

# System Overview

> **System Description**: An e-commerce platform built with Spring Boot microservices handling order management, payment processing, and inventory management. Services communicate via REST APIs (Feign) and Kafka event streaming.
>
> **Analysis Date**: 2024-03-15
> **Total Services**: 3
> **Total Databases**: 3
> **Total E2E Flows Identified**: 4

---

## System Architecture Diagram

```mermaid
flowchart LR
    subgraph EXT["External Clients"]
        WEB[Web Application]
        MOB[Mobile App]
    end

    subgraph GW["API Gateway"]
        APIGW[Spring Cloud Gateway :8080]
    end

    subgraph CORE["Core Services"]
        OS[Order Service :8081]
        PS[Payment Service :8082]
        IS[Inventory Service :8083]
    end

    subgraph MSG["Kafka Cluster"]
        T1[order.created]
        T2[payment.completed]
        T3[inventory.reserved]
    end

    subgraph DATA["Data Stores"]
        ODB[(Order DB - PostgreSQL)]
        PDB[(Payment DB - PostgreSQL)]
        IDB[(Inventory DB - PostgreSQL)]
    end

    WEB --> APIGW
    MOB --> APIGW

    APIGW --> OS
    APIGW --> PS
    APIGW --> IS

    OS --> ODB
    OS -->|produce| T1
    PS --> PDB
    PS -->|produce| T2
    IS --> IDB
    IS -->|produce| T3

    T1 -->|consume| PS
    T1 -->|consume| IS
    T2 -->|consume| OS
    T3 -->|consume| OS

    style EXT fill:#6C757D,color:#fff
    style GW fill:#4A90D9,color:#fff
    style CORE fill:#7B68EE,color:#fff
    style MSG fill:#DC143C,color:#fff
    style DATA fill:#2E8B57,color:#fff
```

---

## Service Catalog

| # | Service Name | Description | Port | Tech Stack | Database |
|---|-------------|-------------|------|------------|----------|
| 1 | `order-service` | Manages customer orders, order lifecycle, and orchestrates the order flow | `8081` | Spring Boot 3.2, Java 21 | PostgreSQL 15 |
| 2 | `payment-service` | Handles payment processing, refunds, and payment status tracking | `8082` | Spring Boot 3.2, Java 21 | PostgreSQL 15 |
| 3 | `inventory-service` | Manages product stock levels, reservations, and inventory adjustments | `8083` | Spring Boot 3.2, Java 21 | PostgreSQL 15 |

---

# Flow: Order Placement

> **Business Purpose**: Allows a customer to place a new order. The system validates the order, persists it, triggers payment processing and inventory reservation in parallel via events, and updates the order status based on downstream results.

## Overview

| Property | Value |
|----------|-------|
| **Trigger** | REST API Call |
| **Entry Point** | `Order Service: POST /api/v1/orders` |
| **Services Involved** | Order Service, Payment Service, Inventory Service |
| **Databases Affected** | order_db (orders, order_items), payment_db (payments), inventory_db (stock_reservations) |
| **Message Topics** | `order.created`, `payment.completed`, `inventory.reserved` |
| **Estimated Complexity** | High |

---

## Activity Diagram

```mermaid
flowchart TD
    subgraph OS["Order Service"]
        A["Receive POST /api/v1/orders"] --> B{"Validate CreateOrderRequest\n(@Valid)"}
        B -->|"Invalid:\nmissing fields,\ninvalid quantities"| C["Return 400:\nValidation error details"]
        B -->|Valid| D["Map CreateOrderRequest\nto Order entity"]
        D --> E["Calculate order total\n(unit_price × quantity per item)"]
        E --> F["Set status = PENDING"]
    end

    subgraph ODB["Order DB (PostgreSQL)"]
        F --> G[("INSERT INTO orders\n(id, customer_id, total, status)")]
        G --> H[("INSERT INTO order_items\n(order_id, product_id, qty, price)\nfor each item")]
    end

    subgraph OS2["Order Service"]
        H --> I["Build OrderCreatedEvent\nfrom saved Order entity"]
        I --> J["Publish to Kafka:\norder.created topic"]
        J --> K["Return 201:\nOrderResponse with order ID"]
    end

    subgraph PS["Payment Service"]
        J -.->|"Kafka: order.created\n(group: payment-group)"| L["Consume OrderCreatedEvent"]
        L --> M["Create Payment record\nstatus = PROCESSING"]
    end

    subgraph PDB["Payment DB (PostgreSQL)"]
        M --> N[("INSERT INTO payments\n(id, order_id, amount, status)")]
    end

    subgraph PS2["Payment Service"]
        N --> O{"Call external payment\ngateway API"}
        O -->|Success| P["Update payment\nstatus = COMPLETED"]
        O -->|Failure| Q["Update payment\nstatus = FAILED"]
        P --> R["Publish to Kafka:\npayment.completed"]
        Q --> S["Publish to Kafka:\npayment.failed"]
    end

    subgraph IS["Inventory Service"]
        J -.->|"Kafka: order.created\n(group: inventory-group)"| T["Consume OrderCreatedEvent"]
        T --> U{"Check stock availability\nfor each product"}
        U -->|"Insufficient\nstock"| V["Publish to Kafka:\ninventory.reservation.failed"]
        U -->|"Sufficient\nstock"| W["Reserve stock:\ndecrease available_qty"]
    end

    subgraph IDB["Inventory DB (PostgreSQL)"]
        W --> X[("UPDATE products\nSET available_qty = available_qty - order_qty\nWHERE product_id = ?")]
        X --> Y[("INSERT INTO stock_reservations\n(id, order_id, product_id, qty)")]
    end

    subgraph IS2["Inventory Service"]
        Y --> Z["Publish to Kafka:\ninventory.reserved"]
    end

    subgraph OS3["Order Service"]
        R -.->|"Kafka: payment.completed"| AA["Consume PaymentCompletedEvent"]
        AA --> AB["Update order:\npayment_status = PAID"]
        Z -.->|"Kafka: inventory.reserved"| AC["Consume InventoryReservedEvent"]
        AC --> AD["Update order:\ninventory_status = RESERVED"]
        AD --> AE{"Both payment PAID\nand inventory RESERVED?"}
        AE -->|Yes| AF["Update order\nstatus = CONFIRMED"]
        AE -->|No| AG["Keep order\nstatus = PENDING"]
    end

    subgraph ODB2["Order DB (PostgreSQL)"]
        AF --> AH[("UPDATE orders\nSET status = 'CONFIRMED'\nWHERE id = ?")]
    end

    style OS fill:#7B68EE,color:#fff
    style OS2 fill:#7B68EE,color:#fff
    style OS3 fill:#7B68EE,color:#fff
    style ODB fill:#2E8B57,color:#fff
    style ODB2 fill:#2E8B57,color:#fff
    style PS fill:#E8912D,color:#fff
    style PS2 fill:#E8912D,color:#fff
    style PDB fill:#2E8B57,color:#fff
    style IS fill:#4A90D9,color:#fff
    style IS2 fill:#4A90D9,color:#fff
    style IDB fill:#2E8B57,color:#fff
```

---

## Step-by-Step Description

### Step 1: Receive Order Request
- **Service**: Order Service
- **Component**: `OrderController.createOrder()`
- **Action**: Receives HTTP POST request with `CreateOrderRequest` body
- **Input**: `CreateOrderRequest` JSON payload
- **Output**: Passes validated request to service layer

### Step 2: Validate Request
- **Service**: Order Service
- **Component**: Spring Validation Framework (`@Valid` on `@RequestBody`)
- **Action**: Validates all fields in `CreateOrderRequest` using Bean Validation annotations
- **Input**: `CreateOrderRequest`
- **Output**: Validated DTO or `MethodArgumentNotValidException` (400 response)

### Step 3: Create Order Entity
- **Service**: Order Service
- **Component**: `OrderService.createOrder()`
- **Action**: Maps DTO to `Order` entity, calculates total price, sets initial status to `PENDING`
- **Input**: Validated `CreateOrderRequest`
- **Output**: `Order` entity ready for persistence

### Step 4: Persist Order
- **Service**: Order Service
- **Component**: `OrderRepository.save()`, `OrderItemRepository.saveAll()`
- **Action**: Inserts order and order items into database within a `@Transactional` boundary
- **Input**: `Order` entity with `List<OrderItem>`
- **Output**: Persisted `Order` with generated ID

### Step 5: Publish Order Created Event
- **Service**: Order Service
- **Component**: `OrderEventPublisher.publishOrderCreated()`
- **Action**: Publishes `OrderCreatedEvent` to Kafka topic `order.created`
- **Input**: Saved `Order` entity
- **Output**: Kafka message with order details

### Step 6: Process Payment (Async)
- **Service**: Payment Service
- **Component**: `OrderCreatedEventListener.handleOrderCreated()`
- **Action**: Consumes `order.created` event, creates payment record, calls external payment gateway
- **Input**: `OrderCreatedEvent` from Kafka
- **Output**: `PaymentCompletedEvent` or `PaymentFailedEvent` published to Kafka

### Step 7: Reserve Inventory (Async)
- **Service**: Inventory Service
- **Component**: `OrderCreatedEventListener.handleOrderCreated()`
- **Action**: Consumes `order.created` event, checks stock availability, reserves stock
- **Input**: `OrderCreatedEvent` from Kafka
- **Output**: `InventoryReservedEvent` or `InventoryReservationFailedEvent` published to Kafka

### Step 8: Confirm Order (Async)
- **Service**: Order Service
- **Component**: `PaymentEventListener.handlePaymentCompleted()`, `InventoryEventListener.handleInventoryReserved()`
- **Action**: Consumes both payment and inventory events, updates order status to `CONFIRMED` when both succeed
- **Input**: `PaymentCompletedEvent`, `InventoryReservedEvent`
- **Output**: Updated order status in database

---

## APIs Involved

### API 1: `POST /api/v1/orders`

**Service**: Order Service

**Request:**

| Parameter | Location | Type | Required | Validation | Description |
|-----------|----------|------|----------|------------|-------------|
| `Authorization` | header | `String` | Yes | Must be valid JWT | Bearer token |
| `body` | body | `CreateOrderRequest` | Yes | `@Valid` | Order details |

**Validation Rules:**

| Field | Annotation | Rule | Error Message |
|-------|-----------|------|---------------|
| `customerId` | `@NotNull` | Must not be null | "Customer ID is required" |
| `customerId` | `@Positive` | Must be > 0 | "Customer ID must be positive" |
| `items` | `@NotEmpty` | Must have at least 1 item | "Order must contain at least one item" |
| `items` | `@Size(max=50)` | Max 50 items per order | "Order cannot contain more than 50 items" |
| `items` | `@Valid` | Validate each item | — |
| `items[].productId` | `@NotNull` | Must not be null | "Product ID is required" |
| `items[].quantity` | `@NotNull` | Must not be null | "Quantity is required" |
| `items[].quantity` | `@Min(1)` | Must be >= 1 | "Quantity must be at least 1" |
| `items[].quantity` | `@Max(9999)` | Must be <= 9999 | "Quantity cannot exceed 9999" |
| `shippingAddress` | `@NotNull` | Must not be null | "Shipping address is required" |
| `shippingAddress` | `@Valid` | Validate nested object | — |
| `shippingAddress.street` | `@NotBlank` | Must not be blank | "Street is required" |
| `shippingAddress.street` | `@Size(max=255)` | Max 255 characters | "Street too long" |
| `shippingAddress.city` | `@NotBlank` | Must not be blank | "City is required" |
| `shippingAddress.zipCode` | `@Pattern(regexp="\\d{5}")` | Must be 5 digits | "Invalid zip code format" |

**Custom Validation:**

| Validator Class | Target | Rule Description |
|----------------|--------|-----------------|
| `NoDuplicateProductsValidator` | `CreateOrderRequest` | Ensures no duplicate `productId` values in the items list. Iterates through all items and checks for uniqueness using a HashSet. |

**Response:**

| Status Code | Description | Body |
|-------------|-------------|------|
| `201 Created` | Order created successfully | `OrderResponse` |
| `400 Bad Request` | Validation failed | `ErrorResponse` with field errors |
| `401 Unauthorized` | Invalid token | `ErrorResponse` |
| `500 Internal Server Error` | Server error | `ErrorResponse` |

**Success Response (201):**
```json
{
  "orderId": "550e8400-e29b-41d4-a716-446655440000",
  "customerId": 12345,
  "status": "PENDING",
  "totalAmount": 299.97,
  "items": [
    {
      "productId": 1001,
      "productName": "Wireless Mouse",
      "quantity": 3,
      "unitPrice": 99.99,
      "subtotal": 299.97
    }
  ],
  "shippingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "zipCode": "94102"
  },
  "createdAt": "2024-03-15T10:30:00Z"
}
```

---

## Message Topics Involved

### Topic: `order.created`

| Property | Value |
|----------|-------|
| **Broker** | Kafka |
| **Producer** | Order Service — `OrderEventPublisher.publishOrderCreated()` |
| **Consumers** | Payment Service — `OrderCreatedEventListener.handleOrderCreated()`, Inventory Service — `OrderCreatedEventListener.handleOrderCreated()` |
| **Consumer Groups** | `payment-group`, `inventory-group` |
| **Message Type** | `OrderCreatedEvent` |
| **Serialization** | JSON (Jackson) |

**Message Schema:**
```json
{
  "eventId": "uuid",
  "eventType": "ORDER_CREATED",
  "timestamp": "2024-03-15T10:30:00Z",
  "payload": {
    "orderId": "uuid",
    "customerId": 12345,
    "totalAmount": 299.97,
    "items": [
      {
        "productId": 1001,
        "quantity": 3,
        "unitPrice": 99.99
      }
    ]
  }
}
```

### Topic: `payment.completed`

| Property | Value |
|----------|-------|
| **Broker** | Kafka |
| **Producer** | Payment Service — `PaymentEventPublisher.publishPaymentCompleted()` |
| **Consumer** | Order Service — `PaymentEventListener.handlePaymentCompleted()` |
| **Consumer Group** | `order-payment-group` |
| **Message Type** | `PaymentCompletedEvent` |
| **Serialization** | JSON (Jackson) |

### Topic: `inventory.reserved`

| Property | Value |
|----------|-------|
| **Broker** | Kafka |
| **Producer** | Inventory Service — `InventoryEventPublisher.publishInventoryReserved()` |
| **Consumer** | Order Service — `InventoryEventListener.handleInventoryReserved()` |
| **Consumer Group** | `order-inventory-group` |
| **Message Type** | `InventoryReservedEvent` |
| **Serialization** | JSON (Jackson) |

---

## Database Operations

| Step | Service | Operation | Table | Description |
|------|---------|-----------|-------|-------------|
| 4a | Order Service | INSERT | `orders` | Insert new order record with PENDING status |
| 4b | Order Service | INSERT | `order_items` | Insert order line items (batch) |
| 6a | Payment Service | INSERT | `payments` | Create payment record with PROCESSING status |
| 6b | Payment Service | UPDATE | `payments` | Update payment status to COMPLETED/FAILED |
| 7a | Inventory Service | UPDATE | `products` | Decrease `available_qty` for each product |
| 7b | Inventory Service | INSERT | `stock_reservations` | Create reservation record |
| 8 | Order Service | UPDATE | `orders` | Update order status to CONFIRMED |

---

## Error Handling

### Error Path 1: Validation Failure

- **Trigger**: Invalid `CreateOrderRequest` (missing required fields, invalid values)
- **Detection Point**: Step 2 — Spring Validation Framework
- **Error Type**: `MethodArgumentNotValidException`
- **HTTP Status**: 400 Bad Request
- **Error Response**:
```json
{
  "timestamp": "2024-03-15T10:30:00Z",
  "status": 400,
  "error": "VALIDATION_ERROR",
  "message": "Validation failed",
  "details": [
    {"field": "items[0].quantity", "message": "Quantity must be at least 1", "rejectedValue": 0}
  ]
}
```
- **Compensation**: None (order not created)

### Error Path 2: Payment Failure

- **Trigger**: External payment gateway rejects the payment
- **Detection Point**: Step 6 — `PaymentService.processPayment()`
- **Error Type**: `PaymentGatewayException`
- **Compensation**: Payment Service publishes `payment.failed` event → Order Service updates order status to `PAYMENT_FAILED` → Inventory Service releases reserved stock
- **Retry**: 3 retries with exponential backoff (1s, 2s, 4s) before marking as failed

### Error Path 3: Insufficient Inventory

- **Trigger**: Requested quantity exceeds available stock
- **Detection Point**: Step 7 — `InventoryService.reserveStock()`
- **Error Type**: `InsufficientStockException`
- **Compensation**: Inventory Service publishes `inventory.reservation.failed` event → Order Service updates order status to `INVENTORY_FAILED`
- **Retry**: None (stock check is deterministic at point in time)

---

## Data Flow Summary

```
CreateOrderRequest (JSON)
  → [Order Service] Validate → Map to Order entity → Calculate total
  → [Order DB] INSERT orders + order_items
  → [Kafka: order.created] Publish OrderCreatedEvent
  → (parallel)
     ├── [Payment Service] Create payment → Call gateway → [Payment DB] INSERT/UPDATE payments
     │   → [Kafka: payment.completed] Publish PaymentCompletedEvent
     └── [Inventory Service] Check stock → Reserve → [Inventory DB] UPDATE products + INSERT reservations
         → [Kafka: inventory.reserved] Publish InventoryReservedEvent
  → [Order Service] Consume both events → [Order DB] UPDATE orders.status = CONFIRMED
```
