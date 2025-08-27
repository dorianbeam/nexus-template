# Design New Feature Workflow (PLANNING ONLY)

<!-- dependencies
upstream:
  # AUTO-DETECTED Workflows Orchestrated (from content analysis):
  - plan-feature.md  # Pattern: 'orchestrates: framework/workflows/plan-feature.md'
  
  # AUTO-DETECTED Engineering Rules Applied:
  - ../engineeringrules/INDEX.md  # Pattern: 'source: framework/engineeringrules/INDEX.md'
  - ../engineeringrules/core-foundation/quality-assurance.md  # Applied: planning validation gates
  - ../engineeringrules/core-foundation/system-design-principles.md  # Applied: feature planning principles
  
  # AUTO-DETECTED Templates Used:
  - ../templates/workflow.yaml  # Template: workflow definition structure
  - ../templates/features/prd.yaml  # Template: planning artifacts
  
downstream:
  # AUTO-DETECTED Dependencies (entities that use design-new-feature):
  - ../../operations/agents/core/orchestrator.md  # Uses: framework/workflows/design-new-feature workflow for build routing
  # NOTE: Orchestrator routes "build feature" commands to this workflow
  
  # AUTO-DETECTED Follow-up Workflows:
  # This workflow explicitly EXCLUDES implementation - separate workflows handle that
  - implement-feature.md  # Follow-up: implementation phase (user choice)
  
validated: 2025-08-27T16:30:00Z
health: 95%  # 95% - planning-only workflow with clear dependencies and boundaries
generator: framework/templates/workflow.yaml
-->

## 🔴🔴🔴 CRITICAL EXECUTION NOTICE 🔴🔴🔴

**THIS WORKFLOW IS PLANNING MODE ONLY - IT NEVER BUILDS OR IMPLEMENTS**

**MANDATORY BEHAVIOR:**
- ✅ Execute planning phase ONLY
- ✅ Generate planning artifacts  
- ✅ STOP after planning validation
- ❌ NEVER execute implementation phase
- ❌ NEVER build workspace
- ❌ NEVER create implementation files

**REINFORCED SPLIT BEHAVIOR:**
This workflow has been split and now ONLY handles planning. After planning artifacts are generated and validated, the workflow STOPS and presents the ExitPlanMode tool. The user must then explicitly choose to proceed with implementation using a separate command.

---

## Workflow Definition

```yaml
workflow:
  id: design-new-feature
  name: Design New Feature (PLANNING ONLY)
  description: >-
    PLANNING-ONLY workflow that handles feature definition, elicitation, and design.
    STOPS after planning artifacts are generated and validated. NEVER proceeds to implementation.
    User must explicitly choose to proceed with workspace creation using implement-feature workflow.
  type: planning-only
  phase: planning
  stops_after: planning_validation
  never_executes: implementation
  orchestrates:
    - framework/workflows/plan-feature.md
  explicitly_excludes:
    - framework/workflows/implement-feature.md
  execution_mode: planning_only
  complexity: medium
  target_system: feature-planning

context:
  situation: 'User needs feature planning and design - PLANNING PHASE ONLY'
  assumptions:
    - 'User wants feature planning and design artifacts'
    - 'Implementation will be handled separately by user choice'
    - 'Workflow STOPS after planning validation'
    - 'Quality gates enforced for planning phase only'
  success_criteria:
    - 'Feature fully planned with artifacts'
    - 'Planning validation PASSED'
    - 'ExitPlanMode tool presented to user'
    - 'User prompted to choose next action'
    - 'NO implementation executed'
    - 'NO workspace files created'

# DYNAMIC ENGINEERING RULES LOADING
engineering_rules_loading:
  source: framework/engineeringrules/INDEX.md
  strategy: demand_based_loading
  description: 'Load engineering rules shards dynamically based on workflow phase needs'
  
  phase_based_loading:
    planning_phase:
      required_shards:
        - core-foundation/documentation-standards.md  # 0.9KB - PRD and documentation creation
        - core-foundation/system-design-principles.md  # 3.6KB - Architecture planning guidance
        - product-management/prd-writing.md  # 6.6KB - PRD structure and standards
      optional_shards:
        - product-management/stakeholder-management.md  # 2.3KB - If stakeholder input needed
        - core-foundation/memory-system.md  # 6.6KB - If memory integration complex
      total_load: ~11-20KB depending on complexity
      
    implementation_phase:
      required_shards:
        - core-foundation/placement-standards.md  # 1.5KB - File organization decisions
        - core-foundation/file-management.md  # 5.3KB - Workspace creation standards
        - system-operations/template-management.md  # 3.5KB - Template usage patterns
      optional_shards:
        - core-foundation/quality-assurance.md  # 1.0KB - Quality gate setup
        - development/coding-standards.md  # 1.8KB - If code generation involved
      total_load: ~10-13KB depending on features
      
    validation_phase:
      required_shards:
        - core-foundation/quality-assurance.md  # 1.0KB - Quality validation standards
        - core-foundation/compliance-enforcement.md  # 1.4KB - Validation frameworks
      optional_shards:
        - development/quality-metrics.md  # 0.8KB - If metrics needed
      total_load: ~2-3KB minimal load
  
  loading_optimization:
    bundle_strategy: 'Load related shards together for efficiency'
    cache_duration: 'Session-based caching for repeated access'
    progressive_loading: 'Start with required shards, add optional on demand'
    total_memory_target: '<25KB total across all phases'

# DELEGATION STRUCTURE (PLANNING ONLY)
delegation:
  plan_phase:
    workflow: framework/workflows/plan-feature.md
    purpose: 'Handle all planning, elicitation, and design activities - THE ONLY PHASE EXECUTED'
    engineering_rules_context:
      - core-foundation/documentation-standards.md
      - core-foundation/system-design-principles.md
      - product-management/prd-writing.md
    outputs:
      - feature-definition.yaml
      - elicitation-insights.yaml
      - technical-design.yaml
      - resource-plan.yaml
      - planning-complete.yaml
    
  implement_phase:
    status: DISABLED_IN_THIS_WORKFLOW
    workflow: framework/workflows/implement-feature.md
    purpose: 'NOT EXECUTED - This workflow STOPS after planning'
    note: 'User must run implement-feature workflow separately if desired'
    explicitly_excluded: true

# WORKFLOW SEQUENCE (PLANNING ONLY)
sequence:
  - step: initialization
    action: 'Initialize planning context'
    notes: |
      Set up planning context ONLY:
      - Capture user's feature request for planning
      - Initialize planning tracking
      - NO implementation preparation

  - step: planning_phase
    action: 'Execute plan-feature workflow'
    delegates_to: framework/workflows/plan-feature.md
    notes: |
      Delegate to planning workflow:
      - Interactive feature definition
      - Advanced elicitation session
      - Technical architecture planning
      - Resource estimation
      - Artifact generation
      
      Monitor execution and capture outputs

  - step: planning_validation
    action: 'Validate planning artifacts'
    requires:
      - Planning phase completion
    notes: |
      Validate planning outputs:
      - Check all 5 artifacts generated
      - Verify artifact schemas
      - Ensure consistency
      - Confirm planning completion

  - step: exit_plan_mode
    action: 'Present ExitPlanMode tool to user'
    requires:
      - Planning validation PASSED
    notes: |
      MANDATORY WORKFLOW TERMINATION:
      - Present planning results to user
      - Use ExitPlanMode tool
      - Allow user to choose next action
      - WORKFLOW ENDS HERE

  - step: implementation_phase
    status: DISABLED
    action: 'NEVER EXECUTED IN THIS WORKFLOW'
    notes: |
      THIS STEP IS PERMANENTLY DISABLED:
      - This workflow STOPS after planning
      - Implementation requires separate command
      - User must explicitly choose to proceed

  - step: final_validation
    status: DISABLED
    action: 'NEVER EXECUTED IN THIS WORKFLOW'
    notes: |
      THIS STEP IS PERMANENTLY DISABLED:
      - No final validation needed (planning only)
      - ExitPlanMode handles completion

# QUALITY GATES (PLANNING ONLY)
quality_gates:
  - gate: planning_complete
    trigger: 'after planning_phase'
    criteria:
      - 'All planning artifacts generated'
      - 'Elicitation insights captured'
      - 'Technical design validated'
      - 'Resource plan realistic'
    validation_method: 'Delegated to plan-feature workflow'
    engineering_rules_compliance:
      required_validations:
        - core-foundation/documentation-standards.md  # PRD structure compliance
        - core-foundation/system-design-principles.md  # Architecture methodology followed
        - product-management/prd-writing.md  # Complete PRD sections validated
      validation_framework: 'PASS/CONCERNS/FAIL/WAIVED'
      evidence_required: 'Planning artifacts with standards compliance'
    
  - gate: planning_validation_complete
    trigger: 'after planning_validation'
    criteria:
      - 'Planning artifacts validated successfully'
      - 'No blocking issues identified'
      - 'Engineering rules compliance verified'
      - 'Ready to present ExitPlanMode'
    validation_method: 'Final planning validation'
    engineering_rules_compliance:
      planning_completion_check:
        - 'Documentation standards met in planning artifacts'
        - 'System design principles followed in technical design'
        - 'PRD writing standards compliance confirmed'
      validation_framework: 'PASS/CONCERNS/FAIL/WAIVED'
    
  - gate: workflow_termination
    trigger: 'before exit_plan_mode'
    criteria:
      - 'Planning phase completed successfully'
      - 'All planning quality gates PASSED'
      - 'ExitPlanMode ready to present'
      - 'NO implementation executed'
    validation_method: 'MANDATORY WORKFLOW TERMINATION CHECK'
    action: 'Present ExitPlanMode tool and END workflow'
    
  - gate: implementation_disabled
    status: DISABLED
    note: 'Implementation gates not used in this workflow'
    
  - gate: workspace_complete
    status: DISABLED
    note: 'Workspace gates not used in this workflow - use implement-feature workflow'
    
  - gate: feature_ready
    status: DISABLED
    note: 'Feature ready gates not used in this workflow - planning only'

# BACKWARD COMPATIBILITY
backward_compatibility:
  preserved_behavior:
    - 'Same entry point and command structure'
    - 'All original functionality maintained'
    - 'Quality gates preserved'
    - 'Same output structure'
    - 'Identical user experience'
  
  migration_path:
    - 'Existing calls work without changes'
    - 'Can use modular workflows independently'
    - 'Gradual adoption supported'
    - 'No breaking changes'

# ERROR HANDLING
error_handling:
  workflow_failure:
    plan_phase_failure:
      action: 'Offer to retry or proceed manually'
      fallback: 'Provide planning template'
    
    implement_phase_failure:
      action: 'Preserve planning artifacts and retry'
      fallback: 'Manual workspace creation'
  
  delegation_failure:
    action: 'Fall back to inline execution'
    warning: 'Performance may be impacted'

# EXECUTION OPTIONS
execution_options:
  full_flow:
    description: 'Execute both planning and implementation'
    default: true
    command: '*workflow design-new-feature'
  
  planning_only:
    description: 'Execute only planning phase'
    command: '*workflow plan-feature'
  
  implementation_only:
    description: 'Execute only implementation phase'
    command: '*workflow implement-feature'
    requirement: 'Planning artifacts must exist'

# MONITORING AND REPORTING
monitoring:
  phase_tracking:
    - Track execution time per phase
    - Monitor quality gate results
    - Capture delegation metrics
    - Record artifact generation
  
  reporting:
    - Phase completion status
    - Quality gate summary
    - Artifact inventory
    - Workspace validation

# SUCCESS COMPLETION (PLANNING ONLY)
completion_message: |
  🎯 Feature Planning Complete!
  
  Feature: {feature-name}
  Duration: {total-duration}
  
  Planning Phase:
  ✅ Requirements defined
  ✅ System integration discovered
  ✅ Technical design complete
  ✅ Resources estimated
  ✅ Planning artifacts: 5 files
  
  🔴 Implementation Phase: NOT EXECUTED
  ❌ This workflow STOPS here - planning complete
  ❌ No workspace created (by design)
  ❌ No implementation files generated
  
  Planning Artifacts Generated:
  - feature-definition.yaml
  - elicitation-insights.yaml  
  - technical-design.yaml
  - resource-plan.yaml
  - planning-complete.yaml
  
  🎯 WHAT HAPPENS NEXT:
  1. Review the planning artifacts above
  2. Choose your next action:
     - Proceed with workspace creation using implement-feature workflow
     - Modify the planning artifacts
     - Save for later implementation
  
  💡 PLANNING SESSION COMPLETE - CLOSE CHAT RECOMMENDED:
  Type "close" to end this planning session and preserve your work.
  
  This workflow has completed successfully - PLANNING ONLY!

# PERFORMANCE OPTIMIZATION
performance:
  delegation_benefits:
    - Modular execution reduces memory overhead
    - Parallel artifact processing possible
    - Cached workflow definitions
    - Reusable workflow components
  
  optimization_targets:
    - Total execution time < 5 minutes
    - Memory usage < 100MB
    - Quality gate validation < 30s
    - Artifact generation < 1 minute

# PROJECT MEMORY INTEGRATION
memory_integration:
  milestone_type: workflow_execution
  context_capture:
    - Feature creation request
    - Workflow execution phases
    - Quality gate results
    - Performance metrics
    - User satisfaction indicators
  
  pattern_extraction_hints:
    - Workflow preference patterns
    - Quality gate failure patterns
    - Performance optimization opportunities
    - User interaction patterns

# EXECUTION CONSTRAINTS (PLANNING ONLY)
execution_constraints:
  subagent_usage: DO_NOT_TRIGGER_SUBAGENTS
  delegation_mode: direct_orchestrator_execution_only
  agent_activation: forbidden
  task_tool_usage: forbidden
  implementation_execution: ABSOLUTELY_FORBIDDEN
  workspace_creation: NEVER_EXECUTE
  building_phase: PERMANENTLY_DISABLED
  exit_plan_mode: MANDATORY_AT_END
  reason: "Workflow executes PLANNING ONLY - NEVER builds or implements. Must present ExitPlanMode tool after planning validation."

# ENGINEERING RULES EXECUTION FRAMEWORK
rules_execution:
  loading_protocol:
    initialization:
      - step: 'Load framework/engineeringrules/INDEX.md for navigation'
      - step: 'Identify required shards based on workflow phase'
      - step: 'Load shards in bundles for efficiency (<25KB total)'
      - step: 'Cache loaded rules for session duration'
    
    phase_transitions:
      - step: 'Unload previous phase rules if memory pressure exists'
      - step: 'Load new phase requirements'
      - step: 'Validate transition compliance'
    
    validation_execution:
      - step: 'Apply loaded rules to current artifacts'
      - step: 'Generate compliance evidence'
      - step: 'Document PASS/CONCERNS/FAIL/WAIVED decisions'
      - step: 'Record rule violations for remediation'
  
  intelligent_loading:
    task_based_optimization:
      planning_focus:
        bundle: 'planning_essentials'  # ~12KB
        shards: ['documentation-standards.md', 'system-design-principles.md', 'prd-writing.md']
      implementation_focus:
        bundle: 'implementation_core'  # ~11KB  
        shards: ['placement-standards.md', 'file-management.md', 'template-management.md']
      validation_focus:
        bundle: 'quality_validation'  # ~3KB
        shards: ['quality-assurance.md', 'compliance-enforcement.md']
    
    progressive_enhancement:
      - 'Start with required shards only'
      - 'Add optional shards when complexity increases'
      - 'Load specialized rules when domain-specific needs arise'
      - 'Maintain <25KB total memory footprint'
  
  compliance_framework:
    validation_gates:
      pre_phase: 'Verify rules loaded for upcoming phase'
      during_phase: 'Apply rules to artifacts as created'  
      post_phase: 'Validate compliance before proceeding'
      final_validation: 'Comprehensive compliance check'
    
    evidence_collection:
      format: 'PASS/CONCERNS/FAIL/WAIVED with rationale'
      storage: 'Quality gate documentation in feature workspace'
      tracking: 'Compliance metrics in project memory'
      remediation: 'Clear guidance for rule violations'
    
    failure_handling:
      concerns: 'Document issues, proceed with mitigation'
      failures: 'Block progression until resolved'
      waivers: 'Require explicit justification and approval'
```
