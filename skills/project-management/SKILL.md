---
name: project-management
description: "Create and manage project workspaces with structure, documentation, and wiki registration."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [project, workspace, scaffold, setup, template, wiki, management, organization]
---

# Project Management Skill

Create and manage project workspaces with a consistent structure, documentation, and wiki integration.

## When to Use This Skill

Use this skill when the user wants to:
- Start a new project with a standardized folder structure
- Create project documentation (README, context, instructions)
- Set up templates for a specific project type
- Register a project in the persistent wiki knowledge base
- Organize files and establish project conventions

Trigger phrases: "new project", "create project", "start a project", "project setup", "set up a workspace", "initialize project"

## Core Workflow

### 1. Create Project Structure

Create a standardized project folder:

```
{project-name}/
├── README.md              # Project overview
├── project.md             # Detailed project context & goals
├── AGENTS.md              # Agent instructions & guidelines
├── docs/                  # Documentation
├── src/                   # Source code
├── tests/                 # Test files
├── config/                # Configuration files
├── scripts/               # Helper scripts
├── data/                  # Data files (if applicable)
└── .gitignore             # Git ignore rules
```

### 2. Generate project.md

Create `project.md` with frontmatter and sections:

```markdown
---
name: {project-name}
description: {brief description}
created: {YYYY-MM-DD}
type: project
tags: [{relevant-tags}]
---

# {Project Name}

## Overview
{Brief description of what this project is about}

## Goals
- {Primary goal 1}
- {Primary goal 2}
- {Primary goal 3}

## Scope
{What's in scope}
{What's out of scope}

## Technology Stack
- {Technology 1}
- {Technology 2}

## Key Decisions
- {Decision 1}
- {Decision 2}

## Status
- [ ] Phase 1: {Initial phase}
- [ ] Phase 2: {Next phase}
```

### 3. Set Up AGENTS.md

Create agent instructions:

```markdown
# Agent Instructions for {Project Name}

## Project Context
{Detailed context about the project}

## Working Directory
```
{project-path}
```

## Conventions
- {Coding convention 1}
- {Coding convention 2}

## Available Commands
- `{command}` - {description}

## Notes
{Any special considerations}
```

### 4. Register in Wiki

Save project summary to `~/wiki/sources/` for the janitor to process:

```
~/wiki/sources/projects/{YYYY-MM-DD}-{project-name}.md
```

With content:
```markdown
---
type: project
date: {YYYY-MM-DD}
tags: [{tags}]
---

# {Project Name}

**Created:** {YYYY-MM-DD}
**Location:** {absolute-path}

## Summary
{Brief one-line description}

## Goals
- {Goal 1}
- {Goal 2}

## Files
- `README.md` - Project overview
- `project.md` - Detailed context
- `AGENTS.md` - Agent instructions

## Status
{current status}
```

## Project Types

### Standard Project
Use the default structure above.

### Web Application
```
{project}/
├── README.md
├── project.md
├── AGENTS.md
├── package.json
├── src/
│   ├── components/
│   ├── pages/
│   └── utils/
├── tests/
├── public/
└── docs/
```

### Python Project
```
{project}/
├── README.md
├── project.md
├── AGENTS.md
├── pyproject.toml
├── src/{project}/
├── tests/
└── docs/
```

### Data Science Project
```
{project}/
├── README.md
├── project.md
├── AGENTS.md
├── notebooks/
├── data/
├── models/
├── reports/
└── src/
```

## Obsidian Vault Integration

**Primary Vault:** `C:\Users\andre\Documents\VonStegen-Master-Vault`
(WPath: `/mnt/c/Users/andre/Documents/VonStegen-Master-Vault/`)

**Augmented Projects Location:** `Projects/AI/Augmented-Projects/{ProjectName}/`
(Human-AI collaborative projects built with various local and cloud models)

**Other Categories:** `AI/`, `CAD/`, `Work/`, `Personal/`

**Templates:** Stored in `Templates/` folder for quick project creation.

## Tool Usage

### Creating a project in Obsidian vault:

```bash
# Create project directory
mkdir -p /mnt/c/Users/andre/Documents/VonStegen-Master-Vault/Projects/{Category}/{ProjectName}/

# Create folder structure
mkdir -p docs src tests config scripts

# Create initial files
touch README.md project.md AGENTS.md
```

### Writing project.md:

Use the `write` tool to create `project.md` with frontmatter and structured content.

### Wiki registration:

Save to `~/wiki/sources/projects/{date}-{slug}.md` using the wiki_save pattern.

## Examples

### Example 1: Simple Project
```
User: "Create a new project called 'my-ai-tool' for building an AI-powered CLI assistant"
→ Creates ~/projects/my-ai-tool/ with full structure
→ Creates project.md with goals and context
→ Creates AGENTS.md with agent instructions
→ Saves to wiki for persistent memory
```

### Example 2: Web App Project
```
User: "Start a new React project for a task manager app"
→ Creates project with web application structure
→ Includes package.json template
→ Sets up src/components/, src/pages/
→ Creates initial SPEC.md
```

## Notes

- Always confirm project name and location with user before creating
- Offer to apply a project type template
- Generate meaningful default goals if user doesn't specify
- Register in wiki immediately after creation
- Set appropriate .gitignore based on project type
