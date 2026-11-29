# Sources and curation

How this collection takes skills, scripts and MCP servers from sources, and keeps them current with `tbx`. Agents do all file changes. The user reviews and decides. The file formats are specified in the tbx repository (docs/design/collection-format.md, docs/design/adapters.md); this page is the working procedure.

## How a skill travels from a source to an agent

1. **Source.** A git repository (`sources.json`: `url`), or a paid vendor's API (`api`: an adapter). Reviewed first in `CATALOG.md`.
2. **Recipe.** `tbx import` records parts in `plugins/<plugin>/recipe.json`: which upstream path, at which revision, placed where in the plugin, with digests of what was taken (`input`) and what was built (`output`). The collection holds recipes, never the skills themselves (authored plain folders such as `demo-tools` are the exception).
3. **Source cache.** Git sources are blobless clones in `~/.cache/toolbox-sources/<id>.git`; a paid source is a snapshot repository `<id>.snapshots` there, one commit per fetch.
4. **Build.** `tbx build` (and every command that needs a plugin) copies each part from the cache at its revision, applies the recipe's adjustments (renames, `names`, `descriptions`, links between plugins) and stores the plugin in `~/.cache/toolbox/builds/<plugin>/<key>`. Each part is reported as exact, adjusted (the output differs from the recorded one), drifted (upstream content differs from the recorded input) or blocked.
5. **Toolbox.** `toolboxes/<name>.json` names plugins. A project pins toolboxes (`.agents/toolbox.json`).
6. **Install.** `tbx use` / `tbx sync` write the built plugins into the project for each harness (`.agents/skills/`, `.claude/skills/`, MCP config, trust), journaled, and record what they wrote in `.agents/toolbox.receipt.json`.

On a new machine: clone the collection, `tbx source token <id>` for each paid source, then `tbx sync` in a project builds what it needs.

## Layers

| Layer | File | Purpose |
|---|---|---|
| Catalog | `CATALOG.md` | Reviewed sources by category: what each one offers, at the reviewed commit. Nothing is installed from it, and it does not record what the collection took (see "Where state lives"). |
| Sources | `sources.json` | Each source that the collection takes parts from. |
| Plugins | `plugins/<plugin>/plugin.json`, `recipe.json` | The plugin's manifest (Agent Plugins 1.0; `version` moves when its built contents change) and its recipe: `parts`, plus the adjustments `names`, `descriptions`, `summaries` and `about`. A plugin can combine parts of several sources. |
| Toolboxes | `toolboxes/<name>.json` | Named lists of plugins. |
| Project MCP servers | `servers/<id>.json` | MCP servers with `install: project`. `tbx mcp add <id>` installs one in a project. |
| Vendor adapters | `adapters/<id>.json` (optional) | Overrides an adapter bundled with tbx, for the same id. |
| Friction | `~/.local/state/toolbox/friction.jsonl` (per user, not in the collection) | Dated notes from use: a skill misfired, was not picked, or gave poor advice (`tbx report --skill`). |
| User settings | `~/.config/toolbox/config.json` (per user, not in the collection) | `reviewer`: the model for `tbx upgrade --review` (`{model, thinking}` for Pi, or `{command}`); no default. `collections`: the collections tbx reads together, in order (the first one wins on a name). |

The user-level agent skills `toolbox` (a project's state) and `toolbox-curate` (organizing collections) come with tbx (`tbx agent-skill install`), not from the collection. The conventions for curating this collection are in `AGENTS.md`.

Rules:

1. Categories belong to the catalog headings and to the plugins. They do not belong to sources. One source can supply several plugins.
2. A collection of unrelated parts upstream (a "collection" source) has one catalog entry under "Collections". The entry lists its parts of interest. Never import such a source whole. A plugin folder made to travel together (an Agent Plugin with `plugin.json`, such as `plugins/<name>` in a skills repository) may be imported whole.
3. Only parts that Agent Plugins 1.0 can express are imported: skills (with their scripts and references), shared folders and files of a plugin, and MCP servers. Harness-specific parts (Claude Code subagents, slash commands, hooks, output styles; Codex prompts) are recorded in the catalog as "not portable".
4. A secret never goes into a file in the collection. MCP servers get secrets from environment variables.
5. An MCP server that affects the project as a whole (browser control, documentation lookup, design tools, component registries) has `install: project`. It is never bundled into a plugin. It is installed separately in each project that needs it, with `tbx mcp add <id>`, from `servers/<id>.json`. The catalog records it so that its review is not repeated.
6. Skill names: keep the upstream name. Rename on import (`--as`) only when the name is generic (`prototype`, `teach`, `tdd`, `code-review`) or already used in the collection; prefer a prefix that says the domain (`ui-prototype`). References to the old name inside the plugin are updated with it.
7. Upstream text: keep it unchanged, so that updates stay easy to compare. The only edits are the recipe's adjustments, re-applied on every build: renames (from each part's `to`), `names` (a skill name in backticks or bold replaced, for skills that were renamed or replaced) and `descriptions` (a frontmatter description replaced: shorter for Claude Code's description budget, and saying which neighboring skill to use otherwise). `summaries` are one-line summaries for `tbx skills` and `.agents/toolbox.md`. After editing these by hand, run `tbx adapt <plugin>`: it rebuilds the plugin and records its new outputs. `about` says what the adjustments do and states the plugin's curation policy in a few lines (for example, which neighbor wins where two sources differ, or which upstream flow stays out and why); `move` leaves it with its plugin. Harness-specific frontmatter stays: `disable-model-invocation: true` hides a skill from the agent in Claude Code and Kimi Code (the user starts it), and Codex ignores it. A change that the adjustments cannot express belongs upstream (or in the owner's skills repository).
8. Access and publishing. Every source in `sources.json` has an `access`: `public` (anyone can fetch it), `premium` (paid: it needs a token) or `private` (personal: never published). The collection holds only recipes and reviews, never skill content: builds fetch it into each user's cache, and installed copies in projects are hidden from git like every generated file. Paid content never becomes public (user, 2026-11-26). The owner keeps two collections that tbx reads together: this public one (public and premium sources) and a private repository (`toolbox-private`) for personal ones. A source lives in one of them, never both. Someone without a membership gets the public parts of a toolbox, and tbx tells them which premium parts were left out and where to get access. Tokens are in the system's credential store, never in a file.

## Where state lives

Decided 2026-11-26 after an outside review (in the legacy store's history). The rule: a fact true at a commit is stored with that commit; current state is derived from the files `tbx` writes, never copied by hand; a judgment is made when it is needed and kept only as dated history.

| Information | Lives in | Held as |
|---|---|---|
| What a part does, portability, scripts, risks, how closely it was read, license | `CATALOG.md`, at the `reviewed` commit | Stored; `update` and `outdated` say when upstream moved on |
| How two parts relate ("a shorter form of `ce-noslop`") | `CATALOG.md` "Overlaps" | Stored |
| Which part is in which plugin, under which name, at which revision | `recipe.json` `parts` | Derived (`tbx catalog`, `tbx skills`) |
| A source rejected as a whole, with a reason and when to revisit | Catalog `verdict: skip` | Stored |
| Sources in use; adopted MCP servers | `sources.json`; `servers/<id>.json` | Derived |
| Plugin purpose | `plugin.json` `description` | Stored |
| Plugin policy ("Emil's rules win", "the tracker flow stays out") | the recipe's `about` | Stored, a few lines |
| Parts to look at later | `private/plan.md`, each with its trigger | Stored, deleted when done |
| Comparisons (which skill is better for a job) | Nowhere as current state; the dated review note in `private/NOTES.md` | Made when a review needs them |
| Observations from use | Catalog `trial`, `strengths`, `limitations` (dated); friction notes (per user) | Stored, dated, never rewritten |

## Catalog format

`CATALOG.md` has one `##` heading per category. Each source is a `###` entry in this exact form:

```markdown
### <Source name>

- **id:** `<kebab-case id, unique in the catalog>`
- **url:** <repository or documentation URL; for a source in one folder of a larger GitHub repository, `https://github.com/<owner>/<repo>/tree/<branch>/<folder>`, and `update` checks only that folder>
- **kind:** skills | mcp-server | collection | tool
- **license:** <SPDX id, or "none found">
- **maintainer:** <person or organization; "official" if it is the vendor of the service>
- **reviewed:** <YYYY-MM-DD> at commit `<short sha>` (snapshot `<short sha>` for a paid source; version `<x.y.z>` for a package)
- **summary:** <one or two sentences: what it does>
- **parts:**
  - `<upstream path or tool name>`: <what it is>; portable | not portable; <note>
- **risks:** <scripts, network access, required secrets, instructions that change agent behavior; "none found">
- **notes:** <dependencies on other parts, overlap with other entries>
```

Parts are the record of what a source offers, kept whatever is chosen. Every part that a review reads stays in `parts` with what it does, in enough detail to decide on it later without rereading the source. A part line holds facts at the reviewed commit only: what the part does, portability, scripts, dependencies, how it relates to other parts (or a pointer to Overlaps), and how closely it was read (`Not reviewed closely.` when only the upstream description was read). It holds no status: whether a part is in the collection comes from the recipes (`tbx catalog` shows it), and why the collection left it out is a fact about the part, a relation to another part (Overlaps), or a plugin policy (the recipe's `about`).

Optional, after use (dated observations from trials or real work, not from reading alone, and not a verdict: what a source is good at depends on the alternatives and the job):

```markdown
- **trial (<YYYY-MM-DD>):** <what was run, and what happened>
- **strengths (<YYYY-MM-DD>):** <what it did well, and the kind of job it fits>
- **limitations (<YYYY-MM-DD>):** <what it did not do, costs, rough edges; jobs to send elsewhere>
```

`kind: tool` is an application, library or service that agents use or that a skill sets up (for example an inspector, a CLI, a UI package). It is recorded so that agents can find it; `tbx` does not install tools. Instead of `parts`, it has:

```markdown
- **packages:** <package names and registry>
- **interfaces:** <library, CLI, MCP server (transport, tools), browser extension>
- **auth:** none | <what credential, and where it must live>
- **install:** <project dependency, global CLI, or app; `install: project` if it has an MCP server>
- **skills:** <source id> › <skill> for each skill that teaches it
```

For `kind: mcp-server`, `parts` lists the transport and the tools, and these extra fields are required:

```markdown
- **transport:** stdio (`<command and package@version>`) | streamable-http (`<url>`) | sse (`<url>`)
- **auth:** none | API key in env `<NAME>` | OAuth
- **tools:** <number of tools; large tool sets cost context in every session>
- **install:** plugin | project
```

`install: plugin` means that the server can go into a plugin's `mcp.json`. `install: project` means that it must not (rule 5).

Skip: a source rejected as a whole gets `- **verdict:** skip` after `reviewed`, with the reason in `summary` and when to revisit it in `notes`. `source add` and `mcp add` refuse it. No other verdict exists: a source is in use when `sources.json` lists it, and an MCP server when it has a `servers/<id>.json`.

## Catalog review procedure (agents)

For each source:

1. Read the repository at its default branch. Record the commit. Do not run its code.
2. Read the license file. If there is no license, set `license: none found`; import nothing from it until the user decides.
3. Read every `SKILL.md` that may be of interest, and the scripts that it calls. Check:
   1. Frontmatter: `name` and `description` exist, and `name` equals the folder name.
   2. Relative references stay inside the skill or the source's plugin root.
   3. Scripts: language, dependencies, network access, file writes outside the project.
   4. Instructions that tell the agent to ignore other instructions, to send data out, or to change configuration.
   5. Dependencies on parts that are not portable.
4. For an MCP server, also check:
   1. The maintainer. Prefer the official server of the service.
   2. Transport, and whether a remote URL exists. A remote server needs no local process.
   3. Authentication, and the names of the required environment variables.
   4. Number of tools.
   5. Whether the package is pinned to a version.
   6. Scope: whether the server affects the project as a whole. If it does, set `install: project` (rule 5).
5. Write or update the entry in `CATALOG.md`. Keep the entry form exact. Record the commit in `reviewed`: `tbx update` compares it with upstream. Describe every part read in the review, whatever the user decides later.
6. Add an entry under "Overlaps" at the end of `CATALOG.md` when two sources cover the same task.
7. Report to the user: new entries, the parts worth a decision, and the decisions that the user must make.
8. Record the user's decisions where they stay true: imports with `tbx import` (the plugin's `recipe.json`); a reason that is a fact about a part in its part line; a relation between parts in Overlaps; a plugin's policy in its recipe's `about`; parts to look at later in `plan.md`, with what should trigger the look; the review's story in `NOTES.md`. The catalog gets no decision lines.

## Plugins and toolboxes

Decided 2026-11-26. A project names only toolboxes; plugins are how the collection packs skills.

- **A plugin** holds skills that must travel together: they link to each other, share references or scripts, or have descriptions written against each other. Group by job, never by author or source. The collection's own skills and imported ones can share a plugin.
- **A toolbox** is a kind of work that you would name in a project (`tbx use ui-polish writing`). Its name is the stable interface: pins name it, so plugins can be split, merged or moved (`tbx move` updates the toolboxes) without changing a project.

Rules:

1. Create a toolbox when a project will use it, not for a kind of work that might come.
2. A toolbox with one plugin is normal when that plugin is one kind of work (`writing`, `engineering`). A toolbox has several plugins when a plugin is also used elsewhere (`motion` in `ui-new`, `ui-polish` and alone).
3. Combine toolboxes in the project; do not define a toolbox that is only the sum of others (`ui-design` was `ui-new` + `ui-polish` and was removed).
4. Keep each toolbox under about 7,000 characters of skill descriptions, so that two or three combine within Claude Code's shared budget (`doctor` warns at 10,000 per project). `tbx list` shows the size.
5. Split a plugin when a toolbox needs only part of it; merge plugins that no toolbox uses apart.
6. Every plugin is in at least one toolbox; `tbx list` warns about one that is not. Test plugins live only in test toolboxes, which stay out of the public collection.
7. Before removing or renaming a toolbox, find the pins that name it (`find <your projects folder> -path '*/.agents/toolbox.json'`); `sync` fails on a name that no longer exists.

## Reviews

Reviews start from an event, not from the calendar, at the smallest level that holds the question. Local checks come first; model calls are deliberate.

1. **Upstream pass (monthly, about 20 minutes, no model calls to detect).** Run `tbx update`. Ready changes (text-only skill changes, server versions) need no reading: `tbx upgrade` applies them after one `y` and commits (it never pushes: push the collection yourself). Changes that need review (new code or licenses in skills, a description the recipe replaces) go to the reviewer with `tbx upgrade --review` (a cheap model with no tools reads each one and recommends apply or hold; you confirm once), or you read them with `tbx upgrade --preview --diff` and apply with `--reviewed`; leaving them for later is fine, since skills are prose with no security fixes to chase. Afterwards: one line in `NOTES.md`; move a catalog entry's `reviewed` commit when its changed parts were re-read; `tbx sync` in the projects you work in. A quiet month ends after `update`.
2. **Plugin review (only when triggered).** Triggers: friction notes about its skills (`tbx report --skill <name>`), a new candidate for the same job, a `doctor` budget warning, or an upstream change of a member's purpose. Reads: the plugin's `tbx skills` list and its recipe's `names`, `descriptions` and `about`, the friction notes, `tbx catalog <job words>` (Overlaps), and full `SKILL.md` files only for the skills in question. Produces `import`, `drop`, `move` or `adapt` steps for the user, and changed overlap lines. The comparison goes into a dated `NOTES.md` entry and is not kept as current state. Run a routing test (docs/routing-test.md) only when descriptions in an overlap area changed.
3. **New source (only when needed).** When a real project lacks a skill, or a plugin review wants alternatives. Follow "Catalog review procedure".
4. **Harness or model change.** `doctor` warns about a newer harness; run `tbx verify --harness <id>` for that harness only. Re-run it after switching the default model.
5. **The process itself.** After three monthly passes, count what they decided and what they cost, and drop what nobody used.

## Project MCP server file

For an entry with `install: project` that is not `skip`, an agent writes `servers/<id>.json`, where `<id>` is the catalog id:

```json
{
  "name": "<id>",
  "description": "<one line>",
  "server": { "type": "streamable-http", "url": "<url>", "headers": { "Authorization": "Bearer ${env:NAME}" } },
  "env": { "NAME": "required | optional" }
}
```

1. `server` is one Agent Plugins 1.0 MCP server (`stdio`, `streamable-http` or `sse`). Pin a stdio package to an exact version (never `@latest`), so that it changes only through `tbx upgrade`, which takes the newest version at once (user, 2026-11-26).
2. A secret is `${env:NAME}`, as a whole env or header value, or `Bearer ${env:NAME}` in `Authorization` (the form of the draft SEP-2633). It is not allowed in `command`, `args`, `url` or `cwd`. Every `NAME` is declared in `env`.
3. Use the transport line of the catalog entry. Put flags that the review recommends (for example, opt-outs of usage statistics) in `args`.
4. `tbx mcp list` shows the files; `tbx mcp add` validates one before it changes the project.

## Commands

```sh
tbx source add <id> --url <git-url> [--license <spdx>] [--branch <name>]   # needs a CATALOG.md entry; fetched first
tbx source add <id> --api <adapter>          # a paid source (see "Paid sources")
tbx source list | fetch <id> | token <id> | approve <id>
tbx source fetch <id>                        # what a source offers: plugins (with their manifests) and skills
tbx import <id> <upstream-path>... --into <plugin> [--as <name>] [--description <text>] [--offline]
tbx check [--json]                           # the whole collection, offline
tbx build [--out <dir>] [--offline]          # build every plugin into the cache; report each part
tbx update [--json]                          # fetch sources and npm versions; summarize what can be upgraded
tbx outdated [--json]                        # the same from the cache, without network
tbx upgrade [<plugin|server>...] [--preview] [--diff] [--review] [--reviewed] [--yes] [--no-commit]
tbx adapt <plugin>                           # apply a hand-edited recipe (names, descriptions, summaries)
tbx drop <plugin> <skill>...                 # remove skills from a recipe
tbx move <plugin> <skill>... --into <plugin> # move skills with their recipe entries; toolboxes follow; an emptied plugin is removed
tbx create <toolbox> --plugins <a,b> | add-plugin <toolbox> <plugin> | remove-plugin <toolbox> <plugin>
tbx catalog [words...] [--full] [--json]     # search the catalog, with what the collection took
tbx list                                     # toolboxes with their description size; plugins in no toolbox
tbx report --skill <name> [--note <text>]    # log friction with a skill, or list it
```

Behavior:

1. `source add` requires a `CATALOG.md` entry with the same id that is not `skip`; the license defaults to the entry's.
2. `import` takes the newest commit of the source's branch (default: the remote's default branch). `tbx source fetch <id>` lists what a source offers, plugin by plugin. Each upstream path is one of:
   - a skill folder (`SKILL.md`), placed at `skills/<name>`;
   - an Agent Plugin (`plugin.json` naming the Agent Plugins `$schema`), imported whole into a new plugin: each skill is a part, and so is every other entry at its root (`scripts/`, `references/`, `LICENSE`, `mcp.json`), each at the same path;
   - a harness plugin (manifests such as `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `gemini-extension.json`, or a `plugin.json` without that `$schema`), imported whole: its skills (those its manifests list, else every skill below `skills/`), the root folders they link to, and license files. What only one harness uses (`commands/`, `agents/`, `hooks/`, the manifests) is left out and listed.

   A whole plugin's `plugin.json` comes from upstream (the Agent Plugin's, or the first harness manifest's name, version, description, license and author), named `--into`. No code from the source runs. Every path is checked first (the package check: frontmatter with a name and a description, links that stay inside, a valid manifest); errors stop the import, warnings are printed.
3. A plugin imported whole is followed (`follows` in its recipe): `outdated` lists a skill or folder added to it upstream, and a change of its description, as needing review; `upgrade --reviewed` (or `--review`) takes them in. This holds for every source, the owner's own included: to add a skill to your own plugin, add it in your skills repository, push, then `tbx update` and `tbx upgrade <plugin> --reviewed`. For a recipe that is not followed, import a new upstream skill by its path; `outdated` lists skills added to a reviewed source.
4. `--as` renames one skill: the folder, the frontmatter `name`, and the name in backticks in the other parts of the same source.
5. Relative links between skills (`../<skill>/...`) are rewritten when the target skill is renamed or lives in another plugin (`../../../<plugin>/skills/<skill>/...`; installed plugins sit side by side in every harness). Links to skills that are not imported stay as they are and are listed. When a later import adds the target, the earlier plugins are rebuilt and their versions move.
6. `import` stops if a folder contains symbolic links that resolve outside it, if the plugin already has a skill of that name, or if the path is already imported. It warns when another plugin has a skill of the same name (rule 6).
7. `update` fetches every source (paid ones with their token) and the npm versions of pinned servers and vendor installers; `outdated` reports from the cache without network. Per part: up to date, newer commit with this part unchanged, changed or removed upstream; for a changed part, the files that are not Markdown and license or notice files that changed, and whether upstream changed a description that the recipe replaces. Each part and server gets a class: ready (a text-only skill change), needs review (new code or a license file, a replaced description, a newer server version), kept (removed upstream). Per catalog entry it compares the `reviewed` commit with upstream and lists skills added, removed or changed since.
8. `upgrade` fetches first, prints the plan by class and applies the ready changes after one confirmation (`--yes` without a prompt, for an agent after the user approved). `--review` sends what needs review to the reviewer (user settings): a model run with no tools, no MCP, no skills and an empty working folder, which gets only the flagged diffs, marked as untrusted, and answers apply or hold per item, with a new description where upstream changed one; what it recommends is applied after the same confirmation. `--reviewed` adds everything that needs review, `--preview` writes nothing, `--diff` prints the upstream diffs. A part moves to the new revision and is rebuilt with the recipe's adjustments; a server gets its new version in `servers/<id>.json`. It then commits exactly the files it changed (it refuses when those already have uncommitted edits; `--no-commit` leaves them uncommitted). It never pushes.
9. Every command that changes a recipe rebuilds the plugins it affects and raises a plugin's patch version when its built contents change. Every build is checked as an Agent Plugin; one that fails is not cached or installed. `upgrade` commits; the curation commands (`import`, `adapt`, `move`, `drop`, toolbox edits) do not: review with `git diff`, commit and push.
10. `tbx check` checks the whole collection offline and changes nothing in it: every file decodes (an unknown key, most likely a misspelling, is an error), references resolve (toolboxes to plugins, recipes to sources), every plugin builds from the cache and passes the package check, toolboxes keep within the description budget (rule 4 of "Plugins and toolboxes") and have no skill name twice, and server files are valid. Run it after a hand edit, before a commit. Collection files start with a `$schema`, so an editor completes and checks hand edits too.

## Paid sources

A vendor that serves skills to members by token (no git repository) is read through an adapter: a JSON description of the request the vendor's own installer makes and how to read its response. Adapters ship with tbx (`adapters/` in its repository); this collection may override one in its own `adapters/`. The vendor's installer never runs.

```sh
tbx source add aiforui --api aiforui         # needs a CATALOG.md entry; prints the vendor's notes
tbx source token aiforui                     # reads the token hidden (or from a pipe) into the credential store
tbx source approve aiforui                   # allow sending it to the adapter's host (asked on first use otherwise)
tbx source fetch aiforui                     # fetch and list the skills
tbx import aiforui skills/<name> --into <plugin>
```

1. The token is stored as Keychain item `toolbox-<id>` (macOS `security`; `secret-tool` on Linux) and read only for the request. It goes only to the host the user approved for that adapter (approvals in `~/.local/state/toolbox/approvals.json`); the request never follows a redirect and has size and time limits.
2. Each fetch is checked (names, relative paths, a `SKILL.md` per skill) and stored as a commit in `~/.cache/toolbox-sources/<id>.snapshots`. The commit stands in for an upstream revision, so `import`, `build`, `update` and `upgrade` work as for git. When a recorded snapshot is gone (a new machine), `build` fetches the vendor's current version: if it matches the recorded input it is used; otherwise the part is drifted and waits for `tbx upgrade`.
3. HTTP 401 or 403 means the membership ended or the token changed; tbx prints the vendor's details.
4. `update` reports a newer installer version on npm; then re-read the installer and update the adapter in tbx.

## Formats

`sources.json`:

```json
{
  "sources": {
    "<id>": { "url": "<git-url>", "license": "<spdx>", "branch": "<optional branch>" },
    "<paid id>": { "api": "<adapter id>", "license": "<terms>" }
  }
}
```

`plugins/<plugin>/recipe.json` (full specification: tbx docs/design/collection-format.md):

```json
{
  "$schema": "https://raw.githubusercontent.com/mvellandi/toolbox/main/schemas/recipe.schema.json",
  "about": "<what the adjustments do; the plugin's policy>",
  "follows": { "source": "<id>", "path": "<upstream plugin folder>", "revision": "<commit whose manifest was last taken>" },
  "parts": [
    {
      "source": "<id>", "path": "<upstream path>", "to": "skills/<name> | <folder or file>",
      "revision": "<commit or snapshot>", "input": "git:<tree or blob id>", "output": "t1:<sha256 of the built part>",
      "importedAt": "<YYYY-MM-DD>"
    }
  ],
  "names": { "<old skill name>": "<new>" },
  "descriptions": { "<skill>": "<replacement description>" },
  "summaries": { "<skill>": "<one line>" }
}
```

`output` digests that start with `t0:` were recorded by the legacy CLI; a part gets a `t1:` digest when its contents next change.
