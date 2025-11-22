---
name: Documentation Master
description: Scrapes any documentation URL and creates a comprehensive Skills.md file with all key concepts, APIs, examples, and best practices for mastering that documentation
version: 1.0.0
dependencies: python>=3.8
---

# Documentation Master Skill

## Overview
This Skill takes any documentation URL, scrapes the complete content, and generates a comprehensive Skills.md file formatted correctly for Claude. Use this when you need to convert external documentation into a reusable Claude Skill.

Claude should use this Skill when the user provides a documentation URL and asks to create a Skills.md file or "master" that documentation.

## When to Apply
- User provides a documentation URL
- User asks to "create a skill from" a link
- User wants to convert documentation into Skills.md format
- User says "scrape this and make a skill file"

## Process

### Step 1: Fetch the Documentation
```python
# Use web_fetch tool to get full content
content = web_fetch(url)
```

### Step 2: Parse and Extract
Extract from the documentation:
- **Title and purpose**: Main topic/library name
- **Core concepts**: Key terminology and ideas
- **API Reference**: Functions, methods, classes, parameters
- **Code examples**: Working code snippets
- **Best practices**: Recommended patterns
- **Common issues**: Troubleshooting tips
- **Prerequisites**: Required knowledge/setup

### Step 3: Generate Skills.md Structure

Create file with this exact format:

```markdown
---
name: [Documentation Name]
description: [Clear description of what this documentation covers and when to use it - 200 chars max]
version: 1.0.0
---

# [Documentation Name] Skill

## Overview
[Brief explanation of what this documentation teaches and when Claude should use this skill]

## Core Concepts

### Concept 1
- Definition and explanation
- Why it matters
- Key properties

### Concept 2
[Continue for all major concepts]

## API Reference

### Function/Method Name
**Purpose**: What it does

**Parameters**:
- `param1` (type): Description
- `param2` (type): Description

**Returns**: Return type and description

**Example**:
```language
code example here
```

## Best Practices

1. **Practice Name**: Explanation of why and how
2. **Practice Name**: Explanation of why and how

## Common Patterns

### Pattern 1: [Name]
```language
example code showing the pattern
```
Explanation of when and why to use this pattern.

## Troubleshooting

### Issue: [Problem Description]
**Solution**: How to fix it

### Issue: [Problem Description]
**Solution**: How to fix it

## Quick Reference
Cheat sheet of most common operations:
- Operation 1: `code`
- Operation 2: `code`

## Resources
- Original Documentation: [URL]
```

### Step 4: Save Output
Always save to: `/mnt/user-data/outputs/SKILL.md`

## Implementation Example

**User input**: "Create a Skills.md for https://docs.example.com/api"

**Claude actions**:
1. Use `web_fetch` to retrieve full page content
2. Parse HTML/markdown into sections
3. Extract code blocks, definitions, examples
4. Format everything into Skills.md structure with YAML frontmatter
5. Write to `/mnt/user-data/outputs/SKILL.md`
6. Provide download link

## Best Practices for Generated Skills

- **Clear descriptions**: Make the description field specific about when to use it
- **Focused scope**: One documentation source = one skill
- **Rich examples**: Include actual code that works
- **Proper formatting**: Use correct markdown and code blocks
- **YAML frontmatter**: Always include name and description metadata
- **Practical organization**: Group related concepts together

## Notes

- The generated skill should be immediately usable by Claude
- Include enough detail that Claude can answer questions without revisiting original docs
- Extract ALL code examples verbatim
- Preserve important warnings and notes from source documentation
- Keep the description field under 200 characters
- Make the name field descriptive but under 64 characters

## Output Format Requirements

✅ **Required in every generated Skills.md:**
- YAML frontmatter with name and description
- Overview section explaining when to use
- Clear section headers
- Code examples in proper markdown code blocks
- Link back to original documentation

❌ **Avoid:**
- Missing YAML frontmatter
- Vague descriptions
- Incomplete code examples
- Broken markdown formatting
- Over 200 chars in description field