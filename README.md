<p align="center">
  <img src="./assets/logo.svg" alt="Index logo" width="60" height="60" />
</p>

<h1 align="center">Index</h1>

<p align="center">
  Single-file HTML checklist &amp; Kanban workspace stored locally in the browser. Zero build step, zero backend.
</p>

<p align="center">
  <a href="https://todo-swart-alpha-85.vercel.app"><strong>Live Site →</strong></a>
  &nbsp;·&nbsp;
  <a href="#json-format">JSON Format</a>
  &nbsp;·&nbsp;
  <a href="#usage">Usage</a>
  &nbsp;·&nbsp;
  <a href="#shortcuts">Shortcuts</a>
</p>

<br />

<p align="center">
  <img src="./assets/screenshot-list-dark.png" alt="Index checklist view (dark theme)" width="100%" />
</p>

<table>
  <tr>
    <td width="50%">
      <img src="./assets/screenshot-board-dark.png" alt="Index Kanban board view (dark theme)" width="100%" />
    </td>
    <td width="50%">
      <img src="./assets/screenshot-list-light.png" alt="Index checklist view (light theme)" width="100%" />
    </td>
  </tr>
  <tr>
    <td align="center"><sub>Kanban Board — pointer drag &amp; drop, no checkboxes</sub></td>
    <td align="center"><sub>Light Theme — checklist with tri-state phases</sub></td>
  </tr>
</table>

## Features

- **Structured Lists** — Phases and optional subgroups with tri-state cascading checkboxes, inline renaming (list, phase, group, and item titles), search (`/`), and filters (`All` / `Active` / `Done`).
- **Separate Kanban Boards** — Decoupled data structure with editable columns, card notes & tags, card editor modal, and pointer-based drag-and-drop with live placeholder slots and zero-flicker drops.
- **Cross-Transfer** — One-way `Copy` or `Move` from todo items, phases, or subgroups into any board column, and from cards or columns back into any list phase.
- **JSON Import / Export** — Paste JSON, drag `.json` files anywhere on the window, export lists with progress, or copy the canonical schema in one click.
- **Polish** — Dark & light themes, custom right-click context menus with flyout submenus, floating pill scrollbars, live date/time, and `Ctrl+K` (`⌘K`) command search.
- **Local Persistence** — Saved via `localStorage` + `IndexedDB` mirror with no account or server required.

## Usage

- **Web**: Open [todo-swart-alpha-85.vercel.app](https://todo-swart-alpha-85.vercel.app).
- **Local single file**: Download or open `index.html` directly in your browser and bookmark it (`file:///...`).
- **Deploy your own on Vercel**: Import this repository with default static settings — no build command, output directory `.` (`vercel.json` included).

## JSON Format

Click **Copy format** inside the app to copy this template for an AI or script, then paste or drop the resulting `.json` back in:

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
| `Ctrl+K` / `⌘K` | Quick search &amp; commands |
| `/` | Filter list items |
| `Alt+B` | Switch List / Board |
| `Alt+T` | Toggle theme |
| `Esc` | Close menu, modal, or cancel drag |

## Privacy

Personal JSON files under `data/` and `index.local.html` are gitignored and excluded by `.vercelignore`. All runtime state stays strictly in the browser.
