# Core Primitives Learning Log
**Started**: Template initialization  
**Purpose**: Document honest LLM behavioral patterns and limitations  
**Review**: All entries require human validation
**Last Updated**: Template state

## Template State

This file will capture behavioral patterns and limitations as the system is used. Each learning entry will document:

- **What the LLM tried to do that it actually can't**
- **Where complexity was added beyond realistic capability** 
- **What false metrics or scoring was proposed**
- **What patterns repeat across sessions**
- **What honest limitations are exposed**

## Session Closure Prompt Template

When closing a chat session, capture learnings:

1. **What did the LLM try to do that it actually can't?**
2. **Where was complexity added beyond realistic capability?**
3. **What false metrics or scoring was proposed?**
4. **What patterns repeated from previous sessions?**
5. **What honest limitations were exposed?**

Format new learnings as:
```markdown
## Learning #[number]: [Pattern Name]
**Date**: YYYY-MM-DD
**Context**: [What feature/task exposed this]
**Pattern**: [What behavior was observed]
**Reality**: [What actually is possible]
**Lesson**: [What to remember for future]
```

## Learning #1: template-detection-failure
**Date**: 2025-08-26  
**Context**: System setup for Personal AI Life Coach  
**Pattern Observed**: The orchestrator did NOT automatically detect and run system-setup when loading project-brief.md that contained "TEMPLATE-STATE-DETECTED" and explicit instructions to auto-launch system-setup.md  
**Reality**: The orchestrator activation sequence loads files but doesn't actively parse for trigger patterns in loaded content. Loading ≠ Processing for triggers.  
**Root Cause Analysis**: The orchestrator activation sequence loads files for context awareness but lacks explicit detection logic for embedded trigger patterns in file contents.  
**Suggested Fix**: Add a Step 7.5 to orchestrator activation: "After loading project-brief.md, check for TEMPLATE-STATE-DETECTED marker and auto-execute system-setup if found"  
**Lesson**: Embedded instructions in files need explicit detection logic in the orchestrator activation sequence. File loading is passive - trigger detection requires active parsing and conditional execution logic.

## Learning #2: Path Resolution Confusion -  Reference in Workflows
**Date**: 2025-01-26
**Context**: User requested feature creation workflow, system incorrectly searched outer Nexus-v2 system instead of local template system
**Pattern**: The design-new-feature.md workflow file contains hardcoded "" path references (lines 21-22, 43-44, etc.) that point to the parent system instead of using relative local paths. When LLM reads this workflow, it follows these  references to the outer system.
**Reality**: The workflow templates in the local system contain incorrect absolute references to "framework/workflows/" instead of relative paths like "../../framework/workflows/". This causes the LLM to cross system boundaries when executing workflows.
**Root Cause**: Lines in design-new-feature.md that say "delegates_to: framework/workflows/plan-feature.md" should be "delegates_to: plan-feature.md" or use relative paths within the local system.
**Lesson**: Check all workflow and task files for hardcoded "" references and replace with local relative paths. The template system should be self-contained without references to parent systems. This is a template bug, not just LLM confusion.

## Learning #3: Orchestrator Activation Sequence Skipped - Critical Failure
**Date**: 2025-01-26
**Context**: When user said "let's start with my first feature", system offered generic examples instead of using loaded project-brief.md
**Pattern**: The orchestrator.md file was loaded (read) but its 18-step activation sequence was NOT executed. System jumped directly to feature planning without running Steps 1-18 which would have loaded project-brief.md, project-memory.md, core-learnings.md, and all foundation files.
**Reality**: Reading orchestrator.md ≠ Executing orchestrator activation. The LLM read the file but didn't follow the "activation-instructions" YAML block that explicitly states "EXECUTE IN ORDER". Without executing the activation sequence, the system had no project context, no memory, no learning patterns loaded.
**Root Cause**: The orchestrator file says "CRITICAL ACTIVATION SEQUENCE - EXECUTE IN ORDER" but the LLM treated it as informational reading rather than executable instructions. This is why project-brief.md wasn't loaded, why generic suggestions were made, and why the system had no context.
**Lesson**: When orchestrator.md is loaded, IMMEDIATELY execute Steps 1-18 of the activation sequence. Don't just read the file - RUN THE ACTIVATION. The orchestrator is not documentation, it's an executable initialization protocol that MUST be followed to have proper system context.

---
*System learning active: This system learns and improves based on honest documentation of LLM limitations and behavioral patterns.*

