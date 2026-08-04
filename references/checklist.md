# DSR Paper Quality Checklist

Use this checklist to validate a Design Science Research paper against established quality criteria.

---

## Hevner et al. (2004) Seven Guidelines Checklist

| # | Guideline | Description | Check |
|---|---|---|---|
| 1 | **Design as an Artifact** | Does the paper produce a viable artifact (construct, model, method, or instantiation)? Is the artifact clearly described and formally represented? | [ ] |
| 2 | **Problem Relevance** | Does the paper address an important and relevant business/research problem? Is the problem's significance justified? | [ ] |
| 3 | **Design Evaluation** | Is the artifact rigorously evaluated via well-executed evaluation methods? Are utility, quality, and efficacy demonstrated? | [ ] |
| 4 | **Research Contributions** | Are contributions clear and verifiable? Do they include artifact contributions, design foundations, and/or methodological contributions? | [ ] |
| 5 | **Research Rigor** | Are rigorous methods applied in both artifact construction and evaluation? Are kernel theories properly used? | [ ] |
| 6 | **Design as a Search Process** | Is the design process described as a search for an effective solution? Are iterations documented? | [ ] |
| 7 | **Communication of Research** | Is the research presented effectively for both technical and managerial audiences? | [ ] |

---

## DSRM Process Completeness (Peffers et al. 2007)

| Activity | Description | Present? | Well-Executed? |
|---|---|---|---|
| 1. Problem Identification & Motivation | Is the problem clearly defined? Is its importance justified? | [ ] | [ ] |
| 2. Objectives of a Solution | Are solution objectives clearly inferred from the problem? Are they quantitative or qualitative? | [ ] | [ ] |
| 3. Design & Development | Is the artifact's design described with sufficient detail? Is the architecture clear? | [ ] | [ ] |
| 4. Demonstration | Is the artifact demonstrated solving the problem in at least one instance? | [ ] | [ ] |
| 5. Evaluation | Is the artifact evaluated against the objectives? Are appropriate methods used? | [ ] | [ ] |
| 6. Communication | Are problem, artifact, utility, novelty, and rigor communicated effectively? | [ ] | [ ] |

---

## Knowledge Contribution Assessment (Gregor & Hevner 2013)

### Contribution Type
- [ ] **Improvement**: Known problem, new solution — is the novelty of the solution clearly articulated?
- [ ] **Exaptation**: New problem, known solution — is the new problem context clearly justified?
- [ ] **Invention**: New problem, new solution — is the radical novelty demonstrated?

### Knowledge Types
- [ ] **Prescriptive knowledge (Λ)**: Are design principles, design theory, or artifact contributions explicitly stated?
- [ ] **Descriptive knowledge (Ω)**: Is the relationship to behavioral/descriptive knowledge clarified?

### Contribution Clarity
- [ ] Is the contribution positioned relative to existing knowledge?
- [ ] Is the level of artifact abstraction appropriate for the venue?
- [ ] Are contributions framed for maximum impact?

---

## Research Question Quality (Thuan et al. 2019)

- [ ] Are research questions explicitly stated?
- [ ] Do RQs align with the problem statement?
- [ ] Do RQs drive the research approach?
- [ ] Are RQs formulated in DSR-appropriate patterns (how/which/what)?
- [ ] Do RQs cover the relevant DSR aspects (knowing, framing, designing)?
- [ ] Are RQs answerable through artifact building and evaluation?

---

## Structural Completeness

### Required Sections
- [ ] Title — descriptive, includes artifact/DSR indication
- [ ] Abstract — covers problem, approach, artifact, evaluation, contribution
- [ ] Keywords — includes "design science research" and artifact type
- [ ] Introduction — problem, motivation, RQs, contributions, roadmap (roadmap optional if RQs are explicitly numbered)
- [ ] Literature Review — knowledge base grounding, kernel theories
- [ ] Methodology — DSRM process description and method justification, OR an ISDT-based Kernel Theory/Metarequirements table if following that convention (see `section-guide.md` §6a)
- [ ] Artifact Design & Development — objectives, architecture, components (often merged with Methodology under the ISDT convention)
- [ ] Demonstration — artifact applied to problem instance(s) (often merged with Evaluation into one "Experiments and Results" section)
- [ ] Evaluation — rigorous assessment against objectives/hypotheses
- [ ] Discussion — contributions, implications, and (if not pulled into its own section) limitations
- [ ] Conclusion — summary, future work
- [ ] References — includes Hevner 2004, Gregor & Hevner 2013, and either Peffers 2007 or Walls et al. 1992 depending on structuring convention

### Required Visual Elements
- [ ] DSRM process model figure (adapted to the specific research), OR a theory→requirement→artifact framework figure if using the ISDT convention (§6a)
- [ ] Artifact architecture/design diagram
- [ ] Evaluation results table (objectives vs. outcomes)
- [ ] Optional: knowledge contribution positioning matrix

See `visual-elements.md` for the full breakdown of which figure/table type belongs in which section, and the style conventions (color usage, captioning, diagram vs. chart aesthetics) real published papers actually follow — table and figure choices are graded here on whether they follow that logic, not just on whether a table/figure is present.

---

## Common Pitfalls to Avoid

1. **No explicit artifact** — The paper must produce a clearly identifiable artifact
2. **Weak problem justification** — Problem relevance must be argued convincingly
3. **Missing evaluation** — Demonstration alone is insufficient; rigorous evaluation is required
4. **No kernel theory** — MISQ papers overwhelmingly use kernel theories (66.7%); journal submissions should ground designs theoretically
5. **Implicit research questions** — 38.5% of DSR papers lack explicit RQs; always include them
6. **No design rationale** — Each design decision should be traceable to requirements or theory
7. **Confusing DSR with system development** — DSR must contribute new knowledge, not just build systems
8. **Single evaluation method** — Consider mixed evaluation (quantitative + qualitative) for stronger papers
9. **Missing iteration** — DSR is iterative; document at least one design-evaluate iteration cycle
10. **No practical implications** — DSR must address both academic and practical audiences
11. **Undifferentiated contribution** — Clearly state whether the contribution is the artifact itself, design principles, or design theory
12. **Missing roadmap paragraph** — Common convention; include it unless your target venue's recent papers routinely skip it in favor of explicit numbered RQs alone
13. **No statistical rigor for quantitative/computational artifacts** — A single-run performance table with no variance measure and no significance test invites the objection "this margin could be noise." If your artifact is evaluated by a quantitative metric, repeat stochastic experiments across multiple seeds (report mean/SD) and run an appropriate significance test with multiple-comparison correction when comparing against several benchmarks (see `section-guide.md` §9.5)
14. **All-technical requirements table with no novelty differentiation** — If every row of your requirements-to-solution table reads as equally "novel," reviewers of computational/AI-artifact DSR papers will suspect none of it actually is. Explicitly flag which design decisions are genuinely novel vs. standard engineering (see `section-guide.md` §7.1's Novelty-column technique)
15. **Unstated or unmatched validity claims** — Reporting evaluation results without explicitly stating the underlying knowledge claim (criterion, causal, or context) leaves reviewers to guess what's actually being validated, and a causal claim asserted without ablation-style evidence is a common, specific gap reviewers flag. Explicitly state each claim and match it to its validity type before writing the results narrative (see `section-guide.md` §9.4, Larsen et al. 2025)

---

## Evaluation Method Selection Guide

| Artifact Type | Recommended Evaluation Methods |
|---|---|
| Construct | Expert review, Conceptual evaluation, Illustrative scenario |
| Model | Case study, Simulation, Analytical evaluation |
| Method | Case study, Field study, Action research, Controlled experiment |
| Instantiation | Controlled experiment, Field study, Simulation, Performance testing |

| Evaluation Rigor Level | Methods |
|---|---|
| Low (acceptable for conference) | Informed argument, Scenarios, Illustrative example |
| Medium (acceptable for journal) | Case study, Expert evaluation, Field study |
| High (preferred for top journals) | Controlled experiment, Simulation, Multi-case field study |

**For computational/ML artifacts specifically** (see `section-guide.md` §5a and §9.5): multi-seed repetition with mean/SD reporting, pairwise statistical significance testing with multiple-comparison correction, and component-level ablation experiments (one experiment per design decision) are effectively the baseline expectation at top IS journals, not an optional "high rigor" add-on — treat them as required rather than aspirational for this artifact type.

---

## Anticipating Reviewer Questions

Two objections come up often enough in DSR review that it's worth pre-empting them directly in the paper rather than waiting for a reviewer to raise them.

### "Isn't this just action research / a consulting write-up?"

Reviewers sometimes conflate DSR with action research, especially when the entry point is client- or context-initiated (see `worked-examples.md`, Case 4). Peffers et al. (2007) note the two paradigms share substantial assumptions and are genuinely hard to distinguish cleanly, but offer a usable distinction:
- **DSR's origin and center of interest**: design as a component of engineering/computer-science research; the design artifact and the proof of its usefulness are the central contribution.
- **Action research's origin and center of interest**: the researcher as an "active participant" in an organizational context; the focus is the organizational context and the search for solutions within it, not the designed artifact per se.

**How to pre-empt this in your paper**: if your entry point is client/context-initiated, explicitly state that the contribution is the *designed artifact and its generalizable design principles* (not the organizational intervention itself), and show that you retroactively applied the same rigor (theory grounding, evaluation against objectives) a problem-centered study would have applied from the start.

### "Why didn't you follow the DSRM steps in strict 1→6 order?"

The DSRM is explicitly a *nominal* sequence, not a rigid requirement. Peffers et al. (2007) themselves note that a research methodology "should account, as far as it is practical, for the research process in use" rather than forcing research into an idealized order after the fact. If your project deviated from the nominal sequence, name which of these (or similar) applies instead of treating the deviation as a weakness to hide:
1. **Different entry point** — you legitimately started at Activity 2, 3, or 4 (see the four entry-point types); state this explicitly in the Methodology section rather than silently narrating events as if you started at Activity 1.
2. **Iteration back to Design** — Evaluation results led you to revisit Activity 3 before proceeding to Communication. This is expected DSRM behavior ("researchers can decide whether to iterate back to activity 3"), not a flaw — describe the iteration and what changed.
3. **Context-specific process needs** — your research stream (e.g., requirements-engineering methods, a specific engineering sub-discipline) may warrant additional process elements beyond the nominal six; justify the addition with reference to that stream's own methodological literature rather than DSRM alone.

**What not to do**: don't retrofit a false linear narrative onto non-linear research just to look DSRM-compliant — reviewers who know the methodology will notice the seams, and an honestly-described entry point is more convincing than a fabricated problem-first story.
