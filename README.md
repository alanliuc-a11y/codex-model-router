# Codex Model Router

**English** | [Chinese guide](README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-7c3aed.svg)](LICENSE) [![Latest release](https://img.shields.io/github/v/release/alanliuc-a11y/codex-model-router?display_name=tag&color=06b6d4)](https://github.com/alanliuc-a11y/codex-model-router/releases)

Choose a capable model and reasoning effort before work begins. Select the recommendation yourself, then send `go`. The router does not silently switch models, change speed settings or guarantee fixed token savings.

## GPT-6.3 Astra and GPT-6.2 Sol

The router recommends **GPT-6.2 Sol** for ordinary multi-step work and **GPT-6.3 Astra** for demanding work. **GPT-6 Luna** covers mechanical tasks and **GPT-6.1 Terra** covers clearly bounded work. The earlier Sol 6.1 and Astra 6.2 are available on explicit request if supported by the picker. [Official model guidance](https://learn.chatgpt.com/docs/models)

## Step 1 — Paste the repository link and install

Send this to Codex:

```text
Install https://github.com/alanliuc-a11y/codex-model-router at v1.7.0. Read INSTALL.md first and ask me to click Plus / Pro 100 / Pro 200 / Pro 500 before installing. Preserve unrelated settings and the current reminder preference.
```

Click your subscription once; the chosen skill package remembers the strategy. Do not type a plan name. Native choice controls require a supported host tool; if unavailable, installation pauses and explains why. A README link alone cannot force a client dialog. A plan explicitly supplied with the install request skips the question. Other plans/API-key billing are not supported by this four-option installer.

| Choice | Package path | Strategy |
| --- | --- | --- |
| Plus | profiles/20-usd | GPT-6.2 Sol default. Apply the existing Astra effort mapping |
| Pro 100 | profiles/pro-100 | GPT-6.2 Sol default. Astra at the lowest adequate effort |
| Pro 200 | profiles/pro-200 | GPT-6.2 Sol default. Astra Medium/High for demanding integration |
| Pro 500 | profiles/pro-500 | GPT-6.2 Sol default. Astra High when costly rework merits it |

Astra use depends on task complexity and client availability. The legacy root package preserves existing generic Pro installations. [Install details](INSTALL.md)

### Download manually

Download the [v1.7.0 ZIP](https://github.com/alanliuc-a11y/codex-model-router/archive/refs/tags/v1.7.0.zip). Use the selected path above; install it under its manifest profile name in `<CODEX_HOME>/skills/`. Keep only one active router.

Keep `SKILL.md`, `GLOBAL-ROUTING.md`, `version.json`, `agents/`, `references/` and `scripts/` together. Back up an existing install outside skill discovery first. Install only one strategy.

From the installed skill folder:

**Windows PowerShell**

```powershell
.\scripts\global-routing.ps1
```

**macOS / Linux**

```sh
sh ./scripts/global-routing.sh
```

Use a working Python 3.10+ executable, with its full path if needed. Default Codex home is `%USERPROFILE%\.codex` on Windows or `~/.codex` elsewhere. Setup preserves unrelated rules/handlers and backs up changed files.

No hook setup, terminal commands or hook trust step is needed for default daily checks. The model resolves an available Python 3.10+ runtime after an accepted task. Missing runtime or approval never blocks the task. Background hooks are optional and require separate user review only if enabled. [Update details](references/updating.md)

## Step 2 — Use it

After installation and global setup, **type normally without a prefix on every message or conversation**. Mentioning a skill once is not a permanent switch; the global setup enables this behavior.

1. Describe your task.
2. Read the model and reasoning recommendation.
3. Select that combination in Codex.
4. Send `go` as a standalone message.

Example for the Plus strategy:

```text
Model: GPT-6.2 Sol; reasoning effort: Medium
Reason: This task needs coordinated changes and a verification pass.
Action: Choose the model and reasoning effort in the model picker, then send "go".
```

Use `$model-router-20` or `$model-router`, matching the install, only to force routing-only output. `go ahead` is not the confirmation token. Follow-ups inherit the whole unresolved task; do not keep Luna/Terra merely because the last task used it.

## Models and effort

| Work | Candidate | Typical start |
| --- | --- | --- |
| Mechanical extraction or an exact transformation | GPT-6 Luna | Low/Medium |
| Bounded source-grounded writing, charts/screens, defined app flow or scoped known-cause fix with concrete checks | GPT-6.1 Terra | Medium; Low for modest judgment |
| Dense but bounded visual detail | GPT-6.1 Terra | High |
| Everyday multi-step work, synthesis and code changes beyond Terra's gate | GPT-6.2 Sol | Medium; Low for explicit modest work |
| Coupled features, ambiguity, unknown/repeated bugs or tracing a cause across systems | GPT-6.2 Sol | High |
| Exceptional single-domain depth or interacting causes | GPT-6.2 Sol | XHigh |
| Genuinely demanding integration/coordination or costly hidden failures | GPT-6.3 Astra | Low/Medium; High for weak validation/high stakes |

These are project starting points, not official defaults or measured equivalences. Luna needs one narrow explicit outcome, no investigation/design or coupled changes, and cheap direct checks. Terra excludes repeated unknown bugs, coupled lifecycle/role/permission/data-flow changes, conflicting evidence and costly hidden failures. A screenshot as step one does not make the whole task a Terra task.

Astra needs two genuine complexity signals plus demanding coordination, long dependencies or costly hidden failures. Routine delivery or multiple files alone is insufficient; no failed Sol run is required for an already demanding task.

### Subscription strategies

Use the four-strategy installation table above. Each chosen package contains its own rules and identity. All Pro strategies retain direct Astra routing when warranted; only Plus uses its existing conservation mapping. Legacy root model-router remains generic Pro, preserved for existing upgrades, and is not the new-install default. Model effort follows task difficulty, not plan rank alone.

### Availability and context

The reviewed Codex catalog includes Low through Max on the four active models. Ultra is available on Terra, Sol and Astra where supported and requires delegation authorization. Persistent on GPT-6.3 Astra is reserved for explicit requests and can consume substantially more tokens.

Codex defaults are 272,000 tokens for GPT-6.3 Astra and 500,000 for GPT-6.2 Sol. With ChatGPT sign-in, Astra 6.3 requires CLI 0.177.1 or later and Sol 6.2 requires 0.166.0 or later. Check the actual picker. [Model guidance](https://learn.chatgpt.com/docs/models) · [CLI compatibility](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)

## Updates — one sentence, no settings hunt

**From v1.7.0, the first confirmed task when a 24-hour check is due checks for a stable release.** Finish your task normally; a verified update notice appears at the end. Later accepted tasks reuse the local daily guard. No check happens before task confirmation or while the app is idle. This is model-invoked and has a small local-tool overhead; ordinary tool/network approvals still apply. Failed checks stay quiet and do not block work.

You can also send:

- `check router update` — check now, without upgrading.
- `update router` — authorize a backup-first, same-strategy upgrade.

If your installed version still checks the former repository, send `update router` when Codex shows the usual update notice. The [compatibility release](https://github.com/alanliuc-a11y/codex-model-router-gpt-6-1/releases/tag/v1.7.0) keeps your subscription profile and moves future checks to this repository. Detection follows the installed version's check schedule.

If the old updater cannot run, use this one-time migration request:

```text
Migrate my installed Codex Model Router to https://github.com/alanliuc-a11y/codex-model-router. Follow the one-time migration in references/updating.md. Keep my existing subscription profile, unrelated settings and background reminders. Back up and verify the installation.
```

This fallback uses the updater from the official tagged archive. After migration, the usual update commands use this repository. [Migration instructions](references/updating.md#one-time-migration-after-the-repository-rename)

Updates stage and verify the selected package, retain complete backups and roll back caught replacement failures. Hashes detect damage, not a compromised repository. Crashes or failed restoration may require manual recovery. Customized package files/Git checkouts require manual upgrades. [Testing and recovery](docs/update-testing.md)

No prompts or credentials are sent to GitHub, but public requests expose normal network metadata. Reminders are not OS push notifications or one-click installers. No notice means no verified newer release, not proof of a successful check.

Disable optional background reminders with `python scripts/router-update.py disable-hooks`; this does not disable daily confirmed-task checking. Ask Codex to turn off daily checks separately. Disable routing separately with the global script's `-Disable`/`--disable`. Use `-Preview`/`--preview` to preview routing changes. Disable both before uninstalling.

## Historical workflow screenshots

These authentic older captures show selection and confirmation, not current model choices. They were not relabeled as 6.2 captures.

![Historical Luna selection](docs/screenshots/en-01-switch-luna-light.png)
![Historical confirmation](docs/screenshots/en-02-confirm-go.png)
![Historical Sol confirmation](docs/screenshots/en-03-sol-confirm-go.png)
![Historical Astra selection](docs/screenshots/en-04-astra-switch.png)
![Historical Astra confirmation](docs/screenshots/en-05-astra-confirm-go.png)

## Validation and contributing

No fixed saving percentage or older benchmark relabeling. Updater/package tests do not prove model-routing quality. Use [routing acceptance cases](docs/routing-cases.md) on real tasks.

Run `python -m unittest discover -s tests -v`. The Skill Creator's `quick_validate.py <skill-folder>` checks structure. Release packaging uses `scripts/build-manifests.py`. Both strategies bundle `references/pricing-policy.md` and `references/updating.md`.

See [changelog](CHANGELOG.md), [contribution guide](CONTRIBUTING.md), [update acceptance](docs/update-testing.md) and the [MIT license](LICENSE).

Search terms: save Codex tokens · GPT-6.2 Sol · GPT-6.3 Astra · ChatGPT Plus · ChatGPT Pro · model routing · reasoning effort · update reminders.
