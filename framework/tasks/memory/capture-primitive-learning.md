# Task: Capture Primitive Learning
**Type**: Learning Capture  
**Category**: Memory & Intelligence  
**Priority**: HIGH  
**Created**: 2025-08-26T12:45:00Z  

## Purpose
Quick capture of LLM behavioral patterns, limitations, and learning opportunities as they occur during any session. Documents honest assessments of what LLMs actually can and cannot do.

## Trigger Conditions
- User says: "capture learning", "primitive", "I noticed", "pattern detected"
- LLM recognizes overengineering or unrealistic capability claims
- Quality gate failures or concerns
- Error recovery or fallback activation
- Session closure or context switching
- Anytime a behavioral pattern is observed

## Capture Process

### 1. Quick Capture Format
When triggered, immediately capture to workspace/memory/core-primitives/learnings.md:

```markdown
## Learning #[next_number]: [Pattern Name]
**Date**: YYYY-MM-DD
**Context**: [What feature/task exposed this]
**Pattern**: [What behavior was observed]
**Reality**: [What actually is possible]
**Lesson**: [What to remember for future]
```

### 2. Pattern Categories
Classify the learning into one of these categories:
- **Capability Limitations**: What LLMs actually can't do
- **Overengineering Patterns**: Where complexity exceeded capability
- **Context Management**: Context window and memory limitations
- **Consistency Issues**: Cross-session inconsistencies
- **False Confidence**: Where LLMs claimed abilities they don't have
- **Process Violations**: Not following own workflows/systems
- **Validation Failures**: Marking things complete without testing

### 3. Validation Questions
Before capturing, ask:
- Is this a genuine limitation or just poor implementation?
- Has this pattern been observed before?
- What's the honest assessment of capability?
- How can future sessions avoid this?

## Implementation

### Interactive Capture
```yaml
capture_flow:
  1_trigger: "User invokes capture or pattern detected"
  2_gather: "Collect context about what happened"
  3_classify: "Determine pattern category"
  4_document: "Write to learnings.md with next number"
  5_confirm: "Show captured learning to user"
```

### Automated Capture Points
```yaml
automatic_triggers:
  quality_gates:
    on: [FAIL, CONCERNS]
    action: "Prompt for learning about why it failed"
    
  error_handling:
    on: "Fallback activation"
    action: "Document what caused the error"
    
  workflow_completion:
    on: "Workflow complete"
    action: "Any learnings from this workflow?"
    
  session_closure:
    on: "Chat ending"
    action: "Capture session learnings before close"
```

## File Locations
```
workspace/memory/core-primitives/
├── learnings.md                  # Main learning log (18+ entries)
├── patterns/                     # Identified patterns
│   ├── trust-but-verify.md       # Index drift pattern
│   ├── overengineering.md        # Complexity pattern
│   └── partial-file-reading.md   # Incomplete loading
└── chat-sessions/                # Session-specific learnings
    └── session-YYYY-MM-DD.md    # Individual session insights
```

## Usage Examples

### Example 1: Overengineering Detection
```
User: "This seems too complex"
System: "Capturing learning about overengineering..."
*Writes Learning #019 about unnecessary complexity*
```

### Example 2: Validation Failure
```
System: "Quality gate FAILED"
System: "What learning should we capture about this failure?"
*Documents why the validation failed*
```

### Example 3: Session Closure
```
User: "bye"
System: "Before closing, any learnings to capture from this session?"
System: "Consider: What couldn't be done? What was overengineered?"
```

## Integration Points

### With Orchestrator
- Available via: `*capture-learning` or `*primitive`
- Natural language triggers in routing_patterns
- Integrated in help menu as learning command

### With Workflows
- Add to workflow completion steps
- Trigger on quality gate issues
- Include in error handling paths

### With Quality Gates
- Automatic prompt on FAIL or CONCERNS
- Document why gates didn't pass
- Learn from validation failures

## Success Metrics
- Capture rate: 1+ learning per session
- Pattern identification: 3+ similar learnings = pattern
- Honesty level: No sugar-coating limitations
- Usage frequency: Used when patterns observed

## Important Notes
1. **Be Honest**: Document real limitations, not aspirational capabilities
2. **Be Specific**: Include concrete examples and context
3. **Be Constructive**: Focus on what TO do, not just what failed
4. **Be Consistent**: Use the standard format for all captures
5. **Be Proactive**: Capture as soon as pattern observed, don't wait

---
**Status**: READY  
**Command**: `*capture-learning` or `*primitive`  
**Auto-triggers**: Quality gates, errors, workflow completion, session closure