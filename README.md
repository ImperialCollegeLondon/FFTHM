# FFTHM: Field-scale Flexible Trapping and Hysteresis Module for OPM Flow

This repository adds the Spiteri et al. (2005) trapping and relative permeability hysteresis
model to the [OPM Flow](https://opm-project.org) reservoir simulator, with an extension for
gas remobilization caused by Ostwald ripening.

[Paper version (v1.0)](https://github.com/ImperialCollegeLondon/FFTHM/releases/tag/v1.0) · [Workflow (PDF)](FFTHM.pdf) · [SPHYST reference](SPHYST_Keyword_Reference.pdf) · [Installation](#installation) · [Licences](#licences)

**Forks for OPM pull requests** · [FFTHM-opm-common](https://github.com/ImperialCollegeLondon/FFTHM-opm-common) · [FFTHM-opm-simulators](https://github.com/ImperialCollegeLondon/FFTHM-opm-simulators)

[![FFTHM workflow from pore-scale measurements and reservoir data through OPM Flow to field-scale analysis](FFTHM.png)](FFTHM.pdf)

## Model

The model is selected with `EHYSTR` item 2 = `10` and configured with a new `SPHYST` keyword
in the PROPS section:

- **Spiteri model (ShiftSP = 0):** wettability-dependent trapping, including non-monotonic
  trapping in mixed-wet rock, with the flowing saturation computed explicitly and the
  non-wetting relative permeability evaluated from the primary drainage curve.
- **Carlson model in flowing-saturation form (ShiftSP > 0):** ShiftSP is the Land trapping
  parameter C.
- **REMOB_FAC:** scales BetaSP and adjusts GammaSP automatically to account for gas
  remobilization. REMOB_FAC = 1 gives the original Spiteri model.

The wetting phase uses its drainage curve.

## Reference

The implementation and validation of the Spiteri and Carlson models are described in the
paper below. The REMOB_FAC extension is newer and is not covered in the paper.

Alobaidan, I. A., Foroughi, S., Bijeljic, B., & Blunt, M. J. (2027). Comparative
pore-to-field-scale simulations of relative permeability hysteresis models in underground
hydrogen storage: Implementation of the Spiteri et al. wettability-dependent formulation.
*Journal of Energy Storage*, 183, 125904. https://doi.org/10.1016/j.est.2026.125904
(open access)

For the code and examples used in the paper, download
[release v1.0](https://github.com/ImperialCollegeLondon/FFTHM/releases/tag/v1.0).
On the `main` branch, set `REMOB_FAC = 1` to disable the remobilization adjustment.

## Contents

| Path | Description |
|---|---|
| [`release-2025.10/`](release-2025.10/) | Two patches and the complete changed files for OPM `release/2025.10/final` |
| [`master-2027.04-pre/`](master-2027.04-pre/) | The same changes for the 2027.04-pre development snapshot listed below |
| [`SPHYST_Keyword_Reference.pdf`](SPHYST_Keyword_Reference.pdf) | Keyword reference and model formulation, in the style of the OPM Flow manual |
| [`examples/`](examples/) | PUNQ-S3 hydrogen storage model with water-wet and mixed-wet cases |

### Choosing an OPM version

Use the complete files in `files/` only with the matching upstream revisions.
On these revisions, applying the patches produces byte-for-byte copies of the supplied files.

| FFTHM folder | opm-common | opm-simulators |
|---|---|---|
| `release-2025.10/` | [`6c44b5d89d`](https://github.com/OPM/opm-common/commit/6c44b5d89dc148ebfcdba4cd8c6b252b34653bc0) | [`7d9fec9b7a`](https://github.com/OPM/opm-simulators/commit/7d9fec9b7ac05e504578ed63cae9162c9a5b65f1) |
| `master-2027.04-pre/` | [`d5a75efc9b1b`](https://github.com/OPM/opm-common/commit/d5a75efc9b1ba28286f62b1a0ffc2edf36a9cef6) | [`f631e07c6b51`](https://github.com/OPM/opm-simulators/commit/f631e07c6b51fcbac5353e71f5fabea9d489e84d) |

The original development and testing used OPM 2026.04-pre (opm-common `21bcdc91d`,
opm-simulators `0c4d77f63`). For those revisions, use the `release-2025.10/` patches
to preserve the upstream changes in both `CMakeLists_files.cmake` files.

**OPM 2026.10 users** — Neither supplied `opm-common` patch applies cleanly to
`release/2026.10/final`. Choose one of the revision pairs above. A clean patch
application alone does not establish build or simulation compatibility.

## Modified files

| Repository | File | Change |
|---|---|---|
| opm-common | `opm/input/eclipse/share/keywords/900_OPM/S/SPHYST` | New keyword definition |
| opm-common | `opm/input/eclipse/share/keywords/keyword_list.cmake` | SPHYST registered |
| opm-common | `CMakeLists_files.cmake` | `EclSphystGlobal.hpp` added to the installed headers |
| opm-common | `opm/material/fluidmatrixinteractions/EclSphystGlobal.hpp` | New: storage for the SPHYST values |
| opm-common | `opm/material/fluidmatrixinteractions/EclHysteresisConfig.hpp` | Model 10 excluded from wetting-phase hysteresis |
| opm-common | `opm/material/fluidmatrixinteractions/EclHysteresisTwoPhaseLawParams.hpp` | SPHYST parameters, trapping function, REMOB_FAC and GammaSP adjustment |
| opm-common | `opm/material/fluidmatrixinteractions/EclHysteresisTwoPhaseLaw.hpp` | Model 10 non-wetting relative permeability (Spiteri and Carlson) |
| opm-simulators | `opm/simulators/utils/SphystConfig.hpp` | New: reads SPHYST from the deck |
| opm-simulators | `opm/simulators/utils/readDeck.cpp` | Reads and checks SPHYST, logs it, MPI broadcast |
| opm-simulators | `opm/simulators/utils/PartiallySupportedFlowKeywords.cpp` | Value 10 accepted for EHYSTR item 2 |
| opm-simulators | `CMakeLists_files.cmake` | `SphystConfig.hpp` added to the header list |

## Installation

Start with matching OPM source trees. Set `OPM` to the folder that holds `opm-common`,
`opm-grid` and `opm-simulators`. Set `PKG` to the FFTHM folder for your OPM version.

```bash
git clone https://github.com/ImperialCollegeLondon/FFTHM.git
OPM=~/opm
FFTHM=$PWD/FFTHM
PKG=$FFTHM/release-2025.10      # or $FFTHM/master-2027.04-pre
```

### 1. Apply the changes

With git (recommended):

```bash
cd $OPM/opm-common     && git checkout -b sphyst-spiteri-hysteresis && git apply $PKG/opm-common_SPHYST.patch
cd $OPM/opm-simulators && git checkout -b sphyst-spiteri-hysteresis && git apply $PKG/opm-simulators_SPHYST.patch
```

`git status --short` should then list 5 modified and 2 new files in opm-common, and
3 modified and 1 new file in opm-simulators.

Without git, copy the complete files over an unmodified source tree of the same version:

```bash
cp -r $PKG/files/opm-common/.     $OPM/opm-common/
cp -r $PKG/files/opm-simulators/. $OPM/opm-simulators/
```

### 2. Build

opm-common must be built first, because it generates the keyword parser and contains the
hysteresis headers. opm-grid has no changes but must be built against the same opm-common.

```bash
cd $OPM/opm-common && mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release && cmake --build . -j4

cd $OPM/opm-grid && mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -Dopm-common_DIR=$OPM/opm-common/build
cmake --build . -j4

cd $OPM/opm-simulators && mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -Dopm-common_DIR=$OPM/opm-common/build \
         -Dopm-grid_DIR=$OPM/opm-grid/build
cmake --build . --target flow -j4
```

To install system-wide instead, run `sudo cmake --install .` in each build folder, in the
same order.

### 3. Check

```bash
FLOW=$OPM/opm-simulators/build/bin/flow
grep -a -c "SPHYST: AlphaSP" $FLOW               # 1 or more
grep -a -c "Spiteri (SPHYST) Hysteresis" $FLOW   # 1 or more
```

## Usage

```
RUNSPEC
SATOPTS
  HYSTER /

PROPS
EHYSTR
   0.1  10  1  0  KR /

SPHYST
-- AlphaSP  BetaSP  GammaSP  ShiftSP  REMOB_FAC
   0.8697   0.5047  -0.1     0        1.0 /
```

| Item | Name | Range | Default |
|---|---|---|---|
| 1 | AlphaSP | 0 to 1 | 0 |
| 2 | BetaSP | ≥ 0 | 0 |
| 3 | GammaSP | −2 to 3 | 0 |
| 4 | ShiftSP | 0 (Spiteri) or Land C > 0 (Carlson), up to 1000 | 0 |
| 5 | REMOB_FAC | > 0, typically 1 to 1.5 | 1 |

At start-up, flow writes the values read to the terminal and the `.PRT` file, for example:

```
SPHYST: AlphaSP = 0.8697, BetaSP = 0.5047, GammaSP = -0.1, ShiftSP = 0, REMOB_FAC = 1 (effective BetaSP = 0.5047)
```

The full keyword description and model equations are in the [SPHYST keyword reference](SPHYST_Keyword_Reference.pdf).

## Examples

`examples/` contains the PUNQ-S3 underground hydrogen storage model used in the paper:

| Deck | Wettability | AlphaSP | BetaSP | GammaSP |
|---|---|---|---|---|
| `SPITERI_WATER_WET.DATA` | Water-wet (θ = 20°) | 0.8697 | 0.5047 | −0.1 |
| `SPITERI_MIXED_WET.DATA` | Mixed-wet (θ = 100°) | 0.8009 | 0.9597 | 2.0 |

Both use REMOB_FAC = 1 and include `PUNQS3_Refined_Grid_Props.GRDECL`. To run one:

```bash
cd "$FFTHM/examples"
mpirun -np 4 $FLOW SPITERI_WATER_WET.DATA
```

## Notes

- Intended and tested for two-phase gas–water and oil–water systems; three-phase runs are not supported.
- SPHYST values are global, held in static storage, so every saturation region uses the same parameters.

## Contact

Ibrahim A. Alobaidan, Imperial College London: ibrahim.alobaidan21@imperial.ac.uk

## Licences

**OPM source and patches** — The FFTHM update of 14 December 2026 modifies
`opm-common` and `opm-simulators` to implement SPHYST and gas remobilization.
The [modified files](#modified-files) and patches in `release-2025.10/` and
`master-2027.04-pre/` are distributed together under the
[GNU General Public License v3 or later](COPYING) (`GPL-3.0-or-later`).
Individual upstream notices remain in effect, including the GPL v2 or later
notices in the hysteresis headers.

**Supporting material** — The separate FFTHM documentation, workflow figure and
example inputs are covered by the [MIT licence](LICENSE), subject to any
third-party rights. The MIT licence does not cover the OPM implementation.
