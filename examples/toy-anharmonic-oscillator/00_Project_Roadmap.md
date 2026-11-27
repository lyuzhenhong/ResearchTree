# Project Roadmap: 1D Quartic Anharmonic Oscillator

> Last updated: 2026-11-27  
> Main note: [Main Research Note.md](Main%20Research%20Note.md)

## Current Objective

Establish an analytically controlled weak-coupling baseline (Phase 1), document its breakdown regime explicitly, and transition to non-perturbative basis diagonalization (Phase 2).

## Active Model Assumptions

- Natural units $\hbar = m = \omega = 1$; quartic potential $\lambda x^4$ with $\lambda \geq 0$.

## Phase List

| Phase | Topic | Status | Decision Gate | Link |
| --- | --- | --- | --- | --- |
| Phase 1 | Perturbative Baseline | `completed` | Breakdown caught at $\lambda \gtrsim 0.1$; pivot approved | [Phase_1_Perturbative_Baseline.md](Phase_1/Phase_1_Perturbative_Baseline.md) |
| Phase 2 | Harmonic-Basis Diagonalization | `planned` | Pending basis-cutoff `N_max` spec | — |

## Archived / Superseded Directions

- [`archived_naive_high_order_perturbation/`](archived_naive_high_order_perturbation/README.md) — Superseded because the Rayleigh–Schrödinger series in $\lambda$ has zero radius of convergence (Bender–Wu asymptotic divergence).

## Major Open Questions

- Basis convergence rate at $\lambda = 1.0$ when switching to Hermite-polynomial matrix diagonalization.
