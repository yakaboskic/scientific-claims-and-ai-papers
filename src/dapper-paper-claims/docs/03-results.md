# Planned experiments: claim-native papers for ML/AI <!-- \label{sec:results} -->

## Status and contribution test

No results are reported. The experiments below are a proposed plan, not findings or a claim that DAPPER already improves agent performance. The working target is an ML/AI contribution suitable for a KDD-type conference; venue and track remain switchable once the benchmark, results, and next call for papers are clear.

The central test is whether a source-linked claim representation makes an AI consumer's reasoning over scientific papers more accurate, scope-preserving, evidence-grounded, or reusable than strong access to the same paper materials. A schema, converter, and fluent generated paragraph are not by themselves an ML contribution. The paper needs a reproducible task, held-out evaluation, credible baselines, and evidence that the structured claims change what systems can do.

## Study-wide design and power

Freeze source snapshots, permissions, the DAPPER release, prompts, model versions, extraction/review procedures, task wording, baselines, and scoring rubrics before confirmatory evaluation. Use separate development/pilot papers and held-out evaluation papers; split by paper and, where possible, author team or connected citation component. The test questions and reference labels must not be used to create claim bundles, tune prompts, or decide which tools are exposed. Keep automatic extraction and author-reviewed packaging as distinct treatments.

The candidate primary endpoint is **joint evidence-grounded task success**: a response is correct, preserves the claim's meaning-changing scope and uncertainty, and cites evidence that supports its substantive statements. An explicit, well-supported “not answerable” response counts as correct on designated unanswerable tasks. Report each component, citation quality, unsupported additions, abstention, and execution success separately; do not hide trade-offs in one aggregate score. Before the study, select one primary condition contrast and one minimum practically meaningful difference. Other arms, tasks, and ablations are secondary or use a prespecified multiplicity procedure.

**Confirmatory power target:** 90% at two-sided α=.05 for one primary comparison. Set the minimum meaningful effect from a separate pilot and stakeholder judgment. As rough, unclustered paired-design references, standardized effects of 0.5 and 0.3 require about 44 and 119 independent pairs, respectively. Final sample size comes from simulation with paper/citation clustering, repeated ratings, exclusions, and multiplicity. If the available independent corpus is too small, narrow the claim or label results exploratory rather than counting more questions from the same papers. Estimating a field-level proportion to ±5 percentage points at 95% confidence needs about 385 independent annotations in the worst case; clustering increases this.

## Experiment 1 — Validation layers: is the package faithful and useful?

### 1A. Extraction fidelity and coverage

**Problem.** A structurally valid record can still omit a central claim, misattribute an interpretation, lose an important condition, or point to evidence that does not support the statement. Counts of successfully encoded fields alone cannot establish faithful extraction.

**Task and plan.** Sample development and held-out papers across paper types, claim types, source layouts, supplementary-material availability, and code/data availability. Include failed and partial conversions in the denominator. Independent annotators, blind to system output where feasible, mark source-grounded claims, attribution, scope/qualifiers, reported uncertainty, evidence direction, citation/source locators, and material that is absent or ambiguous. Adjudicate disagreements with domain experts using a frozen guide. Compare automatic DAPPER, any generic schema-guided extractor, and author-reviewed DAPPER; preserve their provenance separately. A cited sentence or table is not gold support until its content and scope are checked.

**Measures and decision.** Report field-level precision/recall or accuracy, source-locator resolution, coverage, unsupported additions, omitted qualifications, unknown handling, annotator agreement, and correction effort. Report results by paper and extraction condition, not just pooled field counts. Machine validation (schema, identifiers, required links) is a separate structural endpoint, not a semantic-fidelity score.

**Power.** Use a pilot-based, paper-clustered simulation to size estimates of field-level errors and stratified failure rates. The 385-label figure above is only an unclustered precision benchmark. Estimate annotation time before fixing sample size.

### 1B. Consumer utility under matched source access

**Problem.** A model may answer well because it saw more source information, had executable tools, or received human curation—not because DAPPER's representation helped. Conversely, exact-answer matching may penalize scientifically equivalent reasoning or reward a lucky entity match without support.

**Task and plan.** Use held-out questions that require evidence tracing, preserving scope, distinguishing conflicting results from different conditions, identifying an unanswerable question, or selecting/reproducing a supported analysis. Compare the same frozen model and source versions under: full-paper/supplement retrieval; generic structured extraction or a plain claim ledger; automatic DAPPER; and author-reviewed DAPPER. Add Paper2Agent's resource/executable layer where the material permits, and test Paper2Agent plus DAPPER on a feasible subset for complementarity. Use a content-matched author-reviewed prose package to distinguish structure from extra human annotation. Match evidence, context/tool budgets, retrieval access, and execution permissions where possible; clearly label contrasts that cannot be matched. Choose the primary comparator before confirmatory testing rather than selecting whichever baseline performs worst.

Two independent graders blinded to condition should score correctness, scope/uncertainty preservation, evidence/citation support, unsupported assertions, and abstention against a prespecified rubric. Allow defensible alternatives through adjudication, not literal string matching alone. Query tasks must be held out from extraction and prompt development.

**Primary outcome and power.** Average task outcomes by paper/citation cluster before paired inference. Target the study-wide 90% power level using pilot-based clustered simulation; the paired examples above are rough references only. Report confidence intervals and per-paper results. If the primary effect is absent, report parity or limited benefit; do not claim superiority from secondary outcomes alone.

### 1C. Reuse, reproduction, and practical cost

**Problem.** Correctly locating a claim does not show that a published method or result can be reused, and a one-time preparation burden can outweigh gains in query performance.

**Task and plan.** On a subset with lawful, runnable materials, ask an independent user or agent to trace a claim to its analysis inputs and reproduce or modify a documented result. Independently compare outputs and scientific equivalence, not only whether one program matches its own reference implementation. If data, code, licenses, or provenance are missing, the correct outcome is “not reproducible from the supplied package,” not exclusion or fabricated execution. Measure preparation, review/correction, failed attempts, query time/cost, and maintenance separately. Do not assume that participant interaction logs are exempt from institutional research review.

**Power.** Treat reproduction and cost as descriptive unless pilot data support a paired, paper-clustered comparison; repeated runs of one paper are not independent cases.

## Experiment 2 — Temporal holdout: can earlier claims support later reasoning?

**Problem.** Random paper splits can leak later terminology, conclusions, or citation patterns into both development and test data. They do not show whether a claim bundle built from the literature available at the time helps an agent reason about a subsequent scientific question.

**Task and plan.** Identify dated anchor papers and later papers that cite them and substantively extend, qualify, or challenge their claims. Define a strict cutoff before each target paper's first public release (including preprints), deduplicate versions, and expose only papers and DAPPER bundles available before that cutoff. The frozen language model is **not fine-tuned** on future papers; this is a time-restricted evidence-access test. A blinded domain expert creates a neutral research question based on the later work's problem, without revealing its answer, result, or citation list. The agent must retrieve relevant pre-cutoff claims, build a qualified evidence chain, identify a supported next analysis or explicit evidence gap, and distinguish what the old literature does not establish. The later paper's blinded evidence path and conclusions provide one reference, not an assumption that the later paper is infallible.

Compare DAPPER access with strong retrieval over exactly the same pre-cutoff full texts and supplementary material, using the same model, budget, and tools. Where feasible, include a generic structured-claim baseline. Hold out entire citation-connected components or time windows so near-duplicate papers and derivative versions cannot cross splits. Do not give the agent a target abstract or query wording that leaks the later conclusion; publish the neutral queries and leak audit with the benchmark.

**Measures and decision.** Primary candidate: expert-rated quality of the supported reasoning chain—relevant prior claims found, their scopes retained, and each conclusion linked to appropriate pre-cutoff evidence. Secondary measures include recovery of the later paper's cited antecedents, appropriate uncertainty/abstention, novel-but-unsupported claim rate, and actionable analysis-plan quality. This is a retrospective simulation of time-limited access, not proof that an agent predicted or caused a discovery. A true prospective forecasting study would require registering predictions before the future result exists and is a separate, longer-term design.

**Power.** Use later-paper/citation components—not queries or edges—as independent units. Simulate sample size for 90% power on one paired score using pilot variance and rubric reliability; too few lineages means exploratory scope or a wider corpus. The 44-pair example is unclustered only.

## Experiment 3 — Claim-to-claim links within citation maps

**Problem.** A paper citation graph records that one paper cites another; it does not say which propositions relate, whether evidence supports or contradicts a specific claim, or whether a citation is only background. Raw embedding similarity also confuses shared topic with evidential relation.

**Task and plan.** Select a versioned, topic-bounded corpus with a complete, dated citation map and source documents. Encode claims and source locators, then sample claim pairs stratified by direct citation, multi-hop citation distance, no direct citation, shared experiment/dataset, and topical similarity. Independent experts label relations such as same/near-equivalent proposition, supports, qualifies, challenges/refutes, extends/applies, methodological dependency, or no evidential relation, retaining scope and source evidence. Do not equate a missing citation with no scientific relation. Implement any cross-paper proposition-link field as an explicit, versioned DAPPER extension if the current schema does not already define the needed semantics.

Test whether a claim-level graph can recover expert-labeled relations and whether it adds useful retrieval beyond citation-only networks and text-similarity baselines. The task can ask an agent to find the lineage and evidence for a proposition across a cited body of work, then explain whether later papers replicate, extend, delimit, or contest it. Hold out entire papers/authors and citation components; avoid random pair splits that share the same papers on both sides.

**Measures and interpretation.** Report relation-class precision/recall and macro-F1, source-grounded edge accuracy, calibration/abstention, and ranking of relevant claim paths for held-out queries. Compare against citation distance alone and text-only similarity; include a human-labeled ceiling. Analyze whether citation proximity predicts relation type, but treat any correlation as descriptive: citation distance is not a gold label for support or truth. The claim map is useful if it surfaces correctly supported relationships or improves a held-out lineage task, not merely if the plotted network looks coherent.

**Power.** Sample by paper/citation component; claim pairs are not independent. Use pilot prevalence and within-component dependence to power one primary metric against citation-only at 90%; keep rare classes exploratory until adequately sampled.

## Experiment 4 — Round-trip reconstruction: can accounts preserve a paper's meaning?

**Problem.** DAPPER's design links a ScientificAccount to a paper-like paragraph, but lexical similarity to an author's prose is not a reliable measure of scientific fidelity. A fluent reconstruction may drop qualifiers, distort a result, or invent a citation.

**Task and plan.** From a held-out source passage and its supporting materials, create a DAPPER ScientificAccount with claims, scope, evidence locators, uncertainty, and attribution. Freeze the account and generate a paragraph without giving the generator the original paragraph or source prose. In the matched baseline, give the same model the same source material and ask it to write a paragraph directly. Include the human-authored paragraph as a reference, not as prompt context. Separate automatic accounts from author-corrected accounts; a content-matched unstructured human summary controls for added curation. Split by paper and author team, and never tune the generator against test paragraphs.

Experts blinded to condition score atomic scientific-content coverage, correctness, meaning-changing scope and uncertainty, evidence/citation support, unsupported additions, omissions, role coverage (question, approach, findings, synthesis), readability, and editing burden. Citation resolution and support are checked against the underlying source. Text-overlap/semantic-similarity metrics can be reported as secondary diagnostics only; high overlap is neither necessary nor sufficient for fidelity.

**Decision and power.** Set the semantic-fidelity non-inferiority margin with domain experts and pilot variance before opening the confirmatory set; require no material loss of citation support or unsupported-addition rate. Simulate the 90% paired comparison across papers using this margin; the 44-pair superiority example does not apply. If no defensible margin is agreed, report component scores, not overall “reconstruction accuracy.”

## Ablations, robustness, and reporting gates

These are component ablations within the validation studies, not substitutes for the temporal or citation-map experiments. Remove explicit scope, evidence relationships, provenance/source anchors, and the account-to-paragraph layer one at a time while holding the underlying source package, retrieval, model, and budget constant. Add a content-matched prose condition so any gain is not simply credit for human-added information. Ablations answer which representation components help; temporal holdout tests transfer through time; the citation-map study tests cross-paper relationship validity; reconstruction tests round-trip semantic fidelity.

Vary question wording, source completeness, paper genre, and at least one model family where feasible. Include ambiguous, contradictory, near-miss, and unanswerable tasks. Report every attempted paper, conversion failures, missing or inaccessible artifacts, excluded tasks, human interventions, and the reason for each exclusion. Report automatic and assisted conditions separately, with paper-/component-clustered confidence intervals, field-level extraction errors, and cost/time accounting. Public Paper2Agent questions may be used as compatibility checks, but not as fresh confirmatory tests if used during development.

Before confirmatory evaluation, lock the corpus and temporal cutoffs, benchmark splits, annotation guide, relation taxonomy, primary contrast and endpoint, minimum meaningful effect/non-inferiority margin, sample-size simulation, exclusions, analysis code, and venue-specific disclosure requirements. A positive result on one task must not be generalized to all papers or agents. The KDD-style venue and track are provisional; choose among a science-application, general-method, or dataset/evaluation framing only after the second-cycle call and the pilot clarify the paper's actual contribution. No results or venue acceptance are implied by this plan.
