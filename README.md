# 🔍 Java Microservices Code Analyzer

> An AI-powered skill for Engineering Leads to reverse-engineer comprehensive technical and business documentation from Java microservice codebases.

---

## What It Does

This skill reads your Java source code and produces structured knowledge documentation — from low-level API specs all the way up to business requirements documents.

```
Java Source Code  ──►  Task 1: Technical Docs  ──►  Task 2: BRD/FSD
                       (flows, APIs, diagrams)       (business knowledge)
```

### Task 1: Reversed Code Analysis

Analyzes Java code to extract:

- **System Overview** — Architecture diagram, service catalog, database & message broker maps
- **End-to-End Flows** — Activity diagrams (Mermaid) with swimlanes tracing requests across services
- **API Catalogs** — Every endpoint with request/response schemas and validation rules

### Task 2: Reversed Business Analysis

Synthesizes Task 1 output (+ optional existing FSD/user stories) into:

- **BRD/FSD Synthesis** — Product overview, personas, lifecycle, capabilities
- **User Journeys** — Business-level flow diagrams (no technical jargon)
- **Business Rules** — Validation → human-readable rules, with gap analysis

---

## Supported Technologies

| Category | Supported |
|----------|-----------|
| **Framework** | Spring Boot, Spring MVC, Spring WebFlux |
| **REST API** | `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, etc. |
| **SOAP API** | `@Endpoint`, `@WebService`, `@PayloadRoot` |
| **GraphQL** | `@QueryMapping`, `@MutationMapping`, `GraphQLQueryResolver`, `.graphqls` schemas |
| **Messaging** | Kafka (`KafkaTemplate`, `@KafkaListener`), RabbitMQ (`RabbitTemplate`, `@RabbitListener`) |
| **Database** | JPA/Hibernate (`@Entity`, `JpaRepository`), MongoDB (`@Document`, `MongoRepository`) |
| **Validation** | JSR-380 Bean Validation (`@NotNull`, `@Size`, `@Pattern`...), custom `@Constraint` validators |
| **Inter-service** | Feign Client, RestTemplate, WebClient |
| **Patterns** | Saga, CQRS, Event Sourcing, Circuit Breaker, Retry, Batch Processing |

---

## Directory Structure

```
java-code-analyzer/
├── README.md                                    # This file
├── skill.md                                     # Skill overview & task index
├── tasks/
│   ├── task-01-reversed-code-analysis.md        # Task 1 instructions
│   └── task-02-reversed-business-analysis.md    # Task 2 instructions
├── templates/
│   ├── flow-template.md                         # E2E flow document template
│   ├── api-catalog-template.md                  # API catalog template
│   ├── system-overview-template.md              # System overview template
│   └── brd-fsd-template.md                      # BRD/FSD synthesis template
└── examples/
    ├── example-task-01-output.md                # Task 1 example (e-commerce)
    └── example-task-02-output.md                # Task 2 example (e-commerce)
```

---

## Usage

### Running Task 1 (Technical Analysis)

Provide your Java project path(s) and reference the skill:

```
Read the skill at ./java-code-analyzer/skill.md, then execute Task 1 
on the following Java projects:
  - /path/to/order-service
  - /path/to/payment-service
  - /path/to/inventory-service
Output results to ./output/
```

### Running Task 2 (Business Analysis)

After Task 1 completes, run Task 2 with optional FSD input:

```
Read the skill at ./java-code-analyzer/skill.md, then execute Task 2.
Use Task 1 output from ./output/ as input.
Also include these existing FSD documents:
  - /path/to/user-stories.md
  - /path/to/feature-spec.md
Output results to ./output/business/
```

### Running Both Tasks Together

```
Read the skill at ./java-code-analyzer/skill.md, then execute Task 1 
followed by Task 2 on these Java projects:
  - /path/to/order-service
  - /path/to/payment-service
Output all results to ./output/
```

---

## Output Structure

After running both tasks, you'll get:

```
output/
├── 00-system-overview.md              # System architecture & catalogs
├── flows/                             # E2E technical flows (Task 1)
│   ├── 01-order-placement-flow.md
│   ├── 02-payment-processing-flow.md
│   └── ...
├── api/                               # API specifications (Task 1)
│   ├── 01-order-service-api.md
│   ├── 02-payment-service-api.md
│   └── ...
└── business/                          # Business documents (Task 2)
    ├── 00-brd-fsd-synthesis.md        # Main BRD/FSD document
    ├── journeys/                      # Detailed user journeys
    │   └── ...
    └── appendix/
        ├── glossary.md
        └── references.md
```

---

## Key Features

### 🎯 Activity Diagrams with Swimlanes

Flows are visualized as Mermaid diagrams with color-coded swimlanes:

| Color | Represents |
|-------|-----------|
| 🔵 Blue | API Gateway / entry services |
| 🟣 Purple | Backend business services |
| 🟢 Green | Databases |
| 🟠 Orange | External systems |
| 🔴 Red | Message brokers |

Solid arrows (`→`) = synchronous calls · Dotted arrows (`⇢`) = async messages

### 📋 Validation → Business Rules

Automatically converts code-level validation into business language:

| Code | Business Rule |
|------|--------------|
| `@NotNull customerId` | "Every order must be associated with a registered customer" |
| `@Size(min=1, max=50) items` | "An order must contain between 1 and 50 items" |
| Custom `NoDuplicateProductsValidator` | "An order cannot contain duplicate products" |

### 🔄 Traceability & Gap Analysis

When existing FSD/user stories are provided, Task 2 produces:

- ✅ **Implemented** — Stories with matching code
- ⚠️ **Partial** — Stories partially implemented
- ❌ **Not Found** — Stories with no matching code
- 🆕 **Undocumented** — Code features with no corresponding story

---

## Examples

See the `examples/` directory for complete sample outputs based on a fictional e-commerce platform (Order → Payment → Inventory):

- **[Task 1 Example](./examples/example-task-01-output.md)** — System overview + order placement flow with full activity diagram
- **[Task 2 Example](./examples/example-task-02-output.md)** — Complete BRD/FSD with personas, lifecycle, journeys, 16+ business rules, and gap analysis

---

## Output Language

All generated documentation is in **English**.
