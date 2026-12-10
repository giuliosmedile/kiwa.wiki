**`kiwa-kit` shows and changes the KIWA configuration, and holds the shared rules every other `kiwa-*` skill loads.**

You rarely start it. The other skills read its files on start. You invoke it to answer "which models will KIWA use?" or to change them.

## What it contains

```
skills/kiwa-kit/
  SKILL.md          config keys, plan layout, CLI contract, irreversible steps, the cheap profile, the "when invoked directly" flow
  orchestration.md  model tiers, worker roles, spawning, escalation, guardrails, spend log
  kiss.md           engineering rules, document caps, reply shape
```

Every `kiwa-*` skill does two things on start:

1. Reads `kiss.md` and `orchestration.md`.
2. Reads the config once and resolves style, language, output folder and tiers. It announces nothing unless a tier fell back to `inherit` for a reason you should know.

Details live elsewhere: [Orchestrator and Cost Tiers](Orchestrator-and-Cost-Tiers.md), [KISS Style](KISS-Style.md), [Artifacts and Layout](Artifacts-and-Layout.md) (the `plan/` tree, defined in `SKILL.md`), [CLI Plan Tooling](CLI-Plan-Tooling.md) (how skills call `check`, `next`, `freeze`, `claim`, `metrics`).

## What the skill reads

Four files, in order. Later keys win and tables deep-merge:

| # | File | Scope | Touched by installer |
|---|---|---|---|
| 1 | `_kiwa/config.toml` | team answers (committed) | yes |
| 2 | `_kiwa/config.user.toml` | your answers and model tiers (gitignored) | yes |
| 3 | `_kiwa/custom/config.toml` | team overrides | never |
| 4 | `_kiwa/custom/config.user.toml` | personal overrides (gitignored) | never |

Keys the config view cares about: `kiwa.style`, `kiwa.prose`, `orchestration.roles.<role>`, `orchestration.tiers.<tool>.<tier>`, `orchestration.escalate`. The full key list is on [Configuration](Configuration.md).

No `_kiwa/` folder (skills linked by hand)? Defaults apply and everything still runs.

## What you can ask it

| Say | What happens |
|---|---|
| "configure kiwa", "which models will kiwa use" | it shows the table below |
| "set model tiers" | it changes the model behind `mid` or `low` |
| "run reviewers on my session model" | it sets `orchestration.roles.review = "top"` |
| "change kiwa style" | it sets `kiwa.style` to `kiss` or `standard` |
| "use simple technical English" | it sets `kiwa.prose` to `ste80` (`plain` turns it off) |

When invoked directly, `kiwa-kit`:

1. Resolves the config and lists the role agents that exist, with their `model:` (Codex: `model` plus `model_reasoning_effort`). AGY shows presets, not model ids.
2. Shows one table: role, tier, model, source. The source is a `_kiwa/` config file, a custom override, a role agent, detection, or `inherit`, with the reason.
3. Flags any role agent whose model disagrees with the config. That agent is stale.
4. Asks what to change, in the [KISS reply shape](KISS-Style.md#the-reply-shape).
5. Writes the change (next section).

Illustrative reply:

```
**kiwa-kit · config** — claude-code · style kiss

| role | tier | model | source |
|---|---|---|---|
| scout | low | haiku | _kiwa/config.user.toml |
| research, implement, test, check | mid | sonnet | _kiwa/config.user.toml |
| review | top | inherit | _kiwa/custom/config.toml |

Decide:
1. Change anything? — (a) no ← recommended  (b) models  (c) style

Next: answer like `1a`.
```

## Where changes go

| Kind of change | File it writes |
|---|---|
| personal model choices | `_kiwa/custom/config.user.toml` |
| team choices (style, roles) | `_kiwa/custom/config.toml` |

It never edits the installer-managed files. Afterwards it tells you to run:

```bash
npx kiwa-cli install --action quick-update   # regenerates the role agents, keeps all answers
```

Examples of what lands in the custom files:

```toml
# _kiwa/custom/config.toml (team)
[kiwa]
style = "standard"

[orchestration.roles]
review = "top"          # reviewers on the session model
```

```toml
# _kiwa/custom/config.user.toml (personal)
[orchestration.tiers.claude-code]
low = "sonnet"          # scouts on Sonnet instead of Haiku
```

To re-scout the machine for agents and models without changing anything, run `npx kiwa-cli scout`. Run `npx kiwa-cli install` for the guided choice. Both are covered on [CLI Installer](CLI-Installer.md).

## Rules it fixes for all skills

- **Config layering** as above, so every skill resolves the same values.
- **Layout:** `docs/` is input only (KIWA never writes it); everything KIWA writes goes under `plan/`. Both names are the `core.input_folder` and `core.output_folder` keys.
- **Mechanics are scripts, not tokens:** skills run the plan CLI (`node _kiwa/bin/kiwa.js <cmd>`) instead of working things out by reading. `✖` errors must be fixed or put to you; `▲` warnings are reported, not blocking.
- **Guard hook:** in Claude Code and Codex, a hook can refuse edits to frozen intent. See [Frozen Intent and Guards](Frozen-Intent-and-Guards.md).
- **Irreversible steps:** one definition for every skill. A revert of the code would not undo them: a destructive or data-rewriting migration, data deletion, an external side effect, a deploy trigger. An additive migration with a working downgrade is not one.

## See also

- [Orchestrator and Cost Tiers](Orchestrator-and-Cost-Tiers.md): what the tiers and roles in the table mean
- [KISS Style](KISS-Style.md): the `kiwa.style` setting and the reply shape
- [Configuration](Configuration.md): every key and layer
- [CLI Installer](CLI-Installer.md): `install`, `scout`, `status`
