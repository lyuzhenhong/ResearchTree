# ResearchTree

> **ResearchTree** · [Research-Trellis](https://github.com/lyuzhenhong/Research-Trellis) · [Research-Skills](https://github.com/lyuzhenhong/Research-Skills) · [BlackHole-Env-Agent](https://github.com/lyuzhenhong/BlackHole-Env-Agent)

**A tree-structured, human-agent collaborative research workflow for organizing, understanding, verifying, and advancing long-horizon scientific research.**

## Why ResearchTree?

Chat-based AI assistance works for isolated questions, but breaks down over weeks or months of theoretical and computational research: assumptions drift across sessions, derivations lose provenance, failed branches disappear, and researchers lose visibility into what was actually checked.

`ResearchTree` addresses this by making a **human-readable, file-backed Markdown research tree** the primary substrate of long-horizon human-agent collaboration:

- **Understandability over black-box autonomy:** Every physical assumption, derivation, numerical setup, and failed check lives in structured workspace files so the researcher can inspect and intervene at key scientific decision gates.
- **Idea-check before tree growth:** New directions pass through `research-idea-check` (literature positioning + minimal physical model + first check) and an explicit **Researcher Decision Gate** before entering the formal research tree.
- **Non-destructive scientific pivots:** Superseded branches are moved to `archived_<topic>/` with explicit failure or pivot reasons—never silently overwritten.
- **Honest epistemic status:** Claims are separated into `Established`, `Inferred`, `Provisional`, `Needs check`, and `Superseded`, with strict anti-fabrication rules.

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
