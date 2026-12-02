# DAPPER: two parallel papers

Updated 2026-11-24. **Settled direction:** develop the papers contribution and the broader papers-plus-resources contribution in parallel. Paper A is now being shaped as an ML/AI evaluation contribution, provisionally targeting the KDD 2027 second cycle; exact date and track are not yet confirmed. Dates are research targets, not acceptance predictions.

## Separate contributions

| | Paper A: claim-native papers | Paper B: inference-ready scientific knowledge |
|---|---|---|
| Source | `src/dapper-paper-claims/` | Existing `src/dapper-standard/` |
| Question | Does packaging a paper as source-linked DAPPER claims help another scientist or agent inspect, reuse and extend its findings? | Does a common representation of papers AND biomedical resources enable valid reasoning across literature and data? |
| Product | Extraction/packaging skill, validator, author-review workflow, queryable claim bundles and evaluation corpus. | Resource adapters and paper bundles in a common knowledge base, with provenance-aware reasoning and executable follow-up analyses. |
| Decisive evidence | Faithful extraction and downstream utility beyond strong paper/RAG/Paper2Agent baselines; independent reuse, not only author demonstrations. | Tasks requiring BOTH literature and resource evidence; valid scope, evidence independence, dataset suitability, execution and independently checked conclusions. |
| Boundary | Within-paper use; bounded paper-to-paper comparison if feasible. No dependency on CFDE coverage. | Literature–resource reasoning is the main new result, not a repeat of the February extraction benchmark. |
| Timing | Preprint target February 1–7, 2027; KDD 2027 second-cycle submission if the official call and readiness gate fit (expected February; exact deadline TBD). | Science submission target September 2027. |
| Venue | KDD-type ML/AI venue is the working target, not a commitment; track and alternate venue depend on the results and official calls. | Science is the requested target, not a prediction of acceptance. |

Both use DAPPER for **inference-time readiness**, not training tensors or certification of scientific truth. Share converters and schemas, but use distinct primary questions, held-out tests and principal results. Cite the earlier paper and disclose overlapping artifacts/data. Do not withhold essential validation from Paper A to reserve it for Paper B.

## Reading the call

The November 23 transcript is incomplete and sometimes mistranscribes names. Around 09:06–14:02, Jason proposes author-side packaging at submission: a simple skill over manuscript, figures, code and results, not only post-hoc agentification. Around 17:47–20:17 and 38:49–42:29, the discussion separates the tractable paper product from the larger literature–resource reasoning vision. Around 23:47–27:51, the priority is a tangible “without/with DAPPER” scientific task.

PIGEAN, EAGGL and FALCON are candidate internal anchors, not a representative confirmatory sample. Confirm exact identities, versions, permissions and readiness. The hundreds of encoded papers discussed are an aspiration, not a committed sample size or existing dataset. Author agreement helps establish intent but is not independently adjudicated source truth.

## February framing and visible use case

**Working framing:** “From papers to auditable scientific claims with DAPPER.” Paper2Agent makes paper methods callable; the proposed DAPPER contribution makes claims, conditions, evidential relationships and history inspectable and reusable. The ML/AI contribution should be the benchmarked effect of claim-native representation on agent reasoning and evidence-grounded reuse—not the standard or a converter alone. This needs direct evidence: the published Paper2Agent already includes a structured resource layer and multi-paper composition.

Proposed lead demonstration: a researcher inherits an analysis, asks which result supports a conclusion and under what assumptions, follows the claim to the source passage/figure/result artifact, and reproduces or modifies a supported analysis. Compare against the strongest baseline using the same materials. Do not pre-script a baseline failure.

Candidate tasks: trace source support; recover qualifiers and uncertainty; distinguish conflicting findings from different tissues/cohorts; reproduce a documented result or correctly declare missing code/data; render a faithful citation-linked account. Bounded correction/change-impact analysis is optional, not another February prerequisite. A readable paragraph is not proof of semantic correctness.

## Validation proposal: leave room for the next discussion

Separate extraction fidelity, structural/referential validity, consumer utility and adoption effort. Candidate primary endpoint: held-out answers jointly correct, scope/uncertainty preserving, and supported by their citations. Report components and abstention separately. For execution, check outputs and scientific equivalence, not just agreement with one implementation.

Compare the same model/source versions under: full paper/supplements/code with strong retrieval; generic structured extraction or a plain claim ledger; Paper2Agent's resource layer and executable layer where applicable; automatic DAPPER; and author-reviewed DAPPER as a separate assisted condition. Include **Paper2Agent + DAPPER** on a feasible subset to test complementarity. Match evidence, permissions, tools and budgets; disclose differences that cannot be matched. Author-reviewed DAPPER versus an unassisted baseline measures a workflow, not the schema alone: add a content-matched unstructured author-reviewed condition.

Lock the corpus, schema/profile, guide, prompts and rubrics before evaluation. Split at paper/author-team level. Independent annotators establish claims and source/evidence spans; authors clarify intent without overriding source support. Freeze labels before revealing outputs. Blind answer scoring and use multiple raters. Keep failed conversions, unanswerable/near-miss questions, negative findings, inaccessible evidence and missing inputs in the accounting. Sample size, meaningful effect and statistical analysis remain open, informed by pilot variability and paper-level clustering—not copied from Paper2Agent's question counts.

Ablate scope, evidence relationships and provenance while keeping underlying source access constant. Distinguish removal of content from changing representation. Measure preparation, author correction, failed attempts, query cost and maintenance separately. Use current-model baselines and, if feasible, another model family. Public Paper2Agent tasks are useful compatibility/regression tests, not uncontaminated primary tests after development on them.

## Schedule and decision gates

| Window | Paper A | Parallel Paper B |
|---|---|---|
| Now–early December 2026 | Confirm packaging contract, anchor papers, owners, permissions and visible user task. | Retain resource work; select a literature–resource question. |
| December | Implement extraction/validation/review; run internal anchors and an external pilot. | Continue resource adapters/provenance and feasibility tests. |
| Early January 2027 | Freeze the evaluation profile, sources, held-out tasks and rubric. A pinned study release, not a promise of DAPPER v1. | Use compatible versions without waiting for journal review. |
| January | Run held-out baselines, annotation, ablations and independent reproduction; draft figures. | Preliminary cross-source evidence for existing K99 plan. |
| Late January | Readiness gate: working released tool, measured bounded claims, reproducible benchmark and limitations. If missing, revisit scope/date explicitly; do not substitute a demo for results. | Protect resource and K99 capacity. |
| February 1–7 | Preprint target after author/rights approval. | Resource work continues. |
| February 8–28 | Run independent checks and prepare the KDD-cycle submission if the official deadline, scope and readiness gate fit. Otherwise choose a later ML/AI venue or a journal—never submit the same or substantially similar manuscript concurrently. | Broader protocol work continues. |
| March–June | Adoption/revisions as appropriate. | Pilot/freeze in March; principal experiments complete by end of June. |
| July–September | Journal-dependent revisions; no acceptance date promised. | July analysis, full August draft, external critique, September Science submission. |

**Dependency correction:** CEER Bridge on February 16–17 is AFTER the preprint target and cannot supply required preprint evidence. Recruit the evaluation corpus earlier or narrow scope explicitly. Hackathon deposits can be a clearly labeled submission-stage extension only if permissions, quality checks and the protocol permit; otherwise use them later. Other proposed SEER/CFDE events have no confirmed dates here. Do not invent dates. The existing late-February shared interchange freeze also comes too late for the preprint, hence the separate early-January study-profile freeze.

Distinguish benchmarking deposited artifacts from research on participants. Obtain an institutional determination before collecting interaction logs, timings, interviews or other participant research data; do not assume exemption. Determine permissions for unpublished papers, redistribution and external model/API use independently. Participation alone does not determine authorship.

The genetics manuscript, K99 and CHI study remain on the map. Another paper does not add capacity: confirm evaluation and annotation/reproducibility leads and protect genetics/K99 time. Additional owners are not assigned here.

## Venue assessment: KDD-first, still changeable

The current target is a **KDD-type ML/AI conference contribution**, subject to the second-cycle call and the evidence. KDD 2027 confirms a February cycle and its FAQ says that cycles accept both new submissions and eligible resubmissions; the exact second-cycle dates and track call remain unannounced as of this update. The KDD 2027 AI for Sciences call values a rigorous biological-science application and interdisciplinary contribution; the Research track is a better candidate if the primary result is a generalizable methodology; a Datasets & Benchmarks framing may fit if the benchmark/corpus is the principal contribution. Do not select among tracks until the applicable second-cycle calls are available. These are fit judgments, not editorial feedback.

ICML 2027 is a high-impact alternative but its abstract/paper deadlines (January 14/22) are earlier than the preprint plan. It would need the same rigorous ML evaluation, ready by January. COLM is a possible later option only if language-model evaluation is central; its 2027 deadline was not posted as of this update. The earlier Nature Methods and Nature Machine Intelligence assessments remain contingencies if the results or schedule favor a journal; no parallel submission of the same or substantially similar paper is permitted.

Do not lock Nature Methods because the previous draft used that framing. Its [scope](https://www.nature.com/nmeth/aims) explicitly requests strong validation, comparative performance and an important biological application. It remains plausible if this is a reusable biological research method with convincing biological utility—not only extraction or better answers.

[Nature Machine Intelligence](https://www.nature.com/natmachintell/aims) is a more natural provisional fit if the central advance is generalizable AI reasoning over claim-native scientific objects, with strong representation controls and task/model transfer. That fit does not remove its novelty bar. Nature Communications is another candidate for a substantial interdisciplinary biomedical workflow; Bioinformatics or an appropriate NLP venue may be more proportional if extraction/benchmarking dominates. These are strategic judgments, not editorial feedback. Choose after the January evidence review.

## Open decisions

- What single user capability should the lead figure establish?
- Is author-side publication primary, or automatic extraction with optional author review?
- Which independent papers, teams and reference annotations can be secured before January?
- Which Paper2Agent tasks can be rerun, and which new scope/evidence tasks are essential?
- Which KDD second-cycle track best matches the actual principal result, once the call is released?
- What results would justify switching to another ML/AI venue or to a journal?
- Who owns evaluation/curation while resources, genetics and K99 continue?

See `paper2agent-validation-assessment.md` and the downloaded sources in `../sources/paper2agent/`.
