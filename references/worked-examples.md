# Nine Worked DSR Examples

Cases 1-4 are from Peffers, Tuunanen, Rothenberger, & Chatterjee (2007), who validated the DSRM by retroactively applying it to four already-published IS studies, one per research entry point. These are condensed, structure-preserving summaries — use them as models for how much detail to put in each activity, and how to phrase the transition from one activity to the next. Short quotations are marked; everything else is paraphrased.

Case 5 is a more recent journal example that never uses DSRM activity labels at all — it follows the ISDT convention described in `section-guide.md` §6a. Read it alongside Cases 1-4 to see how the *same* six activities can be communicated through a structurally different, equally rigorous convention.

Case 6 is a 2025 top-journal AI/computational-artifact example — it uses the ISDT convention *and* the "computational design research" framing (§5a) *and* the compressed back-half structure (§11a) simultaneously, showing how these three variants combine in practice rather than being mutually exclusive choices.

Case 7 is a second, earlier (2023) computational-artifact example from the same journal. It is described only where it *differs* from Case 6 — read Case 6 first. Comparing the two is what motivated generalizing §5a, §6a, §9.5, and §11a to describe a range rather than one fixed pattern: don't treat any single case's exact choices (which significance test, whether there's a Novelty column, which compressed-structure variant) as the one correct way to write a computational-DSR paper.

Use this file when you're stuck on "how much should I actually write for Activity X" — see how little text a well-executed real paper spent on some activities (e.g., Demonstration) and how much it spent on others (e.g., Design and Development).

Cases 8-9 are a **different kind of case** from 1-7. They don't walk through the six DSRM activities — Abbasi et al. (2024) (the same source as §5a's impediment table and abstraction-spectrum discussion) describes them only in terms of how the published paper's positioning *navigated specific reviewer impediments* during peer review. Use Cases 8-9 when you're stuck not on "how much to write" but on "how do I actually answer this specific reviewer objection" — they show the impediment table in §5a applied to real papers.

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

## Case 7: DTV-AMI — Attention-Based Deep Learning for Multimodal Review-Based Sales Prediction — Earlier Computational-DSR Example (Differences from Case 6 Only)

**Source**: Chen, Huang, Xiao, Zhang, & Zhao (2023), "Attending to Customer Attention: A Novel Deep Learning Method for Leveraging Multimodal Online Reviews to Enhance Sales Prediction," *Information Systems Research* (Articles in Advance).

Read Case 6 first — this entry only records where this paper does something differently, not the full walkthrough.

- **No "computational design research" framing at all**: unlike Case 6, this 2023 paper cites only Hevner et al. (2004) and Gregor & Hevner (2013) ("a sound design rationale... is important for establishing a design science contribution") — it predates Abbasi et al. (2024), so it has no Rai (2017)/Abbasi et al. (2024) citations. Confirms §5a's point that this framing is a recent addition, not a rigor requirement.
- **Multiple theories under one self-authored framework, not one kernel theory**: its four design components (timeliness, semantic diversity, voting-awareness, and adaptive text-image attention) are each grounded in a *different* prior theory (dual-process theory; selection-effect literature; information-processing/message-learning theory; the elaboration likelihood model), unified by an overarching "process-granularity framework" the authors construct themselves rather than adopt from prior literature. See §6a's "Variant: One Framework, Multiple Theories."
- **Simpler requirements table**: "Table 1. Summary of Customer Attention Indicators" has five columns (Attention indicator | Granularity level | Theoretical rationale | Challenge | Proposed solution) — no Novelty column, no Module column, no numbered Metarequirement/Metadesign labels. Still fully traceable; just simpler because the artifact has fewer, more tightly-coupled components than Case 6's.
- **Different robustness and significance-testing choices**: reports mean(SD) over 50 estimates from five independent runs of 10-fold cross-validation (rather than multi-seed repetition), and uses Tukey-Kramer post-hoc pairwise comparison reported at a stated significance level (rather than Diebold-Mariano). See §9.5's now-broadened list of examples.
- **Explanatory/exploratory analysis, same pattern as Case 6 but independently arrived at**: a dedicated "Exploratory Analysis" subsection visualizes each attention mechanism's learned weight pattern and checks it against the theoretical prediction (e.g., does the timeliness mechanism actually up-weight recent reviews?) — functionally the same move as Case 6's "Explanatory Analyses," under a different name. This is why §9.5 now treats this as a standing convention rather than a one-off.
- **A dedicated, explicitly-named "Ablation Analysis" subsection** (5.5) removes each of the four mechanisms one at a time — same underlying technique as Case 6's numbered ablation experiments, different presentation (one subsection covering four sub-comparisons, rather than one numbered "Experiment" per comparison).
- **No named design principles, no economic value analysis, no methodological transfer table**: the Contributions and Implications section states three contributions in plain prose (conceptual, methodological, empirical) and four practical implications, including one sentence noting the method "is general and can be adapted to many other application domains" — the same generalizability *idea* as Case 6's Table 8, but expressed as a single sentence rather than a dedicated table. Confirms these Case 6 devices are strong optional techniques, not required components of a computational-DSR paper.
- **A third back-half compression variant**: "6. Contributions and Implications" followed directly by "7. Conclusion" — where "Conclusion" itself contains both the closing summary *and* the limitations/future-work discussion, with no separate "Limitations" heading. Different from Case 6's "no Conclusion heading at all" variant. See §11a for both variants side by side.

**Takeaway for your own paper**: use Cases 6 and 7 together as evidence of a *range*, not a single template. Both are rigorous, both are computational-DSR, both were accepted at the same top journal — but they differ on citation currency, theory-grounding structure, requirements-table complexity, choice of significance test, robustness-reporting method, and back-half compression variant. Match your own choices to your target venue's most recent papers and to what your specific artifact actually needs, not to whichever case you read most recently.

---

## Case 8: Etudo & Yoon (2024) — Navigating "Computation over Representation" and "Moving Target" via Artifact Typology

**Source**: Etudo, U., & Yoon, V. Y. (2024), "Ontology-Based Information Extraction for Labeling Radical Online Content Using Distant Supervision," *Information Systems Research*, 35(1), 203-225. Described here as reported by Abbasi et al. (2024) Table 3 and §4.1.3/§4.2.2, not from the original paper directly.

**The artifact**: a belief ontology (capturing radicalization ideology knowledge) that feeds a downstream frame resonance detection system (FRDS) — a knowledge model paired with a predictive/ML component, in the §5a artifact-typology sense.

**Impediments faced and how positioning addressed them**:
- **Computation over representation** — the review team questioned the ontology's novelty from a "pure computational design" standpoint, and pushed for extensive benchmarking of ML text-classification approaches (e.g., brute-force LLM fine-tuning on labeled data) instead. The authors argued that large-scale collection of ideology knowledge was a **prerequisite** — "no ML-based detection systems could exist" without it — reframing the artifact as a knowledge model rather than a computational artifact, which shifted which evaluation norms applied (§5a's Artifact Typology).
- **Moving target** — because the FRDS ML component was designed as a *consequent* of the belief-ontology artifact rather than the paper's core claim, SOTA churn in deep-learning text classification became largely irrelevant to the paper's actual contribution.
- **Idiosyncratic instantiation** — the paper scoped itself explicitly around *belief ontology construction* (not generic radical-content detection), which pre-empted "why does this only work in this domain" pushback by making the domain-specific scope the point of the contribution, not a limitation of it.
- **Incommensurable perspectives** — extensive-methodological-novelty demands from IS-data-science-minded reviewers were managed by moving the paper's positioning further toward the design-theory end of the abstraction spectrum (§5a) — theory-guided design (collective action framing theory) of a three-artifact system, rather than a single benchmarked model.
- **Necessary characteristics**: novelty via the ontology artifact itself embedded in a three-pronged discovery/detection system; downstream impact via a deployed prototype.

**Takeaway for your own paper**: if your artifact bundles a knowledge/representation component with a downstream ML component, decide *which one is the paper's actual claim* and frame the other as its prerequisite or consequent — this single framing choice determines which of the six impediments you're even exposed to.

---

## Case 9: Li, Larsen & Abbasi (2020) — Navigating "Moving Target" and "Incommensurable Perspectives" via the Abstraction Spectrum

**Source**: Li, J., Larsen, K., & Abbasi, A. (2020), "TheoryOn: A Design Framework and System for Unlocking Behavioral Knowledge Through Ontology Learning," *MIS Quarterly*, 44(4), 1733-1772. Described here as reported by Abbasi et al. (2024) Table 3 and §4.2.2/§4.3.2, not from the original paper directly. (Not to be confused with Case 5's Xia et al. 2024 JMIS paper — different artifact, different journal.)

**The artifact**: BOLT (Behavioral Ontology Learning from Text), a design theory, instantiated as TheoryOn, a predictive/ontology-learning system for extracting behavioral knowledge from text corpora.

**Impediments faced and how positioning addressed them**:
- **Moving target** — by proposing BOLT as a formal design theory and presenting TheoryOn as *one instantiation* of it, reviewer questions about how the system compared with the latest deep-learning text-classification advances became questions about the theory's validity, not about whether the specific 2020-era architecture was already obsolete.
- **Incommensurable perspectives** — some reviewers wanted more methodological novelty in the ML/deep-learning architecture itself. The authors managed this by explicitly positioning the paper further right on the abstraction spectrum (§5a) — closer to design-science formalism, further from IS-data-science/analytics norms — which reset what "enough" methodological novelty meant for this paper.
- **Idiosyncratic instantiation** — the paper explicitly scoped itself to *disembedding behavioral knowledge* specifically (not general NLP/text categorization), pre-empting "why doesn't this generalize to X" pushback by making that scope the domain-adaptation contribution itself.
- **Prediction dilemma** — addressed directly in Evaluation: extensive benchmarking against existing ontology-learning alternatives per component, an experiment showing performance deltas improved *users'* task performance and perceived utility (not just accuracy), plus a qualitative applicability check via a focus group.
- **Necessary characteristics**: novelty via tackling the specific problem of disembedding behavioral knowledge with a named design framework and system; downstream impact via both user-study results and reported field-usage metrics (engagement, reach) for a deployed prototype.

**Takeaway for your own paper**: "moving target" and "incommensurable perspectives" are often the *same underlying fix* — state a formal design theory (or explicitly commit to a point on the abstraction spectrum) so that both the SOTA-churn objection and the "not enough ML novelty" objection get redirected toward evaluating the theory/positioning instead of the specific architecture.

---

## Cross-Case Pattern: What Stays Constant Regardless of Entry Point or Convention

Across Cases 1-7 (which share the DSRM-activity structure that this pattern describes; Cases 8-9 serve the different purpose described in their own intro above), six things hold regardless of where the research started or which structuring convention it used:
1. **The six activities are always present in the final paper**, even when the paper doesn't use DSRM language at all (Cases 5-7) or the original research didn't use it (Cases 1-4 as retrofitted by Peffers et al.).
2. **Design & Development is always the longest section.** Across all seven cases, the researchers spent the most space explaining *design decisions and their theoretical grounding* — this validates the section-guide's advice to allocate ~30-40% of the paper to Artifact Design & Development, whichever convention names it.
3. **Evaluation always compares back to stated Objectives/Metarequirements/Hypotheses from earlier in the paper**, not to some generic notion of "success." If you cannot draw a line from your Evaluation results back to a specific requirement or hypothesis stated earlier, the evaluation is under-specified.
4. **Which convention to use is a venue-matching decision, not a rigor decision.** Cases 1-4 show DSRM-labeled structuring works across four different entry points; Cases 5-7 show the ISDT convention (§6a) achieves the same rigor while reading like a "normal" theory-driven empirical IS paper. Check 2-3 recent papers from your target venue before choosing.
5. **Structuring conventions stack, they don't compete.** Case 6 uses ISDT (§6a), the computational-DSR framing (§5a), merged Demonstration+Evaluation (§8-§9), and the compressed back-half structure (§11a) all at once. Don't treat these as an either/or menu — check what combination your target venue's recent papers actually use, since the answer is often "several of these together," not just one.
6. **Within any one convention, the specific execution still varies — match your artifact, don't clone one paper.** Cases 6 and 7 both use ISDT + computational framing + a compressed back half, yet differ on citation currency, single- vs. multi-theory grounding, requirements-table complexity, which significance test, and which compression variant. A technique appearing in only one of the seven cases (e.g., the Novelty column, economic value analysis) is a strong optional device, not a required element — treat frequency-of-appearance across these cases as a rough signal of how optional a technique is, not as a checklist to complete in full.
