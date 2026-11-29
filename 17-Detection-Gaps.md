# 17. Detection Gaps — What Is Hard or Impossible to Track

> Detection is a classification problem under adversarial and ambiguous conditions. This page explains, at a conceptual level, why some AI access to web content cannot be reliably identified or blocked. It is an analysis, not an evasion guide.

## 17.1 The core difficulty: intent is not observable

A server sees requests — headers, IPs, timing, TLS fingerprints, behaviour — not *who or what is behind them*, nor *why*. Three actors can send identical-looking traffic:

1. a human reading a page,
2. a human who delegated the task to an agent in their own browser,
3. an automated crawler operating without declaration.

Cases 1 and 2 are often indistinguishable and may both be legitimate; blocking (2) blocks a real user.

## 17.2 Gap catalogue

| Gap | Why it is hard | Evidence / pointer |
|---|---|---|
| **Declared-identity dependence** | User-agent strings and robots.txt rely on honesty | Cloudflare [reported](https://blog.cloudflare.com/perplexity-is-using-stealth-undeclared-crawlers-to-evade-website-no-crawl-directives/) undeclared crawlers changing agents/ASNs; it blocked them with fingerprinting heuristics, showing detection is possible but reactive |
| **User-delegated browsing** | Agent acts inside the person's real browser and session | Agentic browsers and extensions ([10](10-Agentic-Browsing-and-Computer-Use)) |
| **Browser mimicry** | Automation inside mainstream browsers resembles normal clients | Thales reports bots disguising as Chrome ([eWeek](https://www.eweek.com/news/bots-web-traffic-ai-attacks-2025/)) |
| **Shared / residential egress** | IP reputation is weak when addresses are shared with real users; commercial proxy services market this to agent users ([example vendor page](https://dataimpulse.com/blog/proxies-for-agentic-browsers/)) | Network-level blocking has collateral damage |
| **Third-party intermediaries** | Search APIs and caches may serve content without a fresh visit to the origin | [9](09-Search-APIs-for-Agents) |
| **Already-collected data** | Data in open archives like [Common Crawl](https://commoncrawl.org) or past crawls cannot be "un-crawled" | Opt-outs are forward-looking |
| **Use after access** | A request log cannot show whether content later trained a model, fed retrieval, or was summarised | No audit trail at the origin |
| **Low-and-slow distribution** | Small volumes across many identities fall under rate-limit thresholds | Rate limits assume concentration |
| **Local / on-device agents** | The user's machine, not a vendor cloud, makes the request | Looks like a normal user |
| **Human-in-the-loop laundering** | A human triggers or copies results | Intent boundary dissolves |

## 17.3 A base-rate illustration

Let a detector have true-positive rate $\mathrm{TPR}$ and false-positive rate $\mathrm{FPR}$; let the fraction of sessions that are unwanted automation be $\pi$. The probability that a flagged session is truly automated (precision) is

$$\mathrm{Precision}=\frac{\mathrm{TPR}\,\pi}{\mathrm{TPR}\,\pi+\mathrm{FPR}\,(1-\pi)}$$

With $\mathrm{TPR}=0.95$, $\mathrm{FPR}=0.01$, $\pi=0.05$: precision $=0.0475/(0.0475+0.0095)\approx0.83$ — 17 % of blocks hit humans. As agents become more human-like, TPR falls and FPR must rise to compensate, so every point of aggression costs real users. This is why vendors move toward **declared, cryptographic** identity rather than guesswork.

## 17.4 Why perfect blocking is impossible in principle

If an agent's observable behaviour distribution matches a human's, no classifier can beat chance. An adversary who can drive a real browser with human-like timing approaches this limit. Defenders therefore shift from "are you a bot?" to:

- **Who are you?** — verified identity ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)-style signatures),
- **What will you do with it?** — purpose-split policies and licences ([16](16-Detection-Blocking-and-Monetisation)),
- **What does it cost?** — pricing instead of prohibition (402 / pay per crawl).

## 17.5 Implications for agentic search design

- Build agents that **identify themselves** and obey stop signals; it is the only strategy that scales with the emerging trust infrastructure.
- Expect the open web to fragment into *permissioned* (paid/verified) and *unpermissioned* zones.
- Evaluate search agents on *what they could not access*, not only on what they returned ([13](13-Reliability-and-Failure-Taxonomy)).

---

## ❓ Check your understanding

<details><summary><b>Q1.</b> Why can't a server tell an agent-assisted human from a human?</summary>

Both can run in the same real browser session with human-driven timing; the server observes requests, not delegation.
</details>

<details><summary><b>Q2.</b> Compute precision for $\mathrm{TPR}=0.9$, $\mathrm{FPR}=0.02$, $\pi=0.1$.</summary>

$\dfrac{0.09}{0.09+0.018}=0.833$.
</details>

<details><summary><b>Q3.</b> Why do open-data archives limit the effect of opt-outs?</summary>

Past crawls persist and can be reused; opt-outs generally apply to future collection.
</details>

<details><summary><b>Q4.</b> What is the structural alternative to behavioural detection?</summary>

Verified identity plus purpose-based policy and pricing.
</details>

**← Prev** [16. Detection & Monetisation](16-Detection-Blocking-and-Monetisation) · **Next →** [18. AI-Generated Content](18-AI-Generated-Content-and-Information-Ecosystem)
