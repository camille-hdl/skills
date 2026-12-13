---
date: 2026-12-13
---

# Benchmark update notes

Cutoff and access date: 2026-12-13. This update follows [Updating](table.md#updating) using published results and local version, help, and catalog commands. It ran no inference request, agent, benchmark, or installation. Evidence levels and routing live in [table.md](table.md). The [2026-11-10 snapshot](benchmark-history-20261110.md) preserves earlier discoveries, figures, and the Fable 5.1 history.

## Recommendation changes

| Cell or rule | Decision since 2026-11-10 | Evidence and limit |
| --- | --- | --- |
| Complex planning | Add Astra 6.3 `high` for a preferred ChatGPT pool; retain Fable 5.2 `high` for Claude and Opus `xhigh` when Fable is excluded. | [T] AA v5.0.2 Astra 61.1/$1.95 and Fable 61.9/$9.08 are the same proxy tier [I]. No direct plan test. The gap does not name a winner; the pool selects. |
| Astra exclusion | Withdraw "Astra has no recommended cell." | [V] Plus estimates for 6.3 are 18–150 messages/five hours, versus 6.2 6–50, Astra 6 5–45, and Sol 6.2 17–180. The old blanket quota argument does not apply. This is not a measured per-task saving. |
| Ready-plan code, medium impact | Replace Sol 6.1 with 6.2 at `medium`, `xhigh` for harder tasks. | [T] Cognition's same-snapshot FrontierCode 38.3% versus 30.3% at `medium`, 39.8% versus 33.0% at `xhigh`. The regression in repository Q&A limits this to implementation [I]. |
| Medium planning | Replace the ChatGPT choice Sol 6.1 `max` with 6.2 `max`; Astra 6.3 `medium` stays a candidate. | [T] Current AA proxy 57.3/$1.01 versus 54.7/$1.46 for 6.1. Same tier, lower task cost; no proof of better plans [I]. Astra `medium` is 57.2/$1.01, with no measured reason to displace Sol. |
| Moderate research | Replace Sol 6.1 with 6.2, effort still `high` [I]. | [T] Parallel 83.7/$111 versus 70.4/$130 per 1,000 tasks in the same snapshot. Exact effort and Codex-tool transfer remain unmeasured. |
| High-stakes research | Keep Opus `high`; change Fable 5.2 from vendor-measured to independently measured candidate. | [T] Parallel now includes Fable 86.9/$2,063 versus Opus 86.7/$1,058. The 0.2-point gap without uncertainty does not replace Opus. Astra 6.3 is unranked here. |
| Long autonomous code | Keep Opus `xhigh`; add Astra 6.3 `max` as a candidate; keep Fable `high` as a candidate. | [T] New Rails rows remove the previous Fable evidence gap, but at `medium` only. Fable's multistep 53.7% trails Opus `xhigh` 72.1%. No 6.3 row. Vals supports testable long builds, not a general unattended default [I]. |
| Unplanned/high-impact code | Keep Fable `high`, Opus `xhigh` fallback; add Astra 6.3 `max` candidate. | [T] Native FrontierCode and AA still favor Claude configurations overall. Vals favors Astra on some testable builds and migrations but strongly disfavors it on screenshot-based bugs. |
| Review | Keep the primary review rule and explicit Sol 6.1 `xhigh` supplement; add Astra 6.3 `high` as an alternative candidate. | [I] Coding transfer, not direct review evidence. Sol 6.2's missing-fact regression argues against replacing every 6.1 review. Opus `high` cannot review authors above its measured tier alone. |
| Documents, prose, computer use | Keep document/prose defaults. Add Astra `max` as a workbook candidate; no new general computer-use row. | [T] Vals and AA disagree by task. No same-version independent audio/video comparison. Office-work results use old models. |
| Grids | Rebuild on AA v5.0.2, native Coding Agent Index v2.1, and current FrontierCode/Rails/Parallel snapshots. | New suites and regrades break continuity. Native Codex and API/Stirrup values stay separate. |
| Prices and harnesses | Refresh API/cache/credit rates, Pro tiers, Claude Ultra, and Cursor/Grok Build plans. Document `persistent` separately from `ultra` and speed modes. | [V] Documentation read 2026-12-13. Cursor authentication and Vibe's log-write failure remain discovery gaps. |

Mechanical code, low-impact ready-plan code, simple planning, low-stakes research, and the security-review supplement are unchanged. Table figures were refreshed where current data were available.

## GPT-6.3 Astra versus the alternatives

Released 2026-12-11 [V]. Independent AA and Vals evaluations already exist [T]; this is not a vendor-only candidate. The evidence supports a planning choice and several task-specific candidates. It does not support replacing every Claude or Sol configuration.

| Task | Same-version evidence and comparison | Disposition [I] |
| --- | --- | --- |
| Code | Cognition FrontierCode 2.0 in Codex: 6.3 `max` 44.1%/$4.56, Astra 6.2 44.2%/$5.97, Astra 6 44.0%/$6.68, Sol 6.2 43.8%/$1.29, Sol 6.1 39.7%/$1.03. Claude Code Fable `high` 46.2%/$8.40, Opus `xhigh` 44.7%/$5.18, Opus `max` 47.3%/$12.82 [T]. | Candidate at `max` for difficult code. No convincing native mergeability improvement over 6.2 at `max`; Sol remains much cheaper. At `medium`, 6.3 (35.3%) trails 6.2 Astra (42.2%) and Sol 6.2 (38.3%). |
| Native coding agent | AA v2.1: 6.3 `max` 55.3/$6.20, Astra 6.2 53.5/$5.12, Astra 6 53.1/$7.63, Sol 6.1 52.2/$1.51, Sol 6.2 48.6/$1.22; Fable `high` 58.2/$7.51, Opus `max` 58.2/$12.61 [T]. | Improvement over earlier Astras on this composite; still below the best installed Claude combinations. The article rounds the Codex improvement to two points. |
| Long autonomous work | Vals Vibe Code Bench v1.1.1: 6.3 `max` 85.2% test pass rate, Fable `high` 83.5%, Opus `max` 78.5%. Vals finds `max` helps long builds. Rails has no 6.3 row, and its multistep stage favors Opus over 6.2 Astra/Sol and Fable `medium` [T]. | Candidate for work with executable checks. The Vals gaps lack a direct unattended-horizon guarantee. Keep Opus `xhigh` as the general default. |
| Planning | AA v5.0.2: 6.3 `high` 61.1/$1.95, `max` 64.0/$6.13; Astra 6.2 `max` 62.2/$4.00, Astra 6 `max` 56.9/$7.09, Sol 6.1 `max` 54.7/$1.46, Sol 6.2 `max` 57.3/$1.01; Fable `high` 61.9/$9.08, `max` 64.8/$26.54; Opus `max` 59.1/$10.04 [T]. | Recommend `high` for complex planning on the ChatGPT pool. Proxy only. `max` adds 2.9 points at over three times `high`'s task cost, so it is not the routine effort. |
| Web research | Parallel's 2026-12-09 snapshot predates 6.3. It measures Astra 6.2 84.5, Astra 6 70.8, Sol 6.2 83.7, Sol 6.1 70.4, Fable 86.9, and Opus 86.7 [T]. AA reports a higher 6.3 Omniscience hallucination rate than 6.2 Astra/Fable, 64% versus 59% [T]. | No 6.3 research rank. The hallucination rate is measured on that factual QA test, not a percentage of every answer. Do not copy 6.2's search score. |
| General/security review | No direct 6.3 PR-review or secure-code-generation result. Dam's Astra 6 recall and Endor's old-model figures are separate evidence. | `high` is a cross-vendor review candidate by coding transfer only. No replacement for the measured security supplement or equal-tier primary review. |
| Documents | AA-Briefcase v1.1 `max`: Astra 6.3 1753, Opus 1790, Fable 1776, Sonnet 1805. Vals EMB financial workbook: Astra 78.2%, Fable `high` 77.4%, Opus `max` 75.8% [T]. | Candidate for testable workbooks. Conflicting task results keep Opus as the general document default. No direct prose/reformulation rank. |
| Computer use | API supports computer use [V]. AA AutomationBench-AA 6.3 `max` is 76.2%, a one-point rounded regression from Astra 6.2 [T]. AA's December 8 office study uses Astra 6 and Sol 6.1, not 6.3 or Sol 6.2. | No general computer-use recommendation. Support, a saturated office benchmark, and autonomous reliability are different facts. |
| Vision, audio, video | Vals screenshot-based SWE-bench Multimodal: Astra 6.3 `max` 43.1%, Opus `max` 70.2%, Fable `high` 62.3% [T]. Native audio and the `video_read` tool are new documented capabilities [V]. | No default for screenshot debugging. Consider 6.3 for direct audio/video tasks only as a documented capability; no independent head-to-head perception measurement was found for this version. Sol 6.2 accepts images, not native audio/video [V]. |

AA's article rounds Briefcase to 1755; its live embedded API result is 1752.5. Vals' live Code Migration v1.1 result is 91.83% ±0.98 at `max`; the OpenAI launch quotes 89.6%. The live Vals Index cost is $19.70/test, not the launch's $15.94. These are different snapshots or settings, not interchangeable numbers.

Plotly's [DataAnalyticsBench evaluation dated 2026-12-11][plotly-astra] supplies another counterexample [T]. Astra 6.3 scores 39/43 for $5.42 per full run, then 40/43 on a repeat. Astra 6.2 scores 41/43 for $4.11, and Sol 6.1 scores 43/43 for $2.61. Plotly Studio Embedded uses OpenRouter, provider defaults, and a private 43-question exam on synthetic data. Plotly reports variation of up to three points between runs. These results do not rank a fixed Codex effort. Accessed 2026-12-13.

Sources: [AA Astra article][aa-astra-article] (2026-12-11), [AA model data][aa-astra], [AA native board][coding], [FrontierCode data][frontier2-data], [Vals model][vals-astra] and [effort analysis][vals-blog], [Rails][rails], [Parallel][parallel], and [OpenAI model documentation][astra-doc], all accessed 2026-12-13. The routing choices are [I], not claims by those evaluators.

### Persistent and ultra

`persistent` is time-managed work across attempts and tool calls, not the next fixed effort above `max`. The local Codex 0.177.4 catalog lists it only for `gpt-6.3-astra`. `ultra` is described there as maximum reasoning with automatic task delegation. It appears on other Astra/Sol/Terra versions too. Neither name is the Ultrafast speed tier.

In the Responses API beta, persistent replaces `reasoning.effort`. It requires `reasoning.experimental.persistent.deadline: "24h"` and the hosted `clock` tool [V]. Queue time and tool waits count. A step already running can finish after the deadline. Steering does not extend it; a new turn or an explicit configuration update can renew it. API parameters are not a tested `codex exec` recipe. The interactive guide now says `/persistent` and `/goal` both enable Persistent mode on supported models [V]. [harness.md](harness.md#codex) separates these documented commands from the listed CLI selector.

AA's first persistent run scores 63.0 on Intelligence Index v5.0.2 for $18.53/task versus `max` 64.0/$6.13 [T]. Its evaluation deadlines were often shorter than 24 hours. In the native Codex FrontierCode-AA comparison described by AA, persistent rises to about 48% from `max` about 45%. In the API/Stirrup run, the same mode is 48.1% versus `max` 48.4%. Terminal-Bench-Science regresses from 82.9% to 79.0% [T]. OpenAI's gains on internal research mathematics and KernelGen remain vendor evaluations [V]. None measures routine subscription draw.

Disposition: persistent is a candidate for bounded, verifiable tasks where repeated attempts have value [I]. It is not a default and has no independent 24-hour reliability result here. Before selecting it, establish a duration limit, a budget, completion checks, permitted tools, recovery behavior, and whether subagents are authorized. Automatic delegation is explicit in `ultra`; persistent does not itself document a promise to disable available subagents. If delegation is forbidden, restrict those tools independently. Longer work can repeat side effects or consume allowance after useful progress has stopped. Retain normal permission boundaries and an independent review [I].

Sources: [persistent API guide][persistent], [Codex model guide][codex-models], [long-running work][long-work], local catalog, and [AA's independent evaluation][aa-astra-article], read 2026-12-13. No local `persistent` or `ultra` invocation was run.

### Price and real plan consumption

Astra 6.3 API Standard is $8 input/$40 output per million tokens, with $0.40 cached reads. Short-context cache writes cost $10 for 30 minutes or $20 for 12 hours. Above 272,000 input tokens, the full request uses $16/$60 input/output and $0.80 cached reads. Fast doubles rates; no Ultrafast is supported [V]. Reasoning tokens, repeated contexts, cache writes, and tool charges affect actual task cost. AA's task costs are measurements, not token-price ratios.

On Plus, the published estimate rises from Astra 6.2's 6–50 to 6.3's 18–150 local messages per five hours. Pro currently has no five-hour limit, but has weekly/model allowances. Pro 100/200/500 and December's allowance changes are described in [table.md](table.md#cost-the-subscription-decides-the-order). Exact weekly task counts are unpublished. The 3× launch increase is an allowance change, not a claim that identical work consumes one-third the tokens [V/I].

Purchased-credit rates for Astra 6.3 and 6.2 are identical, 200/10/1,000 credits per million input/cache/output tokens, four times Sol 6.2's rates [V]. Included-usage estimates nevertheless overlap Sol's. This shows why neither API prices nor purchased-credit rates recover the included allowance formula. No controlled Plus/Pro quota experiment was run. Anecdotal usage percentages cannot establish a portable per-task rate [I].

Sources: [model specification][astra-doc], [pricing][codex-price], and [Pro tiers][pro-tiers], read 2026-12-13. The old exclusion of Astra is removed because both measured capability and published allowance changed, not because an exact subscription saving has been measured.

### Safeguards and retention

OpenAI classifies Astra 6.3 at Critical cybersecurity capability and High biological/chemical and AI-self-improvement capability, with stricter default cyber restrictions [V]. Its system card describes asynchronous monitoring that can pause or end conversations. An action can occur before a monitor intervenes. It also reports more persistence when permission should be requested and some prompt-injection regressions [V]. These are reasons to bound autonomous permissions, not PR-review accuracy measurements [I]. The catalog exposes standard cyber access and says Daybreak is unavailable for this model; listing Astra is not trusted-access authorization.

The system card says monitoring preserves ZDR commitments. That is not a ZDR guarantee for a personal subscription or every tool. API abuse logs normally retain content for up to 30 days, subject to exceptions. ZDR needs an approved organization/project configuration. Responses state, background execution, caches, uploaded files, and remote MCP tools each have separate storage rules [V]. Personal Plus/Pro Codex follows the account's ChatGPT training preference; training opt-out does not mean zero retention. See [harness.md](harness.md#confidentiality) before confidential delegation.

Sources: [Astra system card][astra-safety] (2026-12-11), [API data controls][openai-data], [personal data controls][personal-data], and local catalog, accessed 2026-12-13.

## Sol 6.2 versus Sol 6.1

Released 2026-11-17; Codex `gpt-6.2-sol`, default `low`, efforts through `max` plus `ultra`, no `persistent`. The API has a larger documented window than the local default, accepts image input, and supports multi-agent tools [V]. Pass explicit effort; availability of those tools is not authorization to delegate.

The replacement is task-specific. Same-snapshot Cognition FrontierCode improves at every listed effort; the table uses the measured `medium` and `xhigh` configurations. Planning-proxy `max` rises from 54.7 to 57.3 and costs less per task. Parallel improves from 70.4 to 83.7 at lower dollar cost [T]. These support implementation, medium planning, and moderate research [I].

The counterexample is substantial: native AA v2.1 `max` falls from 52.2 to 48.6 overall, driven by SWE-Atlas-QnA-AA 59.9% to 46.2%. AA reports omitted key facts. Rails Sol 6.2 `xhigh` is only 29.3% on multistep tasks [T]. Keep Sol 6.1 available for repository explanation and the review supplement. Do not claim a universal 6.2 upgrade.

On Plotly's [DataAnalyticsBench evaluation dated 2026-11-17][plotly-sol], Sol 6.2 scores 40/43 for $1.22 per full run [T]. Sol 6.1 scores 43/43 for $2.61. Sol 6.2 misses three hidden patterns. Plotly uses the same private synthetic-data exam in Plotly Studio Embedded through OpenRouter. It reports variation of up to three points between runs. These analytics results do not measure Codex review quality. Accessed 2026-12-13.

API Standard input/output remains $2/$10 per million, cached reads $0.10, cache writes $2.50 for 30 minutes. Above 272k input, the full request doubles input/cache and multiplies output by 1.5. Plus estimates rise from 15–160 to 17–180; output credit rates remain 250/million [V]. This is no measured per-task quota multiplier. No direct security-review, literary-style, or same-CLI perception improvement was found. Newer launch positioning does not fill those gaps.

Sources: [AA November 17 analysis][aa-62-article], [Sol model page][aa-sol62], [native board][coding], [FrontierCode][frontier2-data], [Rails][rails], [Parallel][parallel], [API specification][sol-doc], and [Codex prices][codex-price], read 2026-12-13.

## Fable 5.2 versus Opus 5.5

Reassessed on 2026-12-13. Keep Fable `high` for complex planning on the Claude pool and unplanned/high-impact code. Cognition's native FrontierCode favors Fable `high` 46.2%/$8.40 over Opus `high` 36.3%/$2.42, but Opus `max` reaches 47.3%/$12.82. AA API/Stirrup gives Fable `high` 49.1% versus Opus `max` 46.9%; native AA v2.1 nearly ties them at 58.2 [T]. Fable's `xhigh` costs much more for small or setup-dependent gains, so it remains a candidate [I].

The new evidence strengthens the limits. Rails Fable `medium` is close to Opus `xhigh` on combined tasks but trails it by 18.4 points on the multistep stage. Parallel now independently measures Fable, yet its 0.2-point lead over Opus costs almost twice as much. AA-Briefcase still favors Opus and Sonnet, while Vals screenshot debugging favors Opus over Fable. These counterexamples keep long autonomous work, high-stakes research, and general documents with Opus [I]. Fable `medium` results do not settle Fable `high` on Rails.

Both models' AA runs include default fallbacks. Fable's cyber restrictions can route requests to Opus 4.8; the native board's reported CLI version has an unresolved discrepancy with Anthropic's required minimum. Neither Fable 5.1 security result transfers to 5.2. Fable 5.2's standard API input/output price remains twice Opus's, $8/$40 versus $4/$20; cache reads are $0.20 for both [V]. Its 50% weekly cap remains. Current docs distinguish Legacy ZDR from separately authorized retention arrangements; a missing Cursor flag proves nothing about those arrangements.

Sources: [FrontierCode][frontier2-data], [AA pair][aa-pair], [native board][coding], [Rails][rails], [Parallel][parallel], [Vals][vals-blog], [Fable docs][fable-doc], and [plan limits][fable-plan], read 2026-12-13. Historical comparisons and excluded writing reports remain in the [November notes](benchmark-history-20261110.md#fable-51-history).

## Discovery decisions

Discovery covers the period after 2026-11-10 through 2026-12-13, including same-day material missed by the previous cutoff. Sources include [AA articles][feed], [AA release catalog][releases], [Vals models][vals-astra], [OpenAI changelog][openai], [Anthropic model news][anthropic-news], [Google's November recap][google-news], [Mistral release notes][mistral-news], [SpaceXSI release notes][grok-news], current evaluator boards, and local discovery. An evaluator's release date may describe its endpoint snapshot rather than first availability. Conflicting dates are retained below.

### Models and services

IDs prefixed "AA" below identify evaluator records, not validated CLI selectors. For models without a catalog-confirmed local route, exact CLI IDs, efforts, and retention flags remain unknown. No inference access was tested in this update.

| Discovery | Status / identifier | Disposition and reason |
| --- | --- | --- |
| GPT-6.3 Astra, December 11 | Released; local `gpt-6.3-astra`, visible; `medium` default, fixed efforts plus `ultra`/`persistent` | Ranked for complex planning on ChatGPT; candidates and exclusions above. |
| GPT-6.2 Sol / Astra, November 17 | Released; visible `gpt-6.2-sol`, `gpt-6.2-astra`, default `low` | Sol ranked for named tasks only. Astra 6.2 has independent measurements but no default cell after 6.3; its cheaper `medium` mergeability is retained as a counterexample. |
| Gemini 4 Hydrogen / Neon | Released November 12 / 18; AA `gemini-4-hydrogen`, `gemini-4-neon` | Unranked locally; Antigravity absent and Cursor unreadable. Neon leads Parallel and native AA; it is not ignored for performance. No Cursor transfer. |
| Gemini 4 Carbon | Earlier selected-user rollout, November availability expansion [V]; AA still dates release October 28, Vals/Parallel November 10 | Unranked locally. Updated native FrontierCode results use Antigravity CLI, not the older devin-cli setup. |
| Muse Ember 1.1, December 8 | Released; AA `muse-ember-1-1`; Muse Code absent | Unranked locally. AA and Parallel supply results; the provider also documents Grok Build availability, not an installed Cursor selector. |
| GLM-5.4 | Released; Vals November 23, AA/provider endpoint December 2 | Unranked locally. ZCode/OpenCode absent; current Cursor selector unknown. Retain date discrepancy. |
| Qwen4 Max; Qwen4 35B A3B | Released; vendor Max November 16, Vals November 15; AA 35B December 4, Parallel December 3 | Unranked locally. Qwen Code absent; no invented CLI ID. |
| MiniMax-M4; Amazon Ergo / Ergo December 11 refresh | Released December 3 / December 1, refresh on Vals December 11 | Unranked locally; independent results, no catalog-confirmed installed route. |
| Hy4 / Hy4 Flash; Inkling 2 Mini | Base Hy4 newly considered, dated November 4; Flash/Mini released November 16 / 20; AA `tencent-hy4-flash`, `inkling-2-mini` | Unranked locally; neither has a confirmed CLI route. Mini's search efficiency does not rank it in Codex. |
| Solar Mini 4.5; Step 5; Ling 3.2 Flash / Air | AA dates December 8 / November 30 / December 5 / November 23 | Unranked locally; independent release records, no confirmed route. |
| ERNIE 5.5 Flash Preview; Nex N3-Flash-Preview; JoyAI-VL-Preview | AA dates November 23 / December 11 / November 17; previews | Unranked; preview status and no local route prevent default routing. |
| Beam 2.0 pre-RL checkpoint, December 11 | Evaluation checkpoint, not a released finished Beam 2.0 | Ignored for routing. Pre-RL results do not rank the eventual product. |
| MAI Code 2 / 2.1 | AA November 17 / December 10; native board lists 2.1 in GitHub Copilot | Unranked locally; Copilot absent. Model and router results stay separate. |
| Nanbeige4.3-3B; MiniCPM5-15B-A2.5B; Mi:dm K 3.0 Pro; JT-4.1 Flash 236B A21B | AA/evaluator dates December 9–10 / December 2–3 / November 29 / November 11 | Ignored for current routing: no confirmed local route; size/speed positioning does not establish a task rank. |
| LingSante-3.1-flash | AA November 22, domain-specific release | Ignored: no local route or applicable coding/planning result. |
| Decision products: Gemini Decision 1, Microsoft-Decision-1.1, Decider V1.3/Flash, d1.2/ultra, d1.3-ultra, Qwen Decision, Strands Decider v2, SubQ Snap 1.3 | Vals release list and AA feed, November–December | Ignored as planning evidence: fixed-option decisions are not repository planning. SubQ Savant 1.4 has search results but no local route. |
| SWE-2.1 | Newly considered; FrontierCode lists it in Devin CLI; first release date not established here | Unranked locally; Devin absent. |
| Grok Build Router / Copilot Fusion | Documented routers, not single-model configurations | Unranked locally; no confirmed route or matching benchmark recipe. |
| Astra for Law 6.2 / 6.3; healthcare configurations; Daybreak; Mythos; Gemini Fairwind | Specialized or restricted offerings, with separate access requirements | Ignored for general routing. Public base-model listing does not grant trusted access. |
| Anthropic models | Model news and current pricing still end at Fable/Mythos 5.2 | No new public successor found. Internal "Model 7" reports are not a selectable product. Reassessed Fable/Opus rather than inventing a new version. |
| DeepSeek / Grok general models | Evaluator catalog retains V4.1 Flash 1017 and Grok 4.7; SpaceXSI notes retire `grok-build-0.1` November 19 | No new general-model routing change found in the checked feeds. A Grok 1.6T training-content disclosure is not sufficient release/CLI evidence. |
| Mistral Vibe Desktop / Slides, Voxtral, multimodal embeddings, physics models; OpenAI image/live products; Google image/video/world products | Released or announced domain products in vendor feeds | Ignored for this table's general agent selection. Vibe Desktop is not an executable CLI catalog or benchmark recipe. |
| AA v5.0.2 / native v2.1; MKA, Safety Index, CalendarBench, Robotics-Sim, diarization | Evaluation updates, November–December | Rebuild applicable grids. MKA's visual files and office-work study inform gaps; no automatic transfer to repository plans. Safety, scheduling consistency, robotics, and diarization are distinct tasks. |

Previously considered Kimi K3.1 Pro, Inkling 2 Small, Muse Wonder, Mistral Large 4, Terra 6.1, older GPT/Claude/Gemini/Grok versions, Composer 2.5, GLM/DeepSeek variants, and internal Codex IDs retain their dispositions unless changed above. Their prior IDs and evidence remain in the [historical discovery table](benchmark-history-20261110.md#discovery-decisions). Kimi's later open-weight availability does not create an installed Kimi Code route. Terra is still a candidate, now measured on native AA and office tasks; it does not displace Luna's cost or the stronger coding choices.

### Harness inventory

| Executable / product | Observation on 2026-12-13 | Disposition |
| --- | --- | --- |
| Codex | 0.177.4; `--help`, `exec --help`, and `debug models` read. Thirteen catalog entries, nine visible; new 6.2 Astra/Sol and 6.3 Astra. | Retain. Listing alone does not establish inference access. Hidden `gpt-reserve`, old 5.6 entries, and `codex-auto-review` do not become recommendations. |
| Claude Code | 2.1.346; exact IDs documented; help aliases `fable`, `opus`, `sonnet`; `--effort low,medium,high,xhigh,max`. | Retain. No non-interactive catalog found. Do not use the CLI version as evidence of account entitlement. |
| Cursor / `agent` | Both names found; 2026.09.28-64d2043 unchanged; help read. Listing fails with `Authentication required`. Help now documents bracket overrides as well as `--model`. | Retain historical launch form with current catalog/access gap. No login, token change, or bracket-selector experiment. |
| Herdr TUI / App | `herdr` 0.9.5 and `hc` 0.1.23 found; help read. Current environment identifies App, not TUI. | Discovery only. No terminal, pane, session, or message created. Environment identifiers are not published. |
| Mistral Vibe | Executable found; both version and help fail because startup opens a log outside the sandbox. Previous known version 2.14.1 is not a current successful version check. | Unranked. No permission escalation or startup workaround. |
| Antigravity / Gemini, Grok Build, Muse Code, Devin/Fusion, Kimi Code, OpenCode, Copilot, Pi, Qwen Code, ZCode, mini-swe-agent | Tested names absent from PATH; see [inventory](harness.md#executable-inventory). Additional candidate names `deepseek`, `deepseek-harness`, and `mirror` were absent too; product-to-executable mapping remains unverified. | Unranked locally; no installation or launch recipe assumed. Absence from PATH is not proof the product is unavailable elsewhere. |
| Aider, Goose, Amp, Droid, Codex Security CLI, Mistral Apps CLI, Strands | Tested candidate executable names absent. | No routing default. Domain SDKs and specialized scans do not supply a general model rank. |

## Retrieval and verification limits

Current sources were reread rather than inheriting November's "no result" claims. FrontierCode JSON and AA/Rails embedded data were read directly when web extraction hid chart values. In particular, Rails now has Fable and 6.2 results, and Parallel now has Fable. Current Cursor documentation redirects to SpaceXSI/Grok Build, so the cost section distinguishes legacy and new plans.

Some guessed AA comparison URLs and a guessed Ultra article URL returned 404; known model pages and links from the plan page resolved the missing information. Direct HTTP retrieval of old Cursor/OpenAI paths encountered 308 redirects; web retrieval exposed the canonical pages. These failures are not evidence that a model or policy is absent. Cursor's authenticated catalog and Vibe's failed help remain unresolved.

The final check covers local links/anchors, reference definitions, table structure, exact listed IDs/efforts, sampled arithmetic against retrieved datasets, privacy, and the diff. No execution claim was added to an example checked only through help. No account-specific preference, plan, project, or access log belongs in these public files.

[aa-astra-article]: https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence
[aa-astra]: https://artificialanalysis.ai/models/gpt-6-3-astra
[aa-sol62]: https://artificialanalysis.ai/models/gpt-6-2-sol
[aa-62-article]: https://artificialanalysis.ai/articles/openai-has-the-2-model-in-the-intelligence-index-with-the-release-of-gpt-6-2-astra-and-gpt-6-2-sol
[aa-pair]: https://artificialanalysis.ai/models/comparisons/claude-opus-5-5-vs-claude-fable-5-2
[coding]: https://artificialanalysis.ai/agents/coding-agents
[frontier2-data]: https://cognition.com/data/frontier-code-2.0/data.json
[rails]: https://rubyonrails.org/ai
[parallel]: https://parallel.ai/leaderboard
[vals-astra]: https://www.vals.ai/models/openai_gpt-6.3-astra
[vals-blog]: https://www.vals.ai/blogs/gpt-6-3-astra-evaluation
[astra-doc]: https://developers.openai.com/api/docs/models/gpt-6.3-astra
[sol-doc]: https://developers.openai.com/api/docs/models/gpt-6.2-sol
[persistent]: https://developers.openai.com/api/docs/guides/persistent-reasoning
[codex-models]: https://learn.chatgpt.com/docs/models
[long-work]: https://learn.chatgpt.com/docs/long-running-work
[codex-price]: https://learn.chatgpt.com/docs/pricing
[pro-tiers]: https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers
[astra-safety]: https://deploymentsafety.openai.com/gpt-6-3-astra/agentic-safe-completions
[openai-data]: https://developers.openai.com/api/docs/guides/your-data
[personal-data]: https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt
[fable-doc]: https://platform.claude.com/docs/en/models/fable-5-2/overview
[fable-plan]: https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan
[feed]: https://artificialanalysis.ai/articles
[releases]: https://artificialanalysis.ai/models/releases
[openai]: https://developers.openai.com/api/docs/changelog
[anthropic-news]: https://www.anthropic.com/news/models
[google-news]: https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-november-2026/
[mistral-news]: https://docs.mistral.ai/resources/release-notes
[grok-news]: https://docs.grok.com/developers/release-notes

[plotly-astra]: https://plotly.com/blog/gpt-6-3-astra-plotly-data-analytics-bench/
[plotly-sol]: https://plotly.com/blog/gpt-6-2-sol-plotly-data-analytics-bench/
