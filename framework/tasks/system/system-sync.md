<!-- dependencies
upstream:
  # AUTO-DETECTED Executable By (from orchestration and task category):
  - operations/agents/core/orchestrator.md  # Pattern: 'Execute system-sync super task'
  - operations/agents/core/quality-assurance.md  # Inferred: system-maintenance category
  
  # AUTO-DETECTED Engineering Rules Applied:
  - framework/engineeringrules/system-design-rules.md  # Applied: system-integrity
  - framework/engineeringrules/quality-rules.md  # Applied: PASS/CONCERNS/FAIL/WAIVED framework
  - framework/engineeringrules/orchestration-rules.md  # Applied: multi-phase-orchestration
  
  # AUTO-DETECTED Sub-Tasks Orchestrated:
  - framework/tasks/system/update-system-structure.md  # Pattern: 'update-system-structure.md'
  - framework/tasks/system/update-indices-with-content.md  # Pattern: 'update-indices-with-content.md'
  - framework/tasks/validation/validate-bidirectional-dependencies.md  # Pattern: 'validate-bidirectional-dependencies.md'
  - framework/tasks/validation/validate-dependencies.md  # Pattern: 'validate-dependencies.md'
  # REMOVED: update-active-context.md (deprecated, use update-project-memory.md)
  - framework/tasks/memory/update-project-memory.md  # Pattern: 'update-project-memory.md'
  
downstream:
  # AUTO-DETECTED Dependencies (workflows/tasks that use system-sync):
  # Search pattern: 'sync|system-sync|*sync'
  # NOTE: System-sync is typically invoked manually or by orchestrator
  
validated: 2025-01-27T16:15:00Z
health: 90%  # 90% - upstream complete, downstream typically ad-hoc usage
generator: framework/templates/task.yaml
-->

# Task: System Sync - Critical System Maintenance Super Task
**Task ID**: system-sync  
**Category**: system-maintenance  
**Priority**: CRITICAL  
**Execution**: Orchestrated multi-phase process  
**Type**: Super Task (orchestrates multiple tasks)

## 🚨 CRITICAL SYSTEM TASK
This is the master synchronization task that ensures complete system integrity by orchestrating ALL maintenance tasks in proper dependency order. Execute this regularly to prevent system drift and maintain documentation accuracy.

## Purpose
Unified system synchronization that updates structure maps, indices, validates dependencies, and synchronizes memory systems in a single, orchestrated operation. Ensures zero inconsistencies and maintains system integrity.

## When to Execute
- **Mandatory**: After feature completion
- **Mandatory**: Before major milestones
- **Recommended**: Daily during active development
- **Automatic**: If >24 hours since last sync
- **Critical**: After structural changes
- **Emergency**: When inconsistencies detected

## Task Orchestration Architecture

```yaml
execution_phases:
  phase_1_structure:  # Sequential - Foundation
    tasks:
      - update-system-structure.md
      - update-indices-with-content.md  # Now includes dependency extraction
    execution: sequential
    rationale: Structure must be accurate before indices
    
  phase_2_bidirectional:  # NEW - Critical Dependency Validation
    tasks:
      - validate-bidirectional-dependencies.md
      - auto-fix-missing-backlinks
      - generate-dependency-registry
    execution: sequential
    rationale: Ensure all dependencies bidirectional before validation
    
  phase_3_validation:  # Sequential - Verification (was phase_2)
    tasks:
      - validate-dependencies.md  # Enhanced with bidirectional checks
      - quality-gate-check
    execution: sequential
    rationale: Validate after bidirectional integrity ensured
    
  phase_4_memory:  # Parallel - Memory Systems (was phase_3)
    tasks:
      # REMOVED: update-active-context.md (deprecated)
      - update-project-memory.md
      - update-operations-manifest
    execution: parallel
    rationale: Independent memory systems
    
  phase_5_reporting:  # Sequential - Documentation (was phase_4)
    tasks:
      - generate-sync-report
      - update-last-sync-timestamp
      - dependency-health-summary  # NEW
    execution: sequential
    rationale: Final summary after all updates
```

## Execution Steps

### Step 1: Pre-Sync Validation
```yaml
pre_sync_checks:
  - Check last sync timestamp
  - Verify write permissions
  - Create backup directory
  - Check available disk space
  - Validate task availability
  
abort_conditions:
  - Sync running (lock file exists)
  - Insufficient permissions
  - Critical task missing
  - Disk space <100MB
```

### Step 2: Create System Backup
```bash
# Create comprehensive backup before changes
BACKUP_DIR="workspace/backups/system-sync-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"

# Backup critical files
cp SYSTEM-STRUCTURE.md "$BACKUP_DIR/"
cp operations/INDEX.md "$BACKUP_DIR/"
cp operations/MANIFEST.md "$BACKUP_DIR/"
cp -r workspace/features/INDEX.md "$BACKUP_DIR/"
cp workspace/memory/project-memory.md "$BACKUP_DIR/"
```

### Step 3: Phase 1 - Structure Updates (Sequential)
```yaml
phase_1_execution:
  step_1:
    task: framework/tasks/system/update-system-structure.md
    timeout: 15_seconds
    on_failure: abort_with_rollback
    validation:
      - SYSTEM-STRUCTURE.md updated
      - File counts accurate
      - Version incremented
      
  step_2:
    task: framework/tasks/system/update-indices-with-content.md
    description: "Content-aware INDEX update with dependency extraction"
    enhancements: "NOW extracts and validates dependency blocks"
    timeout: 60_seconds  # Longer due to dependency processing
    on_failure: abort_with_rollback
    validation:
      - All INDEX.md files have actual metadata
      - Descriptions extracted from file content
      - Dependency blocks extracted/generated
      - IDs match filenames
      - No assumptions - all data from actual files
      
  step_2.5_reorganization:
    task: framework/tasks/organization/update-reorganization-indicators.md
    description: "Update folder reorganization health indicators in INDEX files"
    timeout: 15_seconds
    on_failure: log_and_continue
    validation:
      - All INDEX.md files with triggers updated
      - Complexity scores calculated
      - Status indicators reflect actual metrics
      - Timestamps updated
      
  step_3_critical:
    task: verify-against-filesystem
    description: "TRUST BUT VERIFY - Audit INDEX claims against actual folder contents"
    actions:
      - Count actual files in operations/agents/*/*.md
      - Count actual files in operations/workflows/*.md
      - Count actual files in framework/workflows/*.md
      - Count actual files in framework/tasks/*/*.md
      - List actual directories in workspace/features/active/
      - List actual directories in workspace/features/completed/
    validation:
      - INDEX counts match filesystem counts EXACTLY
      - All listed items exist on disk
      - No unlisted items present
    on_failure: correct_and_retry
```

### Step 4: Phase 2 - Bidirectional Dependencies (NEW - CRITICAL)
```yaml
phase_2_bidirectional_execution:
  step_1:
    task: framework/tasks/validation/validate-bidirectional-dependencies.md
    description: "Ensure every dependency is bidirectional"
    timeout: 30_seconds
    mode: full  # Full scan during system-sync
    on_failure: continue_with_critical_warning
    validation:
      - All files have dependency blocks
      - Bidirectional integrity verified
      - Health score calculated
      
  step_2:
    action: auto_fix_missing_backlinks
    description: "Add missing backlinks automatically"
    confirmation: false  # Auto-fix during sync
    validation:
      - Missing backlinks added
      - Broken references commented
      - Timestamps updated
      
  step_3:
    action: generate_dependency_registry
    output: workspace/data-output/validation-reports/dependency-registry.yaml
    validation:
      - Registry generated
      - Health scores included
      - Violations documented
```

### Step 5: Phase 3 - Validation (Sequential)
```yaml
phase_2_execution:
  step_1:
    task: framework/tasks/validation/validate-dependencies.md
    timeout: 25_seconds
    on_failure: continue_with_warning
    validation:
      - Dependency report generated
      - Critical dependencies valid
      - Issues documented
      
  step_2:
    quality_gate_check:
      criteria:
        - No critical dependency issues
        - File counts consistent
        - All paths valid
      decision: PASS | CONCERNS | FAIL
      on_fail: abort_with_report
```

### Step 6: Phase 4 - Memory Systems (Parallel)
```yaml
phase_3_execution:
  parallel_tasks:
    # REMOVED: update-active-context.md task (deprecated)
    # Now only using update-project-memory.md
      
    - task: framework/tasks/memory/update-project-memory.md
      timeout: 5_seconds
      validation: memory_updated
      
    - task: update_operations_manifest
      action: |
        Update operations/MANIFEST.md with:
        - Current resource counts
        - Loading sequences
        - Dependencies list
        - Component availability
      timeout: 5_seconds
      
  wait_for_all: true
  on_any_failure: log_and_continue
```

### Step 7: Generate Comprehensive Sync Report
```markdown
# System Sync Report
**Execution Time**: {timestamp}
**Sync ID**: {uuid}
**Duration**: {total_seconds}s
**Status**: {SUCCESS | PARTIAL | FAILED}

## Phase Results
### Phase 1: Structure Updates
- update-system-structure: {status} ({duration}s)
- update-indices-with-content: {status} ({duration}s)

### Phase 2: Bidirectional Dependencies (NEW)
- validate-bidirectional: {status} ({duration}s)
- auto-fix-backlinks: {fixes_applied} fixes
- dependency-registry: {status}
- Dependency Health: {health_score}%

### Phase 3: Validation
- validate-dependencies: {status} ({duration}s)
- quality-gate: {decision}

### Phase 4: Memory Systems
# REMOVED: update-active-context (deprecated)
- update-project-memory: {status} ({duration}s)
- update-manifest: {status} ({duration}s)

## System Statistics
### Before Sync
- Total Files: {old_file_count}
- Total Directories: {old_dir_count}
- Active Features: {old_feature_count}
- Last Sync: {previous_sync_time}

### After Sync
- Total Files: {new_file_count} ({delta})
- Total Directories: {new_dir_count} ({delta})
- Active Features: {new_feature_count} ({delta})
- This Sync: {current_time}

## Issues Found
### Critical
{list critical issues}

### Warnings
{list warnings}

### Info
{list informational items}

## Quality Gate Decision
**Status**: {PASS | CONCERNS | FAIL | WAIVED}
**Rationale**: {explanation}

## Next Actions
{recommended actions based on sync results}

## Files Updated
{list of all files modified during sync}
```

### Step 7: Update Sync Metadata
```yaml
sync_metadata:
  location: workspace/memory/system-sync-state.yaml
  
  content:
    last_sync:
      timestamp: {current_utc}
      duration: {execution_time}
      status: {sync_status}
      phases_completed: {list}
      issues_found: {count}
      files_updated: {count}
      
    sync_history:
      - {timestamp}: {status}  # Keep last 10
      
    next_sync:
      recommended: {timestamp + 24h}
      required_by: {timestamp + 48h}
```

### Step 8: Post-Sync Cleanup
```yaml
cleanup_tasks:
  - Remove temporary files
  - Clear cache if requested
  - Update orchestrator state
  - Send notifications if configured
  - Log completion metrics
```

## Error Handling

### Rollback Procedures
```bash
# Automatic rollback on critical failure
rollback_system() {
  echo "CRITICAL: Rolling back system changes..."
  cp "$BACKUP_DIR"/* .
  echo "Rollback complete. System restored to pre-sync state."
}
```

### Failure Recovery Matrix
| Phase | Task | On Failure | Recovery |
|-------|------|------------|----------|
| 1 | update-system-structure | Abort & Rollback | Restore from backup |
| 1 | update-indices-with-content | Abort & Rollback | Restore from backup |
| 2 | validate-dependencies | Log & Continue | Document in report |
| 2 | quality-gate | Abort if FAIL | User decision required |
| 3 | update-context | Log & Continue | Manual update later |
| 3 | update-memory | Log & Continue | Manual update later |
| 3 | update-manifest | Log & Continue | Manual update later |

## Performance Targets
- **Phase 1**: <35 seconds
- **Phase 2**: <25 seconds
- **Phase 3**: <10 seconds (parallel)
- **Reporting**: <5 seconds
- **Total Target**: <60 seconds
- **Maximum Allowed**: 120 seconds

## Usage Modes

### Standard Sync
```bash
*sync
# or
*task system-sync
```

### Dry Run Mode
```bash
*sync-check
# or
*task system-sync --dry-run
```

### Selective Sync
```bash
*sync-structure    # Phase 1 only
*sync-indices      # Indices only
*sync-validate     # Phase 2 only
*sync-memory       # Phase 3 only
```

### Force Sync
```bash
*sync --force      # Ignore timestamps
*sync --no-backup  # Skip backup (dangerous)
*sync --verbose    # Detailed logging
```

## Integration with Orchestrator

### Commands to Add
```yaml
orchestrator_commands:
  - sync: Execute full system sync
  - sync-check: Dry run preview
  - sync-structure: Update structure only
  - sync-indices: Update indices only
  - sync-validate: Validation only
  - sync-report: View last report
  - sync-status: Check sync health
```

### Auto-Trigger Conditions
```yaml
auto_triggers:
  on_feature_complete:
    condition: Feature marked 100%
    action: Prompt for sync
    
  on_milestone:
    condition: Milestone approaching
    action: Force sync
    
  on_startup:
    condition: Last sync >24h ago
    action: Suggest sync
    
  on_warning:
    condition: Last sync >48h ago
    action: Warning message
```

## Success Criteria
- [ ] All phases complete successfully
- [ ] No critical errors encountered
- [ ] File counts accurate across system
- [ ] Dependencies 100% valid
- [ ] Memory systems synchronized
- [ ] Report generated and saved
- [ ] Metadata updated
- [ ] Performance within targets

## Report Storage
- **Location**: workspace/data-output/system-reports/
- **Naming**: system-sync-{timestamp}.md
- **Retention**: Keep last 30 reports
- **Archive**: Monthly archives in workspace/archives/

## Monitoring and Alerts
```yaml
health_monitoring:
  green: Last sync <24h, no issues
  yellow: Last sync 24-48h, minor issues
  red: Last sync >48h, critical issues
  
alert_conditions:
  - Sync failure
  - Critical dependencies broken
  - Performance degradation >50%
  - Rollback executed
```

## Dependencies
- framework/tasks/system/update-system-structure.md
- framework/tasks/system/update-indices-with-content.md
- framework/tasks/validation/validate-dependencies.md
# REMOVED: update-active-context.md (deprecated)
- framework/tasks/memory/update-project-memory.md
- operations/MANIFEST.md

## Future Enhancements
- Incremental sync for performance
- Distributed sync for large systems
- Real-time sync monitoring dashboard
- Automatic scheduling via cron
- Sync state visualization
- AI-driven anomaly detection

---
**CRITICAL REMINDER**: This super task maintains system integrity. Execute regularly and never skip after structural changes. When in doubt, run a sync!