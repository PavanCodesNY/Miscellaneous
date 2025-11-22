---
name: Documentation Master
description: Scrapes any documentation URL and creates a comprehensive Skills.md file with all key concepts, APIs, examples, and best practices for mastering that documentation
version: 1.0.0
dependencies: python>=3.8
---

# Documentation Master Skill

## Overview
This Skill takes any documentation URL, scrapes the complete content, and generates a comprehensive Skills.md file formatted correctly for Amp. Use this when you need to convert external documentation into a reusable Amp Skill.

Amp should use this Skill when the user provides a documentation URL and asks to create a Skills.md file or "master" that documentation.

## When to Apply
- User provides a documentation URL
- User asks to "create a skill from" a link
- User wants to convert documentation into Skills.md format
- User says "scrape this and make a skill file"

## Process

### Step 1: Fetch the Documentation
Use `read_web_page` tool to get full content:
```
read_web_page(url=documentation_url)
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
[Brief explanation of what this documentation teaches and when Amp should use this skill]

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
Use `create_file` tool to write to workspace:
```
create_file(path=/Users/pavankumar/Developer/my-skills/.amp/skills/[skill-name].md, content=generated_content)
```

## Implementation Example

**User input**: "Create a Skills.md for https://docs.example.com/api"

**Amp actions**:
1. Use `read_web_page` to retrieve full page content
2. Parse HTML/markdown into sections
3. Extract code blocks, definitions, examples
4. Format everything into Skills.md structure with YAML frontmatter
5. Write to `.amp/skills/` directory using `create_file`
6. Confirm skill is ready to use

## Best Practices for Generated Skills

- **Clear descriptions**: Make the description field specific about when to use it
- **Focused scope**: One documentation source = one skill
- **Rich examples**: Include actual code that works
- **Proper formatting**: Use correct markdown and code blocks
- **YAML frontmatter**: Always include name and description metadata
- **Practical organization**: Group related concepts together

## Notes

- The generated skill should be immediately usable by Amp
- Include enough detail that Amp can answer questions without revisiting original docs
- Extract ALL code examples verbatim
- Preserve important warnings and notes from source documentation
- Keep the description field under 200 characters
- Make the name field descriptive but under 64 characters
- Save skills to `.amp/skills/` for auto-discovery

## Amp Tools Reference

- **read_web_page**: Fetch and read web documentation
- **create_file**: Write generated skill files to disk
- **Grep/finder**: Search codebase after skill creation
