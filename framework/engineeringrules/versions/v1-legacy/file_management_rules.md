# File Management Rules - Unified System
**Last Updated**: 2025-01-25T19:15:00Z  
**Purpose**: Comprehensive file placement, organization, and management standards for the Nexus system  
**Status**: ACTIVE - Consolidated from automatic-placement, file-generation, and intelligent-handling protocols

---

## 🎯 **CORE PRINCIPLE: SIMPLE DECISION TREE**

### **The One Question That Matters**
```yaml
primary_decision: "What IS this file?"

answer_tree:
  DOCUMENTING_SYSTEM:
    location: "core/system-documentation/"
    subcategories: 
      - implementation-guides/  # How to implement features
      - specifications/         # Technical specifications
      - components/            # Component documentation
      - diagrams/              # Architecture diagrams
    
  OPERATING_SYSTEM:
    location: "operations/"
    subcategories:
      - agents/                # Agent definitions
      - workflows/             # Workflow definitions
      - tasks/                 # Task definitions
      - engineeringrules/      # Engineering standards
      - templates/             # System templates
      - checklists/            # Validation checklists
    
  ACTIVE_WORK:
    location: "workspace/"
    subcategories:
      - features/active/       # Current development
      - features/completed/    # Finished features
      - memory/                # System memory
      - generation/            # Generated systems
      - repositories/          # Repository work
    
  PROJECT_FOUNDATION:
    location: "core/"
    subcategories:
      - project-foundation/    # Core project docs
      - architecture/          # System architecture
```

---

## 📋 **FILE PLACEMENT STANDARDS**

### **Mandatory Header Validation**
Every file MUST include this header to ensure proper placement:

```yaml
file_header_template: |
  # {File Name}
  
  **Last Updated**: {timestamp}
  **Purpose**: {clear purpose statement}
  **Category**: {file category per decision tree}
  **Location Validation**: This {type} belongs in {path} because {reason}
```

### **Root Level Protection**
```yaml
root_protection:
  STRICTLY_PROHIBITED:
    - New dot directories (.*)
    - Temporary files
    - Implementation files
    - Any file not explicitly approved
    
  APPROVED_ROOT_FILES_ONLY:
    - AI-NAVIGATION-INDEX.md
    - .gitignore
    - README.md (if needed)
    - CLAUDE.md
```

### **Automatic Placement Validation**
```yaml
before_creating_any_file:
  step_1: "Ask: What IS this file?"
  step_2: "Determine location per decision tree"
  step_3: "Include location validation in header"
  step_4: "Create file in validated location"
  
never_do:
  - Create files at root without explicit approval
  - Create new categories without systematic analysis
  - Skip location validation header
  - Ignore existing patterns
```

---

## 🧹 **FILE ORGANIZATION PATTERNS**

### **Status-Based Organization**
```yaml
status_folders:
  planned/:
    purpose: "Future work being planned or designed"
    ai_behavior: "Help with planning and preparation"
    retention: "Move to active/ when implementation begins"
    
  active/:
    purpose: "Current work requiring attention"
    ai_behavior: "Prioritize these files first"
    retention: "Move to completed/ when done"
    
  completed/:
    purpose: "Finished work ready for use"
    ai_behavior: "Reference for context"
    retention: "Move to archived/ after 90 days"
    
  archived/:
    purpose: "Historical reference"
    ai_behavior: "Reference only if needed"
    retention: "Permanent with periodic cleanup"
```

### **Temporal Organization**
```yaml
temporal_patterns:
  planned_work: "planned/{project-name}/"
  active_work: "active/{project-name}/"
  completed_work: "completed/YYYY-MM/{project-name}/"
  archived_work: "archived/YYYY/{category}/{project-name}/"
```

### **Automatic Folder Layering**
```yaml
large_directory_management:
  trigger_threshold: 15  # Files per directory
  
  layering_strategies:
    by_category:
      pattern: "{category}/{subcategory}/{files}"
      example: "agents/core/, agents/specialists/, agents/coordinators/"
      
    by_date:
      pattern: "YYYY-MM/{files}"
      example: "completed/2025-01/, completed/2025-02/"
      
    by_alphabet:
      pattern: "A-C/, D-G/, H-M/, N-R/, S-Z/{files}"
      example: "For 30+ files in single directory"
      
    by_status:
      pattern: "planned/, active/, completed/, archived/{files}"
      example: "features/ with mixed status files"

  auto_layering_rules:
    agents_folder:
      threshold: 12
      strategy: "by_category"
      categories: ["core", "specialists", "coordinators", "experimental"]
      
    features_folder:
      threshold: 10  
      strategy: "by_status"
      statuses: ["planned", "active", "completed", "archived"]
      
    completed_work:
      threshold: 8
      strategy: "by_date"
      pattern: "YYYY-MM/"
      
    archived_work:
      threshold: 20
      strategy: "by_date_and_category"
      pattern: "YYYY/{category}/"

  reference_updates:
    automatic: true
    patterns:
      - Update markdown links: "[text](old/path)" → "[text](new/structured/path)"
      - Update yaml refs: "file: 'old/path'" → "file: 'new/structured/path'"
      - Update import statements if applicable
      - Update dashboard navigation links
    
  validation:
    - Verify all references updated correctly
    - Check navigation dashboards reflect new structure  
    - Ensure AI can discover files in new locations
    - Test file accessibility from all entry points
```

### **AI Navigation Dashboards**
```yaml
dashboard_hierarchy:
  global: "AI-NAVIGATION-INDEX.md"
  domain: "{domain}/STATUS-INDEX.md"
  feature: "features/{name}/FEATURE-STATUS.md"
  
dashboard_content:
  - Current active work
  - Pending decisions
  - Recent completions
  - Health indicators
```

---

## 🔧 **FILE CLEANUP PROTOCOL**

### **Intelligent Cleanup Process**
```yaml
cleanup_workflow:
  phase_1_analysis:
    - Scan entire structure
    - Identify status indicators
    - Map cross-references
    - Analyze placement violations
    
  phase_2_planning:
    - Present reorganization plan
    - Get user approval
    - Calculate link impacts
    - Plan safe moves
    
  phase_3_execution:
    - Create backup first
    - Move files systematically
    - Update all references
    - Validate integrity
```

### **Link Management**
```yaml
reference_patterns:
  markdown: "[text](./path/file.md)"
  yaml: "dependency_file: 'path/file.md'"
  imports: "from path.file import"
  
update_strategy:
  - Calculate new paths
  - Update all references
  - Validate links work
  - Rollback if broken
```

### **Cleanup Commands**
```yaml
available_commands:
  "*analyze-structure": "Analyze file organization health and suggest layering"
  "*cleanup-interactive": "Interactive cleanup with user control"
  "*safe-move [src] [dst]": "Move file with automatic link updates"
  "*add-layer [path]": "Add folder layer when directory has too many files"
  "*validate-structure": "Validate against placement rules"
  "*check-links": "Verify all cross-references"
  "*auto-layer [directory]": "Apply automatic layering to overcrowded directory"
```

---

## 📊 **COMMON PATTERNS & EXAMPLES**

### **Correct Placements**
```yaml
examples:
  implementation_guide:
    wrong: "operations/implementations/guide.md"
    right: "core/system-documentation/implementation-guides/guide.md"
    reason: "Implementation guides document the system"
    
  agent_definition:
    wrong: "/.agents/new-agent.md"
    right: "operations/agents/{category}/new-agent.md"
    reason: "Agents are operational components"
    
  feature_work:
    wrong: "/feature-xyz.md"
    right: "workspace/features/active/feature-xyz/"
    reason: "Active work belongs in workspace"
    
  system_spec:
    wrong: "operations/specifications/spec.md"
    right: "core/system-documentation/specifications/spec.md"
    reason: "Specifications document the system"
```

### **Quick Reference Decision Matrix**
```yaml
file_type_quick_reference:
  "PRD": → workspace/features/{status}/{name}/prd.md
  "Agent": → operations/agents/{category}/
  "Workflow": → operations/workflows/{category}/
  "Checklist": → operations/checklists/{category}/
  "Memory": → workspace/memory/{category}/
  "Template": → operations/templates/{category}/
  "Specification": → core/system-documentation/specifications/
  "Implementation Guide": → core/system-documentation/implementation-guides/
  "Engineering Rule": → operations/engineeringrules/
  "Planned Feature": → workspace/features/planned/{name}/
  "Active Feature": → workspace/features/active/{name}/
  "Completed Feature": → workspace/features/completed/{name}/
  "System Architecture": → core/architecture/
```

### **Folder Layering Examples**
```yaml
layering_examples:
  overcrowded_agents:
    before: "operations/agents/ (20 files)"
    after: |
      operations/agents/
      ├── core/ (orchestrator, architect, explainer)
      ├── specialists/ (developer, qa, ux-expert)
      ├── coordinators/ (scrum-master, product-owner)
      └── experimental/ (llm-whisperer, matrix)
    references_updated: "All navigation links automatically updated"
    
  large_features:
    before: "workspace/features/ (25 mixed files)"  
    after: |
      workspace/features/
      ├── planned/ (3 features)
      ├── active/ (5 features)
      ├── completed/2025-01/ (8 features)
      └── archived/2024/ (9 features)
    references_updated: "All cross-references and dashboards updated"
    
  completed_overflow:
    before: "workspace/features/completed/ (50 files)"
    after: |
      workspace/features/completed/
      ├── 2024-10/ (12 features)
      ├── 2024-11/ (15 features)
      ├── 2024-12/ (13 features)
      └── 2025-01/ (10 features)
    references_updated: "Temporal organization with reference updates"
```

---

## 🚨 **VIOLATION PREVENTION & RECOVERY**

### **Prevention Strategy**
```yaml
prevent_violations:
  automatic_validation:
    - Header forces placement thinking
    - Decision tree provides clear path
    - Examples prevent common mistakes
    
  systematic_approach:
    - One question determines location
    - Subcategories follow naturally
    - Validation ensures compliance
```

### **Recovery Protocol**
```yaml
when_violations_occur:
  immediate:
    - Stop file generation
    - Assess violation scope
    - Document root cause
    
  remediation:
    - Categorize misplaced files
    - Move to correct locations
    - Update all references
    - Validate system integrity
    
  prevention:
    - Analyze why violation occurred
    - Update prevention patterns
    - Enhance validation checks
```

---

## 🎯 **COMPLIANCE MONITORING**

### **Automated Validation**
```yaml
monitoring_system:
  placement_audits:
    frequency: "Weekly scans"
    scope: "Entire system"
    action: "Flag violations"
    
  root_protection:
    monitoring: "Real-time detection"
    alerting: "Immediate alerts"
    remediation: "Suggest corrections"
    
  pattern_compliance:
    validation: "Naming patterns"
    consistency: "Organization patterns"
    quality: "Documentation standards"
```

### **Success Metrics**
```yaml
compliance_metrics:
  - No root-level violations
  - 100% files have location validation
  - All cross-references functional
  - Status dashboards current
  - Organization patterns consistent
```

---

**FILE MANAGEMENT PROMISE**: Simple, systematic file management through one clear decision tree, automatic validation, and intelligent cleanup capabilities that maintain system organization excellence.