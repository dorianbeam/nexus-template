<!-- version: 7c9e6679-7425-40de-944b-e07fc1f90ae7 -->
<!-- last-updated: 2025-01-19T20:15:00Z -->
<!-- document-type: engineering-rule -->

# Documentation Rules

## Table of Contents

1. [Introduction](#introduction)
2. [Document Version Control Standards](#document-version-control-standards)
   - [MANDATORY Version Headers for ALL Documents](#mandatory-version-headers-for-all-documents)
   - [Version Header Format](#version-header-format)
   - [Header Requirements](#header-requirements)
   - [When to Update Version](#when-to-update-version)
   - [Version Consistency Validation](#version-consistency-validation)
   - [Enforcement Locations](#enforcement-locations)
3. [Code Documentation Standards](#code-documentation-standards)
   - [File Headers](#file-headers)
   - [Class Documentation](#class-documentation)
   - [Function/Method Documentation](#functionmethod-documentation)
   - [Variable Documentation](#variable-documentation)
   - [Code Block Documentation](#code-block-documentation)
   - [Inline Comments](#inline-comments)
4. [C4 Model for Architecture Documentation](#c4-model-for-architecture-documentation)
   - [Level 1: System Context Diagram](#level-1-system-context-diagram)
   - [Level 2: Container Diagram](#level-2-container-diagram)
   - [Level 3: Component Diagram](#level-3-component-diagram)
   - [Level 4: Code Diagram](#level-4-code-diagram)
5. [Documentation Maintenance](#documentation-maintenance)
6. [Tools and Templates](#tools-and-templates)

## Introduction

This document establishes the standards for code documentation and architectural diagrams within our projects. Following these guidelines ensures consistency, clarity, and maintainability of our codebase and architectural documentation.

Documentation is not an afterthought but an integral part of the development process. Well-documented code and architecture are essential for:

- Onboarding new team members
- Maintaining and extending existing code
- Understanding system design decisions
- Facilitating code reviews
- Supporting knowledge transfer

## Document Version Control Standards

### MANDATORY Version Headers for ALL Documents

**CRITICAL REQUIREMENT**: Every document in the NexusAgency system MUST include a version header for file integrity tracking across the hierarchical memory system.

#### Version Header Format

ALL documents (.md files) including memory documents, engineering rules, PRDs, and architectural documents MUST start with this header:

```markdown
<!-- version: [UUID] -->
<!-- last-updated: [ISO-8601-TIMESTAMP] -->
<!-- document-type: [TYPE] -->
```

#### Header Requirements

- **version**: Generate a new UUID v4 when creating or substantially modifying a document
- **last-updated**: ISO 8601 timestamp (YYYY-MM-DDTHH:MM:SSZ) of last modification
- **document-type**: One of: `memory`, `engineering-rule`, `prd`, `architecture`, `progress`, `quality-gate`, `context`

#### Examples

**Memory Document**:

```markdown
<!-- version: f47ac10b-58cc-4372-a567-0e02b2c3d479 -->
<!-- last-updated: 2025-01-19T15:30:00Z -->
<!-- document-type: memory -->

# Project Brief
```

**Engineering Rule**:

```markdown
<!-- version: 550e8400-e29b-41d4-a716-446655440000 -->
<!-- last-updated: 2025-01-19T15:45:00Z -->
<!-- document-type: engineering-rule -->

# Memory Rules
```

**PRD Document**:

```markdown
<!-- version: 6ba7b810-9dad-11d1-80b4-00c04fd430c8 -->
<!-- last-updated: 2025-01-19T16:00:00Z -->
<!-- document-type: prd -->

# Feature Requirements: User Authentication
```

#### When to Update Version

Generate a new UUID and update timestamp when:

- Creating a new document
- Making structural changes (adding/removing sections)
- Changing cross-references or navigation paths
- Updating critical content that affects other documents
- Modifying assembly instructions or workflows

#### Version Consistency Validation

Agents MUST check version headers when:

- Loading cross-referenced documents
- Detecting stale or inconsistent documentation
- Assembling memory bank structures
- Coordinating multi-repository features

#### Enforcement Locations

This version control standard applies to ALL documents in:

- `workspace/.memory/` (hierarchical memory documents)
- `core/project-foundation/` (foundation documents)
- `operations/.engineeringrules/` (engineering rules)
- `workspace/repositories/{repo}/.memory/` (repository-specific memory)
- `/docs/` (feature documentation, PRDs, architecture)
- Any markdown files used by agents for context

## C4 Model Purpose for Architecture Documentation

We adopt the C4 model for visualizing and documenting software architecture. The C4 model consists of four levels of diagrams, each providing a different level of detail.

**WARNING**: For a Monorepo Setup, the high level overview must remain in the root directory, and the sub-repository diagrams must be created in the sub-repositories.

## Code Documentation Standards

### File Headers

Every source file must include a header with the following information:

```python or typescript or <language>
/**
 * @file filename.ext
 * @description Brief description of the file's purpose and contents
 * @module module_name
 * @author Original Author <email> (optional)
 * @copyright Copyright (c) YYYY Organization
 * @license License information
 */
```

### Class Documentation

Classes should be documented with the following information:

```python or typescript or <language>
/**
 * @class ClassName
 * @description Detailed description of the class's purpose and functionality
 * @implements Interface1, Interface2 (if applicable)
 * @extends ParentClass (if applicable)
 * @example
 * // Example usage of the class
 * const instance = new ClassName(param1, param2);
 * instance.method();
 */
```

### Function/Method Documentation

Functions and methods should be documented with:

```python or typescript or <language>
/**
 * Brief description of what the function does
 *
 * @param {Type} paramName - Description of the parameter
 * @param {Type} [optionalParam=defaultValue] - Description of optional parameter
 * @returns {ReturnType} Description of the return value
 * @throws {ErrorType} Description of when/why this error is thrown
 * @example
 * // Example usage
 * const result = functionName(param1, param2);
 */
```

### Variable Documentation

Important variables, especially those with complex types or non-obvious purposes:

```python or typescript or <language>
/**
 * @type {Type}
 * @description Explanation of the variable's purpose and usage
 */
const variableName = value;
```

### Code Block Documentation

Complex code blocks should be preceded by a comment explaining:

- What the block does
- Why it's implemented this way
- Any assumptions or constraints

### Inline Comments

Use inline comments sparingly and only when:

- The code is non-obvious
- Explaining a workaround or hack
- Highlighting important decision points

## C4 Model for Architecture Documentation

We adopt the C4 model for visualizing and documenting software architecture. The C4 model consists of four levels of diagrams, each providing a different level of detail.

### Level 1: System Context Diagram

**Purpose**: Show how the system fits into the world around it.

**Elements to include**:

- The system in scope
- Users (people who use the system)
- External systems that interact with your system

**Format**:

```graph
┌─────────────────────┐      ┌─────────────────────┐
│                     │      │                     │
│      Person         │─────▶│    System           │
│    [Role/Actor]     │◀─────│    [Name]           │
│                     │      │                     │
└─────────────────────┘      └─────────────────────┘
          │                            │
          │                            │
          ▼                            ▼
┌─────────────────────┐      ┌─────────────────────┐
│                     │      │                     │
│  External System    │◀────▶│  External System    │
│    [Name]           │      │    [Name]           │
│                     │      │                     │
└─────────────────────┘      └─────────────────────┘
```

**Documentation requirements**:

- Title: "System Context Diagram for [System Name]"
- Brief description of the system's purpose
- Key users and their goals
- External system dependencies
- Data flows between entities

### Level 2: Container Diagram

**Purpose**: Zoom into the system to show the high-level technical building blocks (containers).

**Elements to include**:

- Containers (web applications, mobile apps, databases, file systems, etc.)
- Relationships between containers
- External users and systems from the context diagram

**Format**:

```graph
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  System [Name]                                              │
│                                                             │
│  ┌─────────────────┐         ┌─────────────────┐           │
│  │                 │         │                 │           │
│  │  Container 1    │────────▶│  Container 2    │           │
│  │  [Type]         │◀────────│  [Type]         │           │
│  │                 │         │                 │           │
│  └─────────────────┘         └─────────────────┘           │
│           │                          │                     │
│           │                          │                     │
│           ▼                          ▼                     │
│  ┌─────────────────┐         ┌─────────────────┐           │
│  │                 │         │                 │           │
│  │  Container 3    │◀────────│  Container 4    │           │
│  │  [Type]         │         │  [Type]         │           │
│  │                 │         │                 │           │
│  └─────────────────┘         └─────────────────┘           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Documentation requirements**:

- Title: "Container Diagram for [System Name]"
- Description of each container's responsibility
- Technology choices for each container
- Communication protocols between containers
- Data stores and their purposes

### Level 3: Component Diagram

**Purpose**: Zoom into individual containers to show their components.

**Elements to include**:

- Components within a container
- Relationships between components
- External dependencies

**Format**:

```graph
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  Container [Name]                                           │
│                                                             │
│  ┌─────────────────┐         ┌─────────────────┐           │
│  │                 │         │                 │           │
│  │  Component 1    │────────▶│  Component 2    │           │
│  │  [Description]  │◀────────│  [Description]  │           │
│  │                 │         │                 │           │
│  └─────────────────┘         └─────────────────┘           │
│           │                          │                     │
│           │                          │                     │
│           ▼                          ▼                     │
│  ┌─────────────────┐         ┌─────────────────┐           │
│  │                 │         │                 │           │
│  │  Component 3    │◀────────│  Component 4    │           │
│  │  [Description]  │         │  [Description]  │           │
│  │                 │         │                 │           │
│  └─────────────────┘         └─────────────────┘           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Documentation requirements**:

- Title: "Component Diagram for [Container Name]"
- Description of each component's responsibility
- Key interfaces and contracts
- Dependencies between components
- External services used

### Level 4: Code Diagram

**Purpose**: Zoom into a component to show its implementation details (optional).

**Elements to include**:

- Classes, interfaces, and other code elements
- Relationships between code elements

**Format**: Use UML class diagrams or similar notation.

**Documentation requirements**:

- Title: "Code Diagram for [Component Name]"
- Key classes and their responsibilities
- Important methods and properties
- Inheritance and implementation relationships
- Design patterns used

## Documentation Maintenance

### When to Update Documentation

Documentation must be updated:

1. When creating new code or components
2. When modifying existing functionality
3. When refactoring code structure
4. When changing architectural decisions
5. When fixing bugs that reveal incorrect documentation

### Review Process

Documentation changes should be reviewed as part of the code review process:

1. Verify accuracy and completeness
2. Check for clarity and understandability
3. Ensure adherence to documentation standards
4. Validate diagrams against actual implementation

## Tools and Templates

### Recommended Documentation Tools

- **Code Documentation**:

  - JSDoc (JavaScript/TypeScript)
  - Sphinx (Python)
  - Javadoc (Java)
  - Doxygen (C/C++)

- **Architecture Diagrams**:
  - PlantUML
  - Mermaid
  - Structurizr
  - draw.io / diagrams.net

### Mermaid Templates for C4 Diagrams

#### Important Mermaid Diagram Rules

When creating Mermaid diagrams, follow these critical rules:

1. **Never use single or double quotes inside node names** - This can cause rendering issues
   - Incorrect: `Node["User's Profile"]`
   - Correct: `Node[User Profile]`
2. **Use descriptive node IDs** - Make node IDs meaningful for better readability
3. **Keep node text concise** - Avoid long text that makes diagrams hard to read
4. **Use consistent styling** - Maintain visual consistency across all diagrams
5. **Add meaningful relationship labels** - Clearly describe how nodes relate to each other

#### System Context Diagram Template

```mermaid
graph TD
    User[User Person]
    System[System Name]
    ExternalSystem1[External System 1]
    ExternalSystem2[External System 2]

    User -->|Uses| System
    System -->|Depends on| ExternalSystem1
    System -->|Integrates with| ExternalSystem2
    ExternalSystem1 -->|Provides data to| System
```

#### Container Diagram Template

```mermaid
graph TD
    subgraph System[System Name]
        WebApp[Web Application\nContainer: JavaScript, React]
        API[API\nContainer: Python, FastAPI]
        Database[Database\nContainer: PostgreSQL]
    end

    User[User Person]

    User -->|Uses| WebApp
    WebApp -->|Makes API calls to| API
    API -->|Reads/writes data to| Database
```

#### Component Diagram Template

```mermaid
graph TD
    subgraph APIContainer[API Container]
        AuthController[Authentication Controller\nComponent]
        UserService[User Service\nComponent]
        DataAccess[Data Access Layer\nComponent]
    end

    WebApp[Web Application]
    Database[Database]

    WebApp -->|Authenticates via| AuthController
    AuthController -->|Uses| UserService
    UserService -->|Uses| DataAccess
    DataAccess -->|Reads/writes to| Database
```

### Example Documentation

#### Example File Header

```python
"""
@file user_service.py
@description Service for managing user operations including authentication, profile management, and permissions
@module services.user
@author Engineering Team
@copyright Copyright (c) 2025 Beam AI
@license Proprietary
"""
```

#### Example Class Documentation

```python
class UserService:
    """
    Manages user-related operations including authentication, profile updates, and permission checks.

    This service acts as the central point for all user management functionality and
    coordinates between the authentication system, user database, and permission framework.

    Implements UserServiceInterface and follows the Repository pattern for data access.

    Examples:
        >>> service = UserService(user_repository, auth_provider)
        >>> user = service.authenticate("username", "password")
        >>> is_allowed = service.check_permission(user.id, "resource:read")
    """
```

#### Example Function Documentation

```python
def authenticate_user(username: str, password: str, mfa_token: Optional[str] = None) -> User:
    """
    Authenticates a user with the provided credentials.

    This function verifies the username and password against the stored credentials,
    checks MFA if enabled for the user, and returns a User object if authentication succeeds.

    Args:
        username: The user's username or email address
        password: The user's password (plain text)
        mfa_token: Optional multi-factor authentication token

    Returns:
        User: A fully populated user object with profile information

    Raises:
        AuthenticationError: If credentials are invalid
        MFARequiredError: If MFA is required but not provided
        AccountLockedError: If the account is locked due to too many failed attempts

    Example:
        try:
            user = authenticate_user("john.doe@example.com", "secure_password")
            print(f"Authenticated as {user.full_name}")
        except AuthenticationError as e:
            print(f"Authentication failed: {e}")
    """
```
