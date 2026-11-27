# Main Research Note: 1D Quartic Anharmonic Oscillator (Toy Example)

> Last updated: 2026-11-27  
> *Pedagogical toy example demonstrating `ResearchTree` structure, `reCheck.md` failure diagnosis, and non-destructive archiving.*

## 1. Research Question & Motivation

Evaluate the ground-state energy $E_0(\lambda)$ of the 1D quartic anharmonic oscillator across weak-to-intermediate coupling $\lambda \in [0, 1]$, and verify where Rayleigh–Schrödinger perturbation theory breaks down so we know when to pivot to a variational or diagonalization solver.

## 2. Core Model & Working Assumptions

- **Hamiltonian (natural units $\hbar = m = \omega = 1$):**

$$
H = \frac{p^2}{2} + \frac{1}{2}x^2 + \lambda x^4\,, \qquad \lambda \geq 0\,.
$$

- **Boundary conditions:** $\psi(x) \to 0$ as $|x| \to \infty$.
- **Regime of interest:** $\lambda \in [0, 1]$.

## 3. Conceptual Pivots & Preferred Scenario

- *Pivot 1:* Naive extension to high-order Rayleigh–Schrödinger perturbation series for $\lambda \sim \mathcal{O}(1)$ was **superseded** after `Phase_1/reCheck.md` documented asymptotic divergence of the perturbative series (`n!`-like coefficient growth). Moved to [`archived_naive_high_order_perturbation/`](archived_naive_high_order_perturbation/README.md).
- *Current preferred scenario:* Use first-order perturbation theory only as a weak-coupling sanity check ($\lambda \ll 0.1$) and transition to harmonic-oscillator basis diagonalization in Phase 2.

## 4. Phase Map

- [Phase 1: Perturbative Baseline & Breakdown](Phase_1/Phase_1_Perturbative_Baseline.md) — `completed (pivot triggered)`

## 5. Open Questions

- `[Needs check]` Determine minimum harmonic-oscillator basis cutoff $N_{\max}$ needed for $10^{-10}$ convergence at $\lambda = 1.0$.
