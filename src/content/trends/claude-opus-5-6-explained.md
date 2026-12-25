---
title: "Claude Opus 5.6 Explained: What's New, Pricing, Sonnet 5.6, and the New Safeguards"
description: "Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on December 21, 2026, at the same prices as the 5.5 models. Here's what changed, what the benchmarks do and don't show, the API breaking changes, the new safety classifiers, and what to do now."
pubDate: 2026-12-25
tags: ["AI Trends", "Claude", "Anthropic", "AI Models"]
mainKeyword: "Claude Opus 5.6"
draft: false
---

**TL;DR:** On December 21, 2026, Anthropic released **Claude Opus 5.6** and **Claude Sonnet 5.6**. Prices didn't move: Opus 5.6 is **$4 input / $20 output** per million tokens and Sonnet 5.6 is **$2 / $10**, the same as Opus 5.5 and Sonnet 5.5. Both have a 1M-token context window and 128K max output. Anthropic says Opus 5.6 reads sources more carefully, checks its own work more, and is much better at visual and spatial work (charts, dense documents, front-end pages, 3D models). Sonnet 5.6 is now the **default model on the free Claude plan**. Developers should read the fine print before switching: thinking is always on, structured outputs no longer guarantee a schema match, and some settings (prefill, forced tool use, sampling parameters) can now return errors. Anthropic also added new safety classifiers that send a small share of requests in biology, cybersecurity, cryptography and LLM pretraining research back to the 5.5 models. Eligible paid Claude plans get up to 2x usage limits until January 3.

## A Quick Note on How This Was Put Together

This is a research explainer, not a hands-on test. We haven't run our own benchmarks on these models. Facts come from Anthropic's official pages, all checked December 25, 2026: the [launch announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (December 21), the [Claude changelog entry](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6), the [Opus 5.6 model page](https://platform.claude.com/docs/en/models/opus-5-6/overview), the [models overview](https://platform.claude.com/docs/en/models/overview) and the [pricing page](https://platform.claude.com/docs/en/about-claude/pricing). All benchmark scores below are Anthropic's own published numbers, not independent results.

## What It Is

Opus is Anthropic's top model tier and Sonnet is its mid-tier workhorse. The 5.6 releases are point upgrades to the 5.5 models from September (we covered those in our [Opus 5.5 vs GPT-6 comparison](/trends/claude-opus-5-5-vs-gpt-6/) and [Sonnet 5.5 vs GPT-6.1 Sol comparison](/trends/claude-sonnet-5-5-vs-gpt-6-1-sol/)), not a new model family.

| Item | Claude Opus 5.6 | Claude Sonnet 5.6 |
|---|---|---|
| Released | December 21, 2026 | December 21, 2026 |
| API model ID | `claude-opus-5-6` | `claude-sonnet-5-6` |
| Input / output (per 1M tokens) | $4 / $20 | $2 / $10 |
| Cache read (per 1M tokens) | $0.20 | $0.10 |
| Context window / max output | 1M / 128K | 1M / 128K |
| Knowledge cutoff | October 2026 | October 2026 |
| In the Claude apps | All paid plans | Paid plans, and the free plan's default |

Per Anthropic's pricing page, the full 1M-token window is billed at the standard rate (no long-context surcharge), and the Batch API is 50% off. One thing to keep in mind if you're comparing costs with older models: Anthropic notes that Claude 4.7 and later use a tokenizer that produces about 30% more tokens for the same text, and both 5.6 models use it.

The models are available in the Claude apps and Claude Code, on the Claude API, and on Amazon Bedrock, Google Cloud and Microsoft Foundry, per Anthropic. On Foundry, Opus 5.6 requires the "Hosted on Anthropic" option.

## What Changed

### Opus 5.6: deeper reading, better with visuals

Anthropic describes Opus 5.6 as a model that can work for hours with little steering on big jobs, such as auditing a large codebase or tracing an outage to its root cause. The visual side is the bigger story in the announcement: better handling of dense charts and documents, front-end web work, simulations and 3D models. It can also make images and videos by writing code, which is different from being a trained image model like Google's [Nano Banana 3](/trends/nano-banana-3-explained/).

Alongside it, Anthropic launched **Claude 3D Builds**, a new artifact type for creating and refining 3D models from instructions and exporting them for building or 3D printing. Both new models also power Claude Duet, Anthropic's proactive agent.

There's also an **Opus 5.6 fast mode**: up to 2.5x faster output at $8 / $40 per million tokens. The announcement said it was available on Google Cloud first, with the native Claude Platform "coming soon," so check availability on your platform before planning around it.

### Sonnet 5.6: the bigger jump

Anthropic says Sonnet 5.6 is "greatly improved" over Sonnet 5.5 and more dependable on high-volume work like fixing bugs, drafting reports and filling in forms. Two of its own examples: in an audit of 540 pages, Sonnet 5.6 found 94% of planted errors, compared with 65% for Sonnet 5.5, and it fixed 34% more design bugs than its predecessor.

### Benchmarks, with the usual caveat

From Anthropic's comparison table (its own runs and reported scores):

| Benchmark | Opus 5.6 | Sonnet 5.6 | GPT-6.3 Astra | Gemini 4 Neon |
|---|---|---|---|---|
| FrontierCode 2.0 Main | 57.6% | 52.1% | 44.1% | 46.2% |
| Terminal-Bench 4.1 | 73.0% | 67.9% | 67.3% | 65.2% |
| AutomationBench 1.5 | 63.0% | 50.0% | 45.0% | 71.0% |
| AA Intelligence Index v5.1 | 65 | 59 | 61 | 59 |

The table isn't a clean sweep: Gemini 4 Neon leads on AutomationBench. The more telling numbers may be the jumps at default effort: Anthropic says Opus 5.6 scores 56% on FrontierCode 2.0 at Medium effort versus 31% for Opus 5.5, and Sonnet 5.6 scores 47% versus 15% for Sonnet 5.5. As always, these are vendor benchmarks. Independent results usually follow within a few weeks, and your own workload is the test that matters.

### API changes developers will notice

Per the changelog and the model page:

- **Thinking is always on.** Depth is set with the effort parameter (default `medium`). Requests that try to turn thinking off return an error.
- **Structured outputs no longer guarantee a schema match.** If your code assumes valid JSON every time, add validation and a retry.
- **Some settings can return a 400 error,** including prefill, forced tool use and sampling parameters. Editing earlier turns while sending thinking blocks back can also fail.
- **Thinking summaries no longer stream.**
- **Data retention:** Opus 5.6 requires 30-day data retention unless your organization is eligible for zero data retention. On the Claude API, a request that doesn't meet this returns a 400 error.

Anthropic's migration advice for Sonnet 5.5 users who ran without thinking: set effort to Low and raise `max_tokens`.

### New safety classifiers

Anthropic says Opus 5.6 meets its CB-2 biology threshold without safeguards and that its public release was delayed to strengthen protections. Both models now run classifiers for biology, cybersecurity, cryptography and advanced mathematics (most research on cryptography, number theory, complexity theory and quantum algorithms), harmful images and, for Opus 5.6 only, LLM pretraining research. Most blocked requests are rerouted to the previous model (Opus 5.6 to Opus 5.5, Sonnet 5.6 to Sonnet 5.5) rather than refused outright; blocked images are the exception and aren't rerouted. Anthropic estimates trigger rates under 0.5% for cyber and biology and under 0.1% for the rest. Security professionals who hit false positives can apply to Anthropic's Cyber Verification Program, which Anthropic says now has a simpler Defense Access tier.

## Who It Matters For

**Free Claude users.** You're now on Sonnet 5.6 by default, a real upgrade at no cost.

**Paid subscribers.** From December 21 until January 3 (4 p.m. PT), eligible Pro, Max, Ultra, Team and seat-based Enterprise plans get up to 2x usage. Anthropic says accounts (or organizations, for Team and Enterprise) created before December 21 at 10 a.m. PT get it automatically. A one-time banked limit reset was only usable through December 24 (11:59 p.m. PT), so it has already expired.

**Enterprise admins.** Both models are **off by default** on Enterprise. An owner can turn them on under Organization settings > Models. On January 5, Enterprise access and defaults update based on current settings unless an owner opts out first, so check now.

**Developers on the API.** Same price, better scores, but not a pure drop-in swap because of the breaking changes above. Our [LLM API cost calculator](/tools/llm-api-cost-calculator/) still lists the 5.5 models; since prices are identical, those estimates apply to 5.6 as well.

**Researchers in biology, security, cryptography or ML training.** You're the group most likely to see requests quietly answered by the older model. If quality drops on that kind of work, rerouting is a likely reason.

## What to Do Now

1. **Try it on one real task.** In the Claude apps, pick the hardest document or chart you deal with this week and compare against what you used before.
2. **Developers: test in a branch first.** Switch to `claude-opus-5-6` or `claude-sonnet-5-6`, remove prefill and sampling parameters, add JSON validation, and set effort deliberately instead of relying on the default.
3. **Enterprise owners:** decide before January 5 whether to enable the 5.6 models or opt out of the automatic update.
4. **Heavy users:** if you're eligible for the 2x promotion, schedule your biggest jobs before January 3.

## FAQ

**When was Claude Opus 5.6 released?**
December 21, 2026, together with Claude Sonnet 5.6.

**How much does Claude Opus 5.6 cost?**
$4 per million input tokens and $20 per million output tokens on the Claude API, the same as Opus 5.5. Fast mode is $8 / $40.

**Is Claude Sonnet 5.6 free?**
Yes, in the Claude apps it's the default model on the free plan, with free-plan usage limits. In the API it costs $2 / $10 per million tokens.

**What's the context window of Opus 5.6?**
1 million tokens, with up to 128K output tokens, per Anthropic's model page.

**Can I turn off thinking in Opus 5.6?**
No. Thinking is always on; you control how much with the effort setting.

**Why did Claude answer with Opus 5.5 instead of Opus 5.6?**
Likely a safety classifier. Anthropic says most flagged requests in biology, cybersecurity, cryptography and pretraining research are rerouted to the previous model.

## Final Thoughts

Opus 5.6 and Sonnet 5.6 are a "same price, more model" release, with the biggest gains on visual work and in Sonnet's reliability on everyday tasks. The trade-offs are on the developer side, with stricter API behavior, and for a small set of research topics now routed to older models. For the competing flagship lines, see our [GPT-6 Astra explainer](/trends/gpt-6-astra-explained/) and our [Gemini 4 Argon explainer](/trends/gemini-4-argon-explained/).

Sources: [Anthropic: Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) (Dec 21, 2026), [Claude changelog: Claude Opus 5.6 and Claude Sonnet 5.6](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) (Dec 21, 2026), [Claude Platform Docs: Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/overview), [Claude Platform Docs: Models overview](https://platform.claude.com/docs/en/models/overview), [Claude Platform Docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing). All checked December 25, 2026.
