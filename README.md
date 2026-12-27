# CMS Dimuon Analysis: J/psi and Z Boson Masses from Open Data

Analysis of the dimuon invariant mass spectrum using real proton-proton collision data recorded by the CMS experiment at the LHC and released on the CERN Open Data Portal.

## Overview

The project reconstructs the invariant mass of muon pairs, identifies the known resonances in the spectrum, and measures the J/psi and Z boson masses with statistical and systematic uncertainties.

**Data:** CERN Open Data Portal, record 545 (`Dimuon_DoubleMu.csv`), a simplified CSV derived from the CMS 2011 DoubleMu primary dataset. 100,000 events, each with two muons (energy, momentum, pT, eta, phi, charge) and the pair's invariant mass.

## Method

1. Recomputed the invariant mass from the muon four vectors, M^2 = (E1 + E2)^2 - |p1 + p2|^2, and compared it with the stored value.
2. Plotted the full spectrum on logarithmic axes and marked the known resonances.
3. **J/psi:** fitted a Crystal Ball signal (Gaussian core with a low-mass radiative tail) plus a linear background in the range 2.6 to 3.6 GeV.
4. **Z boson:** fitted a Voigt profile (natural width fixed to the known value 2.495 GeV, detector resolution free) plus an exponential background in the range 60 to 120 GeV.
5. **Systematic uncertainty:** repeated each fit with different fit ranges, bin counts, signal shapes and background shapes. Half of the spread of the fitted masses is quoted as the systematic uncertainty.

## Results

| Particle | Fitted mass (GeV) | Stat. | Syst. | PDG value (GeV) | Fit - PDG (GeV) |
|---|---:|---:|---:|---:|---:|
| J/psi | 3.0939 | 0.0005 | 0.0006 | 3.0969 | -0.0030 (-0.10%) |
| Z | 90.745 | 0.038 | 0.032 | 91.1876 | -0.443 (-0.49%) |

![Dimuon spectrum](dimuon_spectrum.png)
![J/psi fit](jpsi_fit.png)
![Z fit](z_fit.png)

## Discussion

- The spectrum shows the phi, J/psi, psi(2S), Upsilon(1S) and Z resonances. The broad hump between about 10 and 30 GeV is not a particle: it is shaped by the trigger thresholds and acceptance of the DoubleMu dataset.
- The fitted masses are stable under the variations of fit range, binning, signal shape and background shape that I tested (for the Z, 90.76 to 90.78 GeV across variants), so the choice of fit procedure does not explain the offset.
- Both masses lie below the PDG values, by different fractions (0.10% and 0.49%). A single global momentum scale error would shift both by the same fraction, so it does not fully explain the result.
- Effects that this analysis does **not** correct for, and which may contribute: the muon momentum calibration of this simplified dataset (possibly depending on pT or eta), energy lost to final state photon radiation, and distortion of the true Z line shape by the continuum and parton luminosities. The quoted systematic uncertainty only covers the fit choices listed above, so the true uncertainty is larger.
- **Dependence on detector region.** I repeated the fits separately for events with both muons in the central region (|eta| < 0.9) and events with at least one more forward muon. This check uses the simpler Gaussian + linear model for the J/psi, so its "all events" J/psi value (3.0929 GeV) differs slightly from the Crystal Ball result above.

  | Region | Events | J/psi (GeV) | J/psi offset | Z (GeV) | Z offset |
  |---|---:|---:|---:|---:|---:|
  | All events | 100,000 | 3.0929 +/- 0.0004 | -0.128% | 90.745 +/- 0.038 | -0.486% |
  | Both muons \|eta\| < 0.9 | 28,823 | 3.0937 +/- 0.0005 | -0.103% | 90.795 +/- 0.073 | -0.430% |
  | At least one \|eta\| >= 0.9 | 71,177 | 3.0920 +/- 0.0007 | -0.159% | 90.723 +/- 0.044 | -0.510% |

  The offset has the same sign in both regions. For the Z, the central and forward masses agree within their statistical uncertainties (difference 0.07 +/- 0.09 GeV). For the J/psi, the central value is 1.7 MeV closer to the PDG value, a difference of about 2 statistical standard deviations, which is marginal. The offset is therefore not confined to one part of the detector, and the data do not show a clear dependence on pseudorapidity. Statistical uncertainties only; I did not investigate the cause further.

## Files

| File | Description |
|---|---|
| `CMS_Dimuon_Analysis_v3.ipynb` | Full analysis notebook (run in Google Colab) |
| `dimuon_spectrum.png`, `jpsi_fit.png`, `z_fit.png` | Output plots |
| `dimuon_results.csv` | Results table |

## How to run
Open the notebook in Google Colab and run all cells. The data are downloaded automatically from the CERN Open Data Portal.

## Limitations and future work
- Apply muon momentum scale corrections and study the offset as a function of pT and eta.
- Model final state radiation explicitly.
- Fit the Upsilon(1S, 2S, 3S) states.
- Use the full precision reconstructed data rather than the simplified CSV.

## Data citation and license
Data: CMS Collaboration, CERN Open Data Portal, record 545 (released under CC0). Neither CMS nor CERN endorses this analysis.

## Author
Hadia Nadeem
