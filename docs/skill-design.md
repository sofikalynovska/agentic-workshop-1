# Skill Design Guide

## Frontmatter

Every skill MUST have YAML frontmatter:

```yaml
---
name: skill-name
description: Clear description of what this skill does and when to use it.
version: 1.0.0
---
```

### Name
- kebab-case: `my-skill-name`
- Matches the directory name
- Descriptive but concise

### Description
- Start with what the skill does
- Include when to use it (trigger conditions)
- Should be a single paragraph

### Version
- Semantic versioning: MAJOR.MINOR.PATCH
- Start at 1.0.0 for new skills
- Bump appropriately on changes

## Content Structure

### Required Sections

1. **Title** (`# Skill Name`) - Human-readable name
2. **Variables** - Input parameters
3. **Instructions** - What to do when the skill is invoked
4. **Report** - Expected output format

### Recommended Sections

5. **Relevant Files** - Files the skill typically works with
6. **Examples** - Usage examples
7. **Footprint and State Management** - If the skill creates persistent artifacts
8. **Integration** - How it connects to other skills

## Variables

Define input parameters clearly:

```markdown
## Variables

- `input`: $1 - Description of the main input (required)
- `option`: $2 - Description of optional parameter (optional, default: value)
- `branch_name`: Current git branch name (auto-detected)
```

## Instructions

Write clear, actionable instructions:

- Start with the goal
- List steps in order
- Be specific about file paths and commands
- Include decision points (if/else)
- Reference other skills when chaining

## Report

Define what the skill outputs:

```json
{
  "result": "description",
  "file_path": "path/to/output",
  "next_command": "/next-skill"
}
```

## Supporting Files

Skills can reference supporting files in their directory:
```
skills/category/my-skill/
├── SKILL.md          # Main skill definition
├── template.md       # Template file
└── examples/         # Example files
```

## Portability Tips

1. Use `$CLAUDE_PROJECT_DIR` for project root references
2. Don't hardcode absolute paths
3. Reference relative paths from project root
4. Mark platform-specific sections clearly
5. Use variables for configurable values
