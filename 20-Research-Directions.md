# 20. Research Directions

> Open problems at the junction of search, agents, infrastructure and the web economy. Each is framed so a small lab can start on it. These are **proposals**, not results.

## 20.1 Map of directions

```mermaid
mindmap
  root((Agentic web search research))
    Retrieval
      Hybrid lexical + dense
      Learning when to search
      Query planning & decomposition
    Reliability
      Status truth & stop signals
      Repeatability metrics
      Fault injection
    Evaluation
      Browsing benchmarks
      Negative evidence
      Source diversity
    Security
      Prompt injection
      Agent least privilege
    Web economics
      Verified identity
      Pay per use
      Licensing signals
    Provenance
      Content credentials
      Watermarks
    Systems
      Caching & dedup
      Token-efficient observations
```

## 20.2 Directions in detail

### R1 · Learning *when* and *how much* to search
Models decide when to search ([8](08-How-Major-Assistants-Search)); RL work like [Search-R1](https://arxiv.org/abs/2503.09516) and [Self-RAG](https://arxiv.org/abs/2310.11511) trains this. Open: calibrated search triggers under cost $c_s$ ([6.3](06-Parametric-vs-Retrieved-Knowledge)); budget-aware stopping rules.

### R2 · Evaluation beyond accuracy
[BrowseComp](https://arxiv.org/abs/2504.12516) measures finding hard facts. Add: *coverage of negative evidence* ("what I couldn't access"), source diversity, originality, citation faithfulness, and cost per correct answer.

### R3 · Search under access control
How should agents behave when 30 % of relevant sources are blocked or paid? Study agent performance as a function of access rate $a$: $\text{Acc}(a)$ and selection bias in [18.2(d)](18-AI-Generated-Content-and-Information-Ecosystem).

### R4 · Verified-agent protocols
Adoption dynamics and failure modes of signature-based identity ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421), [Cloudflare Web Bot Auth](https://blog.cloudflare.com/tag/bots)); interoperability with the IETF [AI preferences work](https://datatracker.ietf.org/wg/aipref/about/).

### R5 · Pricing and market design
Pay per crawl / pay per use ([16](16-Detection-Blocking-and-Monetisation)): optimal price discovery, publisher heterogeneity, avoiding gatekeeping by a few intermediaries.

### R6 · Robust browsing agents
Defences against indirect prompt injection ([Greshake et al.](https://arxiv.org/abs/2302.12173), [OWASP](https://genai.owasp.org/llm-top-10/)): provenance-tagged context, capability scoping, sandboxed tools.

### R7 · Token-efficient observation
Compact page representations, learned filters, and code-based filtering (cf. Claude's [dynamic filtering](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)). Objective: minimise tokens subject to accuracy:

$$\min_{\phi}\ \mathbb E[\,|\phi(d)|\,]\ \ \text{s.t.}\ \ \mathrm{Acc}(\text{answer}\mid\phi(d))\ge\mathrm{Acc}(\text{answer}\mid d)-\epsilon$$

### R8 · Longitudinal study of the synthetic web
Track share of likely-synthetic pages in results for fixed queries over months; relate to model-collapse risk ([Nature 2024](https://www.nature.com/articles/s41586-024-07566-y)).

### R9 · Reliability science for search tools
Repeatability ($J$), drift, depth limits, backoff policy, checkpoint/resume — the lab's Stage 1–2 ([21](21-Roadmap-and-Validation-Gates)).

### R10 · Federated / independent indexes
Reducing single-supplier risk ([9.2](09-Search-APIs-for-Agents)); open indexes (e.g. [Common Crawl](https://commoncrawl.org)) plus local BM25/dense retrieval for permitted corpora.

## 20.3 How AI advances could reshape the ecosystem

| Advance | Possible effect | Open question |
|---|---|---|
| Better long-context & tool use | Agents read more per step | Do filters still matter? |
| Cheaper inference | More automated queries | Load on origins, pricing |
| On-device agents | Traffic from user machines | Identity and policy |
| Standardised protocols ([MCP](https://modelcontextprotocol.io)) | Interchangeable search/browse tools | Security of tool ecosystems |
| Machine-readable licensing | Programmatic permission | Compliance verification |

## 20.4 Starter experiments in this lab

1. Repeatability: 3 repeats × 20 pages; compute Jaccard.
2. Fault-injection harness with a mock SearXNG.
3. Local BM25 vs dense over a permitted corpus; compare nDCG.
4. Longitudinal SERP snapshots for 10 fixed queries (respecting terms and rate limits).

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> Which direction deals with agents when content is paywalled or blocked?</summary>

R3, search under access control (plus R5 economics).
</details>

<details><summary><b>Q2.</b> Why track "negative evidence"?</summary>

An agent that cannot say what it could not access may present gaps as absence.
</details>

<details><summary><b>Q3.</b> What does R7 optimise?</summary>

Tokens consumed, subject to answer accuracy staying within $\epsilon$ of the unfiltered baseline.
</details>

**← Prev** [19. Industry](19-Industry-Adoption-and-Use-Cases) · **Next →** [21. Roadmap & Validation Gates](21-Roadmap-and-Validation-Gates)
