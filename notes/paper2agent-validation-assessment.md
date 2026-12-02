# Paper2Agent validation: checked precedent and DAPPER implications

Read 2026-11-24: published article/Methods, supplementary information, and selected public review-history passages. This is a source assessment, **not an independent replication or full code audit**.

Miao, J., Davis, J. R., Zhang, Y., Pritchard, J. K. & Zou, J. **Reimagining research papers as interactive and reliable AI agents.** *Nature* **658**, 1272–1280 (2026), published September 16. [DOI](https://doi.org/10.1038/s41586-026-11044-y).

## Bottom line

The final paper is substantially broader than a few case studies: it measures conversion coverage, execution-grounded QA, synthesis over manuscript/supplements, repeated runs, agreement between graders, ablations and robustness. Its strongest evidence concerns **faithful operational reuse of existing methods**. It is less direct evidence that a scientific claim's scope, evidential relationships or open-ended inference are warranted. Those are promising DAPPER endpoints—not capabilities we can assume Paper2Agent lacks without testing.

## Validation layers

| Layer | Published approach and author-reported results | Interpretation |
|---|---|---|
| Construction verification | Execute tutorials, extract tools, generate/refine tests. Tool numeric outputs use 3% floating-point tolerance; figures use perceptual hashes with Hamming distance below 20. Maximum six attempts/function; repeatedly failing tools are excluded. | Reproducibility against reference outputs, not scientific truth. Generated tests are development checks, not independent evaluation. |
| AlphaGenome | 15 tutorial and 15 novel-input queries, five runs, human-executed references, two graders, reported 96.7% agreement. Accuracy 98.7 ± 1.3% and 100.0 ± 0.0%. Compare Claude + Repo and Biomni. | Concrete execution success. Novel inputs largely change parameters/contexts. Repeated runs are not independent paper samples. |
| Open-ended AlphaGenome | 30 multi-step researcher-style queries, five runs; expert references use code and external databases/literature. 82.7 ± 2.4%, versus 56.7 ± 2.3% Claude + Repo and 72.2 ± 2.2% Biomni. | Broader than tool calls, but scoring largely checks a predefined key entity/conclusion. Explanation quality is explicitly not scored. |
| Scanpy / TISSUE | Compare agent outputs with human-executed reference workflows; new Scanpy datasets and adaptive parameter examples across seven datasets. | Useful within-workflow transfer; matching a pipeline is not validation of every biological interpretation. |
| Conversion coverage | 100 bioRxiv computational-biology papers sampled backwards from December 2025 without quality filtering; 74 agentified; 599 tools proposed, 593 pass automated validation. | Important denominator. The 300 downstream questions come from the 74 successful papers, not all 100. This is NOT 300 papers. |
| Computational-biology QA | On those 300 tutorial-derived questions: 91.2 ± 1.6%, versus 80.3 ± 2.3% Sonnet 4 + Repo and 86.3 ± 1.1% Sonnet 4.6 + Repo. Cost USD 0.20 versus 0.38/query; latency 1.6 versus 4.3 minutes. | Substantive conditional utility, still tied to tutorial/reference distribution. Rerun contemporary matched baselines for DAPPER. |
| Resource-only layer | 26 data/discovery papers (13 bioRxiv, 13 Nature, 2025); 100 synthesis questions over manuscript/supplements. 89.0 ± 3.1% versus 82.0 ± 3.8% Claude browser-use; reported 34× cheaper, 15× faster. | Directly relevant competition. Paper2Agent is NOT only code execution and does NOT universally require code. Browser-use comparison does not isolate claim semantics from pre-ingestion. |
| Beyond biology | 10 computational papers, 42 execution tasks; 98.1 ± 0.8% across five runs. | Evidence of breadth, not universal generality. |
| Robustness / ablations | Paraphrases, newer Claude models, no-test and architecture ablations, Markdown skills, OpenCode scaffolding, drift injection, a no-tutorial case and shortcut inspections. Shuffled out-of-scope paper/query benchmark reports 100% rejection. | Meaningful controls. Same-model OpenCode is not a different model-family test; unrelated-paper rejection is easier than subtle within-topic scope/evidence failures. |
| Biology illustration | AlphaGenome plus existing scCRISPRi/Perturb-seq datasets support GPR137 prioritization at a psoriasis locus under stimulated conditions. Supplement records human strategy choice and corrections. | Computational corroboration with independently generated experimental data, not new prospective wet-lab validation or fully autonomous discovery. |

Sources: article Overview, AlphaGenome, Large-scale evaluation and corresponding Methods; Supplementary Note §§4–9. Figures above are Paper2Agent's reported measurements, not DAPPER results. Case-study mean ± s.e.m. is over repeated runs; large-scale Methods describe bootstrap uncertainty across questions. These are not interchangeable estimates.

## Important distinctions

**Validation tolerances differ.** Tool construction uses 3%; downstream AlphaGenome QA uses 1% relative error, a near-zero exception and exact integer matching. Perceptual figure similarity is not scientific equivalence.

**Baseline access differs by benchmark.** Large-scale Claude + Repo explicitly receives manuscript AND full repository. The AlphaGenome MCP consumer gets tool definitions/query, not the manuscript/raw repo at evaluation. Resource-layer Claude browser-use gets the paper URL. Do not claim all baselines were paper-blind or equally preprocessed.

**Semantic validity is incompletely measured.** Open-ended scoring requires a key entity/conclusion in the final answer and does not grade the full explanation. Correct entity matching can coexist with unsupported causal language, omitted qualifiers or false supporting statements. The article itself notes that multiple open-ended answers can be defensible and exact-reference benchmarks principally test faithful execution. Use a support/scope rubric and allow adjudicated scientifically equivalent answers for DAPPER.

**Statistics need the right unit.** Methods specify paired t-tests on per-run tutorial accuracy and large-scale bootstrap tests (10,000 resamples) with confidence intervals. Paper-level clustered resampling is not clearly established in the assessed description. DAPPER should pair conditions and cluster uncertainty at paper level. Independent graders are documented; arm-blinding is not clearly documented in the passages assessed.

**Coverage and accuracy differ.** Failed conversions are reported, but downstream QA is conditional on successful conversion. DAPPER should report both conditional performance and end-to-end utility over all attempted papers, with per-paper/task denominators. Do not multiply aggregate coverage and task accuracy into an unsupported overall score.

**Economics include preparation.** Supplement §7 reports average construction USD 14.99 / 2.4 hours for successes and USD 9.03 / 1.7 hours for failures. AlphaGenome amortization is separately reported at approximately 19–33 queries for time and 245 for cost; these are case-specific, not universal break-even thresholds. Include author correction, failed attempts and maintenance for DAPPER.

**Reporting details to verify during replication:** Supplement §7 prints USD 0.20 versus 0.38 and 1.6 versus 4.3 minutes, but quotes 2.8×/6.3× reductions not implied by ratios of those means. Prefer raw quantities unless aggregation is clarified. The open-ended procedure has a residual “15 queries” line despite the article's 30-query benchmark; verify released task counts. Drift categories also vary between initial Methods setup and supplementary discussion. These are reproducibility questions, not grounds to dismiss the study.

## Review history: useful lessons, not final-result evidence

Initial reviewers requested broader corpus sampling, success denominators, independent/novel tests, stronger baselines, amortization, ablations and restrained discovery claims (review-file PDF pp. 1–4). Later rounds acknowledge many additions while retaining concerns about tutorial-derived ground truth and scientific equivalence (pp. 7–10). Do not repeat early criticisms as if the published additions did not exist. Use the final article/supplement for performance numbers.

## Implications for DAPPER

1. Establish extraction fidelity against independently adjudicated claims, scope, uncertainty and exact evidence/source locators; separate automatic and author-reviewed output.
2. Compare full-source retrieval, generic structured extraction, Paper2Agent resources/tools, DAPPER and a feasible Paper2Agent + DAPPER subset. Add a content-matched author-reviewed prose control so extra curation is not credited to representation.
3. Hold out papers/author teams and hidden tasks. Public Paper2Agent tasks can establish compatibility, but not fresh generalization after development on them. Internal anchor papers show feasibility, not external validity.
4. Score joint correctness, scope preservation and cited support; report unsupported additions and abstention, including near-miss/conflicting-evidence cases. Inspect execution rather than only final answer tokens.
5. Ablate explicit scope, evidence relationships and provenance with source access held constant. Show a user task made more auditable/reliable; do not assume the comparator fails.
6. Report current-model controls, paper-clustered uncertainty, independent reuse, preparation/query/maintenance effort and lawful reproducible artifacts. Separate pre-existing experimental corroboration from prospective biological validation.

February should establish a useful paper-packaging method and controlled within-paper utility. The broader literature–resource reasoning claim belongs in the September study with a distinct test and stronger cross-source evidence. Study size, primary endpoint, minimum effect and final venue remain open for the next discussion.

## Sources

- [Published article and Methods](https://www.nature.com/articles/s41586-026-11044-y)
- [Supplementary information](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11044-y/MediaObjects/41586_2026_11044_MOESM1_ESM.pdf)
- [Public peer-review file](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11044-y/MediaObjects/41586_2026_11044_MOESM3_ESM.pdf)
- [Code/benchmark entry point](https://github.com/jmiao24/Paper2Agent) (linked, not cloned or executed)
- Download provenance/hashes: `../sources/paper2agent/README.md`.
