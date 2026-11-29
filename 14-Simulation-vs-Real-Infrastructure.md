# 14. Simulation vs Real Infrastructure

> How faithful is the lab? An honest fidelity assessment: what carries over to production, and what does not.

![Fidelity map](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/diag-fidelity-map.png)
<sub>Figure 14.1 · Fidelity of the simulation by area (project assessment).</sub>

## 14.1 Fidelity matrix

| Area | Lab | Real deployments | Fidelity |
|---|---|---|---|
| Orchestration & fan-out | Actions matrix | Kubernetes/Airflow-style schedulers | **High** conceptually |
| Search client (pagination, status, dedup) | Real, tested | Same logic inside agent tool servers | **High** |
| Upstream reaction (CAPTCHA/202) | Observed live | Same phenomenon, plus managed vendor contracts | **Medium** |
| Observability & evidence | Logs, artifacts | Metrics, tracing, SLOs | **Medium** |
| Crawl & index | Not present | Distributed crawl, storage, ranking | **None** |
| Dense/ANN retrieval | Not present | Vector DBs (e.g. [HNSW](https://arxiv.org/abs/1603.09320)) | **None** |
| LLM orchestration | Not present | Hosted search tools ([8](08-How-Major-Assistants-Search)) | **None** (planned) |
| Traffic identity | Shared runner IPs | Declared crawler IPs / signed agents ([16](16-Detection-Blocking-and-Monetisation)) | **Low** |
| Legal/commercial terms | Informal | Licences, contracts, pay-per-crawl | **Low** |

## 14.2 What it connects to in the real world

1. **Agent tool servers** (search/fetch MCP servers, vendor server-side tools) face the same status-truth problem.
2. **Upstream concentration** — a lab dependency on DuckDuckGo mirrors industry dependency on a few indexes ([9.2](09-Search-APIs-for-Agents)).
3. **Politeness vs throughput** — same trade-off, orders of magnitude smaller.
4. **Provenance and citation** — vendors return citations ([Claude docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)); the lab keeps source-engine provenance per URL.

## 14.3 How successful was the simulation?

| Claim | Verdict |
|---|---|
| Build a reproducible search-collection pipeline on free runners | ✅ Demonstrated (CI runs completed) |
| Classify provider failures instead of flattening them | ✅ Demonstrated (202, CAPTCHA page 16) |
| Preserve partial output | ✅ Demonstrated (216 URLs kept) |
| Operate multi-stage orchestration with write-back | ✅ Demonstrated (archive, push, artifacts) |
| Reliable deep pagination | ⚠️ Not shown (15 pages, one run) |
| Repeatability | ⚠️ Not measured |
| Parallel multi-query at scale | ⚠️ Designed, not proven |
| Whole agentic search stack | ❌ Out of scope so far |

**Summary:** the lab reproduces the *client-side reliability layer* of an agentic search stack with good fidelity and says very little about index quality, ranking or reasoning.

## 14.4 Threats to validity

- **Single upstream** (DuckDuckGo) and a single query.
- **Runner network identity** may differ from user traffic.
- **Time variation:** upstream behaviour at one moment may not repeat.
- **Selection:** a PDF-heavy query may not represent general queries.
- **Measurement:** string-based PDF counts; no content verification.

## 14.5 Extending fidelity

Add a second independent upstream (after terms review), fault-injection with mocked engines, replay of recorded SERPs, and a tiny local crawl+BM25 index over a permitted corpus to study ranking — all within CI limits ([21](21-Roadmap-and-Validation-Gates)).

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> What is the lab's strongest transferable result?</summary>

That success must be defined at several layers — HTTP, engine, results, completeness — and partial data must survive failure.
</details>

<details><summary><b>Q2.</b> Name one threat to external validity.</summary>

Single upstream/single query; runner IP identity; one time window.
</details>

<details><summary><b>Q3.</b> Which real-world component is entirely absent?</summary>

Crawler + index + ranker (and the LLM layer).
</details>

**← Prev** [13. Reliability](13-Reliability-and-Failure-Taxonomy) · **Next →** [15. Bot Traffic & AI Crawlers](15-Bot-Traffic-and-AI-Crawlers)
