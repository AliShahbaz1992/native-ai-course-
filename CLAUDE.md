# Native AI Course

> **See [AGENTS.md](AGENTS.md) for universal project guidelines that apply to all AI agents.**
> This file contains Claude-specific configuration and skills.

## Project Overview

Educational project for learning AI-native development patterns, specifically focused on creating and chaining Claude Code skills. This project accompanies Lesson 04 of Chapter 5 in the AI Native Development book.

## Directory Structure

```
Native AI Course/
├── AGENTS.md                    # Universal AI agent guidelines
├── CLAUDE.md                    # Claude-specific config (this file)
├── middleware/
│   └── auth.py                  # Authentication logic (single source of truth)
├── database/
│   ├── migrations/              # Schema changes (timestamped: YYYYMMDD_HHMMSS_description.py)
│   ├── models/                  # ORM models / schema definitions
│   ├── seeds/                   # Test/dev seed data
│   └── connection.py            # DB connection configuration
├── study-notes/                 # Skill: Generate structured study notes
│   └── SKILL.md
├── flashcards/                  # Skill: Create spaced repetition flashcards
│   └── SKILL.md
├── quiz/                        # Skill: Generate assessment quizzes
│   └── SKILL.md
└── support-skill-creator/       # Meta-skill: Creates customer support skills
    ├── SKILL.md
    └── references/
        ├── ticket-classifier-template.md
        ├── response-generator-template.md
        ├── escalation-detector-template.md
        └── satisfaction-tracker-template.md
```

## Available Skills

### Learning Skills (Chain Together)

| Skill | Purpose | Input | Output |
|-------|---------|-------|--------|
| `study-notes` | Generate structured notes | Topic name | 5-7 sections with definitions, key points, examples |
| `flashcards` | Create review cards | Study notes or topic | 5 cards (2 easy, 2 medium, 1 hard) |
| `quiz` | Generate assessments | Study notes | 5 questions (2 MC, 2 short, 1 essay) + answer key |

**Recommended flow:** `study-notes` → feeds both `flashcards` AND `quiz` (parallel)

### Meta-Skills

| Skill | Purpose |
|-------|---------|
| `support-skill-creator` | Generates customer support skills (ticket-classifier, response-generator, escalation-detector, satisfaction-tracker) |

## Skill Development Conventions

### Creating New Skills

1. Use `init_skill.py` from skill-creator to scaffold
2. Keep SKILL.md under 500 lines
3. Use `references/` for detailed templates (progressive disclosure)
4. Delete unused `scripts/`, `references/`, `assets/` folders
5. Package with `package_skill.py` before distribution

### SKILL.md Structure

```yaml
---
name: skill-name
description: What it does AND when to use it (triggers)
---
```

- Frontmatter: `name` and `description` only
- Body: Workflow steps, output format, best practices
- No README.md or auxiliary documentation files

### Naming Conventions

- Skill folders: `kebab-case`
- Skill names: `kebab-case`
- Reference files: `kebab-case.md`

## Authentication Pattern

**All authentication is handled internally — no third-party auth libraries (company policy).**

### Core Files

- `middleware/auth.py` — Single source of truth for all auth logic

### Decorators

```python
from middleware.auth import require_auth, require_admin

@require_auth          # User must be logged in
def get_profile(): ...

@require_admin         # User must have admin role
def delete_user(): ...
```

### Token Storage

- JWT tokens stored in **httpOnly cookies** (not localStorage)
- Never expose tokens to JavaScript
- Cookies set with `Secure` and `SameSite=Strict` flags

### Rules

| Do | Don't |
|----|-------|
| Use `@require_auth` / `@require_admin` decorators | Import third-party auth (Auth0, Firebase Auth, etc.) |
| Route all auth through `middleware/auth.py` | Store tokens in localStorage or sessionStorage |
| Use httpOnly cookies for JWT | Create new auth patterns outside middleware |

## Database Conventions

### File Organization

| Folder | Purpose | Naming |
|--------|---------|--------|
| `database/migrations/` | Schema changes | `YYYYMMDD_HHMMSS_description.py` |
| `database/models/` | ORM model classes | `snake_case.py` (e.g., `user.py`, `order_item.py`) |
| `database/seeds/` | Dev/test data | `seed_<table>.py` |
| `database/connection.py` | DB config | Single file |

### Migration Rules

```python
# Migration filename: 20240115_143022_add_users_table.py

def up():
    """Apply the migration."""
    pass

def down():
    """Reverse the migration."""
    pass
```

- Always include `up()` and `down()` functions
- One logical change per migration
- Never edit migrations that have been run in production
- Test `down()` before committing

### Model Conventions

```python
# database/models/user.py
class User:
    __tablename__ = 'users'  # Plural table names

    id: int                  # Always have id primary key
    created_at: datetime     # Always track creation
    updated_at: datetime     # Always track updates
```

## MCP Servers

External capabilities available via Model Context Protocol.

### Setup Commands

```bash
# Playwright MCP - Browse the web, fill forms, take screenshots
claude mcp add --transport stdio playwright npx @playwright/mcp@latest

# Context7 MCP - Fetch up-to-date library documentation
claude mcp add --transport stdio context7 npx @upstash/context7-mcp
```

### Available Tools

| MCP Server | Capabilities |
|------------|--------------|
| **playwright** | Navigate URLs, click elements, fill forms, screenshots, extract data |
| **context7** | Fetch current docs for libraries (React, Next.js, etc.), code examples |

### When to Use

- **playwright**: Web scraping, UI testing, form automation, visual verification
- **context7**: Getting accurate API docs, avoiding outdated patterns, library migration

## Commands

```bash
# Initialize new skill
python3 /path/to/skill-creator/scripts/init_skill.py <skill-name> --path .

# Package skill for distribution
python3 /path/to/skill-creator/scripts/package_skill.py <skill-folder>

# Validate skill
python3 /path/to/skill-creator/scripts/quick_validate.py <skill-folder>
```

## Do's and Don'ts

### Do
- Test skill chains with real content before finalizing
- Include output format examples in SKILL.md
- Map outputs to inputs when skills chain together
- Use tables for quick reference in skills

### Don't
- Create README.md or CHANGELOG.md in skills
- Nest references more than one level deep
- Include time estimates in skill workflows
- Add features beyond what's explicitly needed

## Related Resources

- Skills Lab: `/Users/apple/Downloads/claude-code-skills-lab-main/`
- Course Reading: [Claude Code Features and Workflows](https://ai-native.panaversity.org/docs/AI-Tool-Landscape/claude-code-features-and-workflows)
