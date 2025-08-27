# Framework Foundation
**Version**: 3.2.0  
**Purpose**: Core system framework - registry, rules, and templates

## Framework Structure
```
framework/
├── FRAMEWORK.md           # This index
├── components.md         # Component registry
├── quality-standards.md  # Rules and standards
└── templates/           # Generation templates
    ├── agent.yaml       # Agent template
    ├── workflow.yaml    # Workflow template
    ├── task.yaml        # Task template
    ├── checklist.yaml   # Checklist template
    ├── validation.yaml  # Validation template
    └── document.md      # Document template
```

## Component Registry

The `components.md` file tracks all system components:
- Agents (orchestrator + future specialists)
- Workflows (development + future processes)
- Checklists (quality-gate + future validations)
- Features (extracted patterns)
- Tasks (emerging from features)

## Quality Standards

The `quality-standards.md` file defines:
- Engineering principles
- Naming conventions
- Quality gates (PASS/CONCERNS/FAIL/WAIVED)
- Documentation standards
- Code standards
- Testing requirements

## Templates

### Generation Templates
All system components generated from templates:

| Template | Purpose | Usage |
|----------|---------|-------|
| agent.yaml | Create new agents | When task repeats >3x/week |
| workflow.yaml | Create workflows | When process repeats >2x/week |
| task.yaml | Create tasks | When action pattern emerges |
| checklist.yaml | Create checklists | When validation needed |
| validation.yaml | Create validators | When quality gate needed |
| document.md | Create docs | When documentation needed |

### Template Usage

#### Creating an Agent
```bash
*generate agent [name] --template framework/agent.yaml
```

#### Creating a Workflow
```bash
*generate workflow [name] --template framework/workflow.yaml
```

## Pattern Evolution

### Component Lifecycle
```
Feature → Pattern Recognition → Template Usage → Component Creation → Registry Update
```

### Evolution Triggers
1. **Features → Patterns**: Same solution in >3 features
2. **Patterns → Templates**: Pattern proves reusable
3. **Templates → Components**: Generated from template
4. **Components → Registry**: Tracked and managed

## Framework Principles

### 1. Minimal Core
- Start with least components
- Add only when patterns prove need
- Remove when obsolete

### 2. Pattern-Driven
- Components emerge from usage
- Templates capture proven patterns
- Registry tracks everything

### 3. Quality First
- All components pass quality gates
- Standards enforced consistently
- Evidence collected for decisions

### 4. Feature-Centric
- Features drive all development
- Patterns extracted from features
- Components serve features

## Integration Points

### With Features
- Features use templates for consistency
- Successful patterns become templates
- Templates evolve from feature learnings

### With Orchestrator
- Orchestrator uses registry for routing
- Applies quality standards
- Generates from templates

### With Operations
- Operations reference framework
- Components registered here
- Standards applied from here

## Maintenance

### Registry Updates
- Update components.md when adding/removing
- Track version changes
- Document deprecations

### Template Evolution
- Update templates based on learnings
- Version templates for compatibility
- Test template changes

### Standards Review
- Review quality-standards quarterly
- Update based on team learnings
- Ensure alignment with goals

## Quick Reference

### Check Component Status
```bash
*registry status
```

### View Quality Standards
```bash
*standards show
```

### List Available Templates
```bash
*template list
```

### Generate Component
```bash
*generate [type] [name]
```

## Metrics

### Framework Health
- Component Count: Track growth
- Template Usage: Monitor effectiveness
- Quality Scores: Track compliance
- Pattern Extraction Rate: Innovation metric

### Component Metrics
- Usage Frequency
- Quality Gate Pass Rate
- Modification Frequency
- Dependency Count