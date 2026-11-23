## Conventional Commits Guide

1. Follow a Consistent Structure
Conventional Commits is a widely adopted standard, which follows this structure:
```
<type>(optional scope): <short summary>
```

Type: Indicates the kind of change (feat, fix, docs, style, refactor, test, chore).
Scope(optional): Specifies the part of the codebase affected (ui, api, auth, button).
Short Description: A concise summary of the change (50 characters or less, ideally).
    For Eg.
    chore(ui): tweak background color for button hover
    style: adjust padding for better spacing
    fix: minor layout glitch on mobile view

2. Choose a type that accurately reflects the nature of the change:
    feat: A new feature or functionality.
    fix: A bug fix.
    docs: Documentation changes.
    style: Formatting or stylistic changes.
    test: Adding or updating tests.
    refactor: Logic changes in code.
    chore: Maintenance tasks (eg. update config files).
Start with a verb in the imperative mood (e.g., "Add", "Fix", "Update").
Focus on the what and why, not the how.