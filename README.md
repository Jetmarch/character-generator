# Character Idea Generator

A single-file, browser-based generator for random character ideas. It combines **Roles**, **Items**, and **Adjectives** into quick creative prompts — useful for writers, game masters, artists, or anyone who needs a spark for a new character.

## Demo

Open `character-idea-generator.html` in any modern web browser. No server or build step is required.

## Features

- **Three word columns** — Roles, Items, and Adjectives — that can be generated together or individually.
- **Adjustable count** — choose how many words appear in each column.
- **Pin words** — click any generated word to keep it pinned while the rest regenerate.
- **Editable word lists** — add, edit, delete, and search your own words for each category.
- **Bulk import** — populate a category from a JSON file (`roles`, `items`, `adjectives` arrays).
- **Named snapshots** — save a generated set under a custom name and restore it later.
- **Export / import snapshots** — back up or share your saved lists as JSON files.
- **Dark & light themes** — respects the system preference and remembers the choice in `localStorage`.
- **Responsive layout** — works on desktop, tablet, and mobile screens.
- **Accessible** — keyboard-focusable controls, visible focus states, and reduced-motion support.

## How to use

1. Open `character-idea-generator.html` in a browser.
2. Select how many words you want per category.
3. Press **Generate ideas** to fill the columns.
4. Click any word to pin it. Pinned words stay in place on the next generation.
5. Use **Edit lists** to customize the word pools.
6. Use **Save list** to store a favorite combination, and **Saved lists** to view, restore, rename, or delete it.

## Customizing the word pools

- Click **Edit lists** to open the editor.
- Switch between the **Roles**, **Items**, and **Adjectives** tabs.
- Add words one by one or import a JSON file with this shape:

```json
{
  "roles": ["knight", "botanist", "smuggler"],
  "items": ["lantern", "map", "locket"],
  "adjectives": ["nervous", "elegant", "stubborn"]
}
```

Only new, non-empty words up to 80 characters are imported. Duplicates are skipped.

## Snapshots

- **Save list** stores the current column contents as a named snapshot in the browser.
- **Saved lists** opens an archive where you can view, restore, rename, or delete snapshots.
- **Export lists** downloads all snapshots as a single JSON file.
- **Import lists** merges snapshots from a previously exported JSON file.

## Storage & privacy

All custom words and saved snapshots are stored locally in the browser using `localStorage`. Nothing is sent to a server. Clearing site data or browser storage will remove your custom lists and snapshots.

## Browser support

Works in modern evergreen browsers (Chrome, Firefox, Safari, Edge). An internet connection is **not** required after the file is loaded.

## Credits & license

Built as a standalone HTML/CSS/JS page.

The built-in English word lists are derived from **Princeton WordNet 3.0**:

> WordNet 3.0 Copyright 2006 by Princeton University. All rights reserved.  
> https://wordnet.princeton.edu/

See the `source` object inside `character-idea-generator.html` for the full WordNet license text.

The application code is provided as-is for personal and creative use.
