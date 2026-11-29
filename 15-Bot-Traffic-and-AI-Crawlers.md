# 15. Bot Traffic & AI Crawlers

> Several 2026 reports say automated traffic now exceeds human traffic. The headline is directionally consistent across vendors — but the numbers differ because definitions, networks and periods differ.

![Bot traffic](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/fig-bot-traffic.png)
<sub>Figure 15.1 · Bot vs human share in three vendor measurements. Sources below; not directly comparable.</sub>

## 15.1 What the reports say (reported, not measured by this project)

| Source | Finding |
|---|---|
| Cloudflare Radar, via [Business Standard](https://www.business-standard.com/technology/tech-news/bots-web-traffic-higher-than-human-cloudflare-radar-ai-126061900743_1.html) | Bots 57.5 % of global web requests vs 42.5 % human |
| Cloudflare CEO, via [Fortune (18 Sep 2026)](https://fortune.com/2026/09/18/cloudflare-ceo-matthew-prince-ai-bots-human-web-traffic-pay/) | He had expected the crossover at the end of 2026; Cloudflare reported it in May, with almost 60 % of requests from bots |
| Thales 2026 Bad Bot Report, via [eWeek](https://www.eweek.com/news/bots-web-traffic-ai-attacks-2025/) | Bots 53 % of observed 2025 traffic; bad bots 40 % (up from 37 %) |
| [Fastly Threat Insights 26Q1](https://learn.fastly.com/rs/025-XKO-469/images/Fastly-Threat-Insights-Report-26Q1.pdf?version=0) | January 2026: 49 % bots / 51 % humans; most unwanted bots |
| [HUMAN State of AI Traffic](https://www.humansecurity.com/learn/blog/ai-traffic-growth-2025-key-findings/), via [Search Engine Land](https://searchengineland.com/automated-traffic-growing-faster-than-human-traffic-report-472681) | 2025 automated traffic +23.5 % vs human +3.1 % (about 8× faster); training crawlers 67.5 % of AI traffic |
| [Fastly](https://www.fastly.com/blog/ai-traffic-grew-6-5x-faster-than-human-traffic-this-year) | Jan–May 2026 AI requests +30 %, growing 6.5× faster than human traffic; AI bot requests 85 % crawlers / 15 % fetchers in May 2026 |
| [TollBit via TechRadar](https://www.techradar.com/pro/ai-bot-web-traffic-is-closing-in-on-human-usage-experts-warn) | AI bot visits per human visits rose from about 1:200 (early 2025) to about 1:31 (late 2025) on its publisher network |

**Why the numbers differ:** each vendor sees a different slice of the internet; "bot" may include search crawlers, monitors, scrapers, malware and AI agents; periods and weighting differ. Treat the point, not the decimal.

## 15.2 Three kinds of AI traffic

HUMAN groups AI-driven traffic into training crawlers, scrapers/retrieval, and agentic systems ([Search Engine Land summary](https://searchengineland.com/automated-traffic-growing-faster-than-human-traffic-report-472681)); Fastly splits **crawlers** (bulk, schedule-driven, training corpora) from **fetchers** (retrieval on behalf of a user prompt) ([Fastly](https://www.fastly.com/blog/ai-traffic-grew-6-5x-faster-than-human-traffic-this-year)).

```mermaid
flowchart LR
    A[AI-related traffic] --> B[Training crawlers<br/>bulk, scheduled]
    A --> C[Search / index crawlers<br/>build answer-engine indexes]
    A --> D[User-triggered fetchers<br/>one page per prompt]
    A --> E[Agents & browsers<br/>multi-step actions]
```

## 15.3 Who is crawling

HUMAN's operator shares for 2025 AI-driven traffic: OpenAI 69.1 %, Meta 16.3 %, Anthropic 10.8 %, Perplexity 2.4 %, Google 1.4 % ([HUMAN](https://www.humansecurity.com/learn/blog/ai-traffic-growth-2025-key-findings/)). Cloudflare reported from May 2024 to May 2025 that crawler traffic rose 18 %, GPTBot 305 % and Googlebot 96 % ([Cloudflare blog index](https://blog.cloudflare.com/tag/bots)).

## 15.4 The crawl-to-click gap

Cloudflare's data (Aug 2025) states training drove nearly 80 % of AI crawling by mid-2025 while referrals fell — AI consumes far more than it sends back ([Cloudflare](https://blog.cloudflare.com/tag/bots)). In its 2026 "agentic web" analysis Cloudflare says the training share of declared crawler requests grew from 22 % (spring 2025) to 52 % (June 2026) and that some heavily crawled categories saw human traffic fall by up to 40 % within a year ([Cloudflare, "The Internet has a second audience"](https://blog.cloudflare.com/agentic-web/)).

A simple ratio helps frame it. If $R_c$ crawler requests are served and $R_r$ referral visits come back, the **crawl-to-refer ratio** is

$$\rho=\frac{R_c}{R_r}$$

A rising $\rho$ means the site pays bandwidth/compute cost without audience, ads or subscriptions in return.

## 15.5 Why this is relevant to agentic search

Every hosted assistant search ([8](08-How-Major-Assistants-Search)) and every lab run ([12](12-Experiments-and-Measured-Results)) is a request to someone's server. As agent usage grows, **fetchers** and **agents** become a larger and more *human-like* share, which makes classification harder ([17](17-Detection-Gaps)).

## 15.6 Measurement caveats checklist

1. What is the denominator — requests, bytes, sessions, unique IPs?
2. Is traffic from the vendor's own customers only?
3. How are bots identified — declared user agents, behaviour, ML?
4. Are undeclared or disguised bots counted? (Thales/eWeek notes bots disguising as Chrome.)

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> Why do reports disagree on the bot share?</summary>

Different networks, periods, definitions of "bot", and detection methods (Fastly 49 % in Jan 2026 vs Cloudflare 57.5 %).
</details>

<details><summary><b>Q2.</b> Crawler vs fetcher?</summary>

A crawler reads the web in bulk on its own schedule; a fetcher retrieves a page because a user prompt required it.
</details>

<details><summary><b>Q3.</b> If a site served 10,000 AI crawler requests and received 20 referrals, what is $\rho$?</summary>

$\rho=10000/20=500$.
</details>

**← Prev** [14. Simulation vs Reality](14-Simulation-vs-Real-Infrastructure) · **Next →** [16. Detection, Blocking & Monetisation](16-Detection-Blocking-and-Monetisation)
