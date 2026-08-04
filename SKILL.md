---
name: dsr-paper-writing
description: >
  Guide for writing Design Science Research (DSR) papers in Information Systems.
  Use when the user asks to write, draft, review, or structure a DSR paper,
  design science manuscript, or IS artifact-based research paper. Covers the
  complete DSRM six-step process (Peffers et al. 2007), Hevner et al. (2004)
  seven guidelines, Gregor & Hevner (2013) knowledge contribution framework,
  and DSR research question typology (Thuan et al. 2019). Provides section-by-section
  writing instructions, style conventions, common patterns, and evaluation checklists.
metadata:
  author: xiejianing147
  version: '1.8'
  domain: Information Systems / Design Science Research
  sources: >
    Peffers et al. (2007) JMIS; Thuan et al. (2019) CAIS;
    Hevner et al. (2004) MISQ; Gregor & Hevner (2013) MISQ;
    Walls, Widmeyer & El Sawy (1992) ISR; Xia, Shen, Fan & Wang (2024) JMIS;
    Rai (2017) MISQ; Abbasi et al. (2024) ISR; Liu et al. (2025) ISR;
    Chen et al. (2023) ISR; Larsen et al. (2025) MISQ
---

# Design Science Research Paper Writing Guide

A comprehensive, section-by-section guide for writing DSR papers in the Information Systems discipline, synthesized from foundational DSR literature.

## When to Use This Skill

Use this skill when the user asks to:

- Write or draft a Design Science Research paper
- Structure a DSR manuscript for journal or conference submission
- Review or improve an existing DSR paper's structure
- Formulate DSR research questions
- Plan the sections of an artifact-based IS research paper
- Prepare a DSR paper following the DSRM (Peffers et al. 2007) process
- Check a DSR paper against Hevner et al. (2004) seven guidelines

## Quick Reference: DSR Paper Structure

A DSR paper typically follows this structure, mapping to the DSRM six activities:

| Paper Section | DSRM Activity | Core Purpose |
|---|---|---|
| 1. Introduction | Activity 1: Problem Identification & Motivation | Define the problem, justify its importance, state RQs |
| 2. Literature Review / Related Work | (Rigor Cycle grounding) | Review knowledge base, position contribution |
| 3. Research Methodology | Activities 1-6 overview | Describe the DSR process model adopted |
| 4. Artifact Design & Development | Activity 2-3: Objectives + Design | Present the artifact's architecture and design rationale |
| 5. Demonstration | Activity 4: Demonstration | Show the artifact solving the problem |
| 6. Evaluation | Activity 5: Evaluation | Rigorously assess the artifact |
| 7. Discussion | (Synthesis) | Interpret results, discuss contributions and limitations |
| 8. Conclusion | Activity 6: Communication | Summarize contributions, future work |

**This table is one convention, not the only one.** A substantial share of published DSR papers — especially journal papers organized around a strong kernel theory — structure the same six activities differently:
- They ground Methodology + Artifact Design in **Walls, Widmeyer & El Sawy's (1992) ISDT** (Kernel Theory → Metarequirements → Metadesign → Testable Hypotheses) instead of naming DSRM activities in headers, and may never cite Peffers et al. (2007) at all.
- They merge Demonstration and Evaluation into one **"Experiments and Results"** (or similarly named) section, organized by hypothesis/proposition rather than as two DSRM-labeled sections.
- They pull **Limitations out as its own top-level section** between Discussion and Conclusion rather than a Discussion subsection.
- Some go further and **compress the back half into two sections instead of four** — either dropping "Discussion" and "Conclusion" entirely (e.g., "Contributions and Managerial Implications" → "Limitations and Future Research Directions"), or keeping a "Conclusion" heading but folding Limitations into it rather than giving it a separate heading — see `references/section-guide.md` §11a for both variants.

Both conventions are legitimate DSR; which one to follow should match your target venue's own recent publication pattern (check 2-3 recent papers from the target journal/conference, or from your advisor/committee, before committing to a structure). See `references/section-guide.md` §6a for the ISDT variant in detail, and `references/worked-examples.md` Case 5 for a full worked example.

**If your artifact is AI/ML-based** (an algorithm or learning system, not just a system that happens to call an ML library), see `references/section-guide.md` §5a on the "computational design research" framing (Rai 2017; Abbasi et al. 2024) — a citation and rigor convention that's become common in this space, though not the only way such papers get published (two contrasting real examples in `references/worked-examples.md` Cases 6-7). §5a also covers Abbasi et al. (2024)'s six recurring reviewer impediments for AI-related DSR (moving target, incommensurable perspectives, idiosyncratic instantiation, prediction dilemma, computation-over-representation, generative artifact divide) with a concrete preemption technique for each, plus the artifact typology (knowledge / data management / predictive / prescriptive / generative), the abstraction spectrum for positioning novelty, and the desirable-traits (domain adaptation, sociotechnical alignment) that reviewers of AI-DSR papers look for — see `references/worked-examples.md` Cases 8-9 for two published papers applying this to real reviewer objections.

**For the validity vocabulary in your Evaluation section**, see `references/section-guide.md` §9.4 on the design science validity framework (Larsen et al. 2025, *MISQ*) — a DSR-native alternative to the internal/external/construct/conclusion validity taxonomy borrowed from behavioral science, organized around three knowledge-claim types (criterion, causal, context) each mapped to a specific validity subtype, decision rule, and evaluation procedure, with guidance on when to layer it against the older four-validity vocabulary instead of replacing it.

For detailed section-by-section writing instructions, load `references/section-guide.md`.
For research question formulation guidance, load `references/research-questions.md`.
For the evaluation checklist, load `references/checklist.md`.
For nine worked examples, load `references/worked-examples.md`: seven fully worked DSRM cases (four from Peffers et al. 2007's own demonstration cases, one ISDT-structured journal example, two contrasting AI/computational-DSR journal examples), plus two impediment-navigation cases showing published AI-DSR papers overcoming specific reviewer objections via the §5a framework.
For guidance on when to use a table vs. prose, and what kind of figure belongs where (with real style examples), load `references/visual-elements.md`.

## Instructions

### Step 1: Identify the DSR Paper Type and Entry Point

Before writing, determine:

1. **Artifact type**: Construct, Model, Method, or Instantiation (Hevner et al. 2004)
2. **Knowledge contribution type** (Gregor & Hevner 2013):
   - **Improvement**: Known problem + New solution (most common, ~63.5%)
   - **Exaptation**: New problem + Known solution (~13.5%)
   - **Invention**: New problem + New solution (rare)
3. **Research entry point** (Peffers et al. 2007):
   - Problem-centered initiation (start from Activity 1)
   - Objective-centered initiation (start from Activity 2)
   - Design & development-centered initiation (start from Activity 3)
   - Client/context-initiated (start from Activity 4)

   For a real published example of each entry point, load `references/worked-examples.md`.

### Step 2: Formulate Research Questions

Load `references/research-questions.md` for the full DSR RQ typology and a practical seven-element worksheet for constructing your own RQ from scratch. Key patterns:

- **Process questions** (76.9% of DSR papers): "How can we [process/use/evaluate/represent/implement] X?"
- **Product questions** (19.2%): "Which [components/properties/requirements] define X?"
- **Knowledge questions** (2.9%): "What [prior/new knowledge] is available about X?"

### Step 3: Write Section by Section

Load `references/section-guide.md` for detailed instructions on each section. Follow the DSRM nominal sequence while adapting to your entry point.

### Step 4: Validate Against DSR Quality Criteria

Load `references/checklist.md` to verify the paper meets all seven Hevner guidelines and DSR publication requirements.

## Key Writing Style Conventions in DSR Papers

### Tone and Voice
- Use formal academic English; third person or inclusive "we" (common in IS)
- Balance technical precision with accessibility for both technical and managerial audiences (Hevner Guideline 7)
- Emphasize utility, novelty, and rigor throughout

### Citation Patterns
- Always cite Hevner et al. (2004) and Gregor & Hevner (2013) — these appear in essentially all DSR papers regardless of structuring convention
- Peffers et al. (2007) is near-universal but **not universal**: papers following the ISDT convention (see above) may instead ground the process in Hevner & Chatterjee (2010) plus Walls et al. (1992) and never cite Peffers at all. Check which your target venue favors rather than assuming Peffers is mandatory.
- Cite kernel theories that inform artifact design
- Reference Hevner's three-cycle view (relevance, design, rigor) when describing the methodology

### Common Phrases and Formulations
- Problem motivation: "There is a need for...", "The lack of... has led to...", "Despite advances in..., the problem of... remains unsolved"
- Contribution framing: "We contribute a novel [artifact type] that...", "Our work extends the knowledge base by..."
- Artifact description: "The proposed [artifact] consists of...", "We design and develop...", "The architecture comprises..."
- Evaluation: "We evaluate the artifact by...", "The results demonstrate that...", "The artifact was assessed against..."

### Structural Conventions
- Explicitly state the research question(s) at the end of the Introduction — this is the most consistent convention across both structuring traditions
- Provide a "roadmap paragraph" at the end of the Introduction outlining the paper's structure — common but not universal; some published papers rely on explicit numbered RQs instead and skip the roadmap sentence
- Use a visual figure for the DSRM process model adapted to the specific research (if following the DSRM-labeled convention); ISDT-convention papers instead use a table (Kernel Theory / Metarequirements / Metadesign / Testable Hypotheses) in place of a process figure
- Include tables summarizing design requirements, evaluation criteria, and results — but whether that content belongs in a table, in prose, or in both (and in which order) follows a real logic, not a default; see `references/visual-elements.md` Part 1
- End each major section with a transition to the next
