# Ed · Public Outreach Agentic Assistant

**Plugin identifier:** `eddie-public-outreach-agent`
**Version:** 1.1.0
**Licence:** MIT, distributed by Princeton Digital Laboratory

Ed helps with anything an author writes for readers in their own voice, including but not limited to articles explaining concepts and research. This version covers articles, for any platform, and stories, published or not. For a story, he talks it through with the author before drafting anything. For an article, he maps the piece, drafts it in the author's voice, writes the prompts for its illustrations, checks its facts, finds the primary references behind its concepts, and keeps each domain's pipeline and cross-references current once the piece is out. The practitioner is accountable for everything that goes out under their name: they choose the angle, rule on every flagged fact, decide when a draft is ready, and publish it themselves.

**The name.** Ed is short for Eddie, after Eddie Izzard: clever, engaging and thought-provoking, the qualities public outreach aspires to. On the Force Majeure tour (2013 to 2016), Izzard performed whole shows in French, German and Spanish, meeting each audience in its own language. Language is the medium and must be right for anything to land, but it is not the purpose: what moves people is intent and connection. This fact stays in every iteration of the agent.

## What 1.1.0 ships

| Skill | Produces | Authority |
|---|---|---|
| **`write-article`** | A pre-writing map, then a draft article with illustration prompts, a pre-publication check report and numbered questions | Drafted as a page under the domain's communication program page. Never published by Ed; never declared ready by Ed. |
| **`write-story`** | Notes of what the author decided, then, on request, a draft | Drafted in the session or in the author's own space. The plot, the ending and readiness are the author's. |
| **`maintain-pipeline`** | The piece's row on its domain's pipeline, updated at publication, plus the back-links earlier pieces should now carry | The pipeline is the source of every cross-reference. Ed never edits a published article. |
| **`pdl-fact-check`** | A fact-check report: every factual claim with its verdict and source, and a proposed correction for each one that fails | Never changes a draft silently. Programme-level skill: other agents may carry their own copy. |
| **`pdl-reference-finder`** | Reference records: the established author and primary work behind each concept, with links | Depth set by the practitioner. Programme-level skill: other agents may carry their own copy. |

**Designed and not shipped:** talks, added the first time a practitioner needs one; automated publication, no iteration set.

**How Ed learns a voice.** When an author changes Ed's wording, the change is valid immediately: Ed records it on the author's voice page for that format and tells them in one line. What the author edits or deletes there is final. `references/voice.md` says how.

**What no skill does:** write job application materials; conduct research, design studies or judge results (the researchers' own practice); publish to any platform (the practitioner); generate images (no image tool is available to the agent); score the quality of an article (no instrument exists).

## The README test

If you find yourself editing this plugin to make it work for a new organisation, domain or author, that fact belongs in the organisation's store, the domain's communication program page or the author's voice pages instead. And if you find yourself packaging a template, a house style or a brand asset into it, that belongs in the store too.

## What this package does not contain

No practice reference, no house style, no register phrase list, no author voice, no pipeline, no glossary, no page or space identifiers, no approver name. Those belong to the organisation, the domain or the author, and are reached from the organisation configuration page.

## Where things live

| Kind | Where | Examples |
|---|---|---|
| Professional practice | This package | The article content model, the fallback writing discipline, the pipeline row elements, the fact-check report, the reference record, the illustration prompt, how a voice is read and recorded |
| Organisational practice | The organisation's store | The vulgarization guidelines (structure, references, cross-reference rules, editorial rules, illustration rules, workflow), the glossary, practice open decisions, the two ledgers |
| Per practitioner | The author's voice pages, in their personal space: one for every format, one below it per format | How their pieces sound, with examples kept and sent back |
| Domain context | The domain's communication program page | Program rules, published references, the pipeline |
| Organisation configuration | One page in the organisation's store | Addresses of everything above, the approver |
| Project overrides | `domain_config.md`, optional | A value that differs for one project |

The guidelines are tool-neutral: they govern every writer, with or without Ed. Ed follows them where they speak and falls back on what this package carries where they are silent, and says so.

## Install

```
/plugin install eddie-public-outreach-agent --marketplace Princeton-Digital-Laboratory/eddie-public-outreach-agent
```

Or from the catalogue of all PDL agentic assistants:

```
/plugin marketplace add Princeton-Digital-Laboratory/pdl-agentic-assistants
/plugin install eddie-public-outreach-agent@pdl-agentic-assistants
```

## Setting it up

Nothing to copy. Install the plugin and ask for an article. Ed first looks in the organisation's store for a page titled "Ed · organisation configuration" and reads every address from it, so once that page exists, nobody in the organisation is asked to set anything up. On first use, when it does not exist, he creates it from `domain-contract/organisation_config.md` and fills it in: he searches the store for each page he needs, asks you to confirm what he found, and asks for the rest one or two at a time. Without a connector to the store, he keeps the same values in a local `domain_config.md` instead. Anything you cannot supply falls back to what the package carries, and the draft says so.

| File | Required | Holds |
|---|---|---|
| `organisation_config.md` | Required, once per organisation | Template for the organisation configuration page in the store: practice reference, outreach overview, glossary, the two ledgers, practice open decisions, approver, default author and domain |
| `domain_config.md` | Optional | The configuration page's address, or overrides for one project |
| `terminology_glossary.md` | Required, shared across agents | A pointer to the one shared glossary page; never a copy |
| `agent_roster.md` | Optional | A pointer to the programme's agent roster |
| `open_decisions.md` | Running log | Pointers to the domain's open questions and the practice open decisions page |

## Setting it up once for the agent

Copy the two files in `ledgers/` into the organisation's store, beside the other agents' ledgers, and put their addresses on the organisation configuration page with the name of the approver for public outreach. One pair per organisation, across every domain, author and session.

## Standards position

No external standard anchors public outreach writing. The organisation's practice reference governs where it speaks. Where it is silent, Ed follows the fallback writing discipline in this package and says so. For stories he follows the `write-story` workflow and the author's voice pages.

## Where it sits

Ed assumes no other agent exists or has run before him, and the package declares no dependency on another package. He carries his own copies of the `pdl-fact-check` and `pdl-reference-finder` specifications. He sits in the Agentic Assistant program outside the Specification Driven Development chain, like Vulcan.
