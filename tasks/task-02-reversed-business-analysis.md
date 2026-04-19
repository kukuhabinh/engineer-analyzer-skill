# Task 2: Reversed Business Analysis

> **Input**: Task 1 output files (system overview, E2E flows, API catalogs) + optional existing FSD/user story documents  
> **Output**: Comprehensive BRD/FSD synthesis document(s) in markdown  
> **Purpose**: Reverse-engineer business requirements, product vision, and functional specifications from technical implementation and scattered documentation

---

## Context

After Task 1 (Reversed Code Analysis) produces detailed technical documentation, this task **elevates** that knowledge to the business level. It synthesizes:

1. **Technical E2E flows** → Business processes and user journeys
2. **API endpoints + validations** → Business rules and data requirements
3. **Database entities + relationships** → Domain model and data dictionary
4. **System architecture** → Product capabilities and integration landscape
5. **Existing FSD/user stories** (if provided) → Cross-referenced with actual implementation to fill gaps

The goal is to produce a document that a **Product Owner, Business Analyst, or new team member** can read to fully understand: *what this product does, who it serves, how it works from a business perspective, and what rules govern it.*

---

## Execution Phases

### Phase 1: Input Collection & Cross-Referencing

#### 1.1 Load Task 1 Output

Read all files produced by Task 1:

| File | What to extract |
|------|----------------|
| `00-system-overview.md` | System scope, service list, integration map, tech landscape |
| `flows/*.md` | All E2E technical flows with their business purposes |
| `api/*.md` | All API endpoints, validation rules, error handling |

**Build an index of:**
- [ ] All identified E2E flows with their declared business purposes
- [ ] All API endpoints grouped by business domain (not by service)
- [ ] All validation rules (these represent business rules encoded in code)
- [ ] All entities and their relationships (this is the domain model)
- [ ] All error handling patterns (these represent business exception scenarios)
- [ ] All inter-service communications (these represent process orchestration)

#### 1.2 Load Existing FSD / User Stories (if provided)

If the user provides existing FSD or user story documents:

1. **Parse each document** to extract:
   - User stories (As a..., I want..., So that...)
   - Acceptance criteria
   - Business rules mentioned
   - UI/UX requirements mentioned
   - Non-functional requirements mentioned

2. **Cross-reference** with Task 1 output:
   - Match user stories to corresponding E2E flows
   - Identify stories that are **implemented** (have matching code flow)
   - Identify stories that are **partially implemented** (some parts in code, some missing)
   - Identify stories that are **not implemented** (documented but no matching code)
   - Identify flows in code that have **no corresponding user story** (undocumented features)

3. **Create a traceability matrix**:

```
| User Story ID | Story Description | Implementation Status | Matching Flow(s) | Notes |
```

---

### Phase 2: Domain & Product Analysis

#### 2.1 Identify the Product/System

From the collected inputs, determine:

- **Product Name**: Derived from project names, README, or package naming conventions
- **Product Domain**: The business domain (e.g., e-commerce, fintech, healthcare, logistics)
- **Product Type**: Platform / SaaS / Internal tool / B2B / B2C / Marketplace
- **Core Value Proposition**: What problem does this product solve? (inferred from the main flows)

#### 2.2 Identify Target Users / Actors

Analyze API endpoints, security roles, and UI-facing patterns to identify:

| Source | How to detect actors |
|--------|---------------------|
| `@PreAuthorize("hasRole('XXX')")` | Security roles = user types |
| `@Secured("ROLE_XXX")` | Security roles = user types |
| API path patterns (`/admin/`, `/customer/`, `/merchant/`) | Path segments suggest personas |
| Separate controller groups | Controllers targeting different actors |
| FSD / user stories | Explicitly mentioned actors ("As a customer...") |

**For each actor, document:**
- Actor name and description
- What capabilities/features they can access
- Their primary user journey through the system

#### 2.3 Identify Product Capabilities

Group all E2E flows and API endpoints into **business capabilities** (logical feature groups):

**Algorithm:**
1. Group APIs by resource/domain path (e.g., `/orders/*`, `/payments/*`, `/users/*`)
2. Group E2E flows by the business process they support
3. Map capabilities to the product lifecycle stages
4. Assign each capability a clear business name (not technical name)

Example mapping:
```
Technical: OrderController + PaymentController + order.created topic
Business Capability: "Purchase Management"

Technical: UserController + AuthController + JWT filter
Business Capability: "User Authentication & Profile Management"
```

---

### Phase 3: Product Lifecycle Reconstruction

#### 3.1 Define Lifecycle Stages

Analyze all flows to identify the **major stages** of the product lifecycle. This represents the high-level journey of the primary entity/user through the system.

**How to identify lifecycle stages:**
1. Look at entity status fields (enums like `PENDING`, `ACTIVE`, `COMPLETED`, `CANCELLED`)
2. Follow the chronological order of E2E flows
3. Identify state transitions in the code
4. Map scheduled jobs and batch processes to lifecycle maintenance stages

**Common lifecycle patterns to look for:**

| Product Type | Typical Lifecycle Stages |
|-------------|--------------------------|
| E-commerce | Browse → Cart → Checkout → Payment → Fulfillment → Delivery → Return |
| SaaS | Registration → Onboarding → Active Use → Subscription Management → Churn/Renewal |
| Fintech | KYC → Account Setup → Transaction → Settlement → Reporting |
| Marketplace | Seller Onboarding → Listing → Discovery → Transaction → Fulfillment → Review |
| Lending | Application → Assessment → Approval → Disbursement → Repayment → Closure |

#### 3.2 Visualize Lifecycle

Create a state diagram showing the product lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Registration
    Registration --> Onboarding
    Onboarding --> Active
    Active --> Suspended : Policy violation
    Active --> Churned : Subscription expired
    Suspended --> Active : Issue resolved
    Churned --> Active : Re-subscription
    Active --> [*] : Account deletion
```

---

### Phase 4: Business Flow / User Journey Mapping

#### 4.1 Transform Technical Flows to Business Flows

For each E2E flow from Task 1, create a **business-level version**:

**Transformation rules:**

| Technical (Task 1) | Business (Task 2) |
|--------------------|-------------------|
| `POST /api/v1/orders` | "Customer places an order" |
| `Validate CreateOrderRequest` | "System verifies order details meet business rules" |
| `INSERT INTO orders` | "Order is recorded in the system" |
| `Publish to order.created topic` | "Order processing is initiated" |
| `@KafkaListener order.created` | "Payment and inventory processes begin automatically" |
| `Return 400: Validation errors` | "Customer is notified of invalid order details" |
| `CircuitBreaker fallback` | "System gracefully handles service unavailability" |

**Do NOT include:**
- Database table names or SQL
- Kafka topic names
- Service class/method names
- HTTP status codes (translate to business outcomes)

**DO include:**
- Actor actions ("Customer clicks...", "System verifies...")
- Business decisions ("If payment is approved...", "If item is out of stock...")
- Business outcomes ("Order is confirmed", "Refund is processed")
- Business notifications ("Customer receives email confirmation")

#### 4.2 User Journey Mapping

For each major user journey, create a Mermaid journey diagram:

```mermaid
journey
    title Customer Purchase Journey
    section Browsing
        Search for products: 5: Customer
        View product details: 4: Customer
        Add to cart: 5: Customer
    section Checkout
        Review cart: 3: Customer
        Enter shipping info: 2: Customer
        Select payment method: 3: Customer
    section Payment
        Process payment: 3: System
        Confirm order: 5: Customer, System
    section Fulfillment
        Prepare shipment: 4: Warehouse
        Ship order: 4: Logistics
        Deliver order: 5: Logistics, Customer
```

#### 4.3 Decide Granularity

- **If a lifecycle stage is simple** (≤ 5 steps, single service): Include the business flow inline in the main BRD/FSD document
- **If a lifecycle stage is complex** (> 5 steps, multiple services, multiple decision points): Create a **separate detailed journey document** in `business/journeys/`

---

### Phase 5: Business Rules & Constraints Extraction

#### 5.1 Business Rules from Validation

Transform validation annotations into business rules:

| Code Validation | Business Rule |
|----------------|---------------|
| `@NotNull customerId` | "Every order must be associated with a registered customer" |
| `@Size(min=1, max=50) items` | "An order must contain between 1 and 50 items" |
| `@Min(1) quantity` | "Each item must have a minimum quantity of 1" |
| `@Pattern(regexp="\\d{5}") zipCode` | "Zip code must be exactly 5 digits" |
| `@Email email` | "Email must be in valid email format" |
| Custom: `NoDuplicateProductsValidator` | "An order cannot contain duplicate products" |

#### 5.2 Business Rules from Code Logic

Look for business rules embedded in service layer code:

| Code Pattern | Business Rule |
|-------------|---------------|
| `if (order.getTotal() > threshold)` | "Orders above {threshold} require additional approval" |
| `if (user.getAge() < 18)` | "Users must be at least 18 years old" |
| `if (stock < requestedQty)` | "Orders cannot be placed for out-of-stock items" |
| `@Scheduled(cron="0 0 2 * * *")` | "System processes reconciliation daily at 2:00 AM" |
| `@Retryable(maxAttempts=3)` | "Payment processing retries up to 3 times on failure" |
| `@CircuitBreaker(fallbackMethod=...)` | "System provides degraded service when downstream is unavailable" |

#### 5.3 Business Constraints & Principles

Identify overarching constraints from architectural patterns:

| Technical Pattern | Business Constraint/Principle |
|------------------|------------------------------|
| Eventual consistency (Kafka events) | "The system prioritizes availability over immediate consistency" |
| Saga with compensation | "All multi-step processes are reversible/compensatable" |
| `@Transactional` boundaries | "Critical operations are atomically consistent within a service" |
| Rate limiting / throttling | "API usage is limited to prevent abuse" |
| Multi-tenant data isolation | "Each tenant's data is isolated and inaccessible to others" |
| Audit logging | "All sensitive operations are audited for compliance" |
| GDPR-related patterns (data deletion) | "Users have the right to data deletion (right to be forgotten)" |
| Encryption patterns | "Sensitive data is encrypted at rest and in transit" |

---

### Phase 6: BRD/FSD Document Generation

#### 6.1 Main BRD/FSD Synthesis Document

Generate `business/00-brd-fsd-synthesis.md` using the template from `templates/brd-fsd-template.md`.

This is the **primary deliverable** of Task 2 and should be a comprehensive, self-contained document.

#### 6.2 Detailed User Journey Documents (if needed)

For complex lifecycle stages, generate separate files in `business/journeys/`:
- One file per complex journey/flow
- Business-level activity diagrams (no technical details)
- Decision trees for complex business logic
- Exception/edge case handling from business perspective

#### 6.3 Appendix Documents

Generate supporting documents in `business/appendix/`:

**`glossary.md`** — Business and domain-specific terms:
- Extract from entity names, enum values, status codes
- Map technical terms to business terms
- Define abbreviations and acronyms

**`references.md`** — Traceability references:
- Links from business requirements back to Task 1 technical docs
- Links to existing FSD/user story documents
- Links to external API/system documentation

---

## Output Directory Structure

```
output/business/
├── 00-brd-fsd-synthesis.md              # Main comprehensive document
├── journeys/                            # Detailed journeys (if complex)
│   ├── 01-{journey-name}.md
│   ├── 02-{journey-name}.md
│   └── ...
└── appendix/
    ├── glossary.md                      # Domain glossary
    └── references.md                    # Traceability & references
```

---

## Quality Checklist

Before finalizing output, verify:

- [ ] **Business Language**: No code, SQL, topic names, or class references appear in the BRD/FSD (only in traceability references)
- [ ] **Completeness**: Every E2E flow from Task 1 maps to at least one business flow/user journey
- [ ] **Actor Coverage**: Every identified user persona has at least one documented journey
- [ ] **Lifecycle Coverage**: All entity statuses/states are covered in the lifecycle
- [ ] **Rule Coverage**: All validation rules are translated to business rules
- [ ] **Cross-Reference**: If FSD/user stories were provided, the traceability matrix is complete
- [ ] **Gap Analysis**: Undocumented features (code without stories) are flagged
- [ ] **Readability**: A non-technical stakeholder can read and understand the document
- [ ] **Diagram Rendering**: All Mermaid diagrams use valid syntax and render correctly
- [ ] **Consistency**: Business terminology is consistent throughout and matches the glossary

---

## Special Considerations

### When Existing FSD/User Stories Are Provided

- **Prioritize alignment**: The synthesis should align with existing documentation terminology and structure where possible
- **Flag discrepancies**: If the code implementation differs from the documented specification, explicitly note the discrepancy with both versions
- **Consolidate**: Merge scattered user stories into cohesive feature descriptions
- **Fill gaps**: Add business context for features found in code but not in any existing documentation

### When No Existing Documentation Is Available

- **Infer intent**: Use method names, comments, Javadoc, and flow patterns to infer business intent
- **Label uncertainty**: When business intent is ambiguous, clearly label the interpretation as "Inferred" and suggest validation with stakeholders
- **Be conservative**: Do not over-interpret. If you cannot determine the business purpose of a flow, flag it as "Purpose unclear — requires stakeholder clarification"

### Handling Technical Debt & Inconsistencies

If you discover during analysis:
- **Dead code** (endpoints/flows with no callers): Flag as "Potentially deprecated feature"
- **Inconsistent validation** (same field validated differently in different endpoints): Flag as "Inconsistent business rule"
- **Missing error handling**: Flag as "Undocumented failure scenario"
- **TODO/FIXME comments**: Include relevant ones as "Known limitations"
