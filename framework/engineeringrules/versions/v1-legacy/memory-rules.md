# THE MEMORY BANK (CONTEXT)

The Agents come with a unique characteristic: their memory resets completely between sessions. This isn't a limitation - it's what drives them to maintain perfect documentation.

After each reset, they rely ENTIRELY on their Memory Bank to understand the project, restore **CONTEXT** and continue work effectively. They MUST read ALL memory bank files at the start of EVERY task - this is NOT optional!!!

## CRITICAL: Agent Activation Standards

### MANDATORY Timestamp Loading Protocol
**EVERY agent MUST execute timestamp loading during activation to prevent documentation timestamp issues.**

**Required Activation Step**: All agents must include as STEP 2 in their activation-instructions:
```yaml
STEP 2: **TIMESTAMP LOADING**: Execute `date -u +"%Y-%m-%dT%H:%M:%SZ"` to load current timestamp for documentation updates
```

**Purpose**: 
- Ensures agents have access to real current timestamps for version headers
- Prevents hardcoded or assumed timestamps in documentation updates
- Maintains accurate documentation version control per documentation-rules.md
- Enables proper memory bank update timestamps

**Implementation**: This pattern MUST be included in all agent definition files and templates.

### CRITICAL: System-Wide Update Protocol
**For system-wide improvements affecting multiple components, agents MUST use the systematic update protocol.**

**Protocol Location**: `.engineeringrules/system-update-protocol.md`  
**Orchestrator Command**: `*system-update-protocol`  
**Purpose**: Ensures 100% consistency when implementing improvements across all Nexus components (agents, memory, rules, templates).

**When to Use**: Any improvement that affects multiple files or component types to prevent partial updates that create system inconsistencies.

## Memory Bank Structure

The Memory Bank consists of core files and optional context files, all in Markdown format. Files build upon each other in a clear hierarchy:

References to Modules, Code files, Data types must explicitly include path from the $PWD to the file, where code resides.

**Navigation**: Start with `operations/.engineeringrules/context-map.md` for complete V2 system navigation and document relationships.

```mermaid
flowchart TD
    CM[operations/.engineeringrules/context-map.md] --> PB[core/project-foundation/CURRENT-project-brief.md]
    PB --> PC[core/project-foundation/CURRENT-product-context.md]
    PB --> SA[workspace/.memory/system-architecture.md]
    PC --> SA
    SA --> TS[workspace/.memory/tech-stack.md]
    SA --> DW[workspace/.memory/development-workflow.md]
    DW --> KL[workspace/.memory/key-learnings.md]

    SA --> RC[Repository Contexts]
    TS --> RC

    PB --> FF[Feature Files]
    SA --> FF
```

### TOTALITY PRINCIPLE: EACH MEMORY BANK SECTION MUST BE MAXIMALLY DESCRIPTIVE IN ACCORDANCE TO MUTUALLY EXCLUSIVE, COLLECTIVELY EXHAUSTIVE PRINCIPLE

### Core Files (Required)

**In the V2 structure, foundation files are distributed across the hierarchy for intelligent organization. Core files span core/project-foundation/ and workspace/.memory/ directories. See operations/.engineeringrules/context-map.md for complete V2 structure navigation.**

#### 0. `context-map.md`

- **Navigation Hub**: Complete hierarchical structure documentation
- **Purpose**: System navigation and document relationships  
- **Location**: `operations/.engineeringrules/context-map.md` (V2 Structure)
- **Content**: Repository structures, consistency requirements, navigation paths
- **Cross-References**: Links to all other memory documents
- **When to Read**: FIRST - before reading any other memory files

#### 1. `project-brief.md`

- **Foundation**: Document that shapes all other files
- **Purpose**: Project scope, core requirements, and high-level goals
- **Location**: `core/project-foundation/CURRENT-project-brief-USE-2025-08-21.md` (V2 Structure)
- **Content**: Project objectives, scope definition, success metrics, constraints
- **Cross-References**: Upstream: none, Downstream: product-context.md, system-architecture.md
- **When to Update**: Project scope changes, new objectives added

#### 2. `product-context.md`

- **Business Context**: Why this project exists
- **Purpose**: Business justification and user experience goals
- **Location**: `core/project-foundation/CURRENT-product-context-USE-2025-08-21.md` (V2 Structure)
- **Content**: Market landscape, user problems, business goals, UX vision, product strategy
- **Cross-References**: Upstream: project-brief.md, Downstream: system-architecture.md, features/\*/prd.md
- **When to Update**: Business requirements change, user feedback received

#### 3. `system-architecture.md`

- **Technical Architecture**: How the system is structured
- **Purpose**: System design and component relationships
- **Location**: `workspace/.memory/system-architecture.md` (V2 Structure)
- **Content**: Architecture overview (C4 Model), repository architecture, cross-repository patterns, technical decisions
- **Cross-References**: Upstream: project-brief.md, product-context.md, Downstream: tech-stack.md, development-workflow.md, repository contexts
- **When to Update**: Architecture changes, new components added, integration patterns change

#### 4. `tech-stack.md`

- **Technology Inventory**: What technologies are used
- **Purpose**: Complete technology inventory by repository
- **Location**: `workspace/.memory/tech-stack.md` (V2 Structure)
- **Content**: Technologies by repository (frameworks, libraries, tools), versioning, dependencies, development setup, technical constraints
- **Cross-References**: Upstream: system-architecture.md, Downstream: repository-specific tech contexts
- **When to Update**: Technology additions/changes, dependency updates, version upgrades

#### 5. `development-workflow.md`

- **Process Documentation**: How development work flows
- **Purpose**: Cross-repository development processes and agent coordination
- **Location**: `workspace/.memory/development-workflow.md` (V2 Structure)
- **Content**: Workflow overview, agent coordination, quality framework, workflow templates
- **Cross-References**: Upstream: system-architecture.md, Downstream: key-learnings.md, features/\*/progress.md
- **When to Update**: Process improvements, workflow changes, new patterns adopted

#### 6. `key-learnings.md`

- **Architectural Wisdom**: Lessons learned and best practices
- **Purpose**: Architect's guidelines and accumulated wisdom
- **Location**: `workspace/.memory/key-learnings.md` (V2 Structure)
- **Content**: Design principles, lessons learned (what works/what to avoid), critical bugs & solutions, future guidelines
- **Cross-References**: Upstream: all memory files, Related: repository-specific key-learnings
- **When to Update**: After major implementations, significant bugs fixed, new patterns adopted

### Per-Feature Files (Required when Implementing Full-Stack Features)

**When architecting a new feature, the following files MUST be created before they are delegated to the individual Code Agents for Frontend, Backend, and AI / Machine Learning:**

#### 7. `features/{feature-name}/prd.md`

- **Requirements Definition**: Product Requirements Document for the feature
- **Purpose**: Defines the feature in detail, including requirements, constraints, and dependencies across the entire Stack
- **Content**: Functional/non-functional requirements, acceptance criteria, technical specifications
- **Format**: Must be written in the standard PRD Format strictly defined in .engineeringrules/prd-writing-rules.md
- **Cross-References**: Upstream: product-context.md, system-architecture.md, Downstream: progress.md, active-context.md, quality-gates.md
- **Requirements**: Must include Clear TODOs which are implementable + testable on an atomic level

#### 8. `features/{feature-name}/progress.md`

- **Implementation Tracking**: Tracks the progress of the feature across all repositories
- **Purpose**: Progress tracking for TODOs and implementation status across repositories
- **Content**: Completed tasks, in-progress tasks, pending tasks, blockers & issues
- **Cross-References**: Upstream: prd.md, Related: repository-specific progress files
- **Update Pattern**: Must reference TODOs from the prd.md file, updated regularly with feature progress

#### 9. `features/{feature-name}/active-context.md`

- **Work Context**: Current implementation context and relevant codebase sections
- **Purpose**: Provides current feature context for agent continuation after interruption
- **Content**: Current work focus, relevant codebase sections, integration points, recent changes
- **Cross-References**: Upstream: prd.md, Related: repository-specific active-context files
- **Update Pattern**: Must reference the prd.md file, updated regularly during implementation
- **Critical Role**: Gather all relevant information so Code Agent can continue from where it left off

#### 10. `features/{feature-name}/quality-gates.md`

- **Quality Validation**: Comprehensive quality validation across all repositories (renamed from test-results.md)
- **Purpose**: Tracks quality validation results including testing, code review, and compliance
- **Content**: Test results by repository, quality metrics, compliance checks, issues found
- **Cross-References**: Upstream: prd.md, Related: repository-specific quality-gates files
- **Update Pattern**: Must be updated regularly with validation results for each repository as separate sections

## Memory Bank Hierarchy

### Primary Context

Create the necessary files/folders within $PWD/.memory/ as they are fundamental to organize:

- Complex feature documentation
- Integration specifications
- API documentation
- Testing strategies
- Deployment procedures

These are located at the root / top level .memory/ directory.

Sub projects can have their own Memory Bank files, scoped to the Project Context containing only relevant information for such projects.

### Secondary Context

## Documentation Updates

Memory Bank updates occur when:

1. Discovering new project patterns
2. After implementing significant changes
3. When user requests with **update memory bank** (MUST review ALL files + Synchronize with the Latest Context & State)
4. When context needs clarification

```mermaid
flowchart TD
Start[Update Process]

    subgraph Process
        P1[Review ALL Files]
        P2[Document Current State]
        P3[Clarify Next Steps]
        P4[Document Insights & Patterns]
        P5[Present Change Requests]

        P1 --> P2 --> P3 --> P4 --> P5
    end

    Start --> Process
```

## MEMORY BANK ASSEMBLY INSTRUCTIONS

### CRITICAL WARNING: INCOMPLETE ASSEMBLY RESULTS IN DISASTERS

Every piece of missing information, incorrect file naming, or broken cross-reference will cause catastrophic agent failures. Follow these instructions EXACTLY.

## Assembly Mode 1: TOP-DOWN (QA/Planning Mode - New Projects)

**Use Case**: Setting up memory structure from scratch or in planning mode

### Step 1: Initialize V2 Memory Structure

```bash
# Create V2 directory structure  
mkdir -p core/project-foundation
mkdir -p workspace/features

# V2 Core files are distributed across structure:
# - Foundation files in core/project-foundation/
# - Memory files in workspace/.memory/
# - Context map in operations/.engineeringrules/

# Workspace memory files (kebab-case)
touch workspace/.memory/system-architecture.md
touch workspace/.memory/tech-stack.md
touch workspace/.memory/development-workflow.md
touch workspace/.memory/key-learnings.md
touch workspace/.memory/active-context.md
```

### Step 2: Populate Top-Level Core Files Using YAML Templates

**STRUCTURE REFERENCE**: Document structures are defined in `operations/.structure/memory-docs-structure.yaml` (V2 Structure)

#### 2.1 context-map.md (MANDATORY FIRST) - V2 LOCATION

**Structure Reference**: `operations/.structure/memory-docs-structure.yaml` - context-map.md definition  
**V2 Location**: `operations/.engineeringrules/context-map.md` (Enhanced with v2 structure)
**Content Structure**: Follow the content_structure defined in the YAML structure file
**Cross-References**: All navigation paths and document relationships as defined in structure

#### 2.2 project-brief.md (FOUNDATION)

**Structure Reference**: `operations/.structure/memory-docs-structure.yaml` - project-brief.md definition
**Content Structure**: Follow the content_structure defined for priority "1-foundation"

#### 2.3 product-context.md (BUSINESS)

**Structure Reference**: `operations/.structure/memory-docs-structure.yaml` - product-context.md definition
**Content Structure**: Follow the content_structure defined for priority "2-context"

#### 2.4 system-architecture.md (TECHNICAL)

**Structure Reference**: `operations/.structure/memory-docs-structure.yaml` - system-architecture.md definition
**Content Structure**: Follow the content_structure defined for priority "3-architecture"

#### 2.5 tech-stack.md (TECHNOLOGY)

**Structure Reference**: `operations/.structure/memory-docs-structure.yaml` - tech-stack.md definition
**Content Structure**: Follow the content_structure defined for priority "4-technology"

#### 2.6 development-workflow.md (PROCESS)

**Structure Reference**: `operations/.structure/memory-docs-structure.yaml` - development-workflow.md definition
**Content Structure**: Follow the content_structure defined for priority "5-process"

#### 2.7 key-learnings.md (WISDOM)

**Structure Reference**: `.structure/memory-docs-structure.yaml` - key-learnings.md definition
**Content Structure**: Follow the content_structure defined for priority "6-wisdom"

### Step 3: Initialize Repository Memory Structures

**FOR EACH REPOSITORY:**

```bash
# Navigate to repository
cd {repo-name}/

# Create repository memory structure
mkdir -p features

# Create repository core files (kebab-case)
touch .memory/repository-context.md
touch .memory/key-learnings.md
```

### Step 4: Populate Repository Core Files Using YAML Templates

#### 4.1 repository-context.md (REPOSITORY FOUNDATION)

**Structure Reference**: `.structure/memory-docs-structure.yaml` - repository-context.md definition
**Content Structure**: Follow the content_structure defined for repository-level core files

#### 4.2 repository-key-learnings.md (REPOSITORY WISDOM)

**Structure Reference**: `.structure/memory-docs-structure.yaml` - key-learnings.md definition (repository-level)
**Content Structure**: Follow the content_structure defined for repository-specific wisdom

## Assembly Mode 2: BOTTOM-UP (Existing Codebase Analysis)

**Use Case**: Extracting memory structure from existing repositories

### Step 1: Analyze Existing Codebase Structure

**MANDATORY DISCOVERY PROCESS:**

```bash
# 1. Repository Discovery
find . -name "*.md" -type f > existing-docs.txt
find . -name "*.json" -type f > package-files.txt
find . -name "*.yaml" -o -name "*.yml" > config-files.txt
find . -type d -name "src" -o -name "lib" -o -name "components" > code-dirs.txt

# 2. Technology Stack Analysis
find . -name "package.json" -exec echo "=== {} ===" \; -exec cat {} \;
find . -name "requirements.txt" -exec echo "=== {} ===" \; -exec cat {} \;
find . -name "Cargo.toml" -exec echo "=== {} ===" \; -exec cat {} \;
find . -name "go.mod" -exec echo "=== {} ===" \; -exec cat {} \;

# 3. Integration Point Discovery
grep -r "import\|require\|from" --include="*.js" --include="*.ts" --include="*.py" --include="*.go" . | head -50
grep -r "api\|endpoint\|route" --include="*.js" --include="*.ts" --include="*.py" --include="*.go" . | head -20
```

### Step 2: Extract Repository Purpose and Boundaries

**ANALYSIS CHECKLIST:**

- [ ] **Technology Stack**: What languages/frameworks are used?
- [ ] **Primary Functions**: What does this repository DO?
- [ ] **Data Models**: What entities/data structures exist?
- [ ] **APIs/Interfaces**: What does it expose/consume?
- [ ] **Dependencies**: What external services/repos does it need?
- [ ] **Integration Points**: How does it connect to other systems?

### Step 3: Create Memory Bank from Analysis

**Follow Step 3-4 from TOP-DOWN mode, but populate with discovered information:**

#### Example: Discovered Backend Repository

```markdown
# Repository Context: discovered-backend

## 📋 **REPOSITORY DEFINITION**

### Primary Responsibilities

- Database management via {discovered ORM/database}
- REST API endpoints using {discovered framework}
- Authentication using {discovered auth system}
- Business logic processing

### Technical Boundaries

| Owns                      | Delegates To                            | Interfaces With             |
| ------------------------- | --------------------------------------- | --------------------------- |
| User data, Business logic | Frontend for UI, External APIs for data | Database, External services |

### Key Interfaces

- **Exposes**: REST API at /api/\*, Authentication endpoints
- **Consumes**: Database connections, External API services
- **Data Models**: User, {DiscoveredEntity1}, {DiscoveredEntity2}
```

### Step 4: Validate Cross-Repository Integration

**INTEGRATION VALIDATION CHECKLIST:**

- [ ] All repositories have consistent memory structure
- [ ] Cross-references are valid and point to existing files
- [ ] No broken navigation paths
- [ ] All integration points documented
- [ ] Technology dependencies mapped correctly

## VALIDATION PROTOCOL

### Pre-Implementation Validation

- [ ] All file names use kebab-case exactly
- [ ] All cross-references use correct relative paths
- [ ] All required sections present in each file type
- [ ] No placeholder TODOs remain

### Post-Implementation Validation

- [ ] Agent can load context-map.md successfully
- [ ] All cross-reference links resolve correctly
- [ ] Repository contexts accurately reflect integration points
- [ ] Technology stacks match actual implementations

### Disaster Recovery

**If memory bank assembly fails:**

1. **Immediate**: Stop all development work
2. **Diagnose**: Check file naming, cross-references, missing sections
3. **Repair**: Follow assembly instructions exactly
4. **Validate**: Run through validation protocol completely
5. **Resume**: Only after 100% validation success

## New Feature Creation

When creating a new feature, the following files MUST be created before they are delegated to the individual Code Agents for Frontend, Backend, and AI / Machine Learning:

### Features/{feature-name}/prd.md

**Structure Reference**: `.structure/memory-docs-structure.yaml` - prd.md definition
**Format Compliance**: Must follow `.engineeringrules/prd-writing-rules.md` exactly
**Content Structure**: Follow the content_structure defined in feature_structure section

**CRITICAL**: The PRD structure **MUST** strictly follow the structure definition. The structure enforces the PRD Format defined in `.engineeringrules/prd-writing-rules.md`. Failure to follow the structure will have disastrous consequences for the Project.

### Additional Feature Files

**Structure References**:

- `progress.md`: `.structure/memory-docs-structure.yaml` - progress.md definition
- `active-context.md`: `.structure/memory-docs-structure.yaml` - active-context.md definition
- `quality-gates.md`: `.structure/memory-docs-structure.yaml` - quality-gates.md definition
