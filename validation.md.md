# Validation Code (c5c.py): SymPy for Super-Jacobi and Bayesian Analysis

![Validation Code Image](https://github.com/user-attachments/assets/acd096e4-b875-4a9a-910e-12c059353351)

Welcome to the Validation Code page! This section covers c5c.py, a special script in the RIA_EISA repository that "double-checks" the math behind the project. It's not a simulation like the others (e.g., c1b.py), but a tool to confirm the model's foundations are solid. We'll explain it simply—think of it as a "quality control" test for the algebra and statistics in the paper, ensuring everything adds up correctly without errors.

c5c.py uses SymPy (a math symbol tool) for algebra checks and NumPy/Matplotlib for probability calculations. It's like running a spell-check on a story to make sure the plot makes sense.

## What is c5c.py?

c5c.py is the "proof checker" for two key parts of the paper:

- **Super-Jacobi Identities**: Math rules that ensure the EISA algebra (the project's core structure) is consistent and doesn't break.
- **Bayesian Analysis**: A stats method to compare models (RIA vs. standard cosmology) for explaining universe expansion puzzles (Hubble tension).

Why important? The paper claims the model is "near-perfect," but needs evidence. This script provides it: tiny errors in algebra (almost zero) and a score (~2.3) favoring the new model. It generates two figures (51: heatmap of tiny mistakes; 52: scatterplot of probabilities) mentioned in the appendices.

![Figure 51](https://github.com/csoftxyz/RIA_EISA/blob/main/51.png)  
![Figure 52](https://github.com/csoftxyz/RIA_EISA/blob/main/52.png)

## SymPy Part: Checking Super-Jacobi Rules

This is the first half of the script, verifying the algebra's balance (Appendix A in the paper).

### Step-by-Step Explanation

1. **Setup Basics**: Defines simple math blocks (Pauli matrices, like 2x2 grids) as "generators" (building pieces for EISA).  
   For example, the Pauli matrices:  
   \[
   \sigma_x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad
   \sigma_y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \quad
   \sigma_z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}.
   \]
   Bosonic generators \( B_k = \sigma_k / (2i) \); fermionic \( F_i = \sigma_i \).

2. **Swapping Rules**: Creates functions to "swap" these blocks (commutator: difference when swapped; anticommutator: sum when swapped).  
   Commutator:  
   \[
   [A, B] = A B - B A.
   \]
   Anticommutator:  
   \[
   \{A, B\} = A B + B A.
   \]

3. **Run the Check**: Loops through combinations (27 total) to calculate if the Super-Jacobi equation equals zero (balance achieved).  
   The Super-Jacobi identity:  
   \[
   [[B_k, B_l], F_i] + [[F_i, B_k], B_l] + [[B_l, F_i], B_k] = 0.
   \]

4. **Low-Level Test**: Uses symbols for exact math—outputs "True" if perfect.

5. **Bigger Test (8x8)**: Scales up to larger grids (like expanding a photo), adds tiny noise to test real-world stability, and measures "how close to zero" (residuals). Extended via Kronecker product:  
   \[
   B_8 = I_4 \otimes B_k + \epsilon \cdot \text{random}(8 \times 8),
   \]
   where \( \epsilon = 10^{-6} \), and norm of the sum < \( 10^{-15} \).

6. **Output**: Prints results (all True for small; residuals <10^{-15} for big) and a heatmap plot (Figure 51) showing error levels as colors.

In simple terms: Like checking if 1+2-3=0 for every combo—if yes, the rules work!

## Bayesian Part: Model Comparison for Hubble Puzzle

This is the second half, using stats to see if RIA is better than the old model (Appendix B).

### Step-by-Step Explanation

1. **Setup Scores**: Defines a "likelihood" function (how well data fits a guess) for RIA (adjustable) and standard model (fixed).  
   Log-likelihood:  
   \[
   \log \mathcal{L}(\theta | d) = -\frac{1}{2} \left( \frac{d - H_0(\theta)}{\sigma} \right)^2,
   \]
   where \( H_0 \) is simulated (e.g., 67.4 + 7.0 \Omega_{v0} for RIA), \( \sigma = 0.8 \), data \( d = 71.0 \).

2. **Fair Start (Prior)**: Assumes even chances for parameters (densities like \( \Omega_m \)). Flat prior: uniform over \( 0 < \Omega_m < 1 \), etc.

3. **Big Calculation**: Uses random sampling (500,000 tries) to average how good each model is (marginal likelihood).  
   Evidence:  
   \[
   Z = \int \pi(\theta) \mathcal{L}(\theta | d) \, d\theta,
   \]
   approximated via Monte Carlo.

4. **Compare**: Subtract scores to get difference (~2.3, meaning RIA wins).  
   Bayes factor: \( \log Z_{RIA} - \log Z_{\Lambda CDM} \approx 2.3 \).

5. **Plot It**: Generates a scatterplot (Figure 52) showing likely parameter spots, colored by probability.

Like betting on two horses: RIA gets a higher score for explaining speed differences in universe expansion.

## How Does This Fit the Project?

- **Ties to EISA**: Confirms the algebra (generators and rules) is error-free, so simulations built on it are trustworthy. EISA's triple superalgebra \( \mathcal{A}_{EISA} = \mathcal{A}_{SM} \times \mathcal{A}_{Grav} \times \mathcal{A}_{Vac} \) is validated.
- **Ties to RIA**: The Bayesian part shows RIA better fits real data (Hubble tension), supporting cosmic predictions in c4a.py.
- **Paper Links**: Directly supports Appendices A (algebra proof) and B (stats for H0). Figures 51 & 52 are from this script's output.
- **Why Useful?**: Proves the model isn't just theory—it's mathematically sound and statistically favored.

For the full picture, see the manuscript's Conclusion: "rendering the framework near-perfect."

## Running the Script: Quick Guide

1. **Setup**: Install SymPy, NumPy, SciPy, Matplotlib (pip install sympy numpy scipy matplotlib).
2. **Run**: `python c5c.py`—watch for "Identity holds: True" and "difference: 2.3".
3. **Outputs**: Text results + two plots (save them for reports).
4. **Tips**: Fix seed with np.random.seed(42) for same results every time. If errors, check library versions.

## Further Reading

- Manuscript Appendix A: Algebra details.
- Appendix B: Bayesian method.
- Questions? Post in [Issues](https://github.com/csoftxyz/RIA_EISA/issues).

Contributions welcome—add your test runs or improvements!