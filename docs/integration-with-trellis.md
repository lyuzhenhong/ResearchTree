# Integration with Research-Trellis

`ResearchTree` and [`Research-Trellis`](https://github.com/lyuzhenhong/Research-Trellis) solve complementary halves of long-horizon AI-native research:

- **ResearchTree is the body of the research:** what the scientific question is, why a calculation is being done, what assumptions hold, and what evidence supports each conclusion.
- **Research-Trellis is the orchestration scaffold:** what task a coding/research agent is currently authorized to execute, what specs/hooks are injected at session start, and how state passes across sessions via `handoff.md`.

## Responsibility Matrix

| Concern | Managed by `ResearchTree` | Managed by `Research-Trellis` |
| --- | --- | --- |
| Physical hypotheses, derivations, unit conventions | Yes (`Main Research Note.md`, `Phase_*/`) | No (links only) |
| Run commands, outputs, failed experiments, `reCheck.md` | Yes (`Phase_*/`) | No (concise pointer in `handoff.md`) |
| Task scope, authorization boundary, acceptance criteria | No | Yes (`.trellis/tasks/<task>/prd.md`) |
| Cross-model / cross-session execution snapshot | No | Yes (`.trellis/tasks/<task>/handoff.md`) |
| Project-wide verification & provenance spec | Informed by `methodology.md` | Enforced via `.trellis/spec/research/core/index.md` |

## Operational Protocol

1. **Before executing work:** Read `.trellis/tasks/<task>/handoff.md` (scope and breakpoint) and then load the relevant `Main Research Note.md`, `00_Project_Roadmap.md`, and active `Phase_k/` files via `research-tree-markdown`.
2. **After a result-bearing step or before pausing:** Update the durable `Phase_k/` record and `reCheck.md` **first**, then overwrite `.trellis/tasks/<task>/handoff.md` with a concise (<60 lines) pointer to those records.
3. **Never duplicate large tables or derivations inside `handoff.md`**, and never archive a Trellis task merely because a session ended—task completion requires explicit researcher sign-off.
