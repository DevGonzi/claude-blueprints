# Contributing to Claude Blueprints

Thanks for your interest in contributing! Here's how to get involved.

## Adding a New Blueprint

1. **Fork** this repo and create a feature branch
2. Create a new folder under `blueprints/` with a descriptive name (kebab-case)
3. Add two files:
   - `CLAUDE.md` — the actual template users will copy into their projects
   - `README.md` — explains what the blueprint does, when to use it, and any setup notes
4. Update the blueprint table in the root `README.md`
5. Open a pull request

## Blueprint Quality Guidelines

- **Generic** — no company names, project-specific paths, or personal references
- **Self-contained** — each blueprint should work as a standalone `CLAUDE.md`
- **Well-documented** — the blueprint's `README.md` should explain the "why" and "when"
- **Tested** — try it with Claude Code before submitting
- **Focused** — one blueprint per workflow, don't try to cover everything at once

## Improving Existing Blueprints

Found a better way to phrase an instruction? Noticed Claude ignores a rule? Improvements to existing blueprints are always welcome. Just explain what changed and why in your PR description.

## Reporting Issues

Open an issue if:
- A blueprint doesn't work as described
- Claude consistently ignores a specific instruction
- You have an idea for a new blueprint but don't want to write it yourself

## Code of Conduct

Be respectful and constructive. We're all here to make Claude Code more useful.
