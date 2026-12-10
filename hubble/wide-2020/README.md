# Wider 2020 Hubble vorticity

[Open the gallery](https://npizzo.github.io/pj4-polar-winds/hubble/wide-2020/).

Independent navigation and tiled ACCIV tracking of the full usable overlap of eight HST/WFC3 F631N images acquired on 20 September 2020, 02:59–14:47 UTC. Scientific computation was performed on Unity.

- `vorticity-wide.png`: supported vorticity and the stricter initialization-repeatability subset.
- `coverage-quality.png`: geometric image overlap and tracking support.
- Regional maps: northern belts, southern belts, equatorial flow, and GRS context, with dense velocity arrows.
- `vorticity-grid-0p5deg.csv.gz`: sampled numerical winds, physical relative vorticity, and quality flags.
- `summary.json`: coverage, GRS benchmark comparison, thresholds, run status, and limitations.
- `processing-provenance.zip`: processing code, observation hashes, navigation, ephemerides, and ACCIV settings.
- `2020-navigation-audit.png` and `navigation-audit.json`: the earlier matched-recipe GRS navigation audit.

Grey regions are unsupported, not zero. Repeatability does not establish absolute accuracy. Sampling and smoothing are not measured spatial resolution. These are relative-vorticity estimates without an SQG closure, and the 2021/2023 sequences are outside this extension. Full-resolution arrays and retained inputs are kept on Unity.
