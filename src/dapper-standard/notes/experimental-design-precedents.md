# Experimental-design precedents for a DAPPER-based resource method

**Scope update, 2026-11-24:** this note preserves the earlier Nature Methods-oriented survey; it is not the current venue decision. The broader manuscript now targets Science with joint literature–resource reasoning. A separate claim-native-papers study targets a February preprint/submission; its venue remains open. See `../../../notes/dapper-two-paper-strategy.md` and `../../../notes/paper2agent-validation-assessment.md`.

These papers are precedents to learn from and adapt, not templates to copy. Together they suggest that a Nature Methods-level methods paper should pair a reproducible converter/tool with a broadly useful resource, direct technical validation, matched baseline comparisons, and evidence that the result changes what researchers can do.

## Two operational meanings of AI readiness

There is no single universal definition of “AI-ready data.” The manuscript separates two operational targets rather than presenting them as an established field-wide taxonomy:

- **Training-time readiness** asks whether examples can enter a model-development pipeline: data are characterized and validated; schemas, units, and features are consistent; labels/targets and task-specific transformations are defined where needed; and splits and leakage risks are controlled. Hiniduma et al. survey data-readiness metrics for AI training, while TensorFlow Data Validation demonstrates schema inference, statistics, anomaly detection, and validation within continuous ML pipelines. Bridge2AI's biomedical criteria extend pre-model preparation to provenance, characterization, ethics, sustainability, and computability.
- **Inference-time agent readiness** asks whether a deployed agent can query an existing resource at answer time, understand what records mean, select relevant evidence, and return claims that can be checked against source records or passages. A Nature Machine Intelligence editorial highlights the need for deployed systems to query dataset semantics and detect changes in annotations; ALCE evaluates answer correctness, fluency, and citation quality for retrieval-and-generation systems.

These targets overlap in FAIRness, data quality, semantics, access, and governance, but are not interchangeable. A training-ready matrix may lack the record-level semantics or evidence links an agent needs to answer and cite a question. An inference-ready resource may still require task-specific cleaning, labels, feature engineering, and split design before it can train a model. This paper uses **inference-time agent readiness** as its target; it does not claim that DAPPER prepares training examples or improves model fitting. Figure 1 should show the two lanes, their shared foundations, and DAPPER's scope on the inference lane.

Useful grounding sources for this distinction:

- Hiniduma, K., Byna, S. & Bez, J. L. [Data Readiness for AI: A 360-Degree Survey](https://doi.org/10.1145/3722214). *ACM Computing Surveys* 57(9), Article 219 (2025): a survey of training-oriented data-readiness metrics.
- Caveness, E. et al. [TensorFlow Data Validation: Data Analysis and Validation in Continuous ML Pipelines](https://doi.org/10.1145/3318464.3384707). SIGMOD 2020: a concrete example of schema/statistics/anomaly validation for training and serving pipelines.
- Clark, T. et al. [AI-readiness Criteria for Biomedical Data](https://doi.org/10.1101/2024.10.23.619844). bioRxiv preprint (first posted 2024; subsequently updated): biomedical pre-model criteria spanning FAIRness, provenance, characterization, ethics, explainability, sustainability, and computability. Treat as a preprint, not a ratified standard.
- [Thinking and rethinking data AI readiness](https://doi.org/10.1038/s42256-026-01288-8). *Nature Machine Intelligence* 8, 1013 (2026): an editorial emphasizing that deployed models need semantic access to evolving datasets, beyond preparation for initial training.
- Gao, T. et al. [Enabling Large Language Models to Generate Text with Citations](https://aclanthology.org/2023.emnlp-main.398/). EMNLP 2023: an inference-time retrieval and answer-generation benchmark measuring correctness, fluency, and citation quality.

## Nature Methods fit and closest precedents

Nature Methods' [content-type guidance](https://www.nature.com/nmeth/content) distinguishes several plausible formats:

- **Article:** a new method or tool, with full technical description and strong validation of performance, reproducibility, general applicability, and potential to enable new biology. This is the closest fit if the contribution is a DAPPER-based converter, validator, and task-evaluation workflow.
- **Resource:** a collection of tools or a large dataset of broad utility and significance. This could fit if the released, cross-resource benchmark or curated resource package becomes a major product of the work.
- **Analysis:** comprehensive performance comparisons of established, related methods or tools. This fits a benchmarking paper where the central contribution is comparison, rather than development of a new conversion method.
- **Registered Report:** a peer-reviewed experimental plan followed by a results stage. The journal says this format is for comparative performance studies, not method-development papers. It may be relevant only if the project is reframed as comparing established readiness approaches before building a new method.

No direct Nature Methods precedent was found for a general “AI-ready biomedical resource” standard or a DAPPER-like claims profile. There are, however, strong adjacent precedents:

### OME-NGFF: standard plus converter and performance benchmark

Moore et al., [“OME-NGFF: a next-generation file format for expanding bioimaging data-access strategies”](https://doi.org/10.1038/s41592-021-01326-w), *Nature Methods* 18, 1496–1498 (2021), is a **Brief Communication**. It motivates a FAIR-compatible format, describes conversion and access implementations, tests a real public image resource, and provides a reproducible latency benchmark across formats and local, remote, and object storage. It reports trade-offs rather than implying one format is universally best.

**Adapt:** make DAPPER a versioned representation with working resource adapters, an openly available validator, and reproducible conversion scripts. Test both conversion fidelity and downstream AI-task outcomes. Report resource types where DAPPER helps, where native representations are already adequate, and where conversion adds cost without benefit.

### scPerturb: resource harmonization with downstream utility

Peidli et al., [“scPerturb: harmonized single-cell perturbation data”](https://doi.org/10.1038/s41592-023-02144-y), *Nature Methods* 21, 531–540 (2024), is a **Resource**. The authors collect heterogeneous public datasets, apply uniform quality control and harmonize annotations, release processed data and code, and demonstrate use for computational method development and benchmarking.

**Adapt:** select biomedical resources with deliberately different schemas and provenance maturity; report inclusion/exclusion rules, source and version, harmonization decisions, and the full processing pipeline. Release the benchmark inputs, annotation guide, validation report, and code so others can reproduce or extend the transformation. Treat breadth and representativeness as a design requirement, not an afterthought.

### Pertpy: modular, interoperable analysis framework

Heumos et al., [“Pertpy: an end-to-end framework for perturbation analysis”](https://doi.org/10.1038/s41592-025-02909-7), *Nature Methods* 23, 350–359 (2026; published online in 2025), is an **Article**. It presents a modular software framework, connects harmonized datasets and metadata to existing analysis libraries, and shows how components support concrete use cases.

**Adapt:** design the DAPPER workflow as modular software rather than only a schema: resource profiling, adapter/extraction, graph validation, citation-linked rendering, and task evaluation should be separately callable and versioned. Show adoption through representative workflows and interoperability with existing biomedical formats/tools.

### Generalizable perturbation benchmark: diverse datasets and held-out settings

Wei et al., [“Benchmarking algorithms for generalizable single-cell perturbation response prediction”](https://doi.org/10.1038/s41592-025-02980-0), *Nature Methods* 23, 451–464 (2026), is an **Analysis**. It compares many methods across many datasets, multiple metrics, and explicit generalization settings, with public processed data, code, and a reproducible environment.

**Adapt:** hold out entire resources or resource families from adapter development; compare matched-information conditions across those resources; use more than one endpoint; and publish a repeatable evaluation environment. This is a stronger model for transfer testing than random record-level splits, which can leak resource conventions into both development and test sets.

### FAIR standards and community process

Swedlow et al., [“A global view of standards for open image data formats and repositories”](https://doi.org/10.1038/s41592-021-01113-7), *Nature Methods* 18, 1440–1446 (2021), is a community-focused **Comment** describing criteria and recommendations for globally applicable imaging standards. Pellequer et al., [“A FAIR road to a bioAFM databank”](https://doi.org/10.1038/s41592-026-03214-7), *Nature Methods* 23, 1927–1931 (2026), is also a **Comment**, outlining the state, challenges, and possible steps toward a high-quality databank. These demonstrate editorial interest in FAIR resources and standards, but they are not substitutes for a primary method evaluation.

**Adapt:** involve resource maintainers and domain users in profile rules, record which rules are consensus versus study-specific, and keep normative claims proportional to the scope of community review. If a standards-governance argument becomes the main contribution, consider a Comment or Perspective; if method development is the goal, retain technical validation as the main story.

## Related experimental designs outside Nature Methods

- **Schema-guided scientific extraction:** Dagdelen et al., [structured information extraction from scientific text with large language models](https://doi.org/10.1038/s41467-024-45563-x), *Nature Communications* 15, 1418 (2024), compares extraction approaches under structured schemas and releases data/code. Adapt its explicit output schema, train/test discipline, and field-level scoring; extend evaluation to source alignment, claim scope, evidence, attribution, and curator correction.
- **Question answering with evidence and abstention:** Dasigi et al., [QASPER](https://aclanthology.org/2021.naacl-main.365/) (NAACL 2021), uses information-seeking questions about full research papers, answers, supporting evidence, and unanswerable cases. Adapt the question-writing/answering separation, exact supporting spans, and “not answerable” option; build questions from held-out biomedical resources rather than treating QASPER as a directly comparable benchmark.
- **Claim verification with rationale spans:** Wadden et al., [SciFact](https://aclanthology.org/2020.emnlp-main.609/) (EMNLP 2020), annotates support/refute/no-information outcomes and rationale sentences for scientific claims. Adapt the separate evidence-direction and rationale judgments; do not reduce AI readiness to truth classification, since DAPPER must also preserve provenance, scope, and uncertainty.
- **FAIR readiness rubrics:** Clarke et al., [FAIRshake](https://doi.org/10.1016/j.cels.2019.09.011), *Cell Systems* 9, 417–421 (2019), combines community-defined rubrics with manual and automated assessment of digital resources. Sun et al., [discipline-specific FAIRness evaluation](https://doi.org/10.5334/dsj-2022-007), *Data Science Journal* (2022), compares evaluation tools and resource assessments. Adapt criterion-level checklists and human review, but pair them with task performance: FAIR or schema compliance alone does not demonstrate AI utility.

## Proposed design decisions to carry forward

1. Separate **transformation fidelity** (did the method encode the resource correctly?) from **consumer utility** (did a system answer a task better?).
2. Keep information access matched across native-resource, native-metadata, DAPPER-graph, and DAPPER-plus-Paragraph arms; report information that each representation omits.
3. Use held-out resources, expert-adjudicated source spans, answerable and unanswerable questions, citation/evidence checks, and component ablations.
4. Measure annotation effort, compute, coverage, errors, and task performance separately; avoid a single unvalidated “AI-readiness” score.
5. Publish the adapter code, schemas, benchmark tasks, reference annotations where licensing permits, environment, and failed/unsupported cases.

## Training-time versus inference-time agent readiness

The manuscript's two-mode distinction is an operational framing for this paper, not a universally adopted taxonomy. Existing “AI-ready data” work is broader: it can include dataset curation before modeling, ethical governance, provenance, sustainability, and computability. The introduction should avoid saying that the training-oriented meaning is the sole or formal standard definition.

### Training-time readiness: prepare model inputs

The training-oriented question is: **Can this dataset enter a defined model-development pipeline with acceptable data quality and task-specific preparation?** Depending on the task, this can require cleaning, format/schema validation, distribution checks, harmonized units and labels, feature construction, quality or bias checks, and controlled train/validation/test splits. Do not imply every task needs labels or feature engineering.

- Hiniduma et al.'s survey of data-readiness measures is explicitly about readiness for AI training; use it to frame common data-centric and pipeline-readiness practice: [ACM Computing Surveys (2025)](https://doi.org/10.1145/3722214).
- TensorFlow Data Validation is a concrete training/serving-pipeline example: it computes statistics, infers schemas, detects anomalies, and supports validation of incoming pipeline data: [Caveness et al., SIGMOD (2020)](https://doi.org/10.1145/3318464.3384707).
- Bridge2AI's biomedical criteria include pre-model quality and computability, but deliberately span wider responsibilities such as provenance, characterization, ethics, sustainability, and explainability: [Clark et al., bioRxiv preprint (first posted 2024)](https://doi.org/10.1101/2024.10.23.619844). Cite as a preprint unless a peer-reviewed version is verified at submission.

### Inference-time agent readiness: make a resource usable at answer time

The inference-oriented question is: **Can an agent query a live or versioned biomedical resource, interpret the returned records, and answer with evidence that a person can inspect?** Requirements include queryable access; stable identifiers and versions; explicit entities, relations, units, scope, and temporal context; source-level evidence and provenance; access/usage constraints; and explicit handling of uncertainty, missing data, or unanswerable questions. These are not all new to AI readiness: they extend resource metadata and provenance into the runtime interaction.

- The Nature Machine Intelligence editorial “Thinking and rethinking data AI readiness” argues that deployed models need to query dataset semantics and detect changes in annotations and classifications as datasets evolve: [2026 editorial](https://doi.org/10.1038/s42256-026-01288-8).
- ALCE makes citation quality an explicit inference-time output criterion alongside correctness and fluency, and evaluates end-to-end retrieval plus cited generation: [Gao et al., EMNLP (2023)](https://aclanthology.org/2023.emnlp-main.398/).
- QASPER and SciFact provide complementary design patterns for answerable/unanswerable questions, evidence spans, support/refute labels, and rationale review; adapt these components to biomedical resources without treating their published tasks as direct tests of DAPPER's end-to-end benefit.

### Implication for the figure and experiments

Show the modes as **distinct but overlapping lanes**. Shared foundations (FAIR access, basic data quality, semantics, governance) belong in a common base. Training-time outputs are examples/features/splits prepared for fitting and evaluation; inference-time outputs are queryable resource records and answers linked to claims, scope, evidence, provenance, version, and access rules. Label DAPPER's target on the inference lane. Explicitly state that this study does not test whether DAPPER improves model training, and that inference-time agent readiness does not imply training readiness. A resource may meet either, both, or neither profile.
