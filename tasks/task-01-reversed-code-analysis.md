# Task 1: Reversed Code Analysis

> **Input**: Java source code project directories  
> **Output**: Technical documentation (system overview, E2E flows, API catalogs)  
> **Purpose**: Extract and document all technical knowledge from Java microservice codebases

---

## Execution Phases

### Phase 1: Project Discovery

Scan all provided Java project directories to build a system map.

**Actions:**

1. **Identify all microservices**: Look for `pom.xml`, `build.gradle`, `settings.gradle`, or `application.yml/properties` in root and submodules
2. **Determine service names**: From `spring.application.name` in `application.yml/properties`, or from `pom.xml` `<artifactId>`
3. **Identify tech stack per service**: Spring Boot version, messaging libraries, database drivers, API frameworks
4. **Map project structure**: Controllers, Services, Repositories, Entities, DTOs, Configurations, Message Listeners/Producers

**Key files to locate per service:**
```
src/main/java/**/
├── controller/     → REST/SOAP/GraphQL endpoints
├── service/        → Business logic
├── repository/     → Database access
├── entity/model/   → JPA entities / DB models
├── dto/request/response/ → Data transfer objects
├── config/         → Configuration classes
├── listener/consumer/    → Message consumers
├── producer/publisher/   → Message producers
├── validator/      → Custom validators
├── filter/interceptor/   → Request filters/interceptors
├── client/feign/   → External service clients
└── graphql/        → GraphQL resolvers/schemas
```

**Collect:**
- [ ] List of all services with names
- [ ] Database technology per service (from `application.yml` or entity annotations)
- [ ] Message broker configuration (Kafka bootstrap servers, RabbitMQ config, topic/queue names)
- [ ] Inter-service communication patterns (Feign clients, RestTemplate, WebClient, SOAP clients)

---

### Phase 2: API Endpoint Analysis

For each service, extract all API endpoints comprehensively.

#### 2.1 REST API Detection

Look for these annotations and patterns:

```java
// Class-level
@RestController
@Controller
@RequestMapping("/api/v1/resource")

// Method-level
@GetMapping, @PostMapping, @PutMapping, @DeleteMapping, @PatchMapping
@RequestMapping(method = RequestMethod.XXX)

// Parameters
@PathVariable, @RequestParam, @RequestBody, @RequestHeader
```

**Extract for each endpoint:**
| Field | Source |
|-------|--------|
| HTTP Method | `@GetMapping`, `@PostMapping`, etc. |
| Path | `@RequestMapping` value + method mapping value |
| Request Body | `@RequestBody` parameter type → trace to DTO class |
| Path Variables | `@PathVariable` parameters |
| Query Parameters | `@RequestParam` parameters (note `required`, `defaultValue`) |
| Response Type | Method return type or `ResponseEntity<T>` generic type |
| Response Codes | `@ResponseStatus`, explicit `ResponseEntity.status()` calls |
| Security | `@PreAuthorize`, `@Secured`, `@RolesAllowed` annotations |

#### 2.2 SOAP API Detection

Look for these patterns:

```java
// SOAP endpoints
@Endpoint
@WebService
@PayloadRoot(namespace = "...", localPart = "...")
@ResponsePayload
@WebMethod

// WSDL definitions
// XSD schemas in src/main/resources/
```

**Extract for each SOAP operation:**
| Field | Source |
|-------|--------|
| Operation Name | `@PayloadRoot` localPart or `@WebMethod` operationName |
| Namespace | `@PayloadRoot` namespace |
| Request Type | `@RequestPayload` parameter type |
| Response Type | Return type annotated with `@ResponsePayload` |
| WSDL Location | From configuration or `@WebService` wsdlLocation |

#### 2.3 GraphQL API Detection

Look for these patterns:

```java
// Spring GraphQL
@Controller with @QueryMapping, @MutationMapping, @SubscriptionMapping
@SchemaMapping
@BatchMapping

// graphql-java / graphql-kickstart
@Component implementing GraphQLQueryResolver, GraphQLMutationResolver
GraphQLSchema bean definitions

// Schema files
*.graphqls files in resources/
```

**Extract for each GraphQL operation:**
| Field | Source |
|-------|--------|
| Operation Type | Query / Mutation / Subscription |
| Operation Name | Method name or schema definition |
| Input Types | Parameter types |
| Return Type | Method return type |
| Schema Definition | From `.graphqls` files |

#### 2.4 Validation Rules Extraction

Trace each request DTO and extract ALL validation annotations:

```java
// Standard JSR-380 (Bean Validation)
@NotNull, @NotBlank, @NotEmpty
@Size(min = X, max = Y)
@Min(value), @Max(value)
@Email
@Pattern(regexp = "...")
@Positive, @PositiveOrZero, @Negative, @NegativeOrZero
@Past, @PastOrPresent, @Future, @FutureOrPresent
@Digits(integer = X, fraction = Y)

// Nested validation
@Valid — triggers validation on nested objects

// Custom validators
@Constraint(validatedBy = CustomValidator.class)
→ Read the CustomValidator.isValid() method to understand the rule

// Group-based validation
@Validated(GroupName.class)
```

**For each field in request DTOs, document:**
```
| Field Name | Type | Validations | Description |
```

---

### Phase 3: Message Flow Analysis

#### 3.1 Kafka

**Producers — look for:**
```java
KafkaTemplate.send(topic, key, message)
KafkaTemplate.sendDefault(message)
@SendTo("topic-name")
// Also check ProducerRecord construction
```

**Consumers — look for:**
```java
@KafkaListener(topics = "topic-name", groupId = "...")
@KafkaListener(topicPattern = "...")
// Check containerFactory for batch vs single
```

**Extract:**
| Field | Source |
|-------|--------|
| Topic Name | From annotation value or properties `${topic.name}` → resolve from application.yml |
| Producer Service | Service containing KafkaTemplate usage |
| Consumer Service | Service containing @KafkaListener |
| Message Schema | The Java class being serialized/deserialized (check serializer/deserializer config) |
| Consumer Group | From `groupId` parameter |
| Error Handling | `@RetryableTopic`, `DeadLetterPublishingRecoverer`, error handlers |

#### 3.2 RabbitMQ

**Producers — look for:**
```java
RabbitTemplate.convertAndSend(exchange, routingKey, message)
AmqpTemplate.convertAndSend(...)
```

**Consumers — look for:**
```java
@RabbitListener(queues = "queue-name")
@RabbitHandler
```

**Extract:**
| Field | Source |
|-------|--------|
| Exchange | From send() call or `@Exchange` in `@QueueBinding` |
| Queue | From `@RabbitListener` queues or `@Queue` |
| Routing Key | From send() call or `@QueueBinding` key |
| Message Type | Serialized/deserialized Java class |
| Producer Service | Service containing RabbitTemplate usage |
| Consumer Service | Service containing @RabbitListener |

---

### Phase 4: Database Analysis

For each service, identify database interactions:

**Entity Detection:**
```java
@Entity
@Table(name = "table_name", schema = "schema_name")
@Document(collection = "collection_name")  // MongoDB
```

**Extract per entity:**
| Field | Source |
|-------|--------|
| Table/Collection Name | `@Table` name or `@Document` collection |
| Columns/Fields | `@Column`, field declarations |
| Primary Key | `@Id`, `@GeneratedValue` strategy |
| Relationships | `@OneToMany`, `@ManyToOne`, `@ManyToMany`, `@OneToOne` — note fetch type and cascade |
| Indexes | `@Index`, `@Table(indexes = ...)` |

**Repository Detection:**
```java
public interface XxxRepository extends JpaRepository<Entity, IdType>
public interface XxxRepository extends CrudRepository<Entity, IdType>
public interface XxxRepository extends MongoRepository<Entity, IdType>

// Custom queries
@Query("SELECT ... FROM ...")
@Query(value = "...", nativeQuery = true)
// Derived query methods: findByXxxAndYyy(...)
```

---

### Phase 5: End-to-End Flow Tracing

This is the **most critical phase**. Trace complete business flows across services.

**Algorithm:**

1. **Identify entry points**: External-facing API endpoints (usually in gateway or BFF services)
2. **Follow the call chain**:
   - Controller → Service → (external call / message publish / DB operation)
   - For each external call (Feign/RestTemplate/WebClient/SOAP client) → find the target service's controller
   - For each message publish → find the consumer in another service
   - For each DB operation → note the entity and operation type (CREATE/READ/UPDATE/DELETE)
3. **Track data transformations**: Note when DTOs are mapped to entities, when data shape changes
4. **Identify decision points**: `if/else`, `switch`, exception handling that branch the flow
5. **Identify parallel operations**: `@Async`, `CompletableFuture`, parallel message sends
6. **Identify transaction boundaries**: `@Transactional`, saga patterns

**For each E2E flow, document:**
- **Flow Name**: A descriptive business name (e.g., "Order Placement Flow")
- **Trigger**: What initiates the flow (API call, scheduled job, message)
- **Services Involved**: Ordered list of services participating
- **Steps**: Detailed sequence of actions
- **Happy Path**: Normal successful execution
- **Error Paths**: Exception/error handling flows
- **Compensating Actions**: Rollback or compensation logic

---

### Phase 6: Documentation Generation

Generate the following output files in the designated output directory:

#### 6.1 System Overview (`00-system-overview.md`)

Use the template from `templates/system-overview-template.md`:
- Architecture diagram showing all services and their connections
- Service catalog with descriptions
- Database catalog
- Message topic/queue catalog

#### 6.2 E2E Flow Documents (`flows/XX-flow-name.md`)

For **each identified flow**, create a separate file using `templates/flow-template.md`:
- Business purpose
- Activity diagram (Mermaid) with swimlanes
- Step-by-step description
- Related APIs with validation
- Related message topics
- Error handling

#### 6.3 API Catalog (`api/XX-service-name-api.md`)

For **each service**, create an API catalog using `templates/api-catalog-template.md`:
- All endpoints grouped by resource
- Full request/response schemas
- Validation rules table
- Error responses

---

## Activity Diagram Guidelines

### Swimlane Rules

- Each **swimlane** represents either a **system/service** or a **database**
- Database swimlanes should be named as `{Service Name} DB` (e.g., "Order DB")
- Do NOT create swimlanes for individual classes or layers within a service

### Diagram Detail Level

Each action node should represent ONE of:
- **API Call**: `POST /api/v1/orders` — include HTTP method and path
- **Validation**: `Validate order request` — reference the validation rules
- **Business Logic**: `Calculate total price` — describe the computation
- **DB Operation**: `INSERT order record` — specify operation type and entity
- **Message Publish**: `Publish to order.created topic` — include topic name
- **Message Consume**: `Consume from order.created topic` — include topic name
- **External Call**: `Call Payment Service: POST /api/v1/payments` — include target and endpoint
- **Error Handling**: `Return 400: Invalid request` — include error type

### Mermaid Syntax for Activity Diagrams

Use `flowchart TD` (top-down) with `subgraph` for swimlanes:

```mermaid
flowchart TD
    subgraph GW["API Gateway"]
        A[Receive POST /api/v1/orders] --> B[Authenticate & authorize request]
        B --> C[Route to Order Service]
    end

    subgraph OS["Order Service"]
        C --> D{Validate order request}
        D -->|Invalid| E[Return 400: Validation errors]
        D -->|Valid| F[Map DTO to entity]
        F --> G[Calculate total price]
    end

    subgraph ODB["Order DB"]
        G --> H[(INSERT into orders table)]
        H --> I[(INSERT into order_items table)]
    end

    subgraph OS2["Order Service"]
        I --> J[Publish to order.created topic]
        J --> K[Return 201: Order created response]
    end

    subgraph PS["Payment Service"]
        J -.->|Kafka: order.created| L[Consume order.created event]
        L --> M[Create payment record]
    end

    subgraph PDB["Payment DB"]
        M --> N[(INSERT into payments table)]
    end

    style GW fill:#4A90D9,color:#fff
    style OS fill:#7B68EE,color:#fff
    style OS2 fill:#7B68EE,color:#fff
    style ODB fill:#2E8B57,color:#fff
    style PS fill:#E8912D,color:#fff
    style PDB fill:#2E8B57,color:#fff
```

### Styling Convention

| Swimlane Type | Color | Description |
|---------------|-------|-------------|
| API Gateway | `#4A90D9` (Blue) | Entry point services |
| Backend Service | `#7B68EE` (Purple) | Business logic services |
| Database | `#2E8B57` (Green) | Data stores |
| External System | `#E8912D` (Orange) | Third-party integrations |
| Message Broker | `#DC143C` (Red) | Kafka/RabbitMQ topics |

### Decision Nodes

Use `{Decision Text}` for conditional branching:
```
D{Is payment valid?}
D -->|Yes| E[Process payment]
D -->|No| F[Reject payment]
```

### Async / Message Flows

Use dotted arrows `-.->` for asynchronous message flows:
```
A -.->|Kafka: topic.name| B
```

Use solid arrows `-->` for synchronous calls:
```
A --> B
```

---

## Output Directory Structure

```
output/
├── 00-system-overview.md
├── flows/
│   ├── 01-order-placement-flow.md
│   ├── 02-payment-processing-flow.md
│   ├── 03-inventory-update-flow.md
│   └── ...
└── api/
    ├── 01-order-service-api.md
    ├── 02-payment-service-api.md
    ├── 03-inventory-service-api.md
    └── ...
```

---

## Quality Checklist

Before finalizing output, verify:

- [ ] **Completeness**: Every API endpoint in code is documented
- [ ] **Accuracy**: Flow diagrams match actual code paths (check conditional logic)
- [ ] **Validation Coverage**: All `@Valid` DTOs have their constraints listed
- [ ] **Cross-service Links**: Every Feign/RestTemplate/WebClient call maps to a real endpoint in another service
- [ ] **Message Flows**: Every producer has a matching consumer documented
- [ ] **Database Operations**: All repository method calls in flows are documented
- [ ] **Error Handling**: Exception handlers and error responses are documented
- [ ] **Consistency**: Service names, topic names, and endpoint paths are consistent across all documents
- [ ] **Diagram Rendering**: All Mermaid diagrams use valid syntax and render correctly

---

## Edge Cases & Special Patterns

### Saga Pattern
If you detect saga orchestration (e.g., `SagaOrchestrator`, compensating transactions), document the complete saga with compensation flows.

### CQRS
If you detect Command Query Responsibility Segregation (separate read/write models), document both the command and query flows separately.

### Event Sourcing
If you detect event store patterns, document the event flow and projection/materialized view updates.

### Circuit Breaker
If you detect `@CircuitBreaker` (Resilience4j) or Hystrix, note the fallback behavior in the flow.

### Retry Logic
If you detect `@Retryable` or retry templates, note the retry configuration in the flow.

### Scheduled Jobs
If you detect `@Scheduled` methods, create separate flows for these triggered processes.

### Batch Processing
If you detect Spring Batch jobs, document the job flow (Reader → Processor → Writer).
