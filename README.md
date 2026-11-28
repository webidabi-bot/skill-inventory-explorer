# Skill Inventory Explorer

A read-only browser catalogue for recorded skill inventories. Open JSON, search records, inspect details, and explore same-name entries using supplied SHA-256 hashes. No installation, activation, execution, filesystem scanning, or backend.

**v0.1 clean release candidate. Not published; select a distribution license before publication.**

## Run locally

Serve this folder over HTTP, for example with Python 3:

```sh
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
