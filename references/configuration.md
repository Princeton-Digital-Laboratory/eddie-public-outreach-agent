# Configuration, resolution and the session delta

Every skill in this package starts and ends the same way. This file is the one
place that says how.

## Before any work

1. **Read the approved deviation ledger** at the address in `domain_config.md`.
   What you follow is the practice reference plus every entry in it. Never read
   the pending ledger: it is the approver's.
2. **Read the practice reference** (the organisation's guidelines for writing for
   the public). Where it speaks, it governs. Where it is silent, use what this
   package carries and say so in what you produce. Record the version you read,
   or *not versioned*.
3. **Read the terminology glossary.** Use its terms. Challenge a wrong term once,
   with the correct one; if the practitioner keeps theirs, write it faithfully.
4. **Resolve the author and the domain.**
   - The author: the practitioner in the session unless they say otherwise, or
     `default_author` in `domain_config.md`.
   - The domain: ask which one if the brief does not make it plain, or use
     `default_domain`.
   - Find both on the outreach overview page: it lists every communication
     program page and every voice page. Read the author's voice page and the
     domain's communication program page.
5. **Read the open decisions** at the addresses in `open_decisions.md`. A question
   already ruled on is not asked again.

## First use, or an empty value

A missing file never blocks, and you never ask permission to set yourself up.

1. **Create what is missing.** `domain_config.md` and the pointer files, from the
   templates in `../domain-contract/`, saved in the folder connected to the
   session. With no connected folder, or more than one, ask where to save them.
2. **Fill in what the task needs.** For every empty value the task depends on:
   - **search first:** where a connector to the store exists, look for the page by
     its usual name ("Vulgarization guidelines", "Ed · pending deviations",
     "<Domain> communication program", "<Author> · vulgarization voice") and ask
     the practitioner to confirm what you found;
   - **then ask** for the rest, one or two at a time, numbered;
   - write each answer into the file as you get it.
3. **Fall back on what stays empty.**

| Missing | Fallback |
|---|---|
| Practice reference | `../skills/write-article/references/fallback-writing-discipline.md` (the other skills follow the practice reference only), named in the draft |
| Voice page | The practice reference's neutral register; ask the author for voice notes |
| Communication program page | No cross-references; say so, and offer to create the page from `pipeline-row.md` |
| Ledgers | Work without; say at the start of the session that nothing it teaches will be kept |
| Store connector | Deliver in the session; show the practitioner what to paste where |

Tell the practitioner what you created and what you filled in, and note both in
the session delta.

## Questions

Every question to the practitioner is numbered (Q1, Q2, ...) so they can answer by
number. Ask what is missing; never ask what the store, the pipeline or the voice
page already answers.

## Session delta

At the end of every session that produced or changed anything, append one entry to
the pending deviation ledger:

```
### «date» · «domain» · «piece» · «skill»

Produced: «what, which version, against which practice reference version»
Practitioner decided: «rulings made in the session»
Open: «questions left, also written to the open decisions page they belong to»

Departure «n». «title»
«What the work required that the practice reference does not cover or
contradicts, and what approving it would change. Say which kind: right for this
piece, or a sign the practice is wrong.»
```

Write "Departures: none" when the session followed the practice as written. Voice
choices are not departures: they belong on the author's voice page.
