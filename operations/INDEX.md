# Operations Index

<!-- dependencies
upstream:
  # AUTO-DETECTED Dependencies (from index structure and content):
  - agents/INDEX.md  # Pattern: 'agents: agents/INDEX.md'
  - workflows/INDEX.md  # Pattern: 'workflows: workflows/INDEX.md'
  - ../framework/tasks/INDEX.md  # Pattern: 'tasks: ../framework/tasks/INDEX.md'
  - checklists/INDEX.md  # Pattern: 'checklists: checklists/INDEX.md'
  
downstream:
  # AUTO-DETECTED Dependencies (entities that use operations INDEX):
  - agents/core/orchestrator.md  # Uses: operations/INDEX.md as resource-registry
  - ../framework/tasks/system/system-sync.md  # Uses: for operations resource counting
  - ../framework/tasks/system/update-all-indices.md  # Uses: for operations index updates
  
validated: 2025-08-27T16:30:00Z
health: 90%  # 90% - critical registry with verified upstream/downstream
generator: framework/templates/index.yaml
-->

<!-- REORGANIZATION-TRIGGER: AUTO-CHECK ON LOAD
     Thresholds: 20 items/folder, 5 depth, 100 total
     Execute: framework/tasks/organization/structured-folder-cleanup.md
     Check on every INDEX.md load -->

<!-- REORGANIZATION-CHECK
  Status: 🟢 HEALTHY
  Items: 4/20 subdirs (agents, workflows, tasks, checklists)
  Depth: 2/5 levels (operations/category/)
  Total: ~50 files across all subdirs
  Score: 0.8 (Healthy range)
  Action: Structure is well-organized - no action needed
-->

```yaml
# Resources
agents: agents/INDEX.md
workflows: workflows/INDEX.md
tasks: ../framework/tasks/INDEX.md
checklists: checklists/INDEX.md

# Counts (Content-Verified 2025-08-27T12:30:00Z)
total_agents: 12
total_workflows: 9
total_tasks: 26
total_rules: 53
total_active_features: 10
total_completed_features: 17

# Growth Triggers
agent_extraction: ">3x/week"
workflow_extraction: ">2x/week"
task_extraction: ">5x/week"
pattern_extraction: "3+ features"

# Status
last_updated: "2025-08-27T12:30:00Z"
registry_sync: "UPDATED"
content_verified: true
filesystem_verified: true
content_extraction_method: "read_with_size_limits"
```











