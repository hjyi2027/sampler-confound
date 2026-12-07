# Tasks

*Status 2026-11-12: closed. A standalone project, not submitted to any venue.
See the last two entries. Everything above them is the log as it was written.
The unchecked boxes in Phases 1 to 4 belong to the variance study, which never
ran (see 2026-09-22). They stay unchecked because that is what happened.*

Deadline **Sept 6**, submit **Sept 5**. Today is Aug 26; ai4math (Aug 29) comes
first and this project formally starts Aug 30.

## Open questions that block Phase 1

- [x] **Provider key.** Fireworks, key in `.env` (gitignored). $25 of credit.
      Anthropic remains ruled out — its API no longer exposes any decoding
      parameters (see README).
- [x] **Model shortlist.** Resolved as a *rule*, not a list. Seven non-reasoning
      instruct candidates across five vendors in `MODEL_CANDIDATES`; the four
      levels are chosen by `select_models()` from measured pilot accuracy, not
      from published numbers. Model IDs still need checking against the live
      Fireworks catalog — a candidate that 404s drops out of the design silently
      unless noticed, so `select_models.py` warns on any missing pilot result.
- [x] **Near-peer, not a capability ladder.** Enforced by the selection rule:
      keep candidates inside a pre-registered accuracy band, then take the
      4-subset with the smallest spread. Band excludes ceiling and floor
      separately. Original note below.
- [ ] **Near-peer, not a capability ladder.** If the model factor spans a wide
      capability range, model variance is enormous and the sampler/model ratio
      collapses toward zero — the headline dies on a design choice rather than a
      fact. The comparison papers actually argue about is between near-peer
      models, and the grid should reflect that. Report the ladder version as a
      secondary analysis if it is cheap.
- [ ] **Benchmark ceiling.** Strong models sit near-ceiling on MATH-500, and a
      ceiling floors variance exactly like a floor does. AIME is likely to carry
      the headline; MATH-500 may end up the control.
- [x] **Does the provider honour `top_k` / `min_p`?** Probed 2026-08-27 with
      `scripts/probe_fireworks.py` across eight models. `top_k` 8/8, `top_p` 7/8,
      `temperature` 6/8, `min_p` 3/8. Support is per-MODEL, not per-provider.
      The `minp` cell was dropped as a result; see the decisions log.

## Phase 1 — Design lock (Aug 30)

- [x] Repo scaffold
- [x] Port variance decomposition from *Unauthored by Design*
- [x] Dependent variable -> binary correctness (`decompose_items`)
- [x] Dependent variable -> continuous per-problem solve rate
      (`solve_rates` + `decompose_solve_rate`), with binomial-noise correction
- [x] Answer normalisation + exact-match grader
- [x] Hand-verification harness (`scripts/verify_grader.py`, stratified)
- [ ] Actually run the 50-sample hand-verification (needs sweep output)
- [x] Benchmark loading: MATH-500 + AIME (`samplerconfound/benchmarks.py`,
      `scripts/fetch_benchmarks.py`), pinned by sha256 and stratified draws
- [ ] Generation harness with disk cache
- [x] Freeze the grid (`configs/*.template.json`, `scripts/freeze_grid.py`)
- [ ] Run the model pilot, then `scripts/select_models.py` -> `configs/main.json`
- [ ] Smoke-run end to end at 1/20 scale
- [x] Probe Fireworks sampler support and per-generation token cost

## Phase 2 — Main sweep (Sept 2)

- [ ] Run the full grid; log every generation, not just the verdict
- [ ] Accuracy-level decomposition -> sampler share vs model share
- [ ] Comparison-inversion rate
- [ ] Item-level three-way decomposition
- [ ] Bootstrap CIs on everything

## Phase 3 — Agentic extension (Sept 3)

- [ ] Multi-step condition: 1, 3, 5 steps
- [ ] Does sampler-attributable variance grow with step count?
- [ ] Report the null plainly if it does not

## Phase 4 — Writing (Sept 4-5)

- [ ] Results, Method, Intro, Related Work, Limitations, Abstract last
- [ ] Fig 1: variance decomposition stacked bar
- [ ] Fig 2: variance share by step count
- [ ] NeurIPS template, 4 pages, fully anonymised
- [ ] Submit Sept 5

## Decisions log

- **Replicate, not seed.** See README. Provider seed handling is undocumented and
  Fireworks is known to ignore it for text. The design does not depend on it.
- **API-only.** No GPU on this machine; local inference caps near 1-1.5B.
- **Accuracy-level is the headline, item-level is the supplement.** The ratio has
  to be stated in the units papers publish in, or reviewers will not accept that
  it bears on cross-paper comparison.
- **Verdicts are three-valued.** `correct` / `incorrect` / `unparseable`, and
  `Verdict.correct` returns `None` for the third rather than `False`. Standard
  harnesses score an unparseable response as wrong, which merges "got the maths
  wrong" with "formatted the answer oddly." Those come apart under decoding
  change — high temperature produces messier output — so a binary grader would
  route formatting variance straight into the sampler component and report it as
  the finding. Accuracy is reported both ways (`accuracy_strict`,
  `accuracy_parsed`) plus the unparseable rate per cell.
- **Solve rate gets a binomial-noise correction.** A rate measured from R
  replicates carries p(1-p)/R of sampling noise even when the underlying rate is
  fixed, and it all lands in the residual. Uncorrected, every variance share —
  the sampler share included — is deflated by a factor that depends on R, so the
  headline ratio would move when the sweep was rerun with a different replicate
  budget. That is a property of the budget, not of the world.
- **Integer answers require exact numeric equality.** A relative tolerance made
  1000000 and 1000001 match, so the grader got more forgiving exactly where the
  arithmetic got harder. Caught by a test, not by inspection.

- **The grid is frozen; the model levels are not chosen yet, on purpose.**
  Everything else — six sampler configs, 5 replicates, 200 MATH-500 problems,
  all 60 AIME 2024+2025 problems, max_tokens 2048, one prompt template — is
  fixed in `configs/main.template.json` and `configs/aime.template.json`. The
  model slot is empty and `Design.validate()` rejects an empty model list, so a
  template cannot be run by accident. Levels come from `select_models()`, a
  pre-registered rule written before any pilot data exists: keep candidates
  whose *measured* pilot accuracy falls in [0.55, 0.90], then take the 4-subset
  with the smallest spread, ties to family diversity. Selecting on published
  leaderboard numbers was rejected — each was measured under its own
  undisclosed decoding config, which is the defect this paper documents, so the
  grid would refute the paper.
- **Two configs, not one benchmark factor.** Benchmark is never a factor inside
  a single ANOVA: problem difficulty is not commensurable across MATH-500 and
  AIME and the cell counts differ. Each is decomposed separately.
- **max_tokens 2048, non-reasoning models only.** Reasoning models expose an
  effort / thinking-budget knob that moves accuracy on its own; it would sit
  inside the model factor and confound it with the decoding factor. Budget at 4
  models: 24,000 + 7,200 = 31,200 generations.
- **The pilot uses a disjoint problem draw** (`PILOT_PROBLEM_SEED = 1729`).
  Choosing models on the same items they are then scored on puts selection
  noise into the model component — the headline ratio's denominator.
- **Benchmarks are pinned, not fetched at run time.** `scripts/fetch_benchmarks.py`
  downloads MATH-500 (500) and AIME 2024+2025 (30+30) once into `data/*.jsonl`
  and records a sha256 per file in `data/MANIFEST.json`; `benchmarks.load()`
  verifies it on every load. The problem set is a factor in the three-way
  decomposition, so a dataset revised upstream between the pilot and the sweep
  would move the problem component and the residual with no code change to
  explain it.
- **Draws are hash-ordered, not `random`-ordered.** Problems are ranked by
  `sha256(f"{seed}:{id}")`, so a draw is identical on any interpreter and any
  platform. `random.Random.sample` is not contractually stable across CPython
  releases, and a draw that shifted under a Python upgrade would silently
  disagree with published numbers. The three splits are pinned by digest in
  `tests/test_benchmarks.py`.
- **The MATH-500 draw is stratified by level.** A uniform 200-of-500 leaves the
  difficulty mix to chance, and difficulty decides whether a cell sits near
  ceiling or floor — both of which flatten the variance being measured. Largest-
  remainder allocation keeps the realised mix within one problem of the full
  benchmark's, which also keeps the 200-problem accuracy comparable to published
  MATH-500 numbers.
- **Contamination does not threaten the design, with one exception.** Every
  reported quantity is a within-benchmark variance component, and contamination
  shifts the *level* of accuracy, which cancels out of a decomposition taken
  around the grand mean. The exception is *differential* contamination: a model
  that alone has memorised the set sits at ceiling, loses the variance decoding
  would produce, and deflates the sampler component. `PILOT_BAND`'s 0.90 upper
  edge prices such a model out of the grid, and including AIME 2025 — which
  postdates several candidates' cutoff — makes a 2024-vs-2025 gap visible.

## 2026-08-27 — the provider survey changed the design

- **No GPU.** Confirmed: Apple M4, 8 GPU cores, 16GB unified, no CUDA. Local
  inference caps near 1-1.5B, far under the band the grid needs. The bulk is API.
- **The frozen shortlist did not exist.** Every Qwen2.5, Llama-3.x,
  Mistral-Small and Gemma id returns 404. Fireworks serverless is now eighteen
  chat models and all are reasoning models, so the "non-reasoning instruct"
  criterion is unsatisfiable here at any price. Re-registered before any pilot
  data existed, which is the only moment that is legitimate.
- **`min_p` is honoured by 3 of 8 models, and it is per-model.** That is worse
  than a uniform failure: the `minp` cell would be a real condition for some
  levels and an exact duplicate of `hightemp` for others, manufacturing a
  model x sampler interaction indistinguishable from the finding the two-way
  decomposition reports. The cell was dropped; the grid is five configs. The
  inconsistency itself goes in the Discussion — a widely used decoding parameter
  accepted and discarded, silently and undocumented, is this paper's own thesis.
- **`top_p` is honoured by 7 of 8.** muse-glimmer-30b ignores it, which would
  break `standard` — the de facto default and the paper's motivating case.
  minimax-m2p7 rejects `temperature > 1.0` outright, so the grid's range is
  unreachable there. Both are excluded by `supports_grid()`; unprobed counts as
  unsupported, because an unverified parameter is indistinguishable from a
  working one until the numbers are already wrong.
- **Four of eight models are non-deterministic at temperature 0.** Recorded per
  candidate rather than averaged over. Per the earlier decision this is
  reportable, not disqualifying: it is genuine variance at a fixed configuration,
  which is what the replicate dimension measures.
- **`reasoning_effort` is pinned to "low" in FIXED.** At "medium" a single AIME
  generation exceeded a 180s read timeout, which across 26,000 generations is not
  a budget problem but an impossibility. It is a decoding-adjacent knob that
  moves accuracy on its own, so pinning and reporting it is the only honest
  option — and it belongs in the Discussion as the 2026 version of the same
  defect.
- **`max_tokens` 2048 -> 8192.** Truncation grades as unparseable rather than
  wrong, and truncation frequency rises with temperature, so a tight cap would
  manufacture sampler-correlated unparseability and report it as the finding.
  Billing is by tokens emitted, so headroom is free.
- **Budget is a constraint on the chosen SET, not on each candidate.** An even
  per-model division rejects a model costing slightly over its share even when
  the others are cheap enough to cover it. Five of fifteen 4-subsets are
  affordable, ranging $10.91 to $17.05 at 1.5x safety against $25.
- **Format compliance varies run to run.** The same AIME problem at T=0.7
  sometimes ends with `Answer: 204` and sometimes finishes cleanly without the
  required line. Early support for the three-valued grader, and a reason to
  expect the unparseable rate to be a live dependent variable rather than a
  rounding error.

## 2026-08-27 — grader hand-verification, 50 samples

Ran at last, against 500 real generations (2 models x 5 samplers x 50 problems,
pilot MATH-500 + AIME). **50/50 agreement, 100% in every stratum, zero false
positives.** Worksheet and labels in `runs/grader_check/`.

It did not start there. The first pass scored **30/50**, and the sample found
five distinct grader bugs, each a false negative:

1. **`\( ... \)` not stripped.** Models wrap answers in inline math far more
   often than in `$ ... $`. Also `\displaystyle`, `\tfrac`. Correction: this was
   recorded as "nine of fifty items" for inline delimiters alone, but nine was
   the TOTAL false-negative count across this bug, `\tfrac`, and the
   parenthesised-fraction bug below.
2. **`(3)/(5)` vs `3/5`.** `frac_to_slash` parenthesises unconditionally so
   `\frac{a+b}{c}` stays correct, which then failed to match a model that wrote
   the slash form directly. Redundant parens around a bare token are spelling.
3. **`last_number` on truncated responses.** Eleven of fifty ran out of tokens
   mid-derivation. The fallback returned whatever number the model was last
   manipulating, and in ONE case that number was the gold answer — a response
   that never stated an answer was scored **correct**. `grade(truncated=True)`
   now refuses the fallback; `answer_line` and `boxed` still survive truncation.
4. **Markdown answer lines.** `**Answer: 204**` and `**Answer:** 204` defeated
   the `^\s*answer` anchor and fell through to `last_number`, which then picked
   "13" out of `\frac13`. All four residual disagreements were this.
5. **The worksheet truncated the wrong end.** Long responses were cut to the
   first 2000 chars, hiding the final answer — so the eleven most informative
   items were literally unverifiable as printed. Truncates the middle now.

Two process bugs, both of which produced a *wrong verification result* rather
than an error:

- **Labels were carried across a regrade by item number.** Fixing the grader
  moves records between strata, which changes the draw, so position-matched
  labels described different problems and reported a meaningless 60%. Worksheet
  items now carry a stable `key` (model|sampler|problem_id) and `--carry-labels`
  matches on it.
- **Verdicts written at generation time go stale** the moment `grade.py` changes.
  `--regrade` re-scores from stored responses with no API calls.

What the corpus says about the grader as a measuring instrument:

| sampler  | acc_strict | acc_parsed | unparseable | truncated | last_number |
|----------|-----------:|-----------:|------------:|----------:|------------:|
| greedy   |      78.0% |      88.6% |       12.0% |     11.0% |        0.0% |
| lowtemp  |      81.0% |      90.0% |       10.0% |     10.0% |        0.0% |
| standard |      80.0% |      88.9% |       10.0% |     10.0% |        0.0% |
| hightemp |      76.0% |      87.4% |       13.0% |     13.0% |        0.0% |
| topk     |      75.0% |      85.2% |       12.0% |     12.0% |        0.0% |

- **The `last_number` fallback is now used 0% of the time.** Before the fixes it
  ran at 12-17% and *rose with temperature* — the lenient extraction path being
  taken more often in exactly the direction that would have put grader leniency
  into the sampler component. Fixing the answer-line regex removed it entirely,
  which is a far better outcome than reporting it as a caveat.
- **Unparseable is now exactly truncation** (unparse% tracks truncated% to
  within a point). That is honest: those responses genuinely have no answer.
- **Truncation runs 10-13% and is highest at hightemp and topk.** A real effect,
  not a grader artifact, and concentrated in AIME. Worth watching: at 8192
  max_tokens roughly one AIME generation in eight yields no answer at all.

## 2026-08-27 — 1/20 smoke run, end to end

Ran `run_pilot.py -> select_models.py -> run_sweep.py -> analyse.py` at 1/20
scale. Only problems are scaled (200 -> 10, 60 -> 3); models, samplers and
replicates stay at full 4 x 5 x 5, because the design's shape is what a smoke run
exists to exercise. 1,300 generations, exactly 1/20 of 26,000.

**Mechanically it passed.** 1000/1000 and 300/300, zero failures, both grids
balanced. Retry-with-backoff and round-robin-by-model held: not one 429 survived,
against 35% losses before those were added.

It found four things worth the $1.50 it cost.

**1. The budget estimate was wrong by 3.4x, and wrong in a way an average hid.**
`pricing.py` assumed 300 output tokens per generation. Measured: 1,021 on
MATH-500, 2,252 on AIME. The full grid costs **$30.05 against a $25 budget**
before any safety factor. Worse, output length varies four-fold ACROSS MODELS and
correlates with price — minimax-m3 emits 2,057 tokens where gpt-oss-120b emits
519, and costs four times as much per token. Its grid share alone is $20.16; the
other three levels together are $9.79. A single per-benchmark average hid exactly
the model that breaks the budget. `MODEL_TOKENS` now carries measured per-model
profiles and `grid_cost_usd` prefers them, falling back to the global mean for
unmeasured candidates — which are therefore costed optimistically, so anything
new must be smoke-run before it is trusted.

**2. A bootstrap CI that excluded its own point estimate.** The run reported
`sampler:model ratio = 0.000, 95% CI [0.013, inf]`. `_boot_ratio_two_way` was
discarding every bootstrap replicate whose ratio was zero, but those zeros are
data: the components are method-of-moments estimates clamped at zero, so the
ratio's sampling distribution has a genuine atom there. Dropping them biases the
interval upward and, at an observed zero, produces an interval a reader would
take as significantly nonzero. Fixed; now reports `[0.000, 2.319]`.

**3. Only one affordable 4-subset now exists**, so the budget — not the near-peer
rule — determines the grid: nemotron-lightning + gpt-oss-20b + gpt-oss-120b +
deepseek-v4-flash, $17.45, pilot spread 0.08 across three vendors. That is
acceptable near-peer-wise but it means `select_models` is no longer choosing.
Worth stating in Limitations, or buying back headroom by cutting replicates.

**4. minimax-m3 has a large, model-specific unparseable rate** — 10-18% on
MATH-500 and 26-33% on AIME, against ~0% for every other model, and it rises with
temperature. Its strict and parsed accuracies differ by 10 to 33 points where the
others are identical. That single model was driving most of the model:sampler
interaction term. It is now priced out of the grid, but the effect is real and
worth a sentence: unparseability is not uniform across models, so a harness that
scores unparseable as wrong penalises some models far more than others.

**Wall clock, measured:** MATH-500 ran at 1.0 gen/s with 8 workers; AIME at
0.1-0.5. Extrapolated, the full sweep is roughly **6 hours for MATH-500 and 17+
for AIME**. It needs to run overnight, and resumability is not optional.

**On the numbers themselves: they mean nothing yet.** MATH-500 sits at 80-98% —
ceilinged, as predicted. Resampling variance is 55-68% of the total at this
scale, and the sampler component clamps to zero everywhere. Ten problems and
three problems cannot support a variance decomposition. The smoke run tested the
pipeline, not the hypothesis.

## 2026-08-27 — final grid decision

Budget headroom granted (a little over $25 acceptable). Decisions, in order of
how much they matter:

**minimax-m3 is excluded on scientific grounds, not cost.** Its accuracy is
dominated by a formatting artifact: 26-33% unparseable on AIME and 10-18% on
MATH-500, against ~0% for every other model, with 100% *parsed* accuracy on AIME.
Including it injects a large model main effect that inflates the headline ratio's
DENOMINATOR for a reason unrelated to model capability, plus a model:sampler
interaction that is about formatting rather than correctness. That is the same
class of error as the capability-ladder trap. It also doubles the near-peer
spread, 0.08 -> 0.16. Cost ($28.22 of a $30 budget) merely agrees.

**Four model levels is what the catalogue affords, and no budget fixes it.**
There is no fifth affordable near-peer candidate: muse-glimmer ignores top_p,
minimax-m2p7 rejects temperature > 1.0, kimi-k2p6 is $49 and degenerates at
T=1.5, and the unprobed frontier models price at $50-200 each at measured token
volumes. So the model component's precision is capped by the provider, not the
wallet — and that goes in Limitations.

**The headroom was spent on sampler levels instead, 5 -> 7.** Trap #4 says a
factor with k levels has realised level variance scattering by roughly
sqrt(2/(k-1)) — 71% at five, 58% at seven. Model levels cannot be bought;
sampler levels can, and the sampler component is the headline's numerator. Added
`midtemp` (T=0.5, top_p=0.9) and `tightnucleus` (T=1.0, top_p=0.8): both use only
parameters measured as honoured by all four levels, both are configurations
practitioners actually ship, and both were chosen before any sweep data existed.
This also restores the grid to seven conditions after min_p cost it one.

**nemotron-lightning's "narrow output distribution" flag does not transfer.**
The probe found 2/8 distinct completions at T=1.5, but that was a one-word noun
prompt with a strong mode. On the real task its accuracy range across samplers is
8% — identical to gpt-oss-20b's. Recorded because it nearly cost the grid a
level: a diversity probe on a degenerate prompt does not predict task-level
sampler sensitivity.

**But nemotron was being costed optimistically**, exactly as the fallback was
designed to warn: no measured profile, so it used the global mean. Measured, it
is the most verbose model in the catalogue — 1,576 output tokens on MATH-500 and
5,980 on AIME — though cheap enough per token ($0.20/M) that its grid share is
$4.80.

**Final grid:** 4 models (nemotron-lightning, gpt-oss-20b, gpt-oss-120b,
deepseek-v4-flash) x 7 samplers x 5 replicates x (200 MATH-500 + 60 AIME) =
**36,400 generations, $18.63 raw / $23.28 at 1.25x safety.**

`BUDGET_SAFETY` drops 1.5 -> 1.25: the blunt factor existed because token counts
were guessed from three problems at one temperature, and they now come from 1,300
generations spanning every sampler and model level.

**Wall clock is the real constraint, not money.** Measured 1.0 gen/s on MATH-500
and 0.1-0.5 on AIME at 8 workers, so 36,400 generations is roughly 16-20 hours.
It runs overnight and resumability is load-bearing. If that proves too long,
dropping back to five sampler configs is a one-line change that returns ~30% of
the wall clock at the cost of numerator precision.

## 2026-08-27 — grid frozen for the real sweep

Full-scale pilot (100 held-out MATH-500 level 4-5 problems, `standard` sampler),
400 generations, ~35 min:

| model | acc_strict | unparseable |
|-------|-----------:|------------:|
| deepseek-v4-flash-0731 | 84.0% | 3.0% |
| gpt-oss-20b | 83.0% | 0.0% |
| gpt-oss-120b | 80.0% | 2.0% |
| nemotron-lightning-3p5-30b-a3b | 74.0% | 14.0% |

All four inside the pre-registered band [0.40, 0.97], spread 0.10, three vendors.
Nothing sits at floor or ceiling, so the hard-stratum proxy did its job — full
MATH-500 would have put these at 95%+ and ranked nothing.

`configs/main.json` and `configs/aime.json` are written. **36,400 generations,
$18.63 raw / $23.28 at 1.25x safety.**

Watch item: nemotron-lightning carries a 14% unparseable rate against 0-3% for
the others. Far below minimax-m3's 26-33%, which is why it stays in, but it will
contribute a strict-vs-parsed gap that the other three do not, and that gap is a
model main effect. If it turns out to vary with sampler, the three-valued grader
is the only thing keeping it out of the sampler component.

Also fixed: `Path.relative_to` crashed three separate scripts at the very end of
runs that had already completed and written their output. The loss was never the
data, it was the exit code — a wrapper checking it would read a finished pilot as
a failure. `samplerconfound/paths.py` now centralises this.

## 2026-08-27 — gpt-oss-20b withdrawn; grid drops to three levels

`gpt-oss-20b` returned 404 from the inference API within hours of the grid being
frozen with it as a level, while remaining listed on the public pricing page.
Persistent across 20+ minutes and three catalogue listings. It is kept in
`MODEL_CANDIDATES` with `available: False` rather than deleted — a benchmark
model vanishing from a provider mid-study is a reproducibility fact worth
reporting, and it is the same argument the paper makes about decoding configs.

No affordable replacement exists. Probed and priced:

| candidate | honours all params | pilot acc | full-grid share |
|-----------|:---:|---:|---:|
| qwen3p7-plus | yes | 90.0% | $52.70 |
| nemotron-3-ultra-nvfp4 | yes | not piloted | higher still |
| minimax-m3 | yes | 84% | $28.22 |

qwen3p7-plus is both verbose (2,175 output tokens on the pilot) and expensive
($1.60/M). minimax-m3 is affordable-ish but was excluded on scientific grounds.

**Decision: run three levels, and keep the fourth slot open.**

Reversing minimax-m3's exclusion was the obvious move and is the wrong one. Its
strict accuracy is depressed roughly 30 points below its parsed accuracy by
unparseable output alone. That is a large model main effect made entirely of
formatting, and the model component is the headline ratio's DENOMINATOR — so
including it would bias the headline downward through an artifact. Three clean
levels with an honest limitation is more defensible than four with a known
distortion a reviewer can name.

Cost of the choice, stated plainly: a variance component from k levels has
relative scatter sqrt(2/(k-1)), so the model component goes from 82% at four
levels to **100% at three**. That belongs in Limitations in those words.

The slot stays open because the sweep is resumable and `design_fingerprint`
deliberately does not hash the model list. If gpt-oss-20b redeploys mid-run,
adding it back costs 9,100 generations and $2.31, and the finished cells stand.

**Frozen: 3 models x 7 samplers x 5 replicates x (200 + 60) = 27,300
generations, $16.32 raw / $20.40 budgeted.**

## 2026-08-27 — variance attribution

`analyse.py` now prints one table answering the roadmap question directly: share
of total variance for model, sampler, problem, every interaction, and the
replicate term — with the number of levels behind each share and the resulting
relative scatter beside it.

Two things worth recording.

**"seed" is the roadmap's word; the design calls it replicate.** The provider
ignores the seed parameter on text, so what the replicates measure is resampling
variance at a fixed configuration — the quantity a seed would have controlled had
it worked. The table labels it as both so the mapping is not left implicit.

**A share is only as precise as the number of levels behind it, and the
bootstrap does not cover that.** The interval resamples replicates within cell,
not factor levels, so a model share estimated from three levels carries ~100%
relative uncertainty that no reported CI reflects. The table now prints it.

**Correction:** earlier notes said seven factor levels give 63% scatter. sqrt(2/6)
is 0.577, so it is **58%**. The wrong figure appeared in three places and is now
computed by a test rather than recalled.

The three-way EMS algebra — the piece written fresh for this project — is
validated: all eight components recovered unbiased across 40 simulated draws,
sums of squares orthogonal to 1e-10, shares partitioning to exactly 1.

## 2026-08-27 — core metric 1, and a power problem

Core metric 1 is the sampler:model variance ratio, claim threshold **0.1** —
"within an order of magnitude", not "sampler wins". `analyse.py` now states it
as a ratio with a verdict against that threshold.

**The interval we were about to publish was not a confidence interval for this
quantity.** Measured over 60 simulated grids of the study's exact shape with a
known true ratio of 0.25, the replicate bootstrap covered the truth **22% of the
time against a nominal 95%**. It resamples replicates within cell, so it carries
measurement noise and none of the level uncertainty that dominates a ratio built
from three model levels. Publishing it would have overstated confidence roughly
fourfold.

`sampler_to_model_ci_levels` is the replacement: a parametric bootstrap that
regenerates whole grids of the same shape from the fitted components, so level
uncertainty propagates by construction. Coverage 83% — still optimistic, because
it plugs in noisy component estimates and assumes normal level effects, which
cannot be checked from three draws. Report it, and say it is approximate.

**The power analysis is the uncomfortable part** (`scripts/power_check.py`,
calibrated to the real sweep: 200 problems, pilot-implied model variance):

| true ratio | 3 models: point / CI | 4 models: point / CI |
|-----------:|---------------------:|---------------------:|
| 0.05 | 40% / 0% | 30% / 0% |
| 0.10 | 52% / 0% | 50% / 0% |
| 0.25 | 72% / 10% | 85% / 18% |
| 0.50 | 82% / 35% | 95% / 32% |
| 1.00 | 95% / 57% | 98% / 60% |
| 2.00 | 98% / 78% | 100% / 82% |

Read the CI columns. **Even if sampler variance exactly equalled model variance,
this design would produce an interval clearing 0.1 only 57% of the time.** At the
threshold itself it never does. A CI-backed version of the claim is out of reach.

Three consequences.

1. **More problems and more replicates do not help.** Level uncertainty depends
   on the number of model and sampler levels alone. The $16 and 15 hours buy
   precision on cell accuracies, which is not the binding constraint.
2. **The fourth model level barely helps either** — 0% to 0% at the threshold,
   10% to 18% at ratio 0.25. That retroactively justifies dropping gpt-oss-20b's
   replacement rather than paying $28-53 for one, but for a different reason than
   the one recorded above.
3. **The claim has to be framed as measurement, not as a test.** "We measure the
   ratio at X, with an interval of Y, and note it is not small" is supportable.
   "We show sampler variance is within an order of magnitude" is not, unless the
   observed ratio comes in above about 2.

**The inversion rate is the better-powered headline.** It counts, over observed
cells, how often swapping the decoding config flips the ranking of two models —
no variance components, no few-level extrapolation. With 3 models x 7 samplers
that is 63 comparisons, giving a binomial SE near 6%. The smoke run showed 31.7%
raw and 3.3% decisive. That statistic the design can actually support, and it
makes the same argument in the units reviewers care about: how often a published
comparison would have come out the other way.

## 2026-08-27 — inversion rate promoted to the headline

Acting on the power finding. The sampler:model ratio stays as core metric 1 and
is reported as a measurement; the **inversion rate leads the paper**, because it
is the claim this design can actually support.

Auditing it as the new headline found a defect that landed exactly on the
motivating case. The decisiveness test used the REPLICATE standard error within
each cell. At temperature 0 a deterministic provider returns identical
replicates, so that SEM is exactly zero and `abs(d) > z * 0` holds for any
nonzero difference — every greedy comparison counted as decisive by
construction, on the configuration evaluation harnesses claim to use. Two of four
greedy cells in the smoke run had an SEM of exactly zero.

`inversion_rate_paired` fixes it with the standard error the claim actually
needs. The assertion is "a published comparison would have come out the other
way", which is about benchmark noise — dominated by which problems are in the
set, not by resampling at fixed configuration. So the SE is computed over
PROBLEMS, paired: each problem contributes the difference of the two models'
solve rates, and both models face the same problems so shared difficulty cancels
rather than inflating the error. It stays finite when a cell is deterministic.

On the smoke data the correction takes the decisive rate from 3.3% to **0.0%** —
the entire 3.3% was deterministic-cell artifact.

**Power, from the measured per-problem paired sd of 0.308:**

| problems | paired SE | min diff for decisive | required sampler swing |
|---------:|----------:|----------------------:|-----------------------:|
| 10 (smoke) | 0.097 | 19.1% | 38.2% |
| 60 (AIME) | 0.040 | 7.8% | 15.6% |
| 200 (MATH-500) | 0.022 | 4.3% | **8.5%** |

Observed swings on decoding alone in the smoke run: 6.0%, 8.0%, 16.0%, 6.0%.
So at 200 problems the metric is powered, marginally — it detects a decisive
inversion when a model's accuracy travels about 8.5 points across configs, and at
least one model travelled 16. Caveat for the paper: those swings are themselves
measured on 10 problems and so are noisy and biased upward; the real ones may be
smaller. AIME at 60 problems needs a 15.6-point swing, which is a lot even there.

**The comparison that is the paper**, straight out of the smoke run: gpt-oss-20b's
reported MATH-500 accuracy travels 16 points on decoding configuration alone
(80.0% greedy to 96.0% lowtemp), while the mean gaps between the four models —
the differences a reader interprets as progress — run 2.0% to 7.6%. The decoding
knob moves the number further than the model choice does. That sentence needs no
variance components at all.

## 2026-09-07 — core metric 2: the quotable inversion

Metric 2 was already implemented and promoted to headline on Aug 27. What was
missing is the thing the metric is *for*: a rate is an aggregate, and aggregates
are easy to discount. The examples carried differences but not the accuracies
themselves, so nothing in the output could be quoted.

`quotable()` renders the strongest inversions as sentences, naming both
accuracies, both decoding configurations by their actual parameters, and the
direction of each flip. Ranked decisive-first, then by the SMALLER of the two
margins — a reader's objection lands on the weaker side of a flip, not the
stronger, so ranking on the sum or the maximum would promote examples that are
easiest to attack.

Sample output on smoke data (10 problems, so all are inside benchmark noise):

> Under greedy, deepseek-v4-flash-0731 scores 94.0% and gpt-oss-20b scores
> 80.0% — deepseek-v4-flash-0731 leads by 14.0%. Change only the decoding
> configuration to lowtemp and gpt-oss-20b scores 96.0% against
> deepseek-v4-flash-0731's 88.0% — the ranking reverses, by 8.0%. Same models,
> same problems, same prompt, same grader.

Parameters are read from the per-generation `params` field rather than the config
file, so a quote names "temperature 0.7, top-p 0.95" and reflects what was
actually sent. Smoke records predate that field and fall back to the config id.

## STATUS AS OF 2026-09-07

**The sweep never ran.** `runs/` holds the pilot, the smoke run and the probes;
there is no `runs/main/` or `runs/aime/`. Last repo activity was Aug 28.

**The MATH-AI deadline (submit Sept 5, deadline Sept 6) has passed.** Every
number in the analysis output above is from the 1/20 smoke run and is not a
result: 10 problems per cell, everything inside benchmark noise, the sampler
component clamped to zero.

What is ready and validated: benchmarks pinned, grader hand-verified at 50/50,
grid frozen at 3 models x 7 samplers x 5 replicates, runner resumable and
balance-checked, both core metrics implemented with their power characterised.
What is missing is one command and $16.32.

## 2026-09-07 — an interval for the inversion rate

The headline metric was being reported as a bare proportion. Phase 2's "bootstrap
CIs on everything" had not reached it.

**The obvious interval is binomial over the comparisons, and it is wrong.** With
3 models and 7 samplers there are 63 comparisons drawn from 21 cells, so each
cell feeds about twelve of them. Treating the comparisons as independent draws
overstates the effective sample size. Measured against a known population rate at
exactly this grid shape, the binomial covered **84% against a nominal 95%** — it
is anti-conservative, not merely differently scaled. The problem-cluster
bootstrap covered 100%.

`bootstrap_inversion_ci` resamples **problems**, which is the sampling unit the
claim is about: "on a benchmark like this one, how often would the ranking flip".
Resampling problems moves every cell coherently — a problem that favours one
model shifts all of that model's cells at once — which is exactly the dependence
that makes the comparisons non-independent.

The sharpest way to see the difference: a binomial width is a function of the
comparison count alone, so halving the problems leaves it unchanged even though
half the evidence is gone. There is a test for that.

On the smoke run the correction matters a lot: raw rate 31.7%, binomial CI
[19.9%, 43.4%], cluster CI **[0.0%, 46.7%]**. The binomial excludes zero; the
honest interval does not. On ten problems the inversion rate is not
distinguishable from none at all. At 200 problems the two widths are comparable
(0.244 vs 0.225) and it is the calibration that differs, not the scale.

**Correction:** I previously quoted a "binomial SE near 6%" for this metric in
the power discussion and in an earlier commit message. That figure assumed
independence the comparisons do not have, and it should not be used.

## 2026-09-07 — make the repo tell the truth

No roadmap item named, so: the deadline has passed and the repo is now the
deliverable, and it was lying in four places.

**README was from Aug 26**, before every decision since. It stated the grid as
"3 models x 6 samplers x 5 reps x 200 problems = 18,000" and costed it at "~600
output tokens each". Reality: 3 x 7 x 5 x 260 = 27,300 generations at 1,021 and
2,252 measured output tokens, $16.32. It also described caching as "under a hash
of the request", which was never how the runner worked. Rewritten, with the
deadline situation stated at the top rather than left for a reader to infer, and
a new section for the findings that stand without the sweep.

**`make smoke` invoked `python3 -m samplerconfound run --config
configs/smoke.json`** — no module entrypoint, no such config. **`make probe` ran
the Anthropic probe** under a comment claiming it verified the provider before
money was spent; Anthropic is the provider this study ruled out. Both fixed, and
targets added for pilot, select, sweep, analyse and power.

**`N_MODEL_LEVELS` was still 4 while the frozen configs held 3.** `make select`
would have failed today with "only 3 candidates landed inside the band" — a
catalogue change reported as a band problem. Set to 3, with the reason and the
cost (model component scatter 82% -> 100%) recorded at the definition, and two
tests now pin the level count against the configs and against the candidate list
so they cannot drift apart again.

**`requirements.txt` omitted `anthropic`**, imported by the legacy probe. Left
commented rather than added: nothing in the sweep or the test suite needs it.

**Verified rather than assumed:** a fresh `git clone` into a clean venv installs
from `requirements.txt` and runs all 215 tests green.

**gpt-oss-20b re-checked on 2026-09-07: still 404**, eleven days after
withdrawal. That is a settled state, not a blip.

## 2026-09-09 — resume under SIGKILL

The resume path had never been exercised by an actual kill. The existing test
deleted lines from a file; the smoke run completed cleanly. Tested properly: 210
generations, `kill -9` at 92 records with six writers in flight, restart.

**Result: zero completed generations re-billed.** Verified by `request_id`
rather than inferred — a re-run cell would carry a new id from the provider.

| check | result |
|---|---|
| records after restart | 210, 210 unique cells, 0 duplicates |
| pre-kill cells present | 92/92 |
| pre-kill `request_id`s changed | **0** |
| resumed run's own accounting | `92/210 done, 118 to run` |
| `design_fingerprint` across the kill | `f20740bcf5edc37c`, unchanged |
| pre-kill token counts | unchanged |
| balance | balanced, exit 0 |
| file integrity after SIGKILL | ends with newline, 0 unparseable lines |

Cost $0.28. No torn line occurred: `write()` + `flush()` under the lock is a
single syscall the kernel completes regardless of the signal.

**"Zero re-billed" has a bound, not an absolute.** Requests in flight when the
kill lands were billed by the provider and never reached disk, so they are
re-issued on resume. That is inherent to any non-transactional API and is capped
at one per worker — six here, ~15,000 output tokens, under 3% of the test and
about half a cent on the real sweep.

Two gaps the test exposed, both closed:

**`flush()` is not `fsync()`.** Flushing reaches the kernel, which survives
SIGKILL — hence the clean recovery — but not power loss, which on a laptop
running a twenty-hour sweep is a real event. Measured cost of `fsync` per record:
1.8 seconds across the entire 27,300-record sweep. Added.

**Nothing prevented two sweeps writing one file.** Both would snapshot the same
`done` set, decide on the same remaining work, and bill all of it twice.
`RunLock` refuses, and the ordering is the point: the lock is taken *before*
`done` is read, because a lock acquired afterwards leaves open exactly the window
it closes. A stale lock — which is what SIGKILL always leaves — is detected by
checking whether the PID is alive and cleared, so the guard never blocks the
resume it exists to protect. `--verify` stays read-only and works against a live
run.

The first placement was wrong in the same way the fingerprint guard was once
wrong: after the no-jobs early return, so a complete grid skipped the check. The
retest caught it because it was run against a complete grid.


## 2026-09-09 — the parameter probe was underpowered, and it changed the design

Rebuilt the honoured/ignored probe as a real two-sample test and it overturned my
own earlier result.

**The old probe.** Set a parameter to an extreme value, draw 8 completions, call
it ignored if 3+ are distinct. Arbitrary cutoff, no null, and no way to say "could
not tell" — which at n=8 is the honest answer most of the time.

**The new test.** Hold everything fixed, vary one parameter between two settings
far apart in its range, 40 completions per arm, and test distinguishability by
permutation. The null is exactly the failure mode: an ignored parameter means
both arms are one configuration, so the samples are exchangeable and the
permutation null is exact at any N. Primary statistic is the one-sided entropy
drop dH = H(open) - H(tight), matching the mechanism; TV reported alongside.
Calibrated before use — size 5.5% at nominal 5%, power >95% against a collapse.

**Result: the heuristic was failing to detect honoured parameters, not detecting
ignored ones.** min_p is distinguishable on 7 of 8 models, not 5 of 10. Every
cell it called IGNORED that could be retested came back distinguishable —
including muse-glimmer-30b's top_p at dH +3.68, p < 0.003, the result I used to
exclude that model from the pool entirely.

Two of this project's design decisions rested on those verdicts:

- **muse-glimmer-30b's exclusion is reversed.** It runs the full grid.
- **Dropping the `minp` cell** was made on the same bad evidence. Restoring it
  widens the grid 7 -> 8 samplers and adds roughly $2.30, so it is a spend and is
  left to the owner rather than changed unilaterally.

**Three states, not a boolean.** "Not distinguishable" is absence of evidence,
usually low output entropy on that model — nemotron-lightning's four dH values
are 0.81/0.10/0.54/0.22 against gpt-oss-120b's 4.5-5.3 on the same prompt.
Treating it as disqualifying would have silently dropped nemotron-lightning, a
frozen model level, over dH = +0.10 at p = 0.063. `supports_grid()` now excludes
only on evidence of breakage (rejected, or withdrawn); `unverified_params()`
surfaces the rest as a stated limitation.

**Prompt entropy is a power parameter and was chosen empirically.** The old
one-word-noun prompt gives support 3 of 20 on gpt-oss-120b — models converge on
"apple" — and a test cannot detect narrowing in an already-narrow distribution.
A one-sentence prompt gave support 21 and entropy 4.19 on the open arm. TV also
fails from the other side: with near-unique completions both arms are disjoint
and TV approaches 1 under the null too, which is why dH is primary.

**Two collection failures, both producing a confident-looking zero.**
`minimax-m2p7` is 404, the second model withdrawn mid-project. `qwen3p7-plus`
returns HTTP 200 with empty content when max_tokens truncates it before it stops
reasoning (739 reasoning tokens here), so at max_tokens=256 every call succeeded,
was billed, and returned nothing — and a collector that drops empty strings
reported `n=0, insufficient`. Empties are now counted and explained.

Cost: $0.60 for 40 tests over 475k output tokens.

## 2026-09-11 — positive control

A null from the two-sample test was uninterpretable on its own: "not
distinguishable" is produced identically by an ignored parameter and by a probe
with no power on that model. Added the control: on the same model and prompt,
temperature 0 vs 1.5 must remove most of the open-arm entropy, or every other
null on that model is "underpowered" rather than "no effect seen". The verdict
vocabulary is now three-way and `supports_grid()` disqualifies on "no_effect"
(the probe had power and saw nothing — evidence) but not on "unverified" (the
probe could not have seen anything — evidence of nothing).

**It overturned a recorded fact about a frozen model level.** nemotron-lightning
was recorded as deterministic at temperature 0, from 8 samples of a one-word
prompt. On a prompt with entropy it emits **29 of 40 distinct sentences at
temperature 0 — 4.47 of 5.29 bits remain**. It has the highest open-arm entropy
in the grid; the sampler just cannot remove it. My earlier explanation for its
small dH values ("low output entropy on that model") was wrong in the opposite
direction. Something other than the sampler generates most of its variation,
and its greedy cells in the sweep will carry within-cell variance the design
would otherwise attribute to sampling. Recorded as `entropy_at_t0_bits` per
model; `deterministic_at_t0` is now derived from this measurement.

With the gate applied, the grid contains exactly two cells that look like an
ignored parameter: `top_p` and `min_p` on qwen3p7-plus (control 59%, top_p
removed 6%). Every other null sits on a model whose control failed.

Determinism figures corrected: three of eight deterministic, two nearly, three
not (deepseek 12/40, kimi 13/34, nemotron-lightning 29/40). The earlier "five of
ten" disagreed on three models in both directions.

No new API calls — the control was already in the data as the temperature test.


## 2026-09-11 — negative control

Two arms at identical settings, collected sequentially like the real test, four
pairs per model. This calibrates the false-positive rate on real output, which
the simulated calibration cannot: iid categorical draws cannot show a provider
whose state drifts between arms.

**0 of 25 informative pairs rejected at 0.05; 1 of 25 at 0.10.** dH mean −0.08,
sd 0.29, p mean 0.60. Upper CI bound on the rate 13%: gross inflation excluded,
exactly-5% consistent but not pinned. Three nemotron-lightning pairs excluded as
degenerate — both arms all-unique, dH ≡ 0, p = 1 by construction — because a
pair that cannot reject says nothing about the rate, and the first summary had
counted them as "0/28", which flattered it.

**qwen3p7-plus is 404** — the third model withdrawn since Aug 27, two days after
a successful probe. It held the only two "no effect seen" cells in the grid.

The first probe run stored only summaries, not the completions, which made a
free split-half control impossible after the fact. Completions are retained now.

Cost $0.65 for 2,560 calls.


## 2026-09-20 — every response cached under a request hash

`samplerconfound/cache.py` + `provider.py`: one transport for the sweep, the
pilot, the grader-check generator and both live probes. A response is stored at
`cache/<hh>/<sha256>.json` under a hash of the canonical request body **plus a
replicate index**, written temp-then-rename with fsync. Failures are never
cached, so a 429 storm is retried next time rather than remembered.

**The replicate index in the key is the whole design.** The distinguishability
and determinism probes send the identical request N times on purpose, to sample
a distribution. A cache keyed on the request alone would answer all N from one
stored response and make every model look perfectly deterministic — it would
destroy the measurement while looking like an optimisation. The negative control
has the same shape one level up (two arms with identical bodies), so its arms
use disjoint replicate ranges.

`SAMPLERCONFOUND_OFFLINE=1` turns a miss into an error. Demonstrated rather than
asserted: the determinism probe on gpt-oss-120b ran online (150 misses, 150
stored, 0.4 min) and then offline (150 hits, 0 misses, 0.0 min) and produced a
byte-identical report. Re-analysis cannot generate.

A correction to something this file said on Aug 26: the sweep was never
"cached under a hash of the request". It was keyed by (model, sampler,
replicate, problem) in its own JSONL, which resumed but did not share, and the
probes had no cache at all — which is how the first multi-prompt grid lost three
hours of completed calls to an OOM kill. Now everything shares one store.

Also fixed in passing: a slice that removed the redundant per-script `load_key`
also removed `RunLock` from the sweep runner. Caught by the test suite before
it was committed.

## 2026-09-20 — one adapter per provider, one interface for the probes

`samplerconfound/adapters.py`: a class per provider (Fireworks, Groq, Cerebras,
Google, OpenRouter, NVIDIA, Mistral) behind one `Adapter` interface — qualify
the model, build the URL and headers, encode a canonical request to the wire,
decode the wire response to a `Completion`. Probe code builds the same request
dict it always built and reads `Completion.text / .reasoning / .finish_reason /
.completion_tokens`; `choices[0].message.content` no longer appears anywhere
outside the adapter. Both probes take `--provider`; the sweep uses the
`Design.provider` field it already had and was ignoring.

Three decisions worth recording:

*Encoding is permissive.* Whether Groq honours `top_k` is the measurement, so
the adapter passes it through and lets Groq's 400 be the finding. An adapter
only withholds a parameter when the wire schema cannot carry it (Mistral 422s
on unknown fields, and has no `reasoning_effort`), and then it says so in
`Completion.dropped`. The probe treats a dropped parameter *under test* as a
new status, `unsupported`, distinct from `rejected` (the provider refused it)
and `no effect seen` (the provider took it and nothing changed). Only the last
is about the sampler.

*Google speaks the native API, not its OpenAI shim.* The shim has no `top_k`;
`generateContent` has `topK`. A probe of whether top_k is honoured has to be
able to send it. This is the one adapter whose wire shape actually differs
(model in the URL, key in a header, `candidates[].content.parts`), and it is
why the interface is a class and not a rename table.

*The cache key is the wire body.* For Fireworks that is byte-identical to what
`complete()` hashed before adapters, so the stored responses survive — pinned
by a golden hash in `tests/test_adapters.py`, and demonstrated: the
determinism probe on gpt-oss-120b replayed offline through the new path at 150
hits, 0 misses, same match rates.

Found while doing this: `run_sweep.generate` and the grader-check sampler both
still read `d = r.json()` with no `r` in scope — a leftover from the cache
migration, a NameError on the first successful response. Nothing caught it
because every sweep test fakes above that line. The adapter rewrite replaced
both blocks, and there is now a test that drives `generate` with a fake
completion.

OpenRouter records which upstream served each call (`Completion.served_by`),
because a router that changes upstream between replicates of the identical
request is a confound for the determinism probe, and the analysis needs to be
able to see it.

## 2026-09-20 — the probe matrix over the paid tier

The seven probed models were the budget-band candidates, i.e. the cheap ones:
the same selection bias as a free tier, wearing the budget as an excuse. The
identical distinguishability and determinism probes ran on every other priced
chat model Fireworks serves — glm-5p3-flash, deepseek-v4p1-flash,
deepseek-v4-pro-0813, kimi-k2p7-code, glm-5p3, glm-5p2, qwen3p8-max, kimi-k3 —
$0.50 to $15.00 per million output. 11,120 calls, **$7.35** measured from the
cached usage blocks (`scripts/probe_spend.py`; cached prompt tokens charged at
the full input rate, so that is an upper bound). glm-5p2 was the expensive one
at 337 output tokens a call, not kimi-k3 at 95: the cost of a probe is set by
how often a model runs to the cap at temperature 1.5, not by its price tag.

Left out, with reasons: `qwen3p8-2p4t-a95b` and `inkling` serve but have no
published price, and an unpriced call cannot be budgeted;
`deepseek-v4-flash-vision-exp` is an experimental variant of a covered family.
`minimax-m2p7` and `qwen3p7-plus` reappeared in `/models` but still 404 at
inference; `deepseek-v4-pro` unversioned is now 404 too, replaced by `-0813`.
Prices re-pinned in `pricing.py` as a visible diff (PRICING_DATE 2026-09-20).

Result: every truncation parameter distinguishable on every paid model
wherever the probe had power; 0/8 deterministic at T=0; 0/8 honour seed. The
price axis separates nothing. Written into FINDINGS §1 and §2; the fifteen-row
coverage table is `scripts/probe_matrix.py` → `runs/matrix/matrix.json`.

Two things broke and were fixed on the way. The cache writer raced: the
determinism probe's T=0 condition and the distinguishability probe's
tight-temperature arm are byte-identical requests with overlapping replicate
indices — sharing them is the design — but two processes used the same
`.tmp` name and one rename lost. The writer now uses a per-writer temp file
and publishes with an exclusive link; when two writers collide the first to
land wins and the second *returns the stored response*, so a run's data is
always what a replay of it would produce. And the probe scripts had their
stdout block-buffered under `nohup`, which is why the checkpoint files, not
the logs, were the progress signal.

Still waiting on keys for the other six providers. The adapter layer means the
matrix extends there with `--provider`, and the matrix report already has the
column.

## 2026-09-20 — breadth first: the runner, and the last three models

Owner's priority for a short balance: breadth of models, then breadth of
providers, then N per cell. "A thin result across forty models beats a thick
one across eight." Encoded as `scripts/run_probe_matrix.py` rather than
remembered: it reads each keyed provider's live catalogue (a new
`Adapter.catalogue()`; the listing is what moves), drops non-chat models by
name whatever the listing claims (Fireworks flags its embedding and reranker
models `supports_chat: true`), liveness-checks each model with one uncached
one-token call (three listed models 404), and runs passes breadth-first —
determinism on everything, thin distinguishability on everything, the negative
control, then full N — admitting each job against spend measured from the
cache under `--budget-usd`. Unpriced models are bounded at the provider's top
listed price. Estimates are recomputed per pass from the model's own measured
output length, so the full pass knows what the thin pass learned.

Applied to Fireworks: the three models I had excluded as unpriced or
experimental ran thin (n=10). All three honour `top_k`, none is deterministic,
none honours seed. Eighteen served chat models, all probed. Then the negative
control at n=40 on every model with a usable pair: 12 informative, 0/12 dH
false positives, pooled 0/37 with the original run. Priced spend today $8.15
measured; the unpriced three used 442k tokens, at most $5.93 at the bound and
about $0.48 if priced like their siblings.

Three things learned about running it. A liveness check must ask once — the
first launch sat 35 minutes in the transport's retry ladder on rate-limited
preview models. The negative control cannot be thinned: at temperature 1.0 ten
samples are almost always all-unique, the pair is degenerate, and 15 of 18
came back uninformative at n=10; at n=40, 12 of 18 are usable. And stdout
under nohup is block-buffered, so the probes and the runner now flush — the
checkpoint files were the only progress signal before.

Still one provider. The runner skips a provider with no key and says where to
get one.

## 2026-09-22 — every parameter the API accepts, per (provider, model), both controls

Fireworks documents nine sampling parameters; the probe tested four. All nine
now run per model. The three penalties needed two design changes: a two-sided
primary statistic (a penalty has no entropy direction — kimi-k2p6's
frequency_penalty cell emptied the open arm, dH = −3.3, one-sided p = 1.0, TV
p = 0.0002), and a forced-repetition prompt as their own positive control,
because a null on a one-sentence reply means the penalty had nothing to act
on. "Applied" (forced prompt) and "matters on free text" are reported
separately; frequency_penalty is applied on 18/18 and matters on 5.

Findings: mirostat is accepted everywhere and inert on six models — the first
parameter on this provider whose honouring differs between models behind one
stack, which retracts the "uniform on a single stack" claim of 09-20 for that
parameter. typical_p is ignored on muse-glimmer-30b, which also ignores
mirostat and repetition_penalty. presence_penalty is undetermined: bounded at
2 logits, it cannot overturn a forced token, so the forced prompt does not
decide it. repetition_penalty=2.0, the documented maximum, makes Fireworks
hang mid-generation (streamed 300 chunks in 7.6s then nothing until the
connection dropped at 742s; a non-streaming call sat 55 minutes).

Test rules added: both arms all-unique is insufficient, not "no effect" (the
negative control already excluded such pairs); a request the provider does
not finish is a recorded status, not a retry loop; --reassess re-derives
every cell on disk under the current test with no API call, and was run on
all 32 report files.

**Budget: overspent.** Measured priced spend since 09-21 is $20.17; all-time
$28.32 plus roughly $1 of unpriced usage, against the ~$25 the owner named.
The cause: the runner's cap was measured from its own start, and three
relaunches (429 policy, hang fix, concurrency) each reset the meter, so the
expensive models were admitted at full N on the second launch as "$0.01
spent". The budget window now persists in runs/matrix/.budget.json across
invocations. This should have been caught before the second relaunch.

Also fixed on the way: 429 backoff was exponential to 64s, which put every
worker to sleep through the per-minute refill and burst again (a full token
bucket and zero throughput); it is now short and honours Retry-After. The
account limit is 72k generated tokens a minute, which caps any probe at about
70 capped-length calls a minute regardless of workers.

## 2026-09-22 — documented versus measured, kept apart

`samplerconfound/documented.py`: a transcription of each of the seven
providers' API references — a quote per sampling parameter, the URL, the date
read, and an explicit `absent` where the page does not mention it. No
measurement in that file. `scripts/gap.py` joins it to the probe outputs and
labels every (provider, model, parameter) by the gap between documented,
accepted (HTTP status) and honoured (distribution).

Fireworks: 182 cells. 88 as documented. 27 documented-accepted-ignored, led
by `seed` on 17 of 18 models against a reference that says "Random seed for
deterministic sampling." — the largest documented gap on the provider.

The worst case, by name. Fireworks rejects unknown fields (fifteen sampler
names from other stacks: `400 Extra inputs are not permitted`) but accepts
four vLLM SamplingParams names it does not document: `best_of`,
`use_beam_search`, `ignore_eos`, `skip_special_tokens`. Tested with a decisive
design each on five models (`scripts/probe_undocumented.py`):
`use_beam_search` and `skip_special_tokens` are accepted and ignored (9 cells
— undocumented, accepted, ignored); `ignore_eos` is accepted and HONOURED on 3
of 5, pushing the model past its end-of-turn token with the raw control token
in the returned text, and returns HTTP 500 every time on kimi-k3; `best_of`
has no signature observable from outside.

Two corrections the transcription forced on the code: Mistral documents
`reasoning_effort` (the adapter had withheld it as undocumented — wrong), and
Groq documents `frequency_penalty`/`presence_penalty` as "not yet supported by
any of our models", which is its own label ("documented as unsupported, and
is") because it is the honest form of the mirostat row.

Transport: 5xx retries capped at four with a 20s ceiling — ten exponential
attempts on a recurring 500 was seventeen minutes a call.

## 2026-09-22 — every probe is dated by its calls

A dated audit is a valid audit. The date of a cell is when the provider
answered its calls, which the cache already holds per call (`stored_at`); it
is not when a report was written, because `--reassess` rewrites reports from
old data. So: `Completion.collected_at` from the cache entry; every
distinguishability cell carries `collected_from`/`collected_to`; every
report carries `collected` (window over its cells), `written`, and for
reassessed files `reassessed_at`; the sweep and grader-check records carry
`collected_at`. The coverage table has a `collected` column; gap.json cells
carry it.

`scripts/date_probes.py` backfilled every existing report from the cache by
reconstructing each cell's requests. Two traps it had to avoid. The same
request re-collected later has a cache entry with a later timestamp, so a
cell is dated from the cache only if the cached texts equal its retained
completions as a multiset. And that check cannot distinguish a deterministic
model's identical answers on 09-11 and 09-20, so the four runs that predate
the cache (2026-09-09 to 09-17) are dated by the commit that added them —
an upper bound — and labelled as such. `--check` reports 0 undated.

Documentation read 2026-09-22; prices read 2026-09-20; both already carried
their dates. FINDINGS gains a "When" table under Provenance.

## 2026-09-22 — backoff and resumability, built in rather than rediscovered

Every retry rule in the transport had been added after being bitten: the 429
storm (09-21), the hung repetition_penalty requests (09-21), the seventeen-
minute 5xx ladder (09-22). What was missing was prevention: the probe never
read the rate-limit headers, so it learned the limit by hitting it.

`samplerconfound/ratelimit.py`: a per-provider, thread-safe pacer fed by the
adapter's normalised headers (x-ratelimit-limit-*/remaining-*/reset-*, which
Fireworks, Groq and Cerebras all speak; Google sends none). Callers wait
toward the reset when headroom is under 10%; three 429s in a row open a
breaker that pauses the process once; Retry-After is honoured exactly. Live:
five calls report tokens-generated 71999/72000 and zero waits, i.e. the pacer
sees the bucket and stays out of the way until it matters.

Resumability audit: cache (call level), cell checkpoints with a recorded
transport status (probe level), fsync'd records (sweep), covered-cell
skipping and a persistent budget window (runner). Added: the runner now
kills its child probes on SIGINT/SIGTERM — a killed runner had left every
probe running twice, to be found and killed by hand — and the probes print
the pacer's state beside the cache stats so hour-six diagnosis starts with a
number. Twelve tests drive the real transport against a fake throttled
provider, one per failure mode that was met first in production.

## 2026-09-22 — the ignored-parameter mechanism, on real generations

`scripts/demo_minp_confound.py`: the smoke corpus never had a minp cell (it
was dropped before the smoke run on the heuristic later overturned), so the
cell was collected now — 300 generations through the sweep's own generate(),
same prompt and fixed settings — as a real minp cell plus five more hightemp
replicates. The second is not a simulation of "ignored": an ignoring backend
answers the minp request with a hightemp draw, so fresh hightemp replicates
ARE that answer. Every combination of which backend served which model was
then put through decompose_accuracy and inversion_rate_paired.

Honest grid: model x sampler 7.9%, inversion rate 31.1%. One silent backend:
3.3–5.6% and 20–31%, depending on which model it serves. Every backend
ignoring: 1.0%. One honouring backend among ignoring ones: 1.7–3.4%
manufactured from 1.0%. Every row is a legitimate analysis of a legitimately
collected table; only the §1 probe says which row you are in. Smoke scale —
the mechanism and the arithmetic, not an estimate.

## 2026-09-22 — unparseable is not uniform, and it rises with temperature

`scripts/unparseable_report.py` on the smoke corpus. minimax-m3 produces
unparseable responses at 10/12/14/16/18% across greedy → temperature 1.0 on
MATH-500 and 27–33% on AIME; the other three models at 0%. All but three of
the 60 unparseable records across 1,300 have finish_reason length: the model
reasoned past the 8,192-token budget without an answer line (bimodal output
length, ~450 tokens or the cap). Scoring unparseable as incorrect gives
minimax alone a +0.06 temperature effect that vanishes among parseable
responses (0.98–1.00, the best model of the four), and inverts 12 of 30
pairwise model comparisons; the decomposition's model x sampler share reads
20.4% under that rule and 16.8% under parseable-only. Written into §4; the
checklist item now says why.

## 2026-09-22 — framing: illustration, not headline; the study is future work

FINDINGS and README now say at the top what this repository is and is not.
The variance study — the decomposition and the inversion rate over a full
grid — has not run and is future work. The reason is level uncertainty, not
compute: a ratio from k model levels scatters as sqrt(2/(k−1)), 100% at
three, and a three-model grid can measure the ratio but cannot test it
against the paper's threshold (interval clears 0.1 only 57% of the time
with sampler and model variance truly equal). The frozen sweep cost about
$16 and was affordable; it was not run because its headline would not have
been testable. More model levels are the only remedy, and one provider's
near-peer band does not have them — which is what the cross-provider
adapters and the pending keys are for.

Everything else is one of two things, each section labelled: the audit of
the infrastructure (parameters accepted / documented / honoured,
determinism, grader, dated), which stands at full scale on one provider; and
the smoke-corpus illustrations (ignored min_p, unparseable scoring), which
run the study's own code on real generations at ten problems and show the
arithmetic, not the magnitude.

## 2026-09-23 — readiness review acted on: manuscript, and the 'powered' defect

An external readiness review of a4530eb. Every checkable claim in it was
checked and every one held, so it was acted on rather than argued with.

The substantive defect it found: "powered" meant two things. `aggregate()`
counted a prompt as powered when it produced a verdict — which a detected
effect does regardless of the positive control — while the coverage table's
column of the same name meant "the control passed". minimax-m3 read 4/4 in
one table and 1/4 in the other, both correct under their own definition and
neither labelled. Split into `n_control_passed` and `n_verdict`, reported as
two columns, old name kept as a parsing alias, every report reassessed
offline to carry both.

Manuscript written: `paper/main.tex` against the real TMLR style file, 7
pages, builds clean. Retitled to what the evidence supports — the audit, not
the sweep — with the variance study as an explicit future-work section giving
the level-uncertainty reason. The nine prior works the review listed were
verified on arXiv by id before being cited (all seven with ids exist, titles
and first authors as given); two of them, Hochlehnert 2025 and Pape 2026,
pre-empt the original headline in spirit, which is the second reason the
retitle is right rather than merely convenient.

`scripts/paper_numbers.py` recomputes every number in the paper from
committed records; `make numbers` writes paper/NUMBERS.md and CI runs it. It
immediately earned its keep: the negative-control denominator in the paper
was 0/37 and the script said 0/40, because `runs/negative_control.json`
predates the all-unique degeneracy rule and still stores three such pairs as
"ok". 37 is right; the script now applies the current rule rather than the
stored status.

Also: the 3.12-only f-string that broke three test modules on 3.11, CI across
3.11/3.12/3.13 that regenerates every report offline, MIT LICENSE,
CITATION.cff, `scripts/anonymize.py` for the double-blind copy, superseded
artifacts quarantined, the retracted heuristic demoted out of `make probe`,
and the .gitignore comment that called the cache regenerable corrected —
this repo's own findings say it is not.

Not done, and left to the owner because they cost money or need keys: the
multi-provider extension, the llama-server ground-truth control, the frozen
sweep as fixed effects, effective-k estimation, the sequential determinism
arm, and the positive-control temperature fix.

## 2026-09-23 — the positive control and the aggregate, corrected; concurrency measured

Two Limitations items from the review turned into fixes, applied to every
cell on disk offline. The positive control now contrasts T=0 with
unrestricted T=1.0 (the range the parameter arms span; both arms already
collected) and is a bootstrap power analysis at the Holm-corrected level:
powered = power >= 0.8 to see a full-strength effect. The aggregate is a
stratified permutation test over prompts with Holm across the family, and a
parameter shown on any single prompt is "mixed", never inert.

Three intermediate versions were wrong and were caught before commit, each by
looking at the verdicts it produced rather than the tests it passed:
(1) control = mere detectability at p < 0.05 — turned nemotron-lightning's
truncation cells "inert" with roughly even power; (2) pooled power computed
over every prompt with a control while the parameter's test pooled only the
usable ones (one of four on thin runs) — credited power the test did not have;
(3) no rule for an effect confined to one prompt — the sum statistic washed it
out and called it inert. All three are now tests.

Headline counts held (no truncation parameter inert; mirostat inert on six,
membership revised; seed on 17/18). As documented 88 -> 98. Stratified vs
majority: 111/187 agree; every one of the 6 definite reversals goes from the
vote's "no effect" to an effect.

Sequential determinism arm, same day as a fresh concurrent arm, $0.75: 2/18
models fully reproducible sequential vs 1/18 concurrent; agreement higher
sequentially on 48 of 90 pairs, lower on 25; nemotron-3-ultra 56% -> 100%.
Paper, FINDINGS and NUMBERS.md updated; the paper is 8 pages.

## 2026-11-11: a standalone project

This will not be submitted to TMLR or anywhere else. It stands on its own as a
repository and a technical report, so the work that only served a submission
is gone or changed. `scripts/anonymize.py` is deleted. The report uses the
TMLR style in its `preprint` form, names the author, and points at this
repository where it used to point at supplementary material. paper/README.md
drops its before-submitting checklist. CITATION.cff and LICENSE name the
author.

The `tmlr-submission` branch (2026-09-30) held the latest analysis and had
never been merged, and CI failed on both of its commits. `paper_assets.py`
imports scipy, requirements.txt did not list it, and `paper_numbers.py` died
on import. Locally it never showed, because system Python has scipy and the
project venv was not the one running the scripts. scipy and matplotlib are now
in requirements.txt. In a clean venv built from requirements.txt alone, 361
tests pass and every CI report step exits 0.

README and FINDINGS still carried the counts from before 2026-09-30: mirostat
inert on six, the TV negative control at 1/37, and an ignored row of 27 cells
with `seed` in it. README now leads with the audit and the current counts,
with the variance study as a labelled future-work section. FINDINGS keeps its
dated sections, revises present-tense claims in place with dated notes, gains
a 2026-09-30 re-analysis section, and has its per-model table regenerated from
paper/generated/cells.csv.

Open, and optional now that nothing is due: a second provider (six adapters
written, no keys), the variance study (needs more model levels than one
provider has), and a dated re-run of the probe matrix.

## 2026-11-12: closed

The last check was a fresh clone of the public repository, with a virtual
environment built from requirements.txt alone. 361 tests passed and every
report step exited 0. Regenerating the tables and figures there found three
things a checkout that wrote the files could not show.

Row order depended on the filesystem. Three models have no listed price and
tie in the sort, and `collect()` kept them in the order their files were
listed. The clone printed inkling above qwen3p8-2p4t-a95b where the checkout
printed the reverse, in cells.csv and in both generated tables. The numbers
were the same. The model name now breaks price ties and the file listing is
sorted, with a test that reverses the listing. Two pairs of priced models with
equal prices swapped places as well.

`unparseable_report.py` stamped the current time into runs/smoke/unparseable.json
on every run, so CI and `make` left the tree modified. It now keeps the old
stamp when the content has not changed.

The figure PDFs carried a creation time, so they changed on every
regeneration. They are now written without one. Two runs in a row on one
machine give the same bytes for every file under paper/figures and
paper/generated. Across matplotlib versions the figure files still differ in
bytes, and the tables do not.

With those fixed, the tables, cells.csv and NUMBERS.md from the clone match
the committed ones, and the report was rebuilt with the new row order.

Left out, and staying out unless someone picks the project up again:

- A second provider. The six other adapters are written and unit-tested and
  have never been run against a live API. Running them needs accounts and keys.
- The seed above temperature 0, which the report lists as untested. It would
  cost Fireworks credit and would be a November observation set beside
  September ones.
- A dated re-run of the probe matrix, for the same reason.
- The variance study. It needs more model levels than one provider's band of
  similar models has (2026-09-22).

## 2026-12-07: checked again

The closing check was repeated on a fresh clone of the public repository, with
a virtual environment built from requirements.txt alone. This time it ran on
Python 3.14 with numpy 2.5.5, scipy 1.18.1 and matplotlib 3.11.2, all newer
than anything CI had run. 362 tests passed and every CI report step exited 0.
NUMBERS.md, cells.csv and the six generated tables came out byte-identical to
the committed ones. The two figure PDFs differ in bytes, as the closing entry
expected across matplotlib versions, and rendered side by side they show the
same data, labels and layout.

The bibliography was checked against arXiv. All seven arXiv ids resolve, and
the titles and full author lists match refs.bib. The numbers the report quotes
from cited work were checked in the full texts: 31 endpoints at nine providers
(Gao et al.), up to 16.6 points on GSM8K and Ollama's default repetition
penalty of 1.1 (Pape et al.), 5 to 15 points across seeds (Hochlehnert et al.),
and the quantization audits of named providers (Karvonen et al.).

Three related-work sentences were wrong or loose, and are rewritten:

- Li et al. were said to recommend decoding-compliance checks of the kind this
  audit runs. None of the three arXiv versions of their paper does. Appendix C
  of v2 and v3 recommends a two-sample identity test that holds the decoding
  parameters fixed, and the paper lists a changed decoding default among the
  ways an endpoint can differ from its checkpoint.
- Ippolito et al. were said to use prompts with small support. Their prompts
  induce a known, close-to-uniform distribution over a set of words, and
  estimating k needs that set to be larger than k.
- The 0% to 86% agreement range from Atil et al. comes from their few-shot
  table. Their zero-shot table reaches about 97%. The sentence now says
  few-shot.

main.pdf is rebuilt. No number in the report changed.

LICENSE carried a note about the data after the MIT text, so GitHub's licence
detection reported "Other" while CITATION.cff said MIT. The note moved to a
License section at the end of README, and LICENSE is the standard MIT text.
