# Glossary

| Term | Meaning |
|---|---|
| **Agentic search** | An LLM that plans queries, calls search/fetch tools, reads results and iterates before answering ([7](07-Agentic-Search-Architecture-History)) |
| **BM25** | Probabilistic lexical ranking function ([4.2](04-Retrieval-and-Ranking-Math)) |
| **Crawler vs fetcher** | Bulk scheduled reader vs per-prompt retrieval ([15](15-Bot-Traffic-and-AI-Crawlers)) |
| **Dense retrieval** | Vector-similarity search with learned encoders |
| **Dynamic filtering** | Model-written code filters search results before they reach context ([8](08-How-Major-Assistants-Search)) |
| **Engine success** | Upstream engine answered without block ([13](13-Reliability-and-Failure-Taxonomy)) |
| **Grounding** | Tying model output to retrieved, citable evidence |
| **HTTP 202** | "Accepted"; in this lab an interstitial instead of results |
| **Jaccard similarity** | $|A\cap B|/|A\cup B|$ for repeatability |
| **MCP** | Model Context Protocol connecting models to tools ([7.6](07-Agentic-Search-Architecture-History)) |
| **Metasearch** | Engine that queries others and merges results ([5](05-Metasearch-and-SearXNG)) |
| **Model collapse** | Tail loss from recursive training on synthetic data ([18](18-AI-Generated-Content-and-Information-Ecosystem)) |
| **Pay per crawl** | Charging crawlers per request, via HTTP 402 ([16](16-Detection-Blocking-and-Monetisation)) |
| **Provenance** | Record of where a result came from (source engine, URL) |
| **RAG** | Retrieval-augmented generation ([6](06-Parametric-vs-Retrieved-Knowledge)) |
| **RRF** | Reciprocal Rank Fusion |
| **SearXNG** | Open-source metasearch engine ([5](05-Metasearch-and-SearXNG)) |
| **SERP** | Search engine results page |
| **Stop signal** | CAPTCHA, throttling or denial that ends collection from that source |
| **Web Bot Auth** | Cryptographic agent identification ([16](16-Detection-Blocking-and-Monetisation)) |

**← Back** [Home](Home) · [References](References)
