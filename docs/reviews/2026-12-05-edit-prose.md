# Edit prose for clarity and voice

Reviewed December 5, 2026. The [scout report](../research/2026-12-05-catalog-scout.md) records upstream inspection. This assessment covers the complete new skill and metadata. The intended use is an existing draft with facts, instructions, or voice worth carrying through. The baseline is a direct editing request with the same draft and constraints. Markdown Accessibility covers semantic document structure, and Git Commit covers the commit artifact and its conventions.

| Criterion | Grade | Rationale |
| --- | ---: | --- |
| Value | 3 | Adds a reader-first pass and an explicit bidirectional comparison when casual cleanup could change a claim or a procedure. |
| Dependability | 2 | Names exact tokens and semantic relationships to inspect. An editor can still miss a change in meaning or infer an unsupported link between facts. |
| Cognitive ease | 3 | One short workflow supports review and edits. A long draft may require a section-by-section comparison. |
| Control | 4 | The requested scope, depth, format, and available house style determine the edit. Review requests return suggestions. |
| Adoption | 4 | One local instruction file provides the workflow. |
| Compatibility | 4 | The method works with pasted prose and editable text files, with a diff check where available. |
| Upkeep | 4 | The small instruction set has no runtime, vocabulary table, or model-specific dependency to maintain. |

A manual walkthrough used the example in the skill to identify four invariants. The platform, triggering condition, uncertainty, and upper bound each matter even when the number and verb survive. A repository check can verify entry structure. A matched model run should compare the result with a plain edit on a draft containing several unrelated hedges, a numbered procedure with a warning, and authored prose with intentional rhythm. No model outcome or trigger rate was measured. Evidence is `reviewed`.
