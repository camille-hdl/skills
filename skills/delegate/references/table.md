---
date: 2026-12-13
---

# Recommendation table

Compiled on 2026-12-13 from published evaluations, documentation, and local discovery commands. This update ran no inference request, agent, benchmark, or installation. Listings establish visibility, not access. Read the [benchmark notes](benchmark-notes.md) for discovery decisions, recommendation changes, and comparisons of Astra 6.3, Sol 6.2, and Fable 5.2.

## Evidence levels

- [T] is a measurement by an evaluator independent of the model vendor. The evaluator's tools, grading, and commercial interests can affect the result.
- [V] is a vendor statement or vendor-run evaluation. A launch page quoting another evaluator remains [V] until checked at the original source.
- [I] is an inference or routing choice, with its reason stated.
- No data means no applicable result was found. It is not a zero score.

Keep the model version, effort, benchmark revision, and harness together. Small gaps without uncertainty do not establish a winner. Routing tiers are [I]. A model's best API result does not rank every effort in its CLI.

## Catalog

Discovery on 2026-12-13 used Codex 0.177.4, Claude Code 2.1.346, and cursor-agent 2026.09.28-64d2043. Cursor's listing failed with `Authentication required`; its IDs below are historical observations from 2026-11-10. No login was attempted. Current provider documentation lists additional models in Grok Build, but does not confirm their IDs or access through this installed Cursor CLI.

| Model | Codex ID | Claude Code ID | Cursor observation | Default |
| --- | --- | --- | --- | --- |
| GPT-6.3 Astra | `gpt-6.3-astra` | N/A | Current CLI listing unavailable | Codex `medium` |
| GPT-6.2 Sol | `gpt-6.2-sol` | N/A | Current CLI listing unavailable | Codex `low` |
| GPT-6.2 Astra | `gpt-6.2-astra` | N/A | Current CLI listing unavailable | Codex `low`; previous generation |
| GPT-6.1 Sol | `gpt-6.1-sol` | N/A | Current CLI listing unavailable | Codex `low`; previous generation |
| GPT-6 Astra | `gpt-6-astra` | N/A | Current CLI listing unavailable | Codex `medium` |
| GPT-6 Luna | `gpt-6-luna` | N/A | Current CLI listing unavailable | Codex `medium` |
| GPT-6.1 Terra, candidate | `gpt-6.1-terra` | N/A | Current CLI listing unavailable | Codex `low` |
| Opus 5.5 | N/A | `claude-opus-5-5` | Historical `claude-opus-5-5-<effort>` | `medium` [V] |
| Sonnet 5.5 | N/A | `claude-sonnet-5-5` | Historical `claude-sonnet-5-5-<effort>` | CLI `medium`; API `high` [V] |
| Haiku 5.5 | N/A | `claude-haiku-5-5` | Historical thinking and No Thinking variants | API `medium` [V] |
| Fable 5.2 | N/A | `claude-fable-5-2`, requires CLI 2.1.321+ [V] | Historical `claude-fable-5-2-<effort>`, all NO ZDR | CLI `medium`; API `high` [V] |
| Grok 4.7 | N/A | N/A | Historical `grok-4.7-<effort>` | `high` [V] |

Pass effort explicitly. Codex lists `low`, `medium`, `high`, `xhigh`, and `max`. Astra, Sol, and Terra also list `ultra`, which delegates automatically. Only Astra 6.3 lists `persistent`. Neither mode is a default recommendation. Claude Code accepts `low` through `max`, including `xhigh`. Use exact versioned IDs, including Haiku, which has no help alias. Grok's documented range is `low` through `xhigh`.

Codex's default context windows are 272,000 for Astra 6.3 and 500,000 for Sol 6.2. The API documents 1,050,000 total tokens and 922,000 maximum input tokens for each [V]. These describe different configurations. See [harness.md](harness.md) for mode, access, and retention checks.

## Complexity and impact

Complexity increases in this order:

- Mechanical work extracts, renames, classifies, or transforms without a decision.
- A ready plan leaves a bounded implementation to execute.
- Long autonomous work has a ready plan and many unsupervised steps.
- Work without a plan requires the agent to choose the approach.

Impact is low when an error is quickly spotted and reversible, medium when it causes substantial rework, and high when it affects production, data, security, or a costly decision. Impact governs review [I]. It is not a benchmark score.

## User and project preferences

Read documented user and project preferences before applying this table. A preference can replace, restrict, or exclude a model, including for fallback and review. Report each preference applied. Keep those preferences out of these public reference files.

"Sol" now means GPT-6.2 Sol except where a row explicitly retains 6.1. Sol 6.2 replaces 6.1 for bounded implementation, medium planning, and moderate-stakes research. Its weaker repository Q&A prevents a blanket replacement.

Astra 6.3 `high` enters complex planning when the ChatGPT pool is preferred. It reaches the same reasoning-proxy tier as Fable 5.2 `high` at lower measured API cost. The previous statement that Astra has no recommended cell is withdrawn. Its old quota rationale no longer applies to 6.3. Other tasks still need their own comparisons.

## Recommendations

Use the catalog ID, explicit effort, and permissions from [harness.md](harness.md). Planning, research, and review use read-only access. Figures below are [T] unless marked otherwise; effort transfers and routing choices are [I].

| Kind | Complexity and impact | Model and effort | Harness | Evidence and reason |
| --- | --- | --- | --- | --- |
| Code | Mechanical | Luna `low` or `medium`; Haiku 5.5 `medium` for the Claude pool | Codex; Claude Code | [I] Low token cost and checkable output. FrontierCode measures feature work: Luna 4.1%/$0.023 and 16.1%/$0.092; Haiku 14.1%/$0.097. |
| Code | Ready plan, low impact | Luna `max`; Haiku 5.5 `xhigh` for the Claude pool | Codex; Claude Code | FrontierCode 22.7%/$0.174 and 22.9%/$0.226. Rails combined Luna 43.4%/$0.19. [I] Small FrontierCode gap keeps Luna first. Escalate failures. |
| Code | Ready plan, medium impact | Sol 6.2 `medium`; `xhigh` for harder work | Codex | FrontierCode 38.3%/$0.685 and 39.8%/$0.980 versus Sol 6.1 30.3%/$0.492 and 33.0%/$0.695. Native AA v2.1 45.4/$0.57 and 49.8/$0.90. [I] Bounded implementation, not repository Q&A. |
| Code | Long autonomous, medium impact | Opus 5.5 `xhigh`; Astra 6.3 `max` and Fable 5.2 `high` are candidates | Claude Code; Codex for Astra | Rails multistep Opus `xhigh` 72.1%, Fable `medium` 53.7%, Astra 6.2 `xhigh` 45.3%, Sol 6.2 `xhigh` 29.3%. No Astra 6.3 row. Vals long-build results support a candidate [I]. |
| Code | No plan or high impact | Fable 5.2 `high`; Opus 5.5 `xhigh` when Fable is excluded; Astra 6.3 `max` is a Codex candidate | Claude Code; Codex | FrontierCode: Fable 46.2%/$8.40, Opus `xhigh` 44.7%/$5.18, Astra `max` 44.1%/$4.56. Native AA: Fable `high` 58.2/$7.51, Opus `max` 58.2/$12.61, Astra `max` 55.3/$6.20. [I] Conflicting small gaps keep the incumbent. Independent review. |
| Planning | Simple and checkable | Luna `medium` | Codex | [I] Cost and checkability; no direct plan-quality test. |
| Planning | Medium, subscription-dependent | Sol 6.2 `max` on ChatGPT; Fable 5.2 `medium` on Claude if included, otherwise Opus 5.5 `high` | Codex; Claude Code | AA v5.0.2: Sol 57.3/$1.01, Fable 56.3/$3.80, Opus 51.8/$3.46. Astra 6.3 `medium` is a same-tier candidate at 57.2/$1.01. [I] No measured separation from Sol; no direct plan test. |
| Planning | Complex or high impact, subscription-dependent | Astra 6.3 `high` on ChatGPT; Fable 5.2 `high` on Claude; Opus 5.5 `xhigh` when Fable is excluded | Codex; Claude Code | AA v5.0.2: Astra 61.1/$1.95, Fable 61.9/$9.08, Opus `xhigh` 57.5/$6.05. [I] Astra and Fable share a proxy tier; pool preference decides, not a claimed 0.8-point winner. Check consequential assumptions independently. |
| Web research | Low stakes, lowest Codex draw | Luna `high`; Haiku 5.5 `medium` for the Claude pool | Codex; Claude Code, web enabled | Parallel 61.9/$33.1 and 62.9/$24.3 per 1,000 tasks. [I] Effort and CLI transfer are unmeasured. |
| Web research | Moderate stakes, cost matters | Sol 6.2 `high` | Codex, web enabled | Parallel 83.7/$111 versus Sol 6.1 70.4/$130. [I] Different search tools in Codex and unpublished exact effort. |
| Web research | High stakes or decisive synthesis | Opus 5.5 `high`; Fable 5.2 is a measured candidate, effort unreported | Claude Code, web tools | Parallel Opus 86.7/$1,058 versus Fable 86.9/$2,063 per 1,000 tasks. [I] Small gap without uncertainty keeps Opus. Astra 6.3 has no result; 6.2's 84.5 does not transfer. |
| Code review | Routine | Independent Opus 5.5 `high` up to its tier; Fable 5.2 `high` or Opus `max` for higher-tier authors; add Sol 6.1 `xhigh` for Anthropic-authored code | Claude Code; Codex | [I] Review transfers coding tiers. Opus `high` is below Astra 6.3 `high` and several stronger authors. Sol 6.1 stays for vendor diversity because 6.2 regresses on repository Q&A. Astra 6.3 `high` is an alternative cross-vendor candidate. |
| Code review | Security-sensitive | Same primary review; add Grok 4.7 `high` when access is confirmed | Claude Code; Cursor | Dam Secure 77.5% recall, $9.28/PR, 18m23s. [I] Specialist supplement. No 6.3 or Fable 5.2 PR-review result. Astra's cyber safeguards can block or end work [V]. |
| Prose for humans | Editing and simplification | A documented preference; otherwise Opus 5.5 `high` | Claude Code | [I] No reproducible direct reformulation comparison. The professional-output proxy remains the fallback. |
| Professional documents | Complex analysis and presentation | Opus 5.5 `high`; Sonnet 5.5 `max` alternative; Astra 6.3 `max` candidate for testable workbooks | Claude Code; Codex | AA-Briefcase v1.1 at `max`: Sonnet 1805, Opus 1790, Fable 1776, Astra 1753. Vals EMB favors Astra 78.2% versus Opus 75.8%, Fable `high` 77.4%. [I] Conflicting tasks prevent a general replacement. |

## Performance grids

### Planning proxies

AA Intelligence Index v5.0.2, API evaluation, accessed 2026-12-13. It combines nine evaluations; none grades a repository plan separately. These tiers transfer reasoning evidence [I]. Do not compare with v4 or the previous v5.0.1 snapshot as though the setup were unchanged.

| Tier [I] | Model and effort | Index [T] | API dollars/task [T] |
| --- | --- | --- | --- |
| Highest | Fable 5.2 `max`; Astra 6.3 `max` | 64.8; 64.0 | 26.54; 6.13 |
| High | Astra 6.3 `persistent` / `xhigh` / `high` | 63.0 / 62.2 / 61.1 | 18.53 / 2.74 / 1.95 |
| High | Fable 5.2 `xhigh` / `high`; Opus 5.5 `max` | 62.2 / 61.9; 59.1 | 14.83 / 9.08; 10.04 |
| Good | Opus 5.5 `xhigh`; Sol 6.2 `max`; Astra 6.3 `medium`; Fable 5.2 `medium` | 57.5; 57.3; 57.2; 56.3 | 6.05; 1.01; 1.01; 3.80 |
| Good | Sol 6.2 `xhigh` / `high`; Sonnet 5.5 `max` | 55.6 / 54.8; 54.7 | 0.65 / 0.56; 10.02 |
| Intermediate | Sol 6.2 `medium`; Opus 5.5 `high` / `medium` | 52.4; 51.8 / 48.3 | 0.41; 3.46 / 2.45 |
| Intermediate | Terra 6.1 `max` | 51.4 | 0.96 |
| Scoped | Haiku 5.5 `max`; Grok 4.7 `xhigh`; Luna `max` / `medium` | 36.5; 35.4; 27.9 / 18.5 | 1.87; 12.43; 0.20 / 0.046 |
| No local CLI | Gemini 4 Neon `xhigh` / `high` | 61.5 / 59.8 | 6.44 / 3.74 |

Sources: [AA Astra][aa-astra], [Sol][aa-sol62], and [Opus/Fable][aa-pair], embedded results. Other charts read this time: [Astra 6.2][aa-astra62], [Astra 6][aa-astra6], [Sol 6.1][aa-sol61], [Luna][aa-luna], [Haiku][aa-haiku], and [Grok][aa-grok]. The older models' current charts give Astra 6.2 `max` 62.2/$4.00, Astra 6 `max` 56.9/$7.09, and Sol 6.1 `max` 54.7/$1.46 [T]. Astra 6.3 improves reasoning over previous Astras; its gap from Fable does not establish a winner.

### Code

[Cognition FrontierCode 2.0][frontier2] grades mergeability across 132 private tasks. The [data][frontier2-data] were reread on 2026-12-13. Values are `new_score` in the named native harness. Several old rows changed since November 10; this is a new dataset snapshot, not evidence that an unchanged model improved. No uncertainty or run count is supplied there.

| Tier [I] | Model, effort, harness | Score [T] | API dollars/task [T] |
| --- | --- | --- | --- |
| Highest | Fable 5.2 `xhigh` / `max` / `high`, Claude Code | 50.2% / 48.2% / 46.2% | 17.73 / 55.87 / 8.40 |
| Highest | Opus 5.5 `max` / `xhigh`, Claude Code | 47.3% / 44.7% | 12.82 / 5.18 |
| High | Astra 6.3 `max` / `xhigh` / `high`, Codex | 44.1% / 43.9% / 39.3% | 4.56 / 2.89 / 2.22 |
| High | Astra 6.2 `max`; Astra 6 `max`, Codex | 44.2%; 44.0% | 5.97; 6.68 |
| High | Sol 6.2 `max` / `xhigh` / `high` / `medium`, Codex | 43.8% / 39.8% / 39.7% / 38.3% | 1.287 / 0.980 / 0.876 / 0.685 |
| High | Sonnet 5.5 `max`, Claude Code | 42.2% | 19.94 |
| High | Sol 6.1 `max`, Codex | 39.7% | 1.029 |
| Good | Sol 6.1 `xhigh` / `medium`, Codex | 33.0% / 30.3% | 0.695 / 0.492 |
| High | Fable 5.2 `medium`, Claude Code | 38.8% | 3.10 |
| Good | Opus 5.5 `high` / `medium`, Claude Code | 36.3% / 31.4% | 2.42 / 1.70 |
| Good | Astra 6.3 `medium`, Codex | 35.3% | 1.34 |
| Scoped | Haiku 5.5 `max` / `xhigh` / `medium`, Claude Code | 28.9% / 22.9% / 14.1% | 0.366 / 0.226 / 0.097 |
| Scoped | Luna `max` / `medium` / `low`, Codex | 22.7% / 16.1% / 4.1% | 0.174 / 0.092 / 0.023 |

Tiers group nearby configurations for routing [I], not statistical equivalence. Astra 6.3 `low` scores 18.3%/$0.74 and has no mechanical-work recommendation.

[AA Coding Agent Index v2.1][aa-code] combines FrontierCode-AA 2.0, Terminal-Bench 4.1, and SWE-Atlas-QnA-AA. Each task has three attempts. Its new suites supersede the November v1.5 and v2.0 grids. This is separate from Cognition's native FrontierCode run.

| Configuration | Index [T] | API dollars/task [T] | Evaluated CLI |
| --- | --- | --- | --- |
| Fable 5.2 `high` / `xhigh` / `max`, Claude Code | 58.2 / 58.5 / 55.7 | 7.51 / 15.47 / 44.22 | 2.1.291 reported; see gap below |
| Opus 5.5 `max`, Claude Code | 58.2 | 12.61 | 2.1.280 |
| Sonnet 5.5 `max`, Claude Code | 56.3 | 11.40 | 2.1.280 |
| Astra 6.3 `max` / `high` / `medium`, Codex | 55.3 / 53.6 / 50.0 | 6.20 / 2.15 / 1.05 | 0.174.0 |
| Astra 6.2 `max`, Codex | 53.5 | 5.12 | 0.166.0 |
| Astra 6 `max`, Codex | 53.1 | 7.63 | 0.151.0 to 0.153.4 |
| Sol 6.1 `max`, Codex | 52.2 | 1.51 | 0.154.0 |
| Sol 6.2 `xhigh` / `max` / `medium`, Codex | 49.8 / 48.6 / 45.4 | 0.90 / 1.22 / 0.57 | 0.166.0 |
| Terra 6.1 `max`, Codex | 48.6 | 1.53 | 0.163.0 to 0.166.0 |
| Haiku 5.5 `max`, Claude Code; Luna `max`, Codex | 29.6; 25.9 | 2.25; 0.19 | 2.1.289; 0.154.0 |

AA's native FrontierCode score for Astra 6.3 `max` is 44.6% in Codex versus 48.4% in its API/Stirrup run. Do not attach the Stirrup number to Codex. The native board reports Fable's CLI as 2.1.291, older than Anthropic's documented minimum 2.1.321. This unresolved provenance discrepancy limits confidence in the exact version.

Rails' current embedded results include Fable 5.2 `medium`, Astra 6.2, Sol 6.2, and Gemini 4 Neon. The [Stage 3 method][rails-stage3] uses 46 tasks, including seven multistep tasks. On the [current board][rails], combined scores are Opus `xhigh` 65.3%, Fable `medium` 64.5%, Astra 6.2 `xhigh` 65.8%, and Sol 6.2 `xhigh` 54.1%. Their multistep scores are 72.1%, 53.7%, 45.3%, and 29.3%. Most use miniswen; Fable uses Claude Code. Astra 6.3 has no row. These differences prevent a general long-horizon transfer [I].

### Web research

[Parallel][parallel], updated 2026-12-09 and read 2026-12-13, combines 100 questions each from DeepSearchQA, HLE, and WISER. Tools are Search Fast and Extract with fixed budgets and no code. Effort varies and is not reported per row. Compare within this snapshot; its composition differs from the older board.

| Tier [I] | Model | Search score [T] | Dollars/1,000 tasks [T] |
| --- | --- | --- | --- |
| High | Gemini 4 Neon; Fable 5.2; Opus 5.5 | 88.1; 86.9; 86.7 | 206; 2,063; 1,058 |
| High | Astra 6.2; Sol 6.2 | 84.5; 83.7 | 199; 111 |
| Good | Sonnet 5.5; Astra 6; Sol 6.1 | 74.1; 70.8; 70.4 | 796; 401; 130 |
| Scoped | Haiku 5.5; Luna | 62.9; 61.9 | 24.3; 33.1 |
| Unranked | Astra 6.3 | No result | No result |

Gemini's lead is recorded despite its absent local CLI and unreadable Cursor catalog. Fable's 0.2-point lead over Opus at about twice the cost keeps it a candidate. Search scores do not remove the need to check sources [I].

### Review, documents, and vision

General review transfers the coding grid [I]. [Dam Secure][dam] remains a specialist test of planted-bug recall; its blog index still ends on 2026-09-24. [Endor][endor] measures secure-code generation. Neither has a same-version Astra 6.3 result.

AA-Briefcase v1.1 Elo at `max` is Sonnet 1805, Opus 1790, Fable 1776, and Astra 6.3 1753 [T, [AA][aa-pair]]. No literary-style ranking follows. [Vals][vals-astra] at Astra `max` reports Vals Index v2.3 71.74% ±1.13, Code Migration v1.1 91.83% ±0.98, and SWE-bench Multimodal 43.13% ±2.26. The [task analysis][vals-astra-blog] compares that last figure with Opus 70.2% and Fable `high` 62.3%. Astra's aggregate lead cannot replace screenshot-based debugging evidence.

[AA's office-work study][aa-office] from 2026-12-08 measures Astra 6, Sol 6.1, and Terra 6.1, not their successors. It finds near-saturation and substantial screen-reading failures. Astra 6.3's AutomationBench-AA score is 76.2%, slightly below Astra 6.2 [T]. Neither result supplies a universal computer-use default. Audio and video support in 6.3 is documented [V]; independent same-version perception comparisons remain a gap.

## Cost: the subscription decides the order

ChatGPT, Claude, and Cursor or Grok Build plans use separate pools. API dollars do not measure included allowance per completed task. Sources were read on 2026-12-13.

| Model | Standard API input/output dollars per million [V] | Cache read dollars per million [V] | Codex output credits/million [V] |
| --- | --- | --- | --- |
| Luna 6 | 0.10 / 0.50 | 0.01 | 12.5 |
| Sol 6.1 / 6.2 | 2 / 10 | 0.10 | 250 |
| Terra 6.1 | 1 / 5 | 0.05 | 125 |
| Astra 6 | 10 / 50 | 1 | 1,250 |
| Astra 6.2 / 6.3 | 8 / 40 | 0.40 | 1,000 |
| Opus 5.5 | 4 / 20 | 0.20 | N/A |
| Sonnet 5.5 | 2 / 10 | 0.10 | N/A |
| Haiku 5.5 | 0.10 / 0.50 up to 100k input; 0.50 / 2.50 above | 0.01; 0.05 above 100k | N/A |
| Fable 5.2 | 8 / 40; fast mode 16 / 80 | 0.20 | N/A |
| Grok 4.7 | 2 / 6; Fast 4 / 12 | 0.50; Fast 1 | N/A |

Sources: [OpenAI pricing][openai-price], [Astra specifications][astra-doc], [Anthropic pricing][anthropic-price], [Codex pricing][codex-price], and [Grok Build pricing][grok-price]. Rates exclude tools. Astra 6.3's API cache write costs $10/million for 30 minutes or $20 for 12 hours. Above 272,000 input tokens, the entire request costs $16 input, $0.80 cached input, and $60 output; cache writes also double [V]. Sol 6.2 has the same threshold and multipliers, giving $4/$15 input/output. Batch halves Standard rates; Fast doubles them. Astra 6.3 has no Ultrafast. Speed is separate from reasoning effort.

| Plan or access | Published billing and limits [V] | Routing implication [I] |
| --- | --- | --- |
| ChatGPT Plus, Work and Codex | Estimated local messages per five hours: Astra 6.3 18–150, Astra 6.2 6–50, Astra 6 5–45, Sol 6.2 17–180, Sol 6.1 15–160, Terra 35–285, Luna 350–3,000. Cloud and local work share allowance; weekly limits may apply. | 6.3's estimate is three times 6.2's and overlaps Sol's. This invalidates an automatic exclusion based on Astra 6's estimate. It is not a measured per-task quota ratio. |
| ChatGPT Pro | Pro 100/200/500 cost $100/$200/$500 per month. No current five-hour limit in Work/Codex. Weekly and model allowances still apply. The December 11 update increases Pro 100/500 allowances and equalizes Pro 200 allowances. Exact model-specific weekly task counts are unpublished. | Inspect the live usage meter. No published or locally measured percent-per-task figure justifies calling Astra free or unlimited. Chat message caps are separate. |
| Codex speed and purchased credits | Astra 6.3 Fast uses included allowance at 2× and has no Ultrafast. Sol 6.2 Fast is 2×, Ultrafast 6× included usage. Purchased-credit Sol Ultrafast is temporarily 3× through 2027-02-28, then 6×. Astra 6.3 and 6.2 charge 200/10/1,000 input/cache/output credits per million; Sol 50/2.5/250. | Equal tokens would cost four times as many Astra credits as Sol credits. Actual tasks use different tokens and caches; included-usage estimates cannot be derived from this ratio. |
| Claude plan, subscription authentication | Max is $100/month with five-hour and weekly limits. Ultra replaces Max 20x at $200/month, gives 10× Pro weekly usage, and removes the five-hour limit for verified accounts. Fable may use at most 50% of the shared weekly limit on eligible plans and consumes it faster. On Pro and standard seats it uses usage credits. | Keep Fable's cap in the choice. No numeric model-specific included-quota multiplier is published. |
| Claude monthly API credits | Max $100, Ultra $200 per month; Team credits pool up to $500. Credits expire each cycle. Self-run `claude -p` or Agent SDK with an API key from the linked Console organization uses these credits; subscription authentication uses plan limits instead. | Authentication chooses the pool. Interactive Claude Code and extra subscription usage are excluded. |
| Cursor legacy plans / current Grok Build plans | Old Cursor docs redirect to Grok Build. Legacy Pro/Pro+/Ultra keep monthly first-party and Other Models pools. Current paid X plans have a weekly first-party pool; Premium and above use prepaid credit for third-party models from the first request. | Check the actual plan rather than applying the old Cursor Pro rules to every account. This update did not log in or migrate a plan. |
| API key | Provider token and tool charges are separate from subscriptions. | Confirm API entitlement and budget separately. |

Sources: [Codex][codex-price], [Pro tiers][pro-tiers], [Max][max-plan], [Ultra][ultra-plan], [Fable limits][fable-plan], [monthly API credits][claude-credits], and [Grok Build limits][cursor-pools]. The [Astra comparison](benchmark-notes.md#persistent-and-ultra) separates persistent cost measurements from included quota estimates. No local quota-consumption experiment was authorized or run.

## Gaps

- Astra 6.3 is two days old at this cutoff. Independent AA and Vals results exist; direct PR-review, Rails, same-CLI search, and audio/video comparisons do not.
- Planning is a proxy transfer. AA's hallucination-rate counterexample and the [system card][astra-safety] constrain autonomous use; more reasoning is not proof of better judgment.
- No independent `ultra` ranking exists here. `persistent` improves some coding results but costs more and regresses elsewhere. It is not an effort tier above `max`.
- Fable's reported AA native CLI version conflicts with the documented minimum. Claude results include fallbacks. Check what actually served the request.
- FrontierCode's native dataset lacks uncertainty and run counts. Revisions, regrades, harness differences, and contamination can change order.
- Cursor's current catalog and retention flags could not be read. Vibe help failed because its startup tried to write a log outside the sandbox. Access to absent harnesses remains unknown.
- Published estimates do not measure real included-quota consumption. Remaining balances, Pro weekly task counts, and per-task Claude quota multipliers remain unverified.
- Training opt-out, encrypted application state, abuse-log retention, and ZDR are different controls. Use the actual provider contract and selected tools; see [confidentiality](harness.md#confidentiality).

## Sources

All sources below were read on 2026-12-13. Dates are publication dates where known; a snapshot means live data. Historical evidence is retained in the [2026-11-10 notes](benchmark-history-20261110.md), not relabeled as new evidence.

| Source | Publication / snapshot | Evidence and setup |
| --- | --- | --- |
| [AA Astra article][aa-astra-article], [model][aa-astra], [Sol][aa-sol62], [6.2 analysis][aa-62-article], [Opus/Fable][aa-pair] | Articles 2026-12-11 / 2026-11-17; snapshots 2026-12-13 | [T] Index v5.0.2, API/Stirrup; exact efforts and costs from embedded results. Older models' current model-page charts were also read. |
| [FrontierCode][frontier2], [JSON][frontier2-data] | Suite 2026-10-27; snapshot 2026-12-13 | [T] 132 private tasks, native harnesses, `new_score`; old rows revised. |
| [AA coding agents][aa-code] | v2.1 snapshot 2026-12-13 | [T] Native CLI combinations, three attempts/task, versions and fallback data embedded in page. |
| [Rails board][rails], [Stage 3][rails-stage3] | Method 2026-10-13; snapshot 2026-12-13 | [T] `ai-benchmark-data` JSON and `benchmark.js`: equal mean of per-task run averages, all 46 tasks or seven `multistep` tasks. |
| [Parallel][parallel] | Updated 2026-12-09 | [T] 300 questions, three datasets, Search Fast/Extract; exact effort unreported. |
| [Vals model][vals-astra], [task analysis][vals-astra-blog] | Release/evaluation 2026-12-11; snapshots 2026-12-13 | [T] Vals v2.3, OpenAI API `max`; blog compares efforts. Live results differ from launch quotations. |
| [AA office work][aa-office] | 2026-12-08 | [T] Screenshot-only tasks; old model versions, no 6.3 transfer. |
| [Dam][dam], [Endor][endor] | 2026-09-24; reread 2026-12-13 | [T] Planted-bug review versus secure-code generation. No new 6.3 measurement. |
| [Astra launch][astra-launch], [model][astra-doc], [Sol model][sol-doc], [persistent guide][persistent], [safety card][astra-safety] | Releases 2026-12-11 / 2026-11-17; docs snapshot | [V] Availability, API settings/prices, safeguards and vendor evaluations. |
| [OpenAI prices][openai-price], [Codex][codex-price], [Pro][pro-tiers], [data controls][openai-data] | Snapshot 2026-12-13 | [V] Billing, published estimates, retention and feature exceptions. |
| [Anthropic prices][anthropic-price], [Fable docs][fable-doc], [Fable limits][fable-plan], [Max][max-plan], [Ultra][ultra-plan], [credits][claude-credits] | Snapshot 2026-12-13 | [V] IDs, rates, retention, plan and authentication distinctions. |
| [Grok prices][grok-price], [limits][cursor-pools] | Snapshot 2026-12-13 | [V] Redirects, legacy versus new plans; no account-access confirmation. |

## Updating

1. Search dated announcements, release notes, model cards, evaluator feeds, and agent boards for new models, versions, and CLI harnesses. Start with [discovery decisions](benchmark-notes.md#discovery-decisions). Include vendors outside current recommendations. Record the cutoff and distinguish released, preview, announced, and inaccessible products.
2. Run `command -v` for known CLI names and new executables. Read versions and `--help`. Read exposed catalogs with [harness.md](harness.md). Record failures and missing catalogs. Do not install software, log in, or start agents as discovery.
3. Give every newly released or considered model/harness a disposition: ranked for named tasks, unranked with missing evidence/access stated, or ignored with a reason. Record known IDs, efforts, visibility, retention flags, and harness versions. Separate listing/documented availability from verified inference access.
4. Reread retained sources and seek newer revisions and counterexamples. Record publication/snapshot and access dates, task, metric, revision, effort, harness/version, and evidence level. Read datasets or embedded results when charts omit values. Retrieval failures are gaps.
5. Rebuild grids from comparable results. Mark proxy transfers [I]. Keep old measurements with the old model. Resolve contradictions by task/setup. Retain the incumbent when gaps lack uncertainty or applicable results conflict, and record the challenger as a candidate.
6. Recheck prices, pools, caps, availability, and confidentiality. Separate included quota, purchased-credit rates, and API prices. Reassess the Astra/Sol and Fable/Opus comparisons with counterexamples beside the verdict. Keep user preferences private.
7. Record each recommendation change in the notes. Update examples and `SKILL.md`; update `README.md` if descriptions or links change. Verify IDs, source links, local pointers, tables, and the final diff.
8. Set frontmatter and compilation dates after completion. Distinguish reread sources from retained snapshots. Finish when every discovery/change is accounted for and every number has dated evidence.

[aa-astra]: https://artificialanalysis.ai/models/gpt-6-3-astra
[aa-astra-article]: https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence
[aa-sol62]: https://artificialanalysis.ai/models/gpt-6-2-sol
[aa-62-article]: https://artificialanalysis.ai/articles/openai-has-the-2-model-in-the-intelligence-index-with-the-release-of-gpt-6-2-astra-and-gpt-6-2-sol
[aa-pair]: https://artificialanalysis.ai/models/comparisons/claude-opus-5-5-vs-claude-fable-5-2
[aa-code]: https://artificialanalysis.ai/agents/coding-agents
[frontier2]: https://cognition.com/frontiercode
[frontier2-data]: https://cognition.com/data/frontier-code-2.0/data.json
[rails]: https://rubyonrails.org/ai
[rails-stage3]: https://rubyonrails.org/2026/10/13/agents-on-rails-stage-3
[parallel]: https://parallel.ai/leaderboard
[dam]: https://docs.damsecure.ai/blog/openai-gpt-6-sol-closes-in-on-deepseek-v4-1-flash-security-benchmark/
[endor]: https://www.endorlabs.com/learn/opus-5-5-6x-cheaper-and-2x-faster-than-fable-5-1-but-memorization-keeps-it-off-the-top-spot
[vals-astra]: https://www.vals.ai/models/openai_gpt-6.3-astra
[vals-astra-blog]: https://www.vals.ai/blogs/gpt-6-3-astra-evaluation
[aa-office]: https://artificialanalysis.ai/articles/ai-agents-office-work-browser
[astra-launch]: https://openai.com/index/introducing-gpt-6-3-astra/
[astra-doc]: https://developers.openai.com/api/docs/models/gpt-6.3-astra
[sol-doc]: https://developers.openai.com/api/docs/models/gpt-6.2-sol
[persistent]: https://developers.openai.com/api/docs/guides/persistent-reasoning
[astra-safety]: https://deploymentsafety.openai.com/gpt-6-3-astra/agentic-safe-completions
[openai-price]: https://developers.openai.com/api/docs/pricing
[codex-price]: https://learn.chatgpt.com/docs/pricing
[pro-tiers]: https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers
[openai-data]: https://developers.openai.com/api/docs/guides/your-data
[anthropic-price]: https://platform.claude.com/docs/en/about-claude/pricing
[fable-doc]: https://platform.claude.com/docs/en/models/fable-5-2/overview
[fable-plan]: https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan
[max-plan]: https://support.claude.com/en/articles/11049741-what-is-the-max-plan
[ultra-plan]: https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan
[claude-credits]: https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans
[grok-price]: https://docs.grok.com/build/agents-window/models-and-pricing
[cursor-pools]: https://docs.grok.com/build/agents-window/help/models-and-usage/usage-limits

[aa-astra62]: https://artificialanalysis.ai/models/gpt-6-2-astra
[aa-astra6]: https://artificialanalysis.ai/models/gpt-6-astra
[aa-sol61]: https://artificialanalysis.ai/models/gpt-6-1-sol
[aa-luna]: https://artificialanalysis.ai/models/gpt-6-luna
[aa-haiku]: https://artificialanalysis.ai/models/claude-haiku-5-5
[aa-grok]: https://artificialanalysis.ai/models/grok-4-7
