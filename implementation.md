# AIDLC GitHub MCP Server — Implementation Specification

## 1. Purpose

This document defines the implementation architecture for a GitHub-backed **AI Development Lifecycle (AIDLC) MCP Server**.

The platform is designed for repositories containing:

- Java / Spring Boot
- .NET / C#
- Python
- JavaScript
- TypeScript
- Angular
- React
- Node.js
- XML
- JSON
- YAML
- SQL
- Docker
- Kubernetes
- GitHub Actions

The core design principle is:

> GitHub MCP provides access to GitHub. The AIDLC MCP Server provides software-system understanding, reasoning, impact analysis, controlled modification, validation, and lifecycle traceability.

The MCP layer is an AI-facing interface over a deeper **Software Intelligence Platform**.

---

# 2. Goals

## Primary goals

1. Discover and index repositories.
2. Understand multiple programming languages.
3. Build a language-neutral software model.
4. Build dependency, call, API, data, UI, test, and architecture graphs.
5. Build a Software Knowledge Graph.
6. Provide hybrid semantic/code/graph search.
7. Perform change-impact analysis.
8. Map requirements to architecture, APIs, code, tests, and deployment.
9. Support AI-assisted design and implementation.
10. Safely modify repositories.
11. Build, test, lint, scan, and validate changes.
12. Create and review pull requests.
13. Diagnose CI/CD failures.
14. Maintain AIDLC traceability.
15. Provide evidence and confidence for AI-generated conclusions.

---

# 3. Non-goals

The platform should not:

- Treat GitHub REST endpoints as the entire product.
- Expose hundreds of language-specific primitive tools.
- Allow unrestricted shell execution.
- Allow unrestricted production deployment.
- Treat inferred architecture as guaranteed truth.
- Re-index entire repositories for every MCP request.
- Put the entire repository into an LLM context window.

---

# 4. High-level architecture

```text
                         AI Agent / IDE
                               |
                               | MCP
                               v
                 +---------------------------+
                 |      AIDLC MCP Server     |
                 |        Spring Boot        |
                 +-------------+-------------+
                               |
        +----------------------+----------------------+
        |                      |                      |
        v                      v                      v
 +-------------+      +-------------------+    +-------------+
 | GitHub      |      | Intelligence      |    | AIDLC       |
 | Adapter     |      | Engine            |    | Engine      |
 +------+------+      +---------+---------+    +------+------+
        |                       |                     |
        v                       v                     v
 GitHub API             AST / Symbols / Graph    Requirements
 GitHub Webhooks         Dependency Analysis     Design
 Issues / PRs            API Analysis            Planning
 Actions                 Test Analysis           Traceability
 Security                Data Flow              Validation
        |                       |                     |
        +-----------------------+---------------------+
                                |
                                v
                  +-----------------------------+
                  | Software Knowledge Graph    |
                  +-----------------------------+
                     |           |           |
                     v           v           v
                   Graph      Vector       Search
                     DB         DB          Index
```

---

# 5. Core architectural layers

```text
MCP Layer
    |
Application / Orchestration Layer
    |
Domain Intelligence Layer
    |
Language / Framework Analysis Layer
    |
Repository Ingestion Layer
    |
Persistence / Indexing Layer
    |
GitHub / Git / Execution Infrastructure
```

---

# 6. Recommended Spring Boot modules

```text
aidlc-mcp-server/
|
+-- aidlc-mcp-api/
|
+-- aidlc-mcp-server/
|
+-- aidlc-github/
|
+-- aidlc-repository/
|
+-- aidlc-parser/
|
+-- aidlc-symbol/
|
+-- aidlc-dependency/
|
+-- aidlc-architecture/
|
+-- aidlc-api/
|
+-- aidlc-frontend/
|
+-- aidlc-data/
|
+-- aidlc-config/
|
+-- aidlc-test/
|
+-- aidlc-graph/
|
+-- aidlc-search/
|
+-- aidlc-impact/
|
+-- aidlc-security/
|
+-- aidlc-git/
|
+-- aidlc-aidlc/
|
+-- aidlc-execution/
|
+-- aidlc-persistence/
|
+-- aidlc-common/
```

---

# 7. Package structure

```text
com.yourcompany.aidlc
|
+-- mcp
|   +-- tools
|   +-- resources
|   +-- prompts
|   +-- security
|
+-- github
|   +-- GitHubClient
|   +-- RepositoryClient
|   +-- PullRequestClient
|   +-- IssueClient
|   +-- ActionsClient
|
+-- repository
|   +-- RepositoryAnalyzer
|   +-- RepositorySnapshot
|   +-- RepositoryMetadata
|
+-- parser
|   +-- LanguageParser
|   +-- JavaParser
|   +-- CSharpParser
|   +-- PythonParser
|   +-- TypeScriptParser
|   +-- JavaScriptParser
|   +-- XmlParser
|   +-- JsonParser
|   +-- YamlParser
|   +-- SqlParser
|
+-- symbol
+-- dependency
+-- architecture
+-- api
+-- frontend
+-- data
+-- configuration
+-- test
+-- graph
+-- search
+-- impact
+-- security
+-- aidlc
+-- execution
+-- git
+-- persistence
```

---

# 8. MCP toolset taxonomy

Organize tools into the following toolsets:

```text
repository
code
symbol
dependency
architecture
api
frontend
data
configuration
test
git
github
issue
pull_request
actions
security
knowledge_graph
search
impact
requirement
design
implementation
validation
documentation
aidlc
```

Do not expose every tool simultaneously if the client supports capability/toolset filtering.

Recommended modes:

```text
developer:
  repository, code, symbol, search

architecture:
  architecture, dependency, api, data, knowledge_graph

implementation:
  code, symbol, impact, test, implementation, validation

review:
  git, impact, security, test, pull_request

aidlc:
  requirement, architecture, design, implementation,
  validation, security, traceability
```

---

# 9. Standard response envelope

Use a consistent response model.

```json
{
  "success": true,
  "requestId": "req-123",
  "repository": {
    "owner": "acme",
    "name": "order-service",
    "ref": "main",
    "commitSha": "abc123"
  },
  "data": {},
  "warnings": [],
  "errors": [],
  "metadata": {
    "generatedAt": "2026-08-10T20:00:00Z",
    "analysisVersion": "1.0",
    "indexVersion": "42"
  }
}
```

For analytical responses, include:

```text
summary
entities
relationships
evidence
confidence
```

---

# 10. Canonical entity model

Every discovered software object must have a stable identity.

Example:

```json
{
  "id": "symbol:repo:order-service:OrderService:createOrder",
  "type": "METHOD",
  "name": "createOrder",
  "repository": "order-service",
  "file": "src/main/java/com/acme/order/OrderService.java",
  "language": "JAVA",
  "startLine": 42,
  "endLine": 89
}
```

Recommended common fields:

```text
id
type
name
repository
module
file
language
framework
startLine
endLine
signature
parentId
visibility
documentation
annotations
metadata
```

---

# 11. Repository discovery capabilities

## Tools

```text
repository.get
repository.analyze
repository.get_tree
repository.get_file
repository.get_files
repository.search_files
repository.detect_languages
repository.detect_frameworks
repository.detect_modules
repository.detect_build_system
repository.detect_architecture
repository.get_configuration
```

## `repository.analyze`

### Request

```json
{
  "repository": {
    "owner": "acme",
    "name": "order-service",
    "ref": "main"
  },
  "options": {
    "includeArchitecture": true,
    "includeApis": true,
    "includeDependencies": true,
    "includeTests": true,
    "includeSecurity": true
  }
}
```

### Response

```json
{
  "repository": {
    "id": "repo:acme:order-service",
    "name": "order-service"
  },
  "languages": [
    {
      "language": "JAVA",
      "percentage": 72.4
    },
    {
      "language": "TYPESCRIPT",
      "percentage": 18.2
    },
    {
      "language": "YAML",
      "percentage": 9.4
    }
  ],
  "frameworks": [
    "Spring Boot",
    "Angular"
  ],
  "architecture": "MICROSERVICE",
  "modules": 8,
  "symbols": 3821,
  "apis": 142,
  "dependencies": 213,
  "tests": 821
}
```

---

# 12. Multi-language parser framework

Create a common abstraction.

```java
public interface LanguageAnalyzer {

    boolean supports(Language language);

    ParseResult parse(SourceFile file);

    List<Symbol> extractSymbols(SourceFile file);

    List<Dependency> extractDependencies(SourceFile file);

    List<Reference> extractReferences(SourceFile file);

    List<ApiEndpoint> extractApis(SourceFile file);

    List<TestCase> extractTests(SourceFile file);
}
```

Implement:

```text
JavaLanguageAnalyzer
CSharpLanguageAnalyzer
PythonLanguageAnalyzer
TypeScriptLanguageAnalyzer
JavaScriptLanguageAnalyzer
XmlLanguageAnalyzer
JsonLanguageAnalyzer
YamlLanguageAnalyzer
SqlLanguageAnalyzer
DockerfileAnalyzer
GitHubActionsAnalyzer
```

---

# 13. Language support strategy

| Technology | Primary analysis approach | Framework analysis |
|---|---|---|
| Java | AST + symbol analysis | Spring Boot, JPA, Kafka, Security |
| C# | Roslyn | ASP.NET Core, EF Core |
| Python | Python AST / tree-sitter | FastAPI, Django, Flask |
| TypeScript | TypeScript Compiler API / tree-sitter | Angular, NestJS |
| JavaScript | TypeScript/Babel/tree-sitter | Node, Express |
| React | TS/JS AST + JSX | React Router, state libraries |
| Angular | TypeScript + Angular compiler | Angular components/routes/services |
| XML | XML parser | Spring, Maven, config, SOAP |
| JSON | JSON parser | package/config/API schema |
| YAML | YAML parser | Kubernetes, Docker Compose, Actions |
| SQL | SQL parser | PostgreSQL/MySQL/etc. |
| Docker | Dockerfile parser | Containers |
| GitHub Actions | YAML + semantic workflow parser | CI/CD |

---

# 14. Framework analyzer abstraction

Separate language analysis from framework analysis.

```java
public interface FrameworkAnalyzer {

    boolean supports(RepositoryContext context);

    ArchitectureModel analyze(RepositoryContext context);

    List<ApiEndpoint> discoverApis(RepositoryContext context);

    List<Component> discoverComponents(RepositoryContext context);
}
```

Implement:

```text
SpringBootAnalyzer
DotNetAnalyzer
AspNetCoreAnalyzer
AngularAnalyzer
ReactAnalyzer
NodeAnalyzer
ExpressAnalyzer
NestJsAnalyzer
```

---

# 15. Canonical software model

All parsers should map to a language-neutral model.

```text
Repository
Module
Directory
File
Package
Class
Interface
Enum
Function
Method
Variable
Component
Page
Route
Service
API
Endpoint
Event
Message
Topic
Database
Table
Column
Entity
DTO
Schema
Configuration
EnvironmentVariable
Dependency
Library
Test
TestSuite
Requirement
Feature
UserStory
AcceptanceCriteria
Architecture
ArchitectureDecision
Issue
PullRequest
Commit
Workflow
WorkflowJob
Deployment
Release
SecurityFinding
Vulnerability
UserFlow
```

---

# 16. Code intelligence tools

```text
code.search
code.semantic_search
code.get
code.analyze
```

Example:

```json
{
  "repository": "acme/order-service",
  "query": "code responsible for retrying failed payments",
  "searchMode": "HYBRID",
  "filters": {
    "languages": [
      "JAVA",
      "TYPESCRIPT"
    ],
    "paths": [
      "src/**"
    ]
  },
  "limit": 20
}
```

Response should include:

```text
entityId
type
file
line
score
reason
snippet
```

---

# 17. Symbol intelligence tools

```text
symbol.find
symbol.get
symbol.references
symbol.implementations
symbol.overrides
symbol.callers
symbol.callees
symbol.class_hierarchy
symbol.documentation
```

The API must be language-neutral.

Do not create separate tools such as:

```text
get_java_class
get_csharp_class
get_python_class
get_typescript_class
```

Use:

```text
symbol.get
```

and select the appropriate analyzer internally.

---

# 18. Dependency intelligence

Three graphs must be supported.

## Build dependency graph

```text
order-service
  |
  +-- spring-boot
  +-- jackson
  +-- postgres
  +-- kafka
```

## Code dependency graph

```text
OrderController
      |
      v
OrderService
      |
      v
OrderRepository
```

## Repository/service dependency graph

```text
order-ui
   |
   v
order-api
   |
   v
order-service
   |
   +--> payment-service
   +--> inventory-service
```

## Tools

```text
dependency.get
dependency.dependents
dependency.graph
dependency.find
dependency.unused
dependency.circular
dependency.conflicts
dependency.risk
```

---

# 19. Call graph

## Tools

```text
callgraph.get
callgraph.callers
callgraph.callees
callgraph.execution_path
callgraph.request_flow
callgraph.event_flow
```

Example:

```text
POST /orders
      |
      v
OrderController.createOrder()
      |
      v
OrderService.createOrder()
      |
      +----> CustomerService.validate()
      |
      +----> InventoryService.reserve()
      |
      +----> PaymentService.authorize()
      |
      v
OrderRepository.save()
```

---

# 20. Architecture intelligence

## Tools

```text
architecture.analyze
architecture.get
architecture.components
architecture.modules
architecture.layers
architecture.services
architecture.external_systems
architecture.patterns
architecture.violations
```

Architecture output should identify:

```text
applications
services
modules
components
layers
bounded contexts
external systems
databases
queues
topics
APIs
caches
cloud resources
```

Example violation:

```json
{
  "type": "LAYER_VIOLATION",
  "source": "OrderController",
  "target": "OrderRepository",
  "expectedPath": [
    "Controller",
    "Service",
    "Repository"
  ]
}
```

---

# 21. API intelligence

Support:

```text
REST
GraphQL
OpenAPI
Swagger
AsyncAPI
JSON Schema
XML Schema
WSDL
gRPC
Protobuf
Avro
Kafka
RabbitMQ
SQS
SNS
Azure Service Bus
```

## Tools

```text
api.discover
api.get
api.search
api.contract
api.request_model
api.response_model
api.consumers
api.producers
api.trace
api.validate_contract
api.compare_contracts
api.breaking_changes
```

---

# 22. API trace model

For:

```text
POST /orders
```

return:

```text
API
 |
 v
Controller
 |
 v
Service
 |
 +--> Inventory
 |
 +--> Payment
 |
 v
Repository
 |
 v
Database
```

Also identify:

```text
frontend consumers
service consumers
external consumers
tests
documentation
```

---

# 23. Frontend intelligence

Normalize frontend concepts:

```text
Component
Page
Route
Service
Hook
Store
State
API Client
Form
Event
Selector
Model
```

## Tools

```text
frontend.routes
frontend.route
frontend.component
frontend.component_usage
frontend.component_dependencies
frontend.api_usage
frontend.state_usage
frontend.ui_flow
frontend.ui_to_api
```

Example:

```text
/orders
   |
   v
OrdersPage
   |
   v
OrdersComponent
   |
   v
OrderService
   |
   v
GET /api/orders
```

---

# 24. User-flow intelligence

## Tools

```text
userflow.discover
userflow.get
userflow.trace
userflow.entry_points
userflow.dependencies
```

Example:

```text
User
 |
 | Login
 v
LoginPage
 |
 v
AuthService
 |
 v
POST /auth/login
 |
 v
AuthController
 |
 v
AuthService
 |
 v
UserRepository
 |
 v
Database
```

---

# 25. Data intelligence

## Tools

```text
data.discover_models
data.database_schema
data.table
data.entity
data.relationships
data.trace_field
data.trace_flow
data.field_consumers
data.field_producers
```

Example:

```text
customer.email
      |
      v
CustomerEntity.email
      |
      v
CustomerDTO.email
      |
      v
GET /customers
      |
      v
CustomerComponent
```

---

# 26. Configuration intelligence

Parse:

```text
application.yml
application.properties
appsettings.json
.env
package.json
package-lock.json
tsconfig.json
angular.json
pom.xml
build.gradle
requirements.txt
pyproject.toml
Dockerfile
docker-compose.yml
Helm values
Kubernetes YAML
GitHub Actions YAML
```

## Tools

```text
configuration.discover
configuration.get
configuration.usage
configuration.trace_environment_variable
configuration.conflicts
configuration.analyze
```

---

# 27. Test intelligence

## Tools

```text
test.discover
test.for_symbol
test.for_api
test.for_requirement
test.coverage
test.gaps
test.untested_code
test.quality
test.for_change
```

Important output:

```text
Existing tests
Recommended tests
Missing scenarios
Coverage
Affected test suites
```

---

# 28. Git intelligence

## Tools

```text
git.commit
git.commits
git.search_commits
git.file_history
git.blame
git.compare_commits
git.compare_branches
git.changed_files
git.introducing_commit
git.last_modified
git.hotspots
git.code_owners
git.change_history
```

Change hotspot analysis should consider:

```text
change frequency
number of contributors
recent defects
complexity
dependency fan-out
test coverage
```

---

# 29. Knowledge Graph

The knowledge graph is the core intelligence model.

## Node types

```text
REPOSITORY
BRANCH
COMMIT
FILE
DIRECTORY
MODULE
PACKAGE
CLASS
INTERFACE
ENUM
FUNCTION
METHOD
VARIABLE
COMPONENT
PAGE
ROUTE
SERVICE
API
ENDPOINT
EVENT
MESSAGE
TOPIC
DATABASE
TABLE
COLUMN
ENTITY
DTO
SCHEMA
CONFIGURATION
ENVIRONMENT_VARIABLE
DEPENDENCY
LIBRARY
TEST
TEST_SUITE
REQUIREMENT
FEATURE
USER_STORY
ACCEPTANCE_CRITERIA
ARCHITECTURE
ARCHITECTURE_DECISION
ISSUE
PULL_REQUEST
WORKFLOW
WORKFLOW_JOB
DEPLOYMENT
RELEASE
SECURITY_FINDING
VULNERABILITY
USER_FLOW
```

---

# 30. Knowledge Graph relationships

At minimum:

```text
CONTAINS
BELONGS_TO
IMPORTS
DEPENDS_ON
DEPENDED_ON_BY
CALLS
CALLED_BY
IMPLEMENTS
EXTENDS
OVERRIDES
REFERENCES
READS
WRITES
EXPOSES
CONSUMES
PRODUCES
PUBLISHES
SUBSCRIBES_TO
USES
CONFIGURED_BY
TESTED_BY
TESTS
RELATED_TO
IMPLEMENTS_REQUIREMENT
DERIVED_FROM
DEPLOYED_BY
BUILT_BY
CHANGED_BY
REVIEWED_BY
INTRODUCED_BY
AFFECTS
BLOCKS
DEPENDS_ON_REQUIREMENT
```

AIDLC-specific:

```text
REQUIREMENT
    |
    v
USER_STORY
    |
    v
ACCEPTANCE_CRITERIA
    |
    v
DESIGN
    |
    v
IMPLEMENTATION
    |
    v
TEST
    |
    v
PULL_REQUEST
    |
    v
BUILD
    |
    v
DEPLOYMENT
```

---

# 31. Knowledge Graph tools

```text
graph.query
graph.entity
graph.relationships
graph.neighbors
graph.path
graph.related_entities
graph.search
```

Example:

```json
{
  "from": "requirement:123",
  "to": "database:orders",
  "maxDepth": 10
}
```

Possible path:

```text
Requirement
 -> Feature
 -> API
 -> Controller
 -> Service
 -> Repository
 -> Entity
 -> Table
```

---

# 32. Semantic search

Use hybrid search:

```text
Keyword
+
AST
+
Symbol
+
Vector
+
Knowledge Graph
+
Reranking
```

## Tool

```text
search.semantic
```

Example:

```json
{
  "repository": "acme/order-service",
  "query": "code responsible for retrying failed payments",
  "searchMode": "HYBRID",
  "limit": 20
}
```

The search system should return evidence and explain why each result matched.

---

# 33. Change impact analysis

This is a P0 capability.

## Tools

```text
impact.change
impact.symbol
impact.api
impact.database
impact.dependency
impact.configuration
impact.requirement
```

Example:

```json
{
  "repository": "order-service",
  "changes": [
    {
      "file": "OrderService.java",
      "lines": "40-120"
    }
  ]
}
```

Response:

```json
{
  "risk": "HIGH",
  "directImpact": 7,
  "indirectImpact": 21,
  "affectedApis": 3,
  "affectedComponents": 5,
  "affectedTests": 14,
  "affectedRepositories": 2,
  "potentialBreakingChanges": [],
  "securityImpact": "LOW"
}
```

---

# 34. Requirement intelligence

## Tools

```text
requirement.analyze
requirement.refine
requirement.acceptance_criteria
requirement.map_code
requirement.map_api
requirement.map_tests
requirement.gaps
```

Example input:

```text
Allow customers to cancel orders within 30 minutes.
```

Expected output:

```text
Actors
Business rules
Affected systems
Existing implementation
Missing implementation
API changes
UI changes
Data changes
Tests
Security implications
```

---

# 35. Design intelligence

## Tools

```text
design.technical
design.architecture
design.api
design.data
design.event
design.security
design.test
design.adr
```

Design responses should be structured:

```json
{
  "components": [],
  "apis": [],
  "dataChanges": [],
  "events": [],
  "dependencies": [],
  "security": [],
  "risks": [],
  "decisions": []
}
```

---

# 36. Implementation planning

## Tools

```text
implementation.plan
implementation.get_plan
implementation.apply_plan
implementation.create_branch
implementation.apply_patch
implementation.validate_patch
```

Important rule:

`implementation.plan` must not modify source code.

Writing requires explicit authorization.

---

# 37. Repository modification

Tools:

```text
repository.create_branch
repository.create_file
repository.update_file
repository.delete_file
repository.apply_patch
repository.commit
```

Prefer patch-based changes over replacing entire files.

Every modification should record:

```text
requestId
agent/session ID
user
repository
branch
before SHA
after SHA
changed files
reason
approval
```

---

# 38. Validation

## Tools

```text
validation.build
validation.tests
validation.unit_tests
validation.integration_tests
validation.e2e_tests
validation.lint
validation.typecheck
validation.security_scan
validation.api_contract
validation.architecture
validation.implementation
```

Example:

```json
{
  "build": {
    "status": "PASS"
  },
  "tests": {
    "status": "PASS",
    "passed": 127,
    "failed": 0
  },
  "security": {
    "status": "PASS"
  },
  "architecture": {
    "status": "WARNING",
    "violations": 1
  },
  "apiCompatibility": {
    "status": "PASS"
  }
}
```

---

# 39. Execution sandbox

Never allow arbitrary commands against the host.

Use:

```text
Container
CPU limit
Memory limit
Timeout
Filesystem isolation
Network policy
Allowlisted commands
Ephemeral workspace
Process isolation
Audit logging
```

Example policy:

```text
Maven       ALLOW
Gradle      ALLOW
dotnet      ALLOW
npm         ALLOW
pnpm        ALLOW
yarn        ALLOW
pytest      ALLOW
git         restricted
curl        DENY by default
ssh         DENY
docker      DENY
kubectl     DENY
rm -rf      DENY
```

---

# 40. Pull Request intelligence

## Tools

```text
pull_request.get
pull_request.diff
pull_request.analyze
pull_request.review
pull_request.impact
pull_request.security
pull_request.tests
pull_request.breaking_changes
pull_request.summary
pull_request.description
pull_request.create
```

`pull_request.analyze` should correlate:

```text
Changed code
Architecture
APIs
Data
Security
Tests
Dependencies
Deployment
Breaking changes
```

---

# 41. GitHub Issues

Use GitHub issues as requirement/work-item sources.

## Tools

```text
issue.get
issue.search
issue.list
issue.create
issue.update
issue.comment
```

AIDLC extensions:

```text
requirement.analyze_issue
requirement.map_issue
requirement.implementation_gaps
```

---

# 42. GitHub Actions

## Tools

```text
actions.workflows
actions.workflow
actions.runs
actions.run
actions.jobs
actions.failed_jobs
actions.diagnose_failure
actions.flaky_tests
actions.deployment
```

Important tool:

```text
actions.diagnose_failure
```

Flow:

```text
CI failure
   |
   v
Failed job
   |
   v
Failed test
   |
   v
Changed code
   |
   v
Commit
   |
   v
Pull request
```

---

# 43. Security intelligence

## Tools

```text
security.scan
security.secrets
security.vulnerabilities
security.dependency_vulnerability
security.trace_vulnerability
security.authentication
security.authorization
security.public_endpoints
security.protected_endpoints
security.impact
```

Correlate:

```text
CVE
 |
Dependency
 |
Module
 |
Service
 |
API
 |
Customer data
```

---

# 44. Authentication / authorization intelligence

Detect:

```text
OAuth
OIDC
JWT
SAML
API Keys
Basic Auth
mTLS
Spring Security
ASP.NET Identity
Passport.js
Angular Guards
React Route Guards
RBAC
ABAC
IAM
```

Tools:

```text
security.authentication
security.authorization
security.security_filters
security.roles
security.permissions
security.authorization_flow
security.protected_endpoints
security.public_endpoints
```

---

# 45. Documentation intelligence

## Tools

```text
documentation.repository
documentation.architecture
documentation.api
documentation.adr
documentation.readme
documentation.runbook
documentation.deployment
documentation.code
```

Outputs:

```text
README
Architecture document
API documentation
ADR
Runbook
Deployment guide
Developer documentation
```

---

# 46. AIDLC lifecycle model

Represent lifecycle phases explicitly:

```text
DISCOVERY
REQUIREMENTS
ANALYSIS
ARCHITECTURE
DESIGN
IMPLEMENTATION
TESTING
SECURITY
CODE_REVIEW
CI_CD
RELEASE
OPERATIONS
```

Lifecycle object:

```json
{
  "aidlcSessionId": "aidlc-123",
  "repository": "acme/order-service",
  "phase": "IMPLEMENTATION",
  "status": "IN_PROGRESS",
  "requirementIds": [],
  "designIds": [],
  "implementationPlanIds": [],
  "validationIds": []
}
```

---

# 47. AIDLC orchestration tools

```text
aidlc.start
aidlc.analyze_change_request
aidlc.generate_plan
aidlc.execute_phase
aidlc.status
aidlc.validate
aidlc.report
```

---

# 48. Flagship tool: `aidlc.analyze_change_request`

Request:

```json
{
  "repository": "acme/order-platform",
  "request": "Allow customers to cancel orders within 30 minutes",
  "targetBranch": "main"
}
```

Response:

```json
{
  "request": {},
  "requirement": {},
  "userFlows": [],
  "affectedRepositories": [],
  "affectedServices": [],
  "affectedApis": [],
  "affectedFrontend": [],
  "affectedData": [],
  "affectedEvents": [],
  "affectedTests": [],
  "securityImpact": [],
  "architectureImpact": [],
  "dependencies": [],
  "risks": [],
  "implementationPlan": [],
  "estimatedComplexity": "MEDIUM"
}
```

---

# 49. AIDLC end-to-end workflow

```text
USER
 |
 | Change request
 v
requirement.analyze
 |
 v
userflow.discover
 |
 v
architecture.analyze
 |
 v
api.discover
 |
 v
graph.query
 |
 v
impact.change
 |
 v
design.technical
 |
 v
implementation.plan
 |
 v
HUMAN APPROVAL
 |
 v
implementation.create_branch
 |
 v
implementation.apply_plan
 |
 v
validation.build
 |
 v
validation.tests
 |
 v
security.scan
 |
 v
impact.change
 |
 v
pull_request.review
 |
 v
pull_request.create
```

---

# 50. MCP resources

Use MCP resources for stable or reusable context.

Recommended resources:

```text
repo://{owner}/{repo}
repo://{owner}/{repo}/tree/{ref}
repo://{owner}/{repo}/architecture
repo://{owner}/{repo}/dependencies
repo://{owner}/{repo}/apis
repo://{owner}/{repo}/data-model
repo://{owner}/{repo}/configuration
repo://{owner}/{repo}/tests
repo://{owner}/{repo}/knowledge-graph
repo://{owner}/{repo}/user-flows
repo://{owner}/{repo}/security
```

AIDLC resources:

```text
aidlc://{sessionId}
aidlc://{sessionId}/requirements
aidlc://{sessionId}/architecture
aidlc://{sessionId}/design
aidlc://{sessionId}/implementation-plan
aidlc://{sessionId}/test-plan
aidlc://{sessionId}/security-plan
aidlc://{sessionId}/impact-analysis
aidlc://{sessionId}/traceability
aidlc://{sessionId}/validation
```

---

# 51. MCP prompts

Recommended prompts:

```text
aidlc.analyze_requirement
aidlc.architecture_review
aidlc.change_impact
aidlc.implementation
aidlc.code_review
aidlc.test_generation
aidlc.security_review
aidlc.api_review
aidlc.pr_review
aidlc.ci_diagnosis
aidlc.release_readiness
```

---

# 52. Repository ingestion pipeline

When a repository is registered:

```text
GitHub Repository
       |
       v
Clone / Snapshot
       |
       v
File Discovery
       |
       v
Language Detection
       |
       v
Parser Selection
       |
       v
AST Extraction
       |
       v
Symbol Extraction
       |
       v
Dependency Extraction
       |
       v
API Extraction
       |
       v
Test Extraction
       |
       v
Configuration Extraction
       |
       v
Architecture Detection
       |
       v
Knowledge Graph
       |
       v
Embeddings
       |
       v
Search Index
```

---

# 53. Incremental indexing

Use GitHub webhooks.

```text
GitHub Webhook
      |
      v
Event Queue
      |
      v
Changed Files
      |
      v
Incremental Parser
      |
      +--> Symbol Index
      +--> Dependency Index
      +--> Graph Update
      +--> Vector Update
      +--> Search Update
      +--> Impact Recalculation
```

Never re-index an entire repository for every request.

---

# 54. Repository index state

Store:

```json
{
  "repository": "acme/order-service",
  "commitSha": "abc123",
  "indexVersion": 42,
  "status": "READY",
  "languages": [
    "JAVA",
    "TYPESCRIPT"
  ],
  "lastIndexed": "2026-08-10T19:40:00Z"
}
```

Every analysis response should identify the commit/index version it used.

---

# 55. Storage architecture

Recommended initial architecture:

```text
PostgreSQL
    |
    +-- repository metadata
    +-- AIDLC sessions
    +-- requirements
    +-- design
    +-- plans
    +-- PR metadata
    +-- audit records

Neo4j / equivalent graph DB
    |
    +-- symbols
    +-- relationships
    +-- dependencies
    +-- call graph
    +-- architecture
    +-- API graph
    +-- data graph

pgvector / Qdrant / equivalent
    |
    +-- code embeddings
    +-- documentation embeddings
    +-- architecture embeddings
    +-- requirement embeddings

Redis
    |
    +-- caching
    +-- sessions
    +-- short-lived analysis state
```

A simpler MVP can start with:

```text
PostgreSQL
+
pgvector
+
Neo4j
+
Redis
```

---

# 56. Evidence model

Every analytical claim should contain evidence.

Example:

```json
{
  "claim": "Changing OrderService.cancelOrder affects three APIs",
  "confidence": 0.94,
  "evidence": [
    {
      "file": "OrderController.java",
      "line": 83
    },
    {
      "file": "AdminOrderController.java",
      "line": 42
    }
  ],
  "commitSha": "abc123",
  "analysisVersion": "1.4"
}
```

Use:

```text
confidence
evidence
sourceEntityIds
commitSha
analysisVersion
```

This allows the AI and humans to distinguish observed facts from inferred relationships.

---

# 57. Tool security classification

Classify every tool:

```text
READ
ANALYZE
PLAN
WRITE
EXECUTE
DESTRUCTIVE
```

Examples:

| Tool | Classification |
|---|---|
| `repository.get_file` | READ |
| `code.search` | READ |
| `graph.query` | READ |
| `architecture.analyze` | ANALYZE |
| `impact.change` | ANALYZE |
| `design.technical` | PLAN |
| `implementation.create_branch` | WRITE |
| `implementation.apply_patch` | WRITE |
| `validation.tests` | EXECUTE |
| `validation.build` | EXECUTE |
| `pull_request.merge` | DESTRUCTIVE |
| `repository.delete_file` | DESTRUCTIVE |

Recommended policy:

```text
READ        -> automatic
ANALYZE     -> automatic
PLAN        -> automatic
WRITE       -> explicit approval
EXECUTE     -> sandbox
DESTRUCTIVE -> human approval
```

---

# 58. Audit model

Every write/execute action must be auditable.

```json
{
  "auditId": "audit-123",
  "requestId": "req-456",
  "aidlcSessionId": "aidlc-789",
  "agent": "coding-agent",
  "user": "user-id",
  "repository": "acme/order-service",
  "branch": "feature/order-cancellation",
  "operation": "APPLY_PATCH",
  "beforeSha": "abc",
  "afterSha": "def",
  "files": [
    "OrderService.java"
  ],
  "approval": {
    "required": true,
    "approved": true
  },
  "timestamp": "2026-08-10T20:00:00Z"
}
```

---

# 59. Recommended tool inventory

Target approximately 80–120 semantic tools.

## Repository

```text
repository.get
repository.analyze
repository.get_tree
repository.get_file
repository.get_files
repository.search_files
repository.detect_languages
repository.detect_frameworks
repository.detect_modules
repository.detect_build_system
repository.detect_architecture
repository.get_configuration
```

## Code / symbols

```text
code.get
code.search
code.semantic_search
code.analyze

symbol.find
symbol.get
symbol.references
symbol.implementations
symbol.overrides
symbol.callers
symbol.callees
symbol.class_hierarchy
symbol.documentation
```

## Dependencies

```text
dependency.get
dependency.dependents
dependency.graph
dependency.find
dependency.unused
dependency.circular
dependency.conflicts
dependency.risk
```

## Architecture

```text
architecture.analyze
architecture.get
architecture.components
architecture.modules
architecture.layers
architecture.services
architecture.external_systems
architecture.patterns
architecture.violations
```

## APIs

```text
api.discover
api.get
api.search
api.contract
api.request_model
api.response_model
api.consumers
api.producers
api.trace
api.validate_contract
api.compare_contracts
api.breaking_changes
```

## Frontend

```text
frontend.routes
frontend.route
frontend.component
frontend.component_usage
frontend.component_dependencies
frontend.api_usage
frontend.state_usage
frontend.ui_flow
frontend.ui_to_api
```

## Data

```text
data.discover_models
data.database_schema
data.table
data.entity
data.relationships
data.trace_field
data.trace_flow
data.field_consumers
data.field_producers
```

## Configuration

```text
configuration.discover
configuration.get
configuration.usage
configuration.trace_environment_variable
configuration.conflicts
configuration.analyze
```

## Tests

```text
test.discover
test.for_symbol
test.for_api
test.for_requirement
test.coverage
test.gaps
test.untested_code
test.quality
test.for_change
```

## Git

```text
git.commit
git.commits
git.search_commits
git.file_history
git.blame
git.compare_commits
git.compare_branches
git.changed_files
git.introducing_commit
git.last_modified
git.hotspots
git.code_owners
git.change_history
```

## Knowledge graph

```text
graph.query
graph.entity
graph.relationships
graph.neighbors
graph.path
graph.related_entities
graph.search
```

## Impact

```text
impact.change
impact.symbol
impact.api
impact.database
impact.dependency
impact.configuration
impact.requirement
```

## Requirements / AIDLC

```text
requirement.analyze
requirement.refine
requirement.acceptance_criteria
requirement.map_code
requirement.map_api
requirement.map_tests
requirement.gaps

design.technical
design.architecture
design.api
design.data
design.event
design.security
design.test
design.adr

implementation.plan
implementation.get_plan
implementation.apply_plan
implementation.create_branch
implementation.apply_patch
implementation.validate_patch

aidlc.start
aidlc.analyze_change_request
aidlc.generate_plan
aidlc.execute_phase
aidlc.status
aidlc.validate
aidlc.report
```

## Validation / security

```text
validation.build
validation.tests
validation.unit_tests
validation.integration_tests
validation.e2e_tests
validation.lint
validation.typecheck
validation.security_scan
validation.api_contract
validation.architecture
validation.implementation

security.scan
security.secrets
security.vulnerabilities
security.dependency_vulnerability
security.trace_vulnerability
security.authentication
security.authorization
security.public_endpoints
security.protected_endpoints
security.impact
```

## Pull requests / Actions

```text
pull_request.get
pull_request.diff
pull_request.analyze
pull_request.review
pull_request.impact
pull_request.security
pull_request.tests
pull_request.breaking_changes
pull_request.summary
pull_request.description
pull_request.create

actions.workflows
actions.workflow
actions.runs
actions.run
actions.jobs
actions.failed_jobs
actions.diagnose_failure
actions.flaky_tests
actions.deployment
```

---

# 60. End-state agent interaction

The AI should be able to perform:

## Question

> What will break if I change this Java method?

The platform should trace:

```text
Method
  |
  +--> Callers
  |
  +--> APIs
  |
  +--> Frontend consumers
  |
  +--> Other services
  |
  +--> Events
  |
  +--> Database
  |
  +--> Tests
  |
  +--> Deployment
```

## Development request

> Implement customer order cancellation.

The platform should execute:

```text
Requirement
     |
     v
Existing implementation
     |
     v
Gap analysis
     |
     v
Architecture impact
     |
     v
API changes
     |
     v
Data changes
     |
     v
Frontend changes
     |
     v
Implementation plan
     |
     v
Code changes
     |
     v
Tests
     |
     v
Security
     |
     v
Validation
     |
     v
Pull Request
```

---

# 61. Implementation phases

## Phase 1 — Repository intelligence

Implement:

1. GitHub integration
2. Repository ingestion
3. File tree
4. Language detection
5. AST parsing
6. Symbol extraction
7. Dependency extraction
8. Git history
9. Code search
10. Basic MCP read tools

## Phase 2 — Software knowledge graph

Implement:

11. Canonical entity model
12. Graph schema
13. Symbol relationships
14. Call graph
15. Dependency graph
16. API graph
17. Test graph
18. Data graph
19. Architecture graph
20. Graph MCP tools

## Phase 3 — Software intelligence

Implement:

21. Architecture discovery
22. API discovery
23. Frontend flow
24. User flow
25. Data flow
26. Configuration flow
27. Hybrid search
28. Change impact
29. Git history intelligence
30. Security correlation

## Phase 4 — AIDLC

Implement:

31. Requirements
32. Acceptance criteria
33. Requirement mapping
34. Design generation
35. Implementation planning
36. Test planning
37. Security planning
38. Traceability
39. AIDLC sessions
40. Lifecycle reporting

## Phase 5 — Agentic development

Implement:

41. Branch creation
42. Patch application
43. Code validation
44. Build execution
45. Test execution
46. Security scanning
47. PR creation
48. PR review
49. CI diagnosis
50. Change verification

## Phase 6 — Enterprise

Implement:

51. RBAC
52. Tenant isolation
53. Repository permissions
54. Audit logging
55. Approval workflows
56. Production controls
57. Policy engine
58. Compliance reporting
59. Cross-repository graphs
60. Release intelligence

---

# 62. Priority matrix

| Capability | Priority | Phase |
|---|---:|---:|
| GitHub repository access | P0 | 1 |
| File/code search | P0 | 1 |
| Multi-language parsing | P0 | 1 |
| Symbol intelligence | P0 | 1 |
| Dependency graph | P0 | 1 |
| Call graph | P0 | 2 |
| Knowledge graph | P0 | 2 |
| API discovery | P0 | 2 |
| Test intelligence | P0 | 2 |
| Architecture discovery | P0 | 3 |
| Semantic search | P0 | 3 |
| Change impact | P0 | 3 |
| Data flow | P0 | 3 |
| UI-to-API flow | P1 | 3 |
| Requirement mapping | P0 | 4 |
| AIDLC traceability | P0 | 4 |
| Technical design | P0 | 4 |
| Implementation planning | P0 | 4 |
| Code modification | P0 | 5 |
| Build/test execution | P0 | 5 |
| Security analysis | P0 | 5 |
| PR automation | P0 | 5 |
| CI diagnosis | P1 | 5 |
| Cross-repository graph | P1 | 6 |
| Enterprise governance | P1 | 6 |
| Deployment automation | P2 | 6 |

---

# 63. Critical design principles

## 63.1 MCP is the AI interface

Do not put your entire business logic inside MCP tool implementations.

Use:

```text
MCP Tool
   |
   v
Application Service
   |
   v
Domain Service
   |
   v
Repository / Graph / Search / GitHub
```

## 63.2 Language-neutral MCP API

Do not expose language-specific MCP tools.

Use:

```text
symbol.find
api.trace
data.trace_flow
dependency.graph
```

instead of:

```text
java.find_class
spring.find_controller
csharp.find_controller
react.find_component
```

## 63.3 Knowledge graph is the system of relationships

Use vector search for semantic similarity.

Use the graph for:

```text
relationships
dependencies
impact
traceability
flows
architecture
```

## 63.4 Evidence is mandatory

Every inference should be traceable to source files, symbols, commits, graph edges, or GitHub objects.

## 63.5 Index asynchronously

MCP requests should query an existing index.

## 63.6 Writes require controls

Never give an AI unrestricted repository modification privileges.

---

# 64. Final target architecture

```text
                         +----------------------+
                         |      AI Agent        |
                         +----------+-----------+
                                    |
                                   MCP
                                    |
                         +----------v-----------+
                         |    AIDLC MCP Server  |
                         |     Spring Boot      |
                         +----------+-----------+
                                    |
          +-------------------------+-------------------------+
          |                         |                         |
          v                         v                         v
     GitHub Adapter          Intelligence Engine       AIDLC Engine
          |                         |                         |
          |                +--------+---------+               |
          |                |        |         |               |
          |                v        v         v               |
          |               AST     Graph     Vector            |
          |                |        |         |               |
          +----------------+--------+---------+---------------+
                                   |
                                   v
                       SOFTWARE KNOWLEDGE GRAPH
                                   |
             +---------------------+----------------------+
             |                     |                      |
             v                     v                      v
        Requirements          Architecture              Code
             |                     |                      |
             v                     v                      v
           APIs                  Data                   Tests
             |                     |                      |
             +---------------------+----------------------+
                                   |
                                   v
                                Git / PR
                                   |
                                   v
                                CI/CD
                                   |
                                   v
                              Deployment
```

---

# 65. Definition of done

The implementation can be considered a mature AIDLC MCP platform when an AI can take a request such as:

> "Add order cancellation within 30 minutes."

and, without manually navigating hundreds of files, can:

1. Understand the requirement.
2. Find existing implementation.
3. Identify relevant user flows.
4. Discover affected APIs.
5. Trace backend execution.
6. Trace frontend consumers.
7. Trace database fields.
8. Identify events and external services.
9. Analyze dependencies.
10. Analyze architecture.
11. Analyze security.
12. Identify existing tests.
13. Identify test gaps.
14. Calculate change impact.
15. Produce a technical design.
16. Produce an implementation plan.
17. Obtain approval.
18. Create a branch.
19. Modify code.
20. Run builds.
21. Run tests.
22. Run static analysis.
23. Run security analysis.
24. Recalculate impact.
25. Create a PR.
26. Review the PR.
27. Diagnose CI failures.
28. Maintain requirement → design → code → test → PR traceability.
29. Produce an auditable AIDLC report.

At that point, the system is no longer simply a **GitHub MCP server**. It is an **AI software engineering platform with MCP as its agent interface**.
