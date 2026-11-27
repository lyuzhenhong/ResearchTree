# Phase 1 Drafts: Rayleigh–Schrödinger Perturbation Theory

> Task file: [Phase_1_Perturbative_Baseline.md](Phase_1_Perturbative_Baseline.md)

## Notation & Input Relations

| Symbol | Meaning | Convention |
| --- | --- | --- |
| $a, a^\dagger$ | Ladder operators | $x = \frac{1}{\sqrt{2}}(a + a^\dagger)$ |
| $\|n\rangle$ | Unperturbed Fock states | $H_0 \|n\rangle = \left(n + \frac{1}{2}\right)\|n\rangle$ |
| $\lambda$ | Quartic coupling | $\lambda \geq 0$ |

## Derivation: First- and Second-Order Ground-State Energy

**Goal.** Obtain $E_0^{(1)}$ and $E_0^{(2)}$ for $V_{\rm int} = \lambda x^4$.

**Steps.** Expanding $x^4 = \frac{1}{4}(a + a^\dagger)^4$ acting on the ground state $|0\rangle$ yields

$$
x^4 |0\rangle = \frac{3}{4}|0\rangle + \frac{3}{\sqrt{2}}|2\rangle + \sqrt{\frac{3}{2}}|4\rangle\,.
$$

Therefore, the diagonal expectation value gives the first-order correction

$$
E_0^{(1)} = \lambda \langle 0 | x^4 | 0 \rangle = \frac{3}{4}\lambda\,.
$$

Using second-order Rayleigh–Schrödinger perturbation theory,

$$
E_0^{(2)} = -\sum_{n \neq 0} \frac{|\langle n | \lambda x^4 | 0 \rangle|^2}{E_n^{(0)} - E_0^{(0)}} = -\lambda^2 \left( \frac{(3/\sqrt{2})^2}{2} + \frac{(\sqrt{3/2})^2}{4} \right) = -\frac{21}{8}\lambda^2\,.
$$

Combining terms gives

$$
E_0(\lambda) = \frac{1}{2} + \frac{3}{4}\lambda - \frac{21}{8}\lambda^2 + \mathcal{O}(\lambda^3)\,.
$$

**Validity & Checks.** Recovering $E_0(0) = \frac{1}{2}$ holds identically. Since $|\Delta E_0^{(2)} / \Delta E_0^{(1)}| = \frac{7}{2}\lambda$, the series loses asymptotic accuracy well before $\lambda = 0.3$.
