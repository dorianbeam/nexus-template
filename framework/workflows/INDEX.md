# Framework Workflows Index

**Total Workflows**: 4  
**Categories**: Feature Management, Session Management

## Feature Management Workflows (3)
- `design-new-feature.md` - Orchestrator workflow for complete feature creation (planning + implementation)
- `plan-feature.md` - Interactive feature planning with elicitation and design
- `implement-feature.md` - Feature implementation and workspace creation from planning artifacts

## Session Management Workflows (1)
- `close-chat.md` - Session closure with system integrity checks, memory management, and feature archival

## Workflow Metadata
```yaml
workflows:
  feature_management:
    - id: design-new-feature
      type: orchestrator
      complexity: medium
      delegates_to: [plan-feature, implement-feature]
      purpose: Complete feature creation workflow
      
    - id: plan-feature
      type: planning
      complexity: high
      outputs: [feature-definition, technical-design, resource-plan]
      purpose: Interactive feature planning and design
      
    - id: implement-feature
      type: implementation
      complexity: medium
      requires: planning_artifacts
      purpose: Create feature workspace from artifacts
      
  session_management:
    - id: close-chat
      type: maintenance
      priority: critical
      complexity: high
      engines: 5
      purpose: Automated session closure with system integrity
```

## Quick Access Commands
- `*workflow design-new-feature` - Start complete feature creation
- `*workflow plan-feature` - Plan a new feature interactively
- `*workflow implement-feature` - Create workspace from planning artifacts
- `*workflow close-chat` - Execute session closure with integrity checks
- `bye` / `exit` / `quit` / `close` - Trigger close-chat workflow

## Workflow Relationships
```
design-new-feature (orchestrator)
├── plan-feature (planning phase)
│   ├── feature-definition.yaml
│   ├── technical-design.yaml
│   ├── resource-plan.yaml
│   ├── elicitation-insights.yaml
│   └── planning-complete.yaml
└── implement-feature (implementation phase)
    ├── prd.md
    ├── progress.md
    ├── quality-gates.md
    ├── active-context.md
    └── feature-checklist.md

close-chat (maintenance)
├── Session Capture Engine
├── System Validation Engine  
├── Memory Management Engine
├── Feature Lifecycle Engine
└── System Synchronization Engine
```

---
*Workflows provide coordinated multi-step processes for the Nexus system*