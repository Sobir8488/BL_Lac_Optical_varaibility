https://doi.org/10.5281/zenodo.24820244
# BL Lac optical variability: data and analysis code

Version 11.1. Research data and deterministic analysis code for optical variability as a function of synchrotron peak frequency. No article manuscript is included.

## Contents

- `code/`: manifest verification, replay of derived metrics, and reconstruction of seven figures from stored inputs.
- `data/gradient_recovery/`: historical gradient recovery tables and fixed weights.
- `data/non_ou/`: paired losses, support, aggregate structure functions, gate diagnostics and post-hoc assessments.
- `data/normalization/`: archived Gaussian quadratic-form moments, bounds and selected numerical integrals.
- `data/figure_inputs/`: tables and scientific summaries required to reproduce the figures.
- `figures/`: fourteen PDF figures; twelve retain their original PDF bytes, two embed the original raster pixels without loss. The latter are not vector graphics.
- `provenance/`: source-to-output mapping and figure format information.

## Reproduction

Using an existing Python environment with the dependencies listed in `requirements.txt`, run from the root:

```sh
python code/verify_manifest.py
python code/replay_metrics.py
python code/rebuild_figures.py --output reproduced
```

Use a new output directory outside the archive if exact manifest verification is required afterwards. The replay reconstructs the primary non-OU diagnostics, raw SF aggregate losses, and 4,248 scalar bound formulas. The figure script produces seven PDF figures. The other seven are archived figures, not regenerated here. No raw survey reductions, stochastic curve generation, new fits, independent validation or full covariance-matrix recalculation are performed. The single-REP200 extensions are distinct from the historical twenty-stream comparison. The results do not establish full physical adequacy or formal coverage.

## Citation and permissions

See `CITATION.cff` for proposed citation metadata. The DOI is not assigned. Code: MIT proposed; derived data: CC BY 4.0 proposed. Figure rights, author approvals and redistribution permissions remain subject to confirmation. No license or permission is granted by this archive. Public release is not authorized.
