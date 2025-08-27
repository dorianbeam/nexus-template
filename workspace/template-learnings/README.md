# Template Learnings Integration

## Overview
This directory contains EXAMPLE learnings to demonstrate the structure for the future `learning-analysis-pipeline` feature. These are sample files showing how learnings from various Nexus template executions would be organized.

## ⚠️ Note
These are EXAMPLE files created to demonstrate the structure. The actual learning-analysis-pipeline feature is currently being planned in `workspace/features/active/learning-analysis-pipeline/`.

## Purpose
Transform real-world template usage experiences into actionable feature improvements through automated analysis and planning.

## Directory Structure
```
template-learnings/
├── batch-001/              # First batch of learnings
│   ├── execution-001/      # Individual template execution
│   │   ├── learnings.md    # Specific learnings from this execution
│   │   ├── core-learnings.md  # If available from that instance
│   │   └── execution-report.md # Execution summary
│   ├── execution-002/      # Another template execution
│   │   └── learnings.md
│   └── patterns.md         # Aggregated patterns from batch
├── batch-002/              # Next batch
└── all/                    # Symlinks to all learnings for full analysis
```

## Integration with Nexus Template

### Automated Collection
When users run Nexus templates in their own environments, they can contribute learnings back:

1. **During Session Closure**: The close-chat workflow can optionally export learnings
2. **Manual Contribution**: Users can submit their learnings.md files
3. **Automated Sync**: Future enhancement - templates could auto-submit anonymized learnings

### Analysis Pipeline
```bash
# Analyze specific batch
*task analyze-learnings-to-features --input workspace/template-learnings/batch-001/

# Analyze all available learnings
*task analyze-learnings-to-features --input workspace/template-learnings/all/

# Focus on critical issues only
*task analyze-learnings-to-features --input workspace/template-learnings/ --severity CRITICAL
```

### Feature Generation Flow
1. **Collection**: Learnings gathered from multiple template executions
2. **Analysis**: Task identifies patterns and improvement opportunities
3. **Prioritization**: Features ranked by severity × frequency
4. **Planning**: Automatic trigger of plan-feature workflow
5. **Implementation**: Generated feature plans ready for development

## Learning File Format

### Standard Learning Entry
```markdown
## Learning N
**Timestamp**: ISO 8601 format  
**Context**: What was being attempted  
**Observation**: What actually happened  
**Impact**: How it affected the user/system  
**Severity**: LOW | MEDIUM | HIGH | CRITICAL  
**Category**: Template | Workflow | Task | Agent | System  
**Pattern**: Recurring theme if identified
```

### Categories Explained
- **Template**: Issues with templates or missing templates
- **Workflow**: Workflow design or execution problems
- **Task**: Task-specific issues or improvements
- **Agent**: Agent behavior or role clarity issues
- **System**: System-wide or architectural concerns

## Example Learnings

### High-Value Learning Types
1. **Onboarding Friction**: First-time user confusion points
2. **Domain Adaptation**: Issues when using template for non-software domains
3. **Missing Templates**: Common patterns that lack templates
4. **Workflow Gaps**: Scenarios not covered by existing workflows
5. **Integration Issues**: Problems connecting with external systems

### What Makes Good Learning Documentation
- **Specific**: Clear description of the issue
- **Contextual**: Enough background to understand the situation
- **Measurable**: Impact that can be quantified or clearly described
- **Actionable**: Points to a potential solution or improvement

## Benefits

### For Template Maintainers
- Automated feature planning from real usage data
- Pattern detection across multiple deployments
- Prioritized improvement roadmap
- Evidence-based development decisions

### For Template Users
- Contributions lead to improvements
- Common issues get addressed systematically
- Template evolves based on actual usage
- Reduced friction for future users

## Future Enhancements

### Planned Improvements
1. **Anonymous Telemetry**: Opt-in learning submission
2. **Learning Deduplication**: Smart clustering of similar learnings
3. **Success Patterns**: Capture what works well, not just problems
4. **Domain Profiles**: Specialized learning analysis by domain
5. **Learning Dashboard**: Visual analytics of template evolution

### Integration Points
- **CI/CD Pipeline**: Automated learning analysis on PR submission
- **Template Versioning**: Link learnings to specific template versions
- **User Feedback Loop**: Direct user voting on generated features
- **A/B Testing**: Compare template variants based on learnings

## Contributing Learnings

### Manual Submission
1. Create a new execution folder: `execution-NNN/`
2. Add your `learnings.md` file following the format above
3. Include any relevant context files
4. Submit via PR or direct addition

### Automated Collection (Future)
```yaml
# In your template's close-chat workflow
export_learnings:
  enabled: true
  destination: "shared-learnings-repo"
  anonymize: true
  include:
    - learnings
    - patterns
    - session_metrics
```

## Quality Guidelines

### Good Learning Example
```markdown
## Learning 1
**Timestamp**: 2025-08-26T14:30:00Z  
**Context**: Setting up template for healthcare compliance system  
**Observation**: No templates for regulatory compliance workflows  
**Impact**: 3 hours creating custom workflow, may not meet standards  
**Severity**: HIGH  
**Category**: Template  
**Pattern**: Domain-specific compliance needs
```

### Poor Learning Example
```markdown
## Learning 1
**Context**: Something didn't work  
**Observation**: Error happened  
**Impact**: Bad  
```

## Metrics and Success Indicators

### Collection Metrics
- Number of unique template executions
- Learning contribution rate
- Domain diversity coverage
- Geographic distribution (if tracked)

### Analysis Metrics
- Patterns detected per batch
- Features generated per learning
- Time from learning to feature plan
- Implementation success rate

### Impact Metrics
- Reduction in similar learnings over time
- User satisfaction improvement
- Template adoption rate increase
- Time-to-productivity decrease

---
*This system creates a continuous improvement loop where every template execution contributes to making the next one better.*