# 📚 References

Grouped by topic. All links were collected for this wiki; vendor documentation and news pages can change — verify before relying on specifics. Third-party statistics are *reported* by those sources, not measured by this project.

## A. Project
1. Project repository — <https://github.com/anuxlab/web-search-engine-pipeline>
2. GitHub Actions runs — <https://github.com/anuxlab/web-search-engine-pipeline/actions>
3. *Web Search Collection Experiments*, project report, evidence snapshot 29 Nov 2026.

## B. Search & retrieval foundations
4. Brin & Page, [The Anatomy of a Large-Scale Hypertextual Web Search Engine](http://infolab.stanford.edu/~backrub/google.html) (1998).
5. Page, Brin, Motwani & Winograd, [The PageRank Citation Ranking](http://ilpubs.stanford.edu:8090/422/) (1999).
6. Manning, Raghavan & Schütze, [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/).
7. Robertson & Zaragoza, [The Probabilistic Relevance Framework: BM25 and Beyond](https://doi.org/10.1561/1500000019) (2009).
8. Karpukhin et al., [Dense Passage Retrieval](https://arxiv.org/abs/2004.04906) (2020).
9. Khattab & Zaharia, [ColBERT](https://arxiv.org/abs/2004.12832) (2020).
10. Cormack, Clarke & Büttcher, [Reciprocal Rank Fusion](https://doi.org/10.1145/1571941.1572114) (2009).
11. Malkov & Yashunin, [HNSW](https://arxiv.org/abs/1603.09320).
12. Cho & Garcia-Molina, [Effective page refresh policies for web crawlers](https://doi.org/10.1145/958942.958945) (2003).
13. Broder, [On the resemblance and containment of documents](https://doi.org/10.1109/SEQUEN.1997.666900) (1997).
14. [Common Crawl](https://commoncrawl.org).
15. [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) · [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) · [RFC 6585 — 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585) · [RFC 9421 — HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421).

## C. Metasearch tooling
16. [SearXNG docs](https://docs.searxng.org/) · [source](https://github.com/searxng/searxng) · [Search API](https://docs.searxng.org/dev/search_api.html) · [Settings](https://docs.searxng.org/admin/settings/settings.html).
17. [DDGS](https://github.com/deedy5/ddgs) · [DuckDuckGo Instant Answer API](https://api.duckduckgo.com/).

## D. RAG and agentic search research
18. Lewis et al., [RAG](https://arxiv.org/abs/2005.11401) (2020).
19. Guu et al., [REALM](https://arxiv.org/abs/2002.08909) · Borgeaud et al., [RETRO](https://arxiv.org/abs/2112.04426) · Izacard et al., [Atlas](https://arxiv.org/abs/2208.03299).
20. Gao et al., [RAG survey](https://arxiv.org/abs/2312.10997) (2023).
21. Nakano et al., [WebGPT](https://arxiv.org/abs/2112.09332) (2021).
22. Lazaridou et al., [Internet-augmented language models](https://arxiv.org/abs/2203.05115) (2022).
23. Yao et al., [ReAct](https://arxiv.org/abs/2210.03629) (2022) · [WebShop](https://arxiv.org/abs/2207.01206).
24. Schick et al., [Toolformer](https://arxiv.org/abs/2302.04761) (2023).
25. Asai et al., [Self-RAG](https://arxiv.org/abs/2310.11511) (2023).
26. Jin et al., [Search-R1](https://arxiv.org/abs/2503.09516) (2025).
27. Deng et al., [Mind2Web](https://arxiv.org/abs/2306.06070) · Zhou et al., [WebArena](https://arxiv.org/abs/2307.13854) · Wei et al., [BrowseComp](https://arxiv.org/abs/2504.12516).
28. Greshake et al., [Indirect prompt injection](https://arxiv.org/abs/2302.12173) · [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/).
29. [Model Context Protocol](https://modelcontextprotocol.io) · Anthropic, [Introducing MCP](https://www.anthropic.com/news/model-context-protocol).

## E. Vendor documentation
30. OpenAI, [Web search guide](https://developers.openai.com/api/docs/guides/tools-web-search) · [Introducing deep research](https://openai.com/index/introducing-deep-research/).
31. Anthropic, [Web search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) · [Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) · [Multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system).
32. DeepSeek, [Web tools](https://api-docs.deepseek.com/guides/web_tools) · [App capabilities via API](https://api-docs.deepseek.com/news/news261113) · [DeepSeek-V3.2 model card](https://huggingface.co/deepseek-ai/DeepSeek-V3.2).
33. Google, [Grounding with Google Search](https://ai.google.dev/gemini-api/docs/google-search).
34. Microsoft, [Bing Search API retirement](https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement) · [Azure OpenAI web search](https://learn.microsoft.com/en-za/azure/foundry/openai/how-to/web-search) · [Azure AI Search](https://learn.microsoft.com/azure/search/).
35. [Perplexity docs](https://docs.perplexity.ai) · [Brave Search API](https://brave.com/search/api/) · [Brave vs Bing API](https://brave.com/search/api/guides/brave-search-api-vs-bing-api/) · [Exa](https://exa.ai) · [Tavily](https://tavily.com) · [You.com](https://you.com).

## F. Search-API market coverage
36. The Register, [Microsoft set to pull the plug on Bing Search APIs](https://www.theregister.com/2025/05/15/bing_search_apis_retired/).
37. Parallel, [Web search APIs for AI agents: a 2026 comparison](https://parallel.ai/articles/the-honest-2026-comparison-web-search-apis-for-ai-agents) · [Bing API comparison](https://parallel.ai/articles/bing-api-comparison) *(vendor-authored)*.
38. LlamaIndex, [issue on Bing API deprecation](https://github.com/run-llama/llama_index/issues/19453).

## G. Agentic browsing tools
39. [Playwright MCP](https://github.com/microsoft/playwright-mcp) · [browser-use](https://github.com/browser-use/browser-use) · [Stagehand](https://github.com/browserbase/stagehand) · [Skyvern](https://github.com/Skyvern-AI/skyvern) · [Browserbase](https://www.browserbase.com).
40. DataImpulse, [Proxies for agentic browsers](https://dataimpulse.com/blog/proxies-for-agentic-browsers/) *(commercial vendor page, cited only as an example of proxy marketing)*.

## H. Bot traffic, detection and monetisation
41. Business Standard, [Cloudflare Radar: bots 57.5 % of requests](https://www.business-standard.com/technology/tech-news/bots-web-traffic-higher-than-human-cloudflare-radar-ai-126061900743_1.html).
42. Fortune, [Bots now outnumber human traffic…](https://fortune.com/2026/09/18/cloudflare-ceo-matthew-prince-ai-bots-human-web-traffic-pay/).
43. eWeek, [Thales 2026 Bad Bot Report](https://www.eweek.com/news/bots-web-traffic-ai-attacks-2025/).
44. Fastly, [Threat Insights Report 26Q1](https://learn.fastly.com/rs/025-XKO-469/images/Fastly-Threat-Insights-Report-26Q1.pdf?version=0) · [AI traffic grew 6.5× faster than human traffic](https://www.fastly.com/blog/ai-traffic-grew-6-5x-faster-than-human-traffic-this-year).
45. HUMAN, [State of AI Traffic — key findings](https://www.humansecurity.com/learn/blog/ai-traffic-growth-2025-key-findings/) · Search Engine Land, [coverage](https://searchengineland.com/automated-traffic-growing-faster-than-human-traffic-report-472681).
46. TechRadar, [TollBit data on AI bot visits](https://www.techradar.com/pro/ai-bot-web-traffic-is-closing-in-on-human-usage-experts-warn).
47. Cloudflare, [bots](https://blog.cloudflare.com/tag/bots) and [AI bots](https://blog.cloudflare.com/tag/ai-bots) blog indexes · [Perplexity stealth crawlers](https://blog.cloudflare.com/perplexity-is-using-stealth-undeclared-crawlers-to-evade-website-no-crawl-directives/) · [The agentic web](https://blog.cloudflare.com/agentic-web/) · [Pay per crawl changelog](https://developers.cloudflare.com/changelog/post/2025-12-10-pay-per-crawl-enhancements/index.md).
48. Columbia Journalism Review, [Cloudflare blocks AI bots…](https://www.cjr.org/analysis/cloudflare-blocks-ai-bots-from-scraping-web-content-without-permission.php).
49. [llms.txt](https://llmstxt.org) · IETF [AI Preferences WG](https://datatracker.ietf.org/wg/aipref/about/).

## I. AI-generated content and provenance
50. Shumailov et al., [AI models collapse when trained on recursively generated data](https://www.nature.com/articles/s41586-024-07566-y), *Nature* 2024.
51. [C2PA](https://c2pa.org) · Kirchenbauer et al., [A Watermark for Large Language Models](https://arxiv.org/abs/2301.10226).

## J. CI platform
52. GitHub Docs: [Actions](https://docs.github.com/en/actions) · [workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions) · [matrix](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs) · [manual dispatch](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow) · [artifacts](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts) · [hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners).

## K. Enterprise search
53. [Elastic Enterprise Search](https://www.elastic.co/enterprise-search) · [Glean](https://www.glean.com).

---
*Images on this wiki are original project figures generated from the measured data or drawn as diagrams; chart data from third parties is cited in the figure captions.*

**← Back** [Home](Home)
