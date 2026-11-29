# Holdout set 2026-11h: the upgrade check on all 60 packages (DT-QA-29)

**Why:** every upgrade set so far (2026-11 to 2026-11g) was collected when DepTime covered 53 packages, so none of
their uses touches the seven added since: pillow, uvicorn, cryptography, oauthlib, gunicorn, python-dateutil and pypdf
(DT-DATA-86 to 91 and 95). Those were checked on small projects written from their release notes, never on real code
nobody shaped them on. And the comparison with models (DT-QA-18 to DT-QA-20) comes from 2026-11f, whose newest
releases are from before 2026-11-11. 2026-11g can't serve either: DepTime's fix command ran on its broken updates
(DT-QA-27), and fixes since may have been shaped by them.

So this set asks the same questions of fresh code across all 60 packages: first of DepTime, then of three models.

**This page was committed before any repository was searched**, with the two script changes it needs (below).
Everything it fixes, the set, DepTime's first run, the three model runs, their scoring and their splits, is reported
whichever way it comes out (`BACKLOG.md`, rule 1). Rule 2 allows a new holdout for the upgrade check only, so there
is no traceback set.

**What was seen first:** the index's release lists for the seven new packages (`deptime coverage` on the index built
2026-11-28: oauthlib and python-dateutil have 4 indexed releases each, gunicorn 21, pillow 18, uvicorn 59, cryptography
52, pypdf 117), and the counts of upgrades per package in 2026-11g. No search was run and no project read.

## The set

Collected under the rules in `../README.md`, as 2026-11g was, with these choices fixed now:

- **Search:** `find_pinned.py --per 10 --cutoff 2026-11-29` over all 60 packages in `coverage.toml`: for each, the
  first ten qualifying repositories in GitHub code search's order for `<package>==` in requirements files (first 100
  results, then up to 500). A repository qualifies as before: not a fork or the package itself, pinning a final
  release from the package's first indexed release up to but not including its newest release before 2026-11-29, and
  using the package at least three times at its default branch's head. `find_pinned.py`'s first indexed releases
  gain the seven new packages, from the same `deptime coverage` listing.
- **Excluded:** every repository 2026-11 to 2026-11g or DT-QA-22's pull requests (`../../upgrade-check/prs`) asked
  about.
- **Moves:** only the upgrade from the pin to the newest release before the cutoff (`up`). The same code on a release
  a year older, which `find_pinned.py` also lists, is dropped before the probe, as in 2026-11g: a dependency update
  moves forward, and that is what the comparison is about. So a comparison with 2026-11f reads its `up` split.
- **Uses:** as before, at most 40 per upgrade, picked by hash. No exercise stratum.

**Labels** come from the probe (`../README.md`, `.github/workflows/holdout.yml` run from the `spike/holdout` branch),
with no change to `probe.py` or `labels.py`. Each break found by binding a call is checked by hand against the
library's source at `to`, read from the released wheel or sdist; a use the source shows still works is excluded in
`label-overrides.json`, and the ones checked and kept are listed there. The set (`upgrades.jsonl`, `envs.json`,
`labels.jsonl`, `probe-envs.json`, `label-overrides.json`, `selection.json` and a section on this page saying what
was collected) is committed before DepTime runs on any of it. A label found wrong after the first run is reported
beside it as a correction, never changed in place.

## DepTime's first run

- **What runs:** DepTime's code at the commit that commits the set, on the index `deptime index pull --verify`
  installs that day, in a home of its own (`DEPTIME_HOME=~/.cache/deptime-qa29`, then `DEPTIME_OFFLINE=1`). The
  results record when that index was built, and the same index file serves the tools in the Qwen run below.
- **How it is asked and scored:** `../score.py`, unchanged in its questions and marks (`../README.md`, "Scoring"):
  `check_symbols` at `to` and `diff_versions` between the two releases, with precision, recall and false-positive
  rate, each with a 95% Wilson interval, overall and by change type, tier, kind of use and package, and the share of
  clean upgrades with any false alarm. Two readings are added to its output, for this set and any rerun: abstentions
  counted as not flagged (how a check on a pull request behaves, and how the model comparisons read), and the table
  by coverage group, the seven new packages against the 53.
- **Bars** (the ones DT-QA-21 to DT-QA-23 set for a check on pull requests), on `check_symbols`, abstentions apart as
  every holdout reads them: **breaks found at least 90% and working uses flagged at most 1%**, on all 60 packages.
  The same two numbers are read on the seven new packages pooled, against the same bars, where they have enough
  uses (below).
- **What follows:** with the bars met, the README's upgrade rows may move to this set, with the maintainer's OK.
  Either way each miss is classified by the rule in `../README.md` (a pattern is worked on next, a one-off held), and
  a fix designed from a miss is scored on a later set, not this one. This set's `baseline.json` is written once, by
  the first run, and the set joins `bench.yml`'s regression checks.

## The models, on the same uses

Fixed now, run after DepTime's first run, one run each, on the uses it scored:

| Arm | As in | What changes |
|---|---|---|
| Claude Haiku 5.5 alone | DT-QA-18 (`../../model-alone/upgrades/`): its system prompt, question and `claude --print --model haiku` call with every tool off, effort `high` | The set |
| Qwen3.5 9B alone | DT-QA-19 (`../../model-alone/cheaper-models.md`): `qwen/qwen3.5-9b` through OpenRouter, at most 8,000 tokens out, the provider's default reasoning and temperature, the retry and pause rules, a $3 cap per run; DT-QA-18's question and prompt | The set |
| Qwen3.5 9B with DepTime's tools | DT-QA-20's loop (`../../model-alone/with-tools/`): at most 8 model calls, the last offered no tools, a reply left in the reasoning taken from there, a tool result over 30,000 characters cut; at most 32,000 tokens out per call | The set; DepTime's six tools and instructions as its MCP server lists them at the first run's commit (DT-QA-20 had five; DT-QA-23 measured six on 2026-11f), run from a worktree at that commit on the first run's index, offline |

- **The only script change allowed before the runs:** the set becomes an option of the upgrade questions, the ask
  scripts and the grader (2026-11f stays the default, so earlier results regenerate unchanged), with each set's
  replies in a folder of its own.
- **A trial of ten upgrades per arm first**, the first ten by the sha256 of the upgrade ID. If it shows the call or
  the parsing must change, the change is committed before going on and the results say so; otherwise its replies
  are the first ten of the run.
- **Rules that know nothing, scored first:** DT-QA-18's shortcuts (everything works; a use breaks when the first
  number of the release changes; when the series changes) on this set, after the labels are committed and before any
  model is asked. "Everything breaks going down" has no `down` moves to read.
- **Scoring:** DT-QA-18's grader (`breaks` is flagged; `unknown` and a use with no verdict are abstentions, counted
  apart), read first with abstentions counted as not flagged, beside DepTime's first run from this set's
  `baseline.json`, and the per-upgrade false alarms on clean upgrades.
- **Not asked:** Claude Sonnet 5.5 and DeepSeek V4.1 Flash. Their 2026-11f numbers stand as they are, and any page
  that shows them beside this set's says which set each comes from. A model can be added by an addendum here before
  its first call, as DT-QA-18 added Haiku, never after seeing its answers.

## Splits, fixed now

Every arm, DepTime included, is read:

- **By coverage group:** the seven packages added from 2026-11-23 against the 53 covered before.
- **By the newer release against the training cutoff:** `to` uploaded to PyPI by 2026-06-30 or from 2026-07-01 on
  (Claude Haiku 5.5's stated cutoff is June 2026; Qwen3.5 9B's release on 2026-03-10 bounds its own).
- **By whether the release series changes** (the first number, or the first two below 1.0), which the question shows.
- **By change type of each break, and by tier.**
- **By package.**

**Too few to read alone:** a group's or a package's share of breaks found is read only with at least 10 labelled
breaks, and its share of working uses flagged only with at least 100 working uses. Below that its counts are shown
and no conclusion is drawn from it. Likely short, from what was seen first: oauthlib (a pin can only be 3.3.0, 3.3.1
or 4.0.0), python-dateutil (2.9.0, 2.9.0.post0 or 3.0.0), gunicorn and uvicorn (a server's code seldom names it three
times), and urllib3, typer, click and marshmallow, which fell short of ten in 2026-11g.

**Said before the run:** the gap between DepTime and the models may narrow here. Many of the seven new packages are
older and well documented, so a model may know their changes well.

## Order of work

1. This page, the two script changes (`find_pinned.py`'s first releases for the seven; `score.py`'s two readings)
   and the backlog line are committed and pushed.
2. The search, the uses, the environments, the probe, the labels and the hand checks; the set is committed.
3. DepTime's first run: `results-<date>.md` and `baseline.json`, written once.
4. The shortcuts; then each arm's trial and run; then the results file for the models.
5. The README changes only with the maintainer's OK.

```bash
uv run python bench/holdout/find_pinned.py <60 packages> <sources> <pinned.json> --per 10 --cutoff 2026-11-29 \
    --exclude bench/holdout/2026-11,...,bench/holdout/2026-11g,bench/upgrade-check/prs
uv run python bench/holdout/collect.py pinned <pinned.json, up moves only> <sources> bench/holdout/2026-11h/upgrades.jsonl
uv run python bench/holdout/envs.py bench/holdout/2026-11h                 # then push spike/holdout with SET set to it
uv run python bench/holdout/labels.py bench/holdout/2026-11h <artifacts>
DEPTIME_HOME=~/.cache/deptime-qa29 uv run deptime index pull --verify
DEPTIME_HOME=~/.cache/deptime-qa29 DEPTIME_OFFLINE=1 uv run python bench/holdout/score.py bench/holdout/2026-11h \
    --json <scratch>/qa29.json --write-baseline bench/holdout/2026-11h/baseline.json > bench/holdout/2026-11h/results-<date>.md
```

## What this doesn't measure

- **The command end to end.** Uses are asked one by one, as the models are; reading pins and lockfiles and failing a
  pull request is what DT-QA-21 and DT-QA-22 measured.
- **Tracebacks** (rule 2), and **fixing code** (DT-QA-27).
- **Other models, and more than one run.**
- **Unseen code, for the models.** The projects and the libraries' changelogs are public, for releases older than a
  model's training data.
