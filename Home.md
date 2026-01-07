# RIA-EISA Project Wiki Home

Welcome to the wiki for the **RIA-EISA Simulation Repository** — a comprehensive resource for the **Z₃-Graded Lie Superalgebra with Cubic Vacuum Triality** framework.

<img width="1271" height="1245" alt="Z3_crystal_44" src="https://github.com/user-attachments/assets/e6b8bafc-df49-4fc4-ac76-700975aaffa5" />

This project proposes a finite-dimensional (19D: 12+4+3) ℤ₃-graded algebraic structure from which key Standard Model parameters, gravitational constant, cosmological constant, black-hole entropy scaling, and vacuum entanglement properties emerge as representation-theoretic invariants — with **zero free parameters**.

### Wikipedia Page: The 12+4+3 Z₃-Graded Lie Superalgebra Framework

**Author's Note (Yuxuan Zhang)**

I am merely an NPC assigned a task by the Creator. The mainstream paradigms of continuous spacetime and unbroken symmetry have dominated physics for decades, and they are deeply entrenched. I have no intention of challenging the establishment—such challenges are ultimately meaningless, as we all leave this world behind. My role is simply to complete the work given to me: to document this algebraic structure as faithfully as possible. Whether it is accepted, debated, or ignored is not my concern. Money, honor, and recognition are irrelevant. The discovery stands on its own mathematical merit.

This page provides an objective overview and FAQ for the 12+4+3 Z₃-graded Lie superalgebra framework and its emergent 44-vector vacuum lattice.

The framework is currently under review / in press in *Universe* (Manuscript ID: universe-4095403; expected 2026, Volume 1).

- **Preprint Version**: Zhang et al. (Preprints 2025; DOI: 10.20944/preprints202512.2527.v1; PDF: https://www.preprints.org/manuscript/202512.2527/v1/download)

Verification code, including the key lattice generation and Weinberg angle derivation, is openly available on GitHub: https://github.com/csoftxyz/RIA_EISA (primary script: z3_lattice_1.py z3_lattice.py).

#### Frequently Asked Questions (FAQ)

This FAQ addresses common questions and potential criticisms regarding the emergent 44-vector vacuum lattice and its derivation of key Standard Model parameters. The framework is based on a finite-dimensional Z₃-graded Lie superalgebra g = g₀ ⊕ g₁ ⊕ g₂ (dimensions 12+4+3) with rigorous closure and triality symmetry.

#### 1. Is the match of sin²θ_W ≈ 0.25 (11/44 ratio) merely numerology or coincidence?

No. The ratio 11/44 = 0.25 is not a fitted or assumed value but an emergent consequence of the algebraic structure. Computational simulation of triality operations on the grade-2 vacuum sector, starting from the minimal seed (gauge basis + democratic alignment fixed by the unique cubic invariant), spontaneously saturates at exactly 44 vectors. Classification by length yields 6 charged roots (length ≈ √2) and 5 neutral basis directions (length ≈ 1) in the weak sector due to vacuum alignment absorbing one degree of freedom—yielding precisely 11 weak vectors. This is reproducible via the provided Python code (see supplementary materials and GitHub repository: https://github.com/csoftxyz/RIA_EISA/z3_lattice_1.py). The tree-level value 0.25 matches the canonical GUT prediction, with low-energy shift to ~0.231 explained by standard RG evolution in the absence of new physics below the algebraic scale.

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

**Last updated**: January 2026 (preprint available at Preprints 2025, DOI: 10.20944/preprints202512.2527.v1; manuscript under review in Universe).

This page is intended for clarity and constructive discussion. Contributions and verifications from the community are appreciated.

# Algebraic Foundation (Published)
Title: A Z₃-Graded Lie Superalgebra with Cubic Vacuum Triality
Journal: Symmetry 2026, 18(1), 54
DOI: https://doi.org/10.3390/sym18010054
PDF: https://www.mdpi.com/2073-8994/18/1/54/pdf

# Phenomenological Extension: Fundamental Constants & Predictions (Under Review)
Title: An Exact Z₃-Graded Algebraic Framework Underlying Observed Fundamental Constants
Journal: Submitted to Universe (MDPI) – Under Review
Preprint DOI: https://doi.org/10.20944/preprints202512.2527.v1
PDF: https://www.preprints.org/manuscript/202512.2527/v1/download

# Low-Energy Application: Nanoscale Transport (Under Review)
Title: Z₃ Vacuum Inertia in Nanoscale Transport
Journal: Submitted to Symmetry (MDPI) – Under Review Preprint DOI: https://doi.org/10.20944/preprints202601.0109.v1
PDF: https://www.preprints.org/manuscript/202601.0109/v1/download

## Historical Development
The current Z₃-graded framework evolved from earlier explorations:
- **Foundational Proceedings Paper**  
  **Title**: Towards a Unified Framework of Transient Quantum Dynamics Integrating Graviton Models with Cosmic Phase Transitions and Observational Verifications  
  **Conference**: SPIE QOFT 2024  
  **Link**: https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13705/1370524/Towards-a-unified-framework-of-transient-quantum-dynamics--integrating/10.1117/12.3070369.short  

- **Early EISA Preprint Series**  
  v1: https://www.preprints.org/manuscript/202507.2681/v4  
  v7 (major refinement): https://www.preprints.org/manuscript/202507.2681/v7  

## Core Resources
- **Repository**: https://github.com/csoftxyz/RIA_EISA  
- **UFO Model**: Z3_Ternary_UFO.zip (for MadGraph simulations)  
- **Cover Video**: https://github.com/csoftxyz/RIA_EISA/blob/main/RIA_EISA%20Cover%20Video.mp4  

## Wiki Pages
### Theoretical Foundations
- [EISA Algebra Basics](eisa_algebra.md) – Introduction to the graded Lie superalgebra and triality symmetry.
- [RIA Optimization](ria_optimization.md) – Historical recursive integration approach (now superseded by strict ℤ₃ grading).
- [Equation Self-Consistency](equation_self_consistency.md) – Proofs of internal consistency.
- [Fun Interpretations of Equations](Fun-Interpretations-of-Equations-in-the-Manuscript.md) – Light-hearted explanations.

### Simulations & Code
- [Simulation Tutorials](simulations/) – Guide to running the seven PyTorch simulations (c1.py to c7.py).
- [Validation Code](validation.md) – Detailed explanation of Jacobi closure, GHZ entanglement, G-matching, CKM texture scripts.
- [Universe Simulator](universe_simulator.md) – c6.py cosmic evolution.
- [CMB Inverse Analysis](cmb_inverse.md) – c7.py power spectrum analysis.

### Experimental Connections
- [MIT Double-Slit Experiment](MIT_Double_Slit_Experiment.md)
- [NANOGrav GW Background](NANOGrav_GW_Background.md) (and subpages for frequency, polarization, non-Gaussianity, etc.)
- [LHC Mass Anomalies](LHC_Mass_Anomalies.md)
- [CMB Deviations](CMB_Deviations.md)
- [SLAC/Brookhaven Breit-Wheeler Experiment](SLAC_Brookhaven.md)
- [Muon g-2 Experiment](Muon_g_2.md)
- [Neutrino Mass Hierarchy and CP Violation](Neutrino_Mass.md)
- [Lepton Flavor Universality Violation (LHCb)](LHCb_Legacy_Issue.md)
- [EISA-RIA Predictions for New Particles](New_Particles_at_High_Energies.md)

### Science Education for Teenagers
- [Chapter 1: The "Lego Primary Colors" Manual for Physics](Chapter1.md)
- [Chapter 2: Setting Rules for Cosmic Lego—Physics’ "Lego Constitution"](Chapter2.md)
- [Chapter 3: Weighing Cosmic Lego—Predicting Dark Matter with the "Lego Scale"](Chapter3.md)
- [Chapter 4: The Lego Engine of an Expanding Universe—Stepping on the Gas for Cosmic Acceleration](Chapter4.md)
- [Chapter 5: Final Appendix: Issuing "Anti-Counterfeit Certificates" for Cosmic Lego](Chapter5.md)

## Contributing
This wiki is collaboratively editable. Contributions, improvements, and new pages are welcome!

## Contact
- Repository Issues for technical discussions  
- Email: csoft@hotmail.com (corresponding author) / csoft@live.cn  

Last updated: December 29, 2025