# Domain config · public outreach agent

Optional. Ed reads the organisation configuration page first; this file only points to it or overrides its values for one project.

## Organisation configuration

```yaml
organisation_configuration: «»   # address of the "Ed · organisation configuration" page; found by its title when empty
```

## Practice

```yaml
practice_reference:   { address: «», version: «» }   # the organisation's guidelines for writing for the public
terminology_glossary: { address: «» }                # one shared page, never forked
```

## Outreach overview

```yaml
outreach_overview: «»   # the page listing every communication program page and every author voice page
default_author:    «»   # whose voice page applies when the session does not say
default_domain:    «»   # which communication program applies when the brief does not say
```

## Improvement ledgers and approver

```yaml
ledgers:
  pending:  «»
  approved: «»
approver: «»            # the named approver for public outreach
```

## Delivery

```yaml
draft_location: under the domain's communication program page   # none reachable: delivered in the session
```
