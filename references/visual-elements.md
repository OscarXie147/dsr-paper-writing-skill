# Tables and Figures: Decision Logic and Style Conventions

This file is based on close reading of every table and figure in `worked-examples.md` Cases 5-7 (Xia et al. 2024 *JMIS*; Liu et al. 2025 *ISR*; Chen et al. 2023 *ISR*) — three real, published, top-journal computational-DSR papers. It answers two questions the rest of this guide doesn't: *when* should a given piece of content become a table vs. stay in prose, and *what kind of figure* should you draw, where should it go, and how should it look. Tables were already recommended at several points elsewhere in this guide (§7.1, §9.3, §11); this file explains the reasoning behind those recommendations. Figures are not covered anywhere else in this guide — this is the only place to look.

**A note on the embedded images below**: Part 2 reproduces one or two actual figures per type, taken directly from the three source papers, stored in `images/` and captioned with their source. They are included for quick visual reference during your own writing/design process — open this file (or the individual image files) whenever "what does a type-2 architecture diagram actually look like" is easier to answer by looking than by reading a description. They are commentary/reference copies from copyrighted journal articles, not originals — do not reuse them as figures in your own paper, and do not present the visual style of any single one as the one correct way to draw your own diagram (Part 3 covers what generalizes across all of them).

---

## Part 1: Tables vs. Parallel Prose

Not all tables serve the same purpose, and knowing which of the three types you're building tells you how to write the prose around it.

### Type A: Numeric/quantitative comparison tables (results, ablations, benchmarks)
**Always a table. Never restated cell-by-cell in prose.** Every quantitative results table in Cases 5-7 (performance benchmarks, ablation results, robustness checks) is introduced with one pointer sentence ("As shown in Tables 2 and 3, MS2RSF consistently outperformed...") followed by several sentences of *interpretation* — what the pattern means, why it happened, what it implies — never a walk-through of individual numbers. If you catch yourself writing "As shown in Table X, Method A got 24.69, Method B got 25.04..." you are wasting prose on what the table already does better; delete it and write the interpretation instead.

### Type B: Qualitative design-rationale tables (theory → requirement → solution mapping)
**Never appears alone — always paired with full paragraph-length prose treatment of every row.** This is the "Table 1" pattern common to all three cases (see `section-guide.md` §6a, §7.1's Novelty-column technique). The pairing takes one of two orders, and which one a given paper uses is not arbitrary:

- **Table first, prose expansion after** — used when the table's structure is an already-established external framework the reader can be assumed to recognize (e.g., Walls et al.'s 1992 ISDT: Kernel Theory / Metarequirements / Metadesign / Testable Hypotheses). The table functions as a *roadmap*: "Table 1 encapsulates these four components... In the next four subsections, we offer comprehensive discussions of each component" (Xia et al. 2024). Each subsequent subsection then expands exactly one table row.
- **Prose argument first, table as recap after** — used when the mapping is the paper's own case-specific derivation with no prior external template (Liu et al. 2025's product-relation-to-solution mapping; Chen et al. 2023's four customer-attention indicators, each individually argued in a numbered "(1)...(2)...(3)...(4)..." prose passage *before* Table 1 compresses them). The table here functions as a *reference the reader can return to later* without re-reading the argument.

**Rule of thumb**: if the framework has a name and a citation the reader might already know, preview with the table. If it's your own bespoke synthesis, earn it in prose first, then compress into a table.

### Type C: Reference/inventory tables (baseline descriptions, implementation parameters, hyperparameter settings)
**Stand-alone, with minimal surrounding prose** — one sentence introducing the table's purpose, nothing more. This is pure lookup material (a list of baseline models with citations and code links; a list of hyperparameter values) with no argument to make, so there's nothing for prose to add. Don't manufacture interpretive sentences for a table that's just an inventory.

### When to use parallel prose and never build a table at all
Some content is deliberately never tabulated in any of the three cases, even when it has a naturally parallel structure:
- **Motivating/scene-setting exposition in the Introduction or Positioning section**, where the argument needs connective narrative logic and concrete illustrative examples that don't survive being flattened into table cells. Liu et al. (2025)'s Introduction distinguishes "from the relation type perspective... from the temporal perspective..." entirely in prose, using worked examples (the Samuelson coffee/tea/cream quote, "diapers and beer") that only work as a story, not a row.
- **The first pass through a multi-part argument, before its vocabulary/labels exist yet.** You cannot usefully tabulate "metarequirement 1/2/3/4" before the reader knows what a metarequirement is — establish the concept in prose first (see Type B above).

**Signal for when prose-only is the right call**: if writing out the table would require a "notes" column longer than the other columns combined, or if any single cell would need multiple sentences to make sense in isolation, the content isn't table-shaped yet — keep it in prose (for now; it may still earn a recap table later, per Type B).

---

## Part 2: A Figure Taxonomy

Current DSR advice (including elsewhere in this guide) says things like "include an architecture diagram" without saying what that diagram should actually contain or look like. Based on the 20 figures across Cases 5-7, there are six recurring figure types, each with a predictable position in the paper and a predictable visual grammar.

### 1. Theory → Requirement → Artifact framework diagram
**Where**: opens the Design Rationales / ISDT section (see `section-guide.md` §6a), immediately after the kernel theory is named — this is the *visual* equivalent of Type B's "table-as-roadmap" pattern above, and often appears instead of (or alongside) that table.
**What it shows**: the full derivation chain from theory to artifact, e.g., Liu et al. (2025) Figure 1: "Cross-category choice dependence theory" → "Product relations" (grouped into relation-type / temporal dashed boxes) → "Requirements" (Req1, Req2-1, Req2-2) → "CL4RSF" (the three named modules). Chen et al. (2023) Figure 1 runs the same pattern in the opposite direction: granularity levels → customer-attention indicators, split into "Reception" and "Yielding" stages.
**Visual grammar**: 3-4 vertically-stacked labeled columns read left to right; each column bold-labeled at top or bottom; related items grouped inside a dashed rectangle; solid or dashed arrows show derivation/causal links between columns. Pure black-and-white line art — no color, no shading, no 3-D effects. Built in a diagramming tool (PowerPoint/Visio/draw.io-equivalent), not exported from analysis code.
**Caption pattern**: short noun phrase, e.g., "Theory-Guided Design of CL4RSF." A "Note." line below states any abbreviation expansions and — critically — which figure/table element maps to which numbered requirement/RQ (e.g., "Note. Req1 corresponds to RQ1... Req2-1 and Req2-2 jointly correspond to RQ2").

**Real examples** (reproduced for reference from the source papers — see `worked-examples.md` Cases 6-7 for full context; do not lift these verbatim into your own paper):

![Theory-guided design framework diagram](images/type1-framework-liu2025-fig1.jpg)
*Source: Liu et al. (2025), "Beyond Complements and Substitutes," Information Systems Research, Figure 1.*

![Process-granularity framework diagram](images/type1-framework-chen2023-fig1.jpg)
*Source: Chen et al. (2023), "Attending to Customer Attention," Information Systems Research, Figure 1.*

### 2. Overall architecture diagram
**Where**: opens the "Proposed Method" section (§7.2 in this guide), before any equations — gives the reader the big picture before the paper drills into individual modules.
**What it shows**: the complete artifact end-to-end: named modules as bold-labeled boxes, data flow arrows between them, often with small embedded sub-visualizations (a mini heatmap for a matrix, a mini node-graph for a learned relation graph, a mini line chart for input data) placed *inside* the architecture figure at the exact pipeline stage where that object is produced.
**Visual grammar**: denser and more technical than the theory-framework diagram — this one is meant to be studied, referenced back to repeatedly as later subsections each "zoom into" one labeled box. Still line-art/box-and-arrow, but with more visual density and, when used, functional color-coding (e.g., green boxes/nodes for one data path, red for another — see Part 3).
**Caption pattern**: noun phrase naming the whole artifact, e.g., "Overall Architecture of CL4RSF," "Outline of DTV-AMI."

**Real examples**:

![Overall GNN architecture diagram](images/type2-architecture-liu2025-fig3.jpg)
*Source: Liu et al. (2025), Information Systems Research, Figure 3. Note the embedded mini-visualizations (heatmap matrices, node graphs, bar charts) placed inside the architecture at the pipeline stage that produces them — this density is typical of type 2 figures for multi-module computational artifacts.*

![DTV-AMI architecture outline](images/type2-architecture-chen2023-fig2.jpg)
*Source: Chen et al. (2023), Information Systems Research, Figure 2. A cleaner, less dense example — the "unrolled" recurrent structure across time steps t=1...T is shown explicitly rather than compressed.*

![Complete schema-guided framework](images/type2-architecture-xia2024-fig2.jpg)
*Source: Xia et al. (2024), "Knowledge-Aware Learning Framework Based on Schema Theory," Journal of Management Information Systems, Figure 2. Shows the same "overall architecture, numbered by design element" pattern for a non-GNN artifact — the visual grammar (boxed steps, left-to-right flow) generalizes beyond graph neural networks.*

### 3. Module-level technical diagram
**Where**: inside the specific method subsection describing one module, positioned right next to that module's equations (not collected at the front of the section).
**What it shows**: a zoomed-in version of one box from the architecture diagram (type 2) — e.g., Liu et al. (2025) Figure 4, "MagNet-Based DRAI for the Synchronous Graph," expands only the DRAI box from Figure 3.
**Visual grammar**: same line-art conventions as type 2, scoped to one component. (No separate sample image here — see the type 2 examples above; a module-level diagram is the same style, just cropped to one box.)

### 4. Illustrative / concrete-example diagram
**Where**: two distinct sub-uses, both outside the technical core of the paper — (a) early, in the Literature Review/Positioning section, to teach a prerequisite concept before the technical design begins; (b) late, in Discussion/Managerial Implications (§10.4 in this guide), to make an abstract benefit concrete for a practitioner reader.
**What it shows**: a real, recognizable, branded example rather than abstract placeholders — Xia et al. (2024) Figure 1(b) illustrates "knowledge graph" using actual entities (Steve Jobs, Tim Cook, Apple Company, iPhone) with labeled relations (FounderOf, CompetesWith); Liu et al. (2025) Figure 7 illustrates a downstream recommendation scenario using real product categories (a Xiaomi phone, wireless earbuds, a robotic vacuum) with green-check/red-X icons showing which items would and wouldn't be recommended.
**Visual grammar**: the only figure type in this taxonomy that departs from abstract line-art — it uses actual photos/icons of recognizable products or named real-world entities. This is a deliberate choice: whenever a figure's job is to make something intuitively graspable for a reader who may not follow the technical notation (a first-time reader learning a prerequisite, or a practitioner evaluating business relevance), authors reach for something concrete and named, not "Node A / Node B."
**Caption pattern**: descriptive noun phrase; may include lettered sub-panels.

**Real examples**:

![Toy example of recommendation using real products](images/type4-illustrative-liu2025-fig7.jpg)
*Source: Liu et al. (2025), Information Systems Research, Figure 7. Managerial-implications use: real product photos + check/cross icons make an abstract recommendation-logic claim concrete for a non-technical reader.*

![Knowledge graph illustrated with Apple/Steve Jobs entities](images/type4-illustrative-xia2024-fig1.jpg)
*Source: Xia et al. (2024), Journal of Management Information Systems, Figure 1(b). Teaching use, positioned early in the paper: a familiar real-world example (not "Node A/Node B") teaches a prerequisite concept before the technical design begins.*

### 5. Empirical result chart (line/bar)
**Where**: Evaluation/Experiments section, always positioned immediately *after* the numeric results table it corresponds to — it never substitutes for the table, it adds a visual/trend read the table's rows-and-columns format can't convey as immediately (e.g., a decay curve, a training-data-size sensitivity curve).
**What it shows**: typically one or two series across a swept variable — e.g., Xia et al. (2024) Figure 5, F1 score vs. percentage of training data used, for 3 compared methods; Chen et al. (2023) Figures 4-7, attention weight vs. review rank, comparing the proposed mechanism against plain self-attention.
**Visual grammar**: plain, default-software chart style (matplotlib/Excel-equivalent) — grid axes, a legend box, a bold plot title, series distinguished primarily by *marker shape and line style* (circle vs. square, solid vs. dashed) rather than color, since these papers keep quantitative charts print-safe (grayscale-readable) by default. Do not over-design these; the convention is deliberately plain and functional, in contrast to the custom-built diagram types above.
**Caption pattern**: states what's being compared, e.g., "Timeliness Attention Mechanism vs. Self-Attention," with the swept condition (e.g., time span) noted as a sub-panel label.

**Real examples**:

![Timeliness attention weight line chart vs self-attention](images/type5-resultchart-chen2023-fig4.jpg)
*Source: Chen et al. (2023), Information Systems Research, Figure 4. Note the plain default-software look: grid axes, legend box, series distinguished by marker shape (circle vs. square), no color needed.*

![F1 performance vs training data percentage line chart](images/type5-resultchart-xia2024-fig5.jpg)
*Source: Xia et al. (2024), Journal of Management Information Systems, Figure 5. Same plain-chart convention — three methods distinguished by marker shape, grayscale-safe.*

### 6. Explanatory/interpretability visualization
**Where**: the "Explanatory/Exploratory Analysis" subsection (see `section-guide.md` §9.5) — after the main quantitative results, showing *why* the artifact works, not just *that* it works.
**What it shows**: scatter plots of learned embeddings (e.g., Liu et al. 2025 Figure 6, a two-color t-SNE plot contrasting category-boundary-preserving vs. category-boundary-breaking representations), or attention-score/heatmap visualizations comparing strategies.
**Visual grammar**: same plain-chart conventions as type 5; color, when used, is a simple two- or three-way categorical distinction (e.g., red squares vs. green triangles for two product categories), never a decorative gradient.

**Real example**:

![t-SNE scatter plot of latent product representations](images/type6-interpretability-liu2025-fig6.jpg)
*Source: Liu et al. (2025), Information Systems Research, Figure 6(a). Two-color categorical scatter (red squares vs. green triangles) — functional color-coding only, no gradient, no decoration.*

---

## Part 3: Style Conventions That Cut Across All Figure Types

- **Color encodes meaning; it is never decorative.** Every instance of color in these figures maps to a real distinction the reader needs to track — red/green for positive/negative relations, red/green for two product categories in a scatter plot, colored nodes for "current_"/"previous_" flags. Figures with nothing meaningful to color-code are left pure black-and-white line art (e.g., the theory-framework diagrams in type 1 are never colored). Before adding color to a figure, ask what specific distinction it's communicating — if the answer is "it looks nicer," leave it out.
- **The "(Color online)" caption tag is conditional, not automatic.** INFORMS-family journals (ISR, MISQ, Management Science) print in black-and-white but publish color online; a figure caption gets the "(Color online)" tag specifically when that figure's color-coding would lose information if printed in grayscale — not on every figure in the paper. Check whether your target venue uses this convention, and if so, apply it only to the figures where it's true.
- **Captions are noun-phrase titles, not sentences.** "Overall Architecture of CL4RSF," not "Figure 3 shows the overall architecture of CL4RSF." Any interpretive or technical detail (abbreviation expansions, which panel is which, how a table/RQ maps to a figure element) goes in a separate "Note." line directly below the caption — never inside the caption itself, and never repeated as a restated sentence in the surrounding prose (the prose interprets the figure; it doesn't re-describe it).
- **Sub-panel lettering for grouped comparisons.** When several instances of the same figure type are shown side by side (e.g., four PRI strategies' attention-score patterns, two embedding-space visualizations), label them (a), (b), (c), (d) and explain each letter in one shared "Note." line below — don't caption each sub-panel separately.
- **Diagram figures (types 1-4) are hand-built; chart figures (types 5-6) are software-plain.** Don't apply the same design effort to both. Conceptual/architecture/illustrative figures reward careful layout work (column alignment, consistent box sizes, clean arrow routing) because readers will study them repeatedly; empirical charts are meant to be legible at a glance and read as credible precisely *because* they look like a standard, unembellished output of your analysis pipeline — an over-designed results chart can read as suspicious rather than polished in this genre.

---

## Part 4: Quick Reference — Figure Type by Paper Section

| Paper section (this guide's numbering) | Typical figure type(s) | Typical table type(s) |
|---|---|---|
| §5/§6a Literature Review / Design Rationales | Type 4 (concrete teaching example), Type 1 (theory→artifact framework) | Type B (table-first-then-expand, if using an established framework like ISDT) |
| §7 Artifact Design & Development | Type 2 (overall architecture) at section start; Type 3 (module diagrams) within subsections | Type B (prose-first-then-recap, if the mapping is your own derivation) |
| §8-§9 Demonstration/Evaluation/Experiments | Type 5 (result charts), Type 6 (explanatory/interpretability visualizations) — both after their corresponding numeric table | Type A (numeric comparison/ablation tables) throughout; Type C (baseline/parameter inventories) near the start of this section |
| §10 Discussion / Managerial Implications | Type 4 (concrete illustrative example, practitioner-facing) | — |
