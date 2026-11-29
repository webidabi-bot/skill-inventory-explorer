# v0.1 local review

Independent, read-only skill catalogue. This document records the v0.1 review scope and limitations.

The catalogue browsing and detail interaction were separated from metadata-editing APIs, runtime controls, fixed source categories, private paths, and the original inventory. Duplicate categories are derived from normalized names and recorded hashes, not trusted from imported flags. Examples are fictional.

## Try it

Combine source, duplicate, and text filters; inspect a skill's recorded hash; follow same-name peer buttons. Open your own compatible JSON, try an invalid file and an empty inventory, then restore the example. No action should request a recorded location, install a skill, or modify a file.

## Verification

Five automated groups cover optional defaults and hash normalization, malformed records and limits, unique/identical/conflicting/incomplete groups, name normalization and partial conflicts, peers, combined filters, immutability, and literal imported text. Browser checks cover example flags, filters, detail/peer navigation, Escape, valid import, text escaping, no requests during import, invalid-file/view retention, empty inventories, example reset, and mobile width.

## Limits

Matching recorded hashes are not verification of files or trust. Names are grouped case-insensitively with outer whitespace trimmed; sources remain exact labels. Summary numbers count entries, not groups. No filesystem scanning, execution, editing, exports, persistence, or automatic refresh.
