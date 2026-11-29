# 18. AI-Generated Content & the Information Ecosystem

> Agents read the web; the web increasingly contains what agents (and people using assistants) write. This closes a feedback loop with consequences for quality, economics and trust.

## 18.1 The loop

```mermaid
flowchart LR
    W[Web content] --> I[Search indexes & crawls]
    I --> A[Assistants / agents]
    A --> U[Users get direct answers]
    U --> G[AI-assisted content creation]
    G --> W
    A -. fewer visits .-> P[Publishers: lower referral revenue]
    P -. less/ paywalled content .-> W
```

## 18.2 Four effects

### (a) Quality feedback — model collapse
[Shumailov et al., *Nature* 2024](https://www.nature.com/articles/s41586-024-07566-y) show that training recursively on model-generated data causes models to lose tails of the original distribution ("model collapse"). Retrieval creates a parallel risk: if search results and cited pages are increasingly synthetic, agents ground answers on earlier model output. A toy model: with synthetic share $\alpha$ of the corpus and per-generation fidelity $f<1$ on tail content, tail coverage after $g$ generations $\approx (1-\alpha+\alpha f)^g$, which decays geometrically unless fresh human data is mixed in.

### (b) Economic feedback — fewer clicks
Cloudflare reports AI consumes far more than it refers ([Cloudflare](https://blog.cloudflare.com/tag/bots)) and some categories lost up to 40 % of human traffic in under a year ([Cloudflare](https://blog.cloudflare.com/agentic-web/)); TollBit's AI-to-human visit ratio rose from about 1:200 to 1:31 in 2025 ([TechRadar](https://www.techradar.com/pro/ai-bot-web-traffic-is-closing-in-on-human-usage-experts-warn)). Lower referral revenue weakens the incentive to publish original work, while publishers respond with blocks, licences and pay-per-crawl ([16](16-Detection-Blocking-and-Monetisation); [CJR](https://www.cjr.org/analysis/cloudflare-blocks-ai-bots-from-scraping-web-content-without-permission.php)).

### (c) Trust feedback — provenance
Citations in assistants ([Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool), [DeepSeek](https://api-docs.deepseek.com/guides/web_tools)) make answers checkable *if* sources are real and original. Provenance and labelling efforts include the [C2PA standard](https://c2pa.org) for content credentials and statistical text watermarking such as [Kirchenbauer et al. 2023](https://arxiv.org/abs/2301.10226). Regulators and platforms are adding labelling duties; DeepSeek's API announcement, for example, states developers remain responsible for AI-generated content labelling ([DeepSeek](https://api-docs.deepseek.com/news/news261113)).

### (d) Access feedback — a permissioned web
As publishers block or charge, retrieval agents see a skewed sample: open, free, often lower-quality or SEO-driven pages are over-represented. This **retrieval selection bias** can be written as: observed corpus $\mathcal C_{obs}=\{d\in\mathcal C: \text{access}(d)=1\}$; if access correlates with quality $Q$, then $\mathbb E[Q\mid d\in\mathcal C_{obs}]<\mathbb E[Q]$.

## 18.3 Widespread AI assistance: net effects

| Positive | Risk |
|---|---|
| Lower barrier to find and synthesise information | Homogenised answers, shrinking diversity of sources |
| Faster drafting and translation | Volume of low-effort synthetic pages |
| Accessibility gains | Hallucinated or unattributed claims if retrieval fails |
| New search tools (agents) | Erosion of the traffic-for-content bargain |

## 18.4 Implications for search-agent research

- Measure **source diversity** and **originality** of cited pages, not just answer accuracy.
- Track **synthetic-content prevalence** in results over time (a longitudinal study the lab could run cheaply).
- Prefer evidence with **provenance** (C2PA, signed, primary documents).
- Study **negative evidence**: what an agent could not reach.

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> What is model collapse?</summary>

Progressive loss of the original data distribution's tails when models are repeatedly trained on model-generated data ([Nature 2024](https://www.nature.com/articles/s41586-024-07566-y)).
</details>

<details><summary><b>Q2.</b> How can retrieval, not training, replicate that risk?</summary>

Agents ground answers on pages that are themselves model-generated, re-amplifying earlier errors and flattening diversity.
</details>

<details><summary><b>Q3.</b> With $\alpha=0.3$, $f=0.8$, what is tail coverage after 3 generations in the toy model?</summary>

$(1-0.3+0.3\cdot0.8)^3=0.94^3\approx0.83$.
</details>

<details><summary><b>Q4.</b> Why does reduced click-through threaten the web's content supply?</summary>

Publishers lose referral revenue, lowering the incentive to produce and keep content open.
</details>

**← Prev** [17. Detection Gaps](17-Detection-Gaps) · **Next →** [19. Industry Adoption](19-Industry-Adoption-and-Use-Cases)
