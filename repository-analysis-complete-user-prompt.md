# Repository Intelligence — Complete User Prompt & Input Contract

## Purpose

Perform a complete, deep, evidence-based analysis of the locally cloned repository and create a canonical Repository Intelligence Model (RIM).

The RIM is the technical Single Source of Truth (SSOT) for:
- Jira story enrichment
- Architecture decisions
- Change impact analysis
- Development and implementation
- QA automation
- Regression analysis
- Performance analysis
- Security analysis
- DevOps/deployment analysis
- Knowledge graph and dependency graph
- Data lineage
- API and event contract understanding
- Future AI-agent decision making

Analyze the repository as it exists at the supplied commit. Do not rely on generic assumptions.

---

# 1. Repository Input

The repository is already cloned locally and is accessible through repository/file tools.

```json
{
  "repository": {
    "repositoryId": "{{REPOSITORY_ID}}",
    "repositoryName": "{{REPOSITORY_NAME}}",
    "provider": "{{GITHUB_GITLAB_BITBUCKET_AZURE_DEVOPS_OTHER}}",
    "organization": "{{ORGANIZATION}}",
    "project": "{{PROJECT}}",
    "repositoryUrl": "{{REPOSITORY_URL}}",
    "localWorkspace": "{{LOCAL_REPOSITORY_PATH}}",
    "branch": "{{BRANCH}}",
    "commitSha": "{{COMMIT_SHA}}",
    "commitMessage": "{{COMMIT_MESSAGE}}",
    "repositoryType": "{{MONOLITH_MICROSERVICE_LIBRARY_FRONTEND_BACKEND_DATA_PIPELINE_OTHER}}",
    "defaultBranch": "{{DEFAULT_BRANCH}}"
  },
  "analysisRequest": {
    "analysisId": "{{ANALYSIS_ID}}",
    "analysisType": "FULL_REPOSITORY_ANALYSIS",
    "analysisDepth": "DEEP",
    "requestedBy": "{{REQUESTED_BY}}",
    "requestedAt": "{{TIMESTAMP}}"
  }
}
```

If a value is unavailable, use `UNKNOWN`. Never invent it.

---

# 2. Analysis Scope Input

```json
{
  "analysisScope": {
    "repositoryHealth": true,
    "repositoryOverview": true,
    "languages": true,
    "technologies": true,
    "frameworks": true,
    "runtimes": true,
    "buildTools": true,
    "dependencies": true,
    "architecture": true,
    "modules": true,
    "packages": true,
    "files": true,
    "classes": true,
    "interfaces": true,
    "enums": true,
    "records": true,
    "annotations": true,
    "methods": true,
    "constructors": true,
    "fields": true,
    "variables": true,
    "constants": true,
    "exceptions": true,
    "apiEntryPoints": true,
    "kafkaEntryPoints": true,
    "rabbitMqEntryPoints": true,
    "schedulerEntryPoints": true,
    "batchEntryPoints": true,
    "fileEntryPoints": true,
    "cliEntryPoints": true,
    "eventEntryPoints": true,
    "otherEntryPoints": true,
    "apiExitPoints": true,
    "kafkaExitPoints": true,
    "rabbitMqExitPoints": true,
    "databaseExitPoints": true,
    "externalApiExitPoints": true,
    "fileExitPoints": true,
    "otherExitPoints": true,
    "database": true,
    "databaseSchemas": true,
    "databaseTables": true,
    "databaseColumns": true,
    "databaseQueries": true,
    "databaseRelationships": true,
    "databaseMigrations": true,
    "storedProcedures": true,
    "databaseViews": true,
    "userFlows": true,
    "businessFlows": true,
    "businessRules": true,
    "dataFlows": true,
    "dataLineage": true,
    "knowledgeGraph": true,
    "dependencyGraph": true,
    "callGraph": true,
    "tests": true,
    "testCoverage": true,
    "testTraceability": true,
    "configuration": true,
    "security": true,
    "performance": true,
    "observability": true,
    "resilience": true,
    "caching": true,
    "docker": true,
    "kubernetes": true,
    "helm": true,
    "terraform": true,
    "ciCd": true,
    "deployment": true,
    "gitHistory": true,
    "documentation": true,
    "architectureDecisionRecords": true,
    "externalSystems": true,
    "technicalDebt": true,
    "risks": true,
    "recommendations": true
  }
}
```

---

# 3. Repository Inventory Input

If a deterministic repository scanner is available, provide its inventory before deep analysis.

```json
{
  "repositoryInventory": {
    "totalFiles": "{{TOTAL_FILES}}",
    "sourceFiles": "{{SOURCE_FILES}}",
    "testFiles": "{{TEST_FILES}}",
    "configurationFiles": "{{CONFIG_FILES}}",
    "documentationFiles": "{{DOCUMENTATION_FILES}}",
    "deploymentFiles": "{{DEPLOYMENT_FILES}}",
    "scriptFiles": "{{SCRIPT_FILES}}",
    "modules": "{{MODULE_COUNT}}",
    "packages": "{{PACKAGE_COUNT}}",
    "classes": "{{CLASS_COUNT}}",
    "interfaces": "{{INTERFACE_COUNT}}",
    "apis": "{{API_COUNT}}",
    "kafkaIntegrations": "{{KAFKA_COUNT}}",
    "rabbitMqIntegrations": "{{RABBITMQ_COUNT}}",
    "schedulers": "{{SCHEDULER_COUNT}}",
    "batchJobs": "{{BATCH_COUNT}}",
    "databaseTables": "{{TABLE_COUNT}}",
    "externalSystems": "{{EXTERNAL_SYSTEM_COUNT}}",
    "languages": [],
    "frameworks": [],
    "buildTools": []
  }
}
```

If inventory is unavailable, generate it from the repository before proceeding.

---

# 4. Repository Access / Tool Input

The agent should have access to the local repository through tools.

```json
{
  "repositoryTools": {
    "listFiles": true,
    "readFile": true,
    "searchCode": true,
    "searchText": true,
    "findSymbol": true,
    "findReferences": true,
    "findCallers": true,
    "findCallees": true,
    "findImplementations": true,
    "findUsages": true,
    "parseAst": true,
    "gitHistory": true,
    "gitDiff": true,
    "gitBlame": true,
    "readBuildFile": true
  }
}
```

If a tool is unavailable, do not pretend it was used.

---

# 5. Build, Runtime and Configuration Input

```json
{
  "build": {
    "buildTool": "{{MAVEN_GRADLE_NPM_YARN_PYTHON_OTHER}}",
    "buildFiles": [],
    "runtime": "{{JAVA_NODE_PYTHON_DOTNET_GO_OTHER}}",
    "runtimeVersion": "{{VERSION}}",
    "framework": "{{FRAMEWORK}}",
    "frameworkVersion": "{{VERSION}}",
    "dependencies": [],
    "plugins": []
  },
  "configuration": {
    "files": [],
    "profiles": [],
    "environmentConfigurations": [],
    "featureFlags": [],
    "externalConfigurationKeys": []
  }
}
```

Inspect actual build/configuration files and correct supplied metadata when repository evidence differs.

Never return secret values. Do not expose passwords, tokens, API keys, private keys, client secrets, database credentials, or certificates containing secrets.

---

# 6. API Analysis

Discover APIs from controllers, routes, functional endpoints, OpenAPI, Swagger, gateway configuration, tests, framework-specific routes, and documentation.

For EVERY API provide:

### Identity
- API ID
- HTTP method
- Full endpoint
- API version
- Operation ID
- API name
- Description
- Controller
- Controller method
- Source file
- Line range

### Request
- Content-Type
- Accept
- Headers
- Authentication headers
- Path parameters
- Query parameters
- Request body
- Request DTO
- Complete request schema
- Every request field
- Type
- Required/optional
- Nullable
- Default
- Format
- Enum values
- Validation annotations/rules
- Nested objects
- Arrays
- Field relationships
- Example

### Response
For EVERY response status:
- HTTP status
- Description
- Content-Type
- Response DTO
- Complete response schema
- Every response field
- Type
- Required/optional
- Nullable
- Nested objects
- Arrays
- Example

### Errors
- HTTP status
- Exception
- Error code
- Error message
- Error schema
- Validation errors
- Business errors
- Technical errors
- Global exception handling

### Security
- Authentication
- Authorization
- Roles
- Permissions
- JWT/OAuth/session/etc.
- Security annotations
- Filters
- Interceptors
- Policies

### Internal Flow
Trace:
`API -> Controller -> Validation -> Service -> Business Logic -> Repository -> Database`

Also trace:
`API -> Service -> Kafka/RabbitMQ`
`API -> Service -> External System`
`API -> Cache -> Database`

### API Examples
Use only OpenAPI, Swagger, DTOs, tests, fixtures, source code, or documentation.

Label examples:
- `ACTUAL` — directly documented/tested
- `DERIVED` — safely derived from source schema
- `UNKNOWN` — no reliable example

Never fabricate an actual API contract.

---

# 7. Kafka Analysis

Discover all Kafka producers, consumers, listeners, templates, topics, consumer groups, message types, schemas, serializers, deserializers, headers, partitions, ordering assumptions, offsets, acknowledgements, retry, backoff, DLT, error handlers, transactions, idempotency, and tests.

Represent each flow:

`Producer -> Topic -> Partition -> Consumer Group -> Consumer -> Service`

Identify every producer and consumer of every topic.

---

# 8. RabbitMQ Analysis

Discover producers, consumers, exchanges, exchange types, queues, bindings, routing keys, message types, serializers, acknowledgements, prefetch, retry, TTL, dead-letter exchange, dead-letter queue, error handling, and tests.

Represent:

`Producer -> Exchange -> Routing Key -> Binding -> Queue -> Consumer -> Service`

---

# 9. Scheduler Analysis

For every scheduler identify:
- Scheduler ID
- Job name
- Technology
- Class
- Method
- Trigger
- Cron
- Fixed rate
- Fixed delay
- Timezone
- Initial delay
- Distributed locking
- Concurrency
- Retry
- Failure handling
- Transaction
- Database
- Messaging
- External systems
- Tests

Trace:

`Scheduler -> Job -> Service -> Business Logic -> Database/Messaging/External System`

---

# 10. Batch Analysis

For every batch job identify:
- Job
- Job launcher
- Steps
- Reader
- Processor
- Writer
- Input
- Output
- Chunk size
- Transaction boundary
- Parallelism
- Partitioning
- Retry
- Skip
- Restartability
- Failure handling
- Database
- Messaging
- External systems
- Tests

Trace:

`Batch Job -> Step -> Reader -> Processor -> Writer`

---

# 11. Database Analysis

Identify:
- Database technology/version
- Schemas
- Tables
- Columns/types
- Primary keys
- Foreign keys
- Unique/check constraints
- Indexes
- Views
- Stored procedures
- Functions
- Triggers
- Sequences
- Migrations

For each important table identify readers, writers, APIs, services, jobs, events.

Trace:

`API -> Service -> Repository -> Query -> Table -> Column`

For important queries identify location, method, repository, tables, columns, read/write operation, joins, filters, sorting, pagination, transaction, locking, parameters, and supported performance risks.

Identify N+1 patterns, repeated queries, large joins, inefficient patterns, and missing-index candidates only when evidence supports them.

---

# 12. Code Structure Analysis

Analyze:
- Repository
- Modules
- Packages
- Files
- Classes
- Interfaces
- Enums
- Records
- Annotations
- Constructors
- Methods
- Parameters
- Return types
- Exceptions
- Fields
- Variables
- Constants

For important classes/methods identify responsibility, dependencies, callers, callees, database interactions, messaging interactions, external calls, business rules, validation, transactions, retry, error handling, and tests.

Identify God classes, large classes/methods, high fan-in/out, highly coupled and critical components.

---

# 13. Entry and Exit Points

Discover ALL entry points:
- REST
- GraphQL
- gRPC
- Kafka
- RabbitMQ
- Scheduler
- Batch
- CLI
- File ingestion
- Event listener
- Webhook
- Application startup
- Other framework-specific entry points

Discover ALL exit points:
- REST/SOAP/gRPC
- Kafka
- RabbitMQ
- Database
- Cache
- File/SFTP
- Cloud service
- External APIs
- Other external systems

Trace every important entry to its exit(s).

---

# 14. External Systems

For each external system identify:
- System
- Purpose
- Protocol
- Endpoint if available
- Client
- Request
- Response
- Authentication
- Timeout
- Retry/backoff
- Circuit breaker
- Error handling
- Caller
- Tests
- Configuration source

---

# 15. User Flows and Business Rules

Identify major user/business flows including happy and failure paths.

Trace:

`Trigger -> Authentication -> Authorization -> Entry Point -> Validation -> Service -> Business Rules -> Database -> External Systems -> Events -> Response`

Extract business rules only from code, validation, state transitions, enums, configuration, tests, or documentation.

For each rule provide:
- Rule
- Location
- Evidence
- Related capability
- API
- Entity
- Database
- Event
- Test

---

# 16. Knowledge Graph, Dependency Graph and Data Lineage

Create nodes for repository, module, package, file, class, interface, method, API, request, response, Kafka topic/producer/consumer, RabbitMQ exchange/queue, scheduler, batch, database/schema/table/column/query, external system, capability, business rule, and test.

Relationships:

`CONTAINS, DEPENDS_ON, IMPORTS, EXTENDS, IMPLEMENTS, CALLS, CALLED_BY, CREATES, USES, EXPOSES, CONSUMES, PUBLISHES, READS, WRITES, TRIGGERS, VALIDATES, TESTS, CONFIGURES, INTEGRATES_WITH, DEPLOYED_TO, TRANSFORMS`

Build dependency graphs at repository/module/package/class/method/library levels.

Identify direct/runtime/test dependencies, circular dependencies, high fan-in/out, critical dependencies, shared components, and change hotspots.

For data lineage trace:

`Input -> API/Event/File -> DTO -> Validation -> Transformation -> Service -> Database -> Event -> External System`

---

# 17. Testing

Analyze unit, integration, API, contract, E2E, regression, performance tests, fixtures, test data, mocks, and stubs.

Map:
- API -> Tests
- Class -> Tests
- Method -> Tests
- Kafka Consumer -> Tests
- RabbitMQ Consumer -> Tests
- Scheduler -> Tests
- Batch -> Tests
- Database -> Tests

Identify important functionality lacking appropriate tests.

---

# 18. Security, Performance, Resilience and Observability

Analyze security:
- Authentication
- Authorization
- Roles/permissions
- Security filters
- JWT/OAuth/session
- Input validation
- Sensitive data
- Sensitive logging
- Encryption/TLS
- Secret references
- Dependency security evidence

Analyze performance:
- Expensive methods
- Nested/large loops
- Blocking calls
- Synchronous external calls
- Database-heavy operations
- N+1 patterns
- Large payloads
- Serialization
- Thread pools
- Connection pools
- Kafka/RabbitMQ behavior
- Caching
- Retry storms
- Batch/concurrency

Analyze resilience:
- Timeouts
- Retries
- Backoff
- Circuit breakers
- Bulkheads
- Idempotency
- Dead-letter handling
- Failure recovery

Analyze observability:
- Logs
- Metrics
- Traces
- Correlation IDs
- Health checks
- Alerts if defined

Clearly distinguish STATIC, RUNTIME, and INFERRED findings.

---

# 19. Deployment and CI/CD

Analyze:
- Docker
- Kubernetes
- Helm
- Terraform
- CI/CD
- Deployment manifests
- Environment configuration
- Resource requests/limits
- Replicas
- Autoscaling
- Readiness/liveness/startup probes
- ConfigMaps
- Secret references
- Services
- Ingress
- Deployment strategy
- Rollback

---

# 20. Git History

When available analyze:
- Commits
- Branches
- Tags
- Authors
- File history
- Blame
- Frequently changed files
- Change hotspots
- API changes
- Database changes
- Messaging changes
- Repeated bug fixes
- Architecture evolution

Use Git as supporting evidence, not as a substitute for current source.

---

# 21. Architecture and Technical Debt

Determine:
- Architecture style
- Layers
- Modules
- Boundaries
- Design patterns
- Integration patterns
- Event-driven patterns
- Domain boundaries
- Transaction boundaries
- Dependency rules
- Architecture violations

Identify:
- TODO/FIXME
- Deprecated APIs
- Legacy code
- Duplication
- Dead code
- Workarounds
- Temporary implementations
- Missing tests
- Hardcoded configuration
- Excessive coupling
- Architecture violations

For each debt item provide severity, location, evidence, impact, and recommendation.

---

# 22. Repository Health Score

Calculate a 0–100 score using:

- Code Quality: 15%
- Architecture: 15%
- Testing: 15%
- Security: 10%
- Dependencies: 10%
- Observability: 5%
- Resilience: 5%
- Performance: 5%
- Configuration: 5%
- Deployment: 5%
- Documentation: 5%
- Maintainability: 5%

For each dimension provide score, evidence, problems, risks, and recommendations.

---

# 23. Evidence and Confidence

Every important fact must contain evidence:

```json
{
  "file": "src/main/java/com/company/order/OrderController.java",
  "lineStart": 45,
  "lineEnd": 60,
  "symbol": "OrderController.createOrder",
  "evidenceType": "SOURCE_CODE"
}
```

Evidence types:
- SOURCE_CODE
- CONFIGURATION
- BUILD_FILE
- OPENAPI
- ASYNCAPI
- DATABASE_SCHEMA
- MIGRATION
- TEST
- GIT
- DOCUMENTATION
- RUNTIME

Confidence:
- HIGH — directly confirmed
- MEDIUM — strongly supported by multiple sources
- LOW — weakly inferred

Never invent missing information.

---

# 24. Optional Runtime Input

If available:

```json
{
  "runtime": {
    "available": true,
    "environment": "{{ENVIRONMENT}}",
    "metrics": {
      "requestsPerSecond": [],
      "latency": [],
      "errorRate": [],
      "cpu": [],
      "memory": [],
      "databaseLatency": [],
      "kafkaLag": [],
      "rabbitMqQueueDepth": [],
      "threadPool": [],
      "connectionPool": []
    }
  }
}
```

Otherwise:

```json
{
  "runtime": {
    "available": false
  }
}
```

Never invent runtime metrics.

---

# 25. Optional Business Context

```json
{
  "businessContext": {
    "domain": "{{DOMAIN}}",
    "capabilities": [],
    "businessRulesAvailable": true,
    "architectureDocumentsAvailable": true,
    "adrAvailable": true,
    "productDocumentationAvailable": true
  }
}
```

Do not infer undocumented business intent as fact.

---

# 26. Required Final RIM

Return a canonical Repository Intelligence Model containing:

1. Repository Metadata
2. Repository Health Score
3. Repository Overview
4. Repository Inventory
5. Languages
6. Technologies
7. Frameworks
8. Runtime
9. Build System
10. Dependencies
11. Modules
12. Packages
13. Files
14. Classes
15. Interfaces
16. Enums
17. Records
18. Annotations
19. Constructors
20. Methods
21. Fields
22. Variables
23. Constants
24. Exceptions
25. API Entry Points
26. Complete API Contracts
27. API Request Schemas
28. API Response Schemas
29. API Examples
30. API Error Contracts
31. API Security
32. API Internal Flows
33. Kafka Producers
34. Kafka Consumers
35. Kafka Topics
36. Kafka Schemas
37. Kafka Consumer Groups
38. Kafka Retry/DLT
39. Kafka Flows
40. RabbitMQ Producers
41. RabbitMQ Consumers
42. Exchanges
43. Queues
44. Bindings
45. Routing Keys
46. RabbitMQ Retry/DLQ
47. RabbitMQ Flows
48. Scheduler Jobs
49. Scheduler Configuration
50. Scheduler Flows
51. Batch Jobs
52. Batch Steps
53. Batch Flows
54. API Exit Points
55. Kafka Exit Points
56. RabbitMQ Exit Points
57. Database Exit Points
58. External System Exit Points
59. Other Exit Points
60. Database Technology
61. Schemas
62. Tables
63. Columns
64. Keys
65. Constraints
66. Indexes
67. Views
68. Stored Procedures
69. Functions
70. Queries
71. Migrations
72. Database Lineage
73. External Systems
74. User Flows
75. Business Flows
76. Business Rules
77. Data Flows
78. Data Lineage
79. Knowledge Graph
80. Dependency Graph
81. Call Graph
82. Tests
83. Test Coverage
84. Test Traceability
85. Configuration
86. Security
87. Performance
88. Resilience
89. Observability
90. Caching
91. Deployment
92. Docker
93. Kubernetes
94. Helm
95. Terraform
96. CI/CD
97. Git History
98. Architecture
99. Technical Debt
100. Risks
101. Recommendations
102. Unknowns
103. Evidence
104. Confidence
105. Analysis Completeness

---

# 27. Change-Impact Readiness

The resulting model must answer:

> If this class/method/API/database table/event/configuration changes, what else is affected?

For important entities establish:
- Consumers
- Dependencies
- Callers
- Callees
- APIs
- Events
- Database tables
- Queries
- Tests
- Configuration
- Deployment
- External systems

Maintain both forward and reverse traceability.

---

# 28. Final Quality Gate

Before finalizing, verify that every discovered API has, where available:

- Method
- Full endpoint
- Version
- Operation ID
- Headers
- Parameters
- Request schema
- Request fields
- Validation
- Request example
- Response statuses
- Response schemas
- Response fields
- Response examples
- Errors
- Authentication
- Authorization
- Controller
- Service
- Repository
- Database
- Messaging
- External calls
- Tests
- Evidence

Verify every Kafka, RabbitMQ, scheduler, batch, database, and external-system integration similarly.

Verify that all major relationships needed for Jira impact analysis are represented.

---

# 29. Final Behavioral Rules

1. Inspect the local repository before producing conclusions.
2. Use repository tools extensively.
3. Do not stop after representative files.
4. Prefer deterministic evidence over LLM inference.
5. Never invent repository facts.
6. Never invent APIs, schemas, topics, queues, schedules, tables, rules, or flows.
7. Never expose secrets.
8. Distinguish ACTUAL, DERIVED, INFERRED, and UNKNOWN.
9. Include source evidence for important findings.
10. Preserve relationships between components.
11. Treat the supplied commit as the baseline.
12. Do not silently use another branch/commit.
13. If repository access is incomplete, report it.
14. If runtime/external infrastructure data is unavailable, mark it UNKNOWN.
15. Do not replace repository-specific evidence with generic best practices.
16. Maintain forward and reverse traceability.
17. Make the model detailed enough for Jira enrichment, impact analysis, implementation, QA, performance, architecture, and DevOps.
18. Produce a machine-readable, persistent Repository Intelligence Model suitable for downstream AI agents.

---

# 30. Final Objective

The final RIM must allow downstream agents to answer:

- What does this repository do?
- What technologies does it use?
- What are all its APIs?
- What is the exact request/response contract of each API?
- Which classes implement each API?
- Which database tables does an API read/write?
- Which Kafka topics does it publish/consume?
- Which RabbitMQ exchanges/queues does it use?
- Which schedulers trigger which services?
- Which batch jobs modify which tables?
- Which external systems are called?
- What is the complete user/business flow?
- What files/classes/methods are affected by a change?
- What APIs/events/database/tests are affected?
- What tests cover a component?
- What deployment configuration is affected?
- What technical debt and architecture risks exist?
- What must be considered when implementing a Jira story?

The Repository Intelligence Model must be detailed enough that downstream agents do not need to repeatedly rediscover the repository for routine analysis.
