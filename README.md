# Squares in Squares

Packing `n` unit squares into the smallest square, for every `n` from 1 to 1000,
for the Kaggle competition
[Squares in Squares](https://www.kaggle.com/competitions/squares-in-squares).

Each puzzle scores `L/√n − 1`, where `L` is the side of the tightest
axis-aligned square around the packing. The leaderboard is the sum over all
1000 puzzles, and lower is better.

**Current local score: 22.2456800536**. The latest witness refresh improved
37 puzzles. The local grader accepted all 37 replacements, and the other 963
puzzles retain their previous coordinates. The previous submission scored
22.2569857321 on Kaggle (22.2569857322 locally), with 0 puzzles rejected. The
own-work file, 22.9888, was confirmed on Kaggle at 22.9888002452.

| reference (2026-11-02) | score |
|---|---:|
| all-grid baseline | 28.9377 |
| this repository | 22.2570 |
| this repository, own packings only | 22.9888 |
| best merge of public packings (Living Atlas, newest run) | 22.2570 |
| #1 on the leaderboard | 22.0544 |

## How the score is built

| step | script | gain |
|---|---|---:|
| Published best-known packings for `n ≤ 324` | `src/witness_to_packing.py` | 3.0346 |
| Goebel's centred diagonal block for `n > 324` | `src/gobel_packings.py` | 1.2027 |
| L-lift and delete closure | `src/lift_packings.py` | 1.4141 |
| Friedman's off-centre family and Göbel's diagonal strip, then lifted | `src/gobel_packings.py` | 0.1640 |
| Public packings, Living Atlas output (614 puzzles) | `src/merge_public.py` | 0.7318 |

The L-lift adds an L-shaped strip of `2⌊L⌋ + 1` unit squares to a packing of
side `L`:

```
s(n + 2⌊s(n)⌋ + 1) ≤ s(n) + 1
```

## Passing the grader

The grader is much stricter than a double-precision overlap test, and a rejected
puzzle fails quietly by scoring as the plain grid. Three things matter:

- Pairs near contact are certified with interval arithmetic up to 500 digits. An
  overlap of 1e-16 is rejected.
- Squares touching exactly at non-dyadic coordinates cannot be certified and are
  rejected too.
- Kaggle reads coordinates as doubles, so certify the doubles, not the text.

`src/merge_best.py` opens every contact with a 1e-12 expansion, which costs about
1e-9 of score, and `src/grader_check.py` then applies the metric's rules to the
coordinates as written.

## Running it

Needs 64-bit Python 3.14.

```bash
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt
.venv/Scripts/python src/fetch_witnesses.py
.venv/Scripts/python make_submission.py             # rebuild from best/
.venv/Scripts/python make_submission.py --refresh   # pull newest public packings first
```

`--refresh` downloads the Living Atlas notebook's newest `submission.csv` with the
Kaggle CLI, which needs an API token in `~/.kaggle/access_token`, and merges it into `best/`. `make_submission.py` takes about 15 minutes on 8 cores. It writes
`submission_final.csv`, and `best/` only ever improves. On Linux or macOS use
`.venv/bin/python`.

## Layout

Run everything from the repository root.

| path | contents |
|---|---|
| `make_submission.py` | the whole pipeline, in order |
| `submission_final.csv` | the current submission |
| `best/` | best packing found for each `n` |
| `src/` | the pipeline steps and shared code |
| `src/squares_core.py` | geometry, validators, submission I/O |
| `src/grader_check.py` | the submission gate |
| `src/merge_public.py` | imports a public submission file into `best/`, recording sources |
| `src/contact_polish.py` | trust-region sequential LP polisher, not in the pipeline |
| `experiments/` | one-off probes and searches that did not make the pipeline, such as the batched penalty search in `gpu_search.py` |
| `notebooks/` | executed notebooks and the scripts that build them |
| `docs/plan.md` | findings, status and next steps |
| `docs/progress.md` | dated timeline, one line per session |
| `docs/description.md` | the problem, the metric and the known results |
| `WALKTHROUGH.md` | the whole project told in order; executed as `notebooks/walkthrough.ipynb` |
| `figures/` | generated images |

## Next steps

- Run `src/contact_polish.py` over the public packings. They are unjammed,
  which is where it gains, unlike our own constructions.
- New packings for the 387 records that lifting cannot explain.
- Search for better seeds, ranked by how far an improvement lifts.
- Attack the puzzles just past the sub-grid frontier.

Details are in [`docs/plan.md`](docs/plan.md).

## Credits and licence

Code here is under the Apache License 2.0, see [`LICENSE`](LICENSE).

- **Published packings.** The `n ≤ 324` packings in `best/`, and the lifted
  packings derived from them, come from
  [The Squares Project](https://github.com/jlevy/squares) and are used under
  CC BY 4.0. Coordinates were normalised and expanded slightly. The latest
  refresh imports 36 packings from the [pinned witness catalogue][witnesses],
  which records the original contributors for each packing. The 332-square
  packing adds a standard L-shaped strip to [Joost de Winter's 297-square
  construction][n297].

[witnesses]: https://github.com/jlevy/squares/tree/da68599e606044f77396d2b26534a6d213e749e5/packing/witnesses/known-best
[n297]: https://github.com/jlevy/squares/issues/977
- **Grader logic.** `src/grader_check.py` follows Kaggle's
  [metric notebook](https://www.kaggle.com/code/metric/squares-in-squares),
  Apache 2.0.
- **Public packings.** 614 puzzles, listed in `best/provenance.json`, come from the
  output of malyshevdanil's
  [Living Atlas of Tight Packings](https://www.kaggle.com/code/malyshevdanil/squares-in-squares-living-atlas-of-tight-packings)
  (Apache 2.0), which merges about 50 public notebooks and credits each of them.
  Whether Kaggle's rule C.14(a) allows submitting public packings has no official
  answer yet; removing the files listed in `best/provenance.json` reverts to own work.
- **Contact LP.** `src/contact_polish.py` is adapted from lightningv08's
  [CUDA Packing Search](https://www.kaggle.com/code/lightningv08/squares-in-squares-cuda-packing-search)
  (Apache 2.0), as carried in malyshevdanil's
  [Living Atlas of Tight Packings](https://www.kaggle.com/code/malyshevdanil/squares-in-squares-living-atlas-of-tight-packings)
  notebook. The coupled sparse LP idea is credited there to prvsiyan's
  *A Square Deal*.
- **Mathematics.** E. Friedman, *Packing Unit Squares in Squares*, Electronic
  Journal of Combinatorics, Dynamic Survey DS7. The block and strip families are due to
  F. Göbel, and the off-centre variant to Friedman. Their layouts follow the
  Squares Project's `cases/gobel_offcentre` and `cases/gobel_strip` (MIT).
