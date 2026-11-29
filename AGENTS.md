# Curating this collection

The owner's public collection of tbx toolboxes. Agents change it with `tbx` (the `toolbox-curate` skill); this file holds the conventions that win over the skill. The working procedure, with the reasons, is [docs/sources.md](docs/sources.md): read its rules before importing or renaming.

## What belongs here

- **Public and premium sources only.** Private sources and anything personal go in the owner's private collection (`~/toolbox-private`). A source lives in one collection, never both.
- **Premium sources are references.** The recipes, the catalog entry and our own descriptions and notes are fine. The vendor's skill text never goes into a file, a commit, a message or a review here.
- **No skill content at all.** The collection holds recipes and reviews; builds fetch the content. Authored plain folders are the exception, and there are none here now.
- **Reviewed first.** A source gets a `CATALOG.md` entry before anything is imported from it.

## Names and sizes

- Keep upstream skill names. Rename (`--as`, or the part's `to`) only when a name is generic or already used, with a prefix that says the domain (`ui-prototype`).
- Toolboxes are named for a kind of work (`writing`, `ui-polish`) and stay under 7000 description characters (`tbx list`), so two combine in one project. A toolbox meant to be combined says so in its description ("Combine with other toolboxes: tbx use <toolbox> writing").
- Plugins group skills that are used together; every plugin is in at least one toolbox.

## Before committing

- `tbx check` reports no problems for this collection.
- No personal paths or private project names: this repository is public.
- Commits use the repository's own `user.email` (a GitHub noreply address); never change it.
- One commit per change, with a message that says why. Push only when the owner asks.
