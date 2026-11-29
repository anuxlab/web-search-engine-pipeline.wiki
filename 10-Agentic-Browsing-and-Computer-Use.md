# 10. Agentic Browsing & Computer Use

> Search returns links. Browsing agents **operate** the web: they load pages, click, type, log in and complete tasks.

## 10.1 Three shapes of web agents

```mermaid
flowchart TB
    subgraph S1[1 · Hosted search tools]
        A1[Model + server-side search/fetch] --> A2[Text evidence + citations]
    end
    subgraph S2[2 · Browser libraries / MCP]
        B1[LLM decides] --> B2[Playwright / CDP driver] --> B3[DOM snapshot or screenshot]
    end
    subgraph S3[3 · Agentic browsers / extensions]
        C1[User's real browser + AI] --> C2[Acts inside logged-in sessions]
    end
    S1 --> S2 --> S3
```

| Shape | Examples | Trait |
|---|---|---|
| Hosted tools | [OpenAI](https://developers.openai.com/api/docs/guides/tools-web-search), [Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool), [DeepSeek](https://api-docs.deepseek.com/guides/web_tools) | Vendor-side fetch, citations |
| Libraries / servers | [Playwright MCP](https://github.com/microsoft/playwright-mcp), [browser-use](https://github.com/browser-use/browser-use), [Stagehand](https://github.com/browserbase/stagehand), [Skyvern](https://github.com/Skyvern-AI/skyvern), [Browserbase](https://www.browserbase.com) | Developer-controlled loop |
| Agentic browsers / extensions | Consumer products from OpenAI, Perplexity, Anthropic and others | Real user session; product lineup changes fast — check vendor pages |

## 10.2 Perception: DOM vs pixels

- **Accessibility/DOM snapshot** — compact, structured, token-cheap; breaks on canvas or heavy shadow DOM.
- **Screenshot + vision ("computer use")** — general but slower and costlier; see Anthropic's [computer-use tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool).

Snapshot cost model: if a page exposes $n$ interactive elements at $\approx\tau$ tokens each, one observation costs $\approx n\tau$; over $S$ steps the run costs $\approx S\,n\,\tau$ — the reason tool builders compete on snapshot compactness.

## 10.3 Benchmarks

[WebArena](https://arxiv.org/abs/2307.13854) (self-hosted realistic sites), [Mind2Web](https://arxiv.org/abs/2306.06070) (cross-site generalisation), [WebShop](https://arxiv.org/abs/2207.01206) (shopping), [BrowseComp](https://arxiv.org/abs/2504.12516) (hard-to-find facts).

## 10.4 Security: the open web is untrusted input

Pages can contain instructions aimed at the agent. This **indirect prompt injection** is documented in [Greshake et al. 2023](https://arxiv.org/abs/2302.12173) and listed as a leading risk in the [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/). Mitigations: least-privilege tools, domain allow-lists, human confirmation on sensitive actions, separating instructions from data, and logging.

## 10.5 Why this matters for the web ecosystem

A browser agent looks (and is) closer to a human session than a crawler. It blurs the line between *bot* and *user-delegated* traffic — the core detection gap in [17](17-Detection-Gaps).

## 10.6 What this lab does and doesn't cover

None of the above runs in the lab yet; it is **Stage 5, deferred** until search reliability gates pass ([21](21-Roadmap-and-Validation-Gates)). Playwright can run on GitHub-hosted runners, so a *later* browser-agent experiment is feasible within CI limits ([11](11-Simulation-Strategy-on-GitHub-Actions)).

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> What is indirect prompt injection?</summary>

Malicious instructions embedded in content the agent reads (a web page, PDF, email) that the model may follow as if from the user ([Greshake et al.](https://arxiv.org/abs/2302.12173)).
</details>

<details><summary><b>Q2.</b> Why do snapshot-based tools save tokens over screenshots?</summary>

They send a compact structured tree instead of image tokens, and can address elements by reference.
</details>

<details><summary><b>Q3.</b> How does a browser agent complicate bot detection?</summary>

It executes real browser behaviour, often inside a user's own session, so classic "headless script" signals disappear ([17](17-Detection-Gaps)).
</details>

**← Prev** [9. Search APIs](09-Search-APIs-for-Agents) · **Next →** [11. Simulation Strategy](11-Simulation-Strategy-on-GitHub-Actions)
