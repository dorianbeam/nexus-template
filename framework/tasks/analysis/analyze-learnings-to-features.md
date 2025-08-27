# Analyze Learnings to Features Task

## Task Definition

```yaml
task:
  id: analyze-learnings-to-features
  name: Learning Analysis and Feature Generation
  description: >-
    Analyzes collected learnings from template executions and transforms
    them into actionable feature proposals with prioritization and planning
  type: analysis
  category: intelligence
  priority: high
  
context:
  purpose: 'Transform learnings into continuous improvement'
  when_to_use:
    - 'Batch of learnings collected from template executions'
    - 'Pattern detection needed across multiple learnings'
    - 'Feature generation from identified patterns'
    - 'Prioritization of improvement opportunities'
  assumptions:
    - 'Learnings available in standardized format'
    - 'Feature templates exist for generation'
    - 'Plan-feature workflow available for automation'

dependencies:
  templates:
    - framework/templates/features/feature-proposal.yaml
    - framework/templates/analysis/pattern-report.yaml
  
  workflows:
    - framework/workflows/plan-feature.md
  
  engineering_rules:
    - framework/engineeringrules/core-foundation/quality-assurance.md
    - framework/engineeringrules/development/pattern-recognition.md

# EXECUTION SEQUENCE
sequence:
  - step: collect_learnings
    action: 'Gather learnings from input sources'
    inputs:
      - workspace/template-learnings/*.md
      - workspace/memory/core-learnings.md
      - workspace/inputs/learnings/staging/*
    outputs:
      - normalized_learnings.yaml
    validation:
      - 'Check learning format validity'
      - 'Ensure minimum data quality'
      - 'Remove duplicates'
    
  - step: parse_and_normalize
    action: 'Parse learnings into structured format'
    process:
      - 'Extract key components (pattern, context, impact)'
      - 'Normalize terminology and categories'
      - 'Tag with metadata (source, date, frequency)'
    outputs:
      - structured_learnings.json
    
  - step: detect_patterns
    action: 'Identify recurring patterns and themes'
    algorithms:
      frequency_analysis:
        - 'Count pattern occurrences'
        - 'Identify high-frequency issues'
        - 'Calculate trend direction'
      
      clustering:
        - 'Group related learnings'
        - 'Identify common themes'
        - 'Find root causes'
      
      severity_scoring:
        - 'Assess impact level (1-10)'
        - 'Calculate affected users'
        - 'Determine urgency'
    outputs:
      - patterns_detected.yaml
      - pattern_report.md
    
  - step: prioritize_patterns
    action: 'Score and rank patterns for action'
    scoring_factors:
      - frequency_weight: 0.3
      - severity_weight: 0.4
      - ease_of_fix_weight: 0.2
      - strategic_value_weight: 0.1
    thresholds:
      critical: '>= 8.0'
      high: '>= 6.0'
      medium: '>= 4.0'
      low: '< 4.0'
    outputs:
      - prioritized_patterns.yaml
    
  - step: generate_features
    action: 'Create feature proposals from patterns'
    generation_rules:
      critical_patterns:
        - 'Generate immediate fix feature'
        - 'Include emergency timeline'
        - 'Flag for urgent review'
      
      high_patterns:
        - 'Generate standard feature proposal'
        - 'Include evidence summary'
        - 'Add to next sprint planning'
      
      medium_patterns:
        - 'Generate enhancement proposal'
        - 'Queue for quarterly planning'
      
      low_patterns:
        - 'Add to backlog'
        - 'Consider for future roadmap'
    outputs:
      - feature_proposals/*.yaml
    
  - step: prepare_planning_context
    action: 'Package features for plan-feature workflow'
    preparation:
      - 'Create feature-definition.yaml'
      - 'Generate initial technical approach'
      - 'Estimate resources needed'
      - 'Include evidence and rationale'
    outputs:
      - planning_packages/*.yaml
    
  - step: trigger_planning
    action: 'Launch plan-feature workflow for high-priority items'
    automation:
      - 'Auto-trigger for critical features'
      - 'Queue high-priority for review'
      - 'Batch medium/low for periodic planning'
    tracking:
      - 'Record in project memory'
      - 'Update feature INDEX'
    
  - step: generate_reports
    action: 'Create analysis reports and metrics'
    reports:
      executive_summary:
        - 'Key patterns identified'
        - 'Features proposed'
        - 'Expected impact'
      
      detailed_analysis:
        - 'Pattern breakdown'
        - 'Evidence compilation'
        - 'Trend analysis'
      
      metrics_dashboard:
        - 'Learning velocity'
        - 'Pattern emergence rate'
        - 'Feature generation rate'
        - 'ROI projections'
    outputs:
      - reports/analysis-{date}.md
      - reports/metrics-{date}.yaml

# QUALITY VALIDATION
quality_gates:
  - gate: input_quality
    criteria:
      - 'Minimum 5 learnings for pattern detection'
      - 'Learning format validated'
      - 'No critical data missing'
    
  - gate: pattern_confidence
    criteria:
      - 'Pattern occurs in >= 3 instances'
      - 'Statistical significance > 70%'
      - 'Clear root cause identified'
    
  - gate: feature_quality
    criteria:
      - 'Feature addresses root cause'
      - 'Implementation feasible'
      - 'ROI positive'
      - 'No conflicts with existing features'

# ERROR HANDLING
error_handling:
  insufficient_learnings:
    action: 'Wait for more data'
    message: 'Need at least 5 learnings for analysis'
  
  low_quality_data:
    action: 'Request manual review'
    message: 'Learning quality below threshold'
  
  pattern_conflict:
    action: 'Flag for human decision'
    message: 'Conflicting patterns detected'

# SUCCESS METRICS
success_metrics:
  - metric: pattern_detection_rate
    target: '>= 80%'
    measurement: 'Patterns found / Learnings analyzed'
  
  - metric: feature_generation_rate
    target: '>= 60%'
    measurement: 'Features created / Patterns detected'
  
  - metric: automation_rate
    target: '>= 70%'
    measurement: 'Auto-triggered workflows / Total features'

# EXAMPLE EXECUTION
example:
  input_learnings:
    - learning_1:
        pattern: "Users struggle with onboarding"
        frequency: 8
        impact: "High - 40% drop-off rate"
    
    - learning_2:
        pattern: "Workflow too complex"
        frequency: 6
        impact: "Medium - increased support tickets"
  
  detected_pattern:
    name: "Onboarding Friction"
    occurrences: 8
    severity: 8.5
    priority: "Critical"
  
  generated_feature:
    name: "simplified-onboarding-flow"
    type: "enhancement"
    priority: "critical"
    rationale: "8 instances of onboarding issues with 40% drop-off"
    proposed_solution: "Streamlined 3-step onboarding wizard"

completion_message: |
  📊 Learning Analysis Complete!
  
  Analyzed: {learning_count} learnings
  Patterns Detected: {pattern_count}
  Features Generated: {feature_count}
  
  Priority Breakdown:
  - Critical: {critical_count}
  - High: {high_count}
  - Medium: {medium_count}
  - Low: {low_count}
  
  Automation Actions:
  - Auto-triggered: {auto_triggered_count} workflows
  - Queued for review: {queued_count}
  - Added to backlog: {backlog_count}
  
  Reports Generated:
  - Executive Summary: reports/analysis-{date}.md
  - Detailed Analysis: reports/detailed-{date}.md
  - Metrics Dashboard: reports/metrics-{date}.yaml
  
  Next Steps:
  1. Review critical features in plan queue
  2. Check pattern report for insights
  3. Monitor triggered workflows
  4. Schedule review of medium-priority items
```