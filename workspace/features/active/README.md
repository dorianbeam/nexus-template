# Active Features

This directory contains all currently active features being developed.

## Structure
Each feature gets its own directory:
```
active/
└── {feature-name}/
    ├── plan.md         # Feature planning and requirements
    ├── context.md      # Current working context
    ├── progress.md     # Implementation progress tracking
    ├── decisions.md    # Architecture and design decisions
    └── quality.md      # Quality gates and validation
```

## Creating a New Feature
Use: `*feature init [name]` to automatically create the structure

## Feature States
- **planning** - Requirements gathering
- **implementing** - Active development
- **testing** - Quality validation
- **completing** - Final checks