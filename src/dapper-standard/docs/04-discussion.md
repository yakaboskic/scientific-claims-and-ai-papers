# Discussion <!-- \label{sec:discussion} -->

## When a joint literature–resource knowledge base is useful

The practical test is whether a researcher can use the converted resource to check an agent's answer more readily than with the native resource. DAPPER makes it possible to inspect what a source asserts, who reported it, what supports it and how it was produced as separate questions \cite{dapper2026,prov2013provO}. The evaluation should show where those links help scientists compare or reuse findings and whether the benefit justifies the effort required to produce and maintain them.

The method complements FAIR data practices, domain ontologies, publication identifiers and evidence frameworks \cite{wilkinson2016fair,brush2016sepio}. It preserves access to native resources and makes the context needed to interpret their findings easier to retrieve. Where native records already provide that context, conversion may add little. Where the underlying evidence is unavailable, conversion can expose the gap but cannot repair it or settle a scientific disagreement.

## Risks and limitations

**Semantic overreach.** A schema-valid record may still be scientifically wrong, underspecified, or outside its intended context. Validation should be reported as structural and referential validation, not as validation of truth.

**False confidence from completeness.** A field populated with plausible-looking text is not necessarily trustworthy. Profile guidance should distinguish source-reported facts, derived metadata, curator judgments, and AI-generated content, and should preserve provenance for each when feasible.

**Uneven evidence and data access.** Some evidence cannot be redistributed, and different fields have different standards for documenting evidence. A claim package should preserve lawful references and access restrictions without copying protected content or treating inaccessible evidence as absent.

**Interoperability versus local fit.** Reuse of PROV-O, LinkML, and evidence models can ease mapping, but a crosswalk does not guarantee semantic equivalence or lossless conversion. Domain-specific extensions and versioned mappings need review and tests \cite{prov2013provO,moxon2021linkml,brush2016sepio}.

**AI behavior is outside the schema.** A provenance record can say that a system participated, name available model and workflow versions, and connect outputs to inputs. It cannot guarantee that a model used those inputs faithfully, disclose hidden system behavior, or make a probabilistic generation exactly replayable. The profile should avoid treating a prompt as a deterministic execution record.

**Evaluation remains to be done.** This draft has not yet been tested with target researchers, integrated into downstream AI systems, or evaluated against a baseline. Its proposed conformance layers and use cases should be revised if authoring burden is high or consumer tasks remain unreliable.

## Related work and comparison plan

The related-work section should distinguish infrastructure for representing scholarly knowledge from benchmarks for extracting or using it. The Open Research Knowledge Graph (ORKG) structures research contributions for discovery and comparison, while nanopublications provide small, citable knowledge units with provenance and publication metadata \cite{jaradeh2019orkg,giachelle2021nanopublications}. These are important comparison points for DAPPER's account-level organization, object identity, attribution, and connection between structured content and prose; the final paper should compare their actual data models and workflows rather than imply that they solve the same problem. Existing FAIR, PROV-O, SEPIO, and LinkML work remains the baseline for data stewardship, lineage, scientific evidence, and schema implementation \cite{wilkinson2016fair,prov2013provO,brush2016sepio,moxon2021linkml}.

For extraction and downstream tasks, scientific-paper question answering (QASPER), scientific claim verification (SciFact), and structured information extraction from scientific text offer useful task designs and baselines \cite{dasigi2021qasper,wadden2020scifact,dagdelen2024extraction}. They should be treated as adjacent evaluations: question answering and claim verification do not establish whether a claim-centered record preserves all four paragraph roles, and extraction benchmarks do not establish that a generated paragraph remains faithful to a structured account. The study should therefore report separate extraction, rendering, and consumer-task results, with matched inputs and explicit human review.

**Open comparison decisions:** which domain and corpus are suitable; whether the primary baseline is source prose, paper/dataset metadata plus provenance, or a specific knowledge graph; which elements of each format are actually populated; how source spans and citations are aligned; and whether evaluation uses existing public tasks, a new expert-annotated set, or both. These choices determine the scope of any claim that DAPPER improves AI readiness and must be decided before a performance study.

## Next steps and author fill-in areas

The next iteration should implement a reproducible converter and validator, select diverse resources with lawful source access, and run the preregistered comparisons in the Results plan. A public change process should document which DAPPER profile terms are normative, how resource-specific adapters are governed, how incompatible versions are handled, and how corrections or retractions propagate to downstream records.

**Author checklist:**

- [TBD: Add author names, affiliations, contributions, and corresponding-author details.]
- [TBD: Choose target research areas and describe concrete claim-reuse use cases.]
- [TBD: Decide whether the profile is a DAPPER profile, a proposed DAPPER extension, or a separately governed standard built on DAPPER.]
- [TBD: Complete the validation protocol and report actual results; remove all planned-language that no longer applies.]
- [TBD: Record community review, governance, accessibility, and data-use considerations.]
- [TBD: Confirm release tags, citations, licenses, and versioned examples before submission.]

## Conclusion

Making a biomedical resource AI-ready for inference means giving an agent a way to find and interpret evidence as it answers, and giving a researcher a way to check that answer against the source. DAPPER provides the representation; the proposed method describes how to convert existing resources and check that the conversion preserves meaning. The planned evaluation will determine when that work improves answers and how much it costs to adopt.

The broader claim is conditional: encoding papers and resources together is useful only if it improves defensible cross-source inference beyond access to the same source material and tools. The companion paper supplies a paper-packaging method, not evidence that an integrated knowledge base enables discovery. The two evaluations must distinguish shared infrastructure from distinct scientific results, and both must report unknowns, negative results and limits.
