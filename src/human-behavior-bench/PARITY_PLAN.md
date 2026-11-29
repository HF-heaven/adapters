# Proposed parity experiment for Human Behavior Bench V1

**For review by the Harbor-Index team · Hefan Zhang · 2026-11-29**

I propose adapting all 239 released cases across Finance (60), Health (40), Recreation (84), and Values (55). Each task predicts a cohort’s survey response distribution. The original notebooks provide the prompts, labels and deterministic scorer. The tracker currently lists this benchmark as “Not adaptable right now”. Could you approve the public239 scope for this contribution? [Benchmark](https://www.runrehearsals.com/human-behavior-bench) · [Tracker entry](https://docs.google.com/spreadsheets/d/1mJbiASPm32DDNzEnV6eDGwpEf3FlMUe5dhkZmFjjSoo/edit#gid=621022018&range=A45:O45)

## Oracle result for review

The same oracle submitted the published proportions for every case in two complete Harbor Docker runs. Each run finished all 239 trials with zero exceptions and zero retries.

| Verifier | Cases at exactly 1.0 | Other rewards | Mean reward |
|---|---:|---|---:|
| Published Kaggle scoring (default) | 148 | 88 × 0.99995, 3 × 0.99990 | 0.999980334728 |
| Normalize single-choice reference (`--normalize-reference`) | 239 | — | 1.0 |

Kaggle normalizes the prediction and compares it with the rounded published reference. For example, the reference mass for `hbb-finance-0015` is 0.9999, so the best reward any unit-sum prediction can attain is 0.99995. The optional verifier divides each single-choice reference by its own sum before scoring. This also changes scores for some model predictions. The default verifier reached the published ceiling on every case. [Paired trial results](evidence/oracle-public239.csv) · [Normalized-run terminal output](evidence/oracle-normalized239.png)

I propose using the published Kaggle metric on both sides for parity. If you prefer normalized references for parity, I will apply that convention to the original-side runner as well before starting.

## Proposed comparison

| Decision | Proposal |
|---|---|
| Scope and sampling | Freeze 24 distinct survey questions before inference. Sample 6 Finance, 4 Health, 8 Recreation and 6 Values cases with seed 20261129. All released cases are unordered single choice. The adapter regenerates the subset with `--split parity`. [Frozen case IDs](src/human_behavior_bench/parity_ids.json) |
| Original side | Execute the pinned Kaggle notebook’s original case function and category aggregation. Replace the Kaggle chat context and proxy with a stateless OpenAI-compatible endpoint. The local bridge omits Kaggle’s platform cache, scheduler and outer infrastructure retries. |
| Harbor side | Run `human-behavior-direct@0.1.0` through Harbor 0.23.0 in Docker. The host-side agent submits the upstream prompt, writes raw output to the task container and lets the verifier normalize and grade it once. Both sides share the transport. A local fixture exercised a malformed response followed by a valid response. |
| Model and settings | Use one team-approved low-cost model and the same pinned model ID and endpoint on both sides. Require structured JSON output with a numeric `values` array, temperature 0, seed 0, max_tokens 2048 and up to two fresh format attempts for one sample. No tools or judge calls. |
| Run sequence | Start with five matched cases spanning all four categories on both sides. Compare prompts, request parameters, errors and coverage. Complete one matched 24-case run, inspect it, then run two more independent paired repetitions. Request budget covers 10 sanity task-runs plus 144 formal task-runs, with up to two generation calls per task-run. |
| Reporting | Report the four original category rewards and a separately labeled case-weighted mean over the 24 tasks. For each metric provide each side’s three raw run scores, mean ± sample SEM, overlap of run-score ranges and MSE between corresponding run scores. Log exact model, request parameters, raw responses, retries, per-case scores and cost. Investigate missing cases or non-overlapping ranges before interpreting results. |

Please confirm the model, endpoint and quota, and whether the local notebook bridge is acceptable for the original side. If native Kaggle execution is required, it will need a matched model and request configuration on that platform. Model parity is awaiting review. [Harbor-Index contribution guide](https://www.harbor-index.org/contribute#parity)
