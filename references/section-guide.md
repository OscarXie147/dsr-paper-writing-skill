# DSR Paper Section-by-Section Writing Guide

Detailed instructions for writing each section of a Design Science Research paper, synthesized from Peffers et al. (2007), Thuan et al. (2019), Hevner et al. (2004), and Gregor & Hevner (2013).

---

## 1. Title

### Purpose
Convey the artifact, the problem domain, and the DSR nature of the work.

### Conventions
- Include the artifact name or type
- Optionally indicate the DSR methodology or approach
- Keep concise but descriptive (typically 10-15 words)

### Patterns from Literature
- "A Design Science Research Methodology for [Domain] Research" (Peffers et al. 2007)
- "Construction of [Artifact] for [Problem Domain]" (Thuan et al. 2019)
- "[Artifact Name]: A Design Science Approach to [Problem]"
- "Designing [Artifact] for [Context]: A Design Science Study"

---

## 2. Abstract

### Purpose
One-paragraph summary (150-250 words) covering the problem, approach, artifact, evaluation, and contribution.

### Required Elements
1. **Problem statement**: What problem does this research address?
2. **Motivation**: Why is this problem important?
3. **Approach**: What DSR methodology was followed?
4. **Artifact**: What was designed/developed?
5. **Evaluation**: How was the artifact evaluated?
6. **Key findings**: What are the main results?
7. **Contribution**: What does this paper contribute to knowledge?

### Template
```
[Problem context and motivation - 1-2 sentences]. [Gap or challenge - 1 sentence].
[Approach: "We follow the design science research methodology to..." - 1 sentence].
[Artifact description: "The [artifact type] incorporates/consists of..." - 1-2 sentences].
[Evaluation: "We evaluate the artifact through..." - 1 sentence].
[Results: "The results show/demonstrate that..." - 1 sentence].
[Contribution: "This research contributes to... by..." - 1 sentence].
```

### Style
- Use present tense for general claims, past tense for completed actions
- Include keywords: design science, artifact type, problem domain, evaluation method

---

## 3. Keywords

### Conventions
- 4-6 keywords
- Always include: "design science research" or "design science"
- Include: artifact type (e.g., "method", "framework", "instantiation")
- Include: problem domain terms
- Include: evaluation approach if distinctive

---

## 4. Introduction (DSRM Activity 1: Problem Identification & Motivation)

### Purpose
Define the research problem, justify the value of a solution, and present the research questions.

### Structure (typically 4-7 paragraphs)

#### Paragraph 1: Context and Importance
- Establish the broader research domain
- Cite recent work showing the domain's significance
- Use phrases like: "X has become a popular and distinctive research paradigm in..." (Thuan et al. 2019), "IS is an applied research discipline..." (Peffers et al. 2007)

#### Paragraph 2: Problem Statement
- Identify the specific problem within the domain
- Frame using one of three motivations (Thuan et al. 2019):
  - **Problem-solving** (76.9% of DSR papers): Identify a practical/design problem. "The lack of X has led to..." / "Despite advances, the problem of X remains..."
  - **Gap-spotting** (40.4%): Identify a literature gap. "There is a gap in..." / "Little research exists on..."
  - **Problematization** (2.9%): Challenge existing assumptions. "Current approaches assume X, but..."
- State the problem type: research challenge (36.5%), research gap (25%), research problem (16.3%), requirements (12.5%), or research opportunity (6.7%)

#### Paragraph 3: Significance and Motivation
- Explain why the problem matters (practical relevance + research relevance)
- Justify the value of a solution — this motivates the reader and the researcher (Peffers et al. 2007)
- "Justifying the value of a solution accomplishes two things: it motivates the researcher and the audience to pursue the solution, and helps understand the reasoning associated with the researcher's understanding of the problem" (Peffers et al. 2007)

#### Paragraph 4: Research Questions
- Explicitly state 1-4 research questions (61.5% of DSR papers use explicit RQs)
- Use the "How can we...?" pattern for process questions (most common)
- Format RQs prominently: indented, bold, or labeled (RQ1, RQ2, etc.)
- Example: "Based on the identified gap, we address the following research question: RQ: How can we construct [X] in line with [Y]?" (Thuan et al. 2019)

#### Paragraph 5: Contributions Preview
- Preview 2-4 contributions
- Structure: "By addressing this research question, we make [N] contributions: First,... Second,... Third,..."
- Contributions should include both knowledge and practical contributions

#### Paragraph 6: Paper Roadmap
- "We structure the paper as follows: In Section 2, we review... In Section 3, we develop... In Section 4, we describe..."
- This is a near-universal convention in DSR papers

### Writing Tips for Introduction
- Use the "funnel" approach: broad context → specific problem → research questions
- Explicitly position the work as design science research
- Reference Hevner et al. (2004) and/or Peffers et al. (2007) to signal the DSR paradigm
- Keep the Introduction to ~2-3 pages for journal papers, ~1-1.5 for conference papers

---

## 5. Literature Review / Related Work / Theoretical Foundation (Rigor Cycle)

### Purpose
Ground the research in the existing knowledge base; demonstrate the rigor cycle (Hevner 2007).

### Structure Options
DSR papers use various structures for this section:

#### Option A: Two-Part Structure (most common)
1. **Domain knowledge**: Review of the problem domain and application context
2. **DSR foundational knowledge**: Review of kernel theories, design principles, and prior artifacts

#### Option B: Three-Part Structure
1. **Problem domain background**
2. **Related artifacts and solutions** (what has been tried before)
3. **Theoretical foundations** (kernel theories informing design)

#### Option C: Analytical Framework (for methodology-focused DSR papers)
- Develop an analytical framework that guides the research
- "In order to answer our research question, we first develop an analytical framework to help focus and bound our data collection" (Thuan et al. 2019)

### Key Elements
- **Kernel theory identification**: 30.8% of DSR papers use kernel theories; 66.7% of MISQ papers use them
- **Prior artifact review**: Describe existing solutions and their limitations
- **Design principles from literature**: Extract principles that inform the new artifact's design
- **Gap reinforcement**: Conclude by reinforcing the gap identified in the Introduction

### Writing Tips
- Use a structured, systematic approach (Webster & Watson 2002 style)
- Create concept matrices or comparison tables for prior work
- Clearly distinguish between descriptive knowledge (Ω) and prescriptive knowledge (Λ) (Gregor & Hevner 2013)
- End with a clear statement of what is missing and how your work fills the gap

---

## 5a. If Your Artifact Is AI/ML-Based: The "Computational Design Research" Framing

### When this applies
Your artifact *is* an algorithm, model, or learning system (not a conventional IS artifact that merely happens to call an ML library as an implementation detail). Recent top-journal DSR papers in this space — e.g., Liu, Wang, Zhao, Lu, Huang, & Chen (2025, *ISR*) on a GNN-based retail forecasting method — explicitly position themselves as a named sub-genre rather than generic DSR, with its own anchor citations.

### Citation convention
In addition to the standard Hevner et al. (2004) / Gregor & Hevner (2013) / Peffers et al. (2007) or Walls et al. (1992) citations, add:
- **Rai, A. (2017). Editor's comments: Diversity of design science research. *MIS Quarterly*, 41(1), iii-xviii.** — the citation used to establish "computational design research" as a recognized, legitimate DSR variant.
- **Abbasi, A., Parsons, J., Pant, G., Sheng, O. R. L., & Sarker, S. (2024). Pathways for design research on artificial intelligence. *Information Systems Research*, 35(2), 441-459.** — the go-to methodological reference specifically for AI/ML-artifact DSR papers; cite it when you introduce your design rationale and again whenever you justify a specific "theory-guided design" choice.

A typical framing sentence: "Overall, in this computational design research (Rai 2017, [your AI-pathways citation]), on the basis of [your kernel theory], we propose a theory-guided design of a novel [method type] named [ARTIFACT] with [N] main modules."

**This citation convention is recent, not mandatory.** Abbasi et al. (2024) postdates most published AI-artifact DSR papers — e.g., Chen, Huang, Xiao, Zhang, & Zhao (2023, *ISR*), a deep-learning/attention-mechanism artifact for review-based sales prediction, cites only the standard Hevner et al. (2004) and Gregor & Hevner (2013) pairing ("As this study falls in the design science paradigm... a sound design rationale... is important for establishing a design science contribution") with no "computational design research" framing at all (see `worked-examples.md` Case 7). The Hevner/Gregor & Hevner pairing alone is always a safe, sufficient citation base for an AI-artifact DSR paper; add Rai (2017) and Abbasi et al. (2024) as a bonus signal of engagement with the most current methodological conversation, particularly if writing for a 2025+ submission — don't treat their absence in your own paper (or in older papers you're modeling yours on) as a rigor gap.

### Why this framing matters for your Evaluation and Design sections, not just your Introduction
Abbasi et al. (2024) argue that theory-guided abstraction "is the key to ensuring a healthy shelf life of IS design research papers in the high-velocity era of AI" — i.e., a specific architecture (this year's GNN variant, next year's transformer variant) will look dated within a few years, but a design grounded in a durable theoretical rationale (why the mechanism should work, not just that it did) remains a valid contribution regardless of which technical implementation eventually supersedes it. Practical implications:
- Do not let the Artifact Design section be *only* an architecture description — every module should trace back to a **named theory** (see §6a's Kernel Theory component), not just to "we found this worked better in preliminary experiments."
- Because reviewers of AI-artifact DSR papers are unusually alert to "is this just an application of an existing model to a new dataset," be explicit and honest about which pipeline components are genuinely novel vs. standard engineering (see the Novelty-column technique in §7.1 below) — this pre-empts the single most common desk-reject reason for computational DSR submissions.
- Your Evaluation needs the extra statistical rigor computational/ML reviewers expect — see §9.5.

### The Six Impediments and How to Preempt Each
Abbasi et al. (2024) distilled six recurring impediments from ~300 ISR manuscripts and 7 years of editors'-panel Q&A on AI-related design research. Each is a specific, recognizable reviewer move — know which one you're facing (or pre-empting) and which section of your paper is the right place to handle it. `worked-examples.md` Cases 8-9 show two papers doing this in practice.

| # | Impediment | What the reviewer says | Where to handle it in your paper | Concrete technique |
|---|---|---|---|---|
| I1 | **Moving target** — the SOTA shifted since you submitted | "The SOTA for X is no longer [abc]; recent work shows it's [xyz]-based" | Design & Development, via your abstraction level | Anchor the artifact to a **named theory or design framework** so the current architecture is presented as *one instantiation* of a durable design rationale, not the contribution itself (see abstraction spectrum below) — e.g., Li et al. (2020) framed their ML classifier as an instantiation of the **BOLT design theory**, so SOTA text-classification churn became irrelevant to the paper's actual claim |
| I2 | **Incommensurable perspectives** — conceptual-DSR reviewer vs. algorithmic reviewer give conflicting demands | One reviewer wants field studies/kernel-theory depth; another wants six more benchmarks and an ablation of the embedding layer | Explicitly state your position on the abstraction spectrum (below) early, so both reviewer types calibrate expectations to the same target | Don't try to satisfy both demands maximally — state which side of the spectrum you're closer to and let that be the shared reference point for what "enough" evaluation/theory looks like |
| I3 | **Idiosyncratic instantiation** — domain *application* mistaken for domain *adaptation* | "The paper needs stronger claims of generalizability"; "why does performance differ between case 1 and case 2?" | Literature Review (define the domain-specific problem characteristics) + Discussion (generalizability claims) | Show that the *characteristics of the problem* shaped specific design choices (domain **adaptation**), not just that you ran a generic pipeline on a new dataset (domain **application**) — see Desirable Traits below |
| I4 | **Prediction dilemma** — "so what" for predictive/prescriptive gains | "You're 5% more accurate than the benchmark — so what does that mean?" | Evaluation (link metric deltas to downstream use) + Discussion (operational utility) | Translate the performance delta into a stated **unit of impact** (user, firm, industry, society — see Necessary Characteristics below) via a user study, economic-value calculation, or field deployment metric, not accuracy/F1 alone — Lee & Ram (2024) paired their classifier with a user experiment showing higher trust/satisfaction, not just an accuracy gain |
| I5 | **Computation over representation** — knowledge/representation artifacts judged by computational-novelty norms | "This isn't necessary in the age of self-supervised foundation models" | Introduction/Literature Review — position the artifact type explicitly | Argue why the representation/knowledge artifact is a **prerequisite** for, not a competitor to, computational ML approaches — Etudo & Yoon (2024) positioned their belief ontology as an "essential first step" that any downstream detection model requires |
| I6 | **Generative artifact divide** — access/compute disparities + no objective way to evaluate generated output | "Please benchmark against the 65B-parameter version"; "how do you objectively measure output quality?" | Evaluation — state evaluation-metric choices and resource constraints explicitly | Be upfront about compute/access constraints as a scoping decision, not an oversight; combine human evaluation with whatever objective proxy metrics exist for your output type, and acknowledge subjectivity rather than claiming false objectivity |

**How to use this table**: don't try to preempt all six in every paper — identify which 2-3 are actually live risks for your specific artifact type (see Artifact Typology below) and address those explicitly; the rest are usually not a concern for a given submission.

### Artifact Typology — Positioning Your Contribution
Abbasi et al. (2024) group AI-related design artifacts into five types. State which type(s) your artifact is early in the Introduction or Literature Review — this is what lets reviewers apply the right evaluation norms instead of defaulting to whichever norms they personally favor (the root cause of I2 and I5):

- **Knowledge models**: conceptual models, ontologies (formal or lightweight), other knowledge representation/capture artifacts. Long IS tradition (modeling grammars, ontologies). Prone to I5 (computation over representation) — position as foundational/prerequisite work, not as a competitor to end-to-end learned models.
- **Data management artifacts**: address data quality, collection, curation for ML/AI use (e.g., the "5Cs": conceptualize, collect, curate, consume, control).
- **Predictive models**: forecast or classify from data — the closest to the "common task framework" world, most exposed to I1 (moving target) and I4 (prediction dilemma).
- **Prescriptive models**: recommend/optimize actions, not just predict outcomes (e.g., decision-support and resource-allocation artifacts). Same I4 exposure as predictive models; footnote a for Table 1/2 in Abbasi et al. (2024) — for these, swap "predict" → "prescribe" and "accurate" → "optimal" throughout your evaluation framing.
- **Generative models**: produce novel content (text, images, synthetic data) rather than a label or a score. Most exposed to I6 (access/compute divide, subjective evaluation).

A single paper's artifact often spans more than one type (e.g., a knowledge artifact feeding a predictive model, as in Etudo & Yoon 2024) — name each component's type explicitly rather than forcing the whole system into one label.

### The Abstraction Spectrum — A Compensatory Logic for Positioning Novelty
Abbasi et al. (2024) propose a single spectrum spanning both the formal-DSR view of abstraction and the IS-data-science view, running from **emergent design insights** (new problem formulations, salient design-related findings — no formal theory required) through **theory-guided design** (an existing kernel theory informs specific design choices) to **formal design theory/design principles** (Walls et al. 1992-style testable propositions).

- **The logic is compensatory, not additive**: a paper positioned farther left (emergent insights, no formal kernel theory) is not automatically weaker — but it needs to be stronger on *other* dimensions: novelty, depth of domain adaptation, interestingness, or methodological rigor. State explicitly where your paper sits and let that calibrate what reviewers should expect on the other dimensions.
- **For insight-heavy papers with no formal kernel theory**, Abbasi et al. (2024) suggest framing the contribution using the **"three I's"**: does the work push boundaries or offer a fresh perspective (**interestingness**)? are the implications for research/practice substantial (**impact**)? does it connect to and extend the IS cumulative tradition (**integration**)? Lee et al. (2024)'s Guided Diverse Concept Miner paper used exactly this framing — no kernel theory, but a novel 2×2 problem mapping plus three named desiderata (interpretability, diversity, relevance) carried the contribution.
- **For theory-guided or design-theory papers**, this is the same move as §6a's Kernel Theory / Metarequirements / Metadesign chain — being further right on the spectrum is what lets a paper survive SOTA churn (I1), since the contribution is the theory-guided design logic, not the specific architecture.

### Desirable Traits — Domain Adaptation and Sociotechnical Alignment
Two traits Abbasi et al. (2024) flag as what makes AI-related design research distinctively *IS* research rather than a CS/ML paper wearing an IS citation list:

- **Rich domain adaptation, not domain application.** Domain *application* is "we ran a general-purpose method on a new dataset." Domain *adaptation* is "the specific characteristics of this problem required specific, justified design choices." If you can't point to a design decision that exists *because of* your domain's characteristics (and would be wrong for a different domain), you're at risk of I3. Going "the last research mile" (Nunamaker et al. 2015) — deep contextualization, not just a new application context — is the standard reviewers increasingly hold papers to given how capable general-purpose foundation models have become.
- **Sociotechnical axis alignment.** Connect the artifact to IS's "axis of cohesion" (Sarker et al. 2019) — the interplay of people, process, and technology — rather than treating the artifact as a pure technical contribution. This includes considering **humanistic outcomes** (fairness, wellbeing, accessibility) alongside the more common **instrumental outcomes** (accuracy, efficiency, profit); Sarker et al. (2019) found humanistic outcomes underrepresented in published IS design research. Zhang & Xu (2024) is the paper's own example: a catastrophe-insurance fairness artifact that ties a technical contribution (fair risk-load allocation) to a humanistic one (disparate impact on already-vulnerable groups).

### Necessary Characteristics (Not Compensable by Any of the Above)
Abbasi et al. (2024) are explicit that artifact typology, the abstraction spectrum, and desirable traits are not a substitute for baseline requirements — they help you *position* a paper that already clears this bar, not excuse one that doesn't:
- **Novelty**, per Gregor & Hevner's (2013) improvement/exaptation/invention framing — still required regardless of where you sit on the abstraction spectrum.
- **Downstream impact**, stated in terms of a specific **unit of impact**: user/customer, functional area, firm, industry, economy, or society. Naming which unit your contribution operates at is itself useful — it's the direct answer to I4's "so what."

---

## 6. Research Methodology / Research Approach

### Purpose
Describe the DSR process model adopted and justify methodological choices.

### Required Elements

#### 6.1 DSR Paradigm Justification
- Explain why DSR is appropriate for this research
- Reference: Hevner et al. (2004), Peffers et al. (2007), or March & Smith (1995)
- "Design science... creates and evaluates IT artifacts intended to solve identified organizational problems" (Hevner et al. 2004, p. 77)

#### 6.2 DSRM Process Model
- Describe the six DSRM activities and how they map to your research:
  1. Problem identification and motivation
  2. Define objectives for a solution
  3. Design and development
  4. Demonstration
  5. Evaluation
  6. Communication
- Include a figure showing the DSRM process adapted to your research (see Peffers et al. 2007, Figure 1)
- Indicate which entry point you used

**Resources required per activity** (Peffers et al. 2007): each activity draws on a specific kind of input knowledge — naming it explicitly in your Methodology section shows reviewers you understand *why* the activity was feasible, not just *that* you did it.

| Activity | Resources required |
|---|---|
| 1. Problem identification & motivation | Knowledge of the state of the problem and the importance of its solution |
| 2. Objectives of a solution | Knowledge of the state of problems and current solutions (if any) and their efficacy |
| 3. Design and development | Knowledge of theory that can be brought to bear in a solution |
| 4. Demonstration | Effective knowledge of how to use the artifact to solve the problem |
| 5. Evaluation | Knowledge of relevant metrics and analysis techniques |
| 6. Communication | Knowledge of the disciplinary culture (i.e., the target venue's conventions) |

**Four real entry-point examples** (from Peffers et al. 2007's own demonstration cases — see `worked-examples.md` for the full walkthroughs):
- **Problem-centered** (start at Activity 1): the CATCH community-health data warehouse — researchers started from an observed practical problem (health data was too labor-intensive to gather) and moved forward through all six activities.
- **Objective-centered** (start at Activity 2): the MBA Technologies software-reuse measure — a client need (assessing reuse rates) directly defined the solution's objectives before any design work began.
- **Design-and-development-centered** (start at Activity 3): the CGUsipClient SIP video/voice application — an emerging technical standard already existed; the research began by designing an artifact around it, then retroactively justified problem relevance.
- **Client/context-initiated** (start at Activity 4): the Digia critical-success-chains (CSC) method — a client's request for a working solution came first; researchers applied rigor to the existing practical solution after the fact.

#### 6.3 Research Activities and Methods
- Describe specific methods for each DSRM activity
- Common modes of inquiry (Thuan et al. 2019): Developmental (51%), Mixed developmental+evaluative (37.5%), Evaluative only (3.8%)
- Describe data collection and analysis methods if applicable

#### 6.4 Evaluation Strategy Preview
- Preview the evaluation methods to be used
- Reference evaluation methods from Hevner et al. (2004): observational, analytical, experimental, testing, descriptive

### Writing Tips
- Include a visual process model figure — this is a DSR convention
- Clearly describe how iterations were handled
- Explicitly reference the DSRM and Hevner guidelines
- Keep this section focused on process, not results

---

## 6a. Alternative: ISDT-Based Structuring (Walls, Widmeyer & El Sawy 1992)

### When this applies
Many published DSR papers — particularly journal papers built around one strong kernel theory — do not write a standalone "Research Methodology" section describing the six DSRM activities at all. Instead they fold Methodology and Artifact Design (Section 7 below) into a single section organized around the **Information System Design Theory (ISDT)** components from Walls et al. (1992). This is not a deviation from DSR rigor; it is a parallel, equally legitimate convention. Peffers et al. (2007) may not be cited anywhere in such a paper.

### The Four ISDT Components
Present these as a single table early in the design section (this table often anchors the entire mid-paper structure):

| Component | What it contains | Maps to DSRM |
|---|---|---|
| **1. Kernel Theory** | The theory (or theories) that governs the design and from which everything else is derived | Grounds Activity 2-3 |
| **2. Metarequirements** | Design objectives inferred directly from the kernel theory — usually a numbered list (e.g., "the design should include four key elements suggested by kernel theory: (1)... (2)...") | Activity 2 (Objectives) |
| **3. Metadesign** | The concrete design elements/components that satisfy each metarequirement, stated in the same order and numbering as the metarequirements so the mapping is traceable at a glance | Activity 3 (Design & Development) |
| **4. Testable Hypotheses** | Hypotheses (H1, H2, ...) that the evaluation will test, each tied to one or more metarequirements/metadesign elements | Bridges into Activity 5 (Evaluation) |

### Structure pattern
1. **Kernel Theory subsection**: explain the theory's mechanism in enough depth that a reader unfamiliar with it can follow the design logic that follows. Do this even if the theory was already introduced narratively in the Literature Review — the ISDT subsection is a compressed, formal restatement, not a duplicate.
2. **Metarequirements subsection**: state each requirement as "the design should [X] (metarequirement N)," explicitly traceable to a specific mechanism in the kernel theory.
3. **Metadesign subsection**: for each metarequirement, state the concrete design choice that satisfies it, using matching numbering ("metadesign element N" answers "metarequirement N"). Follow with one dedicated subsection per design element for papers with several non-trivial components.
4. **Testable Hypotheses subsection**: state H1...Hn, each evaluable independently; this becomes the organizing spine for the Evaluation/Experiments section that follows (see §9 below).

### Writing Tips
- The one-table overview (all four components in one table, e.g. "Table 1") is a strong convention in this tradition — write it before drafting the four subsections, then expand each row into prose.
- Do not silently drop the DSRM's underlying logic just because you're not naming it: metarequirements still are Activity 2, metadesign still is Activity 3. If a reviewer trained on Peffers-style language asks "where is your objectives-of-a-solution section," you can point to Metarequirements.
- If your target venue/advisor's recent papers use this convention (check 2-3 of them), prefer it over forcing explicit "DSRM Activity 1-6" labels into your headers — matching the target venue's house style reduces reviewer friction more than textbook fidelity does.
- See `worked-examples.md` Case 5 for a full worked example of this convention end-to-end.

### Variant: One Framework, Multiple Theories (Instead of a Single Kernel Theory)
"Kernel Theory" does not have to mean *one* theory governing every requirement. Some papers instead build an overarching conceptual framework of their own (not itself a cited prior theory) and ground each individual design element in a *different* prior theory selected specifically for that element — e.g., Chen et al. (2023, *ISR*) organize four design components under a self-authored "process-granularity framework," but derive each component from a distinct theory (dual-process theory for one, the elaboration likelihood model for another, and so on), with a requirements table that has no separate "Metarequirements/Metadesign" column labels at all — just Indicator → Theoretical rationale → Challenge → Proposed solution (see `worked-examples.md` Case 7). Both patterns satisfy Hevner Guideline 5 (research rigor via proper theory use); pick whichever matches how many distinct theoretical mechanisms your design actually draws on — don't force a single kernel theory to cover requirements it doesn't really explain, and don't build an elaborate four-column Metarequirements/Metadesign table if a simpler three-column requirements table communicates the same traceability.

---

## 7. Artifact Design & Development (DSRM Activities 2-3)

### Purpose
Present the artifact's objectives, architecture, components, and design rationale.

### Structure

#### 7.1 Objectives of the Solution (Activity 2)
- Infer objectives from the problem definition
- Objectives can be quantitative or qualitative
- "The objectives should be inferred rationally from the problem specification" (Peffers et al. 2007)
- List as numbered design requirements or objectives
- Example: Present a table of design requirements (DRs) derived from the problem analysis — for whether this table should come before or after your prose argument, see `visual-elements.md` Part 1, Type B

**Optional "Novelty" column technique**: for computational/AI artifacts especially, a strong requirements table goes beyond Requirement → Solution and adds a third column that honestly labels each solution's novelty — e.g., "An application of GNN to this context (no noteworthy novelty)" for a standard-engineering choice versus "we propose a graph robustness loss and a graph contrastive loss, extending prior GSL research" for a genuinely new contribution (Liu et al. 2025, *ISR*). This preempts reviewers asking "which of these seven design choices is actually your contribution?" — a question DSR papers with all-technical requirements tables often cannot answer cleanly. Not every row needs to be novel; papers that honestly flag some rows as non-novel read as more credible, not less, on the rows that are.

#### 7.2 Artifact Design (Activity 3)
- Describe the artifact's overall architecture
- Present key design decisions and their theoretical justification
- Show how kernel theories informed the design
- Include visual representations: architecture diagrams, process flows, component models — for what kind of diagram goes where, and how to style it, see `visual-elements.md` Part 2 (types 1-3: theory→artifact framework diagrams, overall architecture diagrams, module-level diagrams)

#### 7.3 Artifact Components
- Detail each component of the artifact
- For methods: describe each step/phase
- For models: describe each element and their relationships
- For instantiations: describe the technical implementation
- For constructs: define and formalize each construct

#### 7.4 Design Principles (if applicable)
- Articulate generalizable design principles extracted from the design process
- Format: "For [context], use [mechanism] to achieve [outcome] because [rationale]"
- **Name each principle memorably**, in addition to the functional template — a short 2-4 word evocative label makes a principle citable and reusable by later researchers, the way a good pattern name works in software engineering. Real examples: "from pipeline to joint optimization" (jointly optimize stages that a prior paradigm treated as sequential and independent) and "spin and weave" (represent one entity with two distinct-role nodes to capture asynchronous/dual relationships) (Liu et al. 2025, *ISR*). An unnamed principle tends to get restated rather than cited by future papers; a named one gets cited by name.

### Writing Tips
- This is the core of a DSR paper — allocate significant space (often 30-40% of the paper)
- Balance technical detail with readability
- Use figures and tables extensively
- Trace each design decision back to requirements or theory
- "Conceptually, a design research artifact can be any designed object in which a research contribution is embedded in the design" (Peffers et al. 2007)

**Common mistake: narrating your research process instead of an idealized derivation.** A "problem → solution" narrative ("However, we encounter challenge Z... to tackle this, we design W...") is a good technique *within* Section 7 — it reads as a derivation rather than a flat list, and Liu et al. (2025, *ISR*) uses it throughout. But every "problem" it names must be a **theoretical, mathematical, or literature-documented limitation of an existing approach** — never your own empirical trial-and-error. Allowed: "conventional GCN, with its nature of low-pass filter [cite], can effectively explore positive relations but not negative ones" (a cited structural limitation of a prior method). Not allowed: "our first attempt at X underperformed in pilot testing, so we redesigned it as Y" (a research-diary account of your own process). None of Chen et al. (2023), Liu et al. (2025), or Xia et al. (2024) — the worked examples cited throughout this guide — mentions an abandoned hypothesis, a retracted finding, or a pilot-driven pivot anywhere in its Design section, even though real DSR projects go through exactly that. Section 7 presents the *idealized* top-down logic (theory → requirement → design); if your actual process included dead ends, that belongs in an internal research record, not the manuscript.

---

## 8. Demonstration (DSRM Activity 4)

### Purpose
Show the artifact solving one or more instances of the problem.

### Methods
- Case study application
- Proof of concept / prototype
- Simulation
- Experimental scenario
- Illustrative example

### Structure
1. Describe the demonstration context/setting
2. Show how the artifact was applied step by step
3. Present the outputs/results of the application
4. Include screenshots, output examples, or process traces as appropriate

### Writing Tips
- "Demonstrate the use of the artifact to solve one or more instances of the problem" (Peffers et al. 2007)
- The demonstration proves feasibility, not rigor — that comes in Evaluation
- **Merging with Evaluation is common, not exceptional**, particularly in quantitative/ML-artifact DSR papers where the same experimental run produces both a demonstration and its rigorous assessment. When merged, name the section something like "Experiments and Results" or "Demonstration and Evaluation" and organize it by hypothesis/proposition (see §6a Testable Hypotheses) or by experiment number (Experiment 1, 2, ...), each stating what it tests, how, and what it found — rather than keeping a separate "here the artifact is merely shown working" pass before the real evaluation.
- Include concrete examples with real or realistic data

---

## 9. Evaluation (DSRM Activity 5)

### Purpose
Rigorously assess how well the artifact supports a solution to the problem.

### Evaluation Methods (from Hevner et al. 2004)

| Method Type | Examples |
|---|---|
| Observational | Case study, Field study |
| Analytical | Static analysis, Architecture analysis, Optimization, Dynamic analysis |
| Experimental | Controlled experiment, Simulation |
| Testing | Functional (black box) testing, Structural (white box) testing |
| Descriptive | Informed argument, Scenarios |

### Structure

#### 9.1 Evaluation Design
- State evaluation criteria (linked to design objectives from Section 7.1)
- Describe evaluation method(s) chosen and justify the choice
- Describe participants, data, and measures
- **Justify data/sample selection theoretically, not just descriptively.** Don't merely report what data you used (size, source, time span) — argue *why* that specific data is a hard, informative test of your artifact's central claim. Example: a collaborative-sales-forecasting paper deliberately chose two product categories that appear unrelated on the surface, specifically to stress-test whether its method could detect the kind of non-obvious cross-category relations ("diapers and beer") the Introduction had already motivated as the paper's core contribution (Liu et al. 2025, *ISR*) — rather than picking an easy, already-known-to-be-related category pair. A reviewer's implicit question is always "why should I believe this dataset gives your method a fair, non-trivial test?" — answer it explicitly.

#### 9.2 Evaluation Execution
- Present how the evaluation was conducted
- Report data collection and analysis procedures

#### 9.3 Evaluation Results
- Present results against each design objective/requirement
- Use tables to map requirements to evaluation outcomes — these are numeric comparison tables (`visual-elements.md` Part 1, Type A): let the table carry the numbers and use surrounding prose only to interpret the pattern, not restate each cell
- Include quantitative metrics where applicable
- Include qualitative feedback where applicable

#### 9.4 Validity of Knowledge Claims (Threats to Validity)

Two validity vocabularies coexist in published DSR papers. The older one — internal, external, construct, and conclusion validity — was borrowed wholesale from behavioral-science psychometrics (Cook & Campbell 1979; Cronbach & Meehl 1955) and was built to evaluate measurement instruments, not artifacts; some DSR papers still use it (Baskerville et al. 2015 explicitly suggested importing internal/ecological validity into DSR). A newer, DSR-native alternative — the **design science validity framework** (Larsen, Lukyanenko, Mueller, Storey, VanderMeer, Parsons & Hovorka, 2025, *MIS Quarterly*, 49(4), 1267–1294) — was derived from the largest review of validity literature to date (~7,500 sources, 2,418 candidate validities) precisely because the borrowed taxonomy doesn't map cleanly onto DSR: DSR artifacts include abstract entities (theories, models, methods) with no analogue in a psychometric vocabulary built around measurement instruments, and the paper found that published DSR work mostly reports confusion-matrix metrics (precision/recall/F1) as if they were validity types, when they are only metrics that supply evidence *for* a validity type. Because the framework is this recent, most currently-published DSR papers won't cite it yet — check whether your target venue's recent papers still use the traditional four-validity language before committing to one vocabulary, though the two are largely compatible rather than competing (see the note at the end of this subsection).

**The framework: three knowledge-claim types, each mapped to a validity type.** Every DSR paper implicitly or explicitly makes one or more of three claim types about its artifact. State each claim explicitly in the Evaluation section — a claim that is never stated cannot be validated or credited as a contribution — then select the corresponding validity type:

| Claim Type | What it asserts | Prevalence in Larsen et al.'s sample of DSR papers | Validity Type → Subtypes |
|---|---|---|---|
| **Criterion claim** | The artifact provides some benefit/utility relative to an existing solution or process (the "state of the art," i.e., the criterion) | 100% — every DSR paper makes at least one | **Criterion validity** → *Criterion efficacy validity*, when the artifact and reference entity produce comparable outputs (instantiated artifacts) — split into **predictive validity** (pre-registered against reference data that comes into existence *after* the artifact/predictions) and **concurrent validity** (compared against same-period reference data; a standard train/validation/test split is a form of concurrent validity). Or *Criterion characteristic validity*, when the artifact is abstract or its output isn't directly comparable, so an expert/agent judges characteristics instead — split into **instance**, **theory**, **model**, and **method** validity depending on the kind of reference entity being compared against |
| **Causal claim** | A specific part/design feature of the artifact is what causes the claimed outcome | ~50% | **Causal validity** → *Causal efficacy validity* (compare the full artifact's output-level performance to a deliberately manipulated version missing that part — an ablation study, Newell 1975) or *Causal characteristic validity* (compare characteristics, e.g. expert-judged error counts, of the full vs. manipulated artifact) |
| **Context claim** | The claimed outcome holds in a specific sociotechnical setting, or generalizes across multiple settings | ~14% (likely undercounted — many papers have the supporting evidence but never state the claim) | **Context validity** → **Ecological validity** (evaluation setting closely resembles the real target sociotechnical system, e.g. in-situ action design research) or **External validity** (outcome replicated across *more than one* sociotechnical system, e.g. Zaitsev & Mankinen 2022's financial-literacy app, built and evaluated in Cambodia, then re-validated after adaptation in Nepal) |

**Decision rule**: causal claims presuppose that a criterion claim has already been established (in the same study or an earlier one); context claims presuppose either a criterion or a causal claim. Follow your claim type down to a single applicable leaf-node validity type — one validated leaf node is sufficient evidence for that claim; don't stack validity types onto the same claim just to appear more rigorous.

**Worked example** (from the source paper): Koornneef et al. (2020) built a prototype for retrieving aircraft-maintenance troubleshooting information and claimed it retrieves relevant information faster than the industry's manual-search practice — a criterion claim. Because the prototype and manual search both produce a comparable output (relevant issue information) and no future-prediction element was involved, this is **criterion efficacy validity, concurrent subtype**, evaluated via an experiment measuring search time for maintenance trainees using each method. Had the authors wanted a deeper contribution, they could have added a causal claim by ablating prototype components to identify which one drove the speed gain (**causal efficacy validity**) — showing the framework works prospectively, to design an evaluation, as well as retrospectively, to analyze one that already exists.

**Practical suggestions distilled from the paper**:
- State every knowledge claim explicitly rather than leaving validity implicit in the results narrative.
- Make claims commensurate with your contribution — one well-supported criterion claim is sufficient for a genuinely novel artifact; add causal or context claims only when they deepen the contribution, not to pad the section.
- Validate every claim you state: asserting a causal claim without ablation-style evidence is exactly the gap reviewers flag.
- Intermediate/iteration-stage claims can be validated informally (convenience samples, an easy-to-obtain criterion); the final/public version of the artifact needs rigorous summative validation.

If your target venue's recent papers still expect the traditional four-validity vocabulary, treat the two as layered rather than as a choice: causal efficacy validity (ablation) is what internal validity was informally doing for artifact evaluation, and external/ecological validity above reuse the same labels the traditional taxonomy already has — add the newer framework's vocabulary on top of venue convention rather than replacing it where reviewers expect the older terms. See §9.5 below for how to execute the ablation experiments that supply causal efficacy validity evidence for computational/predictive artifacts, including repeated runs and significance testing.

#### 9.5 Additional Rigor for Computational/Predictive Artifacts
If your artifact is an algorithm, model, or predictive system evaluated by quantitative performance metrics (accuracy, error rates, etc.), reviewers at top IS journals expect more than a single-run comparison table. Standard techniques worth adopting:
- **Repeat runs, report variability**: whatever the source of randomness in your evaluation, don't report a single point estimate. Two established ways to do this, pick whichever fits your artifact: (a) for stochastic training (most deep-learning artifacts), repeat each experiment multiple times with different random seeds (e.g., 10 runs) and report mean and standard deviation (Liu et al. 2025, *ISR*); (b) repeated cross-validation — e.g., five independent runs of 10-fold cross-validation, yielding 50 estimates per setting (Chen et al. 2023, *ISR*) — works even for methods without seed-sensitive stochastic training. Either way, a benchmark that "wins" by a margin smaller than its own run-to-run variance is not a convincing result.
- **Statistical significance testing**: don't rely on the raw metric gap alone to claim superiority over benchmarks — use an appropriate test for your comparison structure and report the significance level explicitly. Examples actually used in published DSR papers: the Diebold-Mariano test for forecasting-accuracy comparisons with Bonferroni correction across multiple benchmarks (Liu et al. 2025, *ISR*); Tukey-Kramer post-hoc pairwise comparison after an omnibus test, reporting the result at a stated significance level (e.g., "statistically significant at the 0.001 level") (Chen et al. 2023, *ISR*); a paired t-test or Wilcoxon signed-rank test for simpler paired comparisons. Which specific test is standard varies by subfield — check what comparable recent papers in your target venue use rather than defaulting to one by habit.
- **Ablation experiments mapped one-to-one to design components**: structure separate experiments (or a single subsection explicitly named "Ablation Analysis") so each isolates exactly one design decision — e.g., "Experiment 2: swap our component for N alternative strategies" (Liu et al. 2025) or "remove each of its four core mechanisms one at a time, yielding four variants" (Chen et al. 2023) — so that each result functions as direct evidence for (or against) one specific claim in your Design Rationales/requirements table (§7.1), not just overall performance. This is the quantitative-artifact equivalent of testing each Testable Hypothesis (§6a) individually.
- **Add an interpretability/exploratory-analysis subsection tying model behavior back to the theory.** Beyond the raw accuracy comparison, both computational-DSR examples in `worked-examples.md` (Cases 6-7) add a distinct subsection — named "Explanatory Analyses" or "Exploratory Analysis" — that visualizes what the model actually learned (attention weights, learned graph structure, embedding projections) and checks whether that learned behavior matches what the grounding theory predicted (e.g., "did the timeliness-attention mechanism actually learn to weight recent reviews higher, as the dual-process theory implies it should?"). This is a distinct, recurring convention for computational-DSR papers, not just a stylistic flourish — it is what lets you claim the theory did real explanatory work rather than just motivating the architecture on paper, and top-journal reviewers of AI-artifact DSR papers increasingly expect it alongside the pure accuracy tables. For what these visualizations typically look like (plain scatter/heatmap style, functional two-color coding), see `visual-elements.md` Part 2, Type 6.
- **Sensitivity analysis on key hyperparameters**: at minimum mention (even if detail is pushed to an appendix) that you checked robustness to the hyperparameters most central to your method's novel mechanism, not just standard training hyperparameters.

### Writing Tips
- "Observe and measure how well the artifact supports a solution to the problem" (Peffers et al. 2007)
- Compare objectives (Activity 2) to actual results — if using the ISDT convention (§6a), compare results to the stated Testable Hypotheses instead
- "At the end of this activity, researchers can decide whether to iterate back to Activity 3 to improve the artifact or continue to communication" (Peffers et al. 2007)
- Evaluation rigor is critical — Hevner Guideline 3 requires "rigorous demonstration via well-executed evaluation methods"
- See the note in §8 above: if this section is merged with Demonstration into one "Experiments and Results" section, structure it by hypothesis/experiment rather than repeating a separate feasibility pass

---

## 10. Discussion

### Purpose
Interpret results, articulate contributions, discuss implications, and acknowledge limitations.

### Structure

#### 10.1 Summary of Findings
- Briefly restate the problem and how the artifact addresses it
- Summarize key evaluation results

#### 10.2 Contributions
Structure contributions using Gregor & Hevner's (2013) framework:

- **Knowledge contributions**: New prescriptive knowledge (Λ) — design principles, design theory
- **Artifact contributions**: The artifact itself as a contribution
- **Methodological contributions**: Novel methods or processes developed

Position the contribution type:
- Improvement (known problem, new solution) — most common
- Exaptation (new problem, known solution)
- Invention (new problem, new solution)

**Arguing methodological contribution with a "transfer table"**: a Methodological contribution claim is more convincing when you show — not just assert — that your technique generalizes beyond your own artifact. One effective device is a table mapping each core technical strategy you developed to *other, clearly unrelated* application contexts where it could plausibly be reused, with one sentence of concrete inspiration per context (e.g., a retail-forecasting paper's graph-learning strategy applied to "healthcare: obtaining a robust brain-connectivity graph" and "finance: exploring lagged supplier-customer influences") (Liu et al. 2025, *ISR*). This does double duty: it substantiates the methodological-contribution claim in this subsection, and it gives Implications for Research (§10.3) concrete, non-generic future-research directions instead of a vague "future research could extend this."

#### 10.3 Implications for Research
- How does the work extend the knowledge base?
- What new research directions does it open?
- How do the design principles generalize?

#### 10.4 Implications for Practice
- How can practitioners use the artifact?
- What practical value does it provide?
- DSR should always address practical relevance (Hevner Guideline 2)
- Consider a concrete illustrative diagram using real, recognizable products/entities (not abstract "Node A/Node B" placeholders) to make an abstract downstream benefit intuitive for a practitioner reader — see `visual-elements.md` Part 2, Type 4

**Quantifying business value (for performance-improvement artifacts)**: when your artifact's benefit is an improvement in a measurable performance metric (forecast accuracy, error reduction, processing time, etc.), translating that improvement into an estimated monetary value is far more persuasive to both reviewers and practitioners than reporting the metric improvement alone. Pattern: (1) define a cost/value function that converts prediction error (or the relevant metric) into a currency amount — e.g., under-prediction incurs lost-profit opportunity cost, over-prediction incurs excess inventory/logistics cost; (2) compute the total value difference between your artifact and the best benchmark on your actual test data; (3) extrapolate to 2-4 realistic deployment scenarios of increasing scale (e.g., current test scope → full year → all products → all locations) to show the practical magnitude (Liu et al. 2025, *ISR*, estimated over RMB 250 million in annual value versus their best benchmark at full-deployment scale). State your extrapolation assumptions explicitly (e.g., "we do not account for heterogeneity across time periods, products, or locations") so the estimate reads as a disciplined lower/order-of-magnitude bound, not an inflated marketing claim.

#### 10.5 Limitations
- Limitations of the artifact
- Limitations of the evaluation
- Scope boundaries
- Generalizability concerns

**Standalone section option**: in journal-length DSR papers, Limitations is frequently pulled out as its own top-level section (placed between Discussion and Conclusion) rather than kept as a Discussion subsection, sometimes with its own named sub-limitations (e.g., "Limitations: Data Quality," "Limitations: Generalizability"). This is more common the longer and more empirical the paper is; short conference papers under tight page limits more often fold it into Discussion as shown above. Match whichever your target venue's recent papers do.

### Writing Tips
- Explicitly address both knowledge and practical contributions
- Reference Gregor & Hevner (2013) knowledge contribution framework when positioning contributions
- Be candid about limitations — this demonstrates research maturity
- Connect back to the research questions stated in the Introduction

---

## 11. Conclusion (DSRM Activity 6: Communication)

### Purpose
Communicate the problem, artifact, utility, novelty, design rigor, and effectiveness.

### Required Elements
1. Restate the research problem and motivation (1 sentence)
2. Summarize the artifact and approach (1-2 sentences)
3. Highlight key contributions (2-3 sentences)
4. Future work directions (2-3 sentences)
5. Closing statement on broader impact (1 sentence)

### Writing Tips
- Keep concise: typically 1-1.5 pages
- Do not introduce new information
- "Communicate the problem and its importance, the artifact, its utility and novelty, the rigor of its design, and its effectiveness" (Peffers et al. 2007)
- End with a forward-looking statement about future research or practical deployment

**Why the whole paper's structure follows Activity 6**: Peffers et al. (2007) note that the DSRM's six activities can be used directly to structure the entire paper, "just as the nominal structure of an empirical research process (problem definition, literature review, hypothesis development, data collection, analysis, results, discussion, and conclusion) is a common structure for empirical research papers." In other words, Communication isn't just the final section — it's the reason the other 11 sections of this guide exist in the order they do. If you're ever unsure how to structure a section, ask which DSRM activity it communicates and follow that activity's own logic (objective → method → result).

---

## 11a. Alternative: Compressed Structure (No Standalone "Discussion," or No Standalone "Conclusion")

### When this applies
Some published top-journal DSR papers — again, particularly computational/AI-artifact ones (§5a) — go further than pulling Limitations into its own section (§10.5): they drop "Discussion" and/or "Conclusion" as headers. This compression takes more than one form in practice, so treat the pattern (fewer, differently-scoped back-half sections) as the convention, not any one exact section-name combination:
- **Two sections, no "Conclusion" at all**: Liu et al. (2025, *ISR*) structures its back half as just **"Contributions and Managerial Implications"** (merging §10.2 Contributions and §10.4 Implications for Practice, with Implications for Research folded into the Contributions prose) followed directly by **"Limitations and Future Research Directions"** — then straight to Acknowledgments and References. No section anywhere is titled "Discussion" or "Conclusion."
- **Two sections, Limitations folded into "Conclusion" instead of pulled out**: Chen et al. (2023, *ISR*) uses **"Contributions and Implications"** (same merge as above) followed by a section literally titled **"Conclusion"** that contains both the closing summary paragraph *and* the limitations/future-work discussion, with no separate "Limitations" heading at all (see `worked-examples.md` Case 7). Here "Conclusion" survives as a label, but it absorbs what §10.5 treats as a separable Limitations section.

### Why this is still fully rigorous
Every element this guide's §10-§11 calls for is still present in both variants — contributions are positioned using Gregor & Hevner's (2013) framework, practical implications are addressed in depth, and limitations plus future work close the paper — they are simply distributed across two differently-named, differently-scoped sections rather than four (Discussion → 10.1-10.5 → Conclusion). The Abstract does much of the job a fuller Conclusion section would otherwise do (restating problem, artifact, evaluation, and contribution in one paragraph), which is one reason this compression works: nothing is lost, it's just not repeated a second time at the end.

### Writing Tips
- If you use either compressed variant, make sure your Abstract is doing real summarizing work (see §2) — it is now the *only* place (or one of very few places) a skimming reader gets the full problem→artifact→contribution arc restated concisely.
- This convention pairs naturally with the ISDT convention (§6a) and the merged Demonstration+Evaluation convention (§8-§9): the more a paper leans on ISDT/experiment-numbered structuring throughout, the more likely its back half is also compressed this way. Check your target venue's recent papers for the pattern as a set, not section-by-section.
- Which of the two variants to use (or whether to keep the full four-section Discussion+Conclusion structure) is a venue-matching decision, not a rigor decision — check what your target venue's own recent papers do rather than picking a variant because it looks more modern.
- Do not compress the structure just to save space if your target venue's recent papers don't do this — under-differentiating Discussion from Conclusion in a venue that expects both is more often read as sloppy than efficient.

---

## 12. References

### Key References to Always Cite in a DSR Paper

- Hevner, A. R., March, S. T., Park, J., & Ram, S. (2004). Design science in information systems research. MIS Quarterly, 28(1), 75-105.
- Peffers, K., Tuunanen, T., Rothenberger, M. A., & Chatterjee, S. (2007). A design science research methodology for information systems research. Journal of Management Information Systems, 24(3), 45-77.
- Gregor, S., & Hevner, A. R. (2013). Positioning and presenting design science research for maximum impact. MIS Quarterly, 37(2), 337-355.

### Additional Common References
- March, S. T., & Smith, G. F. (1995). Design and natural science research on information technology. Decision Support Systems, 15(4), 251-266.
- Hevner, A. R. (2007). A three cycle view of design science research. Scandinavian Journal of Information Systems, 19(2), 87-92.
- Gregor, S., & Jones, D. (2007). The anatomy of a design theory. Journal of the AIS, 8(5), 312-335.
- Walls, J. G., Widmeyer, G. R., & El Sawy, O. A. (1992). Building an information system design theory for vigilant EIS. Information Systems Research, 3(1), 36-59.
- Nunamaker Jr, J. F., Chen, M., & Purdin, T. D. (1990). Systems development in information systems research. Journal of Management Information Systems, 7(3), 89-106.

### For AI/Computational-Artifact DSR (see §5a)
- Rai, A. (2017). Editor's comments: Diversity of design science research. MIS Quarterly, 41(1), iii-xviii.
- Abbasi, A., Parsons, J., Pant, G., Sheng, O. R. L., & Sarker, S. (2024). Pathways for design research on artificial intelligence. Information Systems Research, 35(2), 441-459.
- Sarker, S., Chatterjee, S., Xiao, X., & Elbanna, A. (2019). The sociotechnical axis of cohesion for the IS discipline: Its historical legacy and its continued relevance. MIS Quarterly, 43(3), 695-719.
- Nunamaker Jr, J. F., Twyman, N. W., Giboney, J. S., & Briggs, R. O. (2015). Creating high-value real-world impact through systematic programs of research. MIS Quarterly, 39(2), 343-348.
- Examples cited in §5a's impediment table and `worked-examples.md` Cases 8-9:
  - Etudo, U., & Yoon, V. Y. (2024). Ontology-based information extraction for labeling radical online content using distant supervision. Information Systems Research, 35(1), 203-225.
  - Li, J., Larsen, K., & Abbasi, A. (2020). TheoryOn: A design framework and system for unlocking behavioral knowledge through ontology learning. MIS Quarterly, 44(4), 1733-1772.
  - Lee, K., & Ram, S. (2024). Explainable deep learning for false information identification: An argumentation theory approach. Information Systems Research, 35(2), 890-907.
  - Lee, D., Cheng, Z., Mao, C., & Manzoor, E. (2024). Guided diverse concept miner (GDCM): Uncovering relevant constructs for managerial insights from text. Information Systems Research (Articles in Advance). https://doi.org/10.1287/isre.2020.0494
  - Zhang, N., & Xu, H. (2024). Fairness of ratemaking for catastrophe insurance: Lessons from machine learning. Information Systems Research, 35(2), 469-488.

### Recent Worked Examples Cited Throughout This Guide
- Liu, J., Wang, G., Zhao, H., Lu, M., Huang, L., & Chen, G. (2025). Beyond complements and substitutes: A graph neural network approach for collaborative retail sales forecasting. Information Systems Research (Articles in Advance). https://doi.org/10.1287/isre.2023.0773
- Chen, G., Huang, L., Xiao, S., Zhang, C., & Zhao, H. (2023). Attending to customer attention: A novel deep learning method for leveraging multimodal online reviews to enhance sales prediction. Information Systems Research (Articles in Advance). https://doi.org/10.1287/isre.2021.0292

---

## Appendix: Gregor & Hevner (2013) DSR Publication Schema

| Section | Content |
|---|---|
| 1. Introduction | Problem definition, significance, research questions, contributions overview |
| 2. Literature Review | Prior work, knowledge base, theoretical foundations |
| 3. Method | Research approach, DSR process model |
| 4. Artifact Description | Design, architecture, components (replaces traditional "Results") |
| 5. Evaluation | Evaluation method, results, assessment |
| 6. Discussion | Contributions, implications, limitations |
| 7. Conclusions | Summary, future work |

Note: The key difference from behavioral science papers is that the "Artifact Description" section replaces the traditional "Results" section. The artifact IS the result.
