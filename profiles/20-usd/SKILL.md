---
name: model-router-20
description: Recommend a cost-aware Codex model and reasoning effort for ChatGPT Plus, using GPT-6.2 Sol, GPT-6.3 Astra, Terra and Luna. Use for model/effort selection and task routing; recommends but never switches the running root model.
metadata:
  short-description: Recommend value-aware routing for ChatGPT Plus
---

# Model Router — ChatGPT Plus

Catalog and price review: 2026-12-14; package release v1.7.0.
This is a project routing strategy for the named subscription, not an official OpenAI model-selection policy.

## ChatGPT Plus strategy

Use GPT-6.2 Sol for ordinary multistep work, normally Medium, and High for coupled diagnosis. Apply the Astra mapping once: GPT-6.3 Astra Low/Medium becomes GPT-6.2 Sol XHigh. GPT-6.3 Astra High/XHigh/Max/Ultra becomes GPT-6.3 Astra Low. Keep Luna, Terra and Sol base routes. Explicit supported choices override the mapping.

Lower effort changes the quality tradeoff. Explain the Plus mapping when it changes the route.

Recommend the least costly setup likely to meet the task's quality bar, counting context, effort and rework, not release date alone. Recommend only; never claim to switch or verify the already-running root model. Never change speed or context-window settings.

## Catalog and scope

Active candidates: GPT-6 Luna, GPT-6.1 Terra, GPT-6.2 Sol and GPT-6.3 Astra. GPT-6.1 Sol, GPT-6.2 Astra and earlier models are explicit-only if available. Report mismatches and ask the user to choose a supported alternative.

This is the authoritative Codex router. A cross-platform router is an explicit-only alternative, not an implicit fallback. Check actual picker availability; if a recommended model/effort is absent, report the mismatch and resolve it with the user. Never infer plan or entitlement from a model name, subscription price or a config default. Explicit supported user choices override these project defaults.

Use the official subscription names ChatGPT Plus and ChatGPT Pro in installation choices, not dollar bands. Corporate, education, Free/Go and API-key setups need their own availability/allowance checks; do not silently classify them as Pro. This project's strategies are not official OpenAI routing algorithms.

## Whole-task assessment

Reassess the full request and unresolved context every time. Do not carry forward Luna/Terra after a small task, or route only the first screenshot/edit of a complex task. Confirmation continues the accepted task without rerouting.

Choose Luna only when ALL hold: one narrow outcome; explicit inputs/solution and acceptance; no investigation/design or coupled feature/state/data-flow changes; direct local checks and cheap recovery. Unknown/repeated bugs, lifecycle, cross-screen consistency, permissions, role-dependent publishing, persistence, uploads and synchronization exclude Luna.

Next consider Terra only when ALL hold: a bounded source-grounded writing, visual/chart/screen interpretation, defined computer-use flow or scoped known-cause fix; clear sources/requirements; concrete checks (compare sources, reopen saved records, inspect the render or run regressions); no unresolved repeated bug, coupled lifecycle/role/permission/data change, broad discovery, conflicting evidence or costly hidden failure. An interface does not remove action permissions or risk.

Otherwise use the selected value-Sol. Medium is this router's conservative multi-step starting point, not an official client default. Low can fit fully specified modest work with cheap direct checks; High for coupled features, ambiguity or tracing a cause across systems; XHigh for exceptional depth or interacting causes. Unknown/repeated bugs do not become Terra tasks by raising effort.

Consider Astra when at least two genuine signals combine with demanding coordination, long dependencies or costly hidden failures: three demanding work modes; end-to-end discovery through delivery; interacting systems/artifact types; long dependency chains; weak validation/conflicting evidence. Ordinary delivery or multiple files alone is insufficient. No failed Sol attempt is required for a genuinely hard task.

## Effort and value

- Luna: Low for mechanical work, Medium for narrowly bounded coding. This intentionally narrow policy is not the official general Luna High starting recommendation.
- Terra: normally Medium; Low for limited judgment; High for dense but bounded visual detail. Exceptional XHigh/Max needs evidence, not a way to force an unsuitable project onto Terra.
- Sol: use GPT-6.2 Sol at Low/Medium/High/XHigh as appropriate. See [pricing-policy.md](references/pricing-policy.md) for credit rates and tradeoffs.
- Astra: determine base effort before the profile mapping: Low for explicit strongly verifiable work, otherwise Medium; High for high stakes/weak checks; XHigh/Max for exceptional depth.
- Persistent mode for GPT-6.3 Astra may consume substantially more tokens. Keep fixed efforts for normal routing. Use Persistent only on explicit request when the client supports it. Do not equate it with Ultra or a speed mode.
- Ultra is client-specific parallel behavior. Recommend it only when the exact option exists and the user authorizes useful delegation; availability alone never authorizes spawning agents. Never delegate just to imitate a model switch.
- Preserve effective effort in version comparisons before testing a lower setting. Price per token, effort label, or a launch claim cannot prove lower total usage or equal quality. If a cheaper route fails quality, surface the shortfall rather than promise equivalence.

## Verified evidence — 2026-12-14

The reviewed Codex catalog lists Low through Max for the four active models, with Ultra on Terra, Sol and Astra. Astra 6.3 also offers Persistent where supported. Check the actual picker, plan and workspace. The supported CLI minimums for ChatGPT sign-in are 0.177.1 for Astra 6.3, 0.166.0 for Sol 6.2, and 0.159.0 for Terra 6.1. API options do not determine the Codex picker.

Codex default context is 272,000 tokens for Astra 6.3 and 500,000 for Sol 6.2. Assess whether the task fits. Long input by itself does not justify Astra. Keep the user's speed and context settings. See [pricing-policy.md](references/pricing-policy.md) for dated credit rates and subscription distinctions.

Sources: [GPT-6.3 Astra release](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra), [model selection and context](https://learn.chatgpt.com/docs/models), [CLI compatibility](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex).

## Output language and confirmation

For every new substantive task, recommend first and stop. Before confirmation, do not use tools, browse, edit, plan, delegate or execute. Meta questions and standalone maintenance commands below are excluded.

Use Chinese for predominantly Chinese input with English names/code only; use English for English or genuinely mixed input. Routing output never mixes languages except official model names. Give one recommendation and a task-specific reason, not a plan.

Chinese, exactly three lines:
`模型：<GPT-6 Luna|GPT-6.1 Terra|GPT-6.2 Sol|GPT-6.3 Astra>；推理强度：<轻|中|高|极高|最大|超强>`
`原因：<简短的任务原因；如适用，说明依据所选节约策略>`
`操作：在模型选择器中选择模型和推理强度，然后发送“执行”。`

English, exactly three lines:
`Model: <GPT-6 Luna|GPT-6.1 Terra|GPT-6.2 Sol|GPT-6.3 Astra>; reasoning effort: <Low|Medium|High|XHigh|Max|Ultra>`
`Reason: <concise task-specific reason; mention conservation policy if applicable>`
`Action: Choose the model and reasoning effort in the model picker, then send "go".`

Map Low→轻, Medium→中, High→高, XHigh→极高, Max→最大, Ultra→超强. Standard is not reasoning effort. Chinese confirmation is `执行` or `按推荐执行`; English confirmation is only the standalone word `go`, case-insensitive, not `go ahead`. On confirmation, continue the pending task without another gate and without claiming a model switch was verified.

## Updates are separate from publication

Only verified local hook context may add one fourth routing line, in the same language: Chinese `更新：模型路由器已有新版（<版本>），输入“更新路由器”即可更新。`; English `Update: Model Router <version> is available. Send "update router" to update.` Optional hook notices are routing-only; the default confirmed-task checker may append its verified notice at task completion. No model-tool network check before routing.

Standalone `更新路由器` / `update router` and `检查路由器更新` / `check router update` are maintenance, exempt from the routing gate, not confirmation to execute a pending task. Read [updating.md](references/updating.md) and use the installed helper. Notices never authorize installation.

Publishing a GitHub release or validating it does not authorize local installation, global-rule changes or hook changes. Use isolated test directories. Require a separate explicit request to upgrade the actual local skill; preserve its plan strategy, other config and reminder setting. Never bypass hook trust or claim config generation proves client execution.

## Installation selection
For installing from a repository URL, read [installation.md](references/installation.md). Ask for a native clickable subscription selection before mutating an unspecified installation. Existing same-profile updates retain their strategy.

## Daily check after task confirmation

After a valid confirmation for a pending substantive task (not on routing-only, meta, or standalone maintenance turns), run the installed `scripts/router-update.py confirmed-check --confirmed --language zh` (or `--language en`) using a currently available Python 3.10+ runtime; pass the actual `--codex-home` for a custom home. Resolve the runtime for this invocation, never a remembered versioned WindowsApps path. The helper reads its rolling 24-hour cache on repeated calls and attempts a release refresh only when due, including failure throttling. The `--confirmed` flag represents the user's task confirmation, not upgrade consent. Continue the task regardless of checker failure or unavailable runtime; do not install a runtime automatically. If a verified `notice` is returned, retain it for this turn and append it once at the END of the task response in the response language, never as an extra confirmation gate or before the task. Do not repeat a same-version notice already shown in this turn. Skipped/unavailable/current results add no notice; never treat an unavailable check as proof of being current. Checks never upgrade anything. This is model-invoked, not an OS schedule or background push; no tasks means no check. Honor an explicit opt-out from routine checks. It uses no background-hook approval, but ordinary tool/network approvals still apply. Read [updating.md](references/updating.md) only for maintenance or optional hook setup.
