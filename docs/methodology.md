# ResearchTree Methodology

Building on the Markdown-tree workflow demonstrated in [*Vibe physics: The AI grad student*](https://www.anthropic.com/research/vibe-physics), `ResearchTree` organizes open-ended theoretical research so high-speed coding agents remain legible to the physicist—separating global physical assumptions, active derivations, numerical execution, and adversarial cross-checks while anchoring human scientific taste at explicit decision gates.

## 1. Entry Gate: Idea Check Before Formal Tree Construction

Before creating a multi-phase research tree, a preliminary scientific idea passes through [`research-idea-check`](https://github.com/lyuzhenhong/Research-Skills/blob/main/research-idea-check/SKILL.md):

1. Position the idea against existing literature to assess novelty and constraints.
2. Construct a minimal physical model and derive the decisive scaling or criterion.
3. Perform targeted analytical or numerical checks.
4. Present a self-contained feasibility report at the **Researcher Decision Gate**.

Only ideas that survive this check enter `Main Research Note.md` and `00_Project_Roadmap.md`.

## 2. Three-Tier Knowledge Hierarchy

| Tier | File(s) | Purpose | Update Cadence |
| --- | --- | --- | --- |
| Strategic | `Main Research Note.md` | Core physics question, model assumptions, conceptual pivots, open questions | On model changes or major milestones |
| Organizational | `00_Project_Roadmap.md` | Phase list, dependencies, current priority, archived directions | When phases open, complete, or pivot |
| Operational | `Phase_k/<Topic>.md`, `Phase_k_Drafts.md`, `reCheck.md` | Active model parameters, derivations, commands, outputs, independent audits | Before and after every result-bearing step |

## 3. Epistemic Status Vocabulary

Every substantive claim in a phase record or main note must carry an explicit status:

- **Established:** Supported by a checked derivation, executed run, or verified primary source.
- **Inferred:** Reasoned from existing project material without direct standalone verification.
- **Provisional:** Plausible working hypothesis awaiting derivation or numerical test.
- **Needs check:** Requires explicit derivation, convergence check, or literature comparison.
- **Superseded:** Replaced by a later approach; preserved for traceability.

Provisional or inferred claims must never be promoted silently into `Main Research Note.md` as settled conclusions.

## 4. Human Intervention Nodes

The workflow deliberately places the researcher at four high-leverage decision points rather than pursuing unguided autonomy:

1. **Direction Gate:** Approving the initial research question and roadmap after `research-idea-check`.
2. **Model & Approximation Gate:** Approving changes in physical equations, coordinate/unit conventions, or neglected effects.
3. **Audit Gate (`reCheck.md`):** Reviewing discrepancies, failed runs, and numerical convergence before accepting a phase result.
4. **Pivot & Archive Gate:** Deciding when to archive a failing branch (`archived_<topic>/`) and open a new phase.

## 5. Anti-Fabrication & Reproducibility Rules

- Never mark a run completed unless the command executed in the current environment, the user supplied the output, or the saved output file was directly inspected.
- For numerical work, always distinguish physical equations, dimensionless equations actually solved, code parameters, and diagnostic-only quantities.
- Record failed runs honestly (command, error, likely root cause) in the phase record and `reCheck.md`.
