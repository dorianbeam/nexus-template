<!-- version: e1f2a3b4-c5d6-789e-f012-3456789abcde -->
<!-- last-updated: 2025-08-21T03:40:02Z -->
<!-- document-type: engineering-rule -->

# System Update Protocol - Comprehensive Change Management

## 🎯 **PURPOSE**

This protocol ensures **100% consistency** when implementing system-wide improvements across all Nexus components. It prevents the partial updates that can create system inconsistencies.

## 📋 **COMPLETE SYSTEM COMPONENT INVENTORY**

### **Core Components Requiring Updates**

#### **1. Agent Definitions (.agents/)**
```yaml
Individual Agents (13 files):
  - orchestrator.md
  - architect.md  
  - developer.md
  - explainer.md
  - product-manager.md
  - product-owner.md
  - quality-assurance.md
  - analyst.md
  - scrum-master.md
  - ux-expert.md
  - llm-whisperer.md
  - master.md

Squad Definitions (3 files):
  - squads/squad-all.md
  - squads/squad-backend.md  
  - squads/squad-fullstack.md

Total: 16 agent-related files
```

#### **2. Memory Documents (.memory/)**
```yaml
Core Memory Files (6-7 files):
  - active-context.md
  - project-brief.md
  - product-context.md
  - system-architecture.md
  - tech-stack.md
  - development-workflow.md
  - key-learnings.md

Repository Memory Files (per repository):
  - {repository}/.memory/repository-context.md
  - {repository}/.memory/key-learnings.md

Feature Memory Files (per feature):
  - features/{feature}/prd.md
  - features/{feature}/progress.md
  - features/{feature}/active-context.md
  - features/{feature}/quality-gates.md
```

#### **3. Engineering Rules (.engineeringrules/)**
```yaml
Core Rules (7 files):
  - context-map.md
  - memory-rules.md
  - prd-writing-rules.md
  - system-design-rules.md
  - documentation-rules.md
  - generation-rules.md
  - template-rules.md
  - system-update-protocol.md (this file)

Repository Rules (per repository):
  - {repository}/.engineeringrules/memory-rules.md
  - {repository}/.engineeringrules/coding-rules.md
  - {repository}/.engineeringrules/testing-rules.md
  - {repository}/.engineeringrules/linting-rules.md
  - {repository}/.engineeringrules/documentation-rules.md
  - {repository}/.engineeringrules/prompt-engineering-rules.md (optional)
  - {repository}/.engineeringrules/mcp-tool-generation-rules.md (optional)
```

#### **4. Structure Templates (.structure/)**
```yaml
Core Templates (5 files):
  - structure-map.yaml
  - agent.yaml
  - task.yaml  
  - workflow.yaml
  - checklist.yaml
  - squad.yaml

Repository Level Templates:
  - repository-level/memory/{files}.yaml
  - repository-level/engineering-rules/{files}.yaml
```

#### **5. System Generation Templates (.templates/)**
```yaml
System Templates:
  - systems/.template
  - domains/{domain}.template files
  - components/agents/*.template
  - components/workflows/*.template  
  - components/contexts/*.template
```

## 🔄 **SYSTEMATIC UPDATE PROTOCOL**

### **Phase 1: Planning & Impact Assessment**

#### **Step 1: Define Update Scope**
```yaml
Questions to Answer:
  - What specific improvement is being implemented?
  - Which component types are affected?
  - Are there interdependencies between components?
  - What is the rollback plan if issues arise?

Documentation Required:
  - Update description and rationale
  - Component impact matrix
  - Test validation criteria
  - Success metrics definition
```

#### **Step 2: Create Component Update Matrix**
```yaml
For Each Affected Component Type:
  - List all files requiring updates
  - Define specific changes needed per file
  - Identify update pattern/template
  - Set validation criteria
  
Component Categories:
  ✅ Agent Definitions (16 files)
  ✅ Memory Documents (variable count)
  ✅ Engineering Rules (8+ files) 
  ✅ Structure Templates (6 files)
  ✅ Generation Templates (variable count)
```

#### **Step 2.5: MANDATORY - Generate Validation Checklist**
```yaml
CRITICAL REQUIREMENT: Create validation checklist before starting updates

Checklist Generation Process:
  1. Create session-specific checklist file: .checklists/system-update-[DATE-TIME].md
  2. Include validation items for each component type being updated
  3. Add file count verification checkboxes (planned vs actual)
  4. Include pattern consistency validation items
  5. Add cross-reference integrity checks
  6. Include agent activation testing requirements
  7. Add timestamp accuracy validation items

Checklist Template Usage:
  - Use existing .checklists/ structure and format
  - Follow Nexus validation patterns (PASS/CONCERNS/FAIL/WAIVED)
  - Include evidence collection requirements
  - Add rollback validation criteria
```

### **Phase 2: Update Execution**

#### **Step 3: Template/Standard Updates First**
```yaml
Priority Order:
  1. Structure templates (.structure/*.yaml)
  2. Engineering rules (.engineeringrules/*.md)
  3. Generation templates (.templates/*)
  4. Agent definitions (.agents/*.md)
  5. Memory documents (.memory/*.md)

Rationale: Templates define the standard, so update them first
```

#### **Step 4: Systematic Component Updates**
```yaml
For Each Component File:
  1. Load current timestamp: date -u +"%Y-%m-%dT%H:%M:%SZ"
  2. Read existing file to understand current structure
  3. Apply update pattern consistently
  4. Update version header with current timestamp
  5. Validate syntax and structure
  6. Verify cross-references remain valid
```

#### **Step 5: Update Validation**
```yaml
After Each File Update:
  - Verify file structure integrity
  - Check cross-reference links
  - Validate against engineering rules
  - Test agent activation (if applicable)

After Component Category Completion:
  - Run component-wide validation
  - Check interdependency consistency
  - Verify template inheritance chains
```

### **Phase 3: System Validation**

#### **Step 6: MANDATORY - Execute Validation Checklist**
```yaml
CRITICAL REQUIREMENT: Complete the generated validation checklist

Checklist Execution Process:
  1. Load session-specific checklist: .checklists/system-update-[DATE-TIME].md
  2. Execute each validation item systematically
  3. Mark each item as PASS/CONCERNS/FAIL/WAIVED with evidence
  4. Document any issues or deviations found
  5. Require 100% PASS rate for critical items
  6. Address all CONCERNS before completion
  
Required Validation Items:
  - [ ] File count verification (planned vs actual count)
  - [ ] Pattern consistency across all updated components  
  - [ ] Timestamp accuracy and currency validation
  - [ ] Cross-reference integrity (no broken links)
  - [ ] Agent activation sequence testing (sample agents)
  - [ ] Template inheritance functionality
  - [ ] Memory bank navigation integrity
  - [ ] Documentation standards compliance
  - [ ] Cross-repository consistency maintained
```

#### **Step 7: Comprehensive System Check**
```yaml
System-Wide Validation (After Checklist Completion):
  - All checklist items marked PASS or adequately addressed
  - 100% component coverage achieved per checklist verification
  - Documentation standards compliance verified via checklist
  - System functionality confirmed through checklist testing

Quality Gates:
  - Validation checklist 100% complete
  - All critical items PASS status
  - Evidence collected for each validation point
  - No unresolved FAIL or CONCERNS items
```

#### **Step 8: Final Verification & Documentation**
```yaml
Evidence Collection:
  - Completed validation checklist with all PASS items
  - Updated file count verification (from checklist)
  - Timestamp consistency verification (from checklist)
  - Agent activation testing results (from checklist)
  - Cross-reference validation results (from checklist)
  - System functionality test results (from checklist)

Documentation Requirements:
  - Update completion summary with checklist reference
  - Issues encountered and resolved (from checklist)
  - Lessons learned for future updates
  - Updated system state documentation
  - Archive completed checklist in .checklists/ for future reference
```

## 📊 **UPDATE TRACKING TEMPLATE**

### **Use this template for all system updates:**

```yaml
Update Session: [DATE-TIME]
Improvement: [DESCRIPTION]
Scope: [COMPONENT-CATEGORIES]

Planned Updates:
  - Component Category 1: [X files]
  - Component Category 2: [Y files]
  - Total: [Z files]

Validation Checklist:
  - Generated: [TIMESTAMP]
  - Location: .checklists/system-update-[DATE-TIME].md
  - Total Items: [NUMBER]
  - Critical Items: [NUMBER]

Execution Log:
  - Phase 1 Complete: [TIMESTAMP]
  - Phase 2 Complete: [TIMESTAMP]  
  - Phase 3 Complete: [TIMESTAMP]

Validation Results:
  - Checklist Items Passed: [NUMBER/TOTAL]
  - Critical Items Passed: [NUMBER/CRITICAL]
  - CONCERNS Items: [NUMBER] (must be addressed)
  - FAIL Items: [NUMBER] (must be fixed)
  - Evidence Collected: [COMPLETE/INCOMPLETE]

Results:
  - Files Updated: [ACTUAL COUNT]
  - Issues Encountered: [DESCRIPTION]
  - Success Rate: [PERCENTAGE]
  - Validation Status: [PASS/FAIL]
  - Checklist Compliance: [PASS/FAIL]

Post-Update State:
  - System Status: [OPERATIONAL/ISSUES]
  - Quality Compliance: [PERCENTAGE]
  - Checklist Archived: [YES/NO]
  - Next Recommended Actions: [LIST]
```

## ⚠️ **CRITICAL SUCCESS FACTORS**

### **Always Include These Steps:**
1. **Complete Component Inventory** - List every file needing updates
2. **Generate Validation Checklist** - Create session-specific checklist BEFORE starting updates
3. **Real Timestamp Loading** - Use `date -u +"%Y-%m-%dT%H:%M:%SZ"` 
4. **Pattern Consistency** - Apply identical patterns across similar components
5. **Execute Validation Checklist** - Complete ALL checklist items with PASS/CONCERNS/FAIL/WAIVED
6. **Evidence Collection** - Document validation results with concrete evidence
7. **Cross-Reference Integrity** - Ensure no broken links or references

### **Never Skip These Validations:**
- **Validation Checklist Generation** - MANDATORY before any updates begin
- **Validation Checklist Execution** - MANDATORY before declaring completion
- File count verification (planned vs actual) - via checklist
- Timestamp accuracy and consistency - via checklist
- Agent activation sequence testing - via checklist
- Template inheritance validation - via checklist
- Cross-repository consistency checks - via checklist
- **100% Critical Items PASS** - No completion without all critical validations passing

## 📋 **VALIDATION CHECKLIST TEMPLATE**

### **System Update Validation Checklist Template**
**Use this template to generate session-specific checklists in .checklists/system-update-[DATE-TIME].md**

```markdown
<!-- version: [NEW-UUID] -->
<!-- last-updated: [CURRENT-TIMESTAMP] -->
<!-- document-type: quality-gate -->

# System Update Validation Checklist
**Update Session**: [DATE-TIME]  
**Improvement**: [DESCRIPTION]  
**Scope**: [COMPONENT-CATEGORIES]  
**Generated**: [TIMESTAMP]

## 🎯 **VALIDATION OVERVIEW**

### **Update Scope:**
- **Total Files Planned**: [NUMBER]
- **Component Categories**: [LIST]
- **Critical Changes**: [DESCRIPTION]

## ✅ **MANDATORY VALIDATION ITEMS**

### **Phase 1: Component Coverage Validation**
- [ ] **File Count Verification** (CRITICAL)
  - Planned: [NUMBER] files
  - Updated: [NUMBER] files  
  - Status: PASS/CONCERNS/FAIL/WAIVED
  - Evidence: [FILE COUNT VERIFICATION METHOD]

- [ ] **Component Category Coverage** (CRITICAL)  
  - Agent Definitions: [NUMBER] planned vs [NUMBER] updated
  - Memory Documents: [NUMBER] planned vs [NUMBER] updated
  - Engineering Rules: [NUMBER] planned vs [NUMBER] updated
  - Structure Templates: [NUMBER] planned vs [NUMBER] updated
  - Status: PASS/CONCERNS/FAIL/WAIVED
  - Evidence: [CATEGORY COMPLETION VERIFICATION]

### **Phase 2: Pattern Consistency Validation**
- [ ] **Update Pattern Applied Consistently** (CRITICAL)
  - Pattern Description: [SPECIFIC PATTERN BEING APPLIED]
  - Consistency Across Files: [VERIFICATION METHOD]
  - Status: PASS/CONCERNS/FAIL/WAIVED
  - Evidence: [PATTERN CONSISTENCY SAMPLES]

- [ ] **Timestamp Accuracy** (CRITICAL)
  - All timestamps use real UTC values: Yes/No
  - Timestamp format consistent: Yes/No
  - Command used: `date -u +"%Y-%m-%dT%H:%M:%SZ"`
  - Status: PASS/CONCERNS/FAIL/WAIVED
  - Evidence: [TIMESTAMP VERIFICATION SAMPLES]

### **Phase 3: Integration Validation**
- [ ] **Cross-Reference Integrity** (CRITICAL)
  - Broken links identified: [NUMBER]
  - All links functional: Yes/No
  - Navigation paths verified: Yes/No
  - Status: PASS/CONCERNS/FAIL/WAIVED
  - Evidence: [LINK VALIDATION METHOD AND RESULTS]

- [ ] **Agent Activation Testing** (HIGH)
  - Sample agents tested: [LIST OF AGENTS TESTED]
  - Activation sequences functional: Yes/No
  - New changes work correctly: Yes/No
  - Status: PASS/CONCERNS/FAIL/WAIVED
  - Evidence: [AGENT TESTING RESULTS]

- [ ] **Template Inheritance Functionality** (HIGH)
  - Template system operational: Yes/No
  - Inheritance chains intact: Yes/No
  - Generated components work: Yes/No
  - Status: PASS/CONCERNS/FAIL/WAIVED
  - Evidence: [TEMPLATE TESTING RESULTS]

### **Phase 4: Quality Standards Validation**
- [ ] **Documentation Standards Compliance** (HIGH)
  - Version headers present: Yes/No
  - Format standards followed: Yes/No
  - Cross-references updated: Yes/No
  - Status: PASS/CONCERNS/FAIL/WAIVED
  - Evidence: [DOCUMENTATION COMPLIANCE CHECK]

- [ ] **Cross-Repository Consistency** (MEDIUM)
  - Repository patterns aligned: Yes/No
  - Standards applied equally: Yes/No
  - Integration points verified: Yes/No
  - Status: PASS/CONCERNS/FAIL/WAIVED
  - Evidence: [CROSS-REPOSITORY VERIFICATION]

## 📊 **VALIDATION SUMMARY**

### **Critical Items Status:**
- Total Critical Items: [NUMBER]
- PASS: [NUMBER]
- CONCERNS: [NUMBER] (must be addressed)
- FAIL: [NUMBER] (must be fixed)
- WAIVED: [NUMBER] (with justification)

### **Overall Validation Status:**
- [ ] All critical items PASS or adequately resolved
- [ ] Evidence collected for all validation points
- [ ] Issues documented and addressed
- [ ] System ready for completion declaration

**Final Validation Decision**: PASS/FAIL  
**Completed By**: [NAME/AGENT]  
**Completion Timestamp**: [TIMESTAMP]
```

## 📋 **PROTOCOL INTEGRATION REQUIREMENTS**

### **When Creating New Protocols/Engineering Rules:**
**CRITICAL:** New protocols must be properly integrated into the system to be discoverable and executable.

#### **Integration Checklist:**
```yaml
Required Integration Steps:
  1. Add command to orchestrator (.agents/orchestrator.md):
     - commands: section (functional definition)
     - help-display-template: section (user-visible help)
     - dependencies.engineering_rules: section (file reference)
     - common_orchestration_scenarios: section (usage example)
  
  2. Cross-reference in engineering rules:
     - Primary location: .engineeringrules/memory-rules.md
     - Add protocol description and usage guidance
     - Reference orchestrator command for access
  
  3. Update component inventories:
     - Add protocol to relevant component lists
     - Update validation checklists to include protocol compliance
  
  4. Test integration:
     - Verify command appears in *help output
     - Test protocol accessibility through orchestrator
     - Validate cross-references resolve correctly
```

#### **Integration Pattern:**
```yaml
New Protocol: [protocol-name].md
Orchestrator Command: *[protocol-name]
Help Description: "[BRIEF-DESCRIPTION]"
Dependencies Reference: ".engineeringrules/[protocol-name].md"
Cross-References: List all files that reference this protocol
```

## 🎯 **FUTURE UPDATE EXAMPLES**

### **Common Update Scenarios:**
- Adding new activation steps (like timestamp loading)
- Updating command structures across agents
- Modifying memory bank requirements
- Enhancing quality gate patterns
- Upgrading template structures
- Creating new protocols or engineering rules (use integration checklist above)

### **For Each Scenario:**
1. Use this protocol systematically
2. Document the complete component inventory
3. Execute updates in priority order
4. Validate comprehensively
5. **If creating new protocols:** Follow integration checklist above
6. **If improving this protocol:** Use Section "Meta-Level Protocol Management" below

## 🔄 **META-LEVEL PROTOCOL MANAGEMENT**

### **Protocol Self-Improvement (Recursive Application)**

#### **When Improving This Protocol:**
**CRITICAL:** Use this protocol to improve itself - meta-recursive application ensures consistency.

```yaml
Self-Improvement Process:
  1. Identify protocol improvement need
  2. Apply THIS PROTOCOL to the protocol improvement:
     - Phase 1: Plan protocol changes (inventory affected files)
     - Phase 2.5: Generate validation checklist for protocol changes  
     - Phase 2: Execute protocol updates systematically
     - Phase 3: Validate protocol changes using generated checklist
  3. Files affected by protocol improvements:
     - .engineeringrules/system-update-protocol.md (this file)
     - .agents/orchestrator.md (command references)  
     - .engineeringrules/memory-rules.md (cross-references)
     - Any validation checklists that reference protocol
  4. Test protocol changes by running a sample system update
  5. Update protocol version and timestamp
```

#### **Protocol Compliance Validation**
**Meta-Checklist:** Use this checklist to validate protocol execution itself.

```yaml
During Protocol Execution, Validate:
  - [ ] All 8 protocol steps executed in order
  - [ ] Component inventory completed before updates
  - [ ] Validation checklist generated before Phase 2
  - [ ] All updates follow documented patterns  
  - [ ] Validation checklist executed before completion
  - [ ] Evidence collected for all validation points
  - [ ] Update tracking template completed
  - [ ] Protocol compliance documented
```

### **System Recovery (Rollback Procedures)**

#### **If System Update Fails:**
```yaml
Emergency Rollback Protocol:
  1. STOP all ongoing updates immediately
  2. Document current system state and failures
  3. Load the validation checklist for the failed update
  4. Identify all files that were successfully updated
  5. For each updated file:
     - Restore from backup if available
     - Manually reverse changes if no backup
     - Document reversal actions taken
  6. Validate system integrity after rollback:
     - Test agent activation sequences
     - Verify cross-reference integrity
     - Check template inheritance functionality
  7. Create incident report with lessons learned
  8. Update protocol with prevention measures
```

#### **Rollback Validation Checklist:**
```yaml
Post-Rollback Verification:
  - [ ] All updated files restored to previous state
  - [ ] System functionality restored  
  - [ ] Agent activation sequences working
  - [ ] Cross-references functional
  - [ ] Template inheritance operational
  - [ ] No broken system components
  - [ ] Incident documented with lessons learned
```

### **Protocol Inheritance (Generated Systems)**

#### **When Generating New Systems:**
**CRITICAL:** New systems must inherit this protocol capability.

```yaml
Protocol Transfer Requirements:
  1. Copy protocol file to new system:
     - Source: .engineeringrules/system-update-protocol.md
     - Target: [NEW-SYSTEM]/.engineeringrules/system-update-protocol.md
  2. Integrate protocol into new system orchestrator:
     - Add *system-update-protocol command
     - Add help documentation  
     - Add dependencies references
     - Add orchestration scenarios
  3. Create .checklists/ directory in new system
  4. Update protocol for new system context:
     - Adjust component inventory for new system
     - Update file paths and references
     - Customize validation items as needed
  5. Test protocol functionality in new system
  6. Document protocol inheritance in generation log
```

### **Protocol Versioning & Evolution**

#### **Protocol Version Management:**
```yaml
Version Control Requirements:
  - Protocol Version: Track in document header
  - Change Documentation: Update change log for major modifications  
  - Compatibility: Ensure backward compatibility or provide migration guide
  - Distribution: Update all systems using this protocol when changed
  
Current Protocol Version: 1.1.0 (includes validation checklists)
Previous Versions: 
  - 1.0.0: Basic protocol without mandatory validation checklists
  
Change Log:
  - v1.1.0: Added mandatory validation checklists, meta-level management
  - v1.0.0: Initial protocol creation
```

#### **Protocol Evolution Process:**
```yaml
When Protocol Needs Major Changes:
  1. Document proposed changes and rationale
  2. Assess impact on existing systems using protocol  
  3. Create migration plan for systems using older versions
  4. Use protocol itself to implement protocol changes
  5. Update all systems to new protocol version
  6. Validate protocol effectiveness after changes
  7. Document lessons learned and evolution outcomes
```

---

**This protocol ensures system-wide consistency, prevents partial updates, includes systematic recovery procedures, and can evolve and improve itself recursively while maintaining quality standards across all generated systems.**


