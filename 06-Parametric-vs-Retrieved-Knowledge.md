# 6. Parametric vs Retrieved Knowledge

> What a model "knows" lives in two places: its **weights** (parametric memory) and whatever it can **look up** at inference time (non-parametric memory). Web search is the largest lookup source available.

![RAG vs parametric](https://raw.githubusercontent.com/wiki/anuxlab/web-search-engine-pipeline/images/diag-rag-vs-parametric.png)
<sub>Figure 6.1 · Parametric-only answering vs retrieval-augmented answering (project diagram).</sub>

## 6.1 Two kinds of memory

[Lewis et al. (2020)](https://arxiv.org/abs/2005.11401) frame retrieval-augmented generation (RAG) as combining a parametric seq2seq model with a **non-parametric memory** — a dense index of Wikipedia — accessed by a neural retriever. Earlier and parallel work includes [REALM](https://arxiv.org/abs/2002.08909), [RETRO](https://arxiv.org/abs/2112.04426) and [Atlas](https://arxiv.org/abs/2208.03299). A broad survey: [Gao et al., 2023](https://arxiv.org/abs/2312.10997).

The RAG-sequence formulation marginalises over retrieved documents $z$:

$$p(y\mid x)\approx\sum_{z\in\text{top-}k\,(p_\eta(\cdot\mid x))}p_\eta(z\mid x)\,\prod_{i=1}^{N}p_\theta(y_i\mid x,z,y_{1:i-1})$$

where $p_\eta$ is the retriever and $p_\theta$ the generator.

## 6.2 Internet-augmented models

[Lazaridou et al. (2022)](https://arxiv.org/abs/2203.05115) showed that conditioning a language model on live Google Search results improves factuality on time-sensitive questions. [WebGPT](https://arxiv.org/abs/2112.09332) (Nakano et al., 2021) trained a model to browse text-based web pages and return answers **with references**.

## 6.2.1 Edge of search over weights

| Dimension | Parametric weights | Live search / retrieval |
|---|---|---|
| Freshness | Frozen at training cutoff | Current at query time |
| Update cost | Retrain / fine-tune | Change the corpus or query a live index |
| Attribution | Opaque | Citable URLs ([vendor docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) return cited sources) |
| Long-tail facts | Often wrong or forgotten | Retrievable if indexed |
| Latency / cost | Fast, cheap per token | Extra round-trips, tool fees, tokens for context |
| Failure mode | Hallucination | Bad retrieval, poisoned pages, blocked access |
| Privacy | Training-data memorisation | Query leaves the trust boundary |
| Security | Training poisoning | Prompt injection through retrieved content |

Neither dominates: weights give fluent reasoning and common knowledge cheaply; retrieval supplies *fresh, long-tail, citable* evidence. Production assistants route between them — vendors say the model **decides** when to search ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool), [OpenAI](https://developers.openai.com/api/docs/guides/tools-web-search), [DeepSeek](https://api-docs.deepseek.com/guides/web_tools)).

## 6.3 A simple cost model

Let $p$ be the probability the parametric answer is correct, $q$ the probability a retrieval-grounded answer is correct, $c_s$ the extra cost of a search round and $L$ the loss from a wrong answer. Searching is worthwhile when

$$(q-p)\,L > c_s$$

For stable facts $p\approx q$ (do not search); for post-cutoff facts $p\approx 0$ (search). This is a framing of what vendors call "steerable triggering".

## 6.4 Where retrieval hurts

- **Poisoned or low-quality sources** → confident wrong answers.
- **Context flooding:** more snippets ≠ better answers; Anthropic's newer tool can [run code to filter results before they reach the context window](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) ("dynamic filtering").
- **Access barriers:** blocked fetches mean silent evidence gaps ([15–17](15-Bot-Traffic-and-AI-Crawlers)).

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> Why is retrieved evidence easier to audit than weights?</summary>

Because answers can carry the URLs and text spans they used; parametric knowledge has no addressable source.
</details>

<details><summary><b>Q2.</b> When is $(q-p)L > c_s$ false for a user question?</summary>

When the question is stable and well-known ($q-p\approx0$) or the cost of being wrong is tiny; then search adds latency without benefit.
</details>

<details><summary><b>Q3.</b> Name two risks specific to retrieval-time knowledge.</summary>

Prompt injection through fetched pages and evidence gaps caused by blocked access or upstream challenges.
</details>

**← Prev** [5. Metasearch](05-Metasearch-and-SearXNG) · **Next →** [7. Agentic Architecture History](07-Agentic-Search-Architecture-History)
