# 19. Industry Adoption & Use Cases

> Which organisations build on search-plus-agent ecosystems today, what they use them for, and the benefits they state. Descriptions come from the companies' own or cited public materials; benefits are **company-stated** unless noted.

## 19.1 Map of the market

```mermaid
flowchart TB
    subgraph Index[Index & search providers]
        G[Google] --- M[Microsoft Bing] --- B[Brave] --- CC[Common Crawl]
    end
    subgraph Agents[Assistants & answer engines]
        O[OpenAI] --- AN[Anthropic] --- DS[DeepSeek] --- PX[Perplexity]
    end
    subgraph API[Agent search APIs]
        EX[Exa] --- TV[Tavily] --- YC[You.com] --- BR[Brave API]
    end
    subgraph Guard[Traffic, security, licensing]
        CF[Cloudflare] --- FA[Fastly] --- HU[HUMAN] --- TB[TollBit]
    end
    Index --> API --> Agents
    Guard -. mediates access .-> Index
    Guard -. mediates access .-> Agents
```

## 19.2 Company profiles

| Organisation | Role in the ecosystem | Use cases | Stated benefits | Source |
|---|---|---|---|---|
| **OpenAI** | Assistant + hosted web search / deep research | Fresh answers with citations; long research reports; agentic search | Up-to-date, sourced answers; background mode for long runs | [Docs](https://developers.openai.com/api/docs/guides/tools-web-search) |
| **Anthropic** | Assistant + web search tool, MCP, research agents | Cited answers, domain-restricted research, multi-agent research | Citations; `max_uses` and domain controls; dynamic filtering of results | [Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool), [Eng. blog](https://www.anthropic.com/engineering/built-multi-agent-research-system) |
| **DeepSeek** | Assistant + server-side search / URL reading | Cited search answers; multi-step "deep thinking search" with page reading | App-level search capabilities available through the API | [Docs](https://api-docs.deepseek.com/guides/web_tools) |
| **Google** | Search engine + Gemini grounding | Grounding model answers in real-time web results | Grounding metadata/citations | [Docs](https://ai.google.dev/gemini-api/docs/google-search) |
| **Microsoft** | Bing index; Grounding with Bing in Azure AI Agents | Enterprise agents needing public-web grounding | Real-time public web data in LLM responses | [Microsoft Learn](https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement) |
| **Perplexity** | Answer engine + Sonar API | Cited conversational search for consumers and developers | Answers with sources via API | [Docs](https://docs.perplexity.ai) |
| **Brave** | Independent index + Search API | Powering LLM grounding and search apps | Own index (not reliant on Google/Bing), LLM-oriented context features | [Brave Search API](https://brave.com/search/api/), [guide](https://brave.com/search/api/guides/brave-search-api-vs-bing-api/) |
| **Exa / Tavily / You.com** | Agent-oriented search APIs | RAG pipelines, agent tool calls, multi-hop research | Return content ready for context windows; framework integrations | [Exa](https://exa.ai), [Tavily](https://tavily.com), [You.com](https://you.com); [comparison](https://parallel.ai/articles/the-honest-2026-comparison-web-search-apis-for-ai-agents) |
| **Common Crawl** | Open web archive | Research corpora, training data, large-scale analysis | Public, reusable crawl data | [Common Crawl](https://commoncrawl.org) |
| **Cloudflare** | Edge network, bot management, AI Crawl Control, pay per crawl | Block, allow or charge AI crawlers; see who crawls | Publisher control and visibility | [Cloudflare blog](https://blog.cloudflare.com/agentic-web/) |
| **Fastly** | CDN + bot/AI traffic insights | Measure and manage AI crawler/fetcher traffic | Visibility into AI vs human load | [Fastly](https://www.fastly.com/blog/ai-traffic-grew-6-5x-faster-than-human-traffic-this-year) |
| **HUMAN Security** | Bot and agent security | Classify AI-driven traffic, agentic threats | Benchmarks and defences for AI traffic | [HUMAN](https://www.humansecurity.com/learn/blog/ai-traffic-growth-2025-key-findings/) |
| **TollBit** | Publisher–AI access analytics/marketplace | Track AI bot visits, monetise access | Publisher-side data on AI traffic | [TechRadar](https://www.techradar.com/pro/ai-bot-web-traffic-is-closing-in-on-human-usage-experts-warn) |
| **Enterprise search vendors** (e.g. Elastic, Glean, Azure AI Search) | Retrieval over *private* corpora | Employee Q&A, support, knowledge retrieval with RAG | Grounding answers in company data | [Elastic](https://www.elastic.co/enterprise-search), [Glean](https://www.glean.com), [Azure AI Search](https://learn.microsoft.com/azure/search/) |

## 19.3 Cross-cutting use cases

| Use case | Pattern |
|---|---|
| **Customer / developer support** | RAG over docs + live web for current issues |
| **Market and competitive research** | Deep-research agents across many sources |
| **Legal / scientific literature review** | Multi-step search with citation ([Azure docs list legal or scientific research](https://learn.microsoft.com/en-za/azure/foundry/openai/how-to/web-search)) |
| **E-commerce comparison** | Search + browsing agents (cf. [WebShop](https://arxiv.org/abs/2207.01206)) |
| **Monitoring & alerting** | Scheduled searches/fetches |
| **Publisher analytics & licensing** | Bot telemetry and usage-based payment |

## 19.4 Why the ecosystem matters strategically

1. **Fresh knowledge** without retraining ([6](06-Parametric-vs-Retrieved-Knowledge)).
2. **Citable answers** that support audit and trust.
3. **A new traffic class** that demands new infrastructure for identity and payment ([15–16](15-Bot-Traffic-and-AI-Crawlers)).
4. **Supplier concentration risk** — the Bing API retirement showed how an upstream decision reshapes the market ([9](09-Search-APIs-for-Agents)).

## 19.5 Reading the claims critically

Company pages are marketing as well as documentation; third-party comparison articles are frequently written by vendors. For decisions, run your own tests — which is the purpose of a lab like this one.

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> Why do agent-oriented search APIs exist when raw SERP APIs do?</summary>

Agents need clean, token-efficient content or answers with provenance, not only ranked links.
</details>

<details><summary><b>Q2.</b> What role do Cloudflare/Fastly/HUMAN play in the stack?</summary>

They sit between machines and sites, measuring, classifying, blocking or monetising automated access.
</details>

<details><summary><b>Q3.</b> Who uses these frameworks on <i>private</i> data?</summary>

Enterprise search/RAG vendors and internal platform teams, grounding answers in company knowledge.
</details>

**← Prev** [18. AI-Generated Content](18-AI-Generated-Content-and-Information-Ecosystem) · **Next →** [20. Research Directions](20-Research-Directions)
