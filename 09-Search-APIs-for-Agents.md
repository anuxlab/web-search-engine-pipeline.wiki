# 9. Search APIs for Agents

> Agents need search as a *function call*. Who supplies the index and the API has been in flux.

## 9.1 Two kinds of API

| Type | Returns | Examples |
|---|---|---|
| **Raw SERP / link APIs** | Ranked links, snippets | Google Custom Search JSON API, [Brave Search API](https://brave.com/search/api/), SerpApi-style scrapers |
| **LLM-ready / agent APIs** | Cleaned page content or synthesised answers with citations | [Exa](https://exa.ai), [Tavily](https://tavily.com), [Perplexity Sonar](https://docs.perplexity.ai), [You.com](https://you.com), Firecrawl, Jina |

Independent comparisons of this split exist (e.g. [Parallel's 2026 comparison](https://parallel.ai/articles/the-honest-2026-comparison-web-search-apis-for-ai-agents)) but several authors are vendors — read as *reported* rather than neutral.

## 9.2 A turning point: Bing Search API retirement

Microsoft [retired the Bing Search APIs on 11 Aug 2025](https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement) and recommended **Grounding with Bing Search** within Azure AI Agents. Trade press covered it as a shift away from raw results ([The Register](https://www.theregister.com/2025/05/15/bing_search_apis_retired/)). Third-party comparisons report that the successor returns grounded answers rather than raw results ([example](https://parallel.ai/articles/bing-api-comparison)). Consequences:

- Downstream products that resold or wrapped Bing results had to migrate ([e.g. LlamaIndex issue](https://github.com/run-llama/llama_index/issues/19453)).
- Independent-index providers such as [Brave](https://brave.com/search/api/guides/brave-search-api-vs-bing-api/) positioned themselves as replacements.
- **Index concentration risk** became visible: an upstream decision can remove a whole API class overnight.

## 9.3 What agent APIs optimise

- **Token efficiency:** return extracted, deduplicated, markdown-like content, not HTML.
- **Recall for reasoning:** semantic/neural search (Exa describes itself as a search API for AI agents).
- **Freshness and domain control:** allow/deny lists, date filters.
- **Provenance:** URL + title + snippet for citation.

Formally, if a task needs $k$ evidence passages of average $m$ tokens, search context cost is $\approx k\,m$ tokens per step; over $S$ steps $\approx S\,k\,m$ — why result filtering and extraction matter.

## 9.4 Choosing a layer for experiments

| Need | Option |
|---|---|
| Free, reproducible, inspectable | **SearXNG** self-hosted (this project) |
| Stable commercial SLA | Vendor API with contract |
| Agent-ready text | LLM-ready API |
| Independence from Google/Bing indexes | Providers with their own index (verify claims) |

Each adds terms of service, quotas and reliability that must be **tested first** (Stage 4, [21](21-Roadmap-and-Validation-Gates)).

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> Why was the Bing retirement a "concentration risk" lesson?</summary>

Many wrappers depended on one upstream index; its API withdrawal forced migrations and changed cost/shape (answers rather than raw results).
</details>

<details><summary><b>Q2.</b> When would you prefer a raw SERP API to an LLM-ready one?</summary>

When you want to control ranking, extraction and caching yourself, or need transparent link lists for audit.
</details>

<details><summary><b>Q3.</b> Compute context cost: $k=8$, $m=400$, $S=6$.</summary>

$S\,k\,m=6\cdot8\cdot400=19{,}200$ tokens of search context across the run.
</details>

**← Prev** [8. Assistants](08-How-Major-Assistants-Search) · **Next →** [10. Agentic Browsing](10-Agentic-Browsing-and-Computer-Use)
