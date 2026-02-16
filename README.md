# 4D v20 Development Skill

This skill provides comprehensive knowledge and documentation for 4D v20 development within Antigravity/Cursor. It includes embedded documentation, syntax guides, and best practices strictly aligned with version 20 (R2+ recommended, base v20 compatible).

## Installation

Install using `skills.sh`:

```bash
npx skills add GH_USER/4d-development-skill-v20 --skill 4d-v20
```

*(Replace `GH_USER` with your GitHub username)*

## Usage

Once installed, the agent will have access to:
- **v20 Language Syntax**: Correct usage of modern 4D (`var`, classes, specialized types).
- **ORDA (v20)**: Handling Entity Selections, optimization, and avoiding legacy commands.
- **Embedded Docs**: Official 4D v20 Markdown documentation searchable locally in `.agent/skills/4d-v20/docs/`.

## Features

- **v20 Strict Mode**: Warns about deprecated v19 features and avoids v20 R6+ or v21 features unless explicitly available in R-releases you confirm using.
- **Reference Guides**: Quick lookup for syntax, types, and error handling.
- **Offline Capable**: All docs are embedded.

## Updating Documentation

To regenerate the embedded documentation from the official repo:

1. Clone https://github.com/4d/docs
2. Copy `versioned_docs/version-20` content into `docs/`
3. Commit changes.
