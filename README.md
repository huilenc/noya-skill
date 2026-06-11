# Noya Skill for Claude

A Claude skill for building [Noya](https://noya.io) apps — a React platform with built-in multiplayer sync, file storage, auth, and a rich component kit.

## What it does

Gives Claude deep knowledge of the Noya SDK so it can:

- Scaffold complete, production-ready Noya apps from a description
- Wire up state management, multiplayer sync, undo/redo, and the toolbar
- Use the correct Noya components (never raw HTML, never hallucinated APIs)
- Build polished, vibe-coded UIs with Tailwind alongside the Noya data layer
- Handle advanced patterns: drag & drop, infinite canvas, nested inspectors, assets, presence

## Installation

```bash
npx skills add huilenc/noya-skill
```

### Manual installation

Clone this repo directly into your skills folder, naming it `noya`:

**macOS / Linux**
```bash
git clone https://github.com/huilenc/noya-skill ~/.claude/skills/noya
```

**Windows**
```powershell
git clone https://github.com/huilenc/noya-skill $env:USERPROFILE\.claude\skills\noya
```

## Usage

Just mention Noya in your prompt and Claude will use this skill:

> "Build me a kanban board with Noya"
> "Add Noya to my existing React app"
> "Create a recipe manager with multiplayer support"

## Requirements

- [Claude Code](https://claude.ai/code) or Claude Desktop with skills support
- A Noya project (`npx @noya-app/cli init my-app`) or an existing React app with `@noya-app/react-sdk` installed