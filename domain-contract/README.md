# Domain contract

These are templates. The filled-in files belong in the project, not in the package: the package carries only the empty templates, never an organisation's addresses.

Nobody has to copy them. On first use Ed creates any missing file from these templates in the folder connected to the session (asking where when there is none, or more than one), then asks for the values the task needs, searching the store first. He never takes a configuration value from the copies in this folder.

The organisation configuration page is the one that matters: one page in the store, created from `organisation_config.md`, carrying every address that makes the store reachable, the two ledgers included. `domain_config.md` is optional: it points to that page or overrides its values for one project. Every other file is a pointer to a page in the store, never a copy.

The author's voice pages and each domain's communication program page are not configured here: Ed finds them on the outreach overview page, whose address is in `domain_config.md`.
