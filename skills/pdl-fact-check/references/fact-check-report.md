# Fact-check report · content model

## Conformance contract

One table, these columns in this order, one row per claim:

| # | Claim | Verdict | Source | Proposed wording |
|---|---|---|---|---|

- **#**: F1, F2, ... so the practitioner can rule by number.
- **Claim**: the sentence or phrase as it stands in the draft.
- **Verdict**: Confirmed, Corrected, Unverified or Author's account.
- **Source**: a link to the source opened, with its publisher and date where known.
  Empty only for Author's account.
- **Proposed wording**: required for Corrected, and for Unverified when the claim
  carries a number. Empty otherwise.

## Header

The draft and version checked, the date, and the count of each verdict.

## Complete when

- Every checkable claim in the draft has a row.
- Every Corrected row has a source and a proposed wording.
- No row cites a source that was not opened.
