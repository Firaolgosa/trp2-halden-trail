# Halden Trail refund desk (product repository)

Built by [trp2-harness](https://github.com/Firaolgosa/trp2-harness) during the Sim Hours Halden Trail runs.
Every commit except this README was made by the harness: one per release, naming the run, the order and
the issue (`issues/NNNN.md`). `mold.json` holds the rules the product was built from, with sources.

- `main`: the product from run `01a27ee7…` (scored 94): v1.0.0, then the holiday change order v1.1.0.
- `runs/<product_id>`: the product each earlier run built, so every commit in the harness's RELEASES.md is here.

| branch | run | Sim Hours score |
|---|---|---|
| `runs/halden-trail-rder-1` | `01a27e38…` | 47 |
| `runs/halden-trail-3ab8d8` | `01a27e71…` | 83 |
| `runs/halden-trail-efca67` | `01a27ebf…` | 91 |
| `runs/halden-trail-652943` | `01a27ee7…` | 94 (also `main`) |

The first run (`01a27e31…`, score 0) built no product: its order id was reused from an earlier run and was
treated as a duplicate. The holdout checks that gated each release live in the harness repository
(`checks/halden_trail/`) and are never copied here. What changed between runs is in the harness's `RESULTS.md`.
