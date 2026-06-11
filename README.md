# Noya Skill

A Claude Code skill for building [Noya](https://www.npmjs.com/package/@noya-app/react-sdk) apps — React apps with built-in multiplayer state sync, file storage, auth, sharing, version control, and a rich component kit, all from a single npm package.

## What this skill does

When active, Claude Code can:

- **Scaffold a new Noya app** with `npx @noya-app/cli init`, or add `@noya-app/react-sdk` to an existing React project
- **Design a schema** from a plain-language app description (e.g. "finance tracker", "kanban board", "recipe manager") using Typebox
- **Wire up state management**: `initializeNoya`, `useNoyaState`, `useNoyaUndoManager`, `useNoyaMenu`
- **Build the UI** entirely from Noya's component kit (`Workspace`, `List`, `Section`, `Dialog`, `Popover`, etc.) using the default three-panel layout
- **Implement drag-and-drop** reordering, including cross-list (kanban-style) drag
- **Wire up assets, publishing, multiplayer presence**, and the optional infinite canvas
- **Deploy** with `noya deploy`

Every generated app pairs the SDK data layer with a polished, vibe-coded Tailwind frontend — never a bare CRUD scaffold.

## Installation

Copy this directory into your Claude Code skills folder:

```bash
cp -r noya ~/.claude/skills/noya
```

(On Windows: copy the `noya` folder into `%USERPROFILE%\.claude\skills\`.)

## When it triggers

Claude Code uses this skill automatically when a request mentions "Noya", "Noya app", "Noya SDK", or describes building a collaborative/multiplayer React app with file storage, real-time sync, or an infinite canvas.

## Requirements

- Node.js and npm
- A Noya account for `noya deploy`
# noya-skill
