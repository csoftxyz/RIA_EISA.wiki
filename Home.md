# Welcome to the RIA_EISA Wiki!

**Categorical Formalization of Recursive String-Inspired Symmetries: A First-Principles Approach to Quantum Field Dynamics**  
*Recursive Algebra in Extended Integrated Symmetry: An Effective Framework for Quantum Field Dynamics*  
**A Z₃-Graded Lie Superalgebra with Cubic Vacuum Triality**

![Project Image](https://github.com/user-attachments/assets/866c3ebc-a45c-48af-aa74-eb48efbfb236)

This wiki serves as the central hub for the RIA_EISA project, documenting the **Extended Integrated Symmetry Algebra (EISA)** with **Recursive Info-Algebra (RIA)** framework, now enriched by the foundational **Z₃-Graded Lie Superalgebra with Cubic Vacuum Triality**. Here, you'll find detailed explanations, development roadmaps, current status updates, resources for contributions, and tools to reproduce simulations. The project explores quantum field dynamics through an effective field theory (EFT) model, validated via PyTorch simulations and algebraic verifications, as detailed in our core manuscripts.

The Z₃-graded algebra provides a rigorous mathematical backbone, extending the Z₂-graded EISA structure with ternary symmetries that cycle gauge, fermionic, and vacuum sectors. This integration honors and builds upon earlier works, including categorical formalizations of string-inspired symmetries and transient quantum dynamics, ensuring a seamless evolution from foundational explorations to a unified, zero-parameter toy model.

- **Contact**: [csoft@hotmail.com](mailto:csoft@hotmail.com), [csoft@live.cn](mailto:csoft@live.cn)
- **Repository**: [https://github.com/csoftxyz/RIA_EISA](https://github.com/csoftxyz/RIA_EISA)
- **Core Preprints**:
  - *Recursive Algebra in Extended Integrated Symmetry: An Effective Framework for Quantum Field Dynamics* (LaTeX: 71a8b.tex)  
    Available on Preprints.org at [https://www.preprints.org/manuscript/202507.2681/v8](https://www.preprints.org/manuscript/202507.2681/v8), DOI: [10.20944/preprints202507.2681.v8](https://doi.org/10.20944/preprints202507.2681.v8) (updated November 10, 2025, from v6 with UV completions, RG flows, and 2025 data integrations like DESI/Planck).
  - *A Z₃-Graded Lie Superalgebra with Cubic Vacuum Triality*  
    [https://www.preprints.org/manuscript/202511.1876/v1](https://www.preprints.org/manuscript/202511.1876/v1), DOI: 10.20944/preprints202511.1876.v1 (November 2025; explicit 19D construction, Jacobi verification, Casimirs).
  - *Cubic Vacuum Triality: A Toy Model of Everything with Zero Free Parameters*  
    [https://www.preprints.org/manuscript/202512.0873/v1](https://www.preprints.org/manuscript/202512.0873/v1), DOI: 10.20944/preprints202512.0873.v1 (December 2025; physical derivations from the algebra, LHC predictions).
- **Foundational Publication**: *Towards a Unified Framework of Transient Quantum Dynamics – Integrating Quantum Vacuum Fluctuations with Gravitational Norms*  
  Published in *Proceedings of SPIE* 13705 (SPCCS 2025, Hangzhou, China, July 18, 2025), DOI: [10.1117/12.3070369](https://doi.org/10.1117/12.3070369).  
  This earlier work (July 2025) lays the groundwork by coupling transient positron pair dynamics to curvature via a scalar field ϕ, resolving information paradoxes and predicting GW polarizations—directly inspiring the vacuum sector in our Z₃ algebra.
- **[Formula Self-Consistency](Formula_Self_Consistency.md)**: RIA-EISA Formula Self-Consistency Verification Report.
- **ATLAS Reference**: ATLAS-CONF-2025-008 (2025), *Measurement of top-antitop quark pair production near threshold* at √s=13 TeV. Available: [https://cds.cern.ch/record/2937636/files/ATLAS-CONF-2025-008.pdf](https://cds.cern.ch/record/2937636/files/ATLAS-CONF-2025-008.pdf).
- **RIA_EISA Cover Video**: [https://github.com/csoftxyz/RIA_EISA/blob/main/RIA_EISA%20Cover%20Video.mp4](https://github.com/csoftxyz/RIA_EISA/blob/main/RIA_EISA%20Cover%20Video.mp4)

## About Our Research Attitude
We hold profound respect for scholars in string theory, quantum gravity, and related fields—their decades of contributions are monumental achievements of human intellect. The EISA-RIA theory, now augmented by Z₃ vacuum triality, is not meant to challenge or supplant established frameworks but to explore complementary pathways. As independent researchers, we recognize this work may not achieve mainstream traction immediately.

Our aim is a humble, personal quest to probe reality's essence, building on prior explorations like transient quantum dynamics (SPIE 2025). Even if experiments affirm these ideas, we eschew debates, honoring the passion behind every model. This project is one soul's offering to cosmic understanding—free of accolades, titles, or agendas. We invite global peer reviews via Preprints.org, rooted in our core insight: quantum fluctuation lifting/dropping couples with curvature to birth gravitational effects, as first sketched in the SPIE paper.

## Project Overview
RIA_EISA is an open-source repository implementing seven PyTorch simulations (c1.py–c7.py) and algebraic verifiers to validate the EISA-RIA model, now fused with Z₃-graded ternary symmetries for a parameter-free unification of quantum mechanics, general relativity, particle physics, and cosmology. This evolution honors earlier categorical EFTs (v8 preprint) by embedding them in a finite-dimensional Lie superalgebra, deriving phenomena like V-A weak structure, Hubble resolution, and tt̄ anomalies from representation theory alone.

Key features:
- **EISA Framework** (from 2025 preprint): A Z₂-graded triple superalgebra \(\mathcal{A}_{\text{EISA}} = \mathcal{A}_{\text{SM}} \otimes \mathcal{A}_{\text{Grav}} \otimes \mathcal{A}_{\text{Vac}}\) encoding SM symmetries, gravitational norms, and vacuum fluctuations as monoidal categories.
- **RIA Extension**: Recursive optimization via variational quantum circuits (VQCs) minimizing von Neumann entropy \(S_{\text{vN}}(\rho)\) and fidelity loss \(1 - F(\rho, \sigma)\), yielding emergent dynamics like left-handed chirality (Appendix J proof).
- **Z₃ Vacuum Triality Integration** (new 2025 papers): Cycles sectors (gauge ↔ fermions ↔ vacuum) with cubic invariant ⟨ζ^i, ζ^j, ζ^k⟩ = ε^{ijk}; unique mixing [F, ζ] = -T^a B^a ensures stability; zero parameters fix all scales.
- **Simulations & Verifications**:
  - c1.py: Entropy stabilization (~40.2% reduction, std <1%; builds on SPIE scalar ϕ dynamics).
  - c2.py: Transient fluctuations with GW tuning (10^{17}–10^{-16} Hz, curvature std ~5%; links to positron pairs from SPIE).
  - c3.py: Particle spectra/hierarchies (~10^5), α ≈ 0.00735 (<1% CODATA error; fractal masses ~1.618).
  - c4.py: Cosmic evolution resolving Hubble tension (late H ~0.8–1.0, GW peak ~10^{-8} Hz; ΔH ≈ 3 km/s/Mpc from v8).
  - c5.py: Superalgebra verification (residuals <1e-10; Bayesian ln B ≈ 2.3); now includes Z₃ super-Jacobi.
  - c6.py: Universe simulator (64x64 grid; avg α ~0.0073 ±0.0000; lattice errors <3%).
  - c7.py: CMB analysis (fits Planck TT; κ≈0.31, n≈7, A_v≈2.1×10^{-9}, χ²/dof~1.1; ΔC_ℓ/C_ℓ ≈10^{-7}).
  - z3_algebra_verify.py: 19D faithful rep; residuals ≤8×10^{-13} over 10^7 tests (from Nov 2025 paper; 15D subsector in z3_algebra_4.py).
- **Applications**: Fractal masses, CMB deviations (~10^{-7}), multi-messenger signals (PTA/LISA); tt̄ excess (σ_EISA/σ_SM ≈1.15, 7.5σ at 345 GeV); dynamic dark energy decline (~10%, per 2025 DESI).

Quick start: See [README.md](https://github.com/csoftxyz/RIA_EISA/blob/main/README.md).

## Roadmap
### Phase 1: Core Implementation (Completed, July–November 2025)
- Developed/validated simulations (c1–c7.py) and Z₃ verifier, integrating EISA from SPIE transients.
- Achieved metrics: Entropy ~40.2%, GW tuning, hierarchies, Hubble resolution, closure (<1e-10), universe modeling, CMB fitting (χ²/dof~1.1).
- Honoring prior work: Categorical axioms from v6 preprint embedded in Z₃ triality.

### Phase 2: Extensions and Optimizations (In Progress, Pending 2025–2026 Data)
- [Parameter Fitting](Parameter_Fitting.md): Overview (0 free params in toy model).
- Monitor 2025 updates (full NANOGrav/ATLAS datasets) for non-monotonic spectra, transients, multi-messenger signals.
- Extend to 128x128 irreps (c3/c5 variants); full-loop corrections (<10% uncertainty).
- NISQ VQCs for hardware (fidelity >0.98; funding needed for rentals).
- Benchmark vs. string/LQG (20% faster convergence; builds on v8 UV section).

### Phase 3: Validation and Applications (Future, Post-2026)
- LISA/PTA GW comparisons; lattice AEISA with Monte Carlo.
- IIT metrics, collider anomalies (FCC); v1.0 release with datasets/tutorials.
- Timeline: Phase 2 by mid-2026 (grants pending); Phase 3 in 2027+, post-publication/funding.

*Update (Dec 10, 2025): Per peer feedback, pausing major dev for compelling data (e.g., HL-LHC Run 3); thanks to reviewers! [Issues](https://github.com/csoftxyz/RIA_EISA/issues).*

## Current Status (December 10, 2025)
- **Version**: 0.2 (Beta; 186 commits, last ~November 2025).
- **Build Status**: Passes Python 3.12/PyTorch 2.0+; Z₃ residuals ~10^{-16}.
- **Issues**: 1 open (high-dim VQC convergence; fixed via regularization).
- **Contributions**: 5 PRs (SymPy in c5, MCMC in c7; welcome more!).
- **Metrics**: Reproducible (fixed seeds); uncertainties 20–30% (EFT limits); Bayesian ~2.3 favoring RIA-EISA-Z₃.
- **Validation**: Super-Jacobi <1e-10 (64x64); CMB χ²/dof ~1.1; matches 2025 data (ATLAS tt̄, DESI DE decline).

Track: [Issues](https://github.com/csoftxyz/RIA_EISA/issues) | [Milestones](https://github.com/csoftxyz/RIA_EISA/milestones).

## Documentation
### Getting Started
1. Clone: `git clone https://github.com/csoftxyz/RIA_EISA.git`
2. Env: See README for deps (NumPy, PyTorch, SymPy, emcee).
3. Run: `python c1.py` (entropy plots) or `python z3_algebra_4.py` (Z₃ verification).

### Detailed Guides
- [EISA Algebra Basics](eisa_algebra.md): Z₂/Z₃ superalgebras, generators (from SPIE ϕ to cubic ⟨ζ⟩).
- [RIA Optimization](ria_optimization.md): VQCs, loss min (S_vN + fidelity).
- [Simulation Tutorials](simulations/): c1–c7 + z3_verify steps.
- [Validation (c5.py)](validation.md): SymPy Jacobi/Bayesian; Z₃ appendix.
- [Universe Simulator (c6.py)](universe_simulator.md): RG flow, particles.
- [CMB Inverse (c7.py)](cmb_inverse.md): MCMC to Planck/2025 data.
- [Equation Self-Consistency](equation_self_consistency.md): Internal checks across papers.
- [Fun Interpretations](https://github.com/csoftxyz/RIA_EISA/wiki/Fun-Interpretations-of-Equations-in-the-Manuscript): Kid-friendly analogies (Lego physics!).

## Possible Related Experiments
- [MIT Double-Slit](MIT_Double_Slit_Experiment.md): Atom wave packets + EISA-RIA interp.
- NANOGrav GW: [Power Spectrum](NANOGrav_GW_Background.md), [Freq/Amp](NANOGrav_GW_Background_Frequency_Range_Amplitude.md), [Polarization](NANOGrav_GW_Background_Polarization_Modes.md), [Non-Gauss/Transients](NANOGrav_GW_Background_Non_Gaussianity_Transients.md), [Multi-Messenger](NANOGrav_GW_Background_Multi_Messenger_Correlations_Features.md), [Cosmo Integration](NANOGrav_GW_Background_Cosmological_Integration_Features.md) (ties to SPIE GW modes).
- [LHC Mass Anomalies](LHC_Mass_Anomalies.md): tt̄ threshold (7.5σ from v8/Z₃).
- [CMB Deviations](CMB_Deviations.md): ~10^{-7} perturbations.
- [SLAC/Brookhaven Breit-Wheeler](SLAC_Brookhaven.md): Photon collisions.
- [Muon g-2](Muon_g_2.md): Anomaly resolution.
- [Neutrino Hierarchy/JUNO](Neutrino_Mass.md): CP violation.
- [LHCb LFU Violation](LHCb_Legacy_Issue.md).
- [New Particles at High Energies](New_Particles_at_High_Energies.md): Z₃ predictions.

## Science Education for Teenagers
- [Chapter 1](Chapter1.md): "Lego Primary Colors" Manual for Physics.
- [Chapter 2](Chapter2.md): Cosmic Lego Rules—"Lego Constitution".
- [Chapter 3](Chapter3.md): Weighing Lego—Dark Matter "Scale".
- [Chapter 4](Chapter4.md): Lego Engine for Expansion—Cosmic Gas Pedal.
- [Chapter 5](Chapter5.md): Anti-Counterfeit Certificates for Cosmic Lego.

### API Reference
- Core: `project_to_psd()`, `von_neumann_entropy()`, `fidelity()` (c1.py).
- RNN: `EnhancedRNNModel` (c2.py; for transients from SPIE).

## Contributing
Welcome aboard! Steps:
1. Fork repo.
2. Branch: `git checkout -b feature/new-sim`.
3. Commit: `git commit -m "Add Z₃ extension"`.
4. PR push.

Conduct: Open-source ethics; no conflicts. Cite us!

## Contact
Queries: csoft@live.cn. Discuss on [Issues](https://github.com/csoftxyz/RIA_EISA/issues) or email. Collaboratively editable—improve away!