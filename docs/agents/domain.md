# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the
codebase.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root: the glossary, versioned with the repo. Use its vocabulary
  everywhere.
- **`Wiki/ADR-Verzeichnis.md`**: the index of every architecture decision. Read it first, then open
  the ADRs that touch the area you're about to work in as `Wiki/ADR-NNNN.md`.

This repo has **no `docs/adr/` directory**. ADRs live in the project's GitHub wiki, of which `Wiki/`
is a local clone: a repository of its own, with its own remote, excluded from this one through
`.gitignore`. `Wiki/Home.md` carries the rules for writing one.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest
creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and
`/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## Where a new decision goes

The line runs between **process** and **state**: what has a completion stays an issue, what has none
goes into the wiki.

| | Place |
| --- | --- |
| Architecture decisions and their index | the wiki, cloned under `Wiki/` |
| Tasks, research briefs, decision tickets, specs, wayfinder maps | GitHub issue |
| Glossary | `GLOSSARY.md` at the repo root, versioned |
| Research findings | resolution comment on the research ticket |

A research finding is a dated snapshot, so it belongs on its ticket. A wiki page claims the present
tense and would have to be maintained, or it lies. A finding that carries a decision is cited by the
ADR through its `Herkunft` field.

Writing an ADR means: a new page in the clone, a row in `Wiki/ADR-Verzeichnis.md`, and a push on the
same day. The full rules are in `Wiki/Home.md`. Read it before writing your first one, because
nothing about the wiki's flat namespace, its branch, or its dead-link silence is guessable.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a
test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly
avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language
the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR 0007 (event-sourced orders), but worth reopening because…_

In code, name an ADR by its identifier in plain text ("ADR 0007"), never as a link. The wiki is
private; a URL would be a dead end for anyone without access, while the identifier still says that a
decision exists and can be asked about.
