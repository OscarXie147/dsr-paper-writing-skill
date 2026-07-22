# Six Worked DSR Examples

Cases 1-4 are from Peffers, Tuunanen, Rothenberger, & Chatterjee (2007), who validated the DSRM by retroactively applying it to four already-published IS studies, one per research entry point. These are condensed, structure-preserving summaries — use them as models for how much detail to put in each activity, and how to phrase the transition from one activity to the next. Short quotations are marked; everything else is paraphrased.

Case 5 is a more recent journal example that never uses DSRM activity labels at all — it follows the ISDT convention described in `section-guide.md` §6a. Read it alongside Cases 1-4 to see how the *same* six activities can be communicated through a structurally different, equally rigorous convention.

Case 6 is a 2025 top-journal AI/computational-artifact example — it uses the ISDT convention *and* the "computational design research" framing (§5a) *and* the compressed back-half structure (§11a) simultaneously, showing how these three variants combine in practice rather than being mutually exclusive choices.

Use this file when you're stuck on "how much should I actually write for Activity X" — see how little text a well-executed real paper spent on some activities (e.g., Demonstration) and how much it spent on others (e.g., Design and Development).

---

## Case 1: The CATCH Data Warehouse — Problem-Centered Entry

**Source**: Berndt, Hevner, & Studnicki (multiple papers, 2001-2004) — automating the CATCH community-health assessment methodology.

**Entry point**: Problem-centered (start at Activity 1). The researchers observed a real-world operational bottleneck before any solution existed.

- **Problem Identification & Motivation**: The CATCH methodology already existed and worked, but gathering the underlying health data manually from disparate sources (hospitals, health agencies, surveys) was so labor-intensive that ongoing trend analysis was "cost prohibitive for most communities." The motivating problem was purely one of automation feasibility, not methodology design.
- **Objectives of the Solution**: Build a data warehouse to automate CATCH data collection, cost-effectively, across multiple diverse data sources and multiple report-consumer audiences, while conforming to the public-health policy process.
- **Design & Development**: A star-schema data warehouse with three levels of granularity (report structures, aggregate dimensions, fine-grained transaction dimensions), plus staging and quality-assurance processes refined iteratively as performance needs emerged.
- **Demonstration**: Deployed as a fully working system in Miami-Dade County, Florida, after proof-of-concept prototyping; later adapted for bioterrorism-surveillance use in a related deployment.
- **Evaluation**: A comprehensive manual accuracy check of the automated reports found only minor problems; the system had already been in productive field use for over a decade across 20+ US counties by the time of evaluation.
- **Communication**: Published across multiple outlets targeted at different audiences — *Decision Support Systems* (academic), *Upgrade* (professional online magazine), *IEEE Computer* (quality-assurance angle), plus regional press coverage.
- **Contribution**: An artifact (the warehouse architecture) that both solved a concrete practical problem and served as a transferable template for similar systems elsewhere (later reused for bioterrorism surveillance).

**Takeaway for your own paper**: when your entry point is problem-centered, spend real space justifying *why the problem was worth automating/solving* before describing the solution — that justification is what the Introduction and Objectives sections are for. The Demonstration here is almost entirely "it works in production," which is enough when Evaluation independently verifies accuracy.

---

## Case 2: The MBA Technologies Software-Reuse Measure — Objective-Centered Entry

**Source**: Rothenberger & Hershauer (1999) — developing a reuse-rate metric for an enterprise-model-based software shop.

**Entry point**: Objective-centered (start at Activity 2). The researchers already had a case-study *objective* — assess a company's software-reuse success — before they had a validated instrument to do it.

- **Problem Identification & Motivation**: Existing reuse measures in the literature were defined only at a high level and did not specify how to count modified/partial component reuse, generated code, or multiple abstraction layers — so they could not be applied to this company's actual codebase.
- **Objectives of the Solution**: A generic reuse-rate measure — reused development effort divided by total development effort — specific enough to operationalize on real code, but generic enough to be reused in other enterprise-model-based settings.
- **Design & Development**: Adapted concepts from the software-measurement and software-reuse literatures; made explicit operational decisions about counting duplicated code stubs, modified components, and generated code that the prior literature had left ambiguous.
- **Demonstration**: Applied to assess reuse rates for one project via structured interviews and direct source-code analysis (KLOC counts, code classification).
- **Evaluation**: Used across five projects (57-143 KLOC); the measured reuse rates (50.5%-76.0%) were cross-checked against developers' independent subjective assessments in structured interviews and found consistent.
- **Communication**: The measure's development was published in *Information & Management*; its subsequent case-study application was published separately in *Decision Sciences*.
- **Contribution**: A validated, generic measurement artifact usable both in practice (monitoring reuse programs) and in further case-study research requiring a reuse metric.

**Takeaway for your own paper**: objective-centered entry means your Introduction can be shorter on "why does this problem matter broadly" and should instead front-load *why existing solutions don't meet this specific objective* — the gap is operational/technical, not one of problem awareness.

---

## Case 3: CGUsipClient (SIP Voice/Video-over-IP) — Design-and-Development-Centered Entry

**Source**: Chatterjee (2005); Gemmill et al. (2004); Tulu et al. — building a SIP-standard-compliant application for Internet2.

**Entry point**: Design-and-development-centered (start at Activity 3). An emerging technical standard (SIP) already existed; the research began by building against it, with problem justification developed alongside/after the build.

- **Problem Identification & Motivation**: Three concrete technical gaps: (1) no actual SIP-based software existed yet despite the emerging standard, (2) no uniform way to store/find device and user information across universities using heterogeneous vendor systems, (3) SIP traffic failed across firewalls/NAT.
- **Objectives of the Solution**: Strict SIP-standard compliance; runtime performance suitable for a typical desktop of the era; end-user features (point-to-point calls, IM, video); directory-service compatibility with existing campus infrastructure; a firewall/NAT traversal solution requiring no external network reconfiguration.
- **Design & Development**: Requirements gathered from a diverse end-user base via Internet2 member meetings; middleware standardized through ITU-T with international participants; built on a commercial SIP stack using the Java Media Framework.
- **Demonstration**: A working Java client (CGUsipClient v1.1.x) offering point-to-point telephony, video calls, LDAP-based directory lookup ("white page," "click-to-call," single sign-on).
- **Evaluation**: Closed-group debugging, then public release to the entire Internet2 community (250+ institutions downloaded it; 30% used it daily for 1+ hours); measured call-setup time, CPU usage, end-to-end delay, directory lookup time, and firewall-traversal security — all "satisfactory."
- **Communication**: Preliminary results at conferences; full results in *IEEE Journal on Selected Areas in Communications* and *Journal of Internet Technology*; also covered in Internet2/NSF press releases and trade press.
- **Contribution**: Extended the SIP voice standard into a SIP-based video standard, adopted by a standards working group with potential for commercial use.

**Takeaway for your own paper**: when you start from an artifact/technology rather than a problem statement, the Problem Identification section still has to exist — but it can legitimately be written *after* you know what the artifact does, framed as "the gaps this build exposed," rather than as a problem discovered independently beforehand.

---

## Case 4: The Critical Success Chains (CSC) Method at Digia — Client/Context-Initiated Entry

**Source**: Peffers, Gengler, & Tuunanen (2003); Peffers & Tuunanen (2005) — an IS-planning method developed for a real client.

**Entry point**: Client/context-initiated (start at Activity 4). A client (Digia's chairman) requested a practical deliverable — a portfolio of application ideas — and the research method was built and rigorously justified retroactively around that engagement.

- **Problem Identification & Motivation**: Firms generate abundant ideas for new IS projects, but most are suboptimal. Bottom-up planning surfaces too many self-serving, narrowly-focused ideas to sort through; top-down planning has strategic alignment but ignores knowledge from outside the executive suite.
- **Objectives of the Solution**: (1) make use of ideas from many people in and around the organization, (2) include outside experts/users while keeping focus on strategic value, (3) transform the resulting data into forms usable for IS planning.
- **Design & Development**: Built on personal construct theory (PCT) and critical success factors theory; adapted "laddering" (a PCT interviewing technique from marketing research) for data collection and hierarchical value maps (also from marketing) for analysis; added an ideation workshop step to convert findings into feasible business ideas.
- **Demonstration**: 32 participants (evenly split experts/end-users) interviewed individually via laddering; data clustered into 5 graphical maps (114 constructs); a 5-hour ideation workshop with 6 business/engineering experts produced 3 concrete business ideas with full descriptions.
- **Evaluation**: The method met all three stated objectives in this non-controlled field setting; the client was "enthusiastic" about the workshop results and used the output for continued strategic planning — a "proof-of-concept"-level validation rather than a controlled experiment.
- **Communication**: Published in *Journal of Management Information Systems* and *Information & Management*; also disseminated via a practitioner book chapter, technical reports, and a trade-magazine article.
- **Contribution**: A generalizable IS-planning method usable in practice, with a clear extension path toward requirements-engineering research (e.g., cross-cultural or accessibility-focused feature-set planning).

**Takeaway for your own paper**: client/context-initiated research is legitimate DSR, but you must retroactively apply the same rigor (theoretical grounding, systematic data collection, explicit evaluation against stated objectives) that a problem-centered study would apply from the start — the risk reviewers will flag is mistaking this for an unstructured consulting write-up.

---

## Case 5: Schema Theory-Guided Knowledge-Aware Learning Framework — ISDT-Structured Journal Example

**Source**: Xia, Shen, Fan, & Wang (2024), "Knowledge-Aware Learning Framework Based on Schema Theory to Complement Large Learning Models," *Journal of Management Information Systems*, 41(3).

**Entry point**: Objective-centered in spirit — the researchers had a clear theoretical target (make AI knowledge-processing cognitively plausible) before any specific artifact design existed. But the paper never names an "entry point" or cites Peffers et al. (2007) anywhere; it cites Hevner & Chatterjee (2010), Hevner et al. (2004), Gregor & Hevner (2013), and **Walls, Widmeyer & El Sawy (1992)** for the ISDT framework instead.

- **Problem Identification & Motivation** (Introduction): AI lacks the commonsense knowledge humans use during learning; existing "knowledge-aware models" either bolt knowledge on as static word embeddings (losing contextual specificity) or use graph convolution networks without a principled way to select which knowledge is relevant. Three explicit, numbered RQs close the Introduction — no separate roadmap paragraph follows them.
- **Objectives of the Solution / Design & Development, communicated via ISDT** (own section, "Schema Theory Guided Knowledge-Aware Learning Framework"): a single Table 1 lays out all four ISDT components at once:
  - *Kernel Theory*: Schema Theory (cognitive science) — human learning proceeds through knowledge acquisition, representation, activation, and utilization.
  - *Metarequirements*: four numbered requirements derived directly from the theory (a large knowledge base; organizing knowledge into structural schemata; a schema-activation mechanism; a learning model integrating activated schema with task information).
  - *Metadesign*: four matching numbered design elements (ConceptNet as the knowledge base; knowledge triples reorganized into schema structures; a TF-IDF-inspired relevance-scoring activation mechanism; a bi-LSTM + GCN model for integration) — each subsection that follows expands exactly one metadesign element.
  - *Testable Hypotheses*: H1-H4, each mapped to a specific planned experiment.
- **Demonstration + Evaluation, merged**: one section, "Experiments and Results," containing five numbered experiments (effectiveness vs. baselines; learning efficiency under reduced training data; robustness to noisy/incomplete knowledge; ablation of design components; finer-grained knowledge-type analysis) — no separate "Demonstration" section exists at all. Each experiment states which hypothesis it tests, the method, and the result, then moves to the next.
- **Discussion**: four Implications subsections (for cognitively plausible AI research, for cognitive science, for design science/technical IS research, for practice) — explicitly loop back and answer RQ1-RQ3 one at a time by name before the Implications subsections begin.
- **Limitations**: pulled out as its own top-level section, positioned between Discussion and Conclusions, with three named sub-limitations (knowledge-base quality, dynamic nature of knowledge, impact of knowledge types across domains) — not folded into Discussion.
- **Communication**: Conclusions section restates problem, approach, and contributions in five sentences; no new information introduced.

**Takeaway for your own paper**: this paper proves the ISDT convention (§6a) is not a shortcut or a lesser rigor — it hits every one of Hevner's seven guidelines just as thoroughly as the four Peffers cases above, it just never spells out "Activity 1," "Activity 2," etc. in a header. If your target venue's recent papers look like this one (single kernel-theory-anchored design table, merged Experiments-and-Results, standalone Limitations), match that instead of forcing DSRM-labeled headers for their own sake.

---

## Case 6: CL4RSF / MS2RSF — GNN-Based Collaborative Retail Sales Forecasting — Computational-DSR Example

**Source**: Liu, Wang, Zhao, Lu, Huang, & Chen (2025), "Beyond Complements and Substitutes: A Graph Neural Network Approach for Collaborative Retail Sales Forecasting," *Information Systems Research* (Articles in Advance).

**Entry point**: Objective/theory-centered in spirit — the researchers start from a kernel theory (cross-category choice dependence theory, CCCDT) and a stated gap in how prior work identifies and leverages product relations, then design toward it. The paper explicitly labels itself **"computational design research" (Rai 2017, Abbasi et al. 2024)** in its closing Introduction paragraph — see `section-guide.md` §5a.

- **Problem Identification & Motivation** (Introduction): existing product-relation-based sales forecasting either erroneously introduces irrelevant relations (noise) or misses informative ones, and cannot simultaneously handle indirect, asymmetric, positive/negative, and asynchronous/dynamic relations. Two explicit, numbered RQs close the Introduction ("how to consistently identify inherent or recurring product relations..." / "how to simultaneously leverage the multifaceted and complex product relations..."), both in the dominant "how can we...?" process-question genre (see `research-questions.md`).
- **Objectives + Design, communicated via ISDT** (own section, "Design Rationales, Methodological Challenges, and Proposed Solutions," §6a-style): a Figure ("Theory-Guided Design of CL4RSF") shows the chain Kernel Theory (CCCDT) → disentangled relation dimensions → three numbered metarequirements (Req1, Req2-1, Req2-2) → meta-designs → artifact, with the figure caption explicitly stating which metarequirement answers which Introduction RQ ("Req1 corresponds to RQ1... Req2-1 and Req2-2 jointly correspond to RQ2"). A six-column table (Product relation | Theoretical rationale | Requirement | Proposed solution | **Novelty** | Module) extends the usual requirements table with an explicit Novelty column — some rows are honestly marked "no noteworthy novelty," which makes the rows that *are* marked novel more credible (see `section-guide.md` §7.1). There is no separate "Testable Hypotheses" subsection; the paper moves directly from meta-designs into a detailed "Proposed Method" section, deferring hypothesis-style claims to the numbered Experiments that follow.
- **Demonstration + Evaluation, merged**: one section, "Experiments," containing four numbered experiments, each isolating exactly one claim — Experiment 1 tests overall predictive performance against 10 benchmarks; Experiment 2 swaps the product-relation-learning module for 5 alternative strategies; Experiment 3 ablates positive/negative relation modeling; Experiment 4 ablates asynchronous-relation modeling. Each deep-learning result is reported as mean(SD) over 10 runs with different random seeds, and cross-benchmark comparisons use the Diebold-Mariano significance test with Bonferroni correction (see `section-guide.md` §9.5). A further "Explanatory Analyses" subsection adds qualitative/interpretability evidence (attention-score visualizations, a t-SNE plot of learned product embeddings) tying the quantitative results back to the kernel theory.
- **Contributions and Managerial Implications, merged** (no separate "Discussion" section — see `section-guide.md` §11a): contributions are presented as three types (conceptual/theoretical, artifact + two *named* design principles — "from pipeline to joint optimization" and "spin and weave," methodological), directly following §7.4's naming-technique guidance. Managerial implications include a quantified **economic value analysis** (a cost function translating forecast error into RMB, extrapolated across four deployment-scale scenarios) and a worked downstream-application walkthrough (product recommendation), plus a **methodological "transfer table"** mapping the paper's core technical strategies to unrelated domains (healthcare, finance, mobile analytics) to substantiate the methodological-contribution claim (see `section-guide.md` §10.2 and §10.4).
- **Limitations and Future Research Directions**: its own final section (no separate "Conclusion" at all) — three limitations (static-graph assumption re: new products, fixed neighbor count, no field experiment yet), each with a specific future-research pointer.

**Takeaway for your own paper**: this case shows the ISDT convention (§6a), the computational-DSR framing (§5a), and the compressed back-half structure (§11a) are not separate choices you pick one of — a single top-journal paper can combine all three, plus add genre-specific rigor (statistical testing, the Novelty column, named design principles, quantified business value) on top. If you're writing an AI/ML-artifact DSR paper for a top IS journal, treat this case as the closest available template, and check `section-guide.md` §5a and §9.5 before drafting your own Design and Evaluation sections.

---

## Cross-Case Pattern: What Stays Constant Regardless of Entry Point or Convention

Across all six cases, five things hold regardless of where the research started or which structuring convention it used:
1. **The six activities are always present in the final paper**, even when the paper doesn't use DSRM language at all (Cases 5-6) or the original research didn't use it (Cases 1-4 as retrofitted by Peffers et al.).
2. **Design & Development is always the longest section.** Across all six cases, the researchers spent the most space explaining *design decisions and their theoretical grounding* — this validates the section-guide's advice to allocate ~30-40% of the paper to Artifact Design & Development, whichever convention names it.
3. **Evaluation always compares back to stated Objectives/Metarequirements/Hypotheses from earlier in the paper**, not to some generic notion of "success." If you cannot draw a line from your Evaluation results back to a specific requirement or hypothesis stated earlier, the evaluation is under-specified.
4. **Which convention to use is a venue-matching decision, not a rigor decision.** Cases 1-4 show DSRM-labeled structuring works across four different entry points; Case 5 shows the ISDT convention (§6a) achieves the same rigor while reading like a "normal" theory-driven empirical IS paper. Check 2-3 recent papers from your target venue before choosing.
5. **Structuring conventions stack, they don't compete.** Case 6 uses ISDT (§6a), the computational-DSR framing (§5a), merged Demonstration+Evaluation (§8-§9), and the compressed back-half structure (§11a) all at once. Don't treat these as an either/or menu — check what combination your target venue's recent papers actually use, since the answer is often "several of these together," not just one.
