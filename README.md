# Toolbox

A collection of skills for enhanced productivity.

## Skills

| Skill | Description | Version |
|-------|-------------|---------|
| [cursor](./cursor/) | Cursor CLI agent for AI-pair programming directly from the terminal | 2.0.0 |
| [excalidraw](./excalidraw/) | Create Excalidraw flowcharts and diagrams from natural language | 1.1.0 |
| [lnk](./lnk/) | LinkedIn CLI for posting, reading, searching, and messaging | 1.0.0 |
| [outlook](./outlook/) | Interact with Microsoft Outlook email and calendar via octl CLI | 1.0.0 |

## Installation

### Individual Skills

Add any skill to your Claude Code settings (`~/.claude/settings.json`):

```json
{
  "skills": [
    "https://raw.githubusercontent.com/swiftlysingh/toolbox/main/<skill-name>/SKILL.md"
  ]
}
```

Or install via CLI:

```bash
# Cursor CLI skill
claude skill add https://raw.githubusercontent.com/swiftlysingh/toolbox/main/cursor/SKILL.md

# Excalidraw flowchart skill
claude skill add https://raw.githubusercontent.com/swiftlysingh/toolbox/main/excalidraw/SKILL.md

# Outlook skill
claude skill add https://raw.githubusercontent.com/swiftlysingh/toolbox/main/outlook/SKILL.md
```

## Skill Details

### Cursor

Use the Cursor CLI agent for various software engineering tasks including code review, refactoring, debugging, and CI/CD integration.

**Prerequisites:** [Cursor CLI](https://cursor.com)

**Example prompts:**
- "Review the changes in the current branch"
- "Refactor this file to reduce complexity"
- "Generate a commit message for staged changes"

### Excalidraw

Create professional flowcharts and diagrams as Excalidraw files from natural language descriptions.

**Prerequisites:** `npm install -g @swiftlysingh/excalidraw-cli`

**Example prompts:**
- "Create a flowchart for the login process"
- "Draw a diagram showing the API request flow"
- "Visualize this CI/CD pipeline"

### LinkedIn (lnk)

Manage your LinkedIn presence from the terminal - post, search, message, and view profiles.

**Prerequisites:** [lnk](https://github.com/swiftlysingh/lnk)

**Installation:**
```bash
brew install swiftlysingh/lnk/lnk
# or
curl -sL https://github.com/swiftlysingh/lnk/releases | tar -xzf lnk_*.tar.gz -C /usr/local/bin
```

**Example prompts:**
- "What's my LinkedIn profile looking like?"
- "Search for iOS developers at Apple"
- "Post an update about my new project"
- "Check my recent messages"

### Outlook

Manage your Microsoft Outlook email and calendar directly from the terminal.

**Prerequisites:** [octl](https://github.com/swiftlysingh/octl)

**Example prompts:**
- "Check my unread emails"
- "What meetings do I have today?"
- "Send an email to john@example.com about the project update"

## Structure

```
toolbox/
├── README.md
├── cursor/
│   ├── SKILL.md
│   └── README.md
├── excalidraw/
│   ├── SKILL.md
│   ├── README.md
│   └── examples/
└── outlook/
    ├── SKILL.md
    └── README.md
```

## Contributing

To add a new skill:

1. Create a new directory with the skill name
2. Add a `SKILL.md` with the skill definition (including frontmatter)
3. Add a `README.md` with installation and usage instructions
4. Update this README's skill table

## License

MIT
