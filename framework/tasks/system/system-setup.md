# System Setup Task

## Task Definition
**Task Name**: system-setup  
**Purpose**: Interactive onboarding for fresh Nexus installations  
**Scope**: Complete system configuration from template state to personalized automation framework  

## Execution Context
This task should be executed when:
- Project brief contains "Status: TEMPLATE - Setup Required"
- User runs `*task system-setup` command
- Fresh Nexus template clone needs configuration

## Interactive Setup Flow

### Phase 1: Welcome and Context Gathering

1. **Welcome Message**
   ```
   🎯 Welcome to Nexus System Setup!
   
   I'll help you configure your personal automation framework.
   This will take about 5-10 minutes and will customize Nexus
   for your specific needs.
   ```

2. **Context Scanning**
   - Check for `briefing/context/` folder
   - If found: "I found existing documentation - I'll incorporate this into your setup"
   - If not found: "No problem - I'll gather information through questions"

3. **Existing Documentation Analysis**
   - Scan any files in `briefing/context/`
   - Extract project names, goals, technologies mentioned
   - Identify automation opportunities
   - Note: Keep this simple - just basic text scanning

### Phase 2: Interactive Requirements Gathering

Ask these key questions (customize based on context found):

1. **Project Purpose**
   ```
   What's the main project or work you want to automate?
   Examples: 
   - "Content creation workflow"
   - "Development project management" 
   - "Personal task automation"
   - "Business process optimization"
   
   Your answer: [Wait for user input]
   ```

2. **Current Challenges**
   ```
   What repetitive tasks or challenges do you face that you'd like to automate?
   Examples:
   - "Manual deployment processes"
   - "Content publishing workflow"
   - "Project status reporting"
   - "File organization and cleanup"
   
   Your answer: [Wait for user input]
   ```

3. **Success Vision**
   ```
   In 3 months, what would success look like with your Nexus system?
   Examples:
   - "Deploy projects with one command"
   - "Automated weekly reports"
   - "Streamlined content creation"
   - "Organized project tracking"
   
   Your answer: [Wait for user input]
   ```

### Phase 3: Project Brief Generation

1. **Generate Personalized Project Brief**
   - Create new `briefing/project-brief.md` file
   - Include user's responses
   - Add discovered context from scanned files
   - Follow project brief template structure
   - Replace the template file

2. **Initialize Project Memory**
   - Update `workspace/memory/project-memory.md`
   - Add initial project context
   - Record setup completion milestone
   - Initialize pattern tracking

### Phase 4: System Tour and Documentation

1. **Create Beginner Guide**
   - Generate `framework/system-documentation/beginner-guide.md`
   - Customize for user's specific goals
   - Include relevant workflow examples
   - Add success criteria based on user input

2. **Update System Documentation**
   - Ensure all indices are current
   - Update system architecture with user context
   - Record configuration in appropriate files

### Phase 5: Completion and Next Steps

1. **Completion Message**
   ```
   🎉 Nexus Setup Complete!
   
   Your system is now configured for: [User's project purpose]
   
   Next steps:
   1. Read your personalized beginner guide: *read framework/system-documentation/beginner-guide.md
   2. Start your first automation: *workflow design-new-feature
   3. Learn the system: *explain [any topic]
   
   Your personalized project brief is now at: briefing/project-brief.md
   ```

2. **System State Update**
   - Mark setup as complete in project memory
   - Update feature registry if needed
   - Ensure system is ready for normal operation

## Implementation Templates

### Generated Project Brief Structure
```markdown
# [User's Project Name]

**Status**: Configured  
**Setup Date**: [Current date]  
**Purpose**: [User's stated purpose]

## Project Overview
[Based on user responses and scanned context]

## Success Criteria
[User's vision + discovered automation opportunities]

## Current Challenges to Solve
[User's stated challenges]

## Next Steps
1. Begin first feature: *workflow design-new-feature
2. Learn core workflows with beginner guide
3. Set up regular system maintenance

---
*Personalized for your automation goals*
```

### Beginner Guide Generation
- Focus on workflows relevant to user's goals
- Include examples based on their project type
- Customize success metrics to their vision
- Add troubleshooting for their domain

## Error Handling

### Common Issues
1. **No user responses**: Use generic templates but note setup is incomplete
2. **Context scanning fails**: Continue with interview-only approach
3. **File creation errors**: Show clear error messages and fallback steps
4. **User exits early**: Save partial progress and allow resume

### Recovery Options
- Always preserve any gathered information
- Allow task to be re-run if needed
- Provide manual setup instructions as fallback

## Quality Gates

### Completion Criteria
- [ ] Project brief replaced with personalized version
- [ ] Project memory initialized with user context  
- [ ] Beginner guide created with relevant examples
- [ ] System ready for normal automation workflows
- [ ] User knows next steps

### Validation
- Project brief no longer contains "TEMPLATE" status
- User can successfully run basic Nexus commands
- System responds to user's domain/project context

## Integration Points

### Memory System
- Record setup completion in project-memory.md
- Initialize pattern tracking for user's domain
- Set up success metrics based on user goals

### Documentation System
- Generate contextual beginner-guide.md
- Update any domain-specific examples
- Ensure workflow documentation matches user needs

---

**Task Status**: Ready for execution  
**Complexity**: Medium (interactive with file generation)  
**Expected Duration**: 5-10 minutes user interaction + 2-3 minutes processing