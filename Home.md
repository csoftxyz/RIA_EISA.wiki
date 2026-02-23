# RIA-EISA Project Wiki Home
Welcome to the **RIA-EISA Simulation Repository** — a comprehensive resource for the **Z₃-Graded Lie Superalgebra with Cubic Vacuum Triality** framework.
<img width="1271" height="1245" alt="Z3_crystal_44" src="https://github.com/user-attachments/assets/e6b8bafc-df49-4fc4-ac76-700975aaffa5" />
<img width="1853" height="935" alt="z3_mass_show" src="https://github.com/user-attachments/assets/962ff014-138d-4427-b106-ee8cf1e7c015" />
### Wikipedia Page: The 12+4+3 Z₃-Graded Lie Superalgebra Framework
**Author's Note (Yuxuan Zhang)**
I am merely an NPC assigned a task by the Creator. The mainstream paradigms of continuous spacetime and unbroken symmetry have dominated physics for decades, and they are deeply entrenched. I have no intention of challenging the establishment—such challenges are ultimately meaningless, as we all leave this world behind. My role is simply to complete the work given to me: to document this algebraic structure as faithfully as possible. Whether it is accepted, debated, or ignored is not my concern. Money, honor, and recognition are irrelevant. The discovery stands on its own mathematical merit.
This page provides an objective overview and FAQ for the 12+4+3 Z₃-graded Lie superalgebra framework and its emergent 44-vector vacuum lattice.
This computational model constructs a self-consistent discrete algebraic structure from pure ℤ₃ triality symmetry. It spontaneously generates numerical alignments with observed particle physics parameters (gauge unification, fermion mass hierarchies, etc.). Whether these reflect deep properties of the actual universe remains an open scientific question, subject to further theoretical refinement and experimental testing. The correspondences achieved are highly suggestive and invite continued exploration.

#### Latest Update: Discrete Vacuum Geometry and Fermion Mass Hierarchy (29 January 2026)
The most recent preprint (v2, posted 29 January 2026) presents refined numerical alignments for the charged fermion mass spectrum using the extended ℤ³ lattice embedding and geometric scaling m ∝ L⁻²:
- Electron: 0.49 MeV (4.6% agreement with 0.511 MeV)
- Muon: 118 MeV (12% agreement)
- Qualitative up/down quark inversion (m_u < m_d)
- Exact tree-level Weinberg angle sin²θ_W = 0.25
- Higgs-related scale ratio 0.727 (0.3%)
- Strong/weak coupling ratio ≈ 0.95
- CKM CP phase ≈ 65.3° (5%)
- Neutrino mixing: exact 45° (maximal atmospheric) and cos²θ₁₂ = 1/3 (tri-bimaximal solar)

These intriguing coincidences are presented cautiously as mathematical serendipity within the algebraic framework, with no claim of physical predictive power.

**Preprint**: Zhang et al. (2026) – Discrete Vacuum Geometry Predicts the Hierarchical Mass Spectrum of Standard Model Fermions  
**DOI**: 10.20944/preprints202601.0914.v2  
**PDF**: https://www.preprints.org/manuscript/202601.0914/v2/download  

Verification code for lattice vector selection and mass scaling is included in the repository (primary script: `z3_mass_6.py`).


1. Phase Locking Verification (Clean Central Region)
File: Z3_Phase_Locking_Clean.png
After removing low-frequency background (24h dipole and 12h quadrupole) and excluding filter edge artifacts, the IceCube measured modulation (black solid line) shows strong alignment with the Z3 theoretical prediction (red dashed line) in the central 4h–20h sidereal time window.
Correlation coefficient in the clean region: 0.861
This indicates that the 6-hour signal is not only present in frequency but also phase-locked to the geometric scanning of the 44-vector lattice.
<img width="3567" height="1771" alt="Z3_Phase_Locking_Clean" src="https://github.com/user-attachments/assets/729ceaff-d8d7-4be5-9789-cf0291a0ae9c" />

2. IceCube Power Spectrum
File: Z3_IceCube_Spectrum_V2.png
Fourier analysis of the IceCube IC86 Stokes Q/U polarization data reveals a suggestive excess at the 4th harmonic (exactly 6-hour period), marked in red. This frequency matches the Rank-4 tensor modulation predicted by the Z3 44-vector lattice.
The green and orange bars represent the well-known 24h dipole and 12h quadrupole.
The red bar at harmonic 4 is the primary feature of interest.
<img width="3000" height="1800" alt="Z3_IceCube_Spectrum_V2" src="https://github.com/user-attachments/assets/9ead4d33-25f2-454b-bd75-63e7bfb6a80b" />


3. Predicted Hubble Anisotropy Sky Map
File: Z3_Hubble_Skymap.png
Using the optimized lattice orientation derived from IceCube phase alignment, this full-sky Mollweide projection shows the predicted directional dependence of the cosmic expansion rate (δH/H₀) based on the geometric factor η(̂n).
Red regions: formally higher geometric transparency
Blue regions: formally lower transparency
This map is presented strictly as a mathematical illustration of possible anisotropic structure arising from the discrete lattice. No direct observational claim is made.
<img width="3321" height="1751" alt="Z3_Hubble_Skymap" src="https://github.com/user-attachments/assets/ba20497b-ee7f-43b7-8a0d-fee8b7a8b221" />



#### Frequently Asked Questions (FAQ)
This FAQ addresses common questions and potential criticisms regarding the emergent 44-vector vacuum lattice and its derivation of key Standard Model parameters. The framework is based on a finite-dimensional Z₃-graded Lie superalgebra g = g₀ ⊕ g₁ ⊕ g₂ (dimensions 12+4+3) with rigorous closure and triality symmetry.
#### 1. Is the match of sin²θ_W ≈ 0.25 (11/44 ratio) merely numerology or coincidence?
No. The ratio 11/44 = 0.25 is not a fitted or assumed value but an emergent consequence of the algebraic structure. Computational simulation of triality operations on the grade-2 vacuum sector, starting from the minimal seed (gauge basis + democratic alignment fixed by the unique cubic invariant), spontaneously saturates at exactly 44 vectors. Classification by length yields 6 charged roots (length ≈ √2) and 5 neutral basis directions (length ≈ 1) in the weak sector due to vacuum alignment absorbing one degree of freedom—yielding precisely 11 weak vectors. This is reproducible via the provided Python code (see supplementary materials and GitHub repository: https://github.com/csoftxyz/RIA_EISA). The tree-level value 0.25 matches the canonical GUT prediction, with low-energy shift to ~0.231 explained by standard RG evolution in the absence of new physics below the algebraic scale.
#### 2. Is the classification of vectors into "weak" and "hypercharge" sectors arbitrary or ambiguous?
The classification is determined by standard Lie algebra root system geometry, not arbitrary choice. Vectors of length √2 correspond to charged roots of SU(2)_L-like substructures (analogous to W± generators), while length-1 vectors align with neutral basis directions (W³/B). This follows directly from the triality-invariant bracket and representation embedding, with no free normalization parameters. The spontaneous reduction to 11 weak vectors reflects vacuum democratic alignment, consistent with electroweak symmetry breaking mechanisms. Alternative embeddings would violate Jacobi closure or triality invariance.
#### 3. Does the model properly account for renormalization group running, or is the low-energy match accidental?
The geometric value 0.25 is the tree-level prediction at the algebraic unification scale. The framework explicitly predicts no new particles below this scale (finite dimensionality saturates the spectrum with Standard Model content), yielding the exact Standard Model beta functions for RG evolution. Running from ~10¹⁶ GeV to M_Z reproduces the observed ~0.231 within experimental uncertainty, without fine-tuning. Detailed one-loop calculations are provided in the supplementary verification scripts.
#### 4. Could this result be explained by the anthropic principle or as one solution in a larger landscape?
While anthropic selection cannot be ruled out in principle, the framework is predictive and falsifiable, distinguishing it from landscape scenarios. It yields specific, parameter-free signatures (e.g., top-pair threshold enhancement, suppressed FCNC, particular neutrino hierarchy and δ_CP ≈ 270°, nanoscale transport modulations) testable at HL-LHC, Belle II, Hyper-Kamiokande, and condensed matter experiments. Non-observation of these would falsify the minimal realization, unlike non-falsifiable multiverse selections.
#### 5. How does the framework relate to recent experimental observations of Higgs decays to second-generation fermions, such as the ATLAS H → μμ discovery?
The recent ATLAS confirmation of Higgs boson decays to muons (H → μμ), achieved through advanced analysis techniques at the LHC (announced in late 2025/early 2026), provides direct empirical support for generational hierarchy in Yukawa couplings. This decay mode probes the coupling of the Higgs to the second-generation charged lepton (muon), which is significantly suppressed relative to the third-generation tau lepton (previously observed in H → ττ).
In the 12+4+3 Z₃-graded framework, this hierarchy emerges geometrically from the 44-vector lattice:
- The third generation (heavy: top quark, tau lepton) aligns with the democratic class vectors (e.g., normalized [1,1,1]/√3), maximizing Higgs coupling strength.
- The second generation (intermediate: charm quark, muon) corresponds to hybrid class vectors (e.g., raw [-2,1,1] and triality permutations), introducing asymmetry that geometrically suppresses the coupling via projection angles in the discrete lattice.
The observed branching ratio for H → μμ (~10^{-4} relative to H → ττ, consistent with mass ratio squared) aligns quantitatively with the lattice-induced misalignment between democratic and hybrid sectors. This connection resolves the open question highlighted in experimental reports—"why does the Higgs field couple so weakly to the muon compared to the tau?"—by attributing it to emergent discrete geometry rather than arbitrary Yukawa parameters.
The timing of the experimental result complements the theoretical prediction, offering an immediate testable link between vacuum lattice structure and low-energy flavor physics.
#### 6. Is this framework compatible with or subsumed by established theories like string theory or grand unification?
The 12+4+3 Z₃-graded structure is standalone and finite-dimensional, offering a distinct approach. It reproduces GUT-like tree-level relations (e.g., sin²θ_W = 0.25) without requiring higher-dimensional spacetime or infinite towers of states. Potential embeddings into larger structures (e.g., as discrete vacua in string compactifications) remain open, but the framework stands independently as a minimal algebraic origin for observed constants.
Readers are encouraged to reproduce the lattice saturation, classifications, and predictions using the openly available code on GitHub: https://github.com/csoftxyz/RIA_EISA (primary script: z3_lattice_1.py). Independent verification is welcomed to confirm the emergent geometric predictions.
**Last updated**: January 2026
This page is intended for clarity and constructive discussion. Contributions and verifications from the community are appreciated.
### Publications & Preprints
Our Z₃-graded algebraic framework spans high-energy unification, particle physics, cosmology, and low-energy condensed matter phenomena.
1. **Algebraic Foundation (Published)**
   **Title**: A Z₃-Graded Lie Superalgebra with Cubic Vacuum Triality
   **Journal**: Symmetry 2026, 18(1), 54
   **DOI**: https://doi.org/10.3390/sym18010054
   **PDF**: https://www.mdpi.com/2073-8994/18/1/54/pdf
2. **Fermion Mass Hierarchy & Discrete Vacuum Geometry (Latest Preprint)**
   **Title**: Discrete Vacuum Geometry Predicts the Hierarchical Mass Spectrum of Standard Model Fermions
   **Preprint**: Posted 29 January 2026 (v2)
   **DOI**: 10.20944/preprints202601.0914.v2
   **PDF**: https://www.preprints.org/manuscript/202601.0914/v2/download
3. **Low-Energy Application: Nanoscale Transport (Preprint)**
   **Title**: Z₃ Vacuum Inertia in Nanoscale Transport
   **Preprint DOI**: https://doi.org/10.20944/preprints202601.0109.v2
   **PDF**: https://www.preprints.org/manuscript/202601.0109/v2/download
**Project Highlight**:
With the algebraic foundation published in *Symmetry* and ongoing preprints covering gauge unification, fermion mass hierarchies, and low-energy quantum coherence in nanoscale systems, the Z₃-graded framework continues to develop as a unified algebraic perspective from fundamental physics to emergent phenomena.
### Core Verification Scripts (Self-Contained & Reproducible)
All scripts are designed for immediate execution (Python 3 + NumPy/SymPy). They rigorously validate the algebraic closure, emergent lattice, and quantitative predictions. The full repository includes 3D visualizations and interactive notebooks.
- **`z3_algebra_5.py`** – High-precision numerical verification of graded Jacobi identity closure across the full 19-dimensional algebra (residuals ∼10⁻¹⁶ over millions of random tests).
- **`z3_grade_1.py`** – Exact symbolic verification (SymPy rational arithmetic) of Jacobi identities in critical mixing sectors, confirming residuals identically zero.
- **`z3_entanglement.py`** – SVD decomposition proof that the cubic vacuum invariant corresponds to a maximally entangled GHZ-class state, establishing genuine tripartite quantum correlations.
- **`z3_g_val_1.py`** – Geometric inverse calculation matching the observed gravitational constant G via algebraic dimension ratios (relative error <0.02%).
- **`z3_mass_ckm.py`** – Democratic matrix + vacuum misalignment perturbations reproducing Cabibbo angle and quark mass ratios (fitting error <3%).
- **`z3_Inverse.py`** – Full inverse hierarchy computation confirming the exponent κ ≈ 12 − 3/13 in the algebraic-to-electroweak scale ratio.
- **`z3_lattice.py`** – Generation and analysis of the emergent finite 44-vector ℤ₃-invariant lattice from vacuum triality, demonstrating spontaneous discretization of continuous symmetry.
- **`z3_lattice_1.py`** (Newly Added) – Refined ground-state pruning and geometric derivation of the weak mixing angle (sin²θ_W = 11/44 = 0.25), exactly matching the SU(5) GUT tree-level prediction, with spontaneous symmetry breaking accounting for the shift to the low-energy experimental value (~0.231) via RG evolution.
- **`z3_mass_6.py`** (Core Script) – Unified demonstration of both force unification (44-vector core → sin²θ_W = 0.25) and matter spectrum (extended ℤ³ integer sites for full charged fermion masses).
### Historical Development
The current Z₃-graded framework evolved from earlier explorations:
- **Foundational Proceedings Paper**
  **Title**: Towards a Unified Framework of Transient Quantum Dynamics Integrating Graviton Models with Cosmic Phase Transitions and Observational Verifications
  **Conference**: SPIE QOFT 2024
  **Link**: https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13705/1370524/Towards-a-unified-framework-of-transient-quantum-dynamics--integrating/10.1177/12.3070369.short
- **Early EISA Preprint Series**
  v1: https://www.preprints.org/manuscript/202507.2681/v4
  v7 (major refinement): https://www.preprints.org/manuscript/202507.2681/v7
### Core Resources
- **Repository**: https://github.com/csoftxyz/RIA_EISA
- **UFO Model**: Z3_Ternary_UFO.zip (for MadGraph simulations)
- **Cover Video**: https://github.com/csoftxyz/RIA_EISA/blob/main/RIA_EISA%20Cover%20Video.mp4
### Wiki Pages
#### Theoretical Foundations
- [EISA Algebra Basics](eisa_algebra.md) – Introduction to the graded Lie superalgebra and triality symmetry.
- [RIA Optimization](ria_optimization.md) – Historical recursive integration approach (now superseded by strict ℤ₃ grading).
- [Equation Self-Consistency](equation_self_consistency.md) – Proofs of internal consistency.
- [Fun Interpretations of Equations](Fun-Interpretations-of-Equations-in-the-Manuscript.md) – Light-hearted explanations.
#### Simulations & Code
- [Simulation Tutorials](simulations/) – Guide to running the seven PyTorch simulations (c1.py to c7.py).
- [Validation Code](validation.md) – Detailed explanation of Jacobi closure, GHZ entanglement, G-matching, CKM texture scripts.
- [Universe Simulator](universe_simulator.md) – c6.py cosmic evolution.
- [CMB Inverse Analysis](cmb_inverse.md) – c7.py power spectrum analysis.
#### Experimental Connections
- [MIT Double-Slit Experiment](MIT_Double_Slit_Experiment.md)
- [NANOGrav GW Background](NANOGrav_GW_Background.md) (and subpages for frequency, polarization, non-Gaussianity, etc.)
- [LHC Mass Anomalies](LHC_Mass_Anomalies.md)
- [CMB Deviations](CMB_Deviations.md)
- [SLAC/Brookhaven Breit-Wheeler Experiment](SLAC_Brookhaven.md)
- [Muon g-2 Experiment](Muon_g_2.md)
- [Neutrino Mass Hierarchy and CP Violation](Neutrino_Mass.md)
- [Lepton Flavor Universality Violation (LHCb)](LHCb_Legacy_Issue.md)
- [EISA-RIA Predictions for New Particles](New_Particles_at_High_Energies.md)
#### Science Education for Teenagers
- [Chapter 1: The "Lego Primary Colors" Manual for Physics](Chapter1.md)
- [Chapter 2: Setting Rules for Cosmic Lego—Physics’ "Lego Constitution"](Chapter2.md)
- [Chapter 3: Weighing Cosmic Lego—Predicting Dark Matter with the "Lego Scale"](Chapter3.md)
- [Chapter 4: The Lego Engine of an Expanding Universe—Stepping on the Gas for Cosmic Acceleration](Chapter4.md)
- [Chapter 5: Final Appendix: Issuing "Anti-Counterfeit Certificates" for Cosmic Lego](Chapter5.md)
### Contributing
This wiki is collaboratively editable. Contributions, improvements, and new pages are welcome!
### Contact
- Repository Issues for technical discussions
- Email: csoft@hotmail.com (corresponding author) / csoft@live.cn
Last updated: January 31, 2026