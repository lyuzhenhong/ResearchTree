# Phase 1: Perturbative Baseline & Breakdown

> Draft derivations: [Phase_1_Drafts.md](Phase_1_Drafts.md) · Audit record: [reCheck.md](reCheck.md)

## Phase Goal

Derive the leading Rayleigh–Schrödinger corrections to $E_0(\lambda)$ and identify the coupling threshold where low-order perturbation theory ceases to be reliable.

## Active Model Setup

- **Physical equation:** $H \psi = E \psi$ with $H = \frac{1}{2}p^2 + \frac{1}{2}x^2 + \lambda x^4$.
- **Unperturbed basis:** Harmonic oscillator eigenstates $|n\rangle$ with $E_n^{(0)} = n + \frac{1}{2}$.
- **Conventions:** $\hbar = m = \omega = 1$.

## Task Checklist

- [x] Fix conventions and unperturbed matrix elements in `Phase_1_Drafts.md`
- [x] Derive first- and second-order ground-state energy corrections $E_0^{(1)}, E_0^{(2)}$
- [x] Check perturbative series behavior as $\lambda$ approaches $\mathcal{O}(1)$ in `reCheck.md`
- [x] Record researcher pivot decision to archive high-order perturbative expansion

## Summary of Findings

- `[Established]` First- and second-order expansion gives $E_0(\lambda) = \frac{1}{2} + \frac{3}{4}\lambda - \frac{21}{8}\lambda^2 + \mathcal{O}(\lambda^3)$.
- `[Established]` Already at $\lambda = 0.2$, the magnitude of the second-order term $|\frac{21}{8}\lambda^2| = 0.105$ is comparable to the first-order shift $\frac{3}{4}\lambda = 0.15$, demonstrating failure of fixed-order truncation outside $\lambda \ll 0.1$.
- `[Superseded]` Extending the bare power series to higher orders without resummation; archived in [`archived_naive_high_order_perturbation/`](../archived_naive_high_order_perturbation/README.md).
