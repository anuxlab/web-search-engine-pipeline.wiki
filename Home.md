# 🔎 Web Search Engine Pipeline — Knowledge Base

> **How do AI agents see the live web, what does that cost the web, and how much of that world can we reproduce on a free CI runner?**

This wiki is a research notebook and reference for **agentic web search**: the machinery that lets language models and autonomous agents reach beyond their trained weights into the live internet. It grew out of a hands-on experiment — simulating a search-collection ecosystem on GitHub Actions — and widens into a general knowledge base for anyone researching search, retrieval-augmented generation (RAG), agentic browsing, and the changing economics of the web.

![Web search ecosystem layers](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/diag-ecosystem-stack.png)
<sub>Figure 0 · Layered view of the web search ecosystem used throughout this wiki (project diagram).</sub>

---

## 🧭 Reading paths

| If you want to… | Start here |
|---|---|
| Understand **why** this project exists | [1. Goals & Objectives](01-Goals-and-Objectives) |
| See **what was built and measured** | [2. Project Journey](02-Project-Journey) → [12. Experiments](12-Experiments-and-Measured-Results) |
| Learn how a **search engine works** | [3. Anatomy](03-Anatomy-of-a-Search-Engine) → [4. Ranking Math](04-Retrieval-and-Ranking-Math) |
| Learn how **ChatGPT / Claude / DeepSeek** use search | [8. Major Assistants](08-How-Major-Assistants-Search) |
| Understand the **agentic** research lineage | [7. Architecture History](07-Agentic-Search-Architecture-History) |
| Study **bots, Cloudflare, blocking & gaps** | [15](15-Bot-Traffic-and-AI-Crawlers) → [16](16-Detection-Blocking-and-Monetisation) → [17](17-Detection-Gaps) |
| Find **research ideas** | [20. Research Directions](20-Research-Directions) |

## 📌 Headline results (project evidence)

| Metric | Value |
|---|---|
| Strongest run | **216 unique URLs** from **15 result-bearing pages** (219 raw) |
| Upstream stop | DuckDuckGo engine **CAPTCHA** signal on page 16 (HTTP 200, zero results) |
| Target completion | **43.2 %** of a 500-URL target (status: *PARTIAL*) |
| Mean request time (pp. 1–15) | **0.335 s** |
| Whole workflow | **74 s** |
| Pipeline outcome | Archive, push and artifact upload **succeeded**; collection completeness reported separately |

![Pagination yield](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/fig-pagination-yield.png)
<sub>Figure 1 · Per-page yield of the deeper SearXNG run. Data: project run report, 29 Nov 2026.</sub>

## 🗺️ Wiki map

1. **Part I – Mission:** objectives, scope, and the experiment timeline.
2. **Part II – Search ecosystem:** crawling, indexing, ranking, metasearch, with the maths.
3. **Part III – LLMs meet the web:** parametric vs retrieved knowledge, the agentic lineage, vendor implementations, search APIs, agentic browsers.
4. **Part IV – Simulation lab:** what a free runner can and cannot simulate, measured results, failure taxonomy, fidelity vs reality.
5. **Part V – The machine-majority web:** bot traffic, detection, monetisation, blind spots, AI-generated content, industry adoption.
6. **Part VI – Future:** research directions, validation roadmap, ethics and law.

## 🧱 How to read the evidence labels

- **Measured** — produced by this project's runs (see [12](12-Experiments-and-Measured-Results)).
- **Reported** — stated by a third party (vendor docs, papers, news); cited inline with a clickable link.
- **Design / proposal** — intended behaviour that the evidence does not yet prove.

## ⚖️ Scope and conduct

The project does **not** attempt CAPTCHA solving, access-control evasion, bulk PDF downloading, crawling, OCR or LLM synthesis. Anything that looks like a challenge or a stop signal is recorded and respected. See [22. Ethics, Law & Compliance](22-Ethics-Law-and-Compliance).

---
*Navigation lives in the sidebar. Every topic ends with a short Q&A; every claim from outside the project carries an inline link, and the full list is on [References](References).*
