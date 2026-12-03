<div align="center">

# Asteroid Orbits

[Русский](README.md) · **English**

### How much physics does an accurate orbit forecast need?

Celestial mechanics · scientific machine learning · evaluation on previously unseen asteroids

[Results](#results-on-100-new-asteroids) · [Gallery](docs/TRAJECTORY_SHOWCASE.md) · [Error investigations](docs/PHYSICS_STORIES.md) · [Run locally](#run-locally)

</div>

Can we predict an asteroid’s motion a year ahead without computing every perturbation at every step?
This project compares physical models of increasing complexity on accuracy and runtime.
A selector chooses one model **before the forecast starts**. That model then propagates
the entire trajectory from the initial position and velocity.

![The forecast and JPL Horizons trace the orbit of 2001 AV43 over one year](docs/figures/trajectory_showcase/2001_AV43__overview.gif)

**One asteroid, two trajectories.** Orange shows the forecast, and teal shows JPL Horizons.
The markers advance together, tracing each path. The largest separation over the year is
**33.947 m**. The overview uses the true spatial scale. The reference is Horizons’ computed
nominal ephemeris.

## Results on 100 new asteroids

The method was fixed before the new reference trajectories were downloaded. The evaluation
covered **100 previously unseen asteroids** in nine groups, including close approaches to
Earth, Venus, Mars and Jupiter, asteroid-belt controls, bodies with nongravitational
parameters, and bodies with small perihelion distances. Each asteroid was evaluated at five
forecast horizons of **7, 30, 90, 180 and 365 days**.

| Method | Windows within 1 km | Maximum error | Runtime¹ |
| :--- | ---: | ---: | ---: |
| **Physics-based rule v4** | **500 / 500** | 806.438 m | **413.839 s** |
| Hybrid v4 with CART | 500 / 500 | 522.314 m | 418.163 s |
| Always use the full model | 500 / 500 | 153.166 m | 592.082 s |
| Earlier CART v3 | 499 / 500 | 1,265.050 m | 421.726 s |

**The physics-based rule cut runtime by 30.10% compared with always using the full model.**
Adding the machine learning correction reduced the maximum error. Both v4 methods passed
the same number of windows, and the rule alone ran slightly faster.

¹ Runtime was measured separately on **24 asteroids chosen in advance**. For each of the
120 windows, the model was timed three times. The table gives the sum of the 120 median
times. Timing included feature computation, model selection and orbit propagation. It
excluded shared ephemeris loading and scoring. All methods passed all 120 timed windows.
The 500 windows in the accuracy comparison are nested within 100 asteroids. Errors were
measured against Horizons at the saved time points.

[Full report](docs/SELECTOR_CONFIRMATION100_REPORT.md) ·
[How the asteroids were selected](docs/SELECTOR_CONFIRMATION100_SAMPLE_AUDIT.md) ·
[Prespecified protocol](docs/SELECTOR_CONFIRMATION100_CONTRACT.md)

## How the forecast works

```text
Initial position and velocity + available planetary ephemerides
                      + forecast horizon and tolerance
                                     │
                                     ▼
                      Low-cost preliminary forecast
                      and features describing perturbations
                                     │
                                     ▼
                      Physics-based rule / CART correction
                                     │
                                     ▼
                      One force model for the whole trajectory
                                     │
                                     ▼
                      Position, velocity and closest approach
```

The simplest physical candidate is a Sun–asteroid two-body model. Successive candidates
add the planets and the Moon, Earth’s nonspherical gravity field and available
nongravitational parameters, then a solar relativistic correction and 16 massive asteroids.
The project retains constant velocity and a central force law inferred from data as early baselines.

**How machine learning is used.** Small CART regression trees predict a correction to each
candidate’s physics-based error estimate. Training and calibration used separate groups of
42 and 24 asteroids, respectively. The features exclude the asteroid’s identifier and its
future reference states. Each model is scored on the trajectory it generates and the total
cost of producing it.

[Guide to the code and experiment](docs/START_HERE.md) · [v4 API](docs/SELECTOR_V4_USAGE.md)

## What the forecast errors revealed

### Earth is slightly flattened

For one asteroid, the one-year discrepancy was about 13.45 km. Adding Earth’s J2 term,
which accounts for the leading effect of its oblateness on gravity, reduced the discrepancy
to 29.85 m. This check tested a specific physical hypothesis on a development object.
The general method was evaluated later on new asteroids.

![Effect of adding Earth’s J2 term to the forecast for asteroid 153814](docs/figures/physics_diagnostics/153814-earthj2.svg)

### An open question about Apophis

A close encounter amplifies small differences in the initial state and force model.
Checks on the numerical scheme, ephemerides and weak forces resolved some discrepancies.
The dedicated Apophis model still has a **2.552 km** residual after one year.
Its full cause remains unknown.

![Three views of the preliminary PDS Model B shape reconstruction for Apophis](docs/figures/physics_diagnostics/apophis-pds-shape.svg)

*Preliminary PDS shape reconstruction by Brozović et al.,
[DOI 10.26033/ydyq-5756](https://doi.org/10.26033/ydyq-5756).
The shape study examined fixed orientations. Rotation during the flyby was outside its scope.*

[Three investigations, from hypothesis to conclusion](docs/PHYSICS_STORIES.md)

## A closer look at the trajectories

| Apophis flying past Earth | 2012 SS109 near Jupiter |
| :---: | :---: |
| [![Apophis during the encounter, shown at true scale](docs/figures/trajectory_showcase/apophis__encounter.gif)](docs/TRAJECTORY_SHOWCASE.md#апофис-сильная-встреча) | [![Close-up of 2012 SS109 with the trajectory difference magnified](docs/figures/trajectory_showcase/2012_SS109__zoom.gif)](docs/TRAJECTORY_SHOWCASE.md#2012-ss109-другой-динамический-режим) |
| Previously studied diagnostic case with a separate backend. | Previously unseen asteroid with a maximum one-year error of 355.072 m. |

The right-hand close-up **magnifies the separation by a factor of 10⁸**. The `3D error`
readout always reports the actual error. The left-hand image uses the true spatial scale.

**[Explore 19 animations of six asteroids, including accurate forecasts and cases at the limits of the method →](docs/TRAJECTORY_SHOWCASE.md)**

## Limits of the results

- At the stricter **100 m** tolerance, both v4 methods passed **498/500** windows. In one
  failure the fallback selected the wrong model even though a suitable candidate was available.
  In the other, every candidate exceeded the tolerance.
- The warnings have yet to be calibrated. An out-of-distribution (OOD) flag alone does
  not establish a forecast error.
- Apophis was outside the sample of 100 new asteroids. Its one-year forecast still exceeds
  the 1 km tolerance. Encounters this strong require separate validation.
- This experiment propagates an orbit from a given initial state and compares it with Horizons.
  Estimating impact probability and determining an orbit from telescope observations are
  separate tasks.

[Failure analysis](docs/SELECTOR_CONFIRMATION100_DIAGNOSTICS.md) ·
[Physical findings](docs/RESEARCH_CONCLUSIONS.md)

## Run locally

You’ll need **uv** and **Python 3.14.7**. The core Python code uses the standard library.
The repository includes a small example that runs without downloading data.

```sh
git clone https://github.com/lisa-method/asteroid-orbit-lab.git
cd asteroid-orbit-lab
uv run --no-project --python 3.14.7 python examples/orbit_demo.py
```

The example integrates a synthetic circular orbit and compares its position, energy and
angular momentum with the exact analytical solution. It demonstrates the numerical code.
**Running v4 or reproducing the 100-asteroid benchmark requires the full research setup.**

```sh
uv run --no-project --python 3.14.7 python -B scripts/run_portable_tests.py
uv run --no-project --python 3.14.7 python scripts/check_publication.py
```

[What the example reproduces](examples/README.md) ·
[Full research run and data requirements](docs/REPRODUCIBILITY.md)

In a fresh checkout, 320 tests run and five checks that require the original raw responses
are explicitly skipped. All 325 pass with the full local archive.

## Further reading

| To explore | Start here |
| :--- | :--- |
| The research question and where to find the code | [Quick guide](docs/START_HERE.md) |
| Forecast accuracy and computational cost | [Results on 100 asteroids](docs/SELECTOR_CONFIRMATION100_REPORT.md) |
| How forecast errors grew over time | [Trajectory gallery](docs/TRAJECTORY_SHOWCASE.md) |
| The physical hypotheses behind the diagnostics | [Error investigations](docs/PHYSICS_STORIES.md), [full diagnostic log](docs/PHYSICS_DIAGNOSTICS.md) |
| Data provenance and conventions | [Data contract](docs/DATA_GUIDE.md), [sources](docs/SOURCES.md) |
| How the research developed | [Research history](docs/RESEARCH_HISTORY.md), [decisions](docs/DECISIONS.md) |

Raw data, full simulation traces and environments stay outside Git. The repository contains
code, reports, checked illustrations and a small numerical example. Sources and terms of
use for the materials are documented separately.
