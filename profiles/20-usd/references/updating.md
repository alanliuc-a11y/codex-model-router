# Updates without setup commands

## Default: check after an accepted task

No background hooks are required for the default daily check. After the user confirms a pending substantive task, use a currently working Python 3.10+ runtime to run the installed helper:

`python scripts/router-update.py confirmed-check --confirmed --language en`

Use `--language zh` for Chinese output; `--codex-home` selects a custom home. Never invoke before confirmation, on routing-only turns, for meta questions, or because of a maintenance command. Do not cache a runtime path containing an app version. A missing runtime or tool permission must not block the task or trigger an automatic dependency installation. Ordinary tool/network approval requirements still apply.

Read the structured `notice` from a successful verified result, finish the task, then append that notice once in the response language. Do not announce an update merely from old conversation memory, an unavailable result, or a preselected option. No extra model confirmation gate is added. Do not duplicate a same-version notice already shown in the turn. A skipped/current/unavailable check normally stays quiet.

The helper stores its attempt timestamp under `cache/model-router/confirmed-check.json` and shares release data with optional hooks/manual checks. At most one routine attempt occurs per rolling 24 hours, across chats on this Codex home; failures and interrupted attempts are throttled too. Repeated invocations still incur a small local tool call but no due-time network request. Locks prevent simultaneous routine attempts. Network requests have bounded timeouts. Corrupt/future-dated timestamps recover conservatively. Read-only cache directories, offline errors and lock contention must not stop user work.

This is an instruction-driven feature: the model must invoke the helper in the accepted task. It does not run while Codex is idle, guarantee a check before the first recommendation, or prove that the desktop client has executed an optional hook. Respect an explicit user opt-out. No prompts/credentials/account data go to GitHub; public requests expose normal network metadata. Only validated stable releases from the managed repository count. No notice means no verified notice, not proof of a successful check.

## Two user commands

- Standalone `检查路由器更新` / `check router update`: run the installed `scripts/router-update.py check --force`, report the verified result in the user's language. This is read-only maintenance except the release cache and bypasses the daily throttle. Never upgrade or execute a waiting task.
- Standalone `更新路由器` / `update router`: run the installed `scripts/router-update.py update --confirm`, preserving the existing manifest profile. This separately authorizes upgrade, not a pending task. Report version, backup and optional hook review. A notice or routine task confirmation never grants upgrade consent.

These maintenance commands have no routing gate. Only exact standalone phrases qualify. Other explicit upgrade requests follow the ordinary task-confirmation workflow. Use an existing runtime; do not install one without permission.

## Installation and optional background hooks

Fresh installs enable the global routing instructions and daily confirmed-task policy; do NOT create hooks or ask users to find a hook settings page by default. Preserve an existing installation's reminder preference. To additionally enable background pre-routing reminders when explicitly requested, use `python scripts/router-update.py enable-hooks` with a working runtime. To disable ONLY those hooks, use `disable-hooks`; this does not disable daily confirmed-task checks. An explicit request to disable daily checks is a separate preference; do not interpret it as permission to delete other rules or hooks.

The optional cache reader and daily refresher run on UserPromptSubmit. Hooks require user review/trust of their exact definitions; changed definitions need review again. Never edit trust records, bypass trust or claim config writing proves client execution. Use only an entry actually available to that client (CLI: `/hooks`). Do not force users into a terminal to use ordinary routing, daily checks, manual checking or updating. If hook controls are unavailable, optional background reminders remain unverified; default confirmed-task checks still work. The stored hook runtime can become invalid after an app update: repair it only when requested; ordinary checks resolve their runtime anew.

Optional hook context may add one fourth routing line in the routing response language. It must not append a notice on a confirmation/execution turn; only the distinct confirmed-task result can supply an end-of-task notice. Freshly verified notices expire after seven days. Hook refresh, including failure, is cached for 24 hours. Manual force checks bypass it. No duplicate handler registration, new trust grants or automatic hook enabling on upgrade.

## Upgrade safety

Upgrade checks the stable release afresh, stages the active profile outside skills, verifies version/name/LF-normalized file hashes, backs up the old install and AGENTS.md/hooks.json, then replaces the package and managed global block. Preserve unrelated configuration and whether background reminders were enabled; never switch subscription tiers. Caught replacement failures restore the old install/config. A process/OS crash or failed restoration may require manual recovery. Keep backups outside skill discovery, never prune automatically.

Modified package files, linked managed paths and Git installs require manual handling. Hashes detect damage, not a compromised repository. Legacy v1.1.0 needs a one-time installer upgrade; installations from the former repository can use the migration below. New instructions may need a fresh conversation/reload. Repository publication/testing never authorizes upgrading the maintainer's actual installation, its rules, hooks or client settings; use isolated homes until separately requested.

Official hooks: https://learn.chatgpt.com/docs/hooks . Default daily checking does not use this hook mechanism.

## One-time migration after the repository rename

The official address is https://github.com/alanliuc-a11y/codex-model-router. Earlier updater builds validate the exact former release URL and may reject GitHub's redirect. Their daily reminder can therefore be quiet.

When the user explicitly requests an upgrade, read the installed version.json to determine the profile and actual Codex home. Download the fixed official [v1.7.0 archive](https://github.com/alanliuc-a11y/codex-model-router/archive/refs/tags/v1.7.0.zip) into a temporary directory outside active skills. Inspect the archive and extract to that isolated directory. Use the copy of `scripts/router-update.py` at the archive root:

```text
python scripts/router-update.py update --confirm --migrate-profile <installed-profile> --codex-home <actual-codex-home>
```

Use the existing Python runtime. The command verifies that the chosen installed manifest belongs to the previous repository, checks the current package before replacement, obtains the latest stable release from the canonical endpoint, and backs up the skill and configurations. Keep the installed profile. If the old package was locally modified, preserve it and handle its changes explicitly. Once migrated, the ordinary update commands use the new URL.
