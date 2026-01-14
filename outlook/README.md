# Outlook Skill for Claude Code

A [Claude Code](https://claude.ai/code) skill for interacting with Microsoft Outlook using [octl](https://github.com/swiftlysingh/octl).

## Installation

Add to your Claude Code settings (`~/.claude/settings.json`):

```json
{
  "skills": [
    "https://raw.githubusercontent.com/swiftlysingh/toolbox/main/outlook/SKILL.md"
  ]
}
```

Or install via CLI:

```bash
claude skill add https://raw.githubusercontent.com/swiftlysingh/toolbox/main/outlook/SKILL.md
```

## Prerequisites

1. Install octl:
   ```bash
   brew tap swiftlysingh/tap
   brew install octl
   ```

2. Authenticate with your Microsoft account:
   ```bash
   octl auth login --client-id <your-azure-client-id>
   ```

## Usage

Once installed, you can ask Claude Code to help with Outlook tasks:

- "Check my unread emails"
- "What meetings do I have today?"
- "Send an email to john@example.com about the project update"
- "Create a meeting for tomorrow at 2pm"
- "Search for emails about quarterly report"

## Related

- [octl](https://github.com/swiftlysingh/octl) - The CLI tool this skill uses
