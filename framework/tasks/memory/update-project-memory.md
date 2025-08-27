# Update Project Memory Task
**Task ID**: update-project-memory  
**Priority**: CRITICAL - Execute at EVERY milestone  
**Location**: framework/tasks/memory/update-project-memory.md  
**Supersedes**: update-active-context.md  

## 🎯 PURPOSE
Maintain intelligent project-level memory with pattern extraction and suggestion generation. This task supersedes update-active-context.md, providing a more intelligent, pattern-aware memory system that learns from user behavior.

## ⚡ QUICK EXECUTION (Copy & Execute)
```yaml
EXECUTE_NOW:
  1_READ: workspace/memory/project-memory.md (check entry count)
  2_ANALYZE:
    - Entry_Count: Check if rotation needed (>30)
    - Pattern_Trigger: Check if pattern extraction needed (every 5 entries)
  3_UPDATE:
    - Add_Entry: New milestone at top
    - Rotate: If >30 entries, archive oldest
    - Extract: If trigger hit, run pattern extraction
  4_WRITE: Save with embedded triggers
  5_SUGGEST: Generate suggestions if patterns found
```

## 📋 DETAILED STEPS

### Step 1: Load Current Memory
```yaml
action: READ
file: workspace/memory/project-memory.md
extract:
  - current_entry_count
  - last_pattern_check
  - pending_suggestions
  - recent_patterns
validation:
  - Check rotation needed (>30)
  - Check pattern trigger (count % 5 == 0)
```

### Step 2: Prepare Memory Entry (ENHANCED FORMAT)
```yaml
action: PREPARE
entry_format:
  timestamp: "{{current_utc_iso8601}}"
  milestone_type: "{{type}}"  # agent_switch | workflow_complete | quality_gate | feature_work
  entry:
    ACTION: "{{user_action_high_level}}"
    PROJECT: "{{project_or_feature_name}}"  # NEW: Track project/feature
    TASK: "{{specific_task}}"               # NEW: Track task executed
    WORKFLOW: "{{workflow_name}}"           # NEW: Track workflow used
    SESSION: "{{chat_session_id}}"          # NEW: Track session ID
    CONTEXT: "{{detailed_context}}"
    AGENT: "{{current_agent}}"
    MILESTONE: "{{milestone_type}}"
    PATTERN: "{{detected_behavior}}"        # NEW: Track patterns
    LEARNING: "{{key_learning}}"            # NEW: Track learnings
    
  feature_reference:  # Only if working on feature
    feature_id: "{{feature_name}}"
    summary: "{{one_line_summary}}"
    phase: "{{current_phase}}"
```

### Step 3: Check Triggers
```yaml
action: ANALYZE
triggers:
  rotation_check:
    condition: "entry_count >= 30"
    action: "Archive oldest 5 entries"
    
  pattern_extraction:
    condition: "(entry_count % 5) == 0"
    action: "Run extraction-engine.md"
    output: "workspace/memory/patterns/extracted/"
    
  suggestion_generation:
    condition: "new_patterns_found"
    action: "Run suggestion-engine.md"
    confidence: ">70%"
```

### Step 4: Write Updated Memory
```yaml
action: WRITE
file: workspace/memory/project-memory.md
format:
  header:
    - "# PROJECT MEMORY | Updated: {{timestamp}} | Entries: {{count}}/30"
    - "**PATTERN CHECK**: {{status}} (triggers at {{next_trigger}} entries)"
    - "**SUGGESTIONS**: {{suggestion_count}} available"
    - "**SUPERSEDES**: workspace/memory/active-context.md"
    - ""
  
  latest_entry:
    - "## Latest Entry | {{timestamp}}"
    - "- ACTION: {{action}}"
    - "- CONTEXT: {{context}}"
    - "- MILESTONE: {{milestone_type}}"
    - "- PATTERN: {{pattern_hint}}"
    - ""
    
  previous_entries:
    - "{{maintain_29_or_less_entries}}"
    
  embedded_triggers:
    - "<!-- TRIGGER: Pattern check at {{next_trigger}} entries -->"
    - "<!-- TRIGGER: Rotation at 30 entries -->"
```

### Step 5: Pattern Extraction (if triggered)
```yaml
action: EXTRACT
when: "entry_count % 5 == 0"
process:
  scan_entries:
    range: "last 15 entries"
    identify: "repeated sequences"
    threshold: "3+ occurrences"
    
  create_pattern:
    location: "workspace/memory/patterns/extracted/{{pattern_id}}.yaml"
    format:
      pattern_id: "{{generated_id}}"
      confidence: "{{score}}"
      occurrences: "{{count}}"
      sequence: "{{action_sequence}}"
      suggestion: "{{derived_insight}}"
```

### Step 6: Generate Suggestions (if patterns found)
```yaml
action: SUGGEST
when: "confidence > 70%"
process:
  analyze_patterns:
    source: "workspace/memory/patterns/extracted/"
    threshold: "confidence > 0.7"
    
  generate_suggestions:
    location: "workspace/memory/suggestions/active.md"
    types:
      - new_agent: "User frequently does X, suggest agent Y"
      - workflow: "Pattern indicates workflow Z would help"
      - optimization: "Repeated action could be automated"
```

## 🔄 INTEGRATION POINTS

### Orchestrator Integration
```yaml
location: operations/agents/core/orchestrator.md
updates_needed:
  step_3_5:  # NEW STEP
    action: "Load workspace/memory/project-memory.md"
    fallback: "Load workspace/memory/active-context.md if not exists"
    validate: "Check entry count and triggers"
    
  step_16:  # UPDATE REFERENCE
    old: "Run framework/tasks/memory/update-project-memory.md"
    new: "Run framework/tasks/memory/update-project-memory.md"
    
  handoff_protocol:
    add: "Update project memory before handoff"
    trigger: "Mark as agent_switch milestone"
```

### Quality Gate Integration
```yaml
location: All quality gate files
integration:
  on_decision:
    trigger: "update-project-memory"
    milestone_type: "quality_gate"
    capture: "decision and rationale"
```

### Agent Template Integration
```yaml
location: framework/templates/agent.yaml
updates_needed:
  memory_awareness:
    add_section: "project_memory"
    instructions:
      - "Load project memory on activation"
      - "Update at key milestones"
      - "Check suggestions before actions"
```

## 📊 MILESTONE TYPES

### Automatic Triggers
1. **agent_switch**: Any agent transformation
2. **workflow_complete**: Workflow completion
3. **quality_gate**: Gate decisions (PASS/FAIL/CONCERNS)
4. **feature_milestone**: Feature phase completion
5. **error_resolution**: Problem solved
6. **pattern_detected**: 3+ similar actions

### Entry Priorities
- **HIGH**: Agent switches, workflow completions
- **MEDIUM**: Quality gates, feature work
- **LOW**: Routine file operations

## ⚠️ CRITICAL RULES

1. **SUPERSEDES**: This replaces update-active-context.md completely
2. **30 ENTRY LIMIT**: Rotate to maintain performance
3. **PATTERN TRIGGERS**: Check every 5 entries
4. **HIGH-LEVEL ONLY**: No implementation details
5. **FEATURE REFERENCES**: One-line summaries only

## 🎯 QUICK REFERENCE

### When to Execute
- Agent transformations
- Workflow completions
- Quality gate decisions
- Feature milestones
- Error resolutions
- Every 5 memory entries (pattern check)

### What to Track
- High-level user actions
- Project movements
- Decision patterns
- Tool preferences
- Error patterns
- Success patterns

### Validation Checks
- [ ] Entry count ≤ 30
- [ ] Pattern check if needed
- [ ] Suggestions generated
- [ ] No duplicate entries
- [ ] Proper milestone type

## 📝 MEMORY FORMAT TEMPLATE

```markdown
# PROJECT MEMORY | Updated: {{timestamp}} | Entries: {{count}}/30
**PATTERN CHECK**: {{PENDING/COMPLETE}} (triggers at {{number}} entries)
**SUGGESTIONS**: {{count}} available
**SUPERSEDES**: workspace/memory/active-context.md

## Latest Entry | {{timestamp}}
- ACTION: {{high_level_action}}
- CONTEXT: {{project_context}}
- MILESTONE: {{milestone_type}}
- PATTERN: {{detected_pattern_or_none}}

## Previous Entries
[Maintain up to 29 previous entries in reverse chronological order]

<!-- TRIGGER: Pattern check at {{next_5_multiple}} entries -->
<!-- TRIGGER: Rotation at 30 entries -->
```

## 🔗 RELATED COMPONENTS

- **Extraction Engine**: workspace/memory/patterns/extraction-engine.md
- **Suggestion Engine**: workspace/memory/patterns/suggestion-engine.md
- **Pattern Storage**: workspace/memory/patterns/extracted/
- **Active Suggestions**: workspace/memory/suggestions/active.md

---
**REMEMBER**: This task creates an intelligent memory system that learns from user behavior and suggests improvements. Always execute at milestones!