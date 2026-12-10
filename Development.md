**How the KIWA repo is laid out, how to test and extend it, and how releases and this wiki are maintained.** Everything KIWA ships lives in `kiwa/`.

## Repo layout

```
kiwa/
  kiwa/                    KIWA: the `kiwa` npm package. Edit here.
  wiki/                    source copy of the pages of this wiki
  .gitignore
```

- **KIWA:** `kiwa/` (plus `wiki/`).
- **Baseline (history only):** the BMAD 6.12.4 install that KIWA was derived from and is measured against was committed once in `21f9ddc`: `_bmad/` (config, manifests, 5 Python helper scripts), the 29 `bmad-*` skills in `.claude/skills/` and `.agents/skills/`, and 29 pointer files in `.opencode/commands/`. It is comparison material, not KIWA, and the working tree may not contain it. The [size measurements](KIWA-vs-BMAD.md#measured-size) and any comparison run depend on that commit. Recover the files with `git archive b6cf242 .claude .agents .opencode _bmad | tar -x -C <empty-dir>`. BMAD writes its documents to `_bmad-output/` (the `output_folder` in `_bmad/config.toml`); that folder was never committed.
- **Generated, never edit by hand:** a target project's `_kiwa/`, `.claude/skills/kiwa-*` and role agents. They are copies made by the installer. Edit the source in `kiwa/`, then reinstall; edited copies are backed up to `_kiwa/_backups/` on update.
- **Ignored by git:** `node_modules/`, `*.tgz`, `_kiwa/config.user.toml`, `_kiwa/custom/config.user.toml`. The root `.gitignore` still lists `explainer/` and Python entries from before 0.5.0.

## The `kiwa/` package

```
kiwa/
  package.json             name kiwa-cli, version, bin kiwa, node >=20.19
  README.md  COMPARISON.md package docs; BMAD-vs-KIWA run protocol
  skills/                  the 9 kiwa-* skills, copied as-is into projects
  src/module.yaml          install questions -> _kiwa/config*.toml
  tools/installer/
    kiwa-cli.js            `npx kiwa-cli <cmd>`; loads every commands/*.js
    plan-cli.js            becomes _kiwa/bin/kiwa.js (plan commands only)
    commands/              install scout status uninstall | check next freeze claim metrics
    hooks/frozen-guard.js  becomes _kiwa/hooks/frozen-guard.js
    lib/
      installer.js         file plan, manifests, hooks, vendoring _kiwa/bin
      config.js            reads and writes _kiwa/config*.toml; role tiers
      scout.js             detects agents and models, suggests tiers
      role-agents.js       renders role agents per tool
      platform-codes.yaml  the 48 install targets
      plan.js plan-check.js metrics.js claims.js   plan tooling
      ui.js                prompts (@clack/prompts)
  test/                    installer.test.js, plan.test.js
```

Runtime dependencies: `@clack/prompts`, `commander`, `picocolors`, `smol-toml`, `yaml`.

## Run the tests

```bash
cd kiwa
npm install                                   # once
npm test                                      # node --test test/*.test.js
node --test --test-name-pattern=claims test/plan.test.js   # one test
```

Result on Node 22 at 0.11.0: 44 tests, 44 pass, 0 fail, about 6 s. The tests use the built-in `node:test` runner and drive the real CLI against temp directories.

- `installer.test.js` (16): scout and tier suggestions, role agents for each tool, install, update, quick-update, uninstall, hooks, and a check that every `` `assets/<file>` `` a skill mentions exists.
- `plan.test.js` (13): builds a small plan tree, then covers `check`, `next`, `freeze`, `metrics`, `claim`, lane trespass and the guard hook. Needs `git` on the path.

Try the installer from the checkout in a throwaway directory:

```bash
node tools/installer/kiwa-cli.js install --directory /tmp/try --tools claude-code --yes --no-scout
```

## How a skill is built

```
skills/kiwa-plan/
  SKILL.md              required
  assets/               templates the skill copies from (story-template.md, epics-template.yaml, ...)
```

- **Frontmatter:** exactly two keys, `name` and `description`. The description is one quoted line ending in trigger phrases ("Use when the user says ..."). OpenCode command pointers reuse it.
- **Discovery:** the installer takes every directory under `skills/` that starts with `kiwa-` and copies it whole to each tool's skills folder. Extra files ship automatically.
- **Body:** starts `# Kiwa <Name>`. Every skill except `kiwa-kit` then has an **On start** line pointing to `{skill-root}/../kiwa-kit/SKILL.md`. `{skill-root}` and `{project-root}` are placeholders the agent resolves.
- **Siblings:** skills read shared files from each other (`kiwa-kit/orchestration.md`, `kiss.md`; `kiwa-review/lenses/`, `triage.md`), so all nine always install together.
- **Templates:** refer to them as `` `assets/<file>` ``; the installer test fails if the file is missing.

## Add a platform target

Add an entry to `tools/installer/lib/platform-codes.yaml`:

```yaml
platforms:
  my-tool:
    name: "My Tool"
    preferred: false
    installer:
      target_dir: .my-tool/skills
```

- KIWA reads only `name`, `preferred`, `suspended`, `support`, `installer.target_dir` and `installer.commands_target_dir`. Other keys inherited from BMAD's schema (such as `global_target_dir`) are ignored.
- That entry gives **basic** support: skills install and run on one model. Check with `node tools/installer/kiwa-cli.js install --list-tools`.
- `commands_target_dir` writes one pointer file per skill (OpenCode uses `.opencode/commands`).
- **Full** support (`support: full`) also needs a renderer in `FORMATS` (`lib/role-agents.js`), a `HARNESSES` entry and a tier branch in `lib/scout.js`, and tests. A guard hook adds the tool to `GUARDED` in `commands/install.js` and add/remove functions in `lib/installer.js`.
- Worked examples: commits `541e4e2` (AGY) and `6d05ba5` (Codex). See [Supported Tools](Supported-Tools.md).

## Add a CLI command

Create `tools/installer/commands/<name>.js` (illustrative):

```js
module.exports = {
  command: 'hello',
  description: 'Say hello',
  options: [['--directory <path>', 'Project directory (default: current directory)']],
  action: async (opts) => { process.stdout.write('hello\n'); },
};
```

- `kiwa-cli.js` registers every file in `commands/` automatically. A thrown error prints `kiwa <name>: <message>` and exits 1; set `KIWA_DEBUG=1` for the stack.
- To also offer it as a plan command (`node _kiwa/bin/kiwa.js hello`), add the name to `COMMANDS` in `plan-cli.js` and to `CLI_COMMANDS` in `lib/installer.js`; add any new lib to `CLI_LIBS`. That CLI is vendored without npm, so only `yaml`, `smol-toml` and `picocolors` are available, and options must be `--flag` or `--flag <value>`.
- Add a test, then update the README, the CLI section of `kiwa-kit`, and `guide.md` section 9. See [CLI: Plan Tooling](CLI-Plan-Tooling.md) and [CLI: Installer](CLI-Installer.md).

## Versions and releases

- **One source:** `version` in `kiwa/package.json`. The installer reads it for `--version`, the install banner and the manifest (`_kiwa/_config/manifest.yaml`, `installation.version`), which `status` and updates read back.
- **Published:** on the npm registry as `kiwa-cli`. Publish from `main` with `npm publish` in `kiwa/`; `prepublishOnly` runs the tests first. A published version cannot be changed, so every publish needs a new `version`. No changelog. `npm pack --dry-run` shows `kiwa-0.10.2.tgz` (55 files, about 117 kB); the `files` field in `package.json` decides what ships (`LICENSE` and `README.md` always go).
- **Local use:** `npm pack` in `kiwa/`, then `npx --package=./kiwa-0.10.2.tgz kiwa install`.
- **Convention in the history:** a release is one commit titled `KIWA x.y.z: <summary>` that bumps `package.json`, updates README and `guide.md`, and adds tests. The body lists the changes and the test count.

| Version | Commit | Date | Change |
|---|---|---|---|
| 0.4.0 | `21f9ddc` | 2026-11-12 | Baseline: BMAD 6.12.4, KIWA draft (installer, scout, role agents), `explainer/` sources. 10 tests |
| 0.5.0 | `5c18f99` | 2026-11-12 | Deterministic plan tooling: `check`, `next`, `freeze`, `metrics`. `frozen_sha256` and `metrics:` in stories. Triage log gets a fixed vocabulary. `explainer/` removed. 18 tests |
| 0.6.0 | `7201e3d` | 2026-11-13 | Enforced review, tests-first build, claims, hooks. Evidence rule, `amend` route, security lens, `test` worker, `freeze --tests`, `claim`, exit evidence, vendored `_kiwa/bin`, guard hook, git pre-commit, full/basic support, `COMPARISON.md`. 23 tests |
| none | `541e4e2` | 2026-11-13 | Antigravity CLI (AGY) full support. Version stayed 0.6.0. 26 tests |
| 0.7.0 | `6d05ba5` | 2026-11-13 | Codex full support: `.codex/agents/*.toml`, guard on `apply_patch`, scout detection. 29 tests |
| 0.8.0 | `f0b08fd` | 2026-11-15 | `kiwa-loop`: unattended story loop whose gates are static checks (status, `check --story`, frozen-test hashes, verification commands, clean commit); `loop.verify` config key; `kiwa-build` reuses a given claim owner. 31 tests |
| 0.9.0 | `4bcea53` | 2026-11-24 | Cheap profile for feature-sized work (at most three CAPs, nothing irreversible): one epic and one feature story with no team question, small route on a mid-tier session, tests written with the code (frozen tests only for `security: true` or an irreversible step), one review of the whole feature (earlier stories of a multi-story epic get a security pass only), reviewers told which decisions are settled, short retro for a one-story epic. Skills and docs only: no CLI change. Experimental: run once, for cost and time only ([Experiment Results](Experiment-Results.md)). 31 tests |
| 0.10.0 | `b0c48c3` | 2026-11-24 | Frozen contract fields and approval provenance, after an external review and the B run of the experiment. `freeze --via checkpoint\|plan` writes `approved_via` and `contract_sha256` (`caps`, `rules`, `seams`, `checkpoint`, `security`, `frozen_tests`, `approved_via`); `check` adds `story/contract-changed`, `story/contract-unhashed`, `story/approved-via`, `story/baseline-unknown`, `story/security-untested`, and the doubled cap for a feature story; the guard also blocks contract-field edits and a `baseline_commit` rewrite. Frozen lines the orchestrator wrote without a checkpoint carry `[ASSUMPTION]` and are open to review (`decision-conflict:`); triage judges them on the merits. `kiwa-loop` requires `loop.verify` unless `--allow-no-verify`. Not yet measured in a run. 37 tests |
| 0.10.1 | `d723a4f` | 2026-11-24 | Review window and acceptance traceability. `check --story` prints the diff since the last feature review and whether a review is due: at the final story, or earlier once it passes `review.max_diff_lines` (default 1,500 changed lines; `0` reviews every story); stories record `review: feature \| security \| deferred`; `story/review-due` (parked by `kiwa-loop`), `story/review-vocab`. Acceptance criteria are numbered `AC-n` in the frozen block, tests name them as `<story id> AC-n`, and `story/ac-untested` lists the ones no changed test names (reported only). Not yet measured in a run. 39 tests |
| 0.10.2 | `9dee6a7` | 2026-11-24 | One definition of an irreversible step, in `kiwa-kit`: a step a revert of the code would not undo (destructive or data-rewriting migration, data deletion, external side effect, deploy trigger). An additive migration with a working downgrade no longer counts, so a feature that only adds a table can take the cheap profile. Skills and docs only. 39 tests |
| 0.10.3 | `1bb41be` | 2026-11-26 | Follow-up classes in triage (`defect`, `follow_up`, `preference`; the retro cannot accept with an open defect), `CONV-n` lines in the build spec for architecture conventions and SPEC guarantees, a hostile-input checklist in the edge-case lens, `kiwa.profile = auto\|full`. 40 tests |
| 0.11.0 | `f7e24b1` | 2026-12-04 | Decisions due in every epic's `EPIC.md` (`R-n` rows: point, source, decide-by story or `exit`, outcome). `check --story` errors while a point due before the story is open; `next` lists such a story as `waiting`; `freeze` refuses until every `decided` point is named by an `AC-n` line; a `done` epic needs every row `proved` or `accepted`, and exit evidence. Architecture review follows each asynchronous flow through delay, duplicate, restart, second attempt. 44 tests |

## Maintain this wiki

- The live wiki is the repository's GitHub wiki, a separate git repo (`kiwa.wiki.git`). `wiki/` in this repo holds the same pages. Nothing syncs them: change a page in both places, or copy the files from `wiki/` into a clone of the wiki repo and push.
- Page file names are the page names (`Review-and-Triage.md`, `_Sidebar.md`, `_Footer.md`).
- Style: no `# H1` (the wiki shows the title); one bold lead line, then `##` sections; ASCII diagrams only; end with `## See also`.
- Links between pages are relative with `.md` in `wiki/` (`[Parallel Teams](Parallel-Teams.md)`), so they work when browsed in the repo. The GitHub wiki needs them without the extension. When copying, strip it: `sed -E 's/\]\(([A-Za-z0-9_][A-Za-z0-9_-]*)\.md(#[^)]*)?\)/](\1\2)/g' Page.md`.
- Every claim must trace to a file in `kiwa/`. When docs and code disagree, the code wins; fix the doc.
- When you change behaviour in `kiwa/`, update the README, `skills/kiwa-help/guide.md` and the affected wiki page in the same commit.

## See also

- [KIWA vs BMAD](KIWA-vs-BMAD.md): why the baseline is kept in history, and how it is measured
- [Supported Tools](Supported-Tools.md): what full and basic support mean per tool
- [Configuration](Configuration.md): the `_kiwa/` files the installer generates
- [CLI: Installer](CLI-Installer.md): the commands you extend
