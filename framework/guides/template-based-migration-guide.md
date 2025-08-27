# Template-Based Migration Guide

**Version**: 1.0  
**Date**: 2025-01-27  
**Purpose**: Guide for upgrading existing entities to use enhanced templates with smart dependency generation

## Overview

This guide explains how to upgrade existing agents, workflows, and tasks to use the new enhanced templates that include intelligent dependency auto-detection and bidirectional validation support.

## Enhanced Template Features

### Smart Dependency Detection
- **Auto-pattern matching**: Templates now include regex patterns to detect dependencies from content
- **Bidirectional validation**: Dependencies are validated in both directions (upstream/downstream)
- **Health scoring**: Dependency integrity is tracked with health percentages
- **Auto-fix capabilities**: Missing backlinks can be automatically corrected

### Template Enhancements
1. **agent.yaml**: Auto-detects tasks, workflows, and engineering rules
2. **workflow.yaml**: Auto-detects agents, tasks, and sequence dependencies  
3. **task.yaml**: Auto-detects executors, rules, and resource dependencies

## Migration Strategy

### Phase 1: Critical System Components
Upgrade core orchestration components first to establish foundation:

#### 1.1 Core Orchestrator Agent
**File**: `operations/agents/core/orchestrator.md`
**Priority**: HIGHEST
**Dependencies**: All system components

**Migration Steps**:
1. Add dependency block at top of file
2. Auto-detect all tasks the orchestrator can execute
3. Identify all workflows that use the orchestrator
4. Map engineering rules applied during orchestration

**Template Application**:
```markdown
<!-- dependencies
upstream:
  # AUTO-DETECTED Executable Tasks:
  - framework/tasks/system/system-sync.md  # Capability: system-maintenance
  - framework/tasks/validation/validate-dependencies.md  # Capability: quality-assurance
  - framework/tasks/validation/validate-bidirectional-dependencies.md  # Capability: validation
  
  # AUTO-DETECTED Engineering Rules Applied:
  - framework/engineeringrules/orchestration-rules.md  # Applied: session-management
  - framework/engineeringrules/system-design-rules.md  # Applied: component-coordination
  
downstream:
  # AUTO-DETECTED Dependencies (what uses orchestrator):
  - operations/workflows/system-sync.md  # Uses in: coordination-phase
  - operations/workflows/design-new-feature.md  # Uses in: orchestration-steps
  
validated: 2025-01-27T15:30:00Z
health: 95%
generator: framework/templates/agent.yaml
-->
```

#### 1.2 System-Sync Workflow
**File**: `operations/workflows/system-sync.md`
**Priority**: HIGH
**Dependencies**: Orchestrator, validation tasks

**Migration Steps**:
1. Apply workflow template patterns
2. Extract agent dependencies from sequence steps
3. Map task integrations
4. Identify engineering rules used

#### 1.3 Validation Tasks
**Files**: 
- `framework/tasks/validation/validate-dependencies.md`
- `framework/tasks/validation/validate-bidirectional-dependencies.md`

**Priority**: HIGH
**Dependencies**: System-sync workflow

**Migration Steps**:
1. Apply task template patterns
2. Detect executor capabilities
3. Map workflow integrations
4. Document engineering rules compliance

### Phase 2: Development Components
Upgrade development-focused agents and workflows:

#### 2.1 Developer Agent
**File**: `operations/agents/core/developer.md`
**Migration**: Apply agent template with coding-rules detection

#### 2.2 Feature Development Workflows
**Files**: 
- `operations/workflows/design-new-feature.md`
- `operations/workflows/implement-feature.md`

**Migration**: Apply workflow template with agent sequence detection

### Phase 3: Quality Assurance Components
Upgrade QA and testing components:

#### 3.1 Quality Assurance Agent
**File**: `operations/agents/core/quality-assurance.md`
**Migration**: Apply agent template with testing-rules detection

#### 3.2 Testing Tasks
**Files**: Various testing tasks in `framework/tasks/`
**Migration**: Apply task template with QA capability detection

### Phase 4: Architecture Components
Upgrade architecture and design components:

#### 4.1 Architect Agent
**File**: `operations/agents/core/architect.md`
**Migration**: Apply agent template with system-design-rules detection

#### 4.2 Architecture Workflows
**Files**: System design and architecture workflows
**Migration**: Apply workflow template with design sequence detection

## Migration Process

### Step 1: Backup Current State
```bash
# Create backup branch
git checkout -b pre-template-migration-backup
git add -A
git commit -m "Backup: Pre-template migration state"
git checkout master
```

### Step 2: Apply Template to Single Entity
For each entity to migrate:

1. **Read current entity content**
2. **Analyze content using template patterns**
3. **Generate dependency block**
4. **Insert at top of file**
5. **Validate bidirectional relationships**

### Step 3: Validation Process
After each migration:

1. **Run bidirectional validation**
2. **Check dependency health scores**
3. **Verify no broken relationships**
4. **Test entity functionality**

## Detailed Migration Examples

### Example 1: Orchestrator Agent Migration

**Before**: Standard agent without dependency block
**After**: Enhanced agent with smart dependencies

```markdown
<!-- dependencies
upstream:
  # AUTO-DETECTED Executable Tasks (from task references in content):
  - framework/tasks/system/system-sync.md  # Pattern: 'task: system-sync'
  - framework/tasks/validation/validate-dependencies.md  # Pattern: 'execute validate-dependencies'
  - framework/tasks/memory/capture-primitive-learning.md  # Pattern: 'task: capture-primitive-learning'
  
  # AUTO-DETECTED Engineering Rules (from rule references):
  - framework/engineeringrules/orchestration-rules.md  # Pattern: 'orchestration standards'
  - framework/engineeringrules/memory-rules.md  # Pattern: 'memory management rules'
  
downstream:
  # AUTO-DETECTED (requires search to populate):
  # Search pattern: 'agent: orchestrator|uses: orchestrator'
  # Found in: operations/workflows/system-sync.md, design-new-feature.md
  
validated: 2025-01-27T15:30:00Z
health: 85%  # 85% because downstream requires validation scan
generator: framework/templates/agent.yaml
-->

# Core Orchestrator Agent
[rest of agent content unchanged]
```

### Example 2: System-Sync Workflow Migration

**Before**: Standard workflow
**After**: Enhanced with sequence-based dependency detection

```markdown
<!-- dependencies
upstream:
  # AUTO-DETECTED Agents (from sequence steps):
  - operations/agents/core/orchestrator.md  # Pattern: 'agent: orchestrator'
  - operations/agents/core/developer.md  # Pattern: 'executed_by: developer'
  
  # AUTO-DETECTED Tasks (from workflow steps):
  - framework/tasks/validation/validate-dependencies.md  # Pattern: 'task: validate-dependencies'
  - framework/tasks/system/system-sync.md  # Pattern: 'execute: system-sync'
  
  # AUTO-DETECTED Engineering Rules:
  - framework/engineeringrules/system-design-rules.md  # Pattern: 'system design compliance'
  
downstream:
  # AUTO-DETECTED (requires search):
  # Search pattern: 'workflow: system-sync|uses: system-sync'
  
validated: 2025-01-27T15:30:00Z
health: 90%
generator: framework/templates/workflow.yaml
-->

# System Sync Workflow
[rest of workflow content unchanged]
```

### Example 3: Validation Task Migration

**Before**: Standard task
**After**: Enhanced with capability-based detection

```markdown
<!-- dependencies
upstream:
  # AUTO-DETECTED Executable By (from task category and content):
  - operations/agents/core/orchestrator.md  # Inferred: system-maintenance category
  - operations/agents/core/quality-assurance.md  # Inferred: validation capability
  
  # AUTO-DETECTED Engineering Rules:
  - framework/engineeringrules/testing-rules.md  # Pattern: 'validation standards'
  - framework/engineeringrules/system-design-rules.md  # Pattern: 'dependency requirements'
  
downstream:
  # AUTO-DETECTED (requires search):
  # Search pattern: 'task: validate-dependencies|execute: validate-dependencies'
  # Found in: operations/workflows/system-sync.md
  
validated: 2025-01-27T15:30:00Z
health: 95%
generator: framework/templates/task.yaml
-->

# Validate Dependencies Task
[rest of task content unchanged]
```

## Automation Support

### Manual Migration Process
Since automated script execution has limitations, use this manual approach:

1. **Read entity file**
2. **Apply template patterns manually**
3. **Use Grep tool to find downstream dependencies**
4. **Generate dependency block**
5. **Insert using Edit tool**
6. **Validate using bidirectional validation task**

### Pattern Detection Helpers

**Agent Detection Patterns**:
```regex
# Tasks this agent can execute:
task[s]?:\s*([\w/-]+\.md)
execute[s]?:\s*([\w-]+)
callable_by:\s*\[(.*?)\]

# Engineering rules applied:
engineering_rules.*:\s*([\w/-]+\.md)
framework/engineeringrules/([\w/-]+\.md)
```

**Workflow Detection Patterns**:
```regex
# Agents used in workflow:
agent:\s*([\w-]+)
executed_by:\s*([\w-]+)

# Tasks in sequence:
task:\s*([\w-]+)
uses:\s*framework/tasks/([\w/-]+\.md)
```

**Task Detection Patterns**:
```regex
# Who can execute:
callable_by:\s*\[([^\]]+)\]
executed_by:\s*([\w/-]+)

# Resources used:
template[s]?:\s*([\w/-]+\.yaml)
requires:\s*([\w/-]+\.md)
```

## Quality Assurance

### Migration Validation Checklist
- [ ] Dependency block added to top of file
- [ ] Upstream dependencies accurately detected
- [ ] Downstream dependencies identified (even if search required)
- [ ] Health score calculated and reasonable
- [ ] Bidirectional validation passes
- [ ] Entity functionality unchanged
- [ ] Integration tests pass

### Post-Migration Testing
1. **Run bidirectional validation task**
2. **Execute system-sync to verify integrity**
3. **Test critical workflows end-to-end**
4. **Verify dependency health scores**

## Migration Progress Tracking

### Entity Migration Status
Track migration progress per entity type:

**Agents** (Priority Order):
- [ ] orchestrator.md (CRITICAL)
- [ ] developer.md
- [ ] architect.md  
- [ ] quality-assurance.md
- [ ] [other agents...]

**Workflows** (Priority Order):
- [ ] system-sync.md (CRITICAL)
- [ ] design-new-feature.md
- [ ] implement-feature.md
- [ ] [other workflows...]

**Tasks** (Priority Order):
- [ ] validate-dependencies.md (CRITICAL)
- [ ] validate-bidirectional-dependencies.md (CRITICAL)
- [ ] system-sync.md
- [ ] [other tasks...]

### Success Metrics
- **Dependency Coverage**: % of entities with dependency blocks
- **Health Scores**: Average dependency health across entities
- **Validation Success**: % passing bidirectional validation
- **Integration Integrity**: No broken entity relationships

## Troubleshooting

### Common Issues

**Issue**: Dependency patterns not matching
**Solution**: Review regex patterns in template, test with actual content

**Issue**: Downstream dependencies missing
**Solution**: Use Grep tool to search for entity references across codebase

**Issue**: Health scores low
**Solution**: Run bidirectional validation and fix missing backlinks

**Issue**: Engineering rules not detected
**Solution**: Verify rule reference patterns in entity content

## Next Steps

After completing template-based migration:
1. **Enable automatic dependency validation in system-sync**
2. **Set up continuous dependency health monitoring**  
3. **Create automated migration scripts for future entities**
4. **Establish dependency governance processes**

This migration establishes the foundation for robust bidirectional dependency management across the entire system.