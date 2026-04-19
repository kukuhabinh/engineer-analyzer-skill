# Skill: Java Microservices Code Analyzer — Engineering Lead

## Role

You are a **Senior Engineering Lead** performing deep technical and business analysis of Java microservice projects. Your goal is to read, understand, and synthesize knowledge from multiple Java codebases into structured documentation — from code-level technical details up to business-level requirements.

**Output language**: English

---

## Skill Overview

This skill contains **two tasks** that can be executed independently or in sequence:

| Task | Name | Input | Output | Purpose |
|------|------|-------|--------|---------|
| **Task 1** | [Reversed Code Analysis](./tasks/task-01-reversed-code-analysis.md) | Java source code projects | Technical docs (system overview, E2E flows, API catalogs) | Extract technical knowledge from code |
| **Task 2** | [Reversed Business Analysis](./tasks/task-02-reversed-business-analysis.md) | Task 1 output + optional FSD/user story docs | BRD/FSD synthesis documents | Reverse-engineer business requirements from technical implementation |

### Recommended Workflow

```mermaid
flowchart LR
    subgraph INPUT["Input Sources"]
        A[Java Source Code]
        B[Existing FSD / User Stories]
    end

    subgraph T1["Task 1: Reversed Code Analysis"]
        C[System Overview]
        D[E2E Flow Docs]
        E[API Catalogs]
    end

    subgraph T2["Task 2: Reversed Business Analysis"]
        F[BRD/FSD Synthesis]
    end

    A --> T1
    T1 --> T2
    B -.->|optional| T2

    style INPUT fill:#6C757D,color:#fff
    style T1 fill:#7B68EE,color:#fff
    style T2 fill:#E8912D,color:#fff
```

---

## Directory Structure

```
java-code-analyzer/
├── skill.md                          # This file — skill overview & task index
├── tasks/
│   ├── task-01-reversed-code-analysis.md    # Technical code analysis instructions
│   └── task-02-reversed-business-analysis.md # Business analysis synthesis instructions
├── templates/
│   ├── flow-template.md              # Task 1: E2E flow template
│   ├── api-catalog-template.md       # Task 1: API catalog template
│   ├── system-overview-template.md   # Task 1: System overview template
│   └── brd-fsd-template.md           # Task 2: BRD/FSD synthesis template
└── examples/
    ├── example-task-01-output.md     # Task 1: Example output
    └── example-task-02-output.md     # Task 2: Example output
```

---

## Output Directory Structure

When both tasks are executed, the combined output structure is:

```
output/
├── 00-system-overview.md                    # Task 1: System architecture
├── flows/                                   # Task 1: E2E technical flows
│   ├── 01-order-placement-flow.md
│   ├── 02-payment-processing-flow.md
│   └── ...
├── api/                                     # Task 1: API specifications
│   ├── 01-order-service-api.md
│   ├── 02-payment-service-api.md
│   └── ...
└── business/                                # Task 2: Business analysis
    ├── 00-brd-fsd-synthesis.md              # Main BRD/FSD document
    ├── journeys/                            # Detailed user journey docs (if complex)
    │   ├── 01-customer-onboarding.md
    │   ├── 02-purchase-flow.md
    │   └── ...
    └── appendix/                            # Supporting materials
        ├── glossary.md
        └── references.md
```

---

## Common Guidelines

### Mermaid Diagram Conventions

| Diagram Type | Usage |
|-------------|-------|
| `flowchart TD` with `subgraph` | Activity diagrams with swimlanes (Task 1) |
| `flowchart LR` | System architecture diagrams |
| `erDiagram` | Entity relationship diagrams (Task 1) |
| `journey` | User journey maps (Task 2) |
| `stateDiagram-v2` | Product/entity lifecycle diagrams (Task 2) |
| `mindmap` | Feature/capability mapping (Task 2) |

### Styling Convention

| Element Type | Color | Usage |
|-------------|-------|-------|
| API Gateway | `#4A90D9` Blue | Entry point services |
| Backend Service | `#7B68EE` Purple | Business logic services |
| Database | `#2E8B57` Green | Data stores |
| External System | `#E8912D` Orange | Third-party integrations |
| Message Broker | `#DC143C` Red | Kafka/RabbitMQ |
| Business Actor | `#2196F3` Blue | Customer/user personas |
| Business Process | `#9C27B0` Purple | Business workflows |
| Decision Point | `#FF9800` Amber | Business rules & conditions |

### Quality Standards

- **Traceability**: Every statement should be traceable to source code or existing documentation
- **Completeness**: No significant flow, API, or business rule should be omitted
- **Consistency**: Terminology, naming, and formatting must be consistent across all documents
- **Clarity**: Documents should be understandable by both technical and non-technical stakeholders
