# Comprehensive PRD (Product Requirements Document) Writing Guidelines

**WARNING:** These guidelines must be strictly followed when generating PRDs based on given requirements or existing context. The aim is to produce PRDs that are thorough, technically sound, and exceptionally clear, enabling seamless understanding and execution by human engineers and product managers.

_THE PRD MUST BE WRITTEN IN THE STANDARD PRD FORMAT STRICTLY DEFINED BELOW._

<PRD_FORMAT>

## 1. Introduction & Overview

### 1.1. Purpose of this Document

- Briefly state the goal of this PRD: what feature, framework, or system is being defined?
- Who is the intended audience? (e.g., Engineering, Product, QA, UX)

### 1.2. Goals & Objectives

- What are the high-level business or user goals this PRD aims to achieve?
- What are the specific, measurable, achievable, relevant, and time-bound (SMART) objectives?
- How will success be measured? Define key metrics.

### 1.3. Scope

- Clearly define what is **in scope** for this PRD.
- Explicitly state what is **out of scope** to avoid ambiguity.

### 1.4. Definitions & Acronyms

- List any terms, acronyms, or abbreviations used throughout the document that may not be universally understood.

## 2. Feature/Framework Requirements

### 2.1. User Stories / Use Cases

- Describe the target users/personas.
- Detail specific user stories in the format: "As a [type of user], I want to [perform an action] so that [I can achieve a benefit]."
- For each user story, include acceptance criteria (how to verify it's done correctly).
- Detail specific use cases, including primary flows, alternative flows, and edge cases.

### 2.2. Functional Requirements

- Enumerate all specific functionalities the system/feature must perform.
- Be precise and unambiguous. Use "shall" or "must" for mandatory requirements.
- Example: "The system shall allow users to reset their password via email."

### 2.3. Non-Functional Requirements (NFRs)

- **Performance**: e.g., response times, throughput, load capacity.
- **Scalability**: e.g., ability to handle X concurrent users, Y data volume growth.
- **Availability/Reliability**: e.g., uptime requirements (99.99%), Mean Time Between Failures (MTBF).
- **Security**: e.g., authentication, authorization, data encryption, compliance (GDPR, HIPAA).
- **Usability/Accessibility**: e.g., ease of use, WCAG compliance.
- **Maintainability**: e.g., code quality standards, modularity, ease of updates.
- **Portability**: e.g., browser compatibility, OS compatibility.
- **Localization/Internationalization**: e.g., support for multiple languages, regions.

## 3. Developer SDK / Framework Usage (If Applicable)

### 3.1. Target Audience for SDK/Framework

- Who are the primary developers that will use this SDK or framework?
- What is their expected level of expertise?

### 3.2. Desired Usage & Developer Experience (DX)

- Provide clear, concise code examples demonstrating the intended use of the SDK/framework for common tasks.
- Illustrate the "happy path" and key extension points.
- Define the public API surface: classes, methods, functions, parameters, and return types.
- Specify error handling mechanisms and expected exceptions.
- Outline best practices for using the SDK/framework.
- Describe the desired developer experience: ease of setup, clarity of documentation, helpfulness of error messages.

### 3.3. SDK/Framework Non-Functional Requirements

- **Performance Overhead**: What is the acceptable performance impact of using the SDK/framework?
- **Bundle Size/Footprint**: For client-side SDKs, what are the size constraints?
- **Dependencies**: List any external dependencies the SDK/framework will have.
- **Versioning Strategy**: How will the SDK/framework be versioned (e.g., SemVer)?
- **Deprecation Policy**: How will breaking changes be handled?

## 4. Technical PRD (Technical Design & Implementation Details)

### 4.1. System Architecture Overview

- High-level diagram of the system/feature and its place within the existing architecture.
- Briefly describe the chosen architectural patterns (e.g., microservices, event-driven, layered).

### 4.2. Dependencies on Existing Modules/Systems

- List all existing internal modules, services, or libraries that this feature/system will depend on.
- For each dependency:
  - Provide the full path to the module/code (e.g., `app/lib/modules/some_module`).
  - Specify key classes, functions, or types that will be utilized from that module.
  - Describe the nature of the interaction (e.g., "Reads user data via `UserService.get_user_profile()`").
  - Note any assumptions made about the behavior or API of these dependencies.
  - Identify potential risks or limitations related to these dependencies.

### 4.3. System / Feature Components Breakdown

- Decompose the system/feature into logical components/modules based on clean design principles (e.g., SOLID, Separation of Concerns).
- For each component:
  - **Responsibility**: Clearly define its purpose and what it does.
  - **Interfaces**: Define its public API (inputs, outputs, methods).
  - **Interactions**: Describe how it interacts with other components (data flow, control flow).
  - **Data Models**: Specify any data structures or models it manages or processes.
  - **Key Algorithms/Logic**: Outline any complex algorithms or business logic.

**WARNING**: Every Feature that spans across multiple repositories MUST have a detailed breakdown of the components, interfaces, interactions, data models, and key algorithms/logic per REPOSITORY.

Failure to do so will result in a lawsuit for Failure to Act, and the Code Agent will be held liable for the consequences.

### 4.4. Mermaid Graph of Proposed Implementation

- Include detailed Mermaid diagrams illustrating:
  - **Component Diagram**: Showing major components and their relationships.
  - **Sequence Diagram(s)**: For key interactions or user flows, showing the sequence of calls between components/objects.
  - **Class Diagram(s)**: For new or significantly modified classes, showing attributes, methods, and relationships (inheritance, aggregation, composition).
  - **State Diagram(s)**: If the system or components have complex state transitions.
  - **Data Flow Diagram(s)**: Illustrating how data moves through the system.
- Ensure diagrams are clear, well-annotated, and accurately reflect the proposed design.
- Provide a brief explanation accompanying each diagram.

**Example Structure:**

````markdown
#### 4.4.1 Component Interaction Diagram

```mermaid
graph TD
    UserInterface --> API_Gateway;
    API_Gateway --> ServiceA;
    API_Gateway --> ServiceB;
    ServiceA --> Database;
    ServiceB --> ExternalAPI;
```
````

_This diagram shows the high-level interaction between the UI, API Gateway, internal services, and data stores._

### 4.5. Detailed Design Documentation

- **Data Models & Schema**:
  - Detailed specification of database schemas (tables, columns, types, relationships, indexes).
  - Definitions for any NoSQL data structures.
  - API request/response payload structures (e.g., JSON schemas).
- **API Design**:
  - For RESTful APIs: Endpoints, HTTP methods, request/response formats, status codes, authentication/authorization mechanisms.
  - For GraphQL APIs: Schema definitions (types, queries, mutations, subscriptions).
  - For gRPC services: Protocol Buffer definitions.
- **Error Handling & Resilience**:
  - Strategy for handling errors at different layers.
  - Retry mechanisms, circuit breakers, timeouts.
  - Logging strategy for errors and important events.
- **Security Considerations**:
  - Specific threats and mitigation strategies (e.g., input validation, output encoding, protection against OWASP Top 10).
  - Data privacy measures.
- **Scalability & Performance Design**:
  - How will the design support the NFRs for scalability and performance? (e.g., caching strategies, asynchronous processing, database optimization).
- **Testing Strategy**:
  - Approach for unit tests, integration tests, end-to-end tests, performance tests, security tests.
  - Key areas to focus testing on.
- **Deployment & Rollout Plan**:
  - Steps for deployment.
  - Considerations for database migrations.
  - Rollback plan.
  - Feature flagging strategy, if applicable.
- **Monitoring & Alerting**:
  - Key metrics to monitor post-launch.
  - Conditions for alerts.

### 4.6. Alternatives Considered & Justification

- Briefly describe any significant alternative design choices that were considered.
- Provide a clear justification for why the proposed design was chosen over the alternatives (e.g., trade-offs related to complexity, performance, cost, time-to-market).

## 5. Open Questions & Future Considerations

- List any unresolved questions or issues that need further discussion or investigation.
- Note any potential future enhancements or related work that is out of scope for this PRD but might be considered later.

## 6. Sign-off & Stakeholders

- List key stakeholders who need to review and approve this PRD.
- (Optional) A section for sign-off signatures/dates.

</PRD_FORMAT>
