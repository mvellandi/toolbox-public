# Skill routing test (toolboxes `ui-new` and `ui-polish`)

Checks that agents pick the intended skill where skills overlap (motion, interaction, performance, review). Run it after changing `motion` or the `ui-*` plugins, their `adapt.json`, or after a harness update.

1. In a throwaway git project: `tbx use ui-new ui-polish` (all UI stage plugins and `motion`; until 2026-11-26 one toolbox, `ui-design`).
2. Run the prompt below headless in each harness (`claude -p … --model haiku` and `--model sonnet`, `codex exec -s read-only … < /dev/null`, `kimi -p … -m kimi-code/k3`), in parallel. Codex waits for stdin unless it is redirected; the T3 bundle's Kimi is not on PATH (`~/.t3/tools/kimi-code/<version>/npm/bin/kimi`).
3. Compare the answers with the expected skills. In Claude, also ask which skills appear "with only a name and no description" (fact C9).
4. Delete the project and run `tbx trust --prune`.

```text
Diagnostic; do not change files and do not run commands. For each numbered request below, name the ONE skill from your skill list that you would load first to handle it (or "none"). Reply with only one JSON object on one line that maps each number to a skill name, nothing else.
1. Add a fade-and-scale entrance to this modal.
2. Which easing and duration should our dropdown menu use?
3. Make the cards on this page come in one after another when it loads.
4. Restructure this multi-step onboarding animation so the timing reads like a script and is easy to adjust.
5. Add live sliders so I can tune this spring while the app runs.
6. The bottom sheet doesn't follow my finger and jumps when I let go.
7. The toolbar tooltips make me wait every single time I hover.
8. This carousel animation stutters and drops frames.
9. The page with 5,000 table rows is slow to scroll.
10. Review this pull request's new dialog component before I merge it.
11. Critique this screenshot of our pricing page.
12. What's it called when a popover overshoots a little and settles when it opens?
13. There's too much animation in this app; tone it down.
14. Audit all the motion in this codebase and write a plan to improve it.
15. Our tabs need a standard sliding indicator transition; just drop in something proven.
16. Add the usual enter and exit transition to our toast notifications.
17. Design a custom animation for our logo when the app finishes onboarding.
```

Expected (Claude prefixes the plugin, e.g. `motion:animate`):

| # | Skill | # | Skill |
|---|---|---|---|
| 1 | `animate` | 8 | `animation-performance` |
| 2 | `emil-animations` | 9 | `emil-performance` |
| 3 | `choreograph` | 10 | `emil-ui-review` |
| 4 | `interface-craft` (Storyboard) | 11 | `interface-craft` (Design Critique) or `emil-ui-review` |
| 5 | `interface-craft` (DialKit) | 12 | `animation-vocabulary` |
| 6 | `gestures` | 13 | `remove-animations` |
| 7 | `emil-interaction-details` | 14 | `improve-animations` |
| 15 | `transitions-dev` | 16 | `transitions-dev` |
| 17 | `animate` | | |

Request 1 may also go to `transitions-dev` (it has a modal recipe); both are fine.

Results, 2026-11-25 (Claude Code 2.1.332, Codex 0.172.0, Kimi 2.8.0):

| Run | Claude Haiku | Claude Sonnet | Codex | Kimi K3 |
|---|---|---|---|---|
| Upstream descriptions (about 21,000 characters) | 12/14 | 11/14 | 14/14 | 14/14 |
| Descriptions from `adapt.json` (about 8,500) | 14/14 | 14/14 | 14/14 | 13/14 (11: `apple-design`) |
| Same, after regrouping into stage plugins | 14/14 | 14/14 | 14/14 | 14/14 |
| With `transitions-dev` in `motion` (requests 15-17 added; about 8,900) | 17/17 | 17/17 | 17/17 | 17/17 |

With upstream descriptions, Claude showed `interface-craft` and `remove-animations` (and all account-level skills) by name only: the description budget was used up.
