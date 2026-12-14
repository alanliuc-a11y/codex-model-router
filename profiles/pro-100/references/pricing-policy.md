# Value and subscription policy

Reviewed 2026-12-14. ChatGPT subscription allowance, purchased credits and API-key billing are separate. Consider end-to-end usage and rework with the user's current settings.

| Model | Standard credits per million input tokens | Cached input | Output |
| --- | ---: | ---: | ---: |
| GPT-6 Luna | 2.5 | 0.25 | 12.5 |
| GPT-6.1 Terra | 25 | 1.25 | 125 |
| GPT-6.2 Sol | 50 | 2.5 | 250 |
| GPT-6.3 Astra | 200 | 10 | 1,000 |

Use Sol 6.2 as the default Sol across profiles. It has the same published Standard credit rates as 6.1 Sol, and OpenAI reports better efficiency and performance for 6.2 Sol. Actual usage depends on the task. The 6.1 Sol subscription long-context exemption applies only if the user explicitly selects that older model and the underlying billing qualifies.

Astra 6.3 and 6.2 have equal Standard credit rates. OpenAI estimates about three times as much included Astra usage with 6.3 versus 6.2 at Standard speed on the same Plus or Pro plan. This is an allowance comparison. Keep the complexity gate and assess actual model availability. Audio and video consume input tokens, and Persistent can use substantially more tokens. Leave speed and context settings to the user.

The install options are Plus, Pro 100, Pro 200 and Pro 500. Their distinct effort policies reflect the project design. Allowances and client/workspace availability vary. Keep the existing profile when upgrading, including legacy generic Pro.

Sources: [Codex pricing](https://learn.chatgpt.com/docs/pricing), [included Astra usage](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex), [GPT-6.2 Sol release](https://openai.com/index/introducing-gpt-6-2-astra-sol/), [GPT-6.3 Astra release](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra).
