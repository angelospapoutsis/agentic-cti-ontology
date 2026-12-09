# Design decisions, lessons and next steps

## Design decisions

| Decision | Why |
|---|---|
| A rule-based orchestrator, not an LLM | Routing depends on facts the system already knows (is there a new bundle, are there earlier ones). Rules are predictable, cost nothing and are easy to trace. |
| Agent 1 only measures similarity | Validation already happens in the pipeline's seven stages. An LLM judge proved unreliable (section 2 of the evaluation) and would itself need validation. |
| One writer (Agent 2) | One place where the graph, taxonomy and ontologies change, so their consistency is easy to reason about and test. |
| The global ontology starts from day 0 | It begins as the schema of the ontology the pipeline built for the first bundle, and grows only when a new type of entity or relation appears. |
| Separate group ontologies | A group of correlated bundles gets its own ontology with its entities as individuals, so it can be inspected and queried apart from the global schema. |
| ATT&CK groups as context, not attribution | Groups known to use a technique are linked with `related-to` and a note saying the text does not attribute the incident to them. |
| Precision over recall when merging | A wrong merge corrupts a group ontology; a missed merge only leaves two bundles apart. |

## Lessons

1. **A threshold that looks perfect on the data it was tuned on proves little.** The first independent batch
   turned "no wrong link" into 11 wrong links.
2. **Grouping by connected components amplifies errors.** One wrong link can pull a whole family of bundles into the
   wrong group.
3. **Input quality limits similarity.** One-line boilerplate descriptions make different vulnerabilities look
   alike. No threshold fixes a text that says almost nothing.
4. **Simple rules can fail in measurable ways.** "Same software name" looked like an obvious fix, but the extracted
   names vary too much between bundles. Checking it before building it saved a wrong turn.
5. **Trace every decision.** With every orchestrator decision and agent step in Langfuse, each link in the graph can
   be explained by the score that created it.

## Limitations

- The 0.90 threshold was chosen on the same 44 CVEs it is reported on. It needs a test on new data.
- At 0.90 recall is low (26% of the same-product pairs); whole families such as Log4j and Ivanti are not grouped.
- Entity names are not normalised: the same product under two spellings becomes two nodes.
- ATT&CK context dominates the graph's hubs: the most connected nodes are groups and mitigations attached to common
  techniques (one group appears in 23 of the 44 bundles), not entities named in the texts.
- Four bundles were nearly empty; for two of them the cause is not yet known.
- The Neo4j and GraphDB exports are tested only against fake servers.

## Next steps

1. Test a stronger embedding model on the same 44 texts, to see whether same-product and different-product pairs
   separate better than with all-MiniLM-L6-v2.
2. Validate the threshold on a new batch of CVEs chosen in the same way.
3. Make a group require similarity to most of its members, not to one, to reduce chaining.
4. Normalise product names before merging (for example against CPE names from the NVD).
5. Enrich one-line inputs with the vendor advisory text.
6. Run the exports against real Neo4j and GraphDB instances.
