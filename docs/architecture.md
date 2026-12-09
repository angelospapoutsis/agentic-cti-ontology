# Architecture

The system has two parts. A **CTI pipeline** turns one text into one validated STIX 2.1 bundle. An **agentic layer**
takes the stored bundles one by one, correlates them and grows the shared knowledge.

## 1. CTI pipeline: from text to a validated bundle

```mermaid
flowchart TD
    T["Input text"] --> G["LLM extraction<br/>few-shot prompt, STIX 2.1 JSON"]
    G --> S1["1 · Schema validation"]
    S1 --> S2["2 · LLM correction"]
    S2 --> S3["3 · Re-validation"]
    S3 --> S4["4 · Groundedness of every value"]
    S4 --> S5["5 · Groundedness of every relationship"]
    S5 --> S6["6 · Required-field enforcement"]
    S6 --> S7["7 · Identifier normalisation"]
    S7 --> E["ATT&CK enrichment"]
    E --> B["Final bundle + per-run OWL ontology"]
    B --> DB[("Vector DB: (text, bundle)")]
```

| Stage | What it does |
|---|---|
| 1. Schema validation | Every object is checked against the STIX 2.1 JSON schemas. Completeness and correctness are scored. |
| 2. LLM correction | One call with the bundle, the text, the errors and the missing fields. Objects the model drops or renames are put back with their original ids. |
| 3. Re-validation | The corrected bundle is scored again. |
| 4. Value groundedness | Every value not copied verbatim from the text gets a verdict: stated, inferable or unsupported. Unsupported values are removed. Dates are checked against the dates in the text, not asked about. |
| 5. Relationship groundedness | Every relationship gets the same verdict. Unsupported links are deleted, together with every reference to them. |
| 6. Required-field enforcement | Invalid corrections are undone, dangling references dropped, duplicate ids resolved. A missing required category is set to `unknown` instead of deleting an object the text names. |
| 7. Identifier normalisation | Fresh ids, every reference rewritten, a final validation. A run status (`ok` or `degraded`, with reasons) is written. |

**ATT&CK enrichment.** Each attack pattern is mapped to ATT&CK techniques in its own call. A mapping is kept only
if its evidence is a sentence about that attack pattern, and a second model call can refute it. ATT&CK groups that
use a technique are added with `related-to` as context, explicitly marked as *not* an attribution of the incident.
Mitigations of the technique are added with `mitigates`.

Every LLM step falls back instead of crashing (for example, Stage 2 keeps the initial bundle if no valid answer comes
back), and prompts are counted against the model's 64k-token context before they are sent.

## 2. Agentic layer

Built with LangGraph. The orchestrator sits in the centre; each agent reports back to it.

```mermaid
stateDiagram-v2
    [*] --> Orchestrator
    Orchestrator --> Agent1: new bundle
    Agent1 --> Orchestrator: links
    Orchestrator --> Agent2: first bundle or after Agent 1
    Agent2 --> Orchestrator: done
    Orchestrator --> [*]: nothing left
```

### Orchestrator

A rule-based node. It reads the system state and writes nothing.

| State it sees | Decision |
|---|---|
| No stored pair is left unprocessed | Stop |
| A new pair, and no bundle processed yet | Agent 2 directly |
| A new pair, and earlier bundles exist | Agent 1 |
| Agent 1 has just reported back | Agent 2 |

New pairs are taken oldest first. Every decision is logged with its reason, for example
`new input ... (35 pending), 9 known report(s) to compare it with -> Agent 1`.

### Agent 1: correlate and merge

Agent 1 decides nothing beyond a similarity score. The validation already happened in the pipeline, so there is no
LLM judge and no voting.

1. Read the embeddings the vector DB already holds for the new text and for every known text.
2. Compute cosine similarity. Link the new bundle to every known bundle that scores at least the threshold (0.90).
3. Bundles linked directly or through other bundles form a **group** (connected components).
4. If the new bundle joined a group, merge the group's bundles into one: each entity once (same STIX type and same
   name, case-insensitive), each relation once, every reference re-pointed to the kept entity.

### Agent 2: write the knowledge

Agent 2 is the only writer.

| Output | How it grows |
|---|---|
| Knowledge graph | Each entity becomes a node and each relation an edge. A node or edge that already exists is not duplicated; the edge records every bundle that stated it (provenance). |
| Taxonomy | Entity names under their STIX type (attack-pattern, malware, vulnerability, ...). |
| Global ontology | Starts on day 0 from the schema of the ontology the pipeline built for the first bundle. A new entity type becomes a new class (subclass of `STIXObject`); a new relation type becomes a new object property. Schema only: no instances. |
| Group ontology | Built from the merged bundle of each group: its classes and relations, plus its entities as named individuals with their relations. Replaced when the group grows. |

Everything is saved as files: the knowledge graph and taxonomy as JSON, the ontologies as OWL, and each group's
merged bundle as JSON next to its ontology.

### One bundle through the layer

```mermaid
sequenceDiagram
    participant DB as Vector DB
    participant O as Orchestrator
    participant A1 as Agent 1
    participant A2 as Agent 2
    O->>DB: which pairs are unprocessed?
    DB-->>O: CVE-2021-26857 (35 pending)
    O->>A1: compare with 9 known bundles
    A1->>DB: embeddings of the new and known texts
    A1-->>O: linked to CVE-2021-26855 (1.0), merged 2 bundles
    O->>A2: write bundle, links, merged bundle
    A2-->>O: graph +nodes/+edges, group ontology rebuilt
    O->>DB: which pairs are unprocessed?
```

## 3. Observability

Each run of the agentic layer is one Langfuse trace. Every orchestrator decision and every agent step is an
observation with its input and output, so a link or a merge can be traced back to the similarity score that caused
it. The run on 44 CVEs produced 264 observations: 88 orchestrator decisions, 43 Agent 1 calls and 44 Agent 2 calls.

## 4. Testing

32 automated tests cover each function and the whole flow:

- Agent 1: cosine similarity, linking above and below the threshold, grouping through intermediate bundles, merging
  without duplicate entities or dangling references.
- Agent 2: writing, idempotence (a second write adds nothing), group ontologies, saving and loading with a day-0
  ontology.
- Orchestrator: the full routing log on a small example, a tracer that sees every step, and more inputs than
  LangGraph's default step limit.
- Exports: Cypher for Neo4j and SPARQL for GraphDB, against fake servers.
- The notebook itself, run cell by cell with a fake LLM, a fake Neo4j driver and a fake GraphDB.
