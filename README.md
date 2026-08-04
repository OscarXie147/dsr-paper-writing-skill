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
- **Liu et al. (2025)** and **Chen et al. (2023)** — two contrasting computational-DSR journal examples (both *ISR*) used throughout to show that AI/ML-artifact conventions vary by paper, not by one fixed template
- **Larsen, Lukyanenko, Mueller, Storey, VanderMeer, Parsons & Hovorka (2025)** — the design science validity framework, a DSR-native alternative to the behavioral-science-borrowed internal/external/construct/conclusion validity taxonomy (*MISQ*)

The skill covers **three structuring conventions** side by side: the DSRM-activity-labeled convention (from Peffers et al.), the ISDT convention (Kernel Theory / Metarequirements / Metadesign / Testable Hypotheses, from Walls et al.), and a compressed back-half structure (fewer, differently-scoped sections than the textbook Discussion+Conclusion split) common in computational/AI-artifact DSR papers — since all three appear regularly in published DSR papers and the right choice depends on target-venue house style, not on one being more rigorous than the other. See `section-guide.md` §6a, §5a, §11a, and `worked-examples.md` Cases 5-7.

## Structure

```
dsr-paper-writing/
├── SKILL.md                              # Main skill instructions
├── README.md                             # This file
└── references/
    ├── section-guide.md                  # Detailed section-by-section writing guide
    ├── research-questions.md             # DSR research question formulation guide + practical worksheet
    ├── checklist.md                      # Quality validation checklist + reviewer-objection playbook
    ├── worked-examples.md                # Nine worked examples: four DSRM entry points + one ISDT-structured case + two contrasting AI/computational-DSR cases + two AI-DSR impediment-navigation cases
    ├── visual-elements.md                # Table-vs-prose decision logic + a 6-type figure taxonomy with style conventions
    └── images/                           # 10 real figures reproduced from Cases 5-7 for quick visual reference (see visual-elements.md for attribution)
```

## What's Included

### SKILL.md (Main Instructions)
- DSR paper structure overview mapping to DSRM activities
- Step-by-step writing workflow
- Key writing style conventions and citation patterns
- Common phrases and formulations

### Section Guide (`references/section-guide.md`)
- Detailed instructions for all 12 paper sections (Title through References)
- §5a: the "computational design research" framing (Rai 2017; Abbasi et al. 2024) for AI/ML-artifact DSR papers — flagged as a recent (2024+) convention, not a rigor requirement, with a pre-2024 counterexample; also Abbasi et al. (2024)'s six recurring AI-DSR review impediments with a preemption technique per impediment, the five-type artifact typology, the abstraction spectrum (compensatory logic for positioning novelty), and desirable traits (domain adaptation, sociotechnical alignment)
- §6a: the ISDT-based structuring alternative (Walls et al. 1992) to DSRM-activity-labeled Methodology + Artifact Design, including a variant where different design elements are grounded in different theories under one self-authored framework rather than a single kernel theory
- §9.4: the design science validity framework (Larsen et al. 2025) as a DSR-native alternative to the borrowed internal/external/construct/conclusion validity taxonomy — three knowledge-claim types (criterion, causal, context) each mapped to a validity subtype and evaluation procedure, a decision rule for which leaf-node validity type applies, a worked example (Koornneef et al. 2020), and guidance on layering it against traditional venue-expected validity language rather than replacing it
- §9.5: additional evaluation rigor for computational/predictive artifacts — multiple robustness-reporting and significance-testing options (multi-seed repetition vs. repeated cross-validation; Diebold-Mariano vs. Tukey-Kramer, etc.), component-level ablation, and an explanatory/exploratory-analysis convention
- §11a: two contrasting compressed back-half structures used by computational-DSR journal papers (dropping Discussion/Conclusion entirely, vs. keeping "Conclusion" but folding Limitations into it)
- Requirements-table "Novelty" column technique; naming design principles memorably; quantifying business/economic value; the methodological "transfer table" technique — all flagged as strong optional devices, not required components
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
- 15 common pitfalls to avoid, including statistical-rigor gaps, undifferentiated requirements tables in computational/AI-artifact papers, and unstated/unmatched validity claims (Larsen et al. 2025)
- Evaluation method selection guide, with a computational/ML-artifact rigor baseline (multi-seed reporting, significance testing, ablation)
- Anticipating reviewer questions: DSR vs. action research, and justifying non-linear DSRM sequencing

### Worked Examples (`references/worked-examples.md`)
- Four condensed, structure-preserving walkthroughs of real published DSR studies, one per research entry point (problem-, objective-, design-and-development-, and client/context-centered), drawn from Peffers et al. (2007)'s own DSRM validation cases
- A fifth walkthrough (Xia, Shen, Fan & Wang 2024, *JMIS*) showing the ISDT convention end-to-end: single Kernel Theory/Metarequirements/Metadesign/Testable Hypotheses table, merged Demonstration+Evaluation, standalone Limitations section, and zero citations to Peffers et al. (2007)
- A sixth walkthrough (Liu et al. 2025, *ISR*) showing a computational-DSR AI/ML artifact that combines the ISDT convention, the compressed back-half structure, and genre-specific rigor techniques (Novelty-tagged requirements table, named design principles, statistical significance testing, quantified economic value, a methodological transfer table) all at once
- A seventh walkthrough (Chen et al. 2023, *ISR*), deliberately written as a diff against the sixth — same journal, same computational-DSR family, but no Rai/Abbasi framing, multi-theory (not single-kernel-theory) grounding, a simpler requirements table, different robustness/significance-testing choices, and a third back-half compression variant — used to show these techniques are optional and vary, not a fixed checklist
- Cross-case patterns: what stays constant across Cases 1-7 regardless of entry point or structuring convention, including that conventions stack rather than compete, and that any single technique's frequency across the seven cases is a rough signal of how optional it is
- An eighth and ninth case (Etudo & Yoon 2024 and Li, Larsen & Abbasi 2020, both *ISR*/*MISQ*), a different kind of case: not DSRM-activity walkthroughs but impediment-navigation vignettes showing how each paper's positioning (artifact typology, abstraction spectrum) neutralized specific reviewer objections from §5a's six-impediment table

### Visual Elements (`references/visual-elements.md`)
- Table-vs-prose decision logic derived from every table in Cases 5-7: when content must be a table (numeric comparisons), when it must be paired with full prose either before or after (qualitative design-rationale tables), and when it should stay prose-only (motivating/scene-setting exposition)
- A 6-type figure taxonomy (theory→artifact framework diagrams, overall architecture diagrams, module-level diagrams, illustrative/concrete-example diagrams, empirical result charts, explanatory/interpretability visualizations), each with its typical position in the paper and its own visual grammar
- Cross-cutting style conventions: color as meaning (never decoration), the conditional "(Color online)" caption tag, noun-phrase caption titles with a separate "Note." line, sub-panel lettering, and why diagrams are hand-built while result charts stay deliberately plain
- A quick-reference table mapping paper section → typical figure/table type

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
