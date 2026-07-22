# DSR Paper Writing Skill

A comprehensive Agent Skill for writing Design Science Research (DSR) papers in the Information Systems discipline.

## Overview

This skill provides section-by-section writing guidance for DSR papers, synthesized from foundational DSR publications:

- **Peffers et al. (2007)** — DSRM six-step process model (*JMIS*)
- **Hevner et al. (2004)** — Seven guidelines for DS research (*MISQ*)
- **Gregor & Hevner (2013)** — Knowledge contribution framework (*MISQ*)
- **Thuan et al. (2019)** — DSR research question typology (*CAIS*)
- **Walls, Widmeyer & El Sawy (1992)** — Information System Design Theory (ISDT), the alternative structuring convention many published DSR papers use in place of explicit DSRM activity labels (*ISR*)
- **Rai (2017)** and **Abbasi et al. (2024)** — the "computational design research" framing and citation convention for AI/ML-artifact DSR papers (*MISQ* / *ISR*)

The skill covers **three structuring conventions** side by side: the DSRM-activity-labeled convention (from Peffers et al.), the ISDT convention (Kernel Theory / Metarequirements / Metadesign / Testable Hypotheses, from Walls et al.), and a compressed back-half structure (no standalone Discussion or Conclusion section) common in computational/AI-artifact DSR papers — since all three appear regularly in published DSR papers and the right choice depends on target-venue house style, not on one being more rigorous than the other. See `section-guide.md` §6a, §5a, §11a, and `worked-examples.md` Cases 5-6.

## Structure

```
dsr-paper-writing/
├── SKILL.md                              # Main skill instructions
├── README.md                             # This file
└── references/
    ├── section-guide.md                  # Detailed section-by-section writing guide
    ├── research-questions.md             # DSR research question formulation guide + practical worksheet
    ├── checklist.md                      # Quality validation checklist + reviewer-objection playbook
    └── worked-examples.md                # Six fully worked examples: four DSRM entry points + one ISDT-structured case + one AI/computational-DSR case
```

## What's Included

### SKILL.md (Main Instructions)
- DSR paper structure overview mapping to DSRM activities
- Step-by-step writing workflow
- Key writing style conventions and citation patterns
- Common phrases and formulations

### Section Guide (`references/section-guide.md`)
- Detailed instructions for all 12 paper sections (Title through References)
- §5a: the "computational design research" framing (Rai 2017; Abbasi et al. 2024) for AI/ML-artifact DSR papers, and what it changes about citations, requirements tables, and evaluation rigor
- §6a: the ISDT-based structuring alternative (Walls et al. 1992) to DSRM-activity-labeled Methodology + Artifact Design
- §9.5: additional evaluation rigor for computational/predictive artifacts (multi-seed reporting, significance testing, component-level ablation)
- §11a: the compressed back-half structure (no standalone Discussion or Conclusion) used by some computational-DSR journal papers
- Requirements-table "Novelty" column technique; naming design principles memorably; quantifying business/economic value; the methodological "transfer table" technique
- Templates and patterns from published DSR literature
- Paragraph-level structure guidance for Introduction
- Evaluation method selection guidance
- Gregor & Hevner (2013) publication schema

### Research Questions Guide (`references/research-questions.md`)
- A practical 7-element worksheet (motivation → problem statement → RQ → approach → theory-in-use → activities → artifact) for constructing your own RQ from scratch
- Three ways to construct DSR research questions (problem-solving, gap-spotting, problematization), each with a real named published example and quote
- Complete typology of DSR RQ genres with patterns, including precise sub-genre frequency breakdowns (e.g., "how can we process?" vs. "how can we evaluate?")
- RQ strategy by target publication venue (conference vs. journal vs. dissertation)
- How RQs evolve during a project, illustrated with the source paper's own RQ split
- RQ templates by artifact type (construct, model, method, instantiation)
- Mapping RQs to Hevner's three DSR cycles
- Real examples from published papers

### Quality Checklist (`references/checklist.md`)
- Hevner et al. (2004) seven guidelines checklist
- DSRM process completeness check
- Knowledge contribution assessment (Gregor & Hevner 2013)
- Structural completeness checklist
- 14 common pitfalls to avoid, including statistical-rigor gaps and undifferentiated requirements tables in computational/AI-artifact papers
- Evaluation method selection guide, with a computational/ML-artifact rigor baseline (multi-seed reporting, significance testing, ablation)
- Anticipating reviewer questions: DSR vs. action research, and justifying non-linear DSRM sequencing

### Worked Examples (`references/worked-examples.md`)
- Four condensed, structure-preserving walkthroughs of real published DSR studies, one per research entry point (problem-, objective-, design-and-development-, and client/context-centered), drawn from Peffers et al. (2007)'s own DSRM validation cases
- A fifth walkthrough (Xia, Shen, Fan & Wang 2024, *JMIS*) showing the ISDT convention end-to-end: single Kernel Theory/Metarequirements/Metadesign/Testable Hypotheses table, merged Demonstration+Evaluation, standalone Limitations section, and zero citations to Peffers et al. (2007)
- A sixth walkthrough (Liu et al. 2025, *ISR*) showing a computational-DSR AI/ML artifact that combines the ISDT convention, the compressed back-half structure, and genre-specific rigor techniques (Novelty-tagged requirements table, named design principles, statistical significance testing, quantified economic value, a methodological transfer table) all at once
- Cross-case patterns: what stays constant across all six regardless of entry point or structuring convention, including that conventions stack rather than compete

## Usage

This skill follows the [agentskills.io](https://agentskills.io) specification and can be used with compatible AI agents.

### Quick Start
1. Download or clone this repository
2. Load `SKILL.md` as the main instruction file
3. Reference files in `references/` are loaded on-demand as needed

## Key Statistics from Literature Analysis

| Aspect | Finding |
|---|---|
| Most common motivation | Problem-solving (76.9%) |
| Papers using explicit RQs | 61.5% |
| Most common RQ type | "How can we...?" (76.9%) |
| Papers using kernel theories | 30.8% overall, 66.7% in MISQ |
| Most common artifact outputs | Instantiation (26.9%), Model (22.1%) |
| Most common evaluation mode | Mixed developmental+evaluative (37.5%) |

## License

MIT

## Author

Created by Oscar Jianing Xie for academic research use.
