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
  version: '1.1'
  domain: Information Systems / Design Science Research
  sources: >
    Peffers et al. (2007) JMIS; Thuan et al. (2019) CAIS;
    Hevner et al. (2004) MISQ; Gregor & Hevner (2013) MISQ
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

For detailed section-by-section writing instructions, load `references/section-guide.md`.
For research question formulation guidance, load `references/research-questions.md`.
For the evaluation checklist, load `references/checklist.md`.
For four fully worked DSRM examples (one per research entry point, drawn from Peffers et al. 2007's own demonstration cases), load `references/worked-examples.md`.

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
- Always cite the foundational DSR references: Hevner et al. (2004), Peffers et al. (2007), Gregor & Hevner (2013)
- Cite kernel theories that inform artifact design
- Reference Hevner's three-cycle view (relevance, design, rigor) when describing the methodology

### Common Phrases and Formulations
- Problem motivation: "There is a need for...", "The lack of... has led to...", "Despite advances in..., the problem of... remains unsolved"
- Contribution framing: "We contribute a novel [artifact type] that...", "Our work extends the knowledge base by..."
- Artifact description: "The proposed [artifact] consists of...", "We design and develop...", "The architecture comprises..."
- Evaluation: "We evaluate the artifact by...", "The results demonstrate that...", "The artifact was assessed against..."

### Structural Conventions
- Explicitly state the research question(s) at the end of the Introduction
- Provide a "roadmap paragraph" at the end of the Introduction outlining the paper's structure
- Use a visual figure for the DSRM process model adapted to the specific research
- Include tables summarizing design requirements, evaluation criteria, and results
- End each major section with a transition to the next
