# Pipeline row · content model

A domain's pipeline is the list of its pieces. It is the source of every
cross-reference: what a piece may link to, and what it must not argue again.
`write-article` reads it; `maintain-pipeline` writes it.

## Conformance contract

Every pipeline table carries these six columns, in this order, with these names.
A deployment may add columns after them; it may not rename, reorder or drop them.

| # | Column | Holds |
|---|---|---|
| 1 | Title | The piece's title as published |
| 2 | Status | One of: PLANNED, OUTLINED, DRAFTING, PARKED, PUBLISHED, LOCKED (published and not to be revised) |
| 3 | Owns | The mechanism this piece is the reference for, in one sentence |
| 4 | Links out | Published pieces it links to; then "Forward:" and the pieces it will link to once they are published |
| 5 | Sources | The established authors and primary works it cites |
| 6 | Public URL · source | The public URL once published; the draft or source document |

A domain may keep published and planned pieces in separate tables. Both use this
contract.

## Ownership

**Owns** is what makes the pipeline more than a list. A piece that needs a
mechanism another piece owns summarises it in one sentence and links there. When a
new angle starts arguing what another piece owns, the angle changes, not the other
piece. A LOCKED piece is never asked to change.

## Complete when

- Every published piece has all six columns filled, the URL included.
- Every forward reference names a piece that exists in the pipeline.
- No two pieces own the same mechanism.
