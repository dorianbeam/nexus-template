<!-- version: a1b2c3d4-e5f6-7890-abcd-ef1234567890 -->
<!-- last-updated: 2025-08-21T04:41:02Z -->
<!-- document-type: engineering-rule -->

# File Cleanup Protocol - Intelligent File Structure Management

## 🎯 **PURPOSE**

This protocol enables **intelligent automated file structure cleanup** with pattern detection, safe reorganization, and automatic link integrity preservation across the entire Nexus system.

## 📋 **FILE STRUCTURE ANALYSIS PATTERNS**

### **Pattern Detection Categories**

#### **1. Intelligent Root File Analysis**
```yaml
Outdated Project Files Pattern:
  - Detection: Root files from completed phases or abandoned features
  - Analysis Method: Review features/ and .checklists/ for completion status
  - Example: "NEXIS_IMPLEMENTATION.md" when NEXIS evolution is complete
  - User Decision: Archive, delete, or reorganize based on historical value
  - Action: Present analysis with recommendation, get user approval

Duplicate Documentation Pattern:
  - Detection: Multiple files covering same topic in different locations
  - Analysis Method: Content similarity analysis and cross-reference review
  - Example: Multiple README files with overlapping content
  - User Decision: Consolidate, maintain separate versions, or archive duplicates
  - Action: Present consolidation options, get user preference

Legacy System Files Pattern:
  - Detection: Files from previous system versions or migrations
  - Analysis Method: Review system update history and current architecture
  - Example: Old framework files when new architecture implemented
  - User Decision: Archive for history, delete if truly obsolete, or document for reference
  - Action: Present relevance analysis, get retention decision

Scattered Files Pattern:
  - Detection: Related files in different locations
  - Analysis Method: Semantic similarity and logical grouping analysis
  - Example: agent-related files in root vs .agents/ directory
  - User Decision: Approve consolidation and specify preferred structure
  - Action: Present grouping suggestions, get structural preferences
```

#### **2. Logical Hierarchy Enhancement Patterns**
```yaml
Flat Structure Improvement Pattern:
  - Detection: Directories with too many files (>15 files per directory)
  - Analysis Method: Content analysis and logical grouping identification
  - Example: .agents/ with 15 agent files that could be grouped by specialty
  - User Decision: Approve subdivision and specify grouping criteria
  - Action: Present hierarchy suggestions, get organizational preferences

Topic-Based Organization Pattern:
  - Detection: Files that could be better organized by topic or function
  - Analysis Method: Content analysis and functional relationship mapping
  - Example: Mixing implementation guides with reference documentation
  - User Decision: Choose organizational scheme (functional, chronological, topical)
  - Action: Present multiple organization options, get user preference

Progressive Complexity Pattern:
  - Detection: Learning materials and documentation without progressive structure
  - Analysis Method: Complexity analysis and user journey mapping
  - Example: Advanced guides mixed with getting-started materials
  - User Decision: Approve progressive organization and specify user journey
  - Action: Present learning path suggestions, get educational structure approval
```

#### **2. Organizational Improvement Patterns**
```yaml
Category Clustering Pattern:
  - Detection: Related files that should be grouped
  - Example: Multiple checklist files scattered across directories
  - Action: Create .checklists/ directory and consolidate

Chronological Organization Pattern:
  - Detection: Time-based files without date organization
  - Example: Multiple system-update files without timestamp folders
  - Action: Create dated subdirectories for historical tracking

Feature-Based Organization Pattern:
  - Detection: Feature files spread across multiple locations
  - Example: Feature docs in both .memory/ and repository-specific locations
  - Action: Maintain clear feature hierarchy across repositories
```

## 🧠 **INTELLIGENT CLEANUP ALGORITHMS**

### **Safe File Movement Strategy**

#### **Pre-Move Analysis**
```yaml
Before Moving Any File:
  1. **Link Impact Analysis**:
     - Scan entire codebase for references to file path
     - Identify all markdown links, imports, and file references
     - Calculate update impact scope
  
  2. **Dependency Chain Analysis**:
     - Check if file is referenced in agent activation sequences
     - Verify orchestrator command dependencies
     - Identify workflow integration points
  
  3. **Risk Assessment**:
     - HIGH RISK: Core agent files, orchestrator dependencies
     - MEDIUM RISK: Memory files with cross-references
     - LOW RISK: Isolated documentation without external references
```

#### **Safe Move Protocol**
```yaml
File Movement Execution:
  1. **Backup Creation**: Create snapshot of current state
  2. **Reference Collection**: Gather all file references
  3. **Move Execution**: Physically move file to new location
  4. **Link Updates**: Update all references to new path
  5. **Validation**: Verify all links functional
  6. **Cleanup**: Remove empty directories if appropriate
```

### **Link Integrity Preservation**

#### **Automatic Link Detection**
```yaml
Link Types to Detect:
  - Markdown relative links: [text](./path/file.md)
  - Markdown absolute links: [text](/absolute/path/file.md)
  - YAML references: dependency_file: "path/file.md"
  - Import statements: from path.file import something
  - Include statements: <!-- include: path/file.md -->
  - Agent activation: Read file references in activation sequences
```

#### **Link Update Strategies**
```yaml
Update Strategies by Link Type:
  - Relative Links: Calculate new relative path from source to target
  - Absolute Links: Update absolute path to new location
  - YAML References: Update path values maintaining YAML structure
  - Cross-Repository Links: Preserve repository references while updating paths
  - Agent Activation: Update agent dependency paths and workflows
```

## 🔧 **USER-GUIDED CLEANUP WORKFLOWS**

### **Interactive Cleanup Workflow**

#### **Analysis Phase**
```yaml
Intelligent Analysis Process:
  1. **Directory Scanning**: Recursively scan all directories
  2. **Contextual Analysis**: Review features, system updates, and usage patterns
  3. **Relevance Assessment**: Determine if root files are still needed based on:
     - Recent feature development references
     - System update history and completion status
     - Cross-reference analysis (what still links to this file)
     - Last modification dates vs current project phase
  4. **Hierarchy Optimization**: Identify logical hierarchy improvements
  5. **User-Guided Planning**: Present findings for user decision-making
```

#### **User-Controlled Execution Phase**
```yaml
Interactive Reorganization Execution:
  1. **Present Analysis**: Show findings with user-friendly explanations
  2. **User Decision Points**: Get explicit approval for each category of changes
  3. **Selective Execution**: Execute only user-approved operations
  4. **Step-by-Step Confirmation**: Confirm each batch before execution
  5. **Real-Time Feedback**: Show results and get approval for next steps
  6. **User Abort Capability**: Allow user to stop and rollback at any point
```

### **Scheduled Maintenance Workflow**

#### **Regular Cleanup Tasks**
```yaml
Weekly Automated Checks:
  - Scan for new orphaned files
  - Check for naming convention violations
  - Identify oversized directories needing subdivision
  - Validate link integrity across system

Monthly Deep Organization:
  - Analyze file access patterns for optimization
  - Consolidate rarely-used historical files
  - Update directory structures based on usage patterns
  - Archive old system-update checklists
```

## 📋 **USER-GUIDED CLEANUP COMMAND SPECIFICATIONS**

### **Intelligent Analysis Commands**

#### **Context-Aware Analysis Commands**
```yaml
*analyze-structure: Intelligent file relevance analysis based on features, system updates, and project phase
*structure-health: Check overall file organization health and link integrity with contextual recommendations
*cleanup-plan: Generate user-guided cleanup plan with approval points and intelligent suggestions
*hierarchy-review: Analyze and suggest logical hierarchy improvements for existing directories
```

#### **Interactive Execution Commands**
```yaml
*cleanup-interactive: Start interactive cleanup session with step-by-step user control and guidance
*safe-move [source] [target]: Move single file with automatic link updating and user confirmation
*batch-organize [category]: Organize all files of specific category with user approval at each step
*archive-outdated: Archive files identified as outdated with user review and approval
```

#### **Safety and Validation Commands**
```yaml
*validate-structure: Validate current structure against engineering rules
*check-links: Comprehensive link integrity validation with repair suggestions
*emergency-restore: Restore from backup if cleanup causes issues (user-controlled rollback)
*backup-create: Create comprehensive backup before cleanup operations
```

### **User Control Principles**

#### **Required User Approval Points**
```yaml
Before Any File Operations:
  - User must explicitly approve cleanup plan
  - User chooses between multiple suggested actions for each file
  - User can modify or reject any recommendation
  - User can abort and rollback at any point

During Execution:
  - Each batch of operations requires user confirmation
  - User sees results before proceeding to next batch
  - User can adjust strategy based on intermediate results
  - Emergency stop capability always available

After Operations:
  - User reviews all changes made
  - User confirms satisfaction with results
  - User decides on next steps or additional cleanup
  - User can request selective rollback if needed
```

## 🔗 **LINK INTEGRITY SYSTEM**

### **Cross-Reference Management**

#### **Link Detection Engine**
```yaml
Reference Scanning Algorithm:
  1. **Pattern Matching**: Use regex to find all link types
  2. **Context Analysis**: Understand link context and purpose
  3. **Dependency Mapping**: Map all file interdependencies
  4. **Update Planning**: Plan link updates for file moves
```

#### **Automatic Link Updating**
```yaml
Link Update Process:
  1. **Path Calculation**: Calculate new relative/absolute paths
  2. **Batch Updates**: Update all references to moved file
  3. **Validation**: Verify all updated links are functional
  4. **Rollback**: Revert if any links break during update
```

### **Cross-Repository Link Management**

#### **Repository-Aware Linking**
```yaml
Cross-Repository Patterns:
  - agent-backend/.memory/ ← features/
  - agent-dashboard/.memory/ ← features/
  - agent-framework/.memory/ ← features/
  
Link Update Strategy:
  - Preserve repository boundaries
  - Maintain relative paths within repositories  
  - Update absolute paths for cross-repository references
  - Validate repository integration points
```

## 📊 **INTELLIGENT CLEANUP METRICS**

### **Contextual Intelligence Indicators**
```yaml
File Relevance Analysis Metrics:
  - Project Phase Alignment: % files relevant to current project phase
  - Feature Completion Analysis: % files related to completed vs active features
  - System Update Currency: % files reflecting current system state vs outdated
  - Cross-Reference Relevance: % references that are current and meaningful
  - User Value Assessment: % files providing ongoing value vs historical only

Hierarchy Intelligence Metrics:
  - Logical Organization Score: Semantic grouping effectiveness
  - Access Pattern Optimization: File placement vs actual usage patterns
  - Progressive Complexity: Learning path and complexity progression quality
  - Topic Coherence: Related files grouped appropriately
  - User Experience Score: Navigation ease and discoverability
```

### **User-Controlled Success Criteria**
```yaml
User Satisfaction Thresholds (all require user approval):
  - Relevance Improvement: User confirms files are appropriately categorized
  - Hierarchy Enhancement: User approves logical organization improvements
  - Link Integrity: User validates all important links remain functional
  - Access Efficiency: User confirms improved navigation and discoverability
  - Safety Compliance: User confident in backup and rollback capabilities
  - Control Maintenance: User retains full control throughout all operations
```

## 🚨 **SAFETY PROTOCOLS**

### **Backup and Recovery**

#### **Pre-Cleanup Backup**
```yaml
Backup Requirements:
  1. **Complete System Snapshot**: Full directory tree with timestamps
  2. **Link Reference Map**: Complete mapping of all cross-references
  3. **Agent State Capture**: Current agent configurations and dependencies
  4. **Recovery Instructions**: Step-by-step restoration procedures
```

#### **Emergency Recovery**
```yaml
If Cleanup Breaks System:
  1. **Immediate STOP**: Halt all ongoing reorganization
  2. **Damage Assessment**: Identify broken links and missing files
  3. **Selective Restoration**: Restore critical system files first
  4. **Link Repair**: Fix broken references with updated paths
  5. **Validation**: Verify system functionality before continuing
```

## 🔄 **INTEGRATION WITH ORCHESTRATOR**

### **Command Integration Requirements**
```yaml
Orchestrator Updates Required:
  1. **Commands Section**: Add file cleanup commands
  2. **Help Display**: Add cleanup commands to help template
  3. **Dependencies**: Reference this engineering rule file
  4. **Scenarios**: Add cleanup scenarios to orchestration guide
```

### **Workflow Integration**
```yaml
Cleanup Workflow Integration:
  - Pre-workflow: Structure health check
  - During workflow: Maintain organization standards
  - Post-workflow: Cleanup temporary files and organize deliverables
  - Cross-workflow: Share cleanup patterns between workflows
```

## 📋 **USAGE EXAMPLES**

### **Common Cleanup Scenarios**
```yaml
Scenario 1: Post-Development Cleanup
  - Command: *cleanup-execute development-files
  - Action: Organize implementation artifacts
  - Result: Clean project structure with proper categorization

Scenario 2: Pre-Agent Handoff Cleanup  
  - Command: *structure-health
  - Action: Ensure clean state for agent transition
  - Result: Optimal file organization for next agent

Scenario 3: System-Wide Organization
  - Command: *analyze-structure → *cleanup-execute full-reorganization
  - Action: Complete system reorganization with link preservation
  - Result: Optimized structure following all engineering rules
```

## 🔗 **CROSS-REFERENCES**

### **Dependencies**
- `.engineeringrules/system-update-protocol.md` - Parent protocol for system changes
- `.engineeringrules/memory-rules.md` - Memory organization standards
- `.agents/orchestrator.md` - Command integration requirements

### **Related Documents**
- `context-map.md` - System navigation structure
- `.structure/structure-map.yaml` - Structure definition templates
- `.memory/system-architecture.md` - System component relationships

---

**This protocol enables intelligent file structure management while preserving system integrity and maintaining all cross-references automatically.**
