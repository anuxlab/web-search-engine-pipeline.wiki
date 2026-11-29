# 16. Detection, Blocking & Monetisation

> How the web's infrastructure companies try to identify, restrict, or charge AI systems — with Cloudflare as the best-documented example.

![Bot control](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/diag-bot-control.png)
<sub>Figure 16.1 · Actors and controls in machine access to the web (project diagram).</sub>

## 16.1 The control stack

| Layer | Mechanism | Strength | Limit |
|---|---|---|---|
| Policy declaration | [robots.txt (RFC 9309)](https://www.rfc-editor.org/rfc/rfc9309); [llms.txt](https://llmstxt.org) proposals; IETF [AI Preferences WG](https://datatracker.ietf.org/wg/aipref/about/) | Standard, cheap | Voluntary |
| Identification | Declared user agents, published IP ranges, ASN | Simple | Spoofable |
| Behavioural detection | ML bot scores, TLS/HTTP fingerprints, heuristics | Catches undeclared bots | False positives; arms race |
| Cryptographic identity | [HTTP Message Signatures (RFC 9421)](https://www.rfc-editor.org/rfc/rfc9421); Cloudflare [Web Bot Auth](https://blog.cloudflare.com/tag/bots) to separate verified agents | Unforgeable if adopted | Needs operator opt-in |
| Enforcement | WAF rules, challenges, blocks | Real | Collateral to humans |
| Monetisation | HTTP 402 / [pay per crawl](https://developers.cloudflare.com/changelog/post/2025-12-10-pay-per-crawl-enhancements/index.md) | Price signal | Private beta; adoption |
| Deception | [AI Labyrinth](https://blog.cloudflare.com/tag/ai-bots) — generated decoy pages for misbehaving bots | Wastes crawler resources | Needs confidence in classification |

## 16.2 Cloudflare, step by step (as documented by Cloudflare)

1. **One-click AI bot blocking** (2024) and a bot-management heuristics framework ([blog index](https://blog.cloudflare.com/tag/ai-bots)).
2. **AI Labyrinth** (Mar 2025): uses generative AI decoy content to slow and confuse crawlers ignoring "no crawl" directives ([blog index](https://blog.cloudflare.com/tag/ai-bots)).
3. **Default blocking and pay per crawl** (1 Jul 2025): Cloudflare changed the default to block AI crawlers unless they pay creators, announced with publishers and AI companies ([Cloudflare](https://blog.cloudflare.com/tag/ai-bots); coverage: [CJR](https://www.cjr.org/analysis/cloudflare-blocks-ai-bots-from-scraping-web-content-without-permission.php)).
4. **Perplexity de-listing** (Aug 2025): Cloudflare reported undeclared crawlers that changed user agents and ASNs to evade no-crawl directives, de-listed Perplexity as a verified bot and added heuristics ([Cloudflare](https://blog.cloudflare.com/perplexity-is-using-stealth-undeclared-crawlers-to-evade-website-no-crawl-directives/)). This is Cloudflare's finding and characterisation.
5. **Signed agents / Web Bot Auth** (Aug 2025) and **AI Crawl Control** with customisable HTTP 402 responses ([blog index](https://blog.cloudflare.com/tag/bots)).
6. **Pay per crawl enhancements** (Dec 2025): discovery API, custom pricing, signed payment header, 11 `crawler-error` codes ([changelog](https://developers.cloudflare.com/changelog/post/2025-12-10-pay-per-crawl-enhancements/index.md)).
7. **Purpose-split controls** (2026): the single "block AI bots" switch replaced by separate controls for search, agents and training, plus "Pay Per Use" aimed at charging when content is actually used ([Cloudflare](https://blog.cloudflare.com/agentic-web/)).

Cloudflare's CEO has argued AI companies should pay for access ([Fortune](https://fortune.com/2026/09/18/cloudflare-ceo-matthew-prince-ai-bots-human-web-traffic-pay/)).

## 16.3 Other vendors

Fastly, HUMAN, and Thales/Imperva publish threat reports and offer bot-management products ([Fastly](https://learn.fastly.com/rs/025-XKO-469/images/Fastly-Threat-Insights-Report-26Q1.pdf?version=0), [HUMAN](https://www.humansecurity.com/learn/blog/ai-traffic-growth-2025-key-findings/), [Thales via eWeek](https://www.eweek.com/news/bots-web-traffic-ai-attacks-2025/)); TollBit tracks publisher-side AI visits ([TechRadar](https://www.techradar.com/pro/ai-bot-web-traffic-is-closing-in-on-human-usage-experts-warn)).

## 16.4 Economics: a pricing view

If a crawler fetches $n$ pages at per-request price $p$, payment is $C=n\,p$. A site with marginal serving cost $c$ per request breaks even when $p\ge c$; to internalise lost ad/subscription value $v$ per displaced visit, a rational price lies near $p\ge c+\alpha v$, where $\alpha$ is the fraction of fetches that substitute for a human visit. Publishers' licensing deals so far are mostly bespoke; Cloudflare says 50+ publisher–AI deals since 2023 reach few sites, motivating usage-based schemes ([Cloudflare](https://blog.cloudflare.com/agentic-web/)).

## 16.5 What a polite search client does

- Declare an honest user agent and contact URL.
- Honour robots.txt and per-purpose permissions.
- Pace requests ($\lambda\le1/\delta$).
- Treat 402/403/429/CAPTCHA as stop or slow signals.
- Never rotate identity to evade a block.

This lab follows these principles for its upstream ([22](22-Ethics-Law-and-Compliance)).

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> Why isn't robots.txt enough?</summary>

It is voluntary; the reported cases of undeclared crawling show why edge enforcement and cryptographic identity are being added.
</details>

<details><summary><b>Q2.</b> What does Web Bot Auth add?</summary>

Cryptographic proof of an agent's identity (built on HTTP message signatures), so verified agents can be separated from spoofed user agents.
</details>

<details><summary><b>Q3.</b> Why did Cloudflare split "AI bot" controls by purpose?</summary>

Because "AI bot" no longer says what a bot is doing; search, agent and training traffic deserve different treatment ([Cloudflare](https://blog.cloudflare.com/agentic-web/)).
</details>

<details><summary><b>Q4.</b> What is AI Labyrinth for?</summary>

To waste resources of crawlers that ignore no-crawl directives by feeding them decoy pages.
</details>

**← Prev** [15. Bot Traffic](15-Bot-Traffic-and-AI-Crawlers) · **Next →** [17. Detection Gaps](17-Detection-Gaps)
