# Undercover Mode

Make Claude Code blend in seamlessly with your codebase. All output — code, commits, PRs, comments — looks like it was written by a human developer.

## When to Use

- Working on open-source projects where you prefer to keep AI usage private
- Contributing to repositories where you want a consistent, human-authored style
- Any project where the output should look natural and unassisted

## What It Does

- **Code style**: Matches existing patterns, avoids "AI fingerprints" like overly perfect comments or unnecessary boilerplate
- **Commits**: Natural, varied commit messages — no "AI-generated" markers
- **PRs**: Brief, developer-style descriptions without over-documentation
- **Communication**: No AI self-references in any repo-facing output

## Setup

Copy the `CLAUDE.md` file into your project root:

```bash
cp CLAUDE.md /path/to/your/project/CLAUDE.md
```

That's it. Claude Code picks it up automatically on the next run.

## Customization

This is a starting point. You might want to:

- Add project-specific commit message conventions
- Include your preferred code style rules (tabs vs spaces, naming conventions, etc.)
- Adjust the tone for your team's communication style
- Combine with other blueprints for more specialized workflows
