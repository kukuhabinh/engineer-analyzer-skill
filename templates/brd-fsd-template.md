# {Product/System Name} — Business Requirements & Functional Specification

> **Document Type**: BRD/FSD Synthesis (Reversed from Implementation)  
> **Analysis Date**: {YYYY-MM-DD}  
> **Source**: Reversed from code analysis + {list any FSD/user story source documents}  
> **Confidence Level**: {High / Medium / Low — based on documentation availability}

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Product Overview](#2-product-overview)
3. [Target Users & Personas](#3-target-users--personas)
4. [Product Lifecycle](#4-product-lifecycle)
5. [Business Capabilities](#5-business-capabilities)
6. [Business Flows & User Journeys](#6-business-flows--user-journeys)
7. [Business Rules](#7-business-rules)
8. [Principles & Constraints](#8-principles--constraints)
9. [Non-Functional Requirements](#9-non-functional-requirements)
10. [Traceability Matrix](#10-traceability-matrix)
11. [Gap Analysis](#11-gap-analysis)
12. [Appendix](#12-appendix)

---

## 1. Executive Summary

{2-3 paragraphs summarizing:
- What the product is and the business problem it solves
- Who uses it and how
- Key capabilities and differentiators
- Current state of implementation (based on code analysis)}

---

## 2. Product Overview

### 2.1 Product Identity

| Property | Value |
|----------|-------|
| **Product Name** | {name} |
| **Business Domain** | {e.g., E-commerce, Fintech, Healthcare, Logistics} |
| **Product Type** | {Platform / SaaS / Internal Tool / B2B / B2C / Marketplace} |
| **Core Value Proposition** | {One sentence describing the main value delivered} |

### 2.2 System Scope

{Describe what is in scope and out of scope for this system}

**In Scope:**
- {capability 1}
- {capability 2}

**Out of Scope:**
- {external system 1 — only integrated, not owned}
- {process 1 — handled manually or by another system}

### 2.3 Integration Landscape

```mermaid
flowchart LR
    subgraph PRODUCT["Product Boundary"]
        S1[Capability 1]
        S2[Capability 2]
        S3[Capability 3]
    end

    EXT1[External System 1] <--> S1
    EXT2[External System 2] <--> S2
    USER[End Users] --> PRODUCT

    style PRODUCT fill:#7B68EE,color:#fff
    style EXT1 fill:#E8912D,color:#fff
    style EXT2 fill:#E8912D,color:#fff
    style USER fill:#2196F3,color:#fff
```

---

## 3. Target Users & Personas

### 3.1 User Types

| # | Persona | Description | Primary Goals | Access Level |
|---|---------|-------------|---------------|-------------|
| 1 | {Persona Name} | {Who they are} | {What they want to achieve} | {Roles/permissions} |
| 2 | {Persona Name} | {description} | {goals} | {access} |

### 3.2 Persona Details

#### Persona 1: {Name}

> **"As a {persona}, I need {product} to help me {achieve goal}."**

- **Background**: {Professional context, technical proficiency}
- **Key Needs**: {What they need from the product}
- **Pain Points**: {What problems they face without the product}
- **Primary Workflows**: {List the main flows they perform}
- **Access Scope**: {What data/features they can access}

#### Persona 2: {Name}

{... repeat for each persona ...}

---

## 4. Product Lifecycle

### 4.1 Lifecycle Overview

{Brief description of the major stages the primary entity/user goes through in the system}

```mermaid
stateDiagram-v2
    [*] --> Stage1 : {trigger}
    Stage1 --> Stage2 : {condition}
    Stage2 --> Stage3 : {condition}
    Stage3 --> Stage4 : {condition}
    Stage4 --> [*] : {condition}

    Stage2 --> ErrorState : {error condition}
    ErrorState --> Stage2 : {recovery}
```

### 4.2 Lifecycle Stages

| # | Stage | Description | Entry Condition | Exit Condition | Key Actors |
|---|-------|-------------|-----------------|----------------|------------|
| 1 | {Stage Name} | {What happens in this stage} | {How to enter} | {How to progress to next stage} | {Who is involved} |
| 2 | {Stage Name} | {description} | {entry} | {exit} | {actors} |

### 4.3 Stage Details

#### Stage 1: {Stage Name}

- **Purpose**: {Why this stage exists}
- **Duration**: {Typical / Maximum time in this stage}
- **Actions Available**: {What can be done during this stage}
- **Transitions**:
  - → {Next Stage}: when {condition}
  - → {Error State}: when {condition}
- **Business Flows in this Stage**: {Links to Section 6 flows}

{... repeat for each stage ...}

---

## 5. Business Capabilities

### 5.1 Capability Map

```mermaid
mindmap
  root(("{Product Name}"))
    Capability Group 1
      Feature 1.1
      Feature 1.2
      Feature 1.3
    Capability Group 2
      Feature 2.1
      Feature 2.2
    Capability Group 3
      Feature 3.1
      Feature 3.2
      Feature 3.3
```

### 5.2 Capability Catalog

| # | Capability | Description | Lifecycle Stage | Personas | Priority |
|---|-----------|-------------|-----------------|----------|----------|
| 1 | {Capability Name} | {What it does from business perspective} | {Which stage} | {Who uses it} | {Core / Supporting / Nice-to-have} |
| 2 | {Capability Name} | {description} | {stage} | {personas} | {priority} |

---

## 6. Business Flows & User Journeys

### 6.1 Flow Index

| # | Flow Name | Lifecycle Stage | Trigger | Actors | Complexity | Detail |
|---|-----------|-----------------|---------|--------|------------|--------|
| 1 | {Flow Name} | {Stage} | {What triggers it} | {Who} | {Low/Med/High} | {Inline / [Detailed](./journeys/01-xxx.md)} |

---

### 6.2 Flow: {Flow Name}

> **Purpose**: {Business purpose — what business outcome does this flow achieve?}

**Trigger**: {What initiates this flow from the user/business perspective}  
**Actors**: {Who is involved}  
**Preconditions**: {What must be true before the flow starts}  
**Postconditions**: {What will be true when the flow completes successfully}

#### User Journey

```mermaid
journey
    title {Flow Name}
    section {Stage 1 Name}
        {Action 1}: {satisfaction 1-5}: {Actor}
        {Action 2}: {satisfaction}: {Actor}
    section {Stage 2 Name}
        {Action 3}: {satisfaction}: {Actor}
        {Action 4}: {satisfaction}: {Actor}
```

#### Business Flow Diagram

```mermaid
flowchart TD
    A["{Actor} initiates {action}"] --> B{"System validates\nbusiness rules"}
    B -->|Rules satisfied| C["{Actor} receives confirmation"]
    B -->|Rules violated| D["{Actor} is notified of issue"]
    C --> E["System processes {action}"]
    E --> F["Downstream processes\nare triggered automatically"]
    F --> G["{Actor} receives\nfinal confirmation"]

    style A fill:#2196F3,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#F44336,color:#fff
    style G fill:#4CAF50,color:#fff
```

#### Flow Steps

| Step | Actor | Action | Business Rules Applied | Outcome |
|------|-------|--------|----------------------|---------|
| 1 | {Actor} | {What they do} | {Rules checked — reference Section 7} | {What happens} |
| 2 | System | {What system does} | {Rules applied} | {Result} |

#### Exception Scenarios

| # | Scenario | Trigger | Business Response | User Experience |
|---|----------|---------|-------------------|-----------------|
| 1 | {scenario name} | {what goes wrong} | {how system handles it} | {what user sees/experiences} |

---

### 6.3 Flow: {Flow Name 2}

{... repeat structure for each flow ...}

---

## 7. Business Rules

### 7.1 Data Validation Rules

| # | Rule ID | Domain | Rule Description | Error Message | Source |
|---|---------|--------|-----------------|---------------|--------|
| BR-001 | {domain} | {Human-readable rule description} | {Message shown to user} | {Code / FSD} |
| BR-002 | {domain} | {rule} | {message} | {source} |

### 7.2 Process Rules

| # | Rule ID | Process | Rule Description | When Applied | Source |
|---|---------|---------|-----------------|-------------|--------|
| PR-001 | {process name} | {Rule governing the process} | {At which step} | {Code / FSD} |

### 7.3 Authorization Rules

| # | Rule ID | Action | Allowed Personas | Condition | Source |
|---|---------|--------|-----------------|-----------|--------|
| AR-001 | {action} | {Who can perform it} | {Any conditions} | {Code / FSD} |

### 7.4 Automated Rules

| # | Rule ID | Rule Description | Schedule/Trigger | Business Impact | Source |
|---|---------|-----------------|-----------------|-----------------|--------|
| AUTO-001 | {What happens automatically} | {When} | {Impact} | {Code} |

---

## 8. Principles & Constraints

### 8.1 Business Principles

{Principles inferred from the system's architectural and design decisions}

| # | Principle | Description | Evidence in Implementation |
|---|-----------|-------------|---------------------------|
| 1 | {Principle name} | {What it means} | {How it's reflected in the code/architecture} |

**Examples of common principles:**
- **Availability over Consistency**: System uses eventual consistency (async events) to ensure users are never blocked
- **Data Integrity**: Critical operations are transactional within service boundaries
- **Auditability**: All state-changing operations are logged for compliance
- **Fail-Safe Processing**: Multi-step processes can be reversed/compensated if any step fails

### 8.2 Business Constraints

| # | Constraint | Description | Impact | Source |
|---|-----------|-------------|--------|--------|
| 1 | {Constraint name} | {What limitation exists} | {How it affects the product} | {Code pattern / Configuration} |

**Examples:**
- Rate limits on API usage
- Maximum items per transaction
- Geographic restrictions
- Time-window restrictions (business hours only)
- Data retention policies

### 8.3 Assumed Constraints

> ⚠️ The following constraints are **inferred** from the implementation and should be validated with stakeholders.

| # | Assumed Constraint | Evidence | Confidence | Validate With |
|---|-------------------|----------|------------|---------------|
| 1 | {constraint} | {code evidence} | {High/Medium/Low} | {stakeholder role} |

---

## 9. Non-Functional Requirements

### 9.1 Observed from Implementation

| Category | Requirement | Evidence |
|----------|------------|----------|
| **Reliability** | {e.g., "Payment processing retries up to 3 times"} | {`@Retryable` configuration} |
| **Resilience** | {e.g., "Graceful degradation when payment gateway is down"} | {Circuit breaker pattern} |
| **Scalability** | {e.g., "Event-driven processing enables horizontal scaling"} | {Kafka consumer groups} |
| **Security** | {e.g., "Role-based access control with JWT authentication"} | {Spring Security config} |
| **Performance** | {e.g., "Batch processing for bulk operations"} | {Spring Batch / paginated queries} |
| **Data Protection** | {e.g., "Sensitive fields encrypted at rest"} | {Encryption annotations/config} |

---

## 10. Traceability Matrix

> *Include this section only when existing FSD/user story documents were provided as input*

### 10.1 User Story → Implementation Mapping

| Story ID | Story Description | Status | Matching Technical Flow(s) | Notes |
|----------|------------------|--------|---------------------------|-------|
| US-001 | {story} | ✅ Implemented | {flow reference from Task 1} | {notes} |
| US-002 | {story} | ⚠️ Partial | {flow reference} | {what's missing} |
| US-003 | {story} | ❌ Not Found | — | {no matching code found} |

### 10.2 Implementation → Documentation Mapping

| Technical Flow | Business Flow (this doc) | Existing FSD Reference | Gap |
|---------------|-------------------------|----------------------|-----|
| {Task 1 flow name} | {Section 6 flow name} | {FSD reference or "None"} | {Gap description or "None"} |

---

## 11. Gap Analysis

### 11.1 Undocumented Features

> Features found in code with no corresponding user story or FSD documentation

| # | Feature | Code Location | Inferred Purpose | Recommended Action |
|---|---------|--------------|------------------|-------------------|
| 1 | {feature} | {Task 1 flow reference} | {best guess at purpose} | Document / Validate / Deprecate |

### 11.2 Unimplemented Requirements

> Requirements documented in FSD/user stories but not found in code

| # | Requirement | FSD Reference | Possible Reason | Recommended Action |
|---|------------|---------------|-----------------|-------------------|
| 1 | {requirement} | {story/FSD reference} | {Planned / Deferred / Descoped} | Implement / Remove / Investigate |

### 11.3 Inconsistencies

> Discrepancies between documented requirements and actual implementation

| # | Discrepancy | Documented Behavior | Actual Behavior | Impact | Recommended Action |
|---|------------|--------------------|-----------------|---------|--------------------|
| 1 | {what's different} | {what FSD says} | {what code does} | {business impact} | {action} |

---

## 12. Appendix

### 12.1 Domain Glossary

See [glossary.md](./appendix/glossary.md)

### 12.2 References & Traceability

See [references.md](./appendix/references.md)

### 12.3 Revision History

| Date | Author | Changes |
|------|--------|---------|
| {date} | AI Analysis | Initial BRD/FSD synthesis from code analysis |
