# Catalog

Reviewed third-party sources: what each one offers, at the commit it was reviewed. The entry form and the review procedure are in [docs/sources.md](docs/sources.md). Nothing is installed from this file, and it does not record what the collection took: `tbx catalog` shows that from the plugins' `recipe.json`, and `tbx outdated` lists entries whose source changed since the reviewed commit.

## Engineering workflow

Practice skills for designing, testing and debugging code. So far all from collections. Process skills that run a whole plan (Every's loop, Matt Pocock's tracker flow, pstack's mode) are compared with the owner's private planning plugin under "Planning, specs and staged execution" in Overlaps.

## UI design

## Writing

Prose for people: docs, READMEs, commit and PR text, posts, replies. All parts so far come from collections. Writing skill files for agents is not here: see the review group "Agent craft and launch" (aiforui `emil-writing-skills`, `emil-borrow-a-brain`; Matt Pocock `writing-for-agents`).

## Graphic design

Images made for content (articles, posts, docs, share cards): illustrations, explainer diagrams, mascots. Interface design is under UI design. Related entries elsewhere: Interface Craft `link-previews` (share images per page), the Figma MCP server's `generate_image` and `generate_vector_illustration` tools.

### Illo

- **id:** `illo`
- **url:** https://github.com/tmchow/illo-skill
- **kind:** skills
- **license:** MIT (with a NOTICE that asks for credit "Illo by Trevin Chow")
- **maintainer:** Trevin Chow
- **reviewed:** 2026-11-25 at commit `75c352e`
- **summary:** One skill, `illo`, that makes editorial illustrations with a recurring mascot in 17 print styles, for articles, blog posts and explainer diagrams. It generates images through an image model: it does not draw UI.
- **parts:**
  - `skills/illo`: the skill (781-line SKILL.md, 13 references, 2 bundled character images; description about 700 characters); portable; frontmatter is valid; extra fields `version`, `argument-hint`, `metadata.hermes` are ignored by other harnesses.
  - `skills/illo/scripts/illo.py`, `scripts/diagram_route.py`: Python 3 engine (3,100 lines, stdlib only; PyYAML 6.0.2 is optional for config and watermark); portable; the agent runs it on every render.
  - `skills/illo/scripts/repair-hermes-assets.sh`: repair helper for the Hermes host; not portable; Hermes only.
  - `gemini-extension.json`: Gemini CLI packaging; not portable; not needed.
- **risks:** The script calls the user's `codex exec` or `grok -p` CLI as a subprocess, which spends that subscription's quota, or calls `https://openrouter.ai/api/v1/*` with `OPENROUTER_API_KEY`, which costs money per image. It writes config and an API key to `~/.config/illo/config.yaml` (mode 600), outside the project and outside the store. It downloads character packs from `raw.githubusercontent.com/tmchow/illo-characters`. The skill sends the article text or idea to the image provider. It does not trigger on generic "draw" requests, only on "illo".
- **notes:** No overlap with other entries. A plugin that holds it needs `python3` on the machine (3.9 is enough). Every's `ce-promote` (Every collection) is a related content task but does not make images.
- **trial (2026-11-25):** one 16:9 image in a throwaway project, run by Claude following the installed skill. `illo.py doctor` found the Codex CLI (logged in, `image_generation` on) and chose the Codex backend with no config or key. `generate` took 58 seconds through `codex exec --sandbox workspace-write` (gpt-image-2): on-model mascot, both labels spelled right. It wrote the PNG (2.7 MB) and `manifest.jsonl` (holds the full prompt) into the project's `assets/<slug>-illustrations/`; Codex keeps its own session record and a copy in `~/.codex/`. Nothing was written to `~/.config/illo/`. Any agent can use it: the engine, not the agent, calls Codex.
- **strengths (2026-11-25):** A complete visual system, not a generic image generator: one recurring mascot acts out the idea, in one locked look per mascot (17 bundled styles), with palettes, a prompt recipe and a quality checklist. That method gave a usable image on the first try. Fits editorial art for articles, newsletters and docs: a hero image, one image per section, explainer diagrams drawn in the same style, 2-4 panel mini-comics, transparent mascot images. Custom mascots and community mascot packs keep a site's images consistent. Free per image with a Codex or Grok subscription; careful with keys and paid fallback.
- **limitations (2026-11-25):**
  - Every image is built around the mascot and a print look. Not for photos, product shots, icons, logos, UI mockups, formal diagrams or brand graphics without a mascot; those need another tool (none in the catalog yet; Interface Craft `link-previews` covers share images).
  - Heavy to load: SKILL.md is about 52 KB (about 13,000 tokens) on every use, with 240 KB of references read as needed; about 60 lines are for hosts we don't use (Hermes, Grok Bot, Muse, chat apps).
  - The agent assembles each long prompt by hand (mascot spec, palette hex values, style blocks); the script has no prompt builder.
  - Settings are per user (`~/.config/illo/config.yaml`), not per project. Workaround: one line in the project's `AGENTS.md`, e.g. "For illo here: palette `signal`, character `blot`, images in `public/illustrations/`".
  - Writes `manifest.jsonl` with the full prompt next to the images; ignore it in git if the prompts should stay private.
  - Possible upstream improvements, noted and not filed: project-level config, a prompt builder in `illo.py`, a shorter SKILL.md with the host-specific parts moved to references.

## Animation

### Transitions.dev

- **id:** `transitions-dev`
- **url:** https://github.com/Jakubantalik/transitions.dev
- **kind:** skills
- **license:** LicenseRef-Transitions.dev (custom). Skills and transitions: free use in personal and commercial projects, modify freely, but no redistribution of the library "or a substantial part of it". Tooling (`agent/`, `cli/`, `refine/`, `build/`, `scripts/`): MIT.
- **maintainer:** Jakub Antalik
- **reviewed:** 2026-11-25 at commit `ec4d48f`
- **summary:** A library of 38 CSS transition recipes (modal, dropdown, toast, tabs, number pop-in and others) with skills that apply them, polish existing motion against a motion-token scale, and fake "AI is generating this" loading states.
- **parts:**
  - `skills/transitions-dev`: the 38 recipes as Markdown plus `_root.css` motion tokens; portable; markdown and CSS only, no scripts.
  - `skills/transitions-polish`: scans existing motion for duration, distance, scale, blur and easing, and maps values to Transitions.dev's own token scale; portable; links to `../transitions-dev/SKILL.md`, so import both together. A second rulebook next to Emil's `improve-animations`, `review-animations` and aiforui `emil-animations` (see Overlaps "Motion polish"); fits a project that uses Transitions.dev's tokens as its design system.
  - `skills/transitions-ui-generation`: five "generating" effects (skeleton, text, image) as CSS and plain JS, with demo HTML and three JPEGs; portable; the JS is copied into the user's app, the agent does not run it. Fits interfaces of AI products.
  - `agent/skill` (`transitions-agent`): front end for the hosted Motion Agent; not portable in practice; `name` does not equal its folder name (`skill`), it runs `npx transitions-agent@latest` (unpinned, network), and fixes need a paid license key.
  - `cli/` (`npx transitions-dev add`): installer for the same recipes, Pro recipes behind sign-in; vendor code; `toolbox` copies the skill files instead.
  - `refine/` (`refine-live`): MIT tooling; vendor code. Not reviewed closely.
- **risks:** License: a private store copy for our own projects is within "install and run the skills in any coding agent", but the store must stay private, because publishing it could count as redistributing the library. `transitions-agent` reads `TRANSITIONS_AGENT_LICENSE` or `~/.transitions-agent.json`, opens a browser sign-up, and can write GitHub Actions workflows (`init-ci`). The three importable skills have no scripts that the agent runs and no network access.
- **notes:** Overlaps with Emil Kowalski's animation skills (see Overlaps). Transitions.dev gives ready recipes and tokens; Emil gives judgment and review rules. They can share a plugin, but `transitions-polish` and Emil's `improve-animations` both rewrite motion values, with different scales.
- **comparison with Emil (2026-11-25):** values mostly agree: dropdown and modal open 250 ms, close 150 ms (Emil 150-300 ms, exits faster); ease-out `cubic-bezier(0.22,1,0.36,1)` (Emil ease-out-quint `(0.23,1,0.32,1)`); enter scale 0.96-0.97 (Emil 0.95-0.97); stagger 40 ms (Emil 30-80 ms). They differ on side panels (400 ms open, 350 ms close; Emil keeps drawers at 200-300 ms) and on hover-out, where Transitions.dev uses a strong overshoot `cubic-bezier(0.34,3.85,0.64,1)` that Emil's rules would not.

### Lapse (animation inspector, paid)

- **id:** `lapse`
- **url:** https://aiforui.dev (members); packages on the private registry `https://aiforui.dev/npm/`
- **kind:** tool
- **license:** proprietary (aiforui.dev membership)
- **maintainer:** Emil Kowalski
- **reviewed:** 2026-11-25 from the skill `emil-ask-lapse` (aiforui snapshot `1ebf1df`); the packages were not installed or read
- **summary:** A drop-in animation inspector for web apps: slows every animation down, records an interaction as a "take", scrubs it frame by frame against the real DOM, names moments, diffs two moments or two builds, reports jank, and exports animation state for agents. Framework-neutral (React is one integration).
- **packages:** `@aiforui/lapse` (library, panel; entry points `/core`, `/panel`, `/install`), `@aiforui/lapse-mcp`, `@aiforui/lapse-playwright`; a Chrome extension.
- **interfaces:** MCP server (stdio, `npx @aiforui/lapse-mcp --cdp http://localhost:9222` to attach to a running browser, or `--launch`); tools `lapse_attach`, `lapse_goto`, `lapse_record_start`/`_stop`, `lapse_diff`, `lapse_export`, `lapse_inventory`, `lapse_inspect`, `lapse_screenshot_at`, `lapse_release`, `lapse_status`. It has no click or type tools: the agent's own browser tools interact, Lapse observes. Playwright adapter for CI assertions.
- **auth:** aiforui member token for the npm registry. The vendor says: project `.npmrc` gets only `@aiforui:registry=https://aiforui.dev/npm/` (safe to commit); the credential goes user-level, never as `${AIFORUI_TOKEN}` in the project file (pnpm 11 refuses it). Our variant without a plain-text token: user-level `~/.npmrc` with `//aiforui.dev/npm/:_authToken=${AIFORUI_TOKEN}` and the variable exported from the Keychain, as for Context7. Yarn Berry needs `npmScopes.aiforui` in `.yarnrc.yml`.
- **install:** project dev dependency; the MCP server would be `install: project` (`servers/lapse.json`), and agents then need `AIFORUI_TOKEN` (T3: provider environment) when `npx` fetches the package.
- **skills:** `aiforui` › `emil-ask-lapse` (install, panel, takes, moments, diffs, jank, MCP and Playwright use).
- **risks:** Private registry and paid token. A DOM take freezes the page's timers until released. Not yet tried.
- **notes:** Pairs with `emil-animations`: inspect what the motion is with Lapse, decide what it should be with the skill.

### DialKit (live tuning controls)

- **id:** `dialkit`
- **url:** https://github.com/joshpuckett/dialkit
- **kind:** tool
- **license:** MIT
- **maintainer:** Josh Puckett
- **reviewed:** 2026-11-25 from npm (`dialkit` 2.2.1) and the skill `interface-craft` (snapshot `fa35267`); the package was not installed
- **summary:** Live control panels (sliders, XY pads, color and image controls, spring and easing editors, presets) and a scrubbable animation timeline for tuning interface values while the app runs. React, Solid, Svelte, Vue and plain JavaScript.
- **packages:** `dialkit` on npmjs.org (public).
- **install:** project dev dependency; no MCP server, no secret.
- **skills:** `interface-craft` › `interface-craft` (`dialkit.md`, `dialkit-timeline.md`); `aiforui` › `emil-prototype` uses it for its controls.
- **notes:** Overlaps with Lapse only in name: DialKit sets values, Lapse inspects what happened.

## MCP servers

All servers below have `install: project`: they are never bundled into a plugin and are installed separately in each project that needs them (rule 5 in docs/sources.md). A server with a collection file `servers/<id>.json` installs with `tbx mcp add <id>`; `tbx catalog` shows which have one.

### Figma MCP server (remote)

- **id:** `figma-mcp`
- **url:** https://developers.figma.com/docs/figma-mcp-server/
- **kind:** mcp-server
- **license:** none found (hosted service under Figma's terms; no code is imported)
- **maintainer:** official (Figma)
- **reviewed:** 2026-11-25 at version `hosted (docs read 2026-11-25)`
- **verdict:** skip
- **summary:** Skipped because the user does not use Figma. Figma's official server. It reads design context, variables, screenshots and Code Connect mappings from Figma files, and the remote server can also write to the canvas (create files, edit layers, turn HTML or a live page into Figma layers).
- **transport:** streamable-http (`https://mcp.figma.com/mcp`)
- **auth:** OAuth
- **tools:** 44 (20 read, 15 write, 9 Weave). Large; every session pays for the schemas.
- **install:** project
- **parts:**
  - `streamable-http https://mcp.figma.com/mcp`: remote server; portable; no local process. A desktop server also exists at `http://127.0.0.1:3845/mcp`, read only, needs the Figma desktop app and a Dev or Full seat; not portable (depends on a local app).
  - read tools: `get_design_context`, `get_variable_defs`, `get_screenshot`, `get_metadata`, `get_code_connect_map`, `search_design_system`, `get_motion_context`, `get_figjam`, `get_comments`, `get_libraries`, `download_assets`, `whoami`, and 8 more; portable.
  - write tools: `use_figma`, `html_to_figma`, `generate_figma_design`, `create_new_file`, `upload_assets`, `generate_diagram`, `generate_image`, `generate_vector_illustration`, `send_code_to_figma`, `add_code_connect_map`, and 5 more; portable; write outside drafts needs a Full seat; `generate_image` and `generate_vector_illustration` spend AI credits.
  - `weave_*` (9 tools): paid Figma Weave workflows; portable; useless without a Weave account.
  - prompt `create_design_system_rules`: MCP prompt, not a tool; portable.
  - Figma's own Claude Code plugin (`figma@claude-plugins-official`): not portable; we would write our own `mcp.json` entry instead.
- **risks:** Write tools change real Figma files under the user's account. Figma says the remote server is free in beta and will become usage-based. OAuth runs in each harness on first use; Codex and Claude Code each need their own sign-in. Nothing is pinned: the hosted tool set can change without notice.
- **notes:** Recorded so that the review is not repeated. Revisit only if Figma comes into use.

### Chrome DevTools MCP

- **id:** `chrome-devtools-mcp`
- **url:** https://github.com/ChromeDevTools/chrome-devtools-mcp
- **kind:** mcp-server
- **license:** Apache-2.0
- **maintainer:** official (Google Chrome DevTools team)
- **reviewed:** 2026-11-25 at version `1.14.0` (commit `21ce572`)
- **summary:** Drives a real Chrome through DevTools: navigate, click, fill, screenshot, emulate devices and network, record performance traces with Core Web Vitals, read console and network requests, and inspect the DOM and CSS.
- **transport:** stdio (`npx -y chrome-devtools-mcp@<version> --no-usage-statistics --no-performance-crux`; the store pins an exact version)
- **auth:** none
- **tools:** 33 by default (63 with all opt-in categories; 3 with `--slim`)
- **install:** project
- **parts:**
  - default categories: input automation (10), navigation (6), emulation (2), performance (3), network (2), debugging (10); portable.
  - opt-in categories (`--category*` flags): memory, network mocks, extensions, third-party, WebMCP, PWA, WebAuthn; portable; leave off.
  - `chrome-devtools-cli` skill and CLI in the same repo: alternative to the MCP; not reviewed in depth; needs a global install.
- **risks:** Usage statistics go to Google by default; the transport line above disables them with `--no-usage-statistics`. Performance traces send URLs to the Chrome UX Report API unless `--no-performance-crux` is set. It starts a local Chrome with its own profile. It needs Node LTS and runs a downloaded npm package: pin the version, never `@latest`. 1.14.0 was released on 2026-11-24, one day before this review; a version a week or two older is safer to pin.
- **notes:** Overlaps with Playwright MCP and with the built-in browser of the harness (see Overlaps). Unlike Playwright MCP, it is the browser vendor's own server and adds performance traces and CSS inspection; it drives Chrome only.

### Playwright MCP

- **id:** `playwright-mcp`
- **url:** https://github.com/microsoft/playwright-mcp
- **kind:** mcp-server
- **license:** Apache-2.0
- **maintainer:** Microsoft (official for Playwright; not a service vendor)
- **reviewed:** 2026-11-25 at version `0.0.86` (commit `2337aff`)
- **summary:** Browser automation through Playwright's accessibility snapshots; works with Chromium, Firefox and WebKit. Microsoft's README now recommends its Playwright CLI with skills over this MCP for coding agents, because the CLI costs less context.
- **transport:** stdio (`npx -y @playwright/mcp@<version>`; the store pins an exact version)
- **auth:** none
- **tools:** 25 by default (24 core, 1 tab management); up to 72 with `--caps` (vision, pdf, devtools, network, storage, testing, config)
- **install:** project
- **parts:**
  - core tools (`browser_navigate`, `browser_click`, `browser_snapshot`, `browser_take_screenshot`, and others); portable.
  - opt-in caps; portable; leave off except `vision` if needed.
  - Playwright CLI with skills (separate repo `microsoft/playwright-cli`); not reviewed; the vendor's preferred route for coding agents.
- **risks:** Pre-1.0 version numbers; the tool surface changes often. Downloads browsers on first run. Accessibility snapshots of large pages cost much context.
- **notes:** Overlaps with Chrome DevTools MCP: Playwright adds Firefox and WebKit (Safari); Chrome DevTools MCP adds performance tracing. One browser server per project is enough.

### Context7

- **id:** `context7`
- **url:** https://github.com/upstash/context7
- **kind:** mcp-server
- **license:** MIT (the MCP client code; the documentation index is Upstash's hosted service)
- **maintainer:** Upstash (official for Context7)
- **reviewed:** 2026-11-25 at commit `41f538d` (npm `@upstash/context7-mcp` 4.8.0)
- **summary:** Fetches current, version-specific documentation and code examples for libraries (Tailwind, Motion, Radix, Next.js and others), so the agent does not code against outdated APIs.
- **transport:** streamable-http (`https://mcp.context7.com/mcp`)
- **auth:** API key in env `CONTEXT7_API_KEY` (optional; sent as `Authorization: Bearer`; without it the rate limits are lower)
- **tools:** 2 (`resolve-library-id`, `query-docs`)
- **install:** project
- **parts:**
  - remote server `https://mcp.context7.com/mcp`; portable; no local process.
  - stdio package `@upstash/context7-mcp`; portable; not needed when the remote URL works.
  - `ctx7` CLI with skills (`npx ctx7 setup`); not portable as set up, because the setup command writes harness config and runs OAuth; do not use it with the store.
- **risks:** Queries (library names and the task text) go to Upstash. The key must not go into a committed file: the project's MCP configuration must read `CONTEXT7_API_KEY` from the environment.
- **notes:** Not design-specific, but useful for UI libraries that change often. Small tool set. Emil's `pick-ui-library` names the libraries; Context7 gives their current docs.

### shadcn MCP server

- **id:** `shadcn-mcp`
- **url:** https://ui.shadcn.com/docs/mcp
- **kind:** mcp-server
- **license:** MIT
- **maintainer:** official (shadcn/ui)
- **reviewed:** 2026-11-25 at version `4.23.0` (commit `055aa6b`)
- **summary:** Browses, searches and shows examples of components and blocks in the shadcn/ui registry and in private registries configured in the project's `components.json`, and returns the `shadcn add` command to install them.
- **transport:** stdio (`npx -y shadcn@<version> mcp`; the store pins an exact version)
- **auth:** none for the public registry; private registries read tokens from env (for example `REGISTRY_TOKEN`) through `components.json`
- **tools:** 7 (`get_project_registries`, `list_items_in_registries`, `search_items_in_registries`, `view_items_in_registries`, `get_item_examples_from_registries`, `get_add_command_for_items`, `get_audit_checklist`)
- **install:** project
- **parts:**
  - stdio server `shadcn mcp`; portable; no remote URL exists.
  - `shadcn mcp init --client ...`: writes harness config for one client (`.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`; not Codex); not portable; a possible way to do the project install.
- **risks:** Fetches registry content over the network. The tools return install commands; the agent then runs `npx shadcn add`, which changes the project. The docs show `shadcn@latest`; pin the version.
- **notes:** Useful only in projects that use shadcn/ui; install it in those projects only.

## Collections

### Matt Pocock skills

- **id:** `mattpocock-skills`
- **url:** https://github.com/mattpocock/skills
- **kind:** collection
- **license:** MIT
- **maintainer:** Matt Pocock
- **reviewed:** 2026-11-26 at commit `6f7f783` (plugin version 1.3.2); first read 2026-11-25 at `d653911`; the only skill change between them (`domain-modeling/GLOSSARY-FORMAT.md`) was read with the core skills
- **summary:** 39 small engineering and productivity skills: grilling interviews, domain glossary and ADRs, TDD, bug diagnosis, spec-to-tickets flows, two-axis code review, PR writing. Short, composable, written to be adapted.
- **parts:**
  - `skills/productivity/grilling`: interviews the user in rounds over a tree of decisions; each question comes with a recommended answer, worded so "yes" accepts it; the agent looks up facts itself (subagent) and asks only for decisions; done when no branch is left open; portable; no dependencies.
  - `skills/engineering/domain-modeling`: keeps `GLOSSARY.md` (terms only, no implementation) and ADRs in `docs/adr/` current while designing; challenges fuzzy or conflicting terms, invents edge-case scenarios, checks claims against the code; writes an ADR only when a decision is hard to reverse, surprising and a real trade-off; supports several contexts through `GLOSSARY-MAP.md`; portable.
  - `skills/engineering/codebase-design`: fixed vocabulary for deep modules (module, interface, implementation, depth, seam, adapter, leverage, locality), the deletion test, testability rules; references `DEEPENING.md` (dependency categories, seam discipline) and `DESIGN-IT-TWICE.md` (parallel subagents design several interfaces, then compare); portable.
  - `skills/engineering/tdd`: red-green loop; tests only at seams agreed with the user first, one vertical slice per cycle; anti-patterns (implementation-coupled, tautological, horizontal slicing); references `tests.md`, `mocking.md`, `codebase-design` and `code-review` (refactoring belongs to review); portable.
  - `skills/engineering/diagnosing-bugs`: phase-gated debug loop: build a fast, deterministic command that goes red on this bug before any theory; reproduce and minimise; 3 to 5 ranked falsifiable hypotheses shown to the user; one-variable probes with tagged debug logs; regression test at a real seam; cleanup checklist; redact secrets; portable; ships `scripts/hitl-loop.template.sh` (40 lines of bash: shows steps and reads the user's answers in a terminal; no network, no file writes).
  - `skills/engineering/improve-codebase-architecture`: user-only; scans recent hot spots with a subagent for shallow modules, writes a self-contained HTML report of deepening candidates to the OS temp folder and opens it, then grills through the one the user picks; needs `codebase-design` and reads `GLOSSARY.md` and ADRs; portable.
  - `skills/engineering/wizard`: generates a bash wizard for steps only a person can do (third-party dashboards, credentials, CI secrets, one-off migrations): stages with progress, confirmation gates, hidden secret entry, idempotent `.env` writes, `gh secret`/`gh variable` writes; built from `template.sh`; ephemeral unless the user wants it committed; portable.
  - `skills/engineering/research`: starts a background agent with a fresh context that answers a question from primary sources (official docs, source code, specs) and writes one Markdown note with a citation per claim where the repo keeps notes; portable.
  - `skills/productivity/handoff`: user-only; writes a handoff document of the conversation to the OS temp folder for a fresh agent, with suggested skills, references instead of copies, secrets redacted; mentions "the Skill tool"; portable; see Overlaps "Handoff and retrospectives".
  - `skills/productivity/grill-me`, `skills/engineering/grill-with-docs`: user-only one-line wrappers that call `grilling` (and `domain-modeling`) through "the Skill tool"; Codex has no Skill tool. With `grilling` and `domain-modeling` available they add only a slash command.
  - `skills/engineering/code-review`: reviews changes since a fixed point on two axes, standards (the repo's documented standards, `CODING_STANDARDS.md`, `CONTRIBUTING.md`) and spec (the originating issue), in two parallel subagents, reported side by side; needs the tracker doc from `setup-matt-pocock-skills`; same name as the harness's built-in `/code-review`; part of the tracker flow below.
  - `skills/engineering/to-spec`, `to-tickets`, `wayfinder`, `implement`, `implement-spec`, `triage`: user-only tracker flow: `to-spec` turns the conversation into a spec on the issue tracker; `to-tickets` splits a plan into tracer-bullet tickets with blocking edges; `wayfinder` maps work too big for one session as decision tickets and resolves them one at a time; `implement` and `implement-spec` build from a spec or tickets (with `tdd` and `code-review`); `triage` moves issues and external PRs through triage roles and writes agent-ready briefs; all need `setup-matt-pocock-skills`. Same job as the owner's private planning plugin (see Overlaps "Planning, specs and staged execution").
  - `skills/engineering/setup-matt-pocock-skills`: user-only; configures a repo for the tracker flow: issue tracker, triage labels, domain doc layout; writes `docs/agents/*.md`, edits `AGENTS.md`/`CLAUDE.md`, can run `git remote add`; part of the tracker flow.
  - `skills/engineering/ask-matt`: user-only router: says which skill or flow fits a situation, reading each skill's `SKILL.md` first; useful only with most of the collection installed.
  - `skills/engineering/pr`: writes a PR body; partly copied from HumanLayer's `show-me` skill with credit in `CREDITS.md` (that repo's license not checked); portable. Not reviewed closely.
  - `skills/engineering/prototype`: builds a throwaway prototype to answer a design question (does a state model or logic feel right, what should a UI look like); portable; generic name. Not reviewed closely (overlap "Throwaway prototypes").
  - `skills/engineering/retro`: retrospective on a coding session; reads `GLOSSARY.md`/ADRs and mentions "the Skill tool"; portable. Not reviewed closely (overlap "Handoff and retrospectives").
  - `skills/productivity/teach`: user-only; teaches the user a skill or concept inside the workspace; generic name. Not reviewed closely (overlap "Teaching and explanation").
  - `skills/productivity/to-questionnaire`: user-only; turns a decision the agent cannot settle into a questionnaire for someone else to fill in; portable. Not reviewed closely.
  - `skills/productivity/wait-what`: user-only; re-pitches the last message when it did not land; same job as Every `wtf` (see Overlaps "Plain restatement").
  - `skills/productivity/writing-for-agents`: how to write skills and `AGENTS.md`/`CLAUDE.md`; see Overlaps "Writing skills".
  - `skills/misc/git-guardrails-claude-code`: installs a Claude Code `PreToolUse` hook in `.claude/settings.json` or `~/.claude/settings.json` that blocks destructive git commands; not portable.
  - `skills/misc/setup-pre-commit` (Husky, lint-staged, Prettier, type check, tests), `migrate-to-shoehorn` (test `as` assertions to `@total-typescript/shoehorn`), `scaffold-exercises` (Total TypeScript course folders): portable but project-specific.
  - `skills/in-progress/*` (8 skills): `chief-of-staff` (delegates to subagents, keeps a dated wiki), `claude-handoff` (hands the conversation to a background agent), `loop-me` (grills about workflows to build), `setup-ts-deep-modules` (dependency-cruiser module boundaries), `software-factory` (vocabulary for a software factory), `writing-fragments`, `writing-beats`, `writing-shape` (explore-then-shape article writing); unstable by the author's own label; `chief-of-staff` links to paths that do not exist in its folder.
  - `.claude-plugin/`, `agents/openai.yaml` in each skill: harness packaging; not portable; the `openai.yaml` files hold Codex display names and short descriptions (kept in imported skills; harmless).
- **risks:** 24 skills set `disable-model-invocation: true` (a Claude Code field; Codex ignores it, so Codex may invoke them on its own). 22 skills say "call the Skill tool", a Claude Code term (Codex finds the skill by name). `setup-matt-pocock-skills` changes `AGENTS.md`/`CLAUDE.md` and can run `git remote add`. `code-review` and `implement-spec` start parallel subagents in worktrees. No network calls in scripts; no instructions to ignore other instructions.
- **notes:** The spec and ticket flow overlaps the owner's private planning plugin (plans and stages with Linear). Skill names `tdd`, `teach`, `prototype`, `code-review` collide with pstack, Emil and the harness's built-in `/code-review`. `grilling`, `domain-modeling`, `codebase-design`, `tdd` and `diagnosing-bugs` share `GLOSSARY.md`, ADRs and the `codebase-design` vocabulary.
- **strengths (2026-11-26):** small skills with one job each and a clear "done" condition; `grilling` is the smallest interview skill across the collections; `diagnosing-bugs` forbids theorising before a red-capable loop exists, the step agents most often skip.
- **limitations (2026-11-26):** written for Claude Code first ("the Skill tool", `disable-model-invocation`); the larger workflows assume Matt Pocock's own issue-tracker setup.

### Every compound engineering

- **id:** `compound-engineering`
- **url:** https://github.com/EveryInc/compound-engineering-plugin
- **kind:** collection
- **license:** MIT
- **maintainer:** Every (Kieran Klaassen, Trevin Chow)
- **reviewed:** 2026-11-25 at commit `fcb5e3a` (plugin version 3.38.3)
- **summary:** 38 skills for a loop of brainstorm, plan, work, review and "compound" (write down what was learned). The core skills are one system: each reads shared references and config layers and calls the next, so they cannot be split cleanly.
- **parts:**
  - `skills/ce-brainstorm`, `ce-plan`, `ce-work`, `ce-code-review`, `ce-doc-review`, `ce-compound`, `ce-debug`, `lfg`: the core loop; portable as files, but not separable: each refers to 10 to 25 other `ce-*` skills and shared references (`ce-config-layers`, `ce-packs`, `ce-docs-root`); import all or none.
  - `skills/ce-noslop`: rewrites prose to remove AI tells while keeping facts; modes author, edit, detect; a register per reader; 44-rule catalog in `references/patterns.md`; portable; standalone (only mentions `ce-promote`).
  - `skills/wtf`: user-only; plain-language restatement of the last message, or of a file, link or passage; portable; mentions `ce-explain` and `ce-noslop`; ships `agents/openai.yaml` with Codex `allow_implicit_invocation: false` (fact X9).
  - `skills/ce-commit`: commit message writer; portable; standalone.
  - `skills/ce-polish`, `ce-test-browser`, `ce-dogfood`: browser QA and live UI polish; portable as files; depend on `ce-setup`, other `ce-*` skills, the `agent-browser` CLI, and a local server script (`live-endpoint.js`, 2,800 lines).
  - `skills/ce-proof`: publishes Markdown to proofeditor.ai; portable; sends documents to a third-party host.
  - `skills/ce-retro`, `ce-retune`: read session transcripts under `~/.claude/projects`, `~/.codex/sessions` and other harness folders; portable as files; read outside the project.
  - `.claude/commands/triage-prs.md`: Claude Code slash command; not portable.
  - `.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/` and 8 other harness folders, `src/` (Bun converter): harness packaging; not portable.
- **risks:** 62 bundled script files (52,000 lines: Python, Bash, Node; many are copies). `cross-model-*.sh` and `peer-job-runner.py` (copied into 6 skills) run `codex exec`, `claude -p` and other model CLIs as subprocesses, which spends other subscriptions and sends code to other models. `light-webserver.js` and `live-endpoint.js` start local HTTP servers. `ce-proof` sends documents to `https://www.proofeditor.ai`. `ce-sweep` reads Slack and email. Several scripts read `~/.acpx/config.json`, `~/.codex/config.toml`, `~/.gemini`. No instructions to ignore other instructions were found.
- **notes:** Overlaps with Matt Pocock, pstack and the owner's private planning plugin for planning, review, debugging and prose. Adopting the core loop means adopting Every's whole process; it would replace that plugin, not sit next to it.
- **strengths (2026-11-26):** `ce-noslop` is the most careful of the prose skills: three modes (author, edit, detect), a register per reader (replies, neutral repository text, the user's own writing with minimal edits), a 44-rule catalog with a false-positive floor, and an edit rule that keeps every fact and leaves passing sentences unchanged (a second pass changes nothing).
- **limitations (2026-11-26):** `ce-noslop` adds no voice; for public pieces that should sound like a person, `emil-unslop-writing` does. Its description and `wtf`'s name `ce-promote` and `ce-explain`, two other skills of the collection.

### PStack

- **id:** `pstack`
- **url:** https://github.com/cursor/plugins/tree/main/pstack
- **kind:** collection
- **license:** MIT (pstack's own LICENSE, Lauren Tan; the `cursor/plugins` repository has no root license)
- **maintainer:** Lauren Tan (poteto), published in Cursor's plugin repository
- **reviewed:** 2026-11-25 at commit `41e4009` (pstack version 0.15.48)
- **summary:** 59 skills for rigorous agent engineering: a "mode" skill with 22 playbooks, 24 one-page engineering principles, review and verification workflows, and prose rules. Written for Cursor; a generated Claude Code copy lives in `harness/pstack/claude-code/`.
- **parts:**
  - `skills/principle-*` (24 skills): one-page principles such as `principle-fix-root-causes`, `principle-subtract-before-you-add`, `principle-prove-it-works`, `principle-type-system-discipline`; portable; no scripts; `principle-explain-the-number` links to `benchmark-checklist`.
  - `skills/unslop`: user-only; 33 numbered rules that cut AI tells from prose; portable; standalone. A shorter form of Every `ce-noslop`'s rule catalog, with no mode or register (see Overlaps "Prose without AI tells").
  - `skills/technical-writing`: user-only; picks the document mode first (Diátaxis), then Google developer style, Simplified Technical English and Global English sentence rules; hands the AI tells to `unslop`; portable. The Cursor and Claude copies differ only by the Claude copy's link to `../../docs/harness/claude-code.md`, outside the skill.
  - `skills/typescript-best-practices`: TS rules with a patterns reference; portable.
  - `skills/how`, `why`, `teach`, `bro`, `in-your-own-words`, `reframe`, `sharpen`: explanation and prompt-sharpening skills; portable; `how` and `why` start subagents; `teach` runs `how` and `why`.
  - `skills/blast-radius`, `benchmark-checklist`, `correct`, `architect`, `tdd`: review and design checklists; portable.
  - `skills/statechart`: checks a TLA+ model and draws a Mermaid statechart; portable; TypeScript scripts; the first run installs Java and TLC with `mise` over the network.
  - `skills/show-me-your-work`: decision log in TSV; portable; `scripts/log.sh` writes only the given log file.
  - `skills/poteto-mode` (22 playbooks), `figure-it-out`, `arena`, `swarm`, `interrogate`, `no-comments`: multi-model and subagent workflows; not portable; they name Cursor models and the Task tool, and `no-comments` spawns the `comment-sicko` agent.
  - `skills/setup-pstack`: writes a model-choice rule to `~/.claude/rules/pstack-models.md` or Cursor rules; not portable; changes user-level config.
  - `skills/make-bot-ui`, `ketchup-video`, `recall`, `reflect`, `automate-me`: Cursor webhooks, Tailscale (`curl | sh` install), chat history in home folders; not portable.
  - `agents/comment-sicko.md`, `agents/poteto-agent.md`: subagent definitions; not portable.
  - `automations/benny/` (3 skills): Slack bug triage for Cursor Automations; not portable.
  - `harness/pstack/claude-code/`: generated Claude Code variant of the same skills (22 files differ, mostly tool and model names); the better import base for Claude Code; not checked for Codex.
- **risks:** The mode skill and multi-model skills route work to several paid models. `setup-pstack` and `automate-me` write to user-level config. `make-bot-ui` pipes a remote install script into a shell. The principles and prose skills have no scripts and no network access.
- **notes:** Overlaps with Matt Pocock (`tdd`, `teach`, code review) and Every (`ce-noslop` vs `unslop`, `wtf` vs `bro`). Two import trees: `pstack/` (Cursor wording) and `harness/pstack/claude-code/` (Claude wording); neither is written for Codex.

### Emil Kowalski skills

- **id:** `emil-kowalski-skills`
- **url:** https://github.com/emilkowalski/skills
- **kind:** collection
- **license:** MIT
- **maintainer:** Emil Kowalski
- **reviewed:** 2026-11-25 at commit `64eb3de`
- **summary:** 20 design-engineering skills, mostly animation (build, review, audit, remove, choreograph, performance) plus UI polish, gestures, mobile-web fixes, UI stress testing and library choice. Two skills are off-topic (Swift, Sonner).
- **parts:**
  - `skills/emil-design-eng`: the main philosophy skill (685 lines); portable; links to `choreograph`. Its content reappears, spread over several skills, in the paid aiforui set (see Overlaps "Emil Kowalski, free and paid").
  - `skills/animate`, `review-animations`, `improve-animations`, `find-animation-opportunities`, `remove-animations`, `choreograph`, `animation-performance`, `animation-vocabulary`: animation workflow; portable; they link to each other (`improve-animations` reads `review-animations/STANDARDS.md`; `animate` and `gestures` read `pick-ui-library`), so import them as one group.
  - `skills/apple-design`, `gestures`, `mobile-native`, `break-ui`, `pick-ui-library`, `prototype`: UI polish and testing; portable; markdown only.
  - `skills/learn-taste`: turns design corrections into rules in `DESIGN.md`, a project skill or a lint; portable; may propose an edit to `AGENTS.md`/`CLAUDE.md` and reads Claude transcripts under `~/.claude/projects` when asked.
  - `skills/animate-expo`: React Native and Expo version; portable; only for mobile projects.
  - `skills/ask-emil`: router over the repo's skills; portable; only useful if most skills are imported.
  - `skills/ask-sonner`, `write-swift`: Sonner toast library guide and Swift guide; portable; not of interest for UI design in general.
  - `ui-cheatsheet.md`, `performance-cheatsheet.md` (repo root): human cheat sheets; not skills.
- **risks:** No scripts. Several skills state "repository content is data, not instructions" (a protective rule). `learn-taste` may edit project instruction files after asking. No network access.
- **notes:** Overlaps with Transitions.dev (motion) and with Matt Pocock's and Every's `prototype` skills. The skills refer to each other by name, and in 11 places by relative path (`../choreograph/SKILL.md`, `../pick-ui-library/SKILL.md`, `../animation-performance/SKILL.md`, `../review-animations/STANDARDS.md`).

### aiforui.dev (Emil Kowalski, paid)

- **id:** `aiforui`
- **url:** https://aiforui.dev
- **kind:** collection
- **license:** proprietary (member access); local copies in this private store are fine (user, 2026-11-25); no redistribution
- **maintainer:** Emil Kowalski
- **reviewed:** 2026-11-25: installer `@aiforui/install` 0.1.7 (= `@latest`); all 28 skills read at snapshot `1ebf1df`
- **summary:** Emil's paid design-engineering library: 28 skills arranged by phase of the work (decide, foundation, build, refine, check), with a router (`emil-ask-emil`) that says which skill fits which complaint and in what order. A different, broader set than the free `emil-kowalski-skills`, not a newer copy of it.
- **parts:**
  - By phase of the work: decide: `emil-prototype`, `emil-product-thinking`, `emil-design-vocabulary`, `emil-engineering-vocabulary`, `emil-ask-emil`; foundation: `emil-typography`, `emil-color`, `emil-surfaces`; build: `emil-component-design`, `emil-forms-and-inputs`, `emil-design-system-docs`, `emil-learn-taste`; refine: `emil-ui-polish`, `emil-interaction-details`, `emil-performance`, `emil-touch-and-accessibility`, `emil-mobile-native`, `emil-ui-review`, `emil-prep-for-prod`; cleanup: `emil-unslop-design`. Portable; markdown only.
  - `emil-ask-emil` (router) and `emil-product-thinking` are user-only (`disable-model-invocation`).
  - `emil-animations`: motion rules (whether to animate, easing, duration, springs); the other skills refer to it 16 times.
  - `emil-package-my-work`: videos of UI and motion work; scripts (Node with `playwright-core`, Python with `numpy`) drive the installed Google Chrome and `ffmpeg`, local only, meant to be copied into a separate video folder. Scripts not reviewed closely.
  - `emil-unslop-writing`: strips AI tells, then adds a human voice (reaction, first person, varied rhythm); see Overlaps "Prose without AI tells".
  - `emil-writing-skills`: how to write skill files; see Overlaps "Writing skills".
  - `emil-build-a-tool`, `emil-get-creative`, `emil-borrow-a-brain`: aiforui's "getting more out of your agent"; user-only; `emil-borrow-a-brain` downloads a person's public corpus and writes a skill (example path `~/.claude/skills/<person>/`).
  - `emil-ask-lapse`: the guide to Lapse (see the tool entry `lapse`); tells the agent to install a private npm package and to store the token with `npm config set` (see risks).
- **risks:** The vendor installer (not used) writes into every detected agent and adds Codex `agents/openai.yaml` files. The API takes the token in the URL. `emil-ask-lapse` writes the token to `~/.npmrc` in plain text if followed. Several skills offer to add a line to `AGENTS.md`/`CLAUDE.md`, after asking. Paid content never becomes public (rule 8: private store remote, pre-push guard).
- **notes:** `toolbox` fetches with adapter `aiforui`, the same single request as the installer; no vendor code runs.

### Interface Craft (Josh Puckett, paid)

- **id:** `interface-craft`
- **url:** https://www.interfacecraft.dev
- **kind:** collection
- **license:** proprietary (membership; the installer is MIT); local copies in this private store are fine (user, 2026-11-25); no redistribution
- **maintainer:** Josh Puckett
- **reviewed:** 2026-11-25: installer `@interfacecraft/install` 0.1.0 (= `@latest`); both skills read at snapshot `fa35267`
- **summary:** Members' skills; the installer names Storyboard Animation (a readable animation DSL), DialKit (live tuning panels and a timeline) and Design Critique. DialKit itself is a public MIT npm package (`dialkit`), a project dependency.
- **parts:** (snapshot `fa35267`, 2026-11-25; the site lists four skills, the API sends two folders)
  - `skills/interface-craft`: one skill with a router (`/interface-craft storyboard | dialkit | critique`) over Storyboard Animation (`storyboard-animation.md`), DialKit 2.0 (`dialkit.md`, `dialkit-timeline.md`, `references/config-patterns.json`) and Design Critique (`design-critique.md`); portable; one unit (splitting it would mean editing upstream text, rule 7).
  - `skills/link-previews`: Open Graph / Twitter share images per page, with a dev-only tuning tool; portable; framework references for Next.js, static HTML and others.
- **risks:** The vendor installer (not used) writes to `~/.agents/skills` and links each skill into every detected agent at user level. Token sent as a Bearer header. Paid content never becomes public (rule 8).
- **notes:** `toolbox` fetches with adapter `interfacecraft`. Overlaps with Emil's motion skills (review, animation tuning).

## Overlaps

- **Grilling and requirements interviews:** Matt Pocock `grilling` / `grill-with-docs`; Every `ce-brainstorm`; the store's `mp-create-plan`. `grilling` is the smallest and has no dependencies.
- **Planning, specs and staged execution:** Matt Pocock `to-spec`, `to-tickets`, `wayfinder`, `implement-spec`; Every `ce-plan`, `ce-work`, `lfg`; pstack `figure-it-out`, `poteto-mode`; the owner's private planning plugin. Each is a whole process; two in one toolbox compete for the same requests.
- **TDD:** Matt Pocock `tdd`; pstack `tdd` and `principle-test-behavior-not-implementation`. Same skill name.
- **Debugging:** Matt Pocock `diagnosing-bugs`; Every `ce-debug`; pstack `principle-fix-root-causes` and the `bug-fix` playbook.
- **Code review:** Matt Pocock `code-review`; Every `ce-code-review`; pstack `interrogate`, `blast-radius`, `no-comments`; the harness's built-in `/code-review`. Same name as the built-in.
- **Prose without AI tells:** Every `ce-noslop` (neutral text and the user's own writing: three modes, a register per reader, 44 rules); aiforui `emil-unslop-writing` (public pieces: strips the tells, then adds a voice); pstack `unslop` (33 rules, a shorter form of `ce-noslop`'s catalog, no mode or register) and `technical-writing` (document structure; hands the tells to `unslop`). `ce-noslop` and `emil-unslop-writing` share most rules and differ by register.
- **Writing skills:** aiforui `emil-writing-skills`, `emil-borrow-a-brain`; Matt Pocock `writing-for-agents`; the store's own skill-writing practice. Review group "Agent craft and launch".
- **Product and idea work:** aiforui `emil-product-thinking`, `emil-build-a-tool`, `emil-get-creative`; Matt Pocock `grilling`; Every `ce-brainstorm`; pstack `figure-it-out`. Review group "Product and idea work".
- **Plain restatement:** Every `wtf`; pstack `bro`, `in-your-own-words`; Matt Pocock `wait-what`.
- **Teaching and explanation:** Matt Pocock `teach`; pstack `teach`, `how`, `why`; Every `ce-explain`. Same name `teach`.
- **Handoff and retrospectives:** Matt Pocock `handoff`, `retro`; Every `ce-handoff`, `ce-retro`, `ce-compound`; pstack `reflect`; Emil `learn-taste`.
- **Throwaway prototypes:** Matt Pocock `prototype`; Every `ce-prototype`; Emil `prototype` (UI variants behind a picker). Same name `prototype`.
- **Motion polish:** Emil `improve-animations`, `review-animations`, `animate`; aiforui `emil-animations`; Interface Craft `interface-craft` (Storyboard, DialKit); Transitions.dev `transitions-dev` (ready recipes; values mostly agree with Emil's, see the Transitions.dev entry) and `transitions-polish` (retunes motion to Transitions.dev's own scale). Two timing scales; routing between them was checked with docs/routing-test.md.
- **Interaction feel:** Emil `gestures`; aiforui `emil-interaction-details`. Gestures builds drag and swipe; interaction-details tunes delays, thresholds and timers of any input.
- **UI performance:** Emil `animation-performance` (one animation's frames); aiforui `emil-performance` (the whole UI).
- **UI review:** Emil `review-animations` (motion only); aiforui `emil-ui-review`, `emil-prep-for-prod`; Interface Craft Design Critique; Emil `break-ui` (worst-case data).
- **Emil Kowalski, free and paid:** aiforui `emil-mobile-native`, `emil-prototype` and `emil-learn-taste` share names with the free `mobile-native`, `prototype` and `learn-taste` but differ substantially; the free `emil-design-eng`'s content is spread over aiforui `emil-ui-polish`, `emil-animations`, `emil-component-design`, `emil-performance` and `emil-touch-and-accessibility`. The free animation skills (`animate`, `review-animations` and others) have no paid counterpart except `emil-animations`.
- **Inspect and tune motion (tools):** Lapse (inspect frames, diff moments); DialKit (set values live).
- **Browser control and visual QA:** Chrome DevTools MCP; Playwright MCP; Every `ce-test-browser`, `ce-dogfood`, `ce-polish` (agent-browser CLI); the harness's built-in browser and preview tools. Install at most one browser MCP server per project.
