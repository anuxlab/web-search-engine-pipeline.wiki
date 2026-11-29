# 3. Anatomy of a Search Engine

> A web search engine is a pipeline that turns an unbounded, changing, adversarial document collection into a ranked answer in milliseconds. This page names each component, its job and its failure modes.

![Ecosystem stack](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/diag-ecosystem-stack.png)
<sub>Figure 3.1 · Layered ecosystem view (project diagram).</sub>

## 3.1 The classic pipeline

```mermaid
flowchart LR
    A[Discovery<br/>seeds, sitemaps, links] --> B[Crawl scheduler<br/>politeness, priority]
    B --> C[Fetcher<br/>HTTP, rendering]
    C --> D[Parser & dedup<br/>canonical URL, shingles]
    D --> E[Indexer<br/>inverted index, link graph]
    E --> F[Query processing<br/>parse, expand, retrieve]
    F --> G[Ranking<br/>BM25 / LTR / neural]
    G --> H[SERP / API<br/>snippets, answers]
    H -. click & feedback .-> G
```

The original architecture is described in [Brin & Page, *The Anatomy of a Large-Scale Hypertextual Web Search Engine* (1998)](http://infolab.stanford.edu/~backrub/google.html); the standard textbook treatment is [Manning, Raghavan & Schütze, *Introduction to Information Retrieval*](https://nlp.stanford.edu/IR-book/).

## 3.2 Components in detail

### 3.2.1 Discovery and crawling
Crawlers start from seed URLs, follow links and read sitemaps. Constraints:

- **Politeness:** per-host request spacing. If a crawler waits $\delta$ seconds between requests to one host, its maximum rate to that host is $\lambda_{max}=1/\delta$. This project's 3-second pacing implies $\lambda_{max}\approx0.33$ req/s per upstream.
- **Exclusion protocol:** [RFC 9309 (robots.txt)](https://www.rfc-editor.org/rfc/rfc9309) defines how site owners express crawl permissions — advisory, not enforcement.
- **Freshness vs coverage:** revisit frequency should track page change rate; see Cho & Garcia-Molina, ["Effective page refresh policies for web crawlers"](https://doi.org/10.1145/958942.958945).

A public, open crawl exists: [Common Crawl](https://commoncrawl.org) publishes periodic web snapshots used widely for research and model training.

### 3.2.2 Parsing, normalisation, deduplication
Canonicalise URLs (scheme, host case, default ports, tracking parameters, fragments), detect near-duplicates (e.g. shingling and MinHash; see [Broder 1997](https://doi.org/10.1109/SEQUEN.1997.666900)). This project applies the same idea at result level: 219 raw → 216 unique URLs.

### 3.2.3 Indexing
The core structure is the **inverted index**: for each term, a posting list of documents (and positions). Related: link graph (for PageRank-style signals), document store (snippets), and increasingly **dense vector indexes** with approximate nearest-neighbour search (e.g. [HNSW, Malkov & Yashunin](https://arxiv.org/abs/1603.09320)).

### 3.2.4 Query understanding
Tokenisation, spelling, intent classification, expansion, language/region (this lab uses region `in-en`), and operators such as `filetype:pdf`.

### 3.2.5 Ranking
Multi-stage: cheap candidate generation (BM25 or dense) → learning-to-rank → neural re-rank. Maths in [4](04-Retrieval-and-Ranking-Math).

### 3.2.6 Result presentation
Snippets, knowledge panels, and now **AI answers with citations**. Agent-facing APIs return *content*, not just links ([9](09-Search-APIs-for-Agents)).

## 3.3 Who runs independent indexes?

Few organisations maintain a full-web index. Microsoft retired its public [Bing Search APIs on 11 Aug 2025](https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement), pointing developers to *Grounding with Bing Search* in Azure AI Agents — an event that reshaped the downstream API market ([9](09-Search-APIs-for-Agents)). [Brave](https://brave.com/search/api/) advertises an independent index; Google and others operate their own.

## 3.4 Scale intuition

If a crawler fetches $N$ pages/day with mean page size $s$ bytes, daily ingest is $B=N\,s$. For $N=10^9$ and $s=100\,\text{KB}$, $B=10^{14}$ bytes $=100\,\text{TB/day}$ *before* compression and rendering — the reason a free runner cannot simulate crawl-at-scale ([14](14-Simulation-vs-Real-Infrastructure)).

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> Is robots.txt a security control?</summary>

No. [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309) describes it as a request that well-behaved crawlers honour; it does not prevent access. Enforcement needs edge controls ([16](16-Detection-Blocking-and-Monetisation)).
</details>

<details><summary><b>Q2.</b> What is the structural difference between crawling and fetching on behalf of a user?</summary>

Crawlers bulk-discover and read pages on their own schedule; user-triggered fetchers retrieve a page because a person asked. [Fastly](https://www.fastly.com/blog/ai-traffic-grew-6-5x-faster-than-human-traffic-this-year) separates "AI crawlers" from "AI fetchers" for this reason.
</details>

<details><summary><b>Q3.</b> Why does the project record a delay between pages?</summary>

Politeness and conservative pacing. Delays are not a reliability guarantee, but they reduce burst pressure on an upstream.
</details>

**← Prev** [2. Journey](02-Project-Journey) · **Next →** [4. Retrieval & Ranking Math](04-Retrieval-and-Ranking-Math)
