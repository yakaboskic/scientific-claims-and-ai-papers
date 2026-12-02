# Results <!-- \label{sec:results} -->

## Status and claim boundary

The evaluation below is planned; no results are reported. It asks whether papers and biomedical resources can be converted into faithful, queryable evidence packages and whether a unified knowledge base helps an agent perform tasks requiring both literature and resource evidence. Any improvement will be reported for the resource types and tasks tested.

## Converting papers and native resources into queryable evidence packages

The input is a biomedical resource, its available documentation and source links, and a declared consumer task. The output is a versioned resource-to-task package containing DAPPER records, source and provenance links, a validation report, and—when supported—a Paragraph expressing the ScientificAccount with citations anchored to the relevant objects. The method must preserve what the source says, distinguish source-reported content from extracted or curated content, and expose unavailable or unknown information rather than infer it.

| Stage | Operation | Required output or check |
|---|---|---|
| Characterize | Record resource identity, version, native schema, access conditions, documentation, linked publications, provenance maturity, and intended tasks. | A resource profile and an explicit supported-use boundary. |
| Extract or map | Identify source-supported questions or gaps, propositions, attributed claims, scope, evidence and citations from the resource or its linked source material. | Each extracted or mapped statement retains its source locator, responsible agent or process, and uncertainty; unresolved items remain marked unknown. |
| Encode | Map the content to DAPPER Question or KnowledgeGap, Proposition, Claim, EvidenceItem, ScientificAccount, provenance and Paragraph objects as applicable. | A versioned graph that separates content, assessment, evidence interpretation, and production history. |
| Validate and review | Run schema, referential, scope, target-consistency, citation-resolution, provenance, access and missingness checks; obtain expert review of sampled records. | Machine-readable validation output plus adjudicated errors and a documented record of failures. |
| Serve and render | Make records queryable; optionally render a scientific account as a citation-linked paragraph. | A documented query interface and a readable account whose citations resolve to the records or passages behind its claims. |

This workflow uses DAPPER as the common representation and validation layer; resource-specific adapters, extraction models, and human review remain explicit method components. The existing DAPPER classes are design inputs, not evidence that every resource can populate them without loss or added curation.

## Experimental questions and resource sampling

The primary question is whether the same agent, with model weights held fixed, makes more defensible cross-source inferences using a unified representation of papers and resources than using strong retrieval and native access to the same sources. The planned hypotheses are:

- **H1—grounded cross-source reasoning:** a joint DAPPER knowledge base improves conclusions that are correct, preserve scope and uncertainty, and cite supporting literature and resource evidence, relative to the strongest matched-information native-source/retrieval baseline.
- **H2—valid evidence integration:** explicit scope, evidential relationships and shared provenance improve recognition of suitable datasets, dependent observations, qualified disagreement and unanswerable questions beyond content-matched prose or a generic claim ledger. Faithful paragraph expression remains a secondary outcome, not the main cross-source result.
- **H3—transfer and limits:** independent teams can apply the documented paper/resource adapters and reasoning protocol to held-out papers and resource families without retuning on their test answers. Coverage, fidelity, effort and scientific utility may vary with source structure and evidence availability.

Select multiple structurally distinct biomedical resources with documented source materials and lawful access. The sampling frame should span resource formats and provenance maturity; reserve at least one resource or resource family as a held-out transfer test, not used to design adapters or tune prompts. The final number and size of resources must be set from a pilot and power analysis, not selected after observing favorable outcomes. Claims about generality must be limited to the resource types represented in this sample.

Create an expert-adjudicated reference set for sampled records and task questions. Independent annotators should identify the source span or record, proposition, attribution, scope and qualifiers, evidence and its stated direction, citation, provenance facts, and whether the question is answerable from the supplied material. Adjudicate disagreements and report agreement by field. Keep source-grounded facts separate from curator interpretations and model-generated proposals.

## Comparison arms and controls

Compare conditions using the same resource versions, source material, access rights, questions, model versions, retrieval tools, and context or token budgets wherever applicable. The main arms are:

| Arm | Information presented to the consumer | Purpose |
|---|---|---|
| Native resource | Native records plus their ordinary documentation and linked source material. | Establish the starting point for an AI consumer. |
| Native plus metadata | The native resource with its existing metadata, identifiers, citations, and available provenance. | Test whether DAPPER adds value beyond current resource descriptions. |
| DAPPER records | The same source information encoded as a validated DAPPER package, without generated prose. | Isolate the effect of the structured claim and evidence representation. |
| DAPPER plus Paragraph | The DAPPER package plus its citation-linked human-readable expression. | Test the added value and risks of the prose interface. |
| Text-only generation | A language model generates an answer or paragraph directly from the same source text without DAPPER records. | Compare structured rendering with a strong unstructured-generation baseline. |

Use questions not used to construct the DAPPER records or prompts. Blind evaluators to the arm where feasible. Include more than one model or consumer implementation if resources permit; otherwise, state that findings are conditional on the evaluated system. Public tasks such as QASPER and SciFact can inform annotation and evidence-rationale design, but should not substitute for resource-specific, matched-information testing \cite{dasigi2021qasper,wadden2020scifact}.

## Tasks, endpoints, and decision rules

Evaluate three linked outcomes. **Transformation fidelity** measures whether the encoded proposition, attribution, scope, evidence, source locator, provenance, access status, and unknowns agree with the expert reference. **Paragraph fidelity** measures citation resolution and support, preservation of qualifiers, coverage of the intended paragraph roles, unsupported additions, omissions, readability, and reviewer editing effort. **Consumer utility** tests retrieval of a result, scope-preserving answers, tracing a claim to evidence and source, recognition of conflicting claims, and synthesis under a declared question.

Include a worked biological use case in which the agent compares findings across studies. For example, ask whether an association reported in one tissue or cohort is supported in another. Score whether the agent locates the relevant records, distinguishes genuinely conflicting results from findings obtained under different conditions, and cites what supports the comparison. Review the answer with a domain expert and show what a researcher can verify from the linked sources.

The primary endpoint should be fixed before the confirmatory study. A candidate is the proportion of consumer responses satisfying a joint rubric for answer correctness, scope preservation, valid citation, and evidence support. Secondary outcomes include field-level extraction accuracy, citation and evidence-span precision and recall, unsupported-assertion rate, answerability/abstention accuracy, readability, curation time, and computational cost. Report each component separately; do not collapse schema completeness, readability, and task performance into an unvalidated universal “AI-readiness score.”

Before data collection, use a pilot to set the minimum meaningful improvement, sample size, annotation burden, and a non-inferiority margin for unsupported assertions and citation errors. Preregister the primary endpoint, exclusions, task scoring, model settings, and statistical analysis. Analyze paired outcomes with resource-level clustering and confidence intervals, report per-resource and held-out results, and include error analysis. A positive result requires improvement over the strongest appropriate baseline on the preregistered primary endpoint without violating the prespecified fidelity and safety margins; favorable secondary metrics alone are insufficient.

## Ablations, robustness, and planned result tables

Run component ablations that remove explicit proposition scope, evidence relations, provenance/source anchors, or the Paragraph expression one component at a time. Test whether effects transfer to the held-out resource, alternate task wording, and any additional consumer model. Categorize failures such as unsupported extraction, scope loss, unresolvable citations, conflicting source claims, absent provenance, and resource fields that do not map cleanly to DAPPER. Report cases where the correct output is “unknown” or “not answerable,” not only successful conversions.

| Result to report after the study | Planned evidence | Status |
|---|---|---|
| Resource coverage and supported envelope | Resource types, source availability, conversion coverage, and documented exclusions. | [TBD after resource selection and conversion] |
| Transformation fidelity | Expert-adjudicated field-level correctness, source resolution, and agreement. | [TBD after annotation and adjudication] |
| Grounded consumer performance | Primary endpoint and per-task results for every comparison arm, including held-out resources. | [TBD after preregistered evaluation] |
| Paragraph fidelity and usability | Citation support, scope retention, unsupported additions, readability, and editing effort. | [TBD after blinded review] |
| Component and failure analysis | Ablation effects, failure classes, and resource properties associated with success or failure. | [TBD after analysis] |

Until these studies are completed, the manuscript presents a method and test plan, not evidence of superiority. Any eventual claim should name the evaluated resource classes, tasks, models, and boundaries; “applicable to any biomedical resource” is not warranted by a limited benchmark.

## Decisive cross-source experiment

Reserve a held-out set of paper-nominated scientific questions that require both a literature claim and resource-derived evidence. Prespecify whether a dataset can address the question, which observations are independent, and which outcomes justify support, qualified disagreement or an insufficient-evidence conclusion. Use fresh resource analyses where feasible; a second copy of a paper's original result is not external validation. Independent domain reviewers should assess scope, assumptions, dataset suitability, execution and the resulting conclusion.

Compare the unified DAPPER condition with strong full-source retrieval/native access, a generic claim ledger and Paper2Agent where applicable. Add paper-only and resource-only information ablations: these test source necessity, not DAPPER's representation advantage. Separately remove explicit cross-source relations, scope or provenance while preserving underlying source access, and compare content-matched prose. Measure gains over the strongest matched-information baseline, not merely over an intentionally incomplete arm. Report failures, evidence reuse, held-out resources and paper-level clustered uncertainty.

A worked biological example should connect a paper's claim or gap to a resource suitability decision, an independently checkable analysis and a bounded conclusion. Prioritizing a drug target or mechanism is a candidate application, not an established discovery. This experiment, rather than the companion paper's extraction benchmark, is the principal evidence required for the Science-targeted contribution.
