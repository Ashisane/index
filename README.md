# Index

Single-file HTML checklist and Kanban workspace backed by browser storage (`localStorage` + `IndexedDB`). Zero build step, zero backend.

## Usage

- **Local**: Open `index.html` in a browser and bookmark it.
- **Vercel**: Import this repository in Vercel with default settings (static, no build command, output directory `.`).

## Features

- **Lists**: Phases and optional subgroups with tri-state cascading checkboxes, inline editing (list, phase, group, and item titles), search (`/`), and filters (`All` / `Active` / `Done`).
- **Boards**: Separate Kanban data structure (no checkboxes) with editable columns, card notes/tags, and pointer-based drag-and-drop reordering across columns.
- **Cross-transfer**: One-way `Copy` or `Move` from todo items, phases, or subgroups to a board column, and from cards or columns back to a list phase.
- **JSON Import / Export**: Paste JSON, drop `.json` files onto the window, export lists with progress, or copy the canonical schema with one click.
- **UI**: Light and dark themes, custom right-click context menus with submenus, floating scrollbars, live date/time, and `Ctrl+K` (`⌘K`) command search.

## JSON Format

```json
{
  "title": "List Name",
  "phases": [
    {
      "phase": 0,
      "title": "Phase Title",
      "items": ["First item", "Second item"]
    },
    {
      "phase": 1,
      "title": "Grouped Phase Title",
      "groups": [
        {
          "title": "A. Subgroup Title",
          "items": ["Subgroup item 1", "Subgroup item 2"]
        }
      ]
    }
  ]
}
```

## Shortcuts

| Key | Action |
| --- | --- |
| `Ctrl+K` / `⌘K` | Quick search / commands |
| `/` | Filter list items |
| `Alt+B` | Switch List / Board |
| `Alt+T` | Toggle theme |
| `Esc` | Close menu, modal, or cancel drag |

## Privacy

Personal JSON files under `data/` and `index.local.html` are gitignored. All runtime data stays in the browser.
