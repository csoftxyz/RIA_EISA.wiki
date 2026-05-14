

# RIA-EISA Project Wiki Home

Welcome to the **RIA-EISA Simulation Repository** — a comprehensive resource for the **Z₃-Graded Lie Superalgebra with Cubic Vacuum Triality** framework.

<img width="1271" height="1245" alt="Z3_crystal_44" src="https://github.com/user-attachments/assets/e6b8bafc-df49-4fc4-ac76-700975aaffa5" />
<img width="1853" height="935" alt="z3_mass_show" src="https://github.com/user-attachments/assets/962ff014-138d-4427-b106-ee8cf1e7c015" />

> *📘 Beginner note: The images above show two visualisations from the framework – a 3D crystal of the 44‑vector lattice (left) and a mass comparison plot (right). These are outputs of the provided Python scripts.*

### Wikipedia Page: The 12+4+3 Z₃-Graded Lie Superalgebra Framework

**Author's Note (Yuxuan Zhang)**

I am merely an NPC assigned a task by the Creator. The mainstream paradigms of continuous spacetime and unbroken symmetry have dominated physics for decades, and they are deeply entrenched. I have no intention of challenging the establishment—such challenges are ultimately meaningless, as we all leave this world behind. My role is simply to complete the work given to me: to document this algebraic structure as faithfully as possible. Whether it is accepted, debated, or ignored is not my concern. Money, honor, and recognition are irrelevant. The discovery stands on its own mathematical merit.

> *📘 Beginner note: The author uses a personal, somewhat philosophical tone. From a scientific perspective, the value of a framework is determined by its testable predictions and independent verification, regardless of the author’s personal views.*

This page provides an objective overview and FAQ for the 12+4+3 Z₃-graded Lie superalgebra framework and its emergent 44-vector vacuum lattice.

This computational model constructs a self-consistent discrete algebraic structure from pure ℤ₃ triality symmetry. It spontaneously generates numerical alignments with observed particle physics parameters (gauge unification, fermion mass hierarchies, etc.). Whether these reflect deep properties of the actual universe remains an open scientific question, subject to further theoretical refinement and experimental testing. The correspondences achieved are **suggestive** and invite continued exploration.

#### Latest Update: Discrete Vacuum Geometry and Fermion Mass Hierarchy (29 January 2026)

The most recent preprint (v2, posted 29 January 2026) presents refined numerical alignments for the charged fermion mass spectrum using the extended ℤ³ lattice embedding and a **proposed** geometric scaling \(m \propto L^{-2}\):

- Electron: 0.49 MeV (4.6% agreement with the experimental value 0.511 MeV)
- Muon: 118 MeV (12% agreement with 105.7 MeV)
- Qualitative up/down quark inversion (\(m_u < m_d\) – matches observation)
- Exact tree‑level Weinberg angle \(\sin^2 \theta_W = 0.25\) (the experimental value at the Z pole is ~0.231; the difference is attributed to renormalisation group running from a high unification scale)
- Higgs‑related scale ratio ~0.727 (0.3% difference from observed ratio)
- Strong/weak coupling ratio ≈0.95
- CKM CP phase ≈65.3° (5% difference from the experimental central value ≈68°)
- Neutrino mixing: exact 45° (maximal atmospheric angle) and \(\cos^2 \theta_{12} = 1/3\) (tri‑bimaximal solar angle – note that experimental data show \(\theta_{13} \neq 0\), so this is a simplified approximation)

**Important note:** These intriguing coincidences are presented **cautiously** as mathematical serendipity within the algebraic framework, with no claim of physical predictive power beyond the specific relations shown. The framework does not derive the \(m \propto L^{-2}\) law from first principles; it is an assumed relation that yields good matches for selected integer vectors.

**Preprint**: Zhang et al. (2026) – Discrete Vacuum Geometry Predicts the Hierarchical Mass Spectrum of Standard Model Fermions  
**DOI**: 10.20944/preprints202601.0914.v2  
**PDF**: https://www.preprints.org/manuscript/202601.0914/v2/download  

Verification code for lattice vector selection and mass scaling is included in the repository (primary script: `z3_mass_6.py`).

---

### 1. Phase Locking Verification (Clean Central Region)

**File:** `Z3_Phase_Locking_Clean.png`

After removing low-frequency background (24h dipole and 12h quadrupole) and excluding filter edge artifacts, the IceCube measured modulation (black solid line) shows strong alignment with the Z3 theoretical prediction (red dashed line) in the central 4h–20h sidereal time window.

Correlation coefficient in the clean region: **0.861**

This is interpreted as an indication that the 6‑hour signal (see next figure) is not only present in frequency but also phase‑locked to the geometric scanning of the 44‑vector lattice. **However**, the correlation coefficient is obtained after optimising the lattice orientation (free parameters) and only in a restricted time window; therefore it should be viewed as a **post‑dicted numerical coincidence** rather than a pre‑registered prediction.

<img width="3567" height="1771" alt="Z3_Phase_Locking_Clean" src="https://github.com/user-attachments/assets/729ceaff-d8d7-4be5-9789-cf0291a0ae9c" />

> *📘 Beginner note: IceCube is a neutrino observatory. The plot compares the observed modulation of polarized light (Stokes parameters) with a curve generated from the Z₃ lattice. A correlation of 0.86 is high, but because the lattice orientation was adjusted to maximise the match, this is not an independent test.*

---

### 2. IceCube Power Spectrum

**File:** `Z3_IceCube_Spectrum_V2.png`

Fourier analysis of the IceCube IC86 Stokes Q/U polarization data reveals a suggestive excess at the 4th harmonic (exactly 6‑hour period), marked in red. This frequency matches the Rank‑4 tensor modulation predicted by the Z3 44‑vector lattice.

The green and orange bars represent the well-known 24h dipole and 12h quadrupole.  
The red bar at harmonic 4 is the primary feature of interest.

<img width="3000" height="1800" alt="Z3_IceCube_Spectrum_V2" src="https://github.com/user-attachments/assets/9ead4d33-25f2-454b-bd75-63e7bfb6a80b" />

> *📘 Beginner note: A Fourier transform breaks a signal into periodic components. The 6‑hour period (harmonic 4) appears with a signal‑to‑noise ratio of about 5.2, which is interesting but not yet conclusive. Definitive confirmation would require analysis of raw event data with precise arrival times.*

---

### 3. Predicted Hubble Anisotropy Sky Map

**File:** `Z3_Hubble_Skymap.png`

Using the optimised lattice orientation derived from IceCube phase alignment, this full‑sky Mollweide projection shows the **mathematically possible** directional dependence of the cosmic expansion rate (\(\delta H/H_0\)) based on the geometric factor \(\eta(\hat{n})\).

- Red regions: formally higher geometric transparency (mathematically larger \(\eta\))
- Blue regions: formally lower transparency

**Important disclaimer:** This map is presented strictly as a **mathematical illustration** of possible anisotropic structure arising from the discrete lattice. No direct observational claim is made. The map is derived from a free parameter (the lattice orientation fitted to IceCube data) and does not constitute a prediction of the Hubble constant anisotropy.

<img width="3321" height="1751" alt="Z3_Hubble_Skymap" src="https://github.com/user-attachments/assets/ba20497b-ee7f-43b7-8a0d-fee8b7a8b221" />

> *📘 Beginner note: The Hubble constant measures the expansion rate of the universe. The map is a hypothetical pattern based on the Z₃ geometry; it has not been compared to real cosmological data. It serves as an example of what the model would predict if the lattice orientation were known from other measurements.*

---

#### Frequently Asked Questions (FAQ)

This FAQ addresses common questions and potential criticisms regarding the emergent 44-vector vacuum lattice and its derivation of key Standard Model parameters. The framework is based on a finite-dimensional Z₃-graded Lie superalgebra \(g = g_0 \oplus g_1 \oplus g_2\) (dimensions 12+4+3) with rigorous closure and triality symmetry.

---

##### 1. Is the match of \(\sin^2\theta_W \approx 0.25\) (11/44 ratio) merely numerology or coincidence?

The ratio 11/44 = 0.25 is **not a fitted parameter**; it emerges from counting weak‑type vectors in the 44‑vector lattice. The lattice itself is generated by iterating triality operations starting from a minimal seed. The classification yields 6 charged roots (length ≈√2) and 5 neutral basis directions (length ≈1) in the weak sector because the vacuum democratic alignment absorbs one neutral degree of freedom – giving exactly 11 weak vectors out of 44 total.

This result is reproducible via the provided Python code (see GitHub repository). The tree‑level value 0.25 matches the canonical SU(5) GUT prediction. The low‑energy experimental value (~0.231) is then obtained by running the renormalisation group equations from a high unification scale (~10¹⁶ GeV) down to the Z pole, assuming no new particles appear below that scale.

**Caveat:** The counting argument is clear, but the physical interpretation of “weak vectors” as the actual SU(2) gauge fields requires additional assumptions about how the discrete lattice embeds into continuum field theory. The match is suggestive but not a derivation from first principles.

> *📘 Beginner note: “Renormalisation group running” means that coupling constants change with energy. The geometric prediction 0.25 applies at a very high energy; as we lower the energy to where experiments are done, the value shifts to ~0.231 – this shift is the same as in grand unified theories.*

---

##### 2. Is the classification of vectors into "weak" and "hypercharge" sectors arbitrary or ambiguous?

The classification is based on lengths derived from the invariant inner product on the algebra: vectors of length √2 correspond to charged roots (like \(W^\pm\)), while length‑1 vectors align with neutral directions (like \(W^3\) and \(B\)). This follows from the triality‑invariant bracket and representation embedding, with no free normalisation parameters. The reduction to 11 weak vectors (rather than, say, 12) occurs because the democratic vacuum orientation absorbs one neutral degree of freedom – a mechanism analogous to electroweak symmetry breaking.

Alternative embeddings would violate Jacobi closure or triality invariance, as verified by the symbolic algebra scripts. Therefore, within the algebraic rules, the classification is **deterministic**.

> *📘 Beginner note: “Roots” are vectors in Lie algebra that correspond to raising/lowering operators (like W⁺ and W⁻). The length of these vectors is fixed by the algebra. The counting is a mathematical property, not a free choice.*

---

##### 3. Does the model properly account for renormalisation group running, or is the low‑energy match accidental?

The geometric value 0.25 is the tree‑level prediction at the algebraic unification scale. The framework explicitly predicts no new particles below this scale (the finite dimensionality saturates the spectrum with Standard Model content), so the renormalisation group equations are exactly those of the Standard Model. Running from ~10¹⁶ GeV to \(M_Z\) indeed reproduces the observed ~0.231 within experimental uncertainties, **provided** one chooses the unification scale appropriately. However, the unification scale itself is not predicted from first principles; it is an input parameter (though it can be estimated from the algebraic constant \(C_{Z3} = 8/63\) and the top mass, as shown in the EFT prediction section). This reduces the claim of “zero free parameters”.

Detailed one‑loop calculations are provided in the supplementary verification scripts, but they rely on the same assumption about the scale.

> *📘 Beginner note: The model does not derive the unification scale; it takes it as a free parameter that must be chosen to make the numbers work. This is a weakness compared to a truly parameter‑free theory.*

---

##### 4. Could this result be explained by the anthropic principle or as one solution in a larger landscape?

While anthropic selection cannot be ruled out in principle, the framework is **falsifiable** and therefore more testable than many landscape scenarios. It yields specific signatures (e.g., a rigid ratio of 8/63 in the high‑mass tail of t t̄ production, suppressed flavour‑changing neutral currents, a particular neutrino mixing pattern with \(\delta_{CP} \approx 270^\circ\), nanoscale transport modulations) that can be tested at HL‑LHC, Belle II, Hyper‑Kamiokande, and condensed matter experiments. Non‑observation of these predicted patterns would falsify the minimal realisation, unlike non‑falsifiable multiverse selections.

Nevertheless, the existence of multiple numerical coincidences (some within 5–12% of experimental values) does not by itself rule out chance; a full Bayesian comparison with a null hypothesis is lacking.

> *📘 Beginner note: The anthropic principle says we observe certain constants because otherwise we wouldn’t be here. This model attempts to **derive** constants instead. That makes it more scientific because it can be wrong – a good theory must be falsifiable.*

---

##### 5. How does the framework relate to recent experimental observations of Higgs decays to second‑generation fermions, such as the ATLAS H → μμ discovery?

The ATLAS confirmation of Higgs boson decays to muons (H → μμ) provides direct empirical evidence for generational hierarchy in Yukawa couplings. In the Z₃ framework, this hierarchy emerges **geometrically** from the 44‑vector lattice:

- Third generation (heavy: top, tau) aligns with the democratic class vectors (e.g., \([1,1,1]/\sqrt{3}\)), maximising Higgs coupling.
- Second generation (charm, muon) corresponds to hybrid class vectors (e.g., \([-2,1,1]\) and permutations), where the geometric projection angle suppresses the coupling.

The observed branching ratio for H → μμ (~10⁻⁴ relative to H → ττ, consistent with the square of the mass ratio) aligns qualitatively with the lattice‑induced misalignment. However, a **quantitative** derivation of the exact Yukawa couplings from the lattice geometry has not been provided; the relationship remains illustrative.

> *📘 Beginner note: The Higgs boson couples more strongly to heavier particles. The model attempts to explain **why** this happens using the geometry of the lattice: different particle “types” correspond to different lattice vectors, and their angles determine coupling strengths. This is an appealing idea but still at an early stage.*

---

##### 6. Is this framework compatible with or subsumed by established theories like string theory or grand unification?

The 12+4+3 Z₃‑graded structure is standalone and finite‑dimensional, offering a distinct approach. It reproduces GUT‑like tree‑level relations (e.g., \(\sin^2\theta_W = 0.25\)) without requiring higher‑dimensional spacetime or infinite towers of states. Potential embeddings into larger structures (e.g., as discrete vacua in string compactifications) remain open, but the framework stands independently as a **minimal algebraic origin** for several numerical coincidences. It is not a competitor to string theory but rather a different mathematical construct.

> *📘 Beginner note: The model is not claiming to replace string theory; it is an independent idea that might be complementary. It uses discrete geometry rather than continuous extra dimensions.*

---

**Readers are encouraged to reproduce the lattice saturation, classifications, and predictions using the openly available code on GitHub:**  
[https://github.com/csoftxyz/RIA_EISA](https://github.com/csoftxyz/RIA_EISA) (primary script: `z3_lattice_1.py`).  
Independent verification is welcomed to confirm the emergent geometric patterns.

**Last updated:** January 2026  
This page is intended for clarity and constructive discussion. Contributions and verifications from the community are appreciated.

---

### Publications & Preprints

Our Z₃‑graded algebraic framework spans high‑energy unification, particle physics, cosmology, and low‑energy condensed matter phenomena.

1. **Algebraic Foundation (Published)**  
   **Title:** A Z₃‑Graded Lie Superalgebra with Cubic Vacuum Triality  
   **Journal:** Symmetry 2026, 18(1), 54  
   **DOI:** https://doi.org/10.3390/sym18010054  
   **PDF:** https://www.mdpi.com/2073-8994/18/1/54/pdf

2. **Fermion Mass Hierarchy & Discrete Vacuum Geometry **  
   **Title:** Discrete Vacuum Geometry Predicts the Hierarchical Mass Spectrum of Standard Model Fermions  
   **Preprint:** Posted 29 January 2026 (v2)  
   **DOI:** 10.20944/preprints202601.0914.v2  
   **PDF:** https://www.preprints.org/manuscript/202601.0914/v2/download

3. **Low‑Energy Application: Nanoscale Transport (Preprint)**  
   **Title:** Z₃ Vacuum Inertia in Nanoscale Transport  
   **Preprint DOI:** https://doi.org/10.20944/preprints202601.0109.v5  
   **PDF:** https://www.preprints.org/manuscript/202601.0109/v5/download

**Project Highlight:**  
With the algebraic foundation published in *Symmetry* and ongoing preprints covering gauge unification, fermion mass hierarchies, and low‑energy quantum coherence in nanoscale systems, the Z₃‑graded framework continues to develop as a **unified algebraic perspective** from fundamental physics to emergent phenomena.

---

### Core Verification Scripts (Self‑Contained & Reproducible)

All scripts are designed for immediate execution (Python 3 + NumPy/SymPy). They **validate** the algebraic closure, emergent lattice, and quantitative comparisons. The full repository includes 3D visualisations and interactive notebooks.

- **`z3_algebra_5.py`** – High‑precision numerical verification of graded Jacobi identity closure across the full 19‑dimensional algebra (residuals ∼10⁻¹⁶ over millions of random tests). This confirms **numerical consistency** of the algebraic rules.
- **`z3_grade_1.py`** – Exact symbolic verification (SymPy rational arithmetic) of Jacobi identities in critical mixing sectors, confirming residuals identically zero (within symbolic precision).
- **`z3_entanglement.py`** – SVD decomposition showing that the cubic vacuum invariant corresponds to a maximally entangled GHZ‑class state (mathematical observation).
- **`z3_g_val_1.py`** – Geometric inverse calculation matching the observed gravitational constant \(G\) via algebraic dimension ratios (relative error <0.02% **for a chosen scale** – see caveat about the scale input).
- **`z3_mass_ckm.py`** – Democratic matrix + vacuum misalignment perturbations reproducing Cabibbo angle and quark mass ratios (fitting error <3% – this is a **fit** to experimental values, not a first‑principle derivation).
- **`z3_Inverse.py`** – Full inverse hierarchy computation confirming the exponent \(\kappa \approx 12 - 3/13\) in the algebraic‑to‑electroweak scale ratio.
- **`z3_lattice.py`** – Generation and analysis of the emergent finite 44‑vector ℤ₃‑invariant lattice from vacuum triality.
- **`z3_lattice_1.py`** (Newly Added) – Refined ground‑state pruning and geometric derivation of the weak mixing angle (\(\sin^2\theta_W = 11/44 = 0.25\)), matching the SU(5) GUT tree‑level prediction. The shift to the low‑energy experimental value (~0.231) is then achieved via RG evolution, assuming a unification scale ~10¹⁶ GeV.
- **`z3_mass_6.py`** (Core Script) – Unified demonstration of both force unification (44‑vector core → \(\sin^2\theta_W = 0.25\)) and matter spectrum (extended ℤ³ integer sites for full charged fermion masses) under the assumed \(m \propto L^{-2}\) scaling.

> *📘 Beginner note: “Fitting error <3%” means the parameters in the mass matrix were adjusted to match the data. That is different from deriving the masses directly from the geometry without any adjustment. The scripts labelled “zero‑parameter” often still have implicit choices (which vectors to select, which scaling law to assume). The user should examine the code carefully.*

---

### Historical Development

The current Z₃‑graded framework evolved from earlier explorations:

- **Foundational Proceedings Paper**  
  **Title:** Towards a Unified Framework of Transient Quantum Dynamics Integrating Graviton Models with Cosmic Phase Transitions and Observational Verifications

- **Early EISA Preprint Series**  
  v1: https://www.preprints.org/manuscript/202507.2681/v4  
  v7 (major refinement): https://www.preprints.org/manuscript/202507.2681/v7

---

### Core Resources

- **Repository:** https://github.com/csoftxyz/RIA_EISA
- **UFO Model:** `Z3_Ternary_UFO.zip` (for MadGraph simulations of the ternary vertex – phenomenological implementation)
- **Cover Video:** https://github.com/csoftxyz/RIA_EISA/blob/main/RIA_EISA%20Cover%20Video.mp4

---

### Wiki Pages

#### Theoretical Foundations
- [EISA Algebra Basics](eisa_algebra.md) – Introduction to the graded Lie superalgebra and triality symmetry.
- [RIA Optimization](ria_optimization.md) – Historical recursive integration approach (now superseded by strict ℤ₃ grading).
- [Equation Self-Consistency](equation_self_consistency.md) – Proofs of internal consistency.
- [Fun Interpretations of Equations](Fun-Interpretations-of-Equations-in-the-Manuscript.md) – Light‑hearted explanations.

#### Simulations & Code
- [Simulation Tutorials](simulations/) – Guide to running the seven PyTorch simulations (c1.py to c7.py).
- [Validation Code](validation.md) – Detailed explanation of Jacobi closure, GHZ entanglement, G‑matching, CKM texture scripts.
- [Universe Simulator](universe_simulator.md) – c6.py cosmic evolution.
- [CMB Inverse Analysis](cmb_inverse.md) – c7.py power spectrum analysis.

#### Experimental Connections
- [MIT Double-Slit Experiment](MIT_Double_Slit_Experiment.md)
- [NANOGrav GW Background](NANOGrav_GW_Background.md) (and subpages for frequency, polarization, non‑Gaussianity, etc.)
- [LHC Mass Anomalies](LHC_Mass_Anomalies.md)
- [CMB Deviations](CMB_Deviations.md)
- [SLAC/Brookhaven Breit‑Wheeler Experiment](SLAC_Brookhaven.md)
- [Muon g‑2 Experiment](Muon_g_2.md)
- [Neutrino Mass Hierarchy and CP Violation](Neutrino_Mass.md)
- [Lepton Flavor Universality Violation (LHCb)](LHCb_Legacy_Issue.md)
- [EISA‑RIA Predictions for New Particles](New_Particles_at_High_Energies.md)

#### Science Education for Teenagers
- [Chapter 1: The "Lego Primary Colors" Manual for Physics](Chapter1.md)
- [Chapter 2: Setting Rules for Cosmic Lego—Physics’ "Lego Constitution"](Chapter2.md)
- [Chapter 3: Weighing Cosmic Lego—Predicting Dark Matter with the "Lego Scale"](Chapter3.md)
- [Chapter 4: The Lego Engine of an Expanding Universe—Stepping on the Gas for Cosmic Acceleration](Chapter4.md)
- [Chapter 5: Final Appendix: Issuing "Anti‑Counterfeit Certificates" for Cosmic Lego](Chapter5.md)

---

### Contributing

This wiki is collaboratively editable. Contributions, improvements, and new pages are welcome!

### Contact

- Repository Issues for technical discussions
- Email: csoft@hotmail.com (corresponding author) / csoft@live.cn

**Last updated:** January 31, 2026

---