HUBBLE GREAT RED SPOT: HARKETT FIGURE 15 RECONSTRUCTION
Analysis date: 2026-12-09. All scientific processing was performed on Unity.

Status: exploratory reconstruction, not an exact reproduction. The finished
2021/2023 author wind fields and their Figure 15 code were not located publicly.
Do not assign the published uncertainty bars to these new fields.

INPUTS
The twelve exact Table 1 exposures were downloaded from MAST. observations.json
contains their observation IDs, times, proposals, retrieval links and SHA256 hashes,
plus two additional January 2023 exposures used in an initialization sensitivity test.
The FITS files are calibrated, distortion-corrected DRZ products, not raw telemetry.
The 2020 benchmark inputs and wind product are from MAST GRS-WFC3:
https://archive.stsci.edu/hlsp/grs-wfc3
The reference figure is from:
https://arxiv.org/html/2410.02468v1/prior_cross_section_vorticity.png

NAVIGATION
Independent maps use WFC3 image WCS orientation, a fitted oblate limb, and
JPL Horizons Earth-centre geometry at exposure midpoint. This is independent
navigation, not the authors' navigation solution. Subobserver latitude is
converted from graphic to centric before projection. Jupiter radii are
71,492 and 66,854 km. Illumination correction divides brightness by mu0;
mu>0.35, mu0>0.25 and valid image weights define the initial mask.
Navigation uncertainty has not been propagated into a complete error budget.

TRACKING
ACCIV is compiled from https://github.com/xylar/acciv.
The source commit and build information are in software.json. The 2020 published
short/long pass configurations are preserved in the scripts/settings ZIP.
The exact-four-image cases adapt pair indices and time-separation limits:
short pairs 0->1 and 2->3, long pairs [0,1] -> [2,3].
The reference case uses the released eight maps and their released settings.
2020_seeded repeats the independently navigated four-image long passes with a
seed CALCULATED from public mapped images 0,1,2,3 through short ACCIV passes.
2020_author4 uses author-navigated maps 0,1,4,5 with that same calculated seed.
Neither sensitivity case uses the released velocity field as its seed.
2023_seeded uses the same four long-baseline exposures as 2023_exact, with a seed
calculated from the first two Table 1 exposures plus 09:24/10:00 UTC exposures.
This post hoc sensitivity test was motivated by the initial reconstruction's
underestimated southern zonal-wind peak relative to Figure 15. Published wind
values are not inputs or fitted targets. Retain both cases; convergence or an
improved visual resemblance is not independent validation.
The author-map comparison changes navigation, brightness treatment and map-grid
placement together; it is not a pure pointing-only experiment.

FIELDS AND CONVENTIONS
NPZ arrays: u eastward, v northward (m/s); zeta physical outward-positive relative
vorticity (s^-1); lon System III WEST degrees; lat planetographic degrees;
shiftlon aligns the GRS to 301 W; valid is a display screen.
On an oblate spheroid with meridional and zonal metric factors M and h=N cos(phi):
zeta = [-d(M*v)/d(lambda_W) - d(h*u)/d(phi)] / (M*h), angles in radians.
The Figure 15 comparisons display MINUS zeta to match the published color
polarity. The public-2020 reconstruction plot uses physical zeta.
The central cuts are u at 301 W and v at -22.5 degrees graphic latitude.
Original GRS centres are 78.4, 189.1, and 347.6 W.

The display requires all four long-baseline input masks (or the four selected
reference-run input masks), eroded by five map pixels, and speed <250 m/s.
This is an image-footprint/speed screen, not a confidence interval or a
complete test of trajectory support throughout every observation interval.
Benchmark metrics include speed-screen rejections and use image coverage in a
fixed ellipse around the GRS. Grid points are correlated, not independent samples.
The 0.05-degree output grid is NOT the effective resolved scale: correlation
windows and velocity fitting strongly smooth the observations.
Pass 4 versus pass 5 measures convergence, not accuracy or independent repeatability.
The short-pair affine diagnostics and synthetic controls are retained; synthetic
accuracy does not validate real cloud evolution or image navigation.

KINEMATIC DIAGNOSTIC
The joint-PDF diagnostic follows Lenain et al. (2026), GOFLOW:
https://doi.org/10.1038/s41561-026-01943-0
It uses covariant gradients on the oblate surface and physical area weights.
For the Southern Hemisphere, normalization is zeta/f, strain/abs(f) and
divergence/abs(f), with f evaluated locally using an adopted 9.9-hour rotation.
Positive zeta/f is cyclonic; positive divergence/abs(f) is expansion.
A common ellipse and coverage intersection across plotted cases are used.
Conditional means require 25 sampled grid cells per bin, not 25 independent
samples. The diagnostic applies no additional smoothing. It does not establish
that divergence is atmospheric rather than tracking/navigation error.
A solid-body rotation control checks zero divergence/strain and analytic curl.

STORAGE
Original data:
 /work/pi_nicholas_pizzo_uri_edu/pj4-optical-flow-20261110/hubble_harkett_fig15_20261209
The shared work quota was reached. Originals were retained. New runs use:
 /scratch4/workspace/nicholas_pizzo_uri_edu-hubble-fig15-20261209/hubble_harkett_fig15_20261209
The scratch workspace expires 2027-01-08 unless extended.
A compact archive of final arrays, scripts, settings and gallery products is:
 /home/nicholas_pizzo_uri_edu/hubble_fig15_results_20261209.tar.gz
The archive excludes bulk FITS images and intermediate trajectory tables.

OTHER REGIONS
Oval BA has a public archive of navigated repeated Hubble maps, including
September 2021: https://doi.org/10.5061/dryad.4xgxd25qn
That archive was located but its numerical products have not been analysed here.
The GRS wake and adjacent belt/temperate structures are additional candidates.
OPAL global mosaics combine observation times; individual timed images are
needed for trustworthy tracking.
