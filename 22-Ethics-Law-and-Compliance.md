# 22. Ethics, Law & Compliance

> Not legal advice. A practical checklist for running collection experiments responsibly. Laws and provider terms differ by jurisdiction and change; verify before scaling.

## 22.1 Principles used in this project

1. **Respect stop signals.** CAPTCHA, 402, 403 and 429 are boundaries, not obstacles ([13](13-Reliability-and-Failure-Taxonomy)).
2. **No evasion.** No CAPTCHA solving, identity rotation, or access-control circumvention.
3. **Minimal necessary load.** Paced requests, small targets, caching, no repeated identical queries.
4. **Honour declared preferences.** robots.txt ([RFC 9309](https://www.rfc-editor.org/rfc/rfc9309)) and emerging purpose-based signals ([IETF AI preferences](https://datatracker.ietf.org/wg/aipref/about/)).
5. **Terms first.** Review each provider's terms and quotas before adding it (Stage 4).
6. **Honest reporting.** Separate observed facts from assumptions; report failures.

## 22.2 Issues to consider

| Topic | Consideration |
|---|---|
| Terms of service | Automated access to a search engine may be restricted; the lab's experiments "do not validate permission for bulk scraping" |
| Copyright and licensing | Collecting URLs is different from copying content; publishers increasingly license content ([Cloudflare](https://blog.cloudflare.com/agentic-web/)) |
| Privacy | Queries and results may contain personal data; avoid storing more than needed |
| Fair use of infrastructure | CI runners are shared resources; follow [GitHub's policies](https://docs.github.com/en/actions) |
| Security | Treat retrieved content as untrusted input ([10.4](10-Agentic-Browsing-and-Computer-Use)) |
| Transparency | Declare agents; cite sources; label AI-generated outputs where required ([DeepSeek notice](https://api-docs.deepseek.com/news/news261113)) |

## 22.3 Contribution rules for this wiki

- Every external claim gets a clickable inline link; every link goes into [References](References).
- Mark claims as **measured**, **reported** or **design**.
- Prefer primary sources (papers, standards, vendor docs); label vendor-authored comparisons.
- Never contribute circumvention techniques.

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> What should an agent do on seeing a CAPTCHA?</summary>

Stop that source, log the event with the stop reason, preserve earlier results, and report the gap.
</details>

<details><summary><b>Q2.</b> Is robots.txt a legal permission document?</summary>

It is a technical convention ([RFC 9309](https://www.rfc-editor.org/rfc/rfc9309)); legal effect depends on jurisdiction and context — seek legal advice.
</details>

**← Prev** [21. Roadmap](21-Roadmap-and-Validation-Gates) · **Next →** [Glossary](Glossary)
