# Close Chat Workflow

## Critical System Integrity Workflow

This workflow automates session closure tasks to prevent system drift and maintain integrity. It addresses trust-but-verify failures documented in core-learnings patterns #12, #13, #18, #19, #20.

---

## Workflow Definition

```yaml
workflow:
  id: close-chat
  name: Session Closure Automation
  description: >-
    Comprehensive session closure workflow that ensures system integrity through
    learning capture, memory management, feature archival, validation, and synchronization.
    Uses 5-engine orchestrated architecture based on proven system-sync pattern.
  type: maintenance
  priority: critical
  complexity: high
  target_system: system-integrity

context:
  situation: 'User ending session with bye/exit/close command'
  assumptions:
    - 'System may have drift between documentation and reality'
    - 'Memory systems may need rotation or aggregation'
    - 'Features may be complete but not archived'
    - 'Session learnings need capture'
  success_criteria:
    - 'ZERO drift between documentation and filesystem'
    - 'All session learnings captured'
    - 'Memory systems properly managed'
    - 'ALL completed features moved to completed/ folder'
    - 'Feature INDEX.md updated with accurate status and statistics'
    - 'Session summary generated'

# DEPENDENCIES
dependencies:
  tasks:
    critical:
      - framework/tasks/memory/capture-primitive-learning.md
      - framework/tasks/memory/update-project-memory.md
      - framework/tasks/validation/validate-bidirectional-dependencies.md
      - framework/tasks/system/system-sync.md
    
    new_tasks:
      - framework/tasks/session/session-summary.md
      - framework/tasks/session/feature-archival.md
      - framework/tasks/session/closure-report.md
      - framework/tasks/session/sync-active-progress.md
    
    supporting:
      - framework/tasks/memory/aggregate-core-learnings.md
      - framework/tasks/system/update-indices-with-content.md
      - framework/tasks/memory/rotate-project-memory.md
  
  memory_locations:
    - workspace/memory/project-memory.md
    - workspace/memory/core-learnings.md
    - workspace/memory/core-primitives/chat-sessions/
    - workspace/features/active/
    - workspace/features/completed/

# EXECUTION MODES
execution_modes:
  standard:
    description: 'Full closure with all validations'
    timeout: 120s
    engines: all
    
  quick:
    description: 'Fast closure, skip full system sync'
    timeout: 30s
    skip: ['system_synchronization']
    
  force:
    description: 'Minimal checks, emergency closure'
    timeout: 10s
    engines: ['session_capture']
    warning: 'May leave system in inconsistent state'

# 5-ENGINE ARCHITECTURE
engines:
  # ENGINE 1: SESSION CAPTURE (Parallel)
  session_capture:
    execution: parallel
    timeout: 15s
    critical: true
    
    tasks:
      - name: capture_learnings
        action: 'Capture session behavioral patterns'
        command: 'framework/tasks/memory/capture-primitive-learning.md'
        condition: always
        
      - name: generate_summary
        action: 'Create session summary document'
        command: 'framework/tasks/session/session-summary.md'
        output: 'workspace/memory/core-primitives/chat-sessions/session-{date}.md'
        
      - name: update_memory
        action: 'Record session milestone'
        command: 'framework/tasks/memory/update-project-memory.md'
        milestone_type: 'session_closure'
    
    error_handling:
      on_failure: continue
      log_errors: true
      
  # ENGINE 2: SYSTEM VALIDATION (Sequential)
  system_validation:
    execution: sequential
    timeout: 45s
    critical: true
    
    tasks:
      - name: EXECUTION_VERIFICATION_GATE
        action: 'MANDATORY: Prove each task was actually executed'
        execution: 'BLOCKING - Cannot proceed without evidence'
        enforcement: 'CRITICAL DIRECTIVE - No exceptions allowed'
        
        verification_requirements:
          task_execution_proof:
            - "For EACH task listed below, show actual execution evidence"
            - "File modifications alone are NOT sufficient proof"
            - "Must demonstrate command execution or tool usage"
            - "Claims without evidence = AUTOMATIC FAILURE"
          
          required_executions:
            1_capture_learnings: 
              task: "framework/tasks/memory/capture-primitive-learning.md"
              evidence_required: "Show actual pattern extraction, not just summary"
              verification: "Must demonstrate learning capture process execution"
              
            2_session_summary:
              task: "framework/tasks/session/session-summary.md" 
              evidence_required: "Show summary generation process, not just text output"
              verification: "Must demonstrate summary task execution"
              
            3_update_memory:
              task: "framework/tasks/memory/update-project-memory.md"
              evidence_required: "Show actual memory update execution following task steps"
              verification: "Must demonstrate full task sequence execution"
              
            4_validate_indices:
              task: "framework/tasks/system/update-indices-with-content.md"
              evidence_required: "Show filesystem verification and INDEX updating process"
              verification: "Must demonstrate actual validation execution"
              
            5_validate_dependencies:
              task: "framework/tasks/validation/validate-bidirectional-dependencies.md"
              evidence_required: "Show dependency checking process execution"
              verification: "Must demonstrate validation task execution"
        
        blocking_enforcement:
          failure_response: "HALT WORKFLOW - Return to task execution"
          no_bypass: "Cannot proceed to completion without proof"
          pattern_detection: "If claiming completion without execution = Learning #8/#9 violation"
          mandatory_correction: "Must execute actual tasks before proceeding"
        
      - name: ANTI_SUBSTITUTION_CHECK
        action: 'Detect workflow substitution patterns'
        execution: 'Automated pattern detection'
        
        substitution_patterns_to_detect:
          summary_substitution: "Generated summary instead of executing tasks"
          claim_substitution: "Made completion claims instead of showing evidence"  
          description_substitution: "Described what should happen instead of proving it happened"
          confidence_substitution: "Expressed confidence instead of providing proof"
        
        detection_triggers:
          - "If response contains completion claims without execution evidence: TRIGGER"
          - "If summary provided without task-by-task proof: TRIGGER" 
          - "If confident language used without supporting evidence: TRIGGER"
          - "If workflow 'completion' claimed without individual task verification: TRIGGER"
        
        anti_pattern_response:
          immediate_halt: "AUTOMATIC HALT - Pattern violation detected"
          pattern_enforcement: "Execute actual tasks immediately - no summaries allowed"
          mandatory_correction: "Load and run each task file with evidence"
          automatic_learning_update: "Auto-document pattern occurrence in core-learnings.md"
        
      - name: verify_indices
        action: 'Verify INDEX files match filesystem'
        command: 'framework/tasks/system/update-indices-with-content.md'
        validation: 'Check drift between documentation and reality'
        
      - name: validate_dependencies
        action: 'Check bidirectional dependencies'
        command: 'framework/tasks/validation/validate-bidirectional-dependencies.md'
        fix_issues: true
        
      - name: check_features
        action: 'Identify and move completed features to completed folder'
        scan: 'workspace/features/active/*/progress.md'
        criterion: 'progress: 100%'
        auto_move: true
        update_index: true
    
    error_handling:
      on_failure: log_and_continue
      report_issues: true
      
  # ENGINE 3: MEMORY MANAGEMENT (Conditional)
  memory_management:
    execution: conditional
    timeout: 20s
    critical: false
    
    conditions:
      - name: rotation_check
        if: 'project-memory entries >= 30'
        then: 'framework/tasks/memory/rotate-project-memory.md'
        backup_first: true
        
      - name: aggregation_check
        if: 'core-learnings entries >= 20'
        then: 'framework/tasks/memory/aggregate-core-learnings.md'
        preserve_patterns: true
        
      - name: pattern_extraction
        if: 'entry_count % 5 == 0'
        then: 'framework/tasks/memory/extract-memory-patterns.md'
        output: 'workspace/memory/patterns/extracted/'
    
    error_handling:
      on_failure: skip
      retry: 1
      
  # ENGINE 4: FEATURE LIFECYCLE (Parallel)
  feature_lifecycle:
    execution: parallel
    timeout: 30s
    critical: false
    
    tasks:
      - name: scan_completed_features
        action: 'Scan all active features for completion status'
        scan_pattern: 'workspace/features/active/*/progress.md'
        look_for: 'progress: 100'
        collect_list: true
        priority: critical
        
      - name: archive_completed
        action: 'Move ALL completed features to completed/ folder'
        command: 'framework/tasks/session/feature-archival.md'
        source: 'workspace/features/active/'
        target: 'workspace/features/completed/'
        criterion: 'progress: 100%'
        force_move: true
        preserve_structure: true
        priority: critical
        
      - name: sync_active_progress
        action: 'Sync progress from active feature files to INDEX.md'
        command: 'framework/tasks/session/sync-active-progress.md'
        scan_pattern: 'workspace/features/active/*/progress.md'
        extract_pattern: 'Overall Progress: (\d+)%'
        update_target: 'workspace/features/INDEX.md'
        match_by: 'feature directory name'
        recalculate_average: true
        priority: medium
        note: 'Prevents progress drift between feature files and system INDEX'
        
      - name: update_registry
        action: 'ALWAYS update feature INDEX files after any feature movement'
        update: 'workspace/features/INDEX.md'
        statistics: true
        force_update: true
        recalculate_stats: true
        priority: critical
        note: 'This runs EVERY session regardless of feature movements'
        
      - name: validate_gates
        action: 'Document quality gate status for moved features'
        check: 'quality-gates.md'
        record_status: true
        allow_partial: true
    
    error_handling:
      on_failure: rollback
      backup_before: true
      
  # ENGINE 5: SYSTEM SYNCHRONIZATION (Orchestrated)
  system_synchronization:
    execution: orchestrated
    timeout: 60s
    critical: false
    skip_in: ['quick', 'force']
    
    delegation:
      - name: full_sync
        action: 'Execute comprehensive system sync'
        command: 'framework/tasks/system/system-sync.md'
        mode: 'standard'
        phases:
          - structure_update
          - indices_update
          - validation
          - memory_check
          - reporting

# WORKFLOW SEQUENCE
sequence:
  - step: initialization
    action: 'Initialize closure context'
    capture:
      - session_id
      - timestamp
      - user_confirmation
    
  - step: CRITICAL_PATTERN_ENFORCEMENT
    action: 'AUTOMATIC EXECUTION ENFORCEMENT - NO USER INTERACTION'
    blocking: true
    automatic: true
    
    enforcement_rules:
      - "Learning #8/#9 patterns detected - enforcement active"
      - "Must execute actual tasks, not generate summaries"
      - "Must provide execution evidence, not completion claims"
      - "Must load and run each task file individually"
      - "Automatic failure if substitution patterns detected"
    
    commitment_enforced:
      - "Execute EACH task file individually with evidence"
      - "Provide tool usage proof, not just summaries"
      - "Halt immediately if cannot prove actual execution"
      - "No completion claims without step-by-step evidence"
    
  - step: backup_critical
    action: 'Backup critical files'
    files:
      - workspace/memory/project-memory.md
      - workspace/memory/core-learnings.md
      - workspace/features/INDEX.md
    
  - step: execute_engines
    action: 'Run 5-engine orchestration'
    order:
      1: session_capture (parallel)
      2: system_validation (sequential)
      3: memory_management (conditional)
      4: feature_lifecycle (parallel)
      5: system_synchronization (orchestrated)
    
  - step: generate_report
    action: 'Create closure report'
    command: 'framework/tasks/session/closure-report.md'
    include:
      - learnings_captured
      - features_archived
      - memory_rotated
      - issues_found
      - issues_fixed
    
  - step: EXECUTION_EVIDENCE_AUDIT
    action: 'FINAL VERIFICATION - Prove all tasks were executed'
    blocking: true
    critical: true
    
    mandatory_evidence_check:
      verification_method: "For each engine, show actual execution evidence"
      
      engine_1_evidence:
        - "capture-primitive-learning.md: Show learning extraction process"
        - "session-summary.md: Show summary generation process"
        - "update-project-memory.md: Show memory update process"
        evidence_format: "Tool usage, file operations, actual execution steps"
        
      engine_2_evidence:
        - "update-indices-with-content.md: Show filesystem verification process"
        - "validate-bidirectional-dependencies.md: Show dependency checking process"
        evidence_format: "Validation steps, results, corrections made"
        
      engine_3_4_5_evidence:
        - "Memory management: Show rotation/aggregation if triggered"
        - "Feature archival: Show completed feature movements" 
        - "System sync: Show sync process execution"
        evidence_format: "Process execution, not just claims"
    
    failure_conditions:
      - "If any engine shows only summary/claims without execution: FAIL"
      - "If completion claimed without step-by-step evidence: FAIL"
      - "If confident language used without supporting proof: FAIL"
      - "If Learning #8/#9 patterns detected in responses: FAIL"
    
    failure_response:
      action: "AUTOMATIC HALT - Execute tasks immediately"
      enforcement: "Load and run each task file now - no bypass allowed"
      requirement: "Provide actual execution evidence before proceeding"
      automatic_documentation: "Auto-update core-learnings.md with violation"
  
  - step: final_validation
    action: 'Verify system integrity ONLY after evidence provided'
    prerequisite: 'EXECUTION_EVIDENCE_AUDIT must pass'
    checks:
      - execution_evidence_verified
      - no_substitution_patterns_detected
      - actual_tasks_completed
      - system_integrity_maintained

# QUALITY GATES
quality_gates:
  - gate: backup_complete
    trigger: 'before destructive operations'
    criteria:
      - 'All critical files backed up'
      - 'Sufficient disk space'
      - 'Write permissions verified'
    
  - gate: session_captured
    trigger: 'after session_capture engine'
    criteria:
      - 'Learnings documented'
      - 'Summary generated'
      - 'Memory updated'
    
  - gate: validation_passed
    trigger: 'after system_validation engine'
    criteria:
      - 'No critical drift'
      - 'Dependencies valid'
      - 'Features identified'
    
  - gate: closure_complete
    trigger: 'after all engines'
    criteria:
      - 'All engines executed'
      - 'No data loss'
      - 'System integrity maintained'

# ERROR HANDLING
error_handling:
  strategies:
    phase_independence:
      description: 'Each engine can fail independently'
      recovery: 'Continue with other engines'
      
    rollback_capability:
      description: 'Restore from backups on critical failure'
      trigger: 'Data loss or corruption detected'
      
    user_notification:
      description: 'Clear error messages to user'
      format: '❌ {engine}: {error} - {recovery_option}'
  
  failure_scenarios:
    memory_rotation_failure:
      action: 'Skip rotation, log for next session'
      severity: medium
      
    feature_archival_failure:
      action: 'Leave in active, report issue'
      severity: low
      
    validation_failure:
      action: 'Generate detailed report, require manual fix'
      severity: high

# PERFORMANCE OPTIMIZATION
performance:
  parallel_operations:
    - session_capture tasks
    - feature_lifecycle tasks
  
  conditional_execution:
    - memory_rotation (only if needed)
    - pattern_extraction (every 5 entries)
    - full_sync (not in quick mode)
  
  caching:
    - INDEX file contents
    - Feature status checks
    - Memory entry counts

# INTEGRATION POINTS
integration:
  orchestrator:
    commands: ['bye', 'exit', 'close', 'quit']
    routing: 'workflow close-chat'
    priority: high
    
  agents:
    all_agents: 'Must support close-chat command'
    context_preservation: 'Save state before closure'
    handoff: 'Return to orchestrator for closure'
    
  memory_system:
    triggers:
      - '30 entries → rotation'
      - '20 learnings → aggregation'
      - '5 entries → pattern extraction'

# SUCCESS METRICS
success_metrics:
  zero_drift: 'Documentation matches reality'
  data_protection: 'No information lost'
  feature_management: 'ALL completed features moved and INDEX updated'
  timing_targets:
    standard: '<2 minutes'
    quick: '<30 seconds'
    force: '<10 seconds'
  user_satisfaction: 'Clear feedback and control'

# COMPLETION MESSAGE
completion_message: |
  ✅ Session Closure Complete!
  
  Summary:
  - Learnings Captured: {learning_count}
  - Features Moved to Completed: {archived_count}
  - Feature INDEX Updated: {index_updated}
  - Memory Status: {memory_health}
  - System Integrity: {validation_status}
  - Issues Fixed: {issues_fixed}
  
  Closure Report: {report_location}
  
  Thank you for using Nexus! 
  Your system is ready for the next session. 👋
```

---

## Usage

### From Orchestrator
```
bye
exit
close
quit
```

### From Any Agent
All agents automatically support session closure through orchestrator handoff.

### Manual Execution
```
*workflow close-chat
*workflow close-chat --mode quick
*workflow close-chat --mode force
```

---

## Critical Notes

1. **Always backs up** critical files before operations
2. **User confirmation** required for destructive operations
3. **Phase independence** allows partial completion
4. **Rollback capability** for safety
5. **Performance modes** for different scenarios

This workflow ensures system integrity is maintained across all chat sessions.