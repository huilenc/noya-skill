---
name: noya
description: >
  Build Noya apps or add the Noya SDK to existing React apps. Use this skill whenever the user wants to create a new Noya app, integrate Noya into an existing project, work with Noya's state management, component kit, multiplayer features, canvas, menus, assets, undo/redo, schemas, or deploy to Noya. Trigger on any mention of "noya", "noya app", "noya sdk", or when the user wants to build a collaborative/multiplayer React app with file storage, real-time sync, or infinite canvas. Always builds a polished, vibe-coded frontend alongside the Noya scaffold — great visual design is mandatory, not optional.
---

# Noya Skill

Noya is a React app platform with built-in multiplayer state sync, file storage, auth, sharing, version control, and a rich component kit — all from a single npm package.

**Every Noya app you build must be both fully functional AND visually polished.** The goal is a complete, shippable product: Noya SDK wires up the data layer, and a vibe-coded Tailwind frontend makes it look stunning. Never ship a bare CRUD scaffold when you can make it beautiful.

## Source Of Truth (Version-Aware)

When there is any uncertainty about API/component availability, treat these files as canonical:

- `references/react-sdk/index.d.ts`
- `references/noya-designsystem/index.d.ts`
- `references/docs/components.md`
- `references/examples/kanban/*`
- `references/examples/bio-page/*`

Critical rule: never hallucinate components or props. Confirm names/signatures from the `.d.ts` files first, then generate code.

### Import strategy

- Prefer importing UI and hooks from `@noya-app/react-sdk` for normal app development.
- Use `@noya-app/noya-designsystem` directly for low-level/advanced primitives (for example `createNavigator`, `ListNavigator`, `createSharedDrag`) when needed.
- If a component is documented in prose but absent in `.d.ts`, treat it as unavailable and use the closest valid alternative.

### Unavailable component fallback

- `MarkdownEditor` must only be used if it exists in the current SDK `.d.ts`.
- If not exported, use `TextArea` (or `InputField` for short text) and keep markdown-compatible plain text content behavior.

## Two Entry Points

### A) New app from scratch

```bash
npx @noya-app/cli init my-noya-app
cd my-noya-app
npm install
npm run dev        # opens at http://localhost:5173
```

### B) Add to an existing React app

```bash
npm install @noya-app/react-sdk
```

Then call `initializeNoya()` once at app startup (see State section below).

---

## First App Recipe

When a user describes any app idea — _"I want a finance tracker"_, _"build me a kanban board"_, _"I need a recipe manager"_ — generate a **complete, working Noya app**. You could ask clarifying questions about how they want their app to be..

### Recipe (follow in order)

1. **Extract schema fields** from the domain. Map nouns → schema arrays, states/flags → booleans, relationships → ID references.
2. **Default to the three-panel layout**: left = list/nav, center = main view, right = inspector.
3. **Define schema** with `Type.Object(...)` and sensible `default` on every field.
4. **Call `initializeNoya({ schema, offlineStorageKey })` at module level** (not inside a component).
5. **Add TypeScript augmentation** in `src/types.d.ts`.
6. **Wire `useNoyaMenu`** with at minimum Undo/Redo within an 'Edit' sectioned menu.
7. **Build `<Workspace>`** with `left`, `right`, center content, and `autoSavePrefix`.
8. **Use Noya components everywhere**: `List`, `ScrollArea`, `Section`, `Button`, `InputField`, `SelectMenu`, `Divider`, `Text`, plus `Dialog`/`Popover`; use `MarkdownEditor` only if it exists in the installed SDK export surface.
9. **Apply the Vibe-Coded Frontend recipe below** — make the center canvas look stunning.

### Domain → Schema cheat-sheet

| User says       | Schema shape                                                           |
| --------------- | ---------------------------------------------------------------------- |
| Finance tracker | `transactions: [{id, description, amount, category, date}]`            |
| Kanban board    | `columns: [{id, title, cards: [{id, title, description}]}]`            |
| Recipe manager  | `recipes: [{id, title, ingredients: string[], steps: string[], tags}]` |
| Note-taking app | `notes: [{id, title, content, updatedAt}]`                             |
| Task manager    | `tasks: [{id, title, done, priority, dueDate, assigneeId}]`            |

### Complete Example — Finance Tracker

```tsx
// src/App.tsx
import {
  Type,
  type Static,
  initializeNoya,
  useNoyaState,
  useNoyaMenu,
  useNoyaUndoManager,
  Workspace,
  ScrollArea,
  List,
  Button,
  InputField,
  SelectMenu,
  Section,
  Text,
  Divider,
} from "@noya-app/react-sdk";
import "@noya-app/react-sdk/index.css";

// 1. Schema — define your domain data shape with defaults
const schema = Type.Object({
  transactions: Type.Array(
    Type.Object({
      id: Type.String(),
      description: Type.String({ default: "" }),
      amount: Type.Number({ default: 0 }),
      category: Type.String({ default: "other" }),
      date: Type.String({ default: "" }),
    }),
    { default: [] },
  ),
  selectedId: Type.Optional(Type.String()),
});

export type AppState = Static<typeof schema>;

// 2. Initialize at module level — never inside a component or hook
initializeNoya({ schema, offlineStorageKey: "finance-tracker" });

const CATEGORIES = [
  "income",
  "food",
  "transport",
  "utilities",
  "entertainment",
  "other",
];

export default function App() {
  const [transactions, setTransactions] = useNoyaState("transactions");
  const [selectedId, setSelectedId] = useNoyaState("selectedId");
  const { undo, redo, canUndo, canRedo } = useNoyaUndoManager();

  const selected = transactions.find((t) => t.id === selectedId);

  // 3. Toolbar menu — always include Undo/Redo at minimum
  useNoyaMenu({
    left: [
      {
        type: "submenu",
        id: "edit",
        title: "Edit",
        items: [
          { title: "Undo", value: "undo", shortcut: "Mod-z" },
          { title: "Redo", value: "redo", shortcut: "Mod-Shift-z" },
        ],
      },
    ],
    onSelect: (value) => {
      if (value === "undo" && canUndo) undo();
      if (value === "redo" && canRedo) redo();
    },
  });

  // 4. CRUD — always mutate Noya state (never local-only state)
  const addTransaction = () => {
    const id = crypto.randomUUID();
    setTransactions((prev) => [
      ...prev,
      {
        id,
        description: "New transaction",
        amount: 0,
        category: "other",
        date: new Date().toISOString().split("T")[0],
      },
    ]);
    setSelectedId(id);
  };

  const updateSelected = (patch: Partial<NonNullable<typeof selected>>) => {
    if (!selectedId) return;
    setTransactions((prev) =>
      prev.map((t) => (t.id === selectedId ? { ...t, ...patch } : t)),
    );
  };

  const deleteSelected = () => {
    if (!selectedId) return;
    setTransactions((prev) => prev.filter((t) => t.id !== selectedId));
    setSelectedId(undefined);
  };

  // 5. Left panel — list + add button inside ScrollArea
  const leftPanel = (
    <ScrollArea>
      <div className="flex flex-col gap-2 px-3 py-2">
        <Button onClick={addTransaction}>+ Add Transaction</Button>
        <List
          items={transactions}
          getId={(t) => t.id}
          getName={(t) => t.description}
          selectedIds={selectedId ? [selectedId] : []}
          onSelectionChange={([id]) => setSelectedId(id)}
          renderDetail={(t) => (
            <Text>
              {t.amount >= 0 ? "+" : ""}
              {t.amount.toFixed(2)}
            </Text>
          )}
        />
      </div>
    </ScrollArea>
  );

  // 6. Right panel — inspector for selected item
  const rightPanel = selected ? (
    <ScrollArea>
      <div className="flex flex-col gap-3 px-3 py-2">
        <Section title="Transaction">
          <InputField
            label="Description"
            value={selected.description}
            onChange={(v) => updateSelected({ description: v })}
          />
          <InputField
            label="Amount"
            value={String(selected.amount)}
            onChange={(v) => updateSelected({ amount: Number(v) })}
          />
          <SelectMenu
            label="Category"
            value={selected.category}
            options={CATEGORIES.map((c) => ({ value: c, title: c }))}
            onChange={(v) => updateSelected({ category: v })}
          />
          <InputField
            label="Date"
            value={selected.date}
            onChange={(v) => updateSelected({ date: v })}
          />
        </Section>
        <Divider />
        <Section title="Actions">
          <Button onClick={deleteSelected}>Delete</Button>
        </Section>
      </div>
    </ScrollArea>
  ) : null;

  // 7. Center content — summary / main view
  const total = transactions.reduce((sum, t) => sum + t.amount, 0);

  return (
    <Workspace
      toolbarTitle="Finance Tracker"
      autoSavePrefix="finance-tracker"
      className="flex-1 min-w-0"
      left={leftPanel}
      right={rightPanel}
      leftOptions={{ initialSize: 280, minSize: 220, maxSize: 400 }}
      rightOptions={{ initialSize: 300, minSize: 240, maxSize: 420 }}
    >
      <div className="flex-1 flex flex-col items-center justify-center gap-4 p-8">
        <Text>Total Balance</Text>
        <Text>
          {total >= 0 ? "+" : ""}
          {total.toFixed(2)}
        </Text>
        <Text>{transactions.length} transactions</Text>
      </div>
    </Workspace>
  );
}
```

```ts
// src/types.d.ts — TypeScript augmentation for end-to-end types
import type { AppState } from "./App";

declare module "@noya-app/react-sdk" {
  interface Noya {
    state: AppState;
    menu: "undo" | "redo";
  }
}
```

---

## Core Concepts

### 1. Schema (Typebox)

Define the shape of your file's data. This drives state validation, UI generation, multiplayer sync, and access control.

```ts
import { Type, type Static } from "@noya-app/react-sdk";

const schema = Type.Object({
  todos: Type.Array(
    Type.Object({
      id: Type.String(),
      text: Type.String({ default: "" }),
      done: Type.Boolean({ default: false }),
    }),
    { default: [] },
  ),
});

type AppState = Static<typeof schema>;
```

- Schema is optional but unlocks Noya's most powerful features.
- `Type.*` is re-exported from [Typebox](https://github.com/sinclairzx81/typebox).
- Use `ServerComputed` for server-managed fields (UUIDs, timestamps, creator IDs) — see `references/schema-advanced.md`.
- Use `AccessPolicy` to restrict read/write per record — see `references/schema-advanced.md`.

### 2. Initialize

Call once at app entry (e.g. `main.tsx`):

```ts
import { initializeNoya } from "@noya-app/react-sdk";
initializeNoya({ schema, offlineStorageKey: "my-app" });
```

- `offlineStorageKey` persists state and assets to IndexedDB.
- On `noya.io`, data is also synced to the user's cloud account.

### Multiplayer reliability rule (mandatory)

Multiplayer must work by default in every generated/refactored Noya app.

Required rules:

- Always initialize Noya before any Noya hooks run. If initialization is in `src/noya.ts`, import it in app entry (`main.tsx`) via side-effect import (for example `import "./noya";`).
- Never call `useNoyaState`, `useNoyaMenu`, `useNoyaUndoManager`, or any other Noya hook before `initializeNoya()` has executed.
- Keep all collaborative app data inside Noya state (`useNoyaState`), not local-only React state, except for transient UI-only state (open panels, drafts not yet committed, hover state, etc.).
- Use stable IDs for shared records (UUIDs) and persist timestamps/ownership in state when relevant.
- Prefer functional state updates (`setState(prev => ...)`) for concurrent-safe merges.
- Do not store derived values as source-of-truth when they can be computed from canonical shared state.
- For any CRUD flow, ensure create/edit/delete actions mutate Noya state so changes sync across users.
- If adding assets, store asset IDs in state, never temporary object URLs as canonical data.

Verification checklist (must pass):

- Opening the same file/session in two clients reflects create/update/delete changes live.
- Undo/Redo actions operate on shared state changes.
- Refreshing a client keeps the latest synchronized state (with `offlineStorageKey` enabled).
- No runtime error like "Noya has not been initialized" appears.

### 3. State Management (`useNoyaState`)

Works like React's `useState` but syncs across all connected users.

```ts
// Full state
const [state, setState] = useNoyaState();

// Dot-path (preferred for performance)
const [todos, setTodos] = useNoyaState("todos");
const [title, setTitle] = useNoyaState("document.title");

// Array path
const [text, setText] = useNoyaState(["todos", 0, "text"] as const);

// Selector (memoize with useCallback)
const [count] = useNoyaState((s) => s.todos.filter((t) => t.done).length);
```

Updater form (functional update):

```ts
setTodos((prev) => [
  ...prev,
  { id: crypto.randomUUID(), text: "New", done: false },
]);
```

Related hooks:

- `useNoyaFileNameState()` — read/write the file name shown in the toolbar
- `useNoyaUndoManager()` — `{ canUndo, canRedo, undo, redo }`

### 4. TypeScript Augmentation

For end-to-end types across hooks, create a `src/types.d.ts`:

```ts
import type { AppState } from "./types";

declare module "@noya-app/react-sdk" {
  interface Noya {
    state: AppState;
    menu: "add" | "save" | "export";
  }
}
```

---

## Component Kit

All components import from `@noya-app/react-sdk`. Full list with examples in `references/components.md`.

### Hard enforcement protocol (mandatory)

Before generating/refactoring UI:

1. Identify each UI need (action, text input, menu, navigation, layout, overlay, list, inspector, drag/drop).
2. Map each need to a Noya component from the SDK export surface.
3. Use that Noya component in final code.
4. Only use native HTML if no Noya equivalent exists in `.d.ts`, and explicitly state the reason.

Hard fail conditions:

- Using raw `button`, `input`, `textarea`, `select`, or ad-hoc custom controls where Noya equivalents exist.
- Introducing third-party UI libraries for controls Noya already provides.
- Using non-existent Noya components (API hallucination).

### Mandatory component rule

When building or refactoring a Noya app, always use Noya components whenever an equivalent exists. Do not use raw HTML controls (`button`, `input`, `textarea`, `select`, etc.) or third-party UI components for app UI if Noya already provides that component.

Default to Noya components for all user-facing UI, including but not limited to:

- Actions: `Button`, `IconButton`
- Text input/editing: `InputField`, `TextArea`
- Text rendering/labels: `Text`
- Toggles/options: `Checkbox`, `Switch`, `SegmentedControl`, `Slider`
- Menus/selection: `SelectMenu`, `Combobox`, `DropdownMenu`, `ContextMenu`
- Layout/navigation/overlays: `Workspace`, `Tabs`, `Section`, `Dialog`, `Popover`, `Tooltip`
- Lists/collections: `List`, `Collection`, `Grid`, `Virtualized`
- Tooling/navigation advanced: `ListNavigator`, `createNavigator`, `StackNavigator`
- Feedback/display: `Chip`, `Progress`, `RingProgress`, `Toast`, `Banner`

Only fall back to native HTML elements when no Noya equivalent exists for the required behavior, and document that reason briefly in code comments or explanation.

If content is long-form text, notes, docs, descriptions, or any field where markdown formatting is useful, prefer markdown-capable editing UX. Use `MarkdownEditor` only if the installed SDK exports it; otherwise use `TextArea` with markdown text conventions.

**Quick reference:**

| Category    | Components                                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------------------ |
| Controls    | `Button`, `IconButton`, `InputField`, `TextArea`, `Text`, `Checkbox`, `Switch`, `Slider`, `SegmentedControl` |
| Display     | `Avatar`, `AvatarStack`, `Chip`, `Progress`, `RingProgress`                                                  |
| Menus       | `SelectMenu`, `Combobox`, `DropdownMenu`, `ContextMenu`                                                      |
| Navigation  | `Tabs`, `Section`, `Breadcrumbs`                                                                             |
| Overlays    | `Dialog`, `Popover`, `Tooltip`, `ToastProvider` + `Toast`                                                    |
| Layout      | `Workspace` (wraps app with toolbar)                                                                         |
| List/Scroll | `List`, `ScrollArea`, `Divider`                                                                              |

---

## Utility APIs

### `List` — navigable list with selection

```tsx
import { List } from "@noya-app/react-sdk";

<List
  items={transactions}
  getId={(t) => t.id} // unique key extractor
  getName={(t) => t.description} // primary label
  selectedIds={selectedId ? [selectedId] : []}
  onSelectionChange={([id]) => setSelectedId(id)}
  renderDetail={(t) => <Text>{t.amount}</Text>} // optional right-side content
  className="-mx-3" // optional: bleed to panel edges
/>;
```

### `ScrollArea` — scrollable panel content

Wrap sidebar/panel content in `ScrollArea` so long lists don't overflow:

```tsx
import { ScrollArea } from "@noya-app/react-sdk";

<ScrollArea>
  <div className="flex flex-col gap-2 px-3 py-2">{/* panel content */}</div>
</ScrollArea>;
```

### `Divider` — horizontal separator

```tsx
import { Divider } from "@noya-app/react-sdk";

<Divider />  {/* full-width horizontal rule between panel sections */}
```

### `cx` — classname utility

Works like `clsx`. Merge conditional class names:

```ts
import { cx } from "@noya-app/react-sdk";

<div className={cx("flex-1 overflow-auto", isSelected && "ring-2 ring-blue-500")} />
```

### `createSectionedMenu` — menu builder helper

Wraps items in the format expected by `useNoyaMenu` or the legacy Workspace menu props:

```ts
import { createSectionedMenu, type MenuItem } from "@noya-app/react-sdk";

const items: MenuItem<MenuType>[] = createSectionedMenu([
  {
    title: "Edit",
    type: "submenu",
    id: "edit",
    items: [
      { title: "Undo", value: "undo", shortcut: "Mod-z", role: "undo" },
      { title: "Redo", value: "redo", shortcut: "Mod-Shift-z", role: "redo" },
    ],
  },
  {
    title: "Export",
    type: "submenu",
    id: "export",
    items: [{ title: "Download HTML", value: "download" }],
  },
]);
```

### `createOrCastValue` — safe state initialization from partial

Use when you have a partial or unknown state object and need to cast it to your full schema-validated shape:

```ts
import { createOrCastValue } from "@noya-app/react-sdk";

function createInitialState(): AppState {
  const partial: Partial<AppState> = {
    transactions: [],
  };
  return createOrCastValue({ schema, value: partial, defs: {} });
}
```

### `cssVars` — design token CSS variables

Access Noya's design tokens in JavaScript. Import from `@noya-app/noya-designsystem`:

```ts
import { cssVars } from "@noya-app/noya-designsystem";

// Use in inline styles:
<div style={{ backgroundColor: cssVars.colors.primary }} />
<div style={{ outline: `2px solid ${cssVars.colors.primary}` }} />
```

Common tokens: `cssVars.colors.primary`, `cssVars.colors.background`, `cssVars.colors.text`.

### High-value components (use-this-when)

Use these patterns by default:

- `Workspace`: root shell for app layout and toolbar wiring.
- `ScrollArea`: all long side panels and inspectors.
- `List` / `Collection` / `Grid`: entity browsing instead of custom mapped div lists.
- `InputField`: most short text and numeric entry (including `InputField.NumberInput` and `InputField.Button`).
- `TextArea`: long-form editing when rich markdown editor is unavailable.
- `SelectMenu`/`Combobox`/`SegmentedControl`: enum/switching UI instead of custom button groups.
- `DropdownMenu`/`ContextMenu`/`ListNavigator`: actions and nested menu flows.
- `Section` + `Divider`: structure inspector panels and settings forms.
- `Popover`/`Dialog`/`Tooltip`/`Toast`: overlays and feedback.
- `createNavigator`: nested inspector routing (detail/settings flows).
- `createSharedDrag` + `Sortable`: canonical drag-and-drop implementation.

### Broad component inventory coverage

The complete authoritative UI inventory is the export surface in `references/noya-designsystem/index.d.ts`.

Commonly used exported UI primitives include:

- Actions & controls: `Button`, `IconButton`, `Checkbox`, `Switch`, `Slider`, `Stepper`, `InputField`, `TextArea`, `TextAreaRow`, `EditableText`
- Menus: `DropdownMenu`, `ContextMenu`, `ActionMenu`, `SelectMenu`, `Combobox`, `ComboboxMenu`, `ListMenu`, `ListNavigator`, `ToolbarMenu`
- Layout: `WorkspaceLayout`, `Section`, `SectionHeader`, `Divider`, `DividerVertical`, `ScrollArea`, `ScrollArea2`, `ScrollableSidebar`, `ResizableContainer`, `Drawer`, `FloatingWindow`
- Lists/collections: `List`, `Collection`, `Grid`, `GridView`, `Virtualized`, `TreeView`
- Navigation: `Tabs`, `Navigator` (`createNavigator`), `StackNavigator`, `BreadcrumbText`, `BreadcrumbSlash`
- Overlays: `Popover`, `Dialog`, `FullscreenDialog`, `Tooltip`, `ToastProvider`, `Toast`
- Display: `Text`, `Heading1`-`Heading5`, `Body`, `Small`, `ExtraSmall`, `Chip`, `Avatar`, `AvatarStack`, `Progress`, `RingProgress`, `Banner`, `Message`, `MediaThumbnail`
- Drag/drop: `createSharedDrag`, `Sortable`, `SharedDragProvider`, `DraggableMenuButton`

If an exported component is relevant to the requested UX, prefer it over custom HTML implementations.

---

## Workspace + Toolbar Conventions (Default)

When generating or refactoring a Noya app, prefer the same app-shell structure used across Noya apps:

- Always use `<Workspace>` as the root UI shell.
- Default to `className="flex-1 min-w-0"` on `<Workspace>` (or equivalent layout styles) so panels and center content size correctly.
- Always call `useNoyaMenu(...)` to populate the top toolbar.
- Keep global actions in the toolbar (Undo/Redo, Format, Export/Download, Save).
- Keep user presence/avatar UI in the toolbar (for example `Avatar`/`AvatarStack` next to toolbar title or toolbar actions).
- Keep entity-local CRUD actions in inspectors/side panels (for notes apps: `New note`, `Delete note` belong in inspector action sections, not as primary toolbar buttons).
- Prefer left panel for editing controls (`Inspector`, schema-driven `Field`s) and right panel for contextual actions/presets/metadata, unless user asks otherwise.
- Use tabs in sidebars when multiple panels are needed (`leftTabItems`, `rightTabItems`).
- Import Noya styles in app entry or `App.tsx`: `import "@noya-app/react-sdk/index.css";`.

Use `useNoyaMenu` + `<Workspace>` like this:

```tsx
import { useNoyaMenu, Workspace } from "@noya-app/react-sdk";

useNoyaMenu({
  left: [
    {
      type: "submenu",
      id: "edit",
      title: "Edit",
      items: [
        { title: "Undo", value: "undo", shortcut: "Mod-z" },
        { title: "Redo", value: "redo", shortcut: "Mod-Shift-z" },
      ],
    },
    { type: "separator" },
    {
      title: "Format",
      value: "format",
      icon: "MagicWandIcon",
      shortcut: "Mod-Shift-f",
    },
  ],
  right: [
    {
      type: "submenu",
      id: "export",
      title: "Download",
      icon: "DownloadIcon",
      items: [
        { title: "Save", value: "save", shortcut: "Mod-s" },
        { title: "Export", value: "export" },
      ],
    },
  ],
  onSelect: (value) => {
    // dispatch actions (undo/redo/format/save/export, etc)
  },
});

return (
  <Workspace
    autoSavePrefix={/*app-title*/}
    className="flex-1 min-w-0"
    toolbarTitle={/*App Title*/}
    left={leftInspector}
    right={rightInspector}
    leftOptions={{ initialSize: 280, minSize: 240, maxSize: 420 }}
    rightOptions={{ initialSize: 260, minSize: 220, maxSize: 360 }}
  >
    {/* app content */}
  </Workspace>
);
```

### Icon-only sidebar tabs (`leftTabItems` / `rightTabItems`)

When a left or right panel needs multiple sections, use icon-only tabs. Each tab entry takes `{ title, value, icon, tooltip }`. The `left` prop becomes a render function receiving `{ activeTabValue }`:

```tsx
// as const satisfies MenuItem<string>[] is needed for type inference
const leftTabItems = [
  { title: "", value: "list", icon: "DashboardIcon", tooltip: "Items" },
  {
    title: "",
    value: "presets",
    icon: "MixerHorizontalIcon",
    tooltip: "Presets",
  },
  { title: "", value: "settings", icon: "GearIcon", tooltip: "Settings" },
] as const satisfies MenuItem<string>[];

<Workspace
  leftTabItems={leftTabItems}
  left={({ activeTabValue }) => {
    let element = null;
    switch (activeTabValue) {
      case "list":
        element = <MyList />;
        break;
      case "presets":
        element = <MyPresets />;
        break;
      case "settings":
        element = <MySettings />;
        break;
    }
    return (
      <ScrollArea>
        <div className="flex-1 flex flex-col gap-2 px-3">{element}</div>
      </ScrollArea>
    );
  }}
>
  {/* center content */}
</Workspace>;
```

> [!NOTE]
> Older Noya code may use `leftMenuItems`, `rightMenuItems`, and `onSelectMenuItem` props directly on `<Workspace>`. These are a legacy API. Prefer `useNoyaMenu` for all new code.

### General app layout guidance

For any app type, default to this structure unless the user asks for a different layout:

- Main area: primary editor/canvas/content for the selected entity.
- Left sidebar: navigation, search, filters, collections, or hierarchy.
- Right inspector: contextual controls for the selected entity.
  - Include an `Actions` section for entity-scoped actions (create/delete/duplicate, etc).
  - Include media/attachments in a dedicated section when relevant.
  - Include metadata/derived stats in an `Info` section when relevant.
- Toolbar: keep global actions and presence in the top bar.
  - Use toolbar menus for app-wide actions (undo/redo, format, export/save, view toggles).
- Inside `<Workspace>`, wrap app content in a `flex-1` container when using flex layouts (often `className="flex-1 min-w-0"`).

Examples by app type:

- Notes/docs: main editor in center, list/search on left, actions/info/attachments on right.
- Canvas/board: canvas in center, tool/layer controls on left, selected-object inspector on right.
- Media/content manager: grid/preview in center, library tree/search on a Popover or on left, metadata/actions on right.

### Quality gate before final output

Before finalizing generated code, verify:

- Every major UI element uses a Noya component where available.
- `initializeNoya()` is guaranteed to run before Noya hooks (entry import order validated).
- CRUD writes go through Noya state and are multiplayer-safe (functional updates).
- Menu + keyboard actions include Undo/Redo support.
- Inspector and side panels use `Section` + `ScrollArea` conventions.
- No unverified/hallucinated component names are used.

---

## Assets

Upload and sync binary files (images, audio, etc.) across all users:

```ts
import { useNoyaAssets, useNoyaAssetManager } from "@noya-app/react-sdk";

const assets = useNoyaAssets(); // NoyaAsset[]
const manager = useNoyaAssetManager();

// Create
const asset = await manager.create(file); // File | Blob | Uint8Array
// Store only asset.id in state — not the URL
setState((s) => ({ ...s, imageId: asset.id }));

// Read
const asset = manager.read(id); // synchronous
fetch(asset.url); // get binary data

// Delete
await manager.delete(id);
```

### `useAssets` — read all assets in the current file

```ts
import { useAssets } from "@noya-app/react-sdk";

const assets = useAssets(); // NoyaAsset[] — all assets uploaded to this file
```

Use this when you need to iterate over all assets (e.g. to include them in an export).

### `usePublish` — define the published/exported output

`usePublish` lets you define what gets produced when the user publishes or deploys the app. Return a map of file paths to file/asset descriptors:

```ts
import { usePublish, useAssets } from "@noya-app/react-sdk";
import { uuid } from "@noya-app/noya-utils";
import type { MediaItem } from "@noya-app/noya-schemas";

const assets = useAssets();
const [state] = useNoyaState();

usePublish(async () => {
  // Include all uploaded assets in the published output
  const assetFiles = Object.fromEntries(
    assets.map((a): [string, MediaItem] => [
      `assets/${a.id}`,
      { id: uuid(), kind: "asset", assetId: a.id },
    ]),
  );

  const html = generateHtml(state); // your own export function

  return {
    ...assetFiles,
    "index.html": {
      id: "index.html",
      kind: "file",
      content: html,
      encoding: "utf-8",
    },
  };
});
```

---

## Users & Presence

```ts
import {
  useNoyaCurrentUser,
  useNoyaActiveUsers,
  useNoyaUsers,
} from "@noya-app/react-sdk";

const me = useNoyaCurrentUser(); // { id, name?, image? }
const active = useNoyaActiveUsers(); // currently connected
const all = useNoyaUsers(); // includes inactive (disconnected)
```

Use `user.id` (resolves to `authId ?? clientId`) when storing user references in state.

---

## Infinite Canvas (optional)

For panning/zooming workspaces. Separate package:

```bash
npm install @noya-app/noya-infinite-canvas
```

See `references/canvas.md` for full setup with plugins.

**Quick start:**

```ts
import {
  createCanvas,
  focusPlugin,
  panPlugin,
  zoomPlugin,
  selectPlugin,
  movePlugin,
} from "@noya-app/noya-infinite-canvas";

const Canvas = createCanvas().addPlugins(
  focusPlugin(),
  panPlugin(),
  zoomPlugin(),
  selectPlugin(),
  movePlugin(),
);
```

Render `<Canvas.Canvas contextProperties={...}>` and read state with `Canvas.useData()`, `Canvas.useTransform()`.

---

## Drag and Drop

For drag-and-drop within a Noya app, use the same production pattern used in `noya-core`:

- create a shared drag context with `createSharedDrag`
- wrap the sortable region(s) with `SharedDrag.Provider`
- render rows with `SharedDrag.Sortable` (or `Sortable.Root` + `Sortable.Item` for custom layouts)
- apply reorder logic using `normalizeListTargetIndex` and functional `useNoyaState` updates

### Mandatory implementation rules (for generated/refactored apps)

- Keep canonical order in Noya state (array order), never local-only ordering state.
- Use stable item IDs (`id`) as sortable keys.
- Use functional updates (`setState(prev => ...)`) in `onMoveItem` for concurrency-safe multiplayer sync.
- Ignore `"inside"` drops for flat lists unless the app explicitly supports hierarchy.
- Pass `containerRef` when the sortable list lives in a scrollable panel (`ScrollArea`).
- Keep drag UI on Noya components and show a visible drop indicator.

```ts
// src/drag.ts
import { createSharedDrag } from "@noya-app/noya-designsystem";

export const SharedDrag = createSharedDrag();
export const DRAG_LIST_ID = "recipe-list";
```

Wrap the relevant subtree with the provider:

```tsx
import { SharedDrag } from "./drag";

<SharedDrag.Provider>
  <MySortableSection />
</SharedDrag.Provider>;
```

### Reorder logic (flat list)

Use `normalizeListTargetIndex` to compute insertion position and update Noya state:

```ts
import {
  normalizeListTargetIndex,
  type MoveDragItemParameters,
} from "@noya-app/noya-designsystem";

function moveItem<T>(
  items: T[],
  sourceIndex: number,
  targetIndex: number,
): T[] {
  if (sourceIndex === targetIndex) return items;
  const next = [...items];
  const [moved] = next.splice(sourceIndex, 1);
  if (!moved) return items;
  next.splice(targetIndex, 0, moved);
  return next;
}

export function onMoveFlatList<T extends { id: string }>(
  params: MoveDragItemParameters,
  setItems: (updater: (prev: T[]) => T[]) => void,
) {
  const { sourceIndex, targetIndex, position } = params;
  if (position === "inside") return;

  const normalizedTarget = normalizeListTargetIndex(targetIndex, position);
  if (
    sourceIndex === normalizedTarget ||
    sourceIndex + 1 === normalizedTarget
  ) {
    return;
  }

  setItems((prev) => {
    if (
      sourceIndex < 0 ||
      sourceIndex >= prev.length ||
      normalizedTarget < 0 ||
      normalizedTarget > prev.length
    ) {
      return prev;
    }
    return moveItem(prev, sourceIndex, normalizedTarget);
  });
}
```

### Sortable list panel pattern

```tsx
import { Button, ScrollArea, Text, useNoyaState } from "@noya-app/react-sdk";
import { useRef } from "react";
import { SharedDrag, DRAG_LIST_ID } from "./drag";

type Item = { id: string; title: string; status: string };

export function SortablePanel() {
  const [items, setItems] = useNoyaState("items");
  const listRef = useRef<HTMLDivElement>(null);

  return (
    <SharedDrag.Provider>
      <ScrollArea>
        <div ref={listRef} className="flex flex-col gap-1 px-3 py-2">
          <SharedDrag.Sortable<Item, HTMLDivElement>
            id={DRAG_LIST_ID}
            items={items}
            keyExtractor={(item) => item.id}
            containerRef={listRef}
            onMoveItem={(params) => onMoveFlatList(params, setItems)}
            renderItem={(item, props, { relativeDropPosition, isOverlay }) => {
              const { ref, onPointerDown, style, ...domProps } = props;
              return (
                <div className="relative">
                  {relativeDropPosition && (
                    <div
                      className={
                        relativeDropPosition === "above"
                          ? "absolute left-0 right-0 -top-0.5 h-1 rounded bg-blue-500"
                          : relativeDropPosition === "below"
                            ? "absolute left-0 right-0 -bottom-0.5 h-1 rounded bg-blue-500"
                            : "absolute inset-0 rounded outline outline-2 outline-blue-500"
                      }
                    />
                  )}
                  <Button
                    {...domProps}
                    ref={ref}
                    onPointerDown={onPointerDown}
                    style={style}
                    className={`w-full justify-between ${isOverlay ? "opacity-60" : ""}`}
                    tooltip="Drag to reorder"
                  >
                    <span className="flex items-center gap-2">
                      <span className="text-xs opacity-60">::</span>
                      {item.title}
                    </span>
                    <Text variant="small">{item.status}</Text>
                  </Button>
                </div>
              );
            }}
          />
        </div>
      </ScrollArea>
    </SharedDrag.Provider>
  );
}
```

### Cross-list drag (kanban-style)

When implementing multiple lists:

- use one shared provider for all lists that should interoperate
- assign each list its own `id`
- in `onMoveItem`, branch logic for same-list reorder vs cross-list transfer
- for cross-list transfer, only the target list handler should commit insertion to avoid duplicate writes
- update all affected records in Noya state in one functional update

---

## Deployment

```bash
npm run build
noya deploy
```

---

## Reference Files

- `references/schema-advanced.md` — `ServerComputed`, `AccessPolicy`, `ServerScripts`, CEL expressions
- `references/components.md` — full component kit examples
- `references/canvas.md` — canvas plugins, components, and examples

---

## Common Patterns

### Minimal working app (existing project)

```tsx
import React from "react";
import {
  initializeNoya,
  useNoyaState,
  Type,
  Button,
  Text,
  Section,
} from "@noya-app/react-sdk";

const schema = Type.Object({
  items: Type.Array(Type.String(), { default: [] }),
});

initializeNoya({ schema, offlineStorageKey: "my-app" });

export default function App() {
  const [items, setItems] = useNoyaState("items");
  return (
    <Section title="Items">
      <Button onClick={() => setItems((i) => [...i, `Item ${i.length + 1}`])}>
        Add
      </Button>
      {items.map((item, i) => (
        <Text key={i}>{item}</Text>
      ))}
    </Section>
  );
}
```

### Undo/Redo

```ts
const { canUndo, canRedo, undo, redo } = useNoyaUndoManager();
// Optional: label the history entry
setItems({ name: "Add item" }, (prev) => [...prev, newItem]);
```

### Inspector (auto-generated editing UI from schema)

```tsx
import { Inspector } from "@noya-app/react-sdk";

<Inspector
  value={value}
  onChange={setValue}
  schema={schema}
  fieldProps={{
    "layout/background": { as: "background" }, // color picker
    "layers/*/opacity": { as: "slider", min: 0, max: 100 },
    hiddenField: { visible: false },
  }}
/>;
```

### Inspector / Field / Section pattern

Noya uses a compound `Inspector → Section → Field` pattern for schema-driven editing UIs. Each entity type gets its own `Inspector`, `Section`, and `Field` components that share a typed value context:

```tsx
// Pattern: wrap the entity value in <XxxInspector>, group fields in <XxxSection>, render individual controls with <XxxField>
import {
  LinkBlockInspector,
  LinkBlockSection,
  LinkBlockField,
} from "../utils/inspectors";

<LinkBlockInspector
  value={block}
  onChange={onChange}
  readOnly={false}
  className="px-4 py-2"
>
  <LinkBlockSection title="Link" right={actionButtons}>
    <LinkBlockField path="title" />
    <LinkBlockField path="url" />
    <LinkBlockField path="description" />
    <LinkBlockField path="display" />
  </LinkBlockSection>
</LinkBlockInspector>;
```

The `path` prop maps to a key in the entity's schema. Use `as` to override the control type:

```tsx
<TextBlockField path="content" as="textarea" />
<DividerBlockField path="visible" as="switch" />
<DividerBlockField path="emptySpace" as="slider" min={0} max={100} step={1} />
```

For appearance/style fields, use the `AppearanceInspector` variant:

```tsx
<AppearanceInspector
  value={appearance}
  onChange={setAppearance}
  readOnly={false}
>
  <AppearanceSection title="Buttons" storageKey="buttons">
    <AppearanceField path="buttons.colors.backgroundColor" />
    <AppearanceField path="buttons.colors.fontColor" />
  </AppearanceSection>
</AppearanceInspector>
```

### InspectorNavigator pattern (nested inspector flows)

Use `createNavigator` from `@noya-app/noya-designsystem` when the inspector needs nested routes (for example: selected card -> card inspector -> column settings).

Rules:

- Create typed route maps per inspector domain (for example `CardRoutes`, `TableRoutes`) and instantiate navigators (`createNavigator<CardRoutes>()`).
- Use `initialRoute` based on current selection and pass a stable `key` tied to selected entity ID so navigator state resets correctly when selection changes.
- Enable `showHeader` and provide `renderHeader` with an `IconButton` back action.
- In back handlers, keep navigator state and selection state in sync (clear selected IDs before/while `onBack`/`pop`).
- Use `Navigator.Screen` per route and derive titles from current state when possible.
- Inside screen components, use `Navigator.useNavigatorRoute(...)` and `Navigator.useNavigator()` to read params and push/pop nested routes.
- Keep canonical entity data in Noya state; route params should carry IDs, not full mutable objects.
- Keep inspector UI on Noya components and preserve multiplayer safety (all edits write to Noya state with functional updates).

Minimal skeleton:

```tsx
import { createNavigator, IconButton } from "@noya-app/noya-designsystem";

type InspectorRoutes = {
  item: { itemId: string };
  settings: { itemId: string };
};

const InspectorNavigator = createNavigator<InspectorRoutes>();

<InspectorNavigator
  key={selectedItemId ?? "none"}
  initialRoute={{ name: "item", params: { itemId: selectedItemId ?? "" } }}
  showHeader
  renderHeader={({ title, onBack, showBackButton }) => (
    <div className="flex items-center gap-2 border-b px-3 py-2">
      {showBackButton && (
        <IconButton iconName="ArrowLeftIcon" aria-label="Back" onClick={onBack} />
      )}
      <div className="text-sm font-semibold">{title ?? ""}</div>
    </div>
  )}
>
  <InspectorNavigator.Screen name="item" title="Item">
    <ItemScreen />
  </InspectorNavigator.Screen>
  <InspectorNavigator.Screen name="settings" title="Settings">
    <SettingsScreen />
  </InspectorNavigator.Screen>
</InspectorNavigator>;
```

### ListNavigator pattern (menu-like nested routes)

Use `ListNavigator` from `@noya-app/noya-designsystem` when you need hierarchical/settings-style menus (often inside `Popover`) with built-in push/pop navigation behavior.

Use it for:

- action menus with nested groups/submenus
- contextual settings opened from toolbar/card/action buttons
- flows where user picks one item and may drill into related options

Rules:

- Prefer `ListNavigator` for menu-navigation UX; prefer `createNavigator` when rendering full inspector screens.
- Pass typed items (`MenuItem<string>[]`) and keep values stable (`action:id` patterns are good).
- Handle `onSelect` with route-like branching by parsing value and deciding between:
  - pushing deeper context (by selecting a submenu item)
  - mutating state directly for immediate actions
  - calling `popToRoot()` after terminal actions
- Keep selection/edit state in Noya state (or parent state), not inside menu internals.
- Place `ListNavigator` in `Popover` for contextual menus and use Noya components (`IconButton`, etc.) for trigger/header actions.
- For multiplayer safety, menu actions that change app data must write through Noya state updates.

Minimal pattern:

```tsx
import {
  IconButton,
  ListNavigator,
  MenuItem,
  Popover,
} from "@noya-app/noya-designsystem";

<Popover
  trigger={<IconButton iconName="DotsVerticalIcon" aria-label="Settings" />}
  side="bottom"
  sideOffset={8}
  variant="normal"
  showArrow={false}
>
  <ListNavigator
    title="Settings"
    items={items as MenuItem<string>[]}
    onSelect={(value, { popToRoot }) => {
      const [action, id] = value.split(":");

      if (action === "open" && id) {
        setSelectedId(id);
        return;
      }

      handleAction(value);
      popToRoot();
    }}
    className="w-full border border-divider"
  />
</Popover>;
```

---

### RenderMode Context pattern

When a component tree needs to know if the app is in `"edit"` or `"preview"` mode (e.g. to hide editing chrome in preview), create a shared context:

```tsx
// src/RenderModeContext.tsx
import { createContext, useContext } from "react";

type RenderMode = "edit" | "preview";

const RenderModeContext = createContext<RenderMode | undefined>(undefined);

export function RenderModeProvider({
  children,
  renderMode,
}: {
  children: React.ReactNode;
  renderMode: RenderMode;
}) {
  return (
    <RenderModeContext.Provider value={renderMode}>
      {children}
    </RenderModeContext.Provider>
  );
}

export function useRenderMode(): RenderMode {
  const renderMode = useContext(RenderModeContext);
  if (!renderMode) throw new Error("RenderModeContext not found");
  return renderMode;
}
```

Wrap your app at the top level:

```tsx
<RenderModeProvider renderMode="edit">
  <MyApp />
</RenderModeProvider>
```

Consume anywhere in the tree:

```tsx
const renderMode = useRenderMode();
// Hide editing controls in preview
{
  renderMode === "edit" && <EditControls />;
}
```

---

## Style Preference

- Tailwind CSS
