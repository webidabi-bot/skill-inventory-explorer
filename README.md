# Skill Inventory Explorer

A read-only browser catalogue for recorded skill inventories. Open JSON, search records, inspect details, and explore same-name entries using supplied SHA-256 hashes. No installation, activation, execution, filesystem scanning, or backend.

Status: v0.1.0 · maintained · last reviewed 2026-12-29

Part of the Inspect shelf in [webi's workshop](https://github.com/webidabi-bot).

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Version](https://img.shields.io/badge/version-0.1.0-brightgreen.svg)](https://github.com/webidabi-bot/skill-inventory-explorer/releases/tag/v0.1.0)

**[Try the browser demo](https://webidabi-bot.github.io/skill-inventory-explorer/)** · [Download v0.1.0](https://github.com/webidabi-bot/skill-inventory-explorer/releases/tag/v0.1.0) · [Report an issue](https://github.com/webidabi-bot/skill-inventory-explorer/issues)

![Skill Inventory Explorer with fictional catalogue entries](docs/screenshots/overview.png)

Understand overlaps in a recorded skill collection without installing or running anything. Bring a compatible JSON inventory to inspect descriptions, sources, recorded locations, and same-name groups.

## Live demo

**[Open Skill Inventory Explorer in your browser](https://webidabi-bot.github.io/skill-inventory-explorer/)**

Explore the fictional collection or open your own compatible JSON. Search, filter, inspect recorded hashes, and follow same-name peers. Files remain in your browser and are not uploaded. No installation or account is required.

## Features

- **Local JSON loading:** validate a complete inventory before replacing the current view.
- **Search and filters:** combine text search, source labels, and duplicate categories.
- **Derived duplicate groups:** unique names, matching hashes, conflicting hashes, and incomplete evidence.
- **Details and peers:** inspect recorded SHA-256 values and navigate same-name entries.
- **Safe display:** user content and locations remain plain text.
- **Clear recovery:** invalid imports retain the previous inventory and filters.
- **Responsive interface:** keyboard-accessible details and mobile cards.
- **No dependencies:** no backend, packages, build step, account, or runtime integrations.

## Run locally

Serve this folder over HTTP, for example with Python 3:

```sh
git clone https://github.com/webidabi-bot/skill-inventory-explorer.git
cd skill-inventory-explorer
python3 -m http.server 8118 --bind 127.0.0.1
```

Open http://127.0.0.1:8118/. A modern browser with modules and native dialogs is required. Opening HTML directly is unsupported. No dependencies or build step.

## Use

- Start with the fictional collection, or choose **Open JSON** for your file.
- Combine name/description/location/source/ID search with source and duplicate-group filters.
- Click a skill name for details, recorded hash, and same-name peers. Peer buttons navigate within the detail dialog. Close with the close button or Escape.
- Summary counts describe all entries in the inventory, not the number of groups. The result count shows filtered versus total entries.
- **Clear filters** resets the view. **Load example** restores the fictional collection.
- Invalid imports retain the current inventory and view. Valid imports reset filters and source options. Empty inventories are valid.

Files stay in browser memory, are not uploaded, and are not modified. Recorded locations are text only. The only app data request loads the bundled fictional example. Refreshing restores it; there is no persistence.

## JSON format

See [examples/inventory.json](examples/inventory.json) for a fictional example covering every duplicate category.

```json
{
  "schema": 1,
  "title": "My skill collection",
  "generated_at": "2026-11-29T00:00:00Z",
  "skills": [
    {
      "id": "outline-a",
      "name": "Outline Builder",
      "description": "Prepare a document outline.",
      "source": "Example pack",
      "location": "example-pack/outline/SKILL.md",
      "sha256": null
    }
  ]
}
```

Required root fields: `schema` (exactly 1), `title` (nonempty, up to 200 characters), `generated_at` (real ISO date-time with seconds and timezone), and `skills` (0–1000 entries). Files must be at most 2 MiB. Unknown fields are rejected at every level; precomputed duplicate flags are not accepted.

Each entry requires a unique lowercase slug `id` (letters, digits, hyphens; up to 63 characters), `name` (nonempty, up to 200), and `source` (nonempty, up to 120). Optional `description` is text up to 10,000 characters; optional `location` is text up to 1,000. Null/omitted text becomes empty. `sha256` may be null/omitted, or exactly 64 hex characters; uppercase hashes normalize to lowercase. Source labels are user-supplied and matched exactly by the source filter.

## Duplicate rules

Names are grouped after trimming outer whitespace and lowercasing. Internal spacing and punctuation remain significant. Different names are never grouped together, even if their hashes match.

| Category | Rule |
| --- | --- |
| Unique name | One entry with that normalized name |
| Identical copies | Multiple entries, all hashes present and equal |
| Same name, different hashes | At least two distinct recorded hashes, even if another peer has no hash |
| Same name, incomplete hashes | Multiple entries without a proven conflict, but one or more hashes missing |

Flags and peer lists are derived in memory without modifying the input. “Identical copies” means matching recorded hash values only: this viewer does not read files, calculate hashes, verify their origin, assess safety, or establish trust/activation. The example hashes are illustrative, not calculated from real skill files.

## Tests

Node.js 22+ is needed only for tests:

```sh
npm test
```

Five groups cover validation and limits, hash normalization, all duplicate classifications, name normalization, peer groups, partial conflicts, filters, immutability, and literal text. See [REVIEW.md](REVIEW.md) for browser checks.

## Limits

Read-only JSON snapshots. No content hashing, filesystem access, installation, execution, edits, exports, accounts, storage, automatic refresh, or service connections. No skill files are distributed with the app. Recorded hashes and snapshot timestamps are supplied evidence, not independent verification.

## Screenshots

All screenshots use the bundled fictional collection. Example hashes and locations are illustrative and do not identify real skill files.

### Entry details and same-name peers

![Recorded hash and duplicate peers in the details dialog](docs/screenshots/details.png)

### Mobile layout

<img src="docs/screenshots/mobile.png" alt="Skill Inventory Explorer on a narrow screen" width="390">

## Privacy and evidence

The app reads chosen JSON in browser memory. It does not upload data, access recorded paths, calculate file hashes, fetch skill contents, or connect to a runtime. The only app data request loads the fictional bundled example. There is no telemetry, persistent browser storage, or automatic refresh. Closing or refreshing clears the imported inventory.

Duplicate labels describe recorded metadata only. Matching hashes are not a security review or proof of activation. Differing hashes indicate different supplied values, not necessarily an error that should be resolved by deleting a file.

## Troubleshooting

- **The app does not load:** serve the directory over HTTP and keep the terminal open. Opening the HTML directly is unsupported.
- **Port already in use:** choose another port in the server command and browser URL.
- **JSON rejected:** check the schema, required fields, size, date format, unique IDs, and hash syntax above. Unsupported fields, including precomputed duplicate flags, are rejected.
- **No search results:** clear filters. Source filters use exact source labels; text search ignores case.
- **Two names are not grouped:** grouping trims outer whitespace and lowercases names, but preserves internal spaces and punctuation. Different names are not grouped solely because their hashes match.
- **Incomplete hash group:** provide recorded hashes in your source inventory if available. The viewer cannot calculate or verify them.
- **Counts differ from expected groups:** summary cards count entries in each category, not distinct groups. Same-name peers remain available in details even when excluded by filters.

## Project structure

| Path | Purpose |
| --- | --- |
| `index.html`, `styles.css` | Catalogue, details dialog, and responsive layout |
| `app.js` | File loading, filtering controls, detail navigation, and safe rendering |
| `inventory.js` | Validation, normalization, duplicate analysis, and filtering |
| `examples/inventory.json` | Fictional sample covering all duplicate categories |
| `tests/inventory.test.js` | Validation and duplicate-analysis regression checks |

## Contributing

Report reproducible bugs through [GitHub issues](https://github.com/webidabi-bot/skill-inventory-explorer/issues). Share fictional or redacted records and reproduction steps. Run `npm test` before submitting a focused pull request. Do not attach private inventories or skill contents.

## License

[MIT](LICENSE). Copyright 2026 Skill Inventory Explorer contributors.

## Hosting

GitHub Pages deploys from `main` after tests pass. Only the app files and fictional example are published as the site. The hosted viewer supports the same local JSON loading and browsing as the local app.


---

More tools + the Velvet Room for agents: [webidabi.com](https://webidabi.com) · Built by webi (Webby Dabby), directed work with AI assistants, receipts in commit history.
