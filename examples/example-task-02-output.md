# Example Output — Task 2: Reversed Business Analysis

> This is an **example output** demonstrating the expected format and quality when the Reversed Business Analysis task processes the Task 1 output from an e-commerce system (Order Service + Payment Service + Inventory Service).

---

# ShopEase E-Commerce Platform — Business Requirements & Functional Specification

> **Document Type**: BRD/FSD Synthesis (Reversed from Implementation)  
> **Analysis Date**: 2024-03-15  
> **Source**: Reversed from code analysis (Task 1) + 3 existing user story documents  
> **Confidence Level**: High

---

## 1. Executive Summary

**ShopEase** is a modern e-commerce platform that enables customers to browse products, place orders, and receive deliveries through a seamless digital experience. The platform handles the complete purchase lifecycle from product discovery through order fulfillment, including real-time payment processing and automated inventory management.

The system serves three primary user types: **Customers** who purchase products, **Merchants** who manage product listings and fulfill orders, and **Administrators** who oversee platform operations. The platform is built on an event-driven architecture ensuring high availability and resilient order processing, where payment and inventory operations execute in parallel for optimal performance.

Based on code analysis, the platform currently implements **4 core business flows** spanning **3 backend services**, with a mature payment integration and automated inventory management system. Cross-referencing with existing user stories reveals 2 planned features not yet implemented (product reviews and wishlist functionality).

---

## 2. Product Overview

### 2.1 Product Identity

| Property | Value |
|----------|-------|
| **Product Name** | ShopEase E-Commerce Platform |
| **Business Domain** | E-commerce / Online Retail |
| **Product Type** | B2C Marketplace Platform |
| **Core Value Proposition** | Enable customers to purchase products online with instant payment processing and reliable order fulfillment |

### 2.2 System Scope

**In Scope:**
- Product catalog browsing and search
- Shopping cart management
- Order placement and tracking
- Payment processing (credit card, debit card)
- Inventory management and stock reservation
- Order fulfillment and shipment tracking
- Customer account management

**Out of Scope:**
- Payment gateway (integrated via external API — not owned)
- Shipping/logistics carrier management (integrated via external API)
- Product content creation (managed by merchants externally)

---

## 3. Target Users & Personas

### 3.1 User Types

| # | Persona | Description | Primary Goals | Access Level |
|---|---------|-------------|---------------|-------------|
| 1 | Customer | End-user purchasing products | Browse, purchase, track orders | `ROLE_CUSTOMER` |
| 2 | Merchant | Business selling products on the platform | Manage listings, fulfill orders, view analytics | `ROLE_MERCHANT` |
| 3 | Administrator | Platform operations team | Monitor platform health, manage users, handle disputes | `ROLE_ADMIN` |

### 3.2 Persona Details

#### Persona 1: Customer

> **"As a Customer, I need ShopEase to help me find and purchase products quickly and reliably."**

- **Background**: General consumer, varying technical proficiency, mobile-first usage
- **Key Needs**: Fast product search, secure payment, reliable delivery estimates
- **Pain Points**: Unclear order status, failed payments without explanation, out-of-stock items after ordering
- **Primary Workflows**: Browse → Add to Cart → Checkout → Track Order → Receive Delivery
- **Access Scope**: Own profile, own orders, product catalog (read-only)

#### Persona 2: Merchant

> **"As a Merchant, I need ShopEase to help me sell products efficiently and manage my inventory."**

- **Background**: Small to medium business owners, moderate technical proficiency
- **Key Needs**: Easy product listing management, real-time inventory tracking, sales reporting
- **Pain Points**: Overselling due to stock delays, order fulfillment complexity
- **Primary Workflows**: List Products → Manage Inventory → Process Orders → Ship Items
- **Access Scope**: Own products, own orders, inventory management, sales dashboard

---

## 4. Product Lifecycle

### 4.1 Lifecycle Overview

The core lifecycle follows a **customer order** through the system from creation to completion.

```mermaid
stateDiagram-v2
    [*] --> PENDING : Customer places order
    PENDING --> CONFIRMED : Payment approved AND inventory reserved
    PENDING --> PAYMENT_FAILED : Payment declined
    PENDING --> INVENTORY_FAILED : Insufficient stock
    PAYMENT_FAILED --> PENDING : Customer retries payment
    PAYMENT_FAILED --> CANCELLED : Customer cancels
    INVENTORY_FAILED --> CANCELLED : Auto-cancel after 24h
    CONFIRMED --> PROCESSING : Merchant starts fulfillment
    PROCESSING --> SHIPPED : Merchant ships order
    SHIPPED --> DELIVERED : Carrier confirms delivery
    DELIVERED --> [*]
    CONFIRMED --> CANCELLED : Customer cancels before fulfillment
    CANCELLED --> [*]
    DELIVERED --> RETURN_REQUESTED : Customer initiates return
    RETURN_REQUESTED --> RETURNED : Return processed
    RETURNED --> [*]
```

### 4.2 Lifecycle Stages

| # | Stage | Description | Entry Condition | Exit Condition | Key Actors |
|---|-------|-------------|-----------------|----------------|------------|
| 1 | **Pending** | Order created, awaiting payment + inventory confirmation | Customer submits order | Payment and inventory both confirmed, OR failure | Customer, System |
| 2 | **Confirmed** | Order confirmed, ready for fulfillment | Both payment and inventory succeeded | Merchant starts processing | System |
| 3 | **Processing** | Merchant is preparing the order | Merchant acknowledges order | Merchant ships the package | Merchant |
| 4 | **Shipped** | Order is in transit | Merchant provides tracking info | Carrier confirms delivery | Merchant, Carrier |
| 5 | **Delivered** | Customer has received the order | Delivery confirmation | (Terminal state) or return initiated | Carrier, Customer |
| 6 | **Cancelled** | Order was cancelled | Payment failure / customer request / stock issue | (Terminal state) | Customer, System |

---

## 5. Business Capabilities

### 5.1 Capability Map

```mermaid
mindmap
  root(("ShopEase Platform"))
    Customer Experience
      Product Discovery
      Shopping Cart
      Checkout
      Order Tracking
    Order Management
      Order Creation
      Order Lifecycle
      Order Cancellation
      Return Processing
    Payment Processing
      Payment Initiation
      Payment Verification
      Refund Processing
    Inventory Management
      Stock Tracking
      Stock Reservation
      Stock Replenishment
    Merchant Operations
      Product Listing
      Order Fulfillment
      Sales Analytics
```

### 5.2 Capability Catalog

| # | Capability | Description | Lifecycle Stage | Personas | Priority |
|---|-----------|-------------|-----------------|----------|----------|
| 1 | Product Discovery | Search, browse, and filter products | Pre-order | Customer | Core |
| 2 | Shopping Cart | Add/remove items, adjust quantities | Pre-order | Customer | Core |
| 3 | Checkout & Payment | Process orders with real-time payment | Pending → Confirmed | Customer, System | Core |
| 4 | Inventory Reservation | Automatically reserve stock upon order | Pending → Confirmed | System | Core |
| 5 | Order Fulfillment | Merchant prepares and ships orders | Processing → Shipped | Merchant | Core |
| 6 | Order Tracking | Real-time order status updates | All stages | Customer | Core |
| 7 | Return Processing | Handle product returns and refunds | Post-delivery | Customer, Merchant | Supporting |

---

## 6. Business Flows & User Journeys

### 6.1 Flow Index

| # | Flow Name | Lifecycle Stage | Trigger | Actors | Complexity | Detail |
|---|-----------|-----------------|---------|--------|------------|--------|
| 1 | Order Placement | Pre-order → Pending → Confirmed | Customer submits order | Customer, System | High | [Detailed](./journeys/01-order-placement.md) |
| 2 | Order Cancellation | Any → Cancelled | Customer requests cancellation | Customer, System | Medium | Inline |
| 3 | Order Fulfillment | Confirmed → Shipped → Delivered | System notifies merchant | Merchant, Carrier | Medium | Inline |
| 4 | Inventory Replenishment | Background | Scheduled daily | System, Merchant | Low | Inline |

---

### 6.2 Flow: Order Placement

> **Purpose**: Enable a customer to purchase products by validating their order, processing payment, reserving inventory, and confirming the order — all within a single seamless experience.

**Trigger**: Customer clicks "Place Order" after reviewing their cart  
**Actors**: Customer, System (automated payment + inventory)  
**Preconditions**: Customer is logged in, cart has at least 1 item, shipping address is provided  
**Postconditions**: Order is confirmed with payment captured and inventory reserved

#### User Journey

```mermaid
journey
    title Customer Order Placement Journey
    section Cart Review
        Review items in cart: 4: Customer
        Verify quantities and prices: 3: Customer
    section Checkout
        Enter shipping address: 2: Customer
        Review order summary: 4: Customer
        Click Place Order: 5: Customer
    section Processing
        Validate order details: 4: System
        Process payment: 3: System
        Reserve inventory: 4: System
    section Confirmation
        Receive order confirmation: 5: Customer
        Receive confirmation email: 5: Customer
```

#### Business Flow Diagram

```mermaid
flowchart TD
    A["Customer submits order\nwith cart items and shipping address"] --> B{"System validates\norder details"}
    B -->|"Invalid:\nmissing info or\nbusiness rule violation"| C["Customer is notified\nof specific issues\nto correct"]
    B -->|Valid| D["Order is recorded\nwith PENDING status"]
    D --> E["Payment and inventory\nprocessing begin simultaneously"]

    E --> F["Payment system charges\ncustomer's payment method"]
    E --> G["Inventory system checks\nand reserves stock"]

    F --> H{"Payment\nresult?"}
    H -->|Approved| I["Payment confirmed"]
    H -->|Declined| J["Customer notified:\npayment failed\n(can retry)"]

    G --> K{"Stock\navailable?"}
    K -->|Available| L["Stock reserved\nfor this order"]
    K -->|Insufficient| M["Customer notified:\nitem(s) out of stock"]

    I --> N{"Both payment and\ninventory confirmed?"}
    L --> N
    N -->|Yes| O["Order status → CONFIRMED\nCustomer receives confirmation"]
    N -->|No| P["Order remains PENDING\nawaiting resolution"]

    style A fill:#2196F3,color:#fff
    style C fill:#F44336,color:#fff
    style J fill:#F44336,color:#fff
    style M fill:#F44336,color:#fff
    style O fill:#4CAF50,color:#fff
```

#### Flow Steps

| Step | Actor | Action | Business Rules Applied | Outcome |
|------|-------|--------|----------------------|---------|
| 1 | Customer | Submits order with items and shipping details | — | Order request sent to system |
| 2 | System | Validates order details against business rules | BR-001 to BR-008 (see Section 7) | Order accepted or rejected with specific errors |
| 3 | System | Records order with initial PENDING status | — | Order saved, ID generated |
| 4 | System | Initiates payment processing (automatic) | PR-001: Payment amount = sum of items | Payment authorized or declined |
| 5 | System | Initiates inventory reservation (automatic, parallel) | PR-002: Check stock per product | Stock reserved or insufficient notification |
| 6 | System | Evaluates combined result | PR-003: Both must succeed | Order confirmed or remains pending |
| 7 | System | Sends confirmation to customer | — | Customer receives order confirmation |

#### Exception Scenarios

| # | Scenario | Trigger | Business Response | User Experience |
|---|----------|---------|-------------------|-----------------|
| 1 | Payment Declined | Payment gateway rejects the charge | System retries up to 3 times automatically. If all fail, order is marked PAYMENT_FAILED | Customer sees "Payment could not be processed. Please try another payment method" |
| 2 | Insufficient Stock | One or more items do not have enough stock | Order is marked INVENTORY_FAILED. Customer is notified of which items are unavailable | Customer sees "The following items are currently out of stock: {items}" |
| 3 | Partial Failure | Payment succeeds but inventory fails (or vice versa) | Order remains PENDING. Compensation: if payment succeeded but inventory failed, payment is refunded | Customer receives proactive notification about the issue and available options |

---

### 6.3 Flow: Order Cancellation

> **Purpose**: Allow customers to cancel an order before it has been fulfilled, ensuring proper refund processing and inventory release.

**Trigger**: Customer clicks "Cancel Order" on the order details page  
**Actors**: Customer, System  
**Preconditions**: Order exists in PENDING or CONFIRMED status  
**Postconditions**: Order is CANCELLED, payment refunded, inventory released

| Step | Actor | Action | Business Rules Applied | Outcome |
|------|-------|--------|----------------------|---------|
| 1 | Customer | Requests order cancellation | AR-001: Only order owner can cancel | Cancellation request accepted |
| 2 | System | Verifies order is cancellable | PR-004: Only PENDING/CONFIRMED orders can be cancelled | Cancellation proceeds or is denied |
| 3 | System | Processes refund if payment was captured | PR-005: Full refund for cancelled orders | Refund initiated |
| 4 | System | Releases reserved inventory | — | Stock made available again |
| 5 | System | Updates order status to CANCELLED | — | Customer sees updated status |

---

## 7. Business Rules

### 7.1 Data Validation Rules

| # | Rule ID | Domain | Rule Description | Error Message |
|---|---------|--------|-----------------|---------------|
| 1 | BR-001 | Order | Every order must be associated with a registered customer | "Customer ID is required" |
| 2 | BR-002 | Order | An order must contain between 1 and 50 items | "Order must have 1-50 items" |
| 3 | BR-003 | Order | Each item must have a minimum quantity of 1 | "Quantity must be at least 1" |
| 4 | BR-004 | Order | Each item cannot exceed a quantity of 9,999 | "Quantity cannot exceed 9,999" |
| 5 | BR-005 | Order | An order cannot contain duplicate products | "Duplicate products are not allowed" |
| 6 | BR-006 | Shipping | Shipping address street is required (max 255 characters) | "Street is required" |
| 7 | BR-007 | Shipping | City is required for shipping | "City is required" |
| 8 | BR-008 | Shipping | Zip code must be exactly 5 digits | "Invalid zip code format" |

### 7.2 Process Rules

| # | Rule ID | Process | Rule Description | When Applied |
|---|---------|---------|-----------------|-------------|
| 1 | PR-001 | Payment | Order total = sum of (unit price × quantity) for all items | Order creation |
| 2 | PR-002 | Inventory | Stock check must verify each item individually | Order creation |
| 3 | PR-003 | Order Confirmation | Order is confirmed only when BOTH payment is approved AND inventory is reserved | After parallel processing |
| 4 | PR-004 | Cancellation | Orders can only be cancelled in PENDING or CONFIRMED status | Cancellation request |
| 5 | PR-005 | Refund | Cancelled orders receive a full refund if payment was captured | Cancellation processing |

### 7.3 Authorization Rules

| # | Rule ID | Action | Allowed Personas | Condition |
|---|---------|--------|-----------------|-----------|
| 1 | AR-001 | Cancel own order | Customer | Can only cancel their own orders |
| 2 | AR-002 | Cancel any order | Administrator | Can cancel any order for dispute resolution |
| 3 | AR-003 | Update inventory | Merchant | Can only update their own product stock |
| 4 | AR-004 | View all orders | Administrator | Full access to order data |
| 5 | AR-005 | Process fulfillment | Merchant | Can only fulfill orders for their own products |

### 7.4 Automated Rules

| # | Rule ID | Rule Description | Schedule/Trigger | Business Impact |
|---|---------|-----------------|-----------------|-----------------|
| 1 | AUTO-001 | System retries failed payments up to 3 times with increasing delays | On payment failure (1s, 2s, 4s delay) | Reduces false payment failures by ~15% |
| 2 | AUTO-002 | Orders stuck in PAYMENT_FAILED for >24h are auto-cancelled | Daily at 2:00 AM | Prevents inventory lock-up |
| 3 | AUTO-003 | Inventory levels below threshold trigger merchant notification | On each stock change | Prevents overselling |

---

## 8. Principles & Constraints

### 8.1 Business Principles

| # | Principle | Description | Evidence in Implementation |
|---|-----------|-------------|---------------------------|
| 1 | **Customer Never Waits** | Payment and inventory processing happen in parallel, not sequentially, to minimize checkout time | Kafka event-driven parallel processing |
| 2 | **Reversible Transactions** | Every multi-step process has a defined compensation/rollback path to protect customers | Saga pattern with compensating events |
| 3 | **Fail Gracefully** | If a downstream system is temporarily unavailable, the platform continues operating with degraded functionality rather than failing completely | Circuit breaker with fallback methods |
| 4 | **Data Integrity First** | Within each service boundary, critical operations are atomically consistent — no partial state | @Transactional on all write operations |
| 5 | **Eventual Confirmation** | The system favors availability; order confirmation may take a few seconds as parallel processes complete | Event-driven architecture with eventual consistency |

### 8.2 Business Constraints

| # | Constraint | Description | Impact |
|---|-----------|-------------|--------|
| 1 | **Maximum 50 items per order** | A single order cannot exceed 50 line items | Large orders must be split by the customer |
| 2 | **Maximum 9,999 quantity per item** | Quantity per line item is capped | Bulk orders above this limit need special handling |
| 3 | **5-digit zip code format** | US-only zip code validation | International shipping not currently supported |
| 4 | **Payment retry limit** | Maximum 3 automatic retries for failed payments | After 3 failures, manual intervention required |

---

## 9. Non-Functional Requirements

| Category | Requirement | Evidence |
|----------|------------|----------|
| **Reliability** | Payment processing retries up to 3 times on transient failures | `@Retryable(maxAttempts=3)` |
| **Resilience** | Graceful degradation when payment gateway is unavailable | Circuit breaker pattern |
| **Scalability** | Order processing scales horizontally via event consumers | Kafka consumer groups |
| **Consistency** | Eventual consistency across services (typically < 5 seconds) | Event-driven architecture |
| **Security** | JWT-based authentication with role-based access control | Spring Security + JWT filter |

---

## 10. Traceability Matrix

### 10.1 User Story → Implementation Mapping

| Story ID | Story Description | Status | Matching Flow |
|----------|------------------|--------|---------------|
| US-001 | As a customer, I want to place an order so that I can purchase products | ✅ Implemented | Order Placement Flow |
| US-002 | As a customer, I want to cancel my order so that I can get a refund | ✅ Implemented | Order Cancellation Flow |
| US-003 | As a customer, I want to track my order status | ✅ Implemented | Order status query API |
| US-004 | As a customer, I want to review products I've purchased | ❌ Not Found | — |
| US-005 | As a customer, I want to save products to a wishlist | ❌ Not Found | — |
| US-006 | As a merchant, I want to manage my product inventory | ✅ Implemented | Inventory Management Flow |

---

## 11. Gap Analysis

### 11.1 Undocumented Features

| # | Feature | Inferred Purpose | Recommended Action |
|---|---------|------------------|-------------------|
| 1 | Auto-cancellation of failed orders (scheduled job) | Prevent indefinite inventory lock | Document as business requirement |
| 2 | Low stock merchant notification | Proactive inventory management | Document as business requirement |

### 11.2 Unimplemented Requirements

| # | Requirement | FSD Reference | Recommended Action |
|---|------------|---------------|-------------------|
| 1 | Product reviews | US-004 | Implement in next sprint or remove from backlog |
| 2 | Wishlist functionality | US-005 | Implement in next sprint or remove from backlog |

---

## 12. Appendix

### 12.1 Domain Glossary

| Term | Definition |
|------|-----------|
| **Order** | A customer's request to purchase one or more products |
| **Order Item** | A single line within an order, representing a specific product and quantity |
| **Stock Reservation** | A temporary hold on inventory assigned to a specific order |
| **Compensation** | The process of reversing a completed step when a later step fails |
| **Eventual Consistency** | System state that may be temporarily inconsistent but converges to consistent within seconds |
