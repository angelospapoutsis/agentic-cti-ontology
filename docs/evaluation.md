# Evaluation

## 1. Data and setup

44 public CVEs, with the description text from the NVD as input. They were chosen in product families, so that some
bundles *should* be correlated and others should stay alone. The expected families were written down before the
runs.

| Family (expected group) | CVEs |
|---|---|
| Apache Log4j 2 | CVE-2021-44228, CVE-2021-45046, CVE-2021-45105, CVE-2021-44832 |
| Progress MOVEit Transfer | CVE-2023-34362, CVE-2023-35036, CVE-2023-35708 |
| Microsoft Exchange (ProxyLogon, ProxyShell) | CVE-2021-26855, CVE-2021-26857, CVE-2021-27065, CVE-2021-34473, CVE-2021-34523, CVE-2021-31207 |
| Citrix / NetScaler ADC | CVE-2019-19781, CVE-2023-4966, CVE-2023-3519 |
| Atlassian Confluence | CVE-2021-26084, CVE-2022-26134, CVE-2023-22515 |
| Fortinet FortiOS | CVE-2018-13379, CVE-2022-42475, CVE-2023-27997 |
| Ivanti Connect Secure | CVE-2023-46805, CVE-2024-21887 |
| VMware vCenter | CVE-2021-21972, CVE-2021-21985, CVE-2021-22005 |
| Apache Struts 2 | CVE-2017-5638, CVE-2018-11776 |
| Open cases (different products or versions) | Spring Framework CVE-2022-22965 vs Spring Cloud Function CVE-2022-22963; Log4j 1.2 CVE-2019-17571 vs the Log4j 2 family |
| Should stay alone | Heartbleed CVE-2014-0160, EternalBlue CVE-2017-0144, BlueKeep CVE-2019-0708, Zerologon CVE-2020-1472, Follina CVE-2022-30190, Shellshock CVE-2014-6271, sudo CVE-2021-3156, PwnKit CVE-2021-4034, Dirty COW CVE-2016-5195, Drupalgeddon2 CVE-2018-7600, PAN-OS CVE-2024-3400, Office Equation Editor CVE-2017-11882 |

The families give **38 same-product pairs**, the ground truth for recall below.

**Compute.** The pipeline ran headless, one notebook per CVE, on two 48 GB GPUs in parallel. The last 30 CVEs took
8 h 17 min wall time; per CVE the median was 33 min (range 3 to 82). The agentic layer needs no GPU: the run over
all 44 bundles took about 0.6 s of graph steps.

## 2. First design: an LLM proposes the links (dropped)

In the first version, Agent 1 asked the LLM to propose relations between bundles, and kept only those whose two ends
were named in the cited texts. On the first 14 CVEs it kept 7 relations:

| Kept relation | Count |
|---|---|
| Wrong (an analogy stated as "exploits") | 2 |
| Not supported by the texts | 1 |
| Correct, but near-duplicates of each other | 3 |
| Useful | 1 |

It also missed the one link the texts state outright (one Log4j CVE describes an incomplete fix of another). An LLM
judge would need its own validation, so the design changed: Agent 1 decides nothing beyond a measurable similarity.

## 3. Similarity linking, threshold 0.70

On the first 14 CVEs, texts about the same product scored 0.73 to 1.00, except the Citrix pair (0.39), and texts
about different products at most 0.65. A threshold of 0.70 gave 12 links, 3 correct groups (Log4j, MOVEit,
Exchange), no wrong link, and one missed pair (Citrix).

That threshold was set on the same data it was checked on.

## 4. Independent test on 30 new CVEs

The next 30 CVEs were run with the threshold unchanged. Of the 32 new links:

| Verdict | Links |
|---|---|
| Right (same product) | 20 |
| Wrong | 11 |
| Debatable (Log4j 1.2 joined the Log4j 2 group, 0.71) | 1 |

Right: Confluence, Ivanti, vCenter, two of the three FortiOS CVEs, and ProxyShell joining ProxyLogon.
Missed: Struts (0.59), the third FortiOS CVE (just under 0.70), and every Citrix / NetScaler pair (all below 0.70).

**Failure analysis.**

- *Generic input text.* The NVD text of each Exchange CVE is one boilerplate line ("Microsoft Exchange Server Remote
  Code Execution Vulnerability"), and one Citrix text is only "Unauthenticated remote code execution". Such texts
  sit close to any text that says "remote code execution": BlueKeep and Follina scored 0.72 to 0.78 against them.
- *Chaining.* Groups are connected components, so one wrong link pulls in a whole neighbourhood. BlueKeep's links
  dragged EternalBlue and a Citrix CVE into the Exchange group: 10 bundles, 4 of them unrelated, and the group
  ontology mixed all of them.
- *No single cut-off.* Right links went as low as 0.59 and wrong ones as high as 0.78.

**A fix that was tested and rejected.** "Link only if both bundles name the same software" would have removed the
wrong links, but only 7 of the 32 right links share an exact software name: the pipeline names the same product
differently from bundle to bundle, or not at all.

## 5. Threshold sweep on all 44 CVEs

Links are made between every pair of bundles at or above the threshold, so the sweep is exact.

| Threshold | Links | Groups | Right | Wrong | Debatable | Precision | Recall (of 38) |
|---|---|---|---|---|---|---|---|
| 0.70 | 44 | 7 | 32 | 11 | 1 | 74% | 84% |
| 0.80 | 21 | 7 | 21 | 0 | 0 | 100% | 55% |
| **0.90** | **10** | **5** | **10** | **0** | **0** | **100%** | **26%** |

Precision counts right / (right + wrong); the debatable link is left out of both.

**Decision: 0.90.** A wrong merge corrupts a group ontology; a missed merge leaves two bundles apart, which is
recoverable. 0.80 also had no wrong link on this data, but only 0.02 above the highest wrong score (0.78).
Both values were chosen on these 44 CVEs, so neither is validated on unseen data.

## 6. Final run (threshold 0.90, rebuilt from day 0)

**Groups.** All five contain only bundles of one product. Merged bundles were checked: unique ids, no dangling
references.

| Group | Members | Merged bundle | Group ontology (classes / relations / individuals) |
|---|---|---|---|
| Exchange | CVE-2021-26855, -26857, -27065, -34473 | 68 objects | 7 / 4 / 44 |
| MOVEit Transfer | CVE-2023-35036, -35708 | 64 objects | 7 / 5 / 34 |
| Confluence | CVE-2021-26084, CVE-2022-26134 | 54 objects | 7 / 4 / 30 |
| FortiOS | CVE-2022-42475, CVE-2023-27997 | 9 objects | 4 / 2 / 5 |
| vCenter | CVE-2021-21972, -21985 | 86 objects | 8 / 5 / 41 |

**Knowledge graph.** 353 nodes and 756 edges from 44 bundles; 39 edges are stated by more than one bundle.

| Node type | Count | | Edge type | Count |
|---|---|---|---|---|
| note | 107 | | related-to | 351 |
| attack-pattern | 66 | | mitigates | 297 |
| intrusion-set | 61 | | exploits | 59 |
| vulnerability | 45 | | targets | 38 |
| course-of-action | 39 | | uses | 10 |
| software | 31 | | affected-by | 1 |
| threat-actor | 3 | | | |
| malware | 1 | | | |

**Global ontology.** Grew from 7 classes and 4 relations on day 0 to 9 classes and 6 relations.

**Orchestrator decisions, read back from the Langfuse trace.**

| Decision | Count |
|---|---|
| First bundle, nothing to compare with → Agent 2 | 1 |
| New bundle → Agent 1 | 43 |
| Back from Agent 1 → Agent 2 | 43 |
| Nothing left → stop | 1 |

## 7. Pipeline output quality

Of the 30 bundles of the second batch, 26 held 28 to 113 STIX objects (median of all 30: 47). Four held only
2 to 7. Two of those had one-line input texts; the other two had normal texts, and the cause is not yet known.
