# 12. Experiments & Measured Results

> The numbers, with context. Everything on this page is **measured** by the project unless stated otherwise (run report, 29 Nov 2026).

## 12.1 Setup

| Item | Value |
|---|---|
| Runner | GitHub-hosted, ephemeral |
| Trigger | Manual `workflow_dispatch` only |
| Query | `machine learning research papers filetype:pdf` |
| Region | `in-en` (deep run) |
| Collector | SearXNG JSON API, DuckDuckGo as only upstream |
| SearXNG version string | `2026.11.1-9ded3bec1` |
| Target / max pages / delay / repeats | 500 / 50 / 3 s / 1 |

## 12.2 Page-level results

| Page | Raw | New unique | Request s |
|---:|---:|---:|---:|
| 1 | 10 | 10 | 0.804 |
| 2 | 15 | 14 | 0.343 |
| 3 | 15 | 13 | 0.289 |
| 4 | 15 | 15 | 0.291 |
| 5 | 15 | 15 | 0.299 |
| 6 | 14 | 14 | 0.296 |
| 7 | 15 | 15 | 0.297 |
| 8 | 15 | 15 | 0.295 |
| 9 | 15 | 15 | 0.300 |
| 10 | 15 | 15 | 0.297 |
| 11 | 15 | 15 | 0.287 |
| 12 | 15 | 15 | 0.286 |
| 13 | 15 | 15 | 0.298 |
| 14 | 15 | 15 | 0.365 |
| 15 | 15 | 15 | 0.285 |
| **16** | **0** | **0** | **0.062** |

![Pagination yield](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/fig-pagination-yield.png)
<sub>Figure 12.1 · Raw vs unique yield and cumulative unique URLs.</sub>

![Latency](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/fig-request-latency.png)
<sub>Figure 12.2 · Latency is flat (~0.3 s) until the empty challenge page, which answers fastest.</sub>

## 12.3 Aggregates

| Metric | Value |
|---|---|
| Result-bearing pages | 15 |
| HTTP-200 page attempts | 16 |
| Raw records | 219 |
| Unique URLs | 216 |
| Duplicates | 3 |
| Target achieved | 43.2 % |
| Sum of request times | 5.092 s |
| Mean request time pp. 1–15 | 0.335 s |
| Collection elapsed (approx.) | 50 s |
| Full workflow | 74 s |

Derived: duplicate rate $=3/219\approx1.4\%$; mean unique/page (1–15) $=216/15=14.4$; share of workflow time spent in HTTP requests $=5.092/74\approx6.9\%$ — the rest is pacing (3 s delay × pages), setup and write-back.

## 12.4 Provider comparison (earlier stage)

![Providers](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/fig-provider-comparison.png)
<sub>Figure 12.3 · Same query across interfaces.</sub>

Interpretation per [Stage 2](02-Project-Journey): DDGS/Lite/Instant Answer returned HTTP 202 interstitials; only SearXNG + DuckDuckGo produced multi-page results in the tested conditions.

## 12.5 Data quality

An informal URL-string check found **162** unique URLs containing the literal `.pdf`; the other 54 should *not* be called invalid on URL shape alone. Content-type verification and document retrieval were intentionally out of scope.

Repeated URLs (arXiv, IRJET, MSI-GGSIP hosts) were: `arxiv.org/pdf/2201.01943`, `irjet.net/archives/V9/i3/IRJET-V9I3274.pdf`, `msijr.msi-ggsip.org/papers/vol6issue2/6_2_7.pdf`.

## 12.6 Write-back and artifacts

Commits `2672efb` (batch archive) and `6929fdc` (log); archive creation, push and artifact upload succeeded; workflow exit was non-zero because the collection status was `PARTIAL`.

## 12.7 What the data does **not** show

- That 20, 50 or 100 pages are repeatably available (**one** run, 15 pages).
- Repeatability / Jaccard / drift (**repeat = 1**).
- Multi-query live runs or sustained parallel load (design exists).
- Whether page size is controllable (observed 15, expected 10).
- Whether the CAPTCHA threshold is stable across times, regions or runner IPs.

## 12.8 Reproducing the analysis

Figures on this wiki are generated from the table above; the per-page data comes straight from the run's page-diagnostics output. A reproducible notebook/script that reads the archived JSON would be a good first contribution ([21](21-Roadmap-and-Validation-Gates)).

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> Why was page 16 faster than the others?</summary>

It returned an empty result quickly (no upstream results to fetch/merge) — consistent with a challenged engine rather than a healthy empty page (an interpretation, not separately verified).
</details>

<details><summary><b>Q2.</b> What fraction of unique URLs contained <code>.pdf</code> literally?</summary>

$162/216=75\%$ — but that is a string heuristic, not a MIME-type check.
</details>

<details><summary><b>Q3.</b> Can we say DuckDuckGo caps at 15 pages?</summary>

No. One run stopped after 15; the cap, if any, could depend on time, region, IP and load.
</details>

<details><summary><b>Q4.</b> What would a repeatability experiment compute?</summary>

Jaccard $J=|A\cap B|/|A\cup B|$ between URL sets of repeated runs, plus count drift and page coverage.
</details>

**← Prev** [11. Strategy](11-Simulation-Strategy-on-GitHub-Actions) · **Next →** [13. Reliability & Failure Taxonomy](13-Reliability-and-Failure-Taxonomy)
