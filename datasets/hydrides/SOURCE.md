# Source and provenance

## Citation

Sanna, A., Cerqueira, T. F. T., Cubuk, E. D., Errea, I. & Fang, Y.-W.
*Search for thermodynamically stable ambient-pressure superconducting hydrides
in the GNoME database.* **Communications Physics** (2026).

- Version of record (used for this transcription): *Commun. Phys.* **9**, 94,
  published 27 February 2026, open access —
  https://www.nature.com/articles/s42005-026-02552-4
  (tables read from `/tables/1` and `/tables/2` on 2026-12-06)
- Preprint: https://arxiv.org/abs/2508.19781 — v1 (27 Aug 2025), v2 (4 Sep 2025),
  v3 (17 Mar 2026)

## Versions differ — check which one you are reading

| Version | Hydrides in the abstract | Table 1 + Table 2 rows | ALIGNN Tc column |
|---|---|---|---|
| arXiv v1 | 22 | 18 + 4 (read directly) | no |
| arXiv v2 | 22 | not re-read | not re-read |
| arXiv v3 | 25 | not re-read | not re-read |
| Version of record | 25 | 20 + 5 (read directly) | yes |

From September to December 2026 this file held 22 rows transcribed from arXiv
v1, and the repository described the three rows missing from v1 — YbCeTcH6,
LiTiH6Ru and Ta3VH8 — as fabricated. They are in the version of record. The 22
rows that were here agree with the version of record on every field; the three
were restored as HYD-023 to HYD-025, so existing ids did not move. See
`docs/architecture.md` §5.6.

## What this file contains

`gnome_hydride_candidates.csv` is a **verbatim transcription of Table 1 and
Table 2** of the version of record: 20 vacancy-ordered double perovskites and 5
fluorite-like hydrides whose Allen-Dynes Tc exceeds 4.2 K. Rows keep their
`candidate_id`, so the file is not in the paper's row order; `source_table` and
`mat_id` identify each row.

Columns transcribed directly from the paper:

| Column | Source |
|---|---|
| `mat_id` | GNoME material id, as printed |
| `formula` | as printed |
| `structure_family` | from the table caption |
| `lambda_ep` | electron-phonon coupling constant λ |
| `omega_log_k` | logarithmic average phonon frequency ω_log, in K |
| `tc_allen_dynes_k` | T_c computed with the Allen-Dynes formula, in K |
| `tc_alignn_pred_k` | T_c predicted by the authors' ALIGNN model, in K — the tables' last column; transcribed for completeness, not used by the triage |
| `tc_refined_k` | beyond-Allen-Dynes estimate — **only LiZrH6Ru has one** |

## What this file does NOT contain

**No score, weight, ranking, confidence or feasibility value in this repository
comes from the paper.** The authors did not publish any such quantity.

Everything beyond the columns above is computed by `triage/` from these
published values using rules that are written down and versioned:

- `tc_confidence` — derived in `triage/derive.py` from the coupling regime and
  whether a beyond-Allen-Dynes calculation exists.
- `synthesis_feasibility` — derived from elemental composition using the rule
  table in `configs/triage/element_feasibility.yaml`. This is **analyst
  judgment encoded as an auditable rule**, not data.
- `information_value` — derived from the two above.

The boundary is deliberate: this CSV holds only what was published, so the line
between measurement and judgment is a file boundary rather than a convention.

## Read before quoting the refined Tc

The paper reports five further estimates for LiZrH6Ru, all of which differ from
the tabulated Allen-Dynes value of 23.5 K:

| Estimate | Method, as the paper describes it |
|---|---|
| 30.70 K | Allen-Dynes again, with a denser grid (λ 1.20, ω_log 343.32 K) |
| 32.0 K | Allen-Dynes with quantum and anharmonic effects (SSCHA) |
| 14.2 K | isotropic Eliashberg with ab initio (RPA) Coulomb interaction |
| 11.3 K | the same, with spin fluctuations included |
| **17 K** | multiband effects plus ab initio RPA Coulomb — the authors' "best estimation" and the abstract's maximum Tc |

`tc_refined_k` records **17 K**.

The phrase "an uncommon deviation" in the paper describes the 14.2 K result,
which the authors put at about half of what the Allen-Dynes approach gives. It
is not a statement about 23.5 K against 17 K, although this repository quoted it
that way until 2026-12-06. The point the triage layer takes from it is
unchanged: for the one compound treated carefully, the careful answers landed
well below Allen-Dynes, so confidence is carried separately from Tc.
