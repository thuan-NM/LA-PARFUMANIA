# Lardva reference case — research protocol

LA PARFUMANIA | 0.4.0 | Proposed, not preregistered or approved experiment

## 1. Objective and questions

The rebuild is a longitudinal engineering case study, not by itself evidence that Lardva improves productivity. Collect routine operational telemetry under AE-010, and optionally run a separately approved controlled evaluation using Lardva's `research-experiment`, `performance-baseline` and evidence workflows. Research must not delay or weaken approved product gates. No real customers or private data in experiments.

- RQ1: Does Lardva reduce unverified completion, requirement omissions, and serious defects compared with a fixed baseline agent workflow?
- RQ2: Does the complete engineering toolchain change successful-task cost, tokens, elapsed time and review quality relative to Lardva alone?
- RQ3: Which tool contributions can be isolated through controlled ablations, particularly graph navigation and output compression?

Hypotheses H1/H2/H3 are directional proposals, not results: better verified completion/coverage; lower cost per verified task without quality degradation; fewer missed affected modules or unnecessary changes. Null and negative outcomes must be reported. No numerical savings target or statistical superiority claim preselected from observed results.

## 2. Study design

Freeze approved spec revision, baseline commit, tool releases, model/version, prompt, OS/container, dependency lockfile, time/token/spend caps and independent acceptance suite before each comparison. Select representative tasks after Lardva decomposition and before observing outcomes: scaffold/contract, catalog/filter, responsive/motion, auth, inventory/concurrent checkout, migration/import, cross-workspace change, and defect fix. Use a balanced task sample; document inclusions/exclusions and risk strata. Use independent isolated worktrees/DB/fixtures per run, identical test data, no shared sessions, context, index/cache or artifacts between arms (unless the planned study explicitly controls cold/warm state). No production/deploy privileges. Keep owner approvals for experiment exceptions separate from normal delivery.

| Arm | Treatment |
|---|---|
| A | Same approved specs, model/provider, budgets and verification; no Lardva or auxiliary skills, minimal fixed baseline prompt. |
| B | A + Lardva only, including its normal context and review protocol; match reviewer access/budget or report difference as part of treatment. |
| C | B + GitNexus + RTK + Caveman + Ponytail, pinned and verified. |
| Optional | C minus exactly one tool, or B plus exactly one tool; compare only matched arms. For Caveman, optionally include a plain concise-prompt control to distinguish generic brevity from skill effect. |

All arms have the same independent external acceptance checks and protected test suite; optional ablation does not exempt safe handling, privacy, or authorization. A/B may use a plain source navigation equivalent, not hidden auxiliary graph or skill hooks. Remove auto-loaded global skills/hook contamination via isolated provider profile; never uninstall user's global setup. Same provider/model across matched arms; cross-provider reviewer budget either matched in all arms or explicitly studied as part of workflow. Stratify by task and provider; randomized execution order with recorded seed; fresh session per run. Proposed pilot 3 repetitions per task/arm, not a powered final sample. Determine final sample size using pilot variance and preregistered effect/precision goals before main study. If only one provider/version or repo, generalization limited. No selective best-run reporting.

## 3. Metrics and data dictionary

Primary metrics: independent all-required-gates pass rate (numerator verified runs / all eligible assigned runs, including timeouts); verified requirement coverage (passed applicable acceptance IDs / applicable IDs); count of unresolved independently confirmed high-severity defects. Secondary: wall time, total tokens by category/provider, total cost if actual known, cost per verified run, retries, affected dependency recall against independent reference, change volume and unnecessary additions, reviewer precision/recall when ground truth exists. Report quality and effort together; do not equate code volume or tool-reported savings with product quality. Human scoring rubric for UI: fidelity, responsive states, keyboard, reduced-motion, performance and no overflow; blind evaluator to arm when possible.

| Field | Meaning |
|---|---|
| run_id / study_id / arm / task_id / repeat | Unique run and assignment |
| spec_sha / base_sha / final_snapshot / test_suite_sha | Immutable provenance |
| model / provider / reviewer / tool_versions | Exact observed identifiers or null |
| env / seed / cold_warm / budgets | Reproduction conditions |
| start_utc / end_utc / elapsed_ms | Wall-clock including review; separate setup if measured |
| input_tokens / output_tokens / reasoning_tokens / cache_tokens | Observed provider-native counters, semantics documented; null if unavailable |
| cost_amount / currency / cost_source | Actual billed or clearly labeled estimate, null if unknown |
| attempts / tool_calls / tool_metrics | Observed counts; RTK savings and Caveman estimates are separately labeled, not summed as provider token savings |
| assigned_ac_ids / verified_ac_ids / gate_results | Independent outcomes; commands/exits and evidence refs |
| findings / defects / diff_stats / impact_reference | Independent reviewer rubric and change scope |
| outcome / stop_reason / missing_fields | VERIFIED, BLOCKED, TIMEOUT, FAILED, or incomplete; no silent exclusion |

Use local JSONL/CSV aggregate with a versioned field dictionary; preserve original Lardva telemetry schemas as installed. Record measurement origin and unit, and avoid double-counting nested/reviewer/guest provider usage. Never infer token counts from words. No automatic export; redact secrets, PII, signed URLs, raw prompts and paths with private user information. Research data retention/export approved by owner; public release only sanitized artifacts and appropriate licenses. Routine operational runs are observational, not mixed into controlled estimates.

## 4. Analysis plan and threats

Report denominator and all failures/timeouts per arm; show per-task paired differences and medians/IQR plus confidence intervals (cluster/paired bootstrap by task when sufficient independent tasks). Report effect sizes and uncertainty; avoid significance claims from underpowered pilot. Use paired binary comparisons where applicable; preregister multiplicity handling for multiple secondary endpoints. Missing tokens/cost reported explicitly; do not impute unless method preregistered. Distinguish successful-run latency from all-run latency and include failed-run cost in cost per success. If zero verified runs, cost per verified run undefined, not zero. Report tool setup cost separately and inclusive totals. Report provider drift, learning/contamination, evaluator bias, unequal caps, graph coverage, cache, nondeterminism, task selection and single-repo external validity. Retain negative findings; no post hoc cherry-picking.

## 5. Deliverables and gates

Before experiment: approved protocol, task manifest, fixed prompts, assignment/seed, budget, permission, frozen independent tests, measurement capability and redaction plan. After: local run manifests, raw safe evidence, blinded ratings when practical, analysis scripts/version, sanitized dataset, reproducibility README and limitations. Stop on cap, contamination, security incident, unavailable evaluator or provider/model drift; mark and report. No experiments have been performed by this pack. No claim of publishability or statistically significant result. Reference for empirical standards: https://www2.sigsoft.org/EmpiricalStandards/ (check relevant method standards before final study design).
