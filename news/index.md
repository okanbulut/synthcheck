# Changelog

## synthcheck (development version)

- synthcheck is on CRAN: `install.packages("synthcheck")`. The README
  has a CRAN badge and both install lines, and the app’s About tab gives
  the CRAN line.

- [`sc_model()`](https://www.okanbulut.com/synthcheck/reference/sc_model.md)
  can call Google Gemini models through ellmer (`provider = "google"`,
  key in `GOOGLE_API_KEY` or `GEMINI_API_KEY`). The default is
  `gemini-4-hydrogen`, and `sc_prices` has its price and that of
  `gemini-3.5-flash-lite`. Gemini 3 and later models ignore the
  temperature, so none is sent. The app does not offer Gemini yet.

- New item-revision loop:
  [`revision_loop()`](https://www.okanbulut.com/synthcheck/reference/revision_loop.md)
  runs the cycle *write, answer, check, revise* until a stopping rule
  passes or a round cap is reached. In each round, synthetic respondents
  answer the items,
  [`loop_irt()`](https://www.okanbulut.com/synthcheck/reference/loop_irt.md)
  fits the partial credit model with mirt (infit and outfit, S-X2 item
  fit, threshold order, Q3 local dependence, information; `"gpcm"` and
  `"graded"` add slope checks),
  [`loop_checker()`](https://www.okanbulut.com/synthcheck/reference/loop_checker.md)
  runs the pretest item analysis and screens the respondents,
  [`loop_criterion()`](https://www.okanbulut.com/synthcheck/reference/loop_criterion.md)
  decides whether the items are polished, and a reviser proposes edits.
  [`loop_writer_llm()`](https://www.okanbulut.com/synthcheck/reference/loop_writer_llm.md)
  and
  [`loop_reviser_llm()`](https://www.okanbulut.com/synthcheck/reference/loop_reviser_llm.md)
  write and revise items with a language model;
  [`loop_reviser_drop()`](https://www.okanbulut.com/synthcheck/reference/loop_reviser_drop.md)
  only drops failing items, as a baseline. Every step is logged in seven
  tables
  ([`loop_log_schema()`](https://www.okanbulut.com/synthcheck/reference/loop_log_schema.md))
  that link each edit to the checks it cites and to whether they were
  resolved.
  [`read_loop()`](https://www.okanbulut.com/synthcheck/reference/read_loop.md)
  stacks the logs of many runs,
  [`loop_outcomes()`](https://www.okanbulut.com/synthcheck/reference/loop_outcomes.md)
  gives one row of outcomes per run, and
  [`gg_loop()`](https://www.okanbulut.com/synthcheck/reference/gg_loop.md)
  draws a run. The steps are plain functions, so you can swap in your
  own. `loop_builtin_construct("financial_wellbeing")` is a ready
  target: Financial well-being as defined by the Consumer Financial
  Protection Bureau (2015), with control, cushion, goals and freedom as
  its four scales.

- `revision_loop(max_failed = 0.5)` stops the run with status `"error"`
  when more than half of the respondents in a round give no answers, for
  example because the provider’s credits ran out. Before, the loop kept
  revising items on empty answers until the round cap.

- `loop_construct(single_scale = TRUE)` treats the scales as content
  domains of one scale: Items are still written and revised domain by
  domain, but the checks pool all items (one IRT model, one alpha, one
  dimension).
  `loop_builtin_construct("financial_wellbeing", single_scale = TRUE)`
  uses a stopping rule with one dimension, at least 10 items and every
  domain kept.
  [`loop_criterion()`](https://www.okanbulut.com/synthcheck/reference/loop_criterion.md)
  gains `min_total`, and its `min_items` counts a domain that lost all
  its items as 0.
  [`loop_reviser_llm()`](https://www.okanbulut.com/synthcheck/reference/loop_reviser_llm.md)
  gains `min_total`, and no longer applies drops that would go below
  `min_items` or `min_total`.

- [`loop_irt()`](https://www.okanbulut.com/synthcheck/reference/loop_irt.md)
  now takes `marginal_rxx` and `info_mean` over the estimated latent
  distribution. Before, they assumed a latent variance of 1, so with the
  partial credit model (which estimates the variance) the marginal
  reliability was far too low: .17 instead of about .95 for
  near-deterministic synthetic answers.

- [`loop_irt()`](https://www.okanbulut.com/synthcheck/reference/loop_irt.md)
  gains `overfit`: With `"warn"`, an item whose infit or outfit is only
  below the range (answers more predictable than the model expects,
  which language models produce for a given persona) is a warning
  instead of a failure. Noisy items still fail.

- The item-revision loop can replace items: The new `"replace"` action
  of
  [`loop_reviser_llm()`](https://www.okanbulut.com/synthcheck/reference/loop_reviser_llm.md)
  drops an item and adds a new one for the same scale in one step (the
  edit’s `note` names the new item). When the minimum number of items
  refuses a drop, the reviser is asked for a replacement instead, so a
  run at its minimum keeps working instead of stalling. For redundant or
  locally dependent items, the reviser is told to replace one item of
  the pair with a new item that covers a different aspect of its scale.
  [`loop_outcomes()`](https://www.okanbulut.com/synthcheck/reference/loop_outcomes.md)
  counts `replaced` edits.

- [`loop_irt()`](https://www.okanbulut.com/synthcheck/reference/loop_irt.md)
  gains `underfit`: With `overfit = "warn"` and `underfit = "warn"`,
  infit and outfit only warn. `thresholds = list(misfit_p = 0)` turns
  the S-X2 flag off.

- [`loop_checker()`](https://www.okanbulut.com/synthcheck/reference/loop_checker.md)
  and
  [`loop_irt()`](https://www.okanbulut.com/synthcheck/reference/loop_irt.md)
  gain `severity`, a named list that changes the severity of any check,
  for example `loop_checker(severity = list(redundant = "fail"))`.

- New
  [`blend_data()`](https://www.okanbulut.com/synthcheck/reference/blend_data.md)
  gives the respondents behind the best blend of models: For each
  attempt, it draws each model’s share from the
  [`blend_llms()`](https://www.okanbulut.com/synthcheck/reference/blend_llms.md)
  recipe and stacks them, with a `model` column for the source model.
  `seed` makes the draw repeatable, and
  [`write_synthetic()`](https://www.okanbulut.com/synthcheck/reference/write_synthetic.md)
  saves it.

- The app’s Export tab has a **Blended data** download on the path with
  real data, when the synthetic data come from two or more models. It
  finds the blend that matches each item’s real answers and saves it in
  the same formats as the synthetic data.

## synthcheck 0.3.0

CRAN release: 2026-12-12

- New
  [`persona_fidelity()`](https://www.okanbulut.com/synthcheck/reference/persona_fidelity.md)
  and
  [`gg_persona_fidelity()`](https://www.okanbulut.com/synthcheck/reference/gg_persona_fidelity.md):
  A check of whether the personas given to a language model change its
  answers. For each model and scale it compares the variance between
  personas (eta squared) with shuffled persona labels, and when the
  persona table holds `target_<scale>` columns, it checks that each
  persona’s scale scores move in the intended direction. Scores can be
  standardized against real data.

- [`authenticity_benchmark()`](https://www.okanbulut.com/synthcheck/reference/authenticity_benchmark.md)
  now gives an interval for every anchored value and for the score
  (`*_lower`, `*_upper`; new arguments `conf` and `n_boot`). It is a
  bootstrap over the model’s attempts and over the floor and ceiling
  draws, so two models whose intervals overlap are not clearly apart.
  [`gg_benchmark()`](https://www.okanbulut.com/synthcheck/reference/gg_benchmark.md)
  prints the intervals under the values (`intervals = TRUE`),
  [`print()`](https://rdrr.io/r/base/print.html) adds the score
  interval, and
  [`summarise_benchmark()`](https://www.okanbulut.com/synthcheck/reference/summarise_benchmark.md)
  says when a model’s interval overlaps with the next one’s.

- The app’s Models tab has a new **Persona check** card that runs
  [`persona_fidelity()`](https://www.okanbulut.com/synthcheck/reference/persona_fidelity.md)
  after a run with two or more personas, and the Compare tab shows the
  intervals in the plot and the table.

- New
  [`synthcheck_app()`](https://www.okanbulut.com/synthcheck/reference/run_synthcheck_app.md)
  returns the app as an object for a server, and a `deploy/` folder in
  the repository (not in the package) publishes it on Posit Connect
  Cloud or shinyapps.io. On a server the app runs in hosted mode: Ollama
  is not offered, visitors paste their own API keys, which stay in their
  browser session’s memory, keys in the server’s environment are never
  used, and each session’s files are deleted when it ends. The About tab
  says so.
  [`run_synthcheck_app()`](https://www.okanbulut.com/synthcheck/reference/run_synthcheck_app.md)
  on your own computer is unchanged. A new article, “Hosting the app on
  Posit Connect Cloud”, walks through it.

- In the app’s Interviews tab, the default probes keep their default
  names (paraphrase, terms and so on) in the transcripts. Before, the
  second comprehension probe showed as “Comprehension_1”.

- The tutorial on generating synthetic respondents has a new section on
  the persona check, the benchmark article explains the intervals, and
  the tour of the app and the app demos show both, with new screenshots.

- Three short instruments with well-documented item problems, each with
  real responses from the Open-Source Psychometrics Project: The
  Rosenberg Self-Esteem Scale (`rses_items`, `rses_real`; a
  negative-wording method factor), the DASS-21 (`dass_items`,
  `dass_real`; a disputed three-factor structure) and the Mini-IPIP
  (`mini_ipip_items`, `mini_ipip_real`; poor fit and a weak
  Intellect/Imagination scale). The `issue` column of each item table
  says what has been reported about each item, with references in the
  help pages.

- New
  [`sc_builtin_instrument()`](https://www.okanbulut.com/synthcheck/reference/sc_builtin_instrument.md)
  returns any bundled instrument, with its response scale, category
  labels and instructions.

- The app’s Instrument tab offers all four built-in instruments, and the
  Compare tab’s built-in real data follow the instrument chosen there,
  with a country filter.

- New article: “Short instruments with known item problems”.

- The Designer card on the app’s About tab has the full contact details,
  links to the designer’s website, blog, ORCID and GitHub, and how to
  cite synthcheck with its Zenodo DOI. It no longer ends in a large
  blank space.

- New response cache:
  [`generate_synthetic()`](https://www.okanbulut.com/synthcheck/reference/generate_synthetic.md)
  and
  [`cognitive_interview()`](https://www.okanbulut.com/synthcheck/reference/cognitive_interview.md)
  save every answer on disk
  ([`sc_cache()`](https://www.okanbulut.com/synthcheck/reference/sc_cache.md)),
  under a key made of the provider, model, temperature, prompts,
  respondent, attempt, retry and `seed`. The same run again reads the
  answers back: It is repeatable and costs nothing. More attempts or
  respondents call the models only for the new ones. `mode = "refresh"`
  asks again, `cache = FALSE` turns it off, and
  [`sc_cache_info()`](https://www.okanbulut.com/synthcheck/reference/sc_cache_info.md)
  and
  [`sc_cache_clear()`](https://www.okanbulut.com/synthcheck/reference/sc_cache_info.md)
  show and delete what is saved. Failed calls and mock answers are never
  saved.

- New
  [`estimate_cost()`](https://www.okanbulut.com/synthcheck/reference/estimate_cost.md)
  and
  [`estimate_interview_cost()`](https://www.okanbulut.com/synthcheck/reference/estimate_cost.md):
  What a run is likely to cost before it starts, from the number of
  calls, guessed tokens and a price table (`sc_prices`, with the date of
  each price). Ollama models and cached calls are free. You can pass
  your own prices.

- The app shows the estimated cost under the run plan of the Models and
  Interviews tabs and asks you to confirm before a run with paid models.
  A new setting chooses whether to reuse, refresh or skip saved answers,
  and a button clears the cache.

- With one respondent per call, a retry now asks only for the items
  still missing, in both the one-at-a-time and the parallel paths.

- New
  [`write_report()`](https://www.okanbulut.com/synthcheck/reference/write_report.md)
  writes the results as one report: A self-contained HTML file (the
  default) or a PDF, with the plots, tables, plain-language summaries
  and the settings needed to repeat the run. It covers the benchmark,
  the pretest and the cognitive interviews, and keeps the caveat that
  the benchmark does not show that synthetic data can replace a field
  test. The PDF uses the PDF device that comes with R, so it needs no
  LaTeX or pandoc.

- The app’s Export tab has a new **Results report** card that downloads
  the report for the path you chose, in HTML or PDF.

- New article: “Getting an API key for OpenAI or Claude”. It walks
  through signing up, adding credit, keeping the key private and setting
  a spending limit. The app’s Models tab links to it and to the
  providers’ sign-up pages next to the API key fields, and the website
  links to it from the app menu, Get started and the README.

- The guided tour in the app now shows the API keys, the estimated cost
  and the response cache. The About tab lists the cost estimate and the
  cache.

- The tour of the app, the app demos, Get started and the tutorial on
  generating respondents cover the built-in short instruments, the cost
  estimate, the response cache and the results report, with new
  screenshots.

## synthcheck 0.2.0

Adds a path for scales without real data (a synthetic pretest and
cognitive interviews with language models), a redesigned app and updated
documentation.

- New
  [`synthetic_pretest()`](https://www.okanbulut.com/synthcheck/reference/synthetic_pretest.md)
  for scales without real data: Pilot screening of the items on
  synthetic respondents alone (item-rest correlations, alpha if an item
  is dropped, items that barely vary or duplicate another item, reverse
  keys, GRM slopes with mirt, alpha and parallel analysis per scale). It
  checks whether the flags hold across models, temperatures, prompt
  wordings or persona sets (`by`), in every attempt, and whether the
  designed structure (the `scale` and `reverse` columns) comes back.
  [`gg_pretest()`](https://www.okanbulut.com/synthcheck/reference/gg_pretest.md)
  draws the flagged items and the scales, and
  [`summarise_pretest()`](https://www.okanbulut.com/synthcheck/reference/summarise_pretest.md)
  describes the result in plain language. It is screening, not
  validation.

- The app now asks first whether you have real data. With real data, the
  fourth tab is Compare (the benchmark); without it, the fourth tab is
  the new Pretest tab. The Models tab can add one model at several
  temperatures for the stability check, and Export saves the pretest and
  its R script.

- New article: “Pretesting a scale without real data”.

- New cognitive interviews for items without real data:
  [`cognitive_interview()`](https://www.okanbulut.com/synthcheck/reference/cognitive_interview.md)
  has language models play each persona, think aloud while answering an
  item and answer scripted verbal probes
  ([`sc_probes()`](https://www.okanbulut.com/synthcheck/reference/sc_probes.md),
  after Willis, 2005), then a separate call codes each transcript for
  comprehension, retrieval, judgement, response-mapping and sensitivity
  problems. A synthetic pretest result can choose the items and adds a
  probe aimed at each flag.
  [`summarise_interviews()`](https://www.okanbulut.com/synthcheck/reference/summarise_interviews.md)
  rolls the codes up per item, flags items by fixed rules and says how
  they agree with the pretest, and
  [`gg_interview()`](https://www.okanbulut.com/synthcheck/reference/gg_interview.md)
  draws one heatmap.
  [`sc_interview_prompts()`](https://www.okanbulut.com/synthcheck/reference/sc_interview_prompts.md)
  shows what is sent. The new article “Cognitive interviews with
  language models” walks through it. It is a screening aid, not a
  substitute for cognitive interviews with real people.

- The app has a new Interviews tab (5) on the path without real data, so
  Export is tab 6 there and tab 5 with real data. It runs
  [`cognitive_interview()`](https://www.okanbulut.com/synthcheck/reference/cognitive_interview.md)
  with the personas and models of tabs 2 and 3, on the items the pretest
  flagged or on items you choose (the pretest is optional), with
  editable probes, a choice of coder, a progress bar and a Stop button.
  It shows the summary, the heatmap and the transcripts, and Export
  saves the interviews, the transcripts and the plot.

- The app’s guided tour follows the path chosen in the first step and
  now covers every tab on both paths, including the designed structure
  on the Pretest tab and the interview settings and transcripts. The
  tour of the app, the app demos (with a new demo of the path without
  real data), Get started, the README and the help page of
  [`run_synthcheck_app()`](https://www.okanbulut.com/synthcheck/reference/run_synthcheck_app.md)
  describe the final design.

- The app has a new look in the logo colours, with the logo in the
  navbar and a coverage strip under it. A new About tab opens the app:
  It explains the purpose, lists what the app can do and produce, shows
  an animated picture of a language model answering survey items, gives
  the designer’s contact details and starts a guided tour of the five
  tabs (with the cicerone package, in Suggests).

- The website matches the app: A navy navbar with the coverage strip
  under it, navy headings and framed screenshots. The app articles
  describe the About tab and the guided tour.

- The README, `citation("synthcheck")` and `CITATION.cff` give the
  Zenodo DOI that covers all versions (10.5281/zenodo.24173113).

- Figure captions on the website are italic and muted, so they read
  apart from the text.

- synthcheck is no longer labelled experimental in the README, the help
  pages, the articles, the printed results or the app. The caveat stays:
  The benchmark compares models and supports decisions about them, and
  it does not show that synthetic data can replace a field test.

## synthcheck 0.1.0

First release, archived on Zenodo. The benchmark compares models and
supports decisions about them. It does not show that synthetic
respondents can replace a field test.

### The synthetic authenticity benchmark

- [`authenticity_benchmark()`](https://www.okanbulut.com/synthcheck/reference/authenticity_benchmark.md)
  builds the synthetic authenticity benchmark: Overlap, Structure and
  Behaviour for every model, each anchored between shuffled real
  columns (0) and a second sample of real people (100), with the weakest
  column as the default score.
  [`gg_benchmark()`](https://www.okanbulut.com/synthcheck/reference/gg_benchmark.md)
  draws it on a scale from red (-100 or less) through pale (0) to blue
  (100), so values below the shuffled baseline stay readable.
- [`summarise_benchmark()`](https://www.okanbulut.com/synthcheck/reference/summarise_benchmark.md)
  describes each model’s benchmark result in a few plain sentences.
- [`flag_careless()`](https://www.okanbulut.com/synthcheck/reference/flag_careless.md)
  flags careless real respondents, and `clean_real = TRUE` compares
  against the remaining ones.

### Overlap, Structure and Behaviour

- [`synthetic_coverage()`](https://www.okanbulut.com/synthcheck/reference/synthetic_coverage.md),
  [`blend_llms()`](https://www.okanbulut.com/synthcheck/reference/blend_llms.md)
  and
  [`gg_coverage()`](https://www.okanbulut.com/synthcheck/reference/gg_coverage.md)
  give Overlap, Structure and the best blend of models, drawn as a
  coverage strip, with
  [`theme_synthcheck()`](https://www.okanbulut.com/synthcheck/reference/theme_synthcheck.md).
  They are ported from mirtverse.
- [`behaviour_features()`](https://www.okanbulut.com/synthcheck/reference/behaviour_features.md)
  gives eight behaviour features per respondent (variability, extreme
  and midpoint answers, acquiescence, key inconsistency, even-odd
  consistency, Mahalanobis distance and person fit lz),
  [`synthetic_behaviour()`](https://www.okanbulut.com/synthcheck/reference/synthetic_behaviour.md)
  turns them into the Behaviour index, and
  [`gg_behaviour()`](https://www.okanbulut.com/synthcheck/reference/gg_behaviour.md)
  draws the behaviour strip.

### Diagnostics beside the benchmark

These do not change the benchmark score.

- [`synthetic_construct()`](https://www.okanbulut.com/synthcheck/reference/synthetic_construct.md)
  and
  [`gg_construct()`](https://www.okanbulut.com/synthcheck/reference/gg_construct.md)
  check the construct structure of each model: The gap between the
  synthetic and the real correlations between scales, alpha per scale
  (above the real value means too coherent) and Tucker’s congruence of
  the loadings, read against a permutation null (after Lukauskas &
  Šarkauskaitė, 2026).
- [`respondent_coverage()`](https://www.okanbulut.com/synthcheck/reference/respondent_coverage.md)
  and
  [`gg_respondent_coverage()`](https://www.okanbulut.com/synthcheck/reference/gg_respondent_coverage.md)
  give the respondent coverage gap (RCG) and the off-support ratio (OSR)
  of Kumagae and Kaneko (2026): Whether every real person has a
  synthetic look-alike, and whether synthetic respondents sit outside
  the real data.
- [`synthetic_copula()`](https://www.okanbulut.com/synthcheck/reference/synthetic_copula.md)
  draws respondents from a Gaussian copula of the real data, and
  `authenticity_benchmark(copula = TRUE)` adds it as a reference row.

### Generating synthetic respondents

- [`run_synthcheck_app()`](https://www.okanbulut.com/synthcheck/reference/run_synthcheck_app.md)
  opens a Shiny app that generates synthetic respondents with several
  language models and benchmarks them in five tabs: Instrument,
  Personas, Models (API keys, temperature, attempts, a progress bar with
  the time left), Compare (the benchmark with a plain-language summary
  per model) and Export. API keys stay in memory for the session. The
  Instrument and Personas tabs offer CSV templates to fill in.
- [`sc_instrument()`](https://www.okanbulut.com/synthcheck/reference/sc_instrument.md),
  [`sc_personas()`](https://www.okanbulut.com/synthcheck/reference/sc_personas.md),
  [`sc_persona_grid()`](https://www.okanbulut.com/synthcheck/reference/sc_personas.md),
  [`sc_model()`](https://www.okanbulut.com/synthcheck/reference/sc_model.md)
  and
  [`sc_prompt()`](https://www.okanbulut.com/synthcheck/reference/sc_prompt.md)
  define what synthetic respondents take and who they are, and
  [`generate_synthetic()`](https://www.okanbulut.com/synthcheck/reference/generate_synthetic.md)
  asks Anthropic, OpenAI or local Ollama models (through ellmer) to
  answer, one respondent per call.
- [`write_synthetic()`](https://www.okanbulut.com/synthcheck/reference/write_synthetic.md)
  and
  [`read_synthetic()`](https://www.okanbulut.com/synthcheck/reference/write_synthetic.md)
  save and load generated data as CSV, JSON, RDS or Excel, and
  [`as_synthetic_list()`](https://www.okanbulut.com/synthcheck/reference/as_synthetic_list.md)
  turns a long table into the input of
  [`authenticity_benchmark()`](https://www.okanbulut.com/synthcheck/reference/authenticity_benchmark.md).

### Data

- `hexaco_real` holds 17,874 real respondents from Canada, Great Britain
  and the United States, and `hexaco_items` the 240 IPIP-HEXACO items
  (both from mirtverse).
- `hexaco_llm` holds 89,597 synthetic respondents from six language
  models, including Claude Haiku 5.5 and GPT-4.1 mini.

### Documentation

- The website has a Get started article, four tutorials (Overlap and
  Structure, Behaviour, the benchmark, generating synthetic respondents
  in R), an article on the diagnostics beside the benchmark, a tour of
  the app with screenshots of each tab, and three app demos (the
  built-in models, a practice run with the mock provider, and your own
  questionnaire).
- `citation("synthcheck")`, `CITATION.cff` and `.zenodo.json` give the
  citation and the Zenodo metadata.
