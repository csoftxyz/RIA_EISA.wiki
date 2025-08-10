# Simulation Tutorials: Step-by-Step for Each Script

![Simulation Tutorials Image](https://github.com/user-attachments/assets/24abe111-ce88-42e6-b18d-c2ceea610128)

Welcome to the Simulation Tutorials page! This section walks you through how to run and understand each of the main scripts in the RIA_EISA repository (c1b.py, c2a.py, c3a1.py, c4a.py, and the validation script c5c.py). We'll keep it simple and step-by-step—like following a recipe to bake a cake—so even beginners can follow along. Each tutorial includes setup, running the code, what to expect, and tips for tweaking it.

These simulations are the "hands-on" part of the project, testing the EISA-RIA model by mimicking quantum and cosmic behaviors on your computer. They use PyTorch (a tool for building AI-like models) to crunch numbers and produce plots showing results like reduced chaos or wave predictions.

Before starting: Make sure you've set up the environment as described in the [README](../README.md). If you're new, run one script at a time!

## c1b.py: Recursive Entropy Stabilization Tutorial

This script simulates how noisy quantum states become more ordered over time, like cleaning a messy room step by step.

### Step-by-Step Guide

1. **Open the Script**: Find c1b.py in the repository and open it in a code editor (like VS Code) or run directly.
2. **Check Dependencies**: Ensure PyTorch, NumPy, and Matplotlib are installed (pip install torch numpy matplotlib).
3. **Understand the Code**: It creates a starting "noisy matrix" (like a scrambled puzzle), applies "quantum circuits" (twists and connects pieces), adds a bit of random noise (shakes it up), and optimizes to reduce "entropy" (messiness) while matching a target.
4. **Run the Script**: In your terminal, type `python c1b.py`. It will print progress every 100 steps (e.g., "Iter 100: Entropy 0.1400, Fidelity 0.8500, Loss 0.5000").
5. **What Happens**: Over 1000 steps, it evolves the system. Outputs include numbers (final entropy ~0.1133, reduction ~30%) and plots (lines showing messiness dropping, 3D paths).
6. **Expected Results**: Entropy drops from ~0.1633 to ~0.1133; fidelity (accuracy) reaches ~0.95. Plots show smooth curves—if not, check your setup.
7. **Tips for Tweaking**: Change `num_iterations=2000` for longer runs, or `eta=0.02` for more noise. Re-run with different seeds to see variations (average reduction stays ~30%, std <5%).

This ties to the paper's entropy minimization in Section V—reducing chaos to order! The Von Neumann entropy is calculated as  
\[
S_{VN} = -\sum_i \lambda_i \log \lambda_i,
\]  
where \( \lambda_i \) are the eigenvalues of the density matrix \( \rho \).

## c2a.py: Transient Fluctuations and Curvature Feedback Tutorial

This script models quick changes (fluctuations) that create curves in space, like ripples in water turning into waves.

### Step-by-Step Guide

1. **Open the Script**: Locate c2a.py.
2. **Check Dependencies**: Need PyTorch, NumPy, Matplotlib, SymPy (for checks), SciPy, Pandas (pip install torch numpy matplotlib sympy scipy pandas).
3. **Understand the Code**: It uses a "RNN" (recurrent network, like a memory loop) to evolve a field \( \phi \) over time, adds noise for realism, calculates "curvature" (bends), and detects jumps for waves (GW).
4. **Run the Script**: `python c2a.py`. It runs two modes (original high-freq, adjusted low-freq), printing steps (e.g., "Step 100: Curvature -1000000, Order Param 800").
5. **What Happens**: Simulates 1000+ steps, outputs averages from 10 runs: GW freq ~10^{17} Hz (original) or ~10^{-16} Hz (adjusted), curvature std ~5%, CMB deviation ~10^{-7}.
6. **Expected Results**: Plots show curves fluctuating then stabilizing; PDF report with averages and error bands. SNR checks detectability.
7. **Tips for Tweaking**: Set `num_runs=20` for more stats, or `tau_P=1e-20` to change frequencies. Use the PDF for visual review.

Links to paper Section V—fluctuations creating observable waves! The modified Dirac equation couples transients:  
\[
(i \gamma^\mu \partial_\mu - m + \phi) \psi = 0.
\]

## c3a1.py: Particle Spectra and Constant Freezing Tutorial

This script "freezes" values to predict particle properties, like cooling a liquid to form crystals with set patterns.

### Step-by-Step Guide

1. **Open the Script**: c3a1.py.
2. **Check Dependencies**: PyTorch, NumPy, Matplotlib, Pandas, SciPy (pip install torch numpy matplotlib pandas scipy).
3. **Understand the Code**: Optimizes a "potential" (energy landscape) with rotations, calculates mass differences and constants (like alpha for electromagnetism), and makes cloud plots for electrons.
4. **Run the Script**: `python c3a1.py`. Prints every 100 steps (e.g., "Iter 100: VEV 1.500, Potential -2.000, Fractal Ratio 5.778").
5. **What Happens**: Over 500 steps, values settle: masses differ by ~10^5, constants like \( \alpha \approx 0.00735 \) with <1% error.
6. **Expected Results**: Table of constants (errors <1%), plots of evolutions, 3D clouds, histograms.
7. **Tips for Tweaking**: Change `num_iterations=1000` for finer results, or `mu=-2.0` to alter potentials.

Relates to paper Section V—predicting particle masses from symmetries! The vacuum potential is  
\[
V(\Phi) = \mu^2 \|\Phi\|^2 + \lambda \|\Phi\|^4 + \kappa \Re(\Phi^\dagger \Phi) R.
\]

## c4a.py: Cosmic Evolution and Multi-Messenger Predictions Tutorial

This script simulates universe growth, like watching a balloon expand with ripples.

### Step-by-Step Guide

1. **Open the Script**: c4a.py.
2. **Check Dependencies**: PyTorch, torchdiffeq, NumPy, Matplotlib, SciPy (pip install torch torchdiffeq numpy matplotlib scipy).
3. **Understand the Code**: Solves "Friedmann" equations (universe expansion rules) with added densities and perturbations, plots growth and waves.
4. **Run the Script**: `python c4a.py`. Outputs like "Simulated late H: 0.84" and plots.
5. **What Happens**: Evolves scale factor a(tau), computes Hubble H ~0.8-1.0, GW peaks ~10^{-8} Hz, CMB deviations ~10^{-8}.
6. **Expected Results**: Plots of expansion, densities, spectra; compares Planck vs. local H0.
7. **Tips for Tweaking**: Adjust `Omega_v0=0.02` for different vacuums, or `tau_span` for longer times.

Connects to paper Section V—modeling cosmos with messages like waves/neutrinos! The Friedmann equation includes RIA densities:  
\[
H^2 = \frac{\Omega_m}{a^3} + \frac{\Omega_r}{a^4} + \Omega_\Lambda + \Omega_v.
\]

## c5c.py: Validation Code Tutorial

This script checks math foundations, like testing if your calculator adds correctly.

### Step-by-Step Guide

1. **Open the Script**: c5c.py.
2. **Check Dependencies**: SymPy, NumPy, SciPy, Matplotlib (pip install sympy numpy scipy matplotlib).
3. **Understand the Code**: Part 1 checks algebra rules (Super-Jacobi); Part 2 computes stats for model preference.
4. **Run the Script**: `python c5c.py`. Prints "Identity holds: True" for all, residual max <10^{-15}, log-difference ~2.3.
5. **What Happens**: Outputs text confirmations and two plots (heatmap and scatter).
6. **Expected Results**: All checks pass; figures match paper (residuals heatmap, posterior scatter).
7. **Tips for Tweaking**: Change `n_samples=1000000` for more precise stats.

Supports paper Appendices A & B—proving model solidity! Super-Jacobi identity:  
\[
[[B_k, B_l], F_i] + [[F_i, B_k], B_l] + [[B_l, F_i], B_k] = 0.
\]

## General Tips for All Scripts

- **Debugging**: If errors, check imports and seed fixes.
- **Visuals**: Scripts generate plots—save them for reports.
- **Links to Paper**: Each simulation ties to specific sections for deeper theory.

For questions, see [Issues](https://github.com/csoftxyz/RIA_EISA/issues). Happy simulating!