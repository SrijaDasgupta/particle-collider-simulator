# Particle collider simulator

A single-page proton–proton collider simulator at √s = 13 TeV.

**Live:** https://srijadasgupta.github.io/particle-collider-simulator/

Or open `index.html` in a browser — no build step, no dependencies.

![Event display](screenshot.png)

## What it does

- **Event display** — transverse (x–y), longitudinal (ρ–z), η–φ lego and luminous-region vertex views of a general-purpose detector, with pile-up overlaid from the machine luminosity.
- **Physics processes** — Z → ee/μμ, W → eν/μν, tt̄, H → γγ, H → ZZ* → 4ℓ, dijets and minimum bias, weighted by measured 13 TeV cross sections (ATLAS, TOTEM, LHC Higgs WG; sources listed on the page).
- **Detector model** — Delphes-style fast simulation: 2 T solenoid with helical tracks and silicon hits, EM and hadronic calorimeter towers with realistic resolutions, muon spectrometer, isolation, anti-kt R = 0.4 jets with ρ·A pile-up subtraction, b-tagging, missing ET.
- **Beamline** — LHC-style ring with Run 2, Run 3 and design presets: luminosity, pile-up, dipole field, rigidity, stored energy, synchrotron radiation, thick-lens FODO beta functions and the crossing beams at the interaction point.
- **Relativistic kinematics** — single-particle calculator (γ, β, rapidity, Bρ, decay length, synchrotron loss) and two-beam √s / fixed-target equivalent.
- **Mass spectrum** — generate thousands of events and fit the reconstructed resonance peak.

## Validation

| Quantity | Simulator | LHC |
| --- | --- | --- |
| 2018 peak luminosity | 2.0 × 10³⁴ cm⁻²s⁻¹ | ≈ 2.1 × 10³⁴ |
| Pile-up ⟨μ⟩ | 55 | ≈ 55–60 |
| Arc β range | 32–181 m | 30–177 m |
| SR loss per turn at 7 TeV | 6.7 keV | 6.7 keV |
| Z peak (reconstructed) | 91.2 GeV | 91.19 GeV |

## Limitations

Event generation is a simplified Monte Carlo: masses, widths, decay kinematics, rates and detector resolutions are realistic, but QCD radiation is modelled crudely. Backgrounds under the peaks are not generated, the dijet cross section is an order-of-magnitude estimate, and cross sections stay at 13 TeV when the beam energy is changed.

## License

MIT. See [LICENSE](LICENSE).
