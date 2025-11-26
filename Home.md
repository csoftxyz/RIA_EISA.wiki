# Welcome to the RIA_EISA Wiki!
Categorical Formalization of Recursive String-Inspired
Symmetries: A First-Principles Approach to Quantum Field
Dynamics & Recursive Algebra in Extended Integrated Symmetry: An Effective Framework for Quantum Field Dynamics & A Z3-Graded Lie Superalgebra with Cubic Vacuum Triality
![Image](https://github.com/user-attachments/assets/866c3ebc-a45c-48af-aa74-eb48efbfb236)
This wiki serves as the central hub for the RIA_EISA project, documenting the **Extended Integrated Symmetry Algebra (EISA)** with **Recursive Info-Algebra (RIA)** framework. Here, you will find detailed explanations, development roadmaps, current status updates, and resources to contribute to or reproduce our simulations. The project explores quantum field dynamics through an effective field theory (EFT) model, validated via PyTorch simulations, as detailed in the manuscript *"Recursive Algebra in Extended Integrated Symmetry: An Effective Framework for Quantum Field Dynamics"* (LaTeX source: 71a8b.tex).
- **Contact**: [csoft@hotmail.com](mailto:csoft@hotmail.com), [csoft@live.cn](mailto:csoft@live.cn)
- **Repository**: [https://github.com/csoftxyz/RIA_EISA](https://github.com/csoftxyz/RIA_EISA)
- **Preprint**: Available on Preprints.org at [https://www.preprints.org/manuscript/202507.2681/v8](https://www.preprints.org/manuscript/202507.2681/v8), DOI: [10.20944/preprints202507.2681.v8](https://doi.org/10.20944/preprints202507.2681.v8) (updated September 4, 2025, with expansions from v6).[https://www.preprints.org/manuscript/202511.1876/v1](https://www.preprints.org/manuscript/202511.1876/v1)
- **Related Publication**: A related paper on transient quantum dynamics is published in *Proceedings of SPIE*: [Towards a Unified Framework of Transient Quantum Dynamics – Integrating Quantum Vacuum Fluctuations with Gravitational Norms](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13705/1370524/Towards-a-unified-framework-of-transient-quantum-dynamics--integrating/10.1117/12.3070369.short)
- [Formula Self-Consistency ](Formula_Self_Consistency.md): RIA-EISA Formula Self-Consistency Verification Report .
* ATLAS data. (2025). Measurement of top-antitop quark pair production near threshold in pp collisions at √s = 13 TeV with the ATLAS detector. ATLAS-CONF-2025-008. Available at: https://cds.cern.ch/record/2937636/files/ATLAS-CONF-2025-008.pdf.
* RIA_EISA CoverVideo: https://github.com/csoftxyz/RIA_EISA/blob/main/RIA_EISA%20Cover%20Video.mp4
## About My Research Attitude
I hold great respect for scholars in string theory, quantum gravity, and related fields. Their decades-long contributions represent invaluable achievements of human intellect. The EISA-RIA theory is not intended to challenge or replace existing frameworks. As an independent researcher, I understand that this work may not gain mainstream acceptance.
My goal is to explore the essence of reality through a personal lens. Even if future experiments fully support EISA-RIA, I have no interest in academic debates, as I deeply respect the dedication of all scholars to their models. This project is a humble pursuit of truth, independent of awards, positions, or recognition. It is simply one individual’s contribution to understanding the cosmos.
We warmly welcome reviews and feedback from global peers via the Preprints.org platform. Our core idea—that quantum fluctuation lifting/dropping dynamics couple with curvature to generate gravitational effects—originates from prior research and is further explored in the SPIE publication.
## Project Overview
RIA_EISA is an open-source repository implementing seven PyTorch simulations to validate the EISA-RIA model for unifying quantum mechanics and general relativity aspects. Key features:
- **EISA Framework**: A \(\mathbb{Z}_2\)-graded triple superalgebra encoding Standard Model symmetries, gravitational norms, and vacuum fluctuations.
- **RIA Extension**: Recursive optimization using variational quantum circuits (VQCs) to minimize entropy and fidelity losses, enabling emergent dynamics.
- **Simulations**:
  - c1.py: Entropy stabilization (average reduction ~40.2%, std <1% across runs).
  - c2.py: Transient fluctuations with tuned GW frequencies (10^{17} to 10^{-16} Hz, curvature std ~5%).
  - c3.py: Particle spectra and hierarchies (~10^5), constants like α ≈0.00735 (<1% CODATA error).
  - c4.py: Cosmic evolution resolving Hubble tension (late H ~0.8-1.0, GW peak ~10^{-8} Hz).
  - c5.py: Superalgebra verification (residuals <1e-10) and Bayesian analysis (~2.3 factor).
  - c6.py: Universe simulator on 64x64 grid (avg α ~0.0073 ±0.0000, <1% CODATA).
  - c7.py: CMB power spectrum analysis (fits Planck TT, κ≈0.31, n≈7, A_v≈2.1×10^{-9}, χ²/dof~1.1).
  - z3_algebra_verify.py The full set of graded Jacobi identities is verified analytically in low dimensions and numerically in a faithful 19-dimensional matrix representation, with residuals ≤ 8 × 10−13 over 107 random tests.
- **Applications**: Predicts observables like fractal masses (~1.618), CMB deviations (~10^{-7}), and multi-messenger signals for PTA/LISA.
For quick start, see the [README.md](https://github.com/csoftxyz/RIA_EISA/blob/main/README.md) in the main repository.
# Roadmap

## Phase 1: Core Implementation (Completed)

* Develop and validate seven PyTorch simulations (c1.py to c7.py).
* Integrate EISA generators and RIA recursion.
* Achieve key metrics: entropy reduction ~40.2%, GW tuning, mass hierarchies, Hubble resolution, algebraic closure, universe modeling, and CMB inverse fitting.

## Phase 2: Extensions and Optimizations (In Progress, Pending Experimental Data)
* [Parameter Fitting in the EISA-RIA Framework](Parameter_Fitting.md): Overview of Parameter Fitting.
* "If the 2025 update (e.g., the full-year dataset) reveals these 3+ features (non-monotonic spectrum + transients + multi-messenger signals), our model would gain support. We continue monitoring arXiv for NANOGrav publications!"
* Extend to 128x128 matrices for higher irreps (implemented in c3.py, c5.py variants).
* Incorporate full-loop corrections to reduce uncertainties below 10%.
* Add NISQ VQC implementations for real quantum hardware testing (fidelity >0.98), noting high computational costs for VQC rentals which may require additional funding.
* Benchmark against string theory/LQG simulations (target 20% faster convergence).

## Phase 3: Validation and Applications (Future)

* Compare predictions with LISA/PTA data for GW validation.
* Collaborate on lattice AEISA with Monte Carlo renormalization.
* Explore IIT emergent metrics and collider anomalies (FCC integration).
* Release v1.0 with open-source datasets and tutorials. 

Timeline: Phase 2 target completion by ????, subject to securing university grants and computational resources for VQC costs; Phase 3 initiation in ???? or later, contingent on successful publication outcomes and funding availability. We encourage community contributions to accelerate progress!

Based on peer feedback, temporarily terminate this project, waiting for reasonable experimental data to continue, thank the reviewers for their efforts.(https://github.com/csoftxyz/RIA_EISA/issues).*
## Current Status
- **Version**: 0.2 (Beta release).
- **Last Update**: August 18, 2025.
- **Build Status**: All simulations pass tests on Python 3.12 with PyTorch 2.0+.
- **Issues**: 1 open (minor: optimization convergence in high-dim VQCs; fixed via stronger regularization).
- **Contributions**: 5 PRs merged (e.g., SymPy verification in c5.py, MCMC in c7.py).
- **Metrics**: Simulations reproducible with fixed seeds; uncertainties ~20-30% as per EFT limits.
- **Validation**: Super-Jacobi residuals <1e-10 (64x64); Bayesian evidence ~2.3 favoring RIA (see Figures 8 in manuscript); CMB χ²/dof ~1.1.
Track progress via [Issues](https://github.com/csoftxyz/RIA_EISA/issues) and [Milestones](https://github.com/csoftxyz/RIA_EISA/milestones).
## Documentation
### Getting Started
1. Clone the repo: `git clone https://github.com/csoftxyz/RIA_EISA.git`
2. Set up environment: See README.md for dependencies.
3. Run a simulation: `python c1.py` (outputs entropy/fidelity plots).
## Detailed Guides
- [EISA Algebra Basics](eisa_algebra.md): Explains superalgebra structure and generators.
- [RIA Optimization](ria_optimization.md): VQC setup and loss minimization.
- [Simulation Tutorials](simulations/): Step-by-step for each script (c1.py to c7.py).
- [Validation Code (c5.py)](validation.md): SymPy for Super-Jacobi and Bayesian analysis.
- [Universe Simulator (c6.py)](universe_simulator.md): Grid-based RG flow and particle generation.
- [CMB Inverse Analysis (c7.py)](cmb_inverse.md): MCMC fitting to Planck data.
- [Equation Self-Consistency in the Manuscript](equation_self_consistency.md): Overview of how equations in the manuscript are internally consistent.
- [Fun Interpretations of Equations in the Manuscript](https://github.com/csoftxyz/RIA_EISA/wiki/Fun-Interpretations-of-Equations-in-the-Manuscript): Offers playful and accessible explanations of the equations in the manuscript, designed to engage young learners with colorful analogies and examples.
## Possible Related Experiments
- [MIT Double-Slit Experiment](MIT_Double_Slit_Experiment.md): MIT Double-Slit Experiment with Single-Atom Wave Packets and EISA-RIA Interpretation.
- [NANOGrav GW Background](NANOGrav_GW_Background.md): NANOGrav GW Background Power Spectrum Features and EISA-RIA Interpretation.
- [NANOGrav GW Background Frequency Range & Amplitude](NANOGrav_GW_Background_Frequency_Range_Amplitude.md): NANOGrav GW Background Frequency Range & Amplitude Features and EISA-RIA Interpretation.
- [NANOGrav GW Background Polarization Modes](NANOGrav_GW_Background_Polarization_Modes.md): NANOGrav GW Background Polarization Modes Features and EISA-RIA Interpretation.
- [NANOGrav GW Background Non-Gaussianity & Transients](NANOGrav_GW_Background_Non_Gaussianity_Transients.md): NANOGrav GW Background Non-Gaussianity & Transients Features and EISA-RIA Interpretation.
- [NANOGrav GW Background Multi-Messenger Correlations Features](NANOGrav_GW_Background_Multi_Messenger_Correlations_Features.md): NANOGrav GW Background Multi-Messenger Correlations Features and EISA-RIA Interpretation.
- [NANOGrav GW Background Cosmological Integration Features](NANOGrav_GW_Background_Cosmological_Integration_Features.md): NANOGrav GW Background Cosmological Integration Features and EISA-RIA Interpretation.
- [LHC Mass Anomalies](LHC_Mass_Anomalies.md): LHC Mass Anomalies and EISA-RIA Interpretation.
- [CMB Deviations](CMB_Deviations.md): CMB Deviations and EISA-RIA Interpretation.
- [SLAC/Brookhaven Breit-Wheeler Experiment with Photon-Photon Collisions](SLAC_Brookhaven.md): SLAC/Brookhaven Breit-Wheeler Experiment with Photon-Photon Collisions and EISA-RIA Interpretation.
- [Muon g-2 Experiment with Anomaly Resolution ](Muon_g_2.md): Muon g-2 Experiment with Anomaly Resolution and EISA-RIA Interpretation.
- [Neutrino Mass Hierarchy and CP Violation with JUNO Prospects ](Neutrino_Mass.md): Neutrino Mass Hierarchy and CP Violation with JUNO Prospects and EISA-RIA Interpretation.
- [Lepton Flavor Universality Violation (LHCb Legacy Issue) ](LHCb_Legacy_Issue.md): Lepton Flavor Universality Violation (LHCb Legacy Issue) and EISA-RIA Interpretation.
- [EISA-RIA Predictions for New Particles at High Energies](New_Particles_at_High_Energies.md): EISA-RIA Predictions for New Particles at High Energies.
## Science Education for Teenagers
- [Chapter 1 ](Chapter1.md): The "Lego Primary Colors" Manual for Physics
- [Chapter 2 ](Chapter2.md): Setting Rules for Cosmic Lego—Physics’ "Lego Constitution"
- [Chapter 3 ](Chapter3.md): Weighing Cosmic Lego—Predicting Dark Matter with the "Lego Scale"
- [Chapter 4 ](Chapter4.md): The Lego Engine of an Expanding Universe—Stepping on the Gas for Cosmic Acceleration
- [Chapter 5 ](Chapter5.md): Final Appendix: Issuing "Anti-Counterfeit Certificates" for Cosmic Lego
### API Reference
- Core functions: `project_to_psd()`, `von_neumann_entropy()`, `fidelity()` from c1.py.
- RNN model: `EnhancedRNNModel` from c2.py.
## Contributing
We welcome contributions! Follow these steps:
1. Fork the repo.
2. Create a branch: `git checkout -b feature/new-sim`.
3. Commit changes: `git commit -m "Add higher-dim extension"`.
4. Push and open a PR.
Code of Conduct: Adhere to open-source ethics; no conflicts of interest.
## Contact
For queries: csoft@hotmail.com.
Join discussions on [Issues](https://github.com/csoftxyz/RIA_EISA/issues) or email authors.
This wiki is collaboratively editable—help improve it!