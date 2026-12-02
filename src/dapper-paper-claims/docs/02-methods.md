# Methods <!-- \label{sec:methods} -->

## Source package and representation

Accept a versioned manuscript and available supplementary files, figures/tables, result artifacts, code and documentation. Record availability, permissions and exact versions before extraction. A text-only paper is a supported input, but cannot acquire invented execution provenance. Preserve lawful references to restricted material rather than copying it.

Identify candidate claims and their source locators, then encode proposition content, attribution, scope/conditions, reported uncertainty, evidence targets and available production history. Use DAPPER's Proposition, Claim, EvidenceItem and ScientificAccount objects as appropriate; record the pinned schema release {{DAPPER_VERSION}} and the extraction process \cite{dapper2026}. Do not infer probability semantics from an unnamed score or treat a paper's cited claim as a new independently observed finding. Record unmapped or uncertain fields explicitly.

Schema and reference validation check types, required links, target consistency and source resolution. Independent semantic review checks whether a valid record actually preserves the source's meaning. Keep model extraction, author corrections and independent adjudication as distinct versions with a change history. Author-added facts absent from the frozen source package must be marked and excluded from a matched-information test unless supplied to every appropriate arm.

## Packaging and user access

Release a callable extraction/packaging skill, validator, example inputs and versioned bundles. Expose a documented query interface for claim, evidence and source lookup; optionally render an account as a citation-linked paragraph. When code and data permit execution, connect claims to the available workflow and recorded outputs without pretending that every paper can be rerun. Log human interventions and failures. Select the final interface after the pilot rather than assuming an MCP server or a particular agent is the scientific contribution.

## Corpus and reference annotations

Use internal papers to develop the workflow, then hold out independent papers and author teams. Prespecify inclusion/exclusion rules and retain every attempted conversion in coverage accounting. Sample across claim types, source organization and code/data availability. Corpus size and minimum meaningful effect remain to be set from the pilot, annotation burden and paper-level variability, not from favorable observed results.

Independent annotators identify claims, attributed assessments, scope, uncertainty, evidence locators and source support before system output is revealed. Authors can clarify intent; independent adjudication determines agreement with the frozen source. Record per-field agreement and resolved disagreements. Existing QASPER and SciFact practices can inform evidence-span and answerability annotation without substituting for the full workflow \cite{dasigi2021qasper,wadden2020scifact}.

## Matched comparisons and scoring

Compare full-source retrieval/native access, generic schema-guided extraction or a plain claim ledger, Paper2Agent resources/tools where applicable, automatic DAPPER and author-reviewed DAPPER. Add an equally informed author-reviewed prose bundle to separate representation from curation. A feasible Paper2Agent-plus-DAPPER subset tests whether the methods complement each other. Hold models, source versions, evidence access, execution permissions and budgets constant where possible, and report unmatched costs or capabilities. Access to validated tools must not silently differ in an experiment claiming to isolate representation.

A candidate primary endpoint is the proportion of held-out task responses jointly correct, scope-preserving and supported by their cited evidence. Freeze the rubric and endpoint before confirmatory testing. Score components, unsupported assertions, abstention and failure coverage separately. Blind raters to conditions where feasible; adjudicate scientifically equivalent alternatives using a prespecified procedure rather than exact entity matching alone.

Measure extraction fidelity and reference resolution independently from consumer utility. Assess preparation/correction time, compute, query latency/cost and maintenance. Repeat runs measure stochasticity; use paper-clustered uncertainty for generalization. Pin prompts, models, tools and source snapshots. Obtain an institutional determination before participant research or interaction-log collection, and separate artifact permission from participant consent.
