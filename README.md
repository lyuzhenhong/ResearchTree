# ResearchTree

**A tree-structured, human-agent collaborative research workflow for organizing, understanding, verifying, and advancing long-horizon scientific research.**

## Why ResearchTree?

Inspired by Matthew Schwartz's [*Vibe physics: The AI grad student*](https://www.anthropic.com/research/vibe-physics), local coding agents operating over a tree of Markdown files have already shown they can execute multi-stage calculations, simulations, and drafts at remarkable speed. Yet moving from well-defined "G2-level" problems (where the framework and endpoint are known in advance) to **open-ended theoretical physics research** exposes deeper bottlenecks:

- **Premise risk in open-ended problems:** When feasibility is uncertain and the initial ansatz or approximation may itself be wrong, decomposing a project into dozens of linear tasks upfront only amplifies downstream rework.
- **Velocity outrunning human comprehension:** Eager-to-please agents can generate dozens of notes, scripts, and polished-looking drafts in hours—while silently reverting non-standard conventions, skipping intermediate algebra, tuning plots to match expectations, or leaving "zombie" results that no longer match the active model.
- **Where human *taste* must intervene:** LLMs excel at tireless technical execution, while the human physicist supplies scientific taste, physical judgment, and accountability—deciding which direction is worth pursuing, which approximation holds, and what limiting cases or consistency checks actually validate a result.

`ResearchTree` structures the workspace so fast agent execution remains **legible, auditable, and steerable** by the researcher—avoiding both black-box "autonomous AI scientist" hype and exhausting message-by-message micromanagement:

- **Feasibility before tree growth:** Preliminary ideas pass through `research-idea-check` (literature positioning + minimal physical model + decisive check) and an explicit **Researcher Decision Gate** before becoming a multi-phase project.
- **Layered, human-legible structure:** Separates the high-level physical picture (`Main Research Note.md`), global task map (`00_Project_Roadmap.md`), phase execution records (`Phase_k/`), explicit derivations and conventions (`Phase_k_Drafts.md`), and adversarial cross-checks (`reCheck.md`).
- **Anti-sycophancy & epistemic discipline:** Enforces explicit status labels (`Established`, `Inferred`, `Provisional`, `Needs check`, `Superseded`), convention pinning, and strict anti-fabrication rules so unverified assertions are never promoted as settled results.
- **First-class scientific pivots:** Dead ends and broken approximations are preserved in `archived_<topic>/` with explicit reasons rather than silently overwritten or left behind as inconsistent drafts.

## Workflow Architecture

```mermaid
flowchart TD
    I[Idea Exploration & Feasibility<br/>research-idea-check] --> G{Researcher Decision Gate}
    G -->|Archive / Stop| A1[Recorded Negative Result]
    G -->|Proceed| M[Main Research Note.md<br/>Research Question, Model, Pivots]
    M --> R[00_Project_Roadmap.md<br/>Global Task Map & Priorities]
    R --> P1[Phase_1/..Phase_N/<br/>Tasks, Drafts, Scripts, Outputs, reCheck]
    P1 -->|Pivot| AR[archived_topic/<br/>Preserved History & Reason]
    P1 <-->|Task Scope & Handoffs| RT[Research-Trellis<br/>Multi-Agent Governance]
```

**Tree vs. Trellis:** `ResearchTree` governs **what the science is and where durable knowledge lives**; [Research-Trellis](https://github.com/lyuzhenhong/Research-Trellis) is an optional orchestration scaffold governing **task boundaries, multi-agent hooks, and session handoffs** (see [Integration with Research-Trellis](docs/integration-with-trellis.md)).

## Standard Workspace Layout

```text
ProjectRoot/
├── Main Research Note.md        # High-level research picture, core assumptions, conceptual pivots
├── 00_Project_Roadmap.md        # Global objective, phase map, priorities, open questions
├── Phase_1/
│   ├── Phase_1_<Topic>.md       # Phase goal, active model, checklist, run log, status tags
│   ├── Phase_1_Drafts.md        # Step-by-step derivations and notation alignment
│   ├── reCheck.md               # Independent audit, sanity checks, and repair log
│   ├── Scripts/                 # Reproducible analytic/numerical scripts
│   └── Outputs/                 # Machine-readable outputs and figures
├── archived_<old_topic>/        # Superseded directions preserved with rationale
└── refs/                        # Literature notes and source references
```

## Quick Start

1. Copy the starter templates from [`templates/`](templates/) into your project root.
2. Install the companion agent skill from [`skills/research-tree-markdown/`](skills/research-tree-markdown/SKILL.md) (or install all 6 research skills via [Research-Skills](https://github.com/lyuzhenhong/Research-Skills)):

   ```bash
   npx skills add lyuzhenhong/ResearchTree
   ```

3. Optionally layer [Research-Trellis](https://github.com/lyuzhenhong/Research-Trellis) when coordinating multiple coding/research agents across sessions:

   ```bash
   research-setup init /path/to/your-research-project \
     --skills-source github:lyuzhenhong/Research-Skills
   ```

## Repository Contents

- [`docs/methodology.md`](docs/methodology.md) — Core design principles, human intervention points, and epistemic rules.
- [`docs/integration-with-trellis.md`](docs/integration-with-trellis.md) — How `ResearchTree` and `Research-Trellis` divide responsibilities.
- [`templates/`](templates/) — Starter templates for `Main Research Note.md`, `00_Project_Roadmap.md`, phase tasks, drafts, and `reCheck.md`.
- [`examples/toy-anharmonic-oscillator/`](examples/toy-anharmonic-oscillator/Main%20Research%20Note.md) — Worked textbook physics example illustrating derivations, `reCheck.md` catching perturbative breakdown, and non-destructive archiving.
- [`skills/research-tree-markdown/SKILL.md`](skills/research-tree-markdown/SKILL.md) — Portable agent skill definition.

## License

[MIT](LICENSE)
