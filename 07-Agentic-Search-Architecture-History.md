# 7. Agentic Search Architecture History

> From a retriever bolted onto a generator, to models that decide *when*, *what* and *how long* to search — and to multi-agent research systems.

## 7.1 Timeline

```mermaid
flowchart LR
    A["2020<br/>RAG, REALM, DPR"] --> B["2021<br/>WebGPT"]
    B --> C["2022<br/>Internet-augmented LMs<br/>ReAct, WebShop"]
    C --> D["2023<br/>Toolformer, Mind2Web<br/>WebArena, Self-RAG"]
    D --> E["2024<br/>Function calling,<br/>MCP (Nov)"]
    E --> F["2025<br/>Deep Research products,<br/>BrowseComp, Search-R1,<br/>multi-agent research"]
    F --> G["2026<br/>Server-side search tools,<br/>dynamic filtering, agentic browsers,<br/>pay-per-crawl"]
```

## 7.2 Milestones

| Year | Work | Contribution |
|---|---|---|
| 2020 | [RAG](https://arxiv.org/abs/2005.11401), [REALM](https://arxiv.org/abs/2002.08909), [DPR](https://arxiv.org/abs/2004.04906) | Neural retrieval feeding generation |
| 2021 | [WebGPT](https://arxiv.org/abs/2112.09332) | Text-based browsing, human feedback, answers with references |
| 2022 | [Lazaridou et al.](https://arxiv.org/abs/2203.05115) | Few-shot use of live search results |
| 2022 | [ReAct](https://arxiv.org/abs/2210.03629) | Interleave reasoning traces and actions (e.g. search, lookup) |
| 2022 | [WebShop](https://arxiv.org/abs/2207.01206) | Simulated e-commerce environment for web agents |
| 2023 | [Toolformer](https://arxiv.org/abs/2302.04761) | Self-supervised learning of when to call APIs, incl. search |
| 2023 | [Mind2Web](https://arxiv.org/abs/2306.06070), [WebArena](https://arxiv.org/abs/2307.13854) | Generalist web-agent benchmarks / realistic environments |
| 2023 | [Self-RAG](https://arxiv.org/abs/2310.11511) | Model learns to retrieve on demand and critique its own retrievals |
| 2024 | [Model Context Protocol](https://www.anthropic.com/news/model-context-protocol) | Open protocol connecting assistants to tools and data |
| 2025 | [OpenAI Deep Research](https://openai.com/index/introducing-deep-research/) | Long-horizon research agent browsing many sources |
| 2025 | [Anthropic multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system) | Orchestrator–worker agents searching in parallel |
| 2025 | [BrowseComp](https://arxiv.org/abs/2504.12516) | Benchmark of hard-to-find facts for browsing agents |
| 2025 | [Search-R1](https://arxiv.org/abs/2503.09516) | Reinforcement learning to interleave reasoning and live search |

## 7.3 The canonical loop

![Agent loop](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/diag-agent-loop.png)
<sub>Figure 7.1 · Search-agent loop (project diagram; pattern from [ReAct](https://arxiv.org/abs/2210.03629)).</sub>

In ReAct form, at step $t$ the policy $\pi_\theta$ emits a thought $\tau_t$ and action $a_t$ given history $h_t$, the environment returns observation $o_t$:

$$ (\tau_t,a_t)\sim\pi_\theta(\cdot\mid h_t),\qquad o_t=\mathrm{Env}(a_t),\qquad h_{t+1}=h_t\oplus(\tau_t,a_t,o_t)$$

Actions include `search(q)`, `open(url)`, `find(pattern)` and `answer(...)`. DeepSeek's documentation lists exactly these primitives for its deep-thinking search (search, open page, find in page) ([docs](https://api-docs.deepseek.com/guides/web_tools)); OpenAI documents the same action types for deep research on [Azure](https://learn.microsoft.com/en-za/azure/foundry/openai/how-to/web-search).

## 7.4 Learning when and how to search

**Supervised / prompted:** ReAct, Toolformer. **Preference-trained:** WebGPT. **Self-reflective:** Self-RAG's reflection tokens. **Reinforcement learning:** Search-R1 trains the model with outcome rewards where retrieved tokens are masked from the loss; the objective has the general form

$$\max_{\theta}\ \mathbb{E}_{x\sim\mathcal D,\ y\sim\pi_\theta(\cdot\mid x;\ \mathcal R)}\big[r(x,y)\big]-\beta\,\mathrm{KL}\big(\pi_\theta\,\Vert\,\pi_{\mathrm{ref}}\big)$$

with $\mathcal R$ the search engine in the loop ([Jin et al., 2025](https://arxiv.org/abs/2503.09516)).

## 7.5 Multi-agent research systems

Anthropic describes a lead agent that plans and spawns sub-agents to search in parallel, then synthesises findings ([engineering post](https://www.anthropic.com/engineering/built-multi-agent-research-system)). Parallelism trades tokens for breadth; the cost is coordination and verification.

## 7.6 Protocols and tool plumbing

[MCP](https://modelcontextprotocol.io) standardises how a model host discovers and calls tools (search, fetch, browser). This is why browser and search tools are now interchangeable "servers" ([10](10-Agentic-Browsing-and-Computer-Use)).

## 7.7 Evaluating search agents

[BrowseComp](https://arxiv.org/abs/2504.12516) targets facts that are hard to find but easy to verify. [WebArena](https://arxiv.org/abs/2307.13854) and [Mind2Web](https://arxiv.org/abs/2306.06070) test action-taking on websites. Vendor benchmark tables are self-reported — compare with care.

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> What problem does ReAct solve that plain chain-of-thought doesn't?</summary>

Plain reasoning can't touch the world; ReAct interleaves reasoning with actions so the model can fetch evidence and update its plan.
</details>

<details><summary><b>Q2.</b> How does Toolformer differ from ReAct?</summary>

Toolformer fine-tunes a model, using self-supervision, to insert API calls where they reduce loss; ReAct is primarily a prompting pattern.
</details>

<details><summary><b>Q3.</b> Why mask retrieved tokens in Search-R1-style RL?</summary>

Retrieved text is environment output, not model-generated; optimising likelihood of it would train the model to "imitate" web text instead of to decide actions.
</details>

<details><summary><b>Q4.</b> What does MCP change architecturally?</summary>

It decouples the model host from tool implementations through a common protocol, so search, fetch and browser tools can be swapped without custom glue.
</details>

**← Prev** [6. Parametric vs Retrieved](06-Parametric-vs-Retrieved-Knowledge) · **Next →** [8. How Major Assistants Search](08-How-Major-Assistants-Search)
