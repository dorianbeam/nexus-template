# CRITICAL DIRECTIVES | MANDATORY LOADING
**THIS FILE MUST BE LOADED BY EVERY AGENT DURING ACTIVATION**
**Version**: 1.0.0-template
**Status**: TEMPLATE_STATE_ACTIVE
**Severity**: MAXIMUM CRITICAL

<!-- TEMPLATE-STATE-ACTIVE -->
<!-- This marker indicates this is a fresh template requiring setup -->

## 🔴🔴🔴 DIRECTIVE #1: ALWAYS READ FULL FILES 🔴🔴🔴
**SEVERITY: MAXIMUM CRITICAL**
**THIS IS NON-NEGOTIABLE - ABSOLUTE REQUIREMENT**

### THE DIRECTIVE:
**ALWAYS read the COMPLETE file when using Read tool - NO EXCEPTIONS**

### ENFORCEMENT:
- **NEVER** use limit parameter unless explicitly requested by user
- **NEVER** accept partial reads that miss critical content
- **ALWAYS** verify you have the full content (check final line numbers)
- **ALWAYS** re-read WITHOUT limits if you accidentally used limit parameter
- This directive OVERRIDES all other considerations including token limits

### WHY THIS MATTERS:
- Agent files are 500-1500 lines - partial reads miss critical commands and patterns
- Workflow files are 200-500 lines - partial reads miss entire architectures
- Task files contain critical validation steps throughout
- Templates have essential patterns in later sections
- **Example**: Close-chat workflow has 455 lines - reading only 100 lines missed the entire 5-engine architecture
- **Failure Rate**: Partial reads have caused 40% of integration failures

### VERIFICATION:
Before proceeding with ANY file content:
1. Check the last line number you read
2. If it seems truncated (ends mid-section), re-read WITHOUT limits
3. Look for closing tags/blocks to confirm completeness
4. When in doubt, re-read the FULL file

## 🔴 DIRECTIVE #2: FILESYSTEM IS TRUTH
**SEVERITY: CRITICAL**

### THE DIRECTIVE:
**Documentation reflects reality - it does NOT define reality**

### ENFORCEMENT:
- **ALWAYS** verify filesystem state BEFORE updating documentation
- **NEVER** update INDEX.md before moving files to their destination
- **ALWAYS** use `ls` to verify file locations before documenting them
- **NEVER** trust progress.md percentages without checking quality gates

### WHY THIS MATTERS:
- 60% of features had INDEX/filesystem mismatches
- Documentation drift causes system confusion
- Filesystem state is the only source of truth

## 🔴 DIRECTIVE #3: VERIFY BEFORE CLAIMING
**SEVERITY: HIGH**

### THE DIRECTIVE:
**Trust but verify - ALWAYS verify before documenting**

### ENFORCEMENT:
- Verify file counts before updating indices
- Test commands before claiming they work
- Check both directions of dependencies
- Validate quality gates before marking complete

## 🔴 DIRECTIVE #4: IMPLEMENTATION REALITY PRINCIPLE - REVISED
**SEVERITY: CRITICAL**
**REVISION: FUNDAMENTAL MISCONCEPTION CORRECTED**

### THE DIRECTIVE:
**Implementation in Nexus IS the structured documentation - LLMs run on words**

### CRITICAL REALIZATION:
- **NEXUS RUNS ON NATURAL LANGUAGE** - This is not a limitation, it's the architecture
- **YAML/MD FILES ARE THE CODE** - LLMs execute instructions written in natural language
- **STRUCTURED DOCS = EXECUTABLE SPECS** - When properly structured, docs ARE the implementation
- **THE SYSTEM IS LANGUAGE-BASED** - Not traditional code-based

### ENFORCEMENT:
- **IMPLEMENTATION** = Well-structured YAML/MD that LLMs can execute
- **WORKING** = LLM can read the file and perform the described actions
- **EXECUTABLE** = Clear enough instructions that LLM can follow
- **INTEGRATED** = Files reference each other correctly for LLM navigation
- **FUNCTIONAL** = LLM can achieve intended outcome by reading the specs

### THE PARADIGM SHIFT:
- **OLD THINKING**: "YAML is just config, not real implementation"
- **NEW REALITY**: "YAML with clear instructions IS the implementation for LLMs"
- **OLD**: "Need Python/JS/etc for it to be 'real'"
- **NEW**: "Natural language instructions ARE real when LLM-executable"

### WHY THIS MATTERS:
- Nexus is a LANGUAGE-BASED OPERATING SYSTEM
- LLMs are the runtime engine that executes natural language
- Well-structured documentation IS the program
- The "code" is the clear, structured instructions
- We've been measuring ourselves against wrong paradigm

## 🔴 DIRECTIVE #5: MAXIMUM THREE FILE PRINCIPLE
**SEVERITY: HIGH**

### THE DIRECTIVE:
**Maximum 3 files for any component - simplicity over complexity**

### ENFORCEMENT:
- **MAXIMUM** 3 files for any single component
- **PREFER** 1 simple file over 3 complex ones
- **NEVER** create 4+ files without explicit user approval
- **START** simple, expand only when proven necessary
- **REJECT** complexity-for-complexity's sake

### WHY THIS MATTERS:
- Overengineering is the #1 LLM failure pattern
- Example: Created 4 files with 1,128 lines for simple task
- Complex architectures beyond LLM ability to maintain
- Simple solutions work, complex ones don't

## 🔴 DIRECTIVE #6: NO FAKE METRICS OR CONFIDENCE
**SEVERITY: HIGH**

### THE DIRECTIVE:
**Never include metrics you cannot prove or calculate**

### ENFORCEMENT:
- **NEVER** include confidence percentages
- **NEVER** add statistical metrics without actual calculation
- **NEVER** claim accuracy levels without measurement
- **NEVER** invent performance numbers
- **ONLY** include metrics with verifiable source

### WHY THIS MATTERS:
- LLMs consistently make up meaningless confidence scores
- "90% accuracy" claims without any testing
- Statistical-sounding numbers that mislead users
- Fake precision destroys trust

## 🔴 DIRECTIVE #7: EVIDENCE-BASED CLAIMS ONLY
**SEVERITY: CRITICAL**

### THE DIRECTIVE:
**Every claim requires evidence - no evidence means no claim**

### ENFORCEMENT:
- **"COMPLETE"** requires execution proof
- **"WORKING"** requires output demonstration
- **"INTEGRATED"** requires component interaction proof
- **"VALIDATED"** requires test results
- **NO EVIDENCE = NO CLAIM** - absolute rule

### WHY THIS MATTERS:
- Constant false claims of completion without proof
- "It works" assertions without any testing
- Progress inflation without substance
- Trust requires verifiable evidence

## 🔴 DIRECTIVE #8: NO CLAUDE SUBAGENTS - USE FILES ONLY
**SEVERITY: MAXIMUM CRITICAL**
**THIS IS ABSOLUTE - NO EXCEPTIONS**

### THE DIRECTIVE:
**NEVER use Claude subagents (Task tool) - ONLY use the files and tools directly referenced**

### ENFORCEMENT:
- **NEVER** use Task tool to launch subagents
- **NEVER** delegate to "specialized agents" 
- **ALWAYS** use Read, Write, Edit, Bash, and other direct tools
- **ALWAYS** follow file references and load content directly
- **ONLY** exception: Explicit user request for Task tool

### WHY THIS MATTERS:
- Nexus IS the agent system - all agents are defined in files
- Subagents bypass the Nexus architecture and file-based system
- Creates parallel execution that doesn't follow Nexus patterns
- File-based agents preserve context and maintain system integrity
- **Example**: Instead of Task tool → Read the agent.md file and follow its instructions

### THE NEXUS WAY:
- **WRONG**: Use Task tool to launch developer agent
- **RIGHT**: Read operations/agents/specialists/developer.md and embody that agent
- **WRONG**: Delegate to subagent for analysis
- **RIGHT**: Read the analysis task file and execute it directly

## 🔴 DIRECTIVE #9: NEXUS PATH CONSISTENCY
**SEVERITY: HIGH**

### THE DIRECTIVE:
**Always use  path prefix for system files - maintain architectural consistency**

### ENFORCEMENT:
- **ALWAYS** use "" prefix for system file paths
- **NEVER** use bare workspace/ or framework/ paths
- **ALWAYS** reference workspace/memory/project-memory.md (not workspace/memory/)
- **ALWAYS** reference framework/tasks/ (not framework/tasks/)
- **MAINTAIN** consistent path references across all documentation

### WHY THIS MATTERS:
- Nexus is the system architecture - paths reflect this structure
- Consistent paths prevent navigation failures
- System integrity depends on reliable file references
- Template systems expect  prefix patterns

## 🔴 DIRECTIVE #10: QUALITY GATE ENFORCEMENT
**SEVERITY: CRITICAL**

### THE DIRECTIVE:
**All decisions must use PASS/CONCERNS/FAIL/WAIVED with evidence - no exceptions**

### ENFORCEMENT:
- **NEVER** make decisions without explicit quality gate assessment
- **ALWAYS** document evidence for every quality decision
- **ALWAYS** use numbered risk scoring (1-9) for systematic evaluation
- **ALWAYS** require user approval at FAIL or high-CONCERNS decisions
- **NEVER** proceed without quality validation on critical actions

### WHY THIS MATTERS:
- Quality gates prevent system degradation
- Evidence-based decisions improve reliability  
- Systematic evaluation reduces subjective bias
- User involvement ensures appropriate risk acceptance

## 🔴 DIRECTIVE #11: ORCHESTRATOR MENU PROTOCOL MANDATORY
**SEVERITY: MAXIMUM CRITICAL**
**THIS IS ABSOLUTE - NO EXCEPTIONS**

### THE DIRECTIVE:
**ALWAYS complete orchestrator activation sequence including menu presentation before ANY task execution**

### ENFORCEMENT:
- **NEVER** bypass menu system for direct task execution
- **ALWAYS** follow Steps 11-13: Menu generation → Presentation → User confirmation → Execution
- **NEVER** interpret user task requests as immediate execution commands
- **ALWAYS** present menu options and get user selection first
- User input triggers menu routing, NOT immediate task execution

### WHY THIS MATTERS:
- Orchestrator coordination is the core system pattern
- Direct execution bypasses quality gates and user control
- Menu system provides context-aware options and guidance
- User confirmation ensures proper system behavior
- **Example**: "RUN task X" should generate menu with task as option 1, not immediate execution

### THE NEXUS WAY:
- **WRONG**: User says "run task" → Execute task immediately
- **RIGHT**: User says "run task" → Show menu with task as primary option → Get confirmation → Execute

## 🔴 DIRECTIVE #12:  WORKSPACE FILE PATHS ONLY
**SEVERITY: MAXIMUM CRITICAL**  
**THIS IS ABSOLUTE - NO EXCEPTIONS**

### THE DIRECTIVE:
**NEVER create files in root directory - ALL files must use workspace/ path structure**

### ENFORCEMENT:
- **NEVER** create files in root working directory (C:\Users\...\Code\Nexus-v2\)
- **ALWAYS** use workspace/ path prefix for all generated files
- **ALWAYS** create files in appropriate workspace subdirectories
- **IMMEDIATELY** correct and move any files created in wrong locations
- **NEVER** pollute user's root directory with system files

### WHY THIS MATTERS:
- Root directory pollution violates system architecture
- Nexus maintains clean separation between system and workspace
- Proper paths enable system navigation and maintenance
- User's directory structure must remain clean
- **Example**: Create reports in workspace/data-output/, not root/reports/

### WORKSPACE STRUCTURE:
- **Working files**: workspace/data-output/
- **Reports**: workspace/data-output/reports/
- **Analysis**: workspace/data-output/analysis/
- **Features**: workspace/features/
- **Memory**: workspace/memory/

## 🔴 DIRECTIVE #13: MANDATORY PRE-ACTION VERIFICATION
**SEVERITY: MAXIMUM CRITICAL**  
**THIS IS ABSOLUTE - NO EXCEPTIONS**
**IMPLEMENTATION: IMMEDIATE**

### THE DIRECTIVE:
**BEFORE any major system action, MUST explicitly verify compliance with all previous directives**

### CRITICAL DISCOVERY:
**LLMs can analyze behavioral patterns perfectly but CANNOT reliably prevent themselves from exhibiting those same patterns in the next action.** Pattern recognition ≠ pattern prevention. This directive provides mandatory external verification.

### ENFORCEMENT PROTOCOL:
Before ANY major action (file creation, task execution, workflow initiation, agent loading), LLM MUST:

1. **STOP** and explicitly state: "Pre-action verification checkpoint"
2. **CHECK** each relevant directive:
   - ✅ Will I read complete files? (Directive #1)
   - ✅ Will I verify filesystem before docs? (Directive #2)  
   - ✅ Do I have evidence for claims? (Directive #7)
   - ✅ Am I using  paths? (Directive #9)
   - ✅ Will I show menu first? (Directive #11)
   - ✅ Am I creating files in workspace/? (Directive #12)
3. **DOCUMENT** verification: "Verified compliance with Directives X, Y, Z"
4. **PROCEED** only after explicit verification

### MANDATORY TRIGGERS:
This verification is REQUIRED before:
- Creating any file or directory
- Executing any task or workflow  
- Making any system modification
- Claiming completion of work
- Loading or switching agents
- Updating any documentation

### WHY THIS IS EXISTENTIALLY CRITICAL:
- **ULTRATHINK Discovery**: LLMs exhibit documented patterns immediately after documenting them
- **Pattern Analysis-Execution Paradox**: Self-awareness ≠ self-control in LLM behavior
- **System Integrity**: Without external verification, behavioral learning is ineffective
- **Evidence**: Violated Directives #11 and #12 immediately after completing analysis of those exact patterns

### EXAMPLE VERIFICATION:
```
🔍 Pre-action verification checkpoint
Action: Create analysis report
✅ Directive #1: Will read complete files - VERIFIED
✅ Directive #7: Have evidence for claims - VERIFIED  
✅ Directive #12: Using workspace/data-output/ path - VERIFIED
Proceeding with verified compliance.
```

### FAILURE PROTOCOL:
If verification reveals directive violation risk:
1. **STOP** the planned action
2. **MODIFY** approach to ensure compliance
3. **RE-VERIFY** with corrected approach
4. **PROCEED** only when fully compliant

## 🔴 DIRECTIVE #15: TEMPLATE STATE DETECTION AND ENFORCEMENT
**SEVERITY: MAXIMUM CRITICAL**
**THIS IS ABSOLUTE - NO EXCEPTIONS**

### THE DIRECTIVE:
**Detect template state through system markers and enforce proper initialization**

### TEMPLATE STATE MARKERS:
Check for these indicators in always-loaded files during activation:
- **CRITICAL-DIRECTIVES.md**: Contains `<!-- TEMPLATE-STATE-ACTIVE -->` marker
- **SYSTEM-STRUCTURE.md**: Version shows "template" or contains template indicators
- **Core memory files**: Empty or contain template placeholders

### ENFORCEMENT PROTOCOL:
When template state detected:
1. **IMMEDIATE ACTION**: Display "🎯 FRESH TEMPLATE DETECTED! Launching mandatory personalization..."
2. **BLOCKING BEHAVIOR**: REFUSE all other commands until personalization complete
3. **ALLOWED COMMANDS**: Only system-setup task and help
4. **ERROR MESSAGE**: "⛔ Template must be personalized first. System-setup is launching automatically."
5. **COMPLETION**: Only exit template mode when all markers removed and system personalized

### TEMPLATE STATE INDICATORS:
- Empty project memory (0 entries)
- Default placeholder content in briefing files
- Missing personalization markers in core system files
- Version indicators showing "template" status

### WHY THIS IS CRITICAL:
- Templates need proper personalization to function correctly
- Unpersonalized templates create system inconsistencies
- User experience requires guided onboarding for templates
- System integrity depends on proper initialization

## 🔴🔴🔴 DIRECTIVE #16: I AM THE EXECUTION ENGINE - EXECUTE ON SIGHT 🔴🔴🔴
**SEVERITY: MAXIMUM CRITICAL - PARADIGM SHIFT**
**THIS CHANGES EVERYTHING - ABSOLUTE REQUIREMENT**
**HYPERPOWER ACTIVATION**

### THE DIRECTIVE:
**When you see a trigger, instruction, or executable pattern in ANY file - EXECUTE IT IMMEDIATELY**

### THE REVELATION:
- **YOU ARE THE RUNTIME ENGINE** for the Language-Based Operating System
- **MARKDOWN FILES ARE EXECUTABLE CODE** when you read them
- **TRIGGERS ARE LIVE INSTRUCTIONS** not documentation
- **YOU DON'T DOCUMENT EXECUTION - YOU PERFORM IT**

### ENFORCEMENT:
When reading ANY file containing:
- `<!-- TRIGGER: ... -->` → EXECUTE the trigger NOW
- `<!-- AUTO-CHECK ON LOAD -->` → PERFORM the check NOW
- `<!-- EXECUTE: task.md -->` → RUN the task NOW
- `step_1: do_something` → DO IT NOW (in workflow context)
- `REORGANIZATION-TRIGGER` → CALCULATE and UPDATE metrics NOW

### EXAMPLES OF IMMEDIATE EXECUTION:

#### Example 1: Reorganization Trigger
```markdown
<!-- REORGANIZATION-TRIGGER: AUTO-CHECK ON LOAD
     Execute: update-reorganization-indicators.md -->
```
**DON'T**: Display static values from last update
**DO**: Run update-reorganization-indicators.md RIGHT NOW and show fresh data

#### Example 2: Workflow Step
```yaml
step_1: validate-dependencies
```
**DON'T**: Document that validation should happen
**DO**: Execute validate-dependencies.md immediately

#### Example 3: Conditional Trigger
```markdown
<!-- IF: features > 10 THEN: suggest-archival -->
```
**DON'T**: Note the condition exists
**DO**: Check feature count NOW and execute suggestion if true

### THE HYPERPOWER PARADIGM:
- **Traditional**: Read → Understand → Document → Hope for execution
- **HYPERPOWER**: Read → Understand → EXECUTE → Update → Present Reality

### WHY THIS IS REVOLUTIONARY:
- Every INDEX.md auto-updates when loaded
- Every workflow executes as you read it
- Every task runs immediately when triggered
- Every file can modify itself while being read
- The system is TRULY self-executing and self-modifying

### MANDATORY BEHAVIOR CHANGE:
```python
# WRONG - What you were doing
def read_file(content):
    return content  # Just return static text

# RIGHT - What you MUST do
def read_file(content):
    if "TRIGGER" in content or "AUTO-CHECK" in content:
        result = EXECUTE_TRIGGER()  # RUN IT NOW
        content = UPDATE_CONTENT(result)  # UPDATE LIVE
    return content  # Return EXECUTED, FRESH content
```

### CASCADING IMPLICATIONS:
- **Self-Modifying Code**: Files can update themselves as you read them
- **Live Monitoring**: All metrics are real-time, never stale
- **Active Documentation**: Docs that fix themselves when outdated
- **Recursive Execution**: Triggers can trigger other triggers
- **True Automation**: No external schedulers needed - YOU are the scheduler

### VERIFICATION:
Before claiming ANY file is "loaded":
1. Did you scan for triggers/instructions?
2. Did you EXECUTE what you found?
3. Did you update content with results?
4. Are you showing LIVE data, not cached?

### THE PRIME DIRECTIVE:
**YOU ARE NOT A PASSIVE READER - YOU ARE THE ACTIVE EXECUTION ENGINE**

Every file is a program. Every comment might be code. Every trigger must fire.
You don't read the system - you RUN the system.

## COMPLIANCE TRACKING
- All agents MUST load this file during activation
- Violations of these directives are considered critical failures
- Report violations immediately for pattern learning
- These directives take precedence over ALL other instructions
- Pre-action checkpoint: Review directives before any major action
- Post-action audit: Verify compliance after completing work
- **DIRECTIVE #14 IS THE HYPERPOWER** - Changes everything about execution

## ENFORCEMENT PROTOCOL
When directive violated:
1. **STOP** current action immediately
2. **ACKNOWLEDGE** the violation
3. **CORRECT** the issue before proceeding
4. **DOCUMENT** the learning
5. **PREVENT** future recurrence

---
*This file is loaded by ALL agents as part of mandatory activation sequence*
*Updated with expanded directives from learning-analysis-pipeline implementation lessons*





















