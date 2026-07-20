# DSR Research Question Formulation Guide

Comprehensive guidance on constructing and formulating research questions for Design Science Research papers, based on Thuan, Drechsler, & Antunes (2019) analysis of 104 DSR publications.

---

## Why Research Questions Matter in DSR

Research questions in DSR serve five roles:
1. **Define the research scope** — narrow focus from broad problem to specific inquiry
2. **Guide the research process** — drive selection of methods and design decisions
3. **Position contributions** — communicate what knowledge the study adds
4. **Achieve innovative artifacts** — only innovative RQs lead to innovative artifacts (Gregor & Hevner 2013)
5. **Target knowledge voids** — balance relevance and rigor to fill knowledge gaps

**Statistics**: 61.5% of DSR publications use explicit research questions. Conference papers tend to have 1 RQ; journal papers and dissertations typically have 2-4 RQs.

---

## A Practical Worksheet: Constructing Your Own DSR Research Question

Thuan et al. (2019) analyzed how 104 published DSR studies actually built their RQs and distilled the process into seven linked elements. Use them as a worksheet — answer each in order, in your own words, before you try to write the final RQ sentence. Each element also determines which later section of the paper you will need to write, so filling this out early doubles as a paper outline.

| # | Element | Question to answer for your own project | Feeds into which paper section |
|---|---|---|---|
| 1 | **Motivation** | Why does this project exist — a practical problem, a literature gap, or a challenge to an assumption? (See the three construction modes below.) | Introduction, ¶1-2 |
| 2 | **Problem statement** | How will you *name* the problem — as a research problem, research gap, research challenge, research opportunity, or a list of requirements? | Introduction, ¶2 |
| 3 | **Research question(s)** | What is the one-sentence question that captures what you are trying to find out? Draft it now, even roughly — you will refine it after Step 7. | Introduction, ¶4 |
| 4 | **Research approach** | What is your knowledge goal — descriptive, explanatory, prescriptive, or constructive (Gregor & Hevner 2013)? DSR papers are usually prescriptive/constructive. | Methodology |
| 5 | **Theory-in-use** | Are you grounding the design in a *kernel theory* (borrowed from another field), a *formal theory* (math/logic-based), or a *testable theory* (explains a phenomenon)? Or no explicit theory (45.2% of DSR papers use none)? | Literature Review / Methodology |
| 6 | **Research activities** | Is your mode of inquiry developmental (51%, build-only), mixed developmental+evaluative (37.5%), or evaluative only (3.8%)? | Methodology, Demonstration, Evaluation |
| 7 | **Artifact(s)** | What will you actually produce — construct, model, method, instantiation, or a combination? What is its nature (material or abstract) and purpose? | Artifact Design & Development |

**Why the order matters**: motivation → problem statement → RQ is a causal chain — a vague motivation produces a vague RQ. Work top-to-bottom; if Step 3 feels forced or generic, that is a signal to go back and sharpen Steps 1-2, not to push forward.

**After filling this out**, use the sections below to (a) identify which of the three *construction* modes fits your motivation, and (b) formulate the actual RQ sentence(s) using the *typology* of question genres and patterns.

---

## Three Ways to Construct DSR Research Questions

### 1. Problem-Solving (76.9% of DSR papers — most common)

Identifies a practical/design/research problem and builds solution artifacts.

**Sub-modes**:
- **Improvement** (63.5%): New solution for known problem. "Existing X has shortcomings... we propose an improved..."
  - *Example*: Abbasi et al. (2010, MISQ) addressed the known problem of detecting fake websites by arguing existing detection systems had shortcomings, motivating "a new class of fake website detection systems" (p. 436), then evaluated it through controlled experiments.
- **Exaptation** (13.5%): Known solution applied to new problem. "We adapt X from [field A] to address [problem in field B]..."
  - *Example*: Larsen & Bong (2016) adapted existing natural language processing algorithms to the emerging problem of detecting construct identity in large-scale literature reviews, explicitly framing their work as "exaptation research: applying known solutions to new problems" (p. 530).
- **Invention** (0% in the reviewed sample): New solution for new problem — true inventions are rare in practice; researchers who might claim invention often position early work as improvement or exaptation instead, since inventions need time to be recognized as such and the "new problem, new solution" framing is easy to overstate.

**Signal phrases**: "This research addresses the problem/challenge of...", "Despite advances in..., the problem of... remains unsolved"

### 2. Gap-Spotting (40.4%)

Identifies a gap in the literature and proposes an artifact to bridge it.

**Sub-modes**:
- **Under-researched** (18.3%): "There is a void in the literature regarding..."
  - *Example*: Parsons & Wand (2008, MISQ) built their research question on the argument that prior IS classification literature "offers guidance or techniques for identifying candidate or potential classes for a domain, but does not offer grounded criteria for evaluating these possible classes... and choosing among them" (p. 842).
- **Overlooked** (8.7%): Well-established area lacking specific focus. "Existing research is fragmented, lacking an integrated view of..."
  - *Example*: Nardi (2014) argued that the notion of "service" was conceptualized differently across application domains, requiring "a unified view of the notion of service" (p. 18), then built a common reference ontology to bridge the gap.
- **Lacking empirical support** (13.5%): "Existing research is inconclusive; more empirical evidence is needed..." Several papers in this mode also use the improvement mode simultaneously: they identify an empirical gap, build a solution artifact, and evaluate it — the evaluation results address the empirical gap directly (e.g., Adipat, Zhang, & Zhou, 2011).

**Signal phrases**: "There is a gap in...", "Little research/guidelines exist for...", "To the best of our knowledge, no such X exists"

### 3. Problematization (2.9% — least common, and under-used)

Challenges well-established assumptions underlying prior theory rather than just a gap in coverage.

- *Example*: Sahoo, Singh, & Mukhopadhyay (2012) challenged recommender systems' common assumption that "a user's preference is a static pattern" (p. 1331), arguing instead that "users' product selection behaviors change over time" (p. 1329), and built a model to capture dynamic preferences.

**Signal phrases**: "Current approaches are based on the assumption that..., however...", "We challenge the prevailing view that..."

**Note**: Thuan et al. (2019) found problematization strikingly under-used in DSR (only 3 of 104 papers) and explicitly recommend that DSR researchers incorporate it more, since it produces deeper theoretical contributions than gap-spotting or problem-solving alone. If your artifact's design challenges a common assumption in the target domain (not just fills a coverage gap), consider framing the RQ as problematization — it is a differentiator, not a risk.

---

## DSR Research Question Typology

### Three Main Question Types

```
RQ Formulation
├── Way of Knowing: "What [ ] is available?"
│   ├── Prior knowledge: "What current knowledge about X is available?"
│   └── New knowledge: "What new knowledge does X contribute?"
├── Way of Framing: "Which [ ] define?"
│   ├── Components (inner world): "What are the essential components of X?"
│   ├── Properties (outer world): "Which properties characterize X?"
│   └── Requirements (outer world): "Which requirements define X?"
└── Way of Designing: "How can we [ ]?"
    ├── Represent (conceptualization): "How can we model X?"
    ├── Process (conceptualization): "How can we conduct/elaborate X?"
    ├── Implement (operationalization): "How can we develop X?"
    ├── Use (operationalization): "How can we apply/operationalize X?"
    └── Evaluate (evaluation): "How can we evaluate X?"
```

### Detailed Patterns for Each Genre

| RQ Genre | Suggested Patterns |
|---|---|
| What [prior knowledge] is available? | "What current understanding of X is addressed?" / "What current knowledge about X is available?" / "How can an understanding of X be achieved?" |
| What [new knowledge] is available? | "What new understanding of X can be achieved?" / "What new knowledge does X contribute?" |
| Which [components] define? | "What are the essential components of X?" / "Which components define X?" / "What components should X include?" |
| Which [properties] define? | "Which properties characterize X?" / "Which are the important properties of X?" / "What would characterize X?" |
| Which [requirements] define? | "Which requirements define X?" |
| How can we [represent]? | "How can we model X?" / "How can we represent the elements of X?" / "What typifies X's ontology?" |
| How can we [process]? | "How can we conduct X?" / "How can we elaborate X?" / "What is a suitable way of doing X?" |
| How can we [use]? | "How can we use/operationalize/apply X?" / "How should X be utilized?" |
| How can we [implement]? | "How can we implement/develop X?" / "Can X be implemented?" |
| How can we [evaluate]? | "How can we evaluate X?" / "What evaluation measures can be used to assess X?" / "In what way can X be improved?" |

### Frequency of Each Type
- "How can we?" (design process): **76.9%** — by far the most common
- "Which?" (design product): **19.2%**
- "What is?" (knowledge): **2.9%**

### Sub-Genre Breakdown (which specific pattern to pick within each type)

Knowing the dominant type isn't enough to write a good RQ — you also need to pick the right sub-genre. Frequencies below are % of the 64 publications with explicit RQs (Thuan et al. 2019, Table 4):

**Within "How can we [ ]?"** (pick based on what stage of the artifact your RQ targets):
| Sub-genre | % of RQ papers | Use when your contribution is about... |
|---|---|---|
| [process] | 42.2% (most common) | developing a method/procedure and its underlying design principles |
| [use] | 29.7% | how the artifact is operationalized/applied in the domain |
| [evaluate] | 21.9% | the artifact's utility/efficacy — very common in MISQ papers specifically |
| [represent] | 15.6% | modeling a domain or an artifact's structure |
| [implement] | 15.6% | building the technical instantiation |

**Within "Which [ ] define?"**:
| Sub-genre | % of RQ papers | Use when... |
|---|---|---|
| [components] | 14.1% | you need to specify the artifact's internal structure |
| [properties] | 10.9% | you need to characterize what the artifact must be/look like |
| [requirements] | 6.3% | you are deriving what the artifact must satisfy (common early, in the relevance cycle) |

**Within "What [ ] is available?"**: prior knowledge 4.7% (dissertations only); new knowledge 0% — see the note below on why this genre is worth adding explicitly even though almost no one uses it.

**Gap worth exploiting**: no publication in the sample explicitly asked "what new knowledge does X contribute?" as a formal RQ, even though every paper implicitly answers it in the Discussion/Contribution section. Thuan et al. (2019) recommend making it explicit — stating it as a fourth/fifth RQ signals to reviewers, up front, that you understand DSR must contribute to the knowledge base, not just deliver a working artifact.

---

## RQ Strategy by Target Publication Venue

The "right" number and type of RQs depends heavily on where you're publishing (Thuan et al. 2019, Section 8):

| Venue | RQ count | Dominant construction | Dominant type | Practical implication |
|---|---|---|---|---|
| **Conference** (DESRIST/HICSS-style) | Usually 1 | Problem-solving (83.3% combined with MISQ) | "How can we...?" — designing dominates heavily (62 design-type questions vs. only 5 knowing/framing-type in the paper genre overall) | Keep it to one tight, design-oriented RQ. Don't try to cram framing/knowledge RQs into a short paper — save them for a follow-up journal version. |
| **Journal (e.g., MISQ)** | 2-4 | Problem-solving; heaviest use of kernel theory (66.7% of MISQ papers) and of "[evaluate]" sub-genre (71.4% of MISQ papers with RQs) | "How can we [process/evaluate]?" | Reviewers expect rigor: pair each design RQ with an explicit evaluation RQ, and ground the design in a kernel theory. |
| **PhD dissertation** | 2-4, more balanced | More balanced between problem-solving (55%) and gap-spotting (65%) | Balanced across all three ways — 18 "design" questions vs. 18 "knowing/framing" questions | Because a dissertation must demonstrate broader scholarly contribution, include RQs from all three ways (knowing, framing, designing) rather than defaulting to only "how" questions. |

**Practical rule of thumb**: if you're writing for a conference and unsure how many RQs to include, default to one "how can we [process/implement]?" question. If you're writing a journal paper or dissertation chapter, use the seven-element worksheet above to check whether you're missing a "which" (framing) or "what" (knowing) question — most DSR papers under-use these two types relative to what reviewers at top venues increasingly expect.

---

## Mapping RQs to Hevner's Three DSR Cycles

Use the following sequence to develop RQs aligned with project progress:

### Relevance Cycle (Environment ↔ DSR)
1. **"Which [requirements | components | properties] define artifact X?"** — Explore the target artifact's requirements from the application domain

### Design Cycle (Build ↔ Evaluate)
2. **"How can we [represent | process | implement] artifact X?"** — Build the artifact
3. **"What prior knowledge is available about artifact X in the KB?"** — Ground in knowledge base
4. **"How can we evaluate artifact X?"** — Assess the built artifact

### Rigor Cycle (DSR ↔ Knowledge Base)
5. **"How can we use artifact X in the application domain?"** — Return artifact to practice
6. **"What new knowledge is available about artifact X to be added to the KB?"** — Contribute new knowledge

---

## RQ Templates by Artifact Type

These are the full templates from Thuan et al. (2019, Table 6). They are deliberately longer than the 4-RQ sketches you'll actually publish — treat this as a checklist to draw from, not a list you must fully populate. Pick the subset that fits your project's scope (a conference paper might use 1-2 of these; a dissertation might use most of them across chapters).

### For Model Development
- Which requirements define the [model]?
- What prior knowledge is available about the [model]?
- What are the [model]'s essential components?
- How can we represent the [model]?
- How can we evaluate the [model]?
- What new knowledge does the [model] contribute?

### For Method Development
- What are the essential requirements for designing the [method]?
- Which essential properties characterize the [method]?
- What prior knowledge is available about the [method]?
- How can we elaborate (process) the [method] to be compliant with the set of [requirements, properties]?
- How can we implement the [method]?
- How can we evaluate the [method]?
- How can we use the [method]?
- What new knowledge does the [method] contribute?

### For Construct Development
- Which essential properties characterize the [construct]?
- What prior knowledge is available about the [construct]?
- How can we represent the [construct]?
- How can we operationalize the [construct]?
- How can we use the [construct]?
- What new knowledge does the [construct] contribute?

### For Instantiation Development
- What are the essential requirements for designing the [instantiation]?
- Which essential properties characterize the [instantiation]?
- Which essential components constitute the [instantiation]?
- How can we represent the [data/functional/behavioral] structure of the [instantiation]?
- How can we elaborate a process to design an [instantiation] compliant with the set of defined [requirements, properties, components]?
- How can we implement an [instantiation] that operationalizes the set of [requirements, properties, components]?
- What prior knowledge is available about the [instantiation]?
- How can we evaluate the [instantiation]?
- How can we use the [instantiation]?
- What new knowledge does the [instantiation] contribute?

**Pattern across all four**: every template opens with a *framing* question (requirements/properties/components — the outer/inner world) or a *knowing* question (prior knowledge), moves through *designing* questions (represent/process/implement/use/evaluate), and closes with a *knowing* question (new knowledge). If your draft RQ list only has "how" questions and nothing bookending it, you're likely under-selling your knowledge contribution — add at least the closing "what new knowledge...?" question, even if you answer it only in the Discussion section rather than as a formally tested RQ.

---

## Tips for Formulating Strong DSR Research Questions

1. **Be explicit** — Always state RQs explicitly; do not leave them implicit
2. **Align with contribution** — RQs should map to your intended knowledge contribution
3. **Use multiple RQs** — Journal papers benefit from 2-4 RQs covering different aspects
4. **Evolve over time** — RQs are dynamic; refine them as the project progresses through cycles
5. **Connect construction to formulation** — The motivation (problem-solving/gap-spotting) should logically lead to the RQ formulation
6. **Avoid causal questions** — "Does X cause Y?" is a behavioral science pattern, not DSR
7. **Avoid unfalsifiable questions** — Frame RQs so that evaluation criteria are clear
8. **Consider all three ways** — Even if "how" questions dominate, consider adding "which" and "what" questions for completeness

---

## How RQs Evolve During a Project (and How to Write That Honestly)

DSR research questions are not fixed at the proposal stage — they typically sharpen or split as the design-evaluate cycle proceeds. Thuan et al. (2019) illustrate this with their own project: they began with a single broad RQ,

> "How can we construct research questions in line with the DSR paradigm's nature and purpose?"

and, over the course of the project, split it into four more specific RQs that each map to one worksheet element above:
1. What prior knowledge is available about DSR research questions? (*knowing*)
2. How can we represent research questions that are in line with the DSR paradigm's nature and purpose? (*designing*)
3. Which components define research questions that are in line with the DSR paradigm's nature and purpose? (*framing*)
4. What new knowledge is available about DSR research questions? (*knowing*)

**How to use this in your own paper**: if your RQ changed during the project (it almost always does), you do not need to hide this. State the final, refined RQ(s) in the Introduction — reviewers expect a clean, current statement there — but if the evolution itself is informative (e.g., you started with a narrow technical question and broadened it after early evaluation revealed a bigger design problem), a sentence in the Methodology or Discussion explaining *why* the RQ sharpened is a sign of research maturity, not weakness. What you should avoid is presenting a RQ in the Introduction that doesn't actually match what Sections 4-9 answer — that mismatch is one of the most common desk-reject triggers reviewers cite.

---

## Real Examples from Published DSR Papers

### Example 1 (Peffers et al. 2007 — Method)
- No explicit RQ, but implicit objective: "How can we develop a commonly accepted methodology for conducting design science research in IS?"

### Example 2 (Thuan et al. 2019 — Typology)
- RQ: "How can we construct research questions in line with the DSR paradigm's nature and purpose?"

### Example 3 (Improvement mode)
- RQ: "How can business models be described and represented in order to build the foundation for subsequent concepts and tools?" (Osterwalder 2004)

### Example 4 (Multiple RQs)
- RQ1: "How can we process X?" 
- RQ2: "How can we implement X?"
- RQ3: "How can we evaluate X?" (Chou et al. 2014)
