# Agentic CTI Knowledge Layer

**From raw vulnerability text to a growing cyber threat intelligence (CTI) knowledge base.**
An LLM pipeline turns each text into a validated STIX 2.1 bundle. A small agentic layer then correlates the
bundles and grows a knowledge graph, a taxonomy and OWL ontologies from them, one bundle at a time.

This repository presents the design, the decisions and the measured results of a research prototype.

**Continued in Part 2: [Agentic CTI: from knowledge to detection](https://github.com/angelospapoutsis/agentic-cti-detection)**,
which adds two agents: one builds an attack graph from a ten-step syntactic analysis of the text, one writes Sigma
detection rules that must pass code checks.


## At a glance

| | |
|---|---|
| Input | 44 public CVE descriptions from the NVD |
| CTI extraction | Local LLM (Mistral-Small-3.2-24B, served with llama.cpp) followed by a 7-stage validation layer |
| Output of the pipeline | One STIX 2.1 bundle per text, enriched with MITRE ATT&CK techniques and mitigations |
| Agentic layer | LangGraph: one orchestrator, two agents |
| Correlation | Embedding similarity between texts. |
| Knowledge built | Knowledge graph (353 nodes, 756 edges), taxonomy, global OWL ontology (9 classes, 6 relations), 5 group ontologies |
| Observability | Every routing decision and agent step traced in Langfuse |
| Quality checks | 32 automated tests; an independent evaluation batch of 30 CVEs |

## How it works

```mermaid
flowchart LR
    T["Vulnerability text"] --> X["LLM extraction<br/>(STIX 2.1)"]
    X --> V["7-stage validation"]
    V --> M["ATT&CK enrichment"]
    M --> P[("Vector DB<br/>text + bundle pairs")]
    P --> O{"Orchestrator"}
    O -->|"new bundle,<br/>others known"| A1["Agent 1<br/>correlate + merge"]
    A1 --> O
    O -->|"first bundle,<br/>or after Agent 1"| A2["Agent 2<br/>write knowledge"]
    A2 --> O
    A2 --> KG["Knowledge graph"]
    A2 --> TX["Taxonomy"]
    A2 --> ON["Global ontology"]
    A2 --> GO["Group ontologies"]
```

1. **Pipeline.** An LLM extracts a STIX 2.1 bundle from the text. Seven validation stages check it against the STIX
   schemas, correct it, and remove every value and relationship the text does not support. ATT&CK techniques,
   mitigations and groups are added as context. The pair (text, bundle) is stored in a vector database.
2. **Orchestrator.** Reads the state of the system and routes each new bundle: to Agent 1 when there are earlier
   bundles to compare it with, otherwise straight to Agent 2. It stops when nothing is left.
3. **Agent 1, correlation.** Compares the new text with every stored text by embedding similarity. Above a
   threshold it links the two bundles. Linked bundles form a group, and Agent 1 merges the group's bundles into one.
4. **Agent 2, knowledge.** Adds the bundle's entities and relations to the knowledge graph and the taxonomy, and new
   entity and relation types to the global ontology. For every merged group it builds a separate group ontology.

Details: [docs/architecture.md](docs/architecture.md).

## Headline results

The correlation threshold was first set to 0.70 on 14 CVEs, where it made no wrong link. On 30 new CVEs it failed:
11 of the 32 new links joined unrelated vulnerabilities. The threshold sweep on all 44 CVEs:

| Threshold | Links | Groups | Wrong links | Precision | Recall (38 same-product pairs) |
|---|---|---|---|---|---|
| 0.70 | 44 | 7 | 11 | 74% | 84% |
| 0.80 | 21 | 7 | 0 | 100% | 55% |
| **0.90 (kept)** | **10** | **5** | **0** | **100%** | **26%** |

0.90 was kept because a wrong merge corrupts a group ontology, while a missed merge only leaves two bundles apart.
It was chosen on the same 44 CVEs, so it still needs a test on unseen data.

Full evaluation: [docs/evaluation.md](docs/evaluation.md).

## What the project shows

- **Engineering an LLM pipeline for structured output:** schema validation, LLM self-correction, and
  groundedness checks that remove values and links the source text does not support.
- **Agent design with clear responsibilities:** a rule-based orchestrator, one agent that only correlates, one
  agent that only writes. Every decision is logged and traceable.
- **Evaluating instead of assuming:** an LLM-based correlator was measured, found unreliable and replaced; a
  threshold that looked perfect was tested on new data, failed, and was analysed and re-set.
- **Knowledge representation:** STIX 2.1, OWL ontologies that grow from a day-0 schema, a provenance-aware
  knowledge graph, and export paths to Neo4j (Cypher) and GraphDB (SPARQL).

## Technology

Python · LangGraph · ChromaDB (all-MiniLM-L6-v2 embeddings) · STIX 2.1 and JSON Schema · OWL / RDF (rdflib) ·
MITRE ATT&CK · llama.cpp with Mistral-Small-3.2-24B · Langfuse ·
Jupyter (headless runs) · pytest
