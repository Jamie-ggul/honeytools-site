---
title: "Gemini 4 Argon Explained: Release Date, Pricing, Benchmarks, and Who Can Actually Use It"
description: "Google's new flagship model claims the benchmark lead over OpenAI and Anthropic, and since October 13 it's open to developers and subscribers. Here's what Gemini 4 Argon is, what it costs, and how much to trust the numbers."
pubDate: 2026-10-03
updatedDate: 2026-12-01
tags: ["AI Trends", "Google", "Gemini", "AI Models"]
mainKeyword: "Gemini 4 Argon"
draft: false
---

**Update, December 1, 2026:** Argon's introductory pricing has ended. Since December 1, Gemini 4 Argon (and Gemini 4 Carbon) cost $4 per million input tokens and $20 per million output tokens, with cached input at $0.20, per the date-based prices on Google's pricing page. We've updated the tables and FAQ below.

**Update, November 24, 2026:** Argon now has siblings. Google added **Gemini 4 Hydrogen** (November 12), a faster, cheaper everyday model at $1.50 / $7.50 per million tokens, and **Gemini 4 Neon** (November 18), which sits between Hydrogen and the top-end Gemini 4 Carbon at $3 / $15. Argon's own price doubled on December 1. See the section below.

**Update, October 16, 2026:** This post originally covered Argon's September 30 launch, when access was limited to vetted cybersecurity defenders. On October 13, Google began rolling Argon out more broadly, so we've rewritten the sections on availability and pricing. The benchmark figures are unchanged and still vendor-reported.

**TL;DR:** Google unveiled Gemini 4 Argon on September 30, 2026, its first new flagship Gemini model since Gemini 3 in November 2025. Google says it leads or ties for first on 13 of the 18 benchmarks it disclosed, ahead of OpenAI's GPT-6 Astra and Anthropic's Claude Opus 5.5. After a limited first release, Google opened it up on October 13: developers can use it through the Gemini API and Google AI Studio (model ID `gemini-4-argon`), and Google AI Pro and Ultra subscribers can pick it in the Gemini app. API pricing is $2 per million input tokens and $10 per million output tokens through November 30, rising to $4 and $20 on December 1. The benchmark figures are vendor-reported and haven't been independently verified.

## A Quick Note on How This Was Put Together

This is a research roundup, not a hands-on test; we haven't run Argon ourselves. The launch details come from reporting by VentureBeat, DataCamp, and Yahoo Finance on the September 30 announcement, and the availability and pricing updates come from Google's own October 13 blog posts and its Gemini API pricing page. Every benchmark number here is Google-reported unless stated otherwise, so treat the comparisons as claims to verify rather than settled results.

## What Google Announced

Argon is the next generation of Google's Gemini line, and the first flagship release in about ten months. In that time, OpenAI and Anthropic each shipped major models, which we covered in our [GPT-6 Astra explainer](/trends/gpt-6-astra-explained/) and our [Claude Opus 5.5 vs GPT-6 comparison](/trends/claude-opus-5-5-vs-gpt-6/). Argon is Google's answer, and the framing in coverage is that Google is trying to retake the benchmark lead.

Headline capabilities from the announcement:

- **Very long runs:** Launch coverage described up to 1 million output tokens in a single run, up from 64,000 previously. Google's API documentation lists a combined input-and-output limit of 1,048,576 tokens, so check the model page for the exact limits that apply to your use case.
- **Codebase migration at scale**: Google demonstrated it on a codebase of more than 800,000 lines (the Fuchsia operating system kernel).
- **Cybersecurity**: autonomous vulnerability detection and patching, which is why the unfiltered version stays restricted (more below).
- **Stronger resistance to prompt injection**: Google reports a 0.7% attack success rate on the Gray Swan benchmark.
- **Multimodal enterprise work**, including charts, video, and documents.

## Who Can Use It Right Now

Argon launched on September 30 in a limited release, and Google widened access on October 13. According to Google's posts and documentation:

- **Developers:** available through the Gemini API and Google AI Studio with the stable model ID `gemini-4-argon`. Google's API pricing page says Argon is not available on the free tier or the Google AI Pro plan for API use, so you need a paid API setup.
- **Enterprises:** available through Gemini for business and Google Cloud's Gemini platform.
- **Gemini app and AI Mode in Search:** Google AI Pro and Ultra subscribers can select it.
- **Google Antigravity** (Google's agentic development environment): Google AI Ultra subscribers.
- **Unfiltered version:** the version without cyber guardrails stays limited to vetted defenders in Google's Fairwind Program, which Google says is expanding to hundreds more partners.

Google describes the rollout as staged by product and subscription tier, so the model may not appear for everyone on the same day. Check your own plan and region before you plan around it.

## Pricing

| | Input (per 1M tokens) | Output (per 1M tokens) | Cached input |
|---|---|---|---|
| Argon, since December 1, 2026 | $4 | $20 | $0.20 |
| Argon, introductory price (ended November 30, 2026) | $2 | $10 | $0.10 |

Google's pricing page says the output price includes thinking tokens, which matters for models that reason at length. Caching is implicit only; explicit caching isn't supported. For context, the current $4 / $20 rate matches Claude Opus 5.5's price and is half of GPT-6.2 Astra's $8 / $40. If you want to see what these prices mean for your own request sizes, try our free [LLM API cost calculator](/tools/llm-api-cost-calculator/).

## The Benchmarks, and Why to Be Careful

Google says Argon leads or ties for first on 13 of 18 disclosed benchmarks, compared with 4 for GPT-6 Astra and 2 for Claude Opus 5.5. Selected numbers from the coverage:

| Benchmark | Argon | Comparison |
|---|---|---|
| DeepSWE v1.1 (software engineering) | 77.9% | Claude Opus 5.5: 74.2% |
| AutomationBench (business tasks) | 51.3% | Claude: 42.5% |
| Vals Index | 68.9% | Opus 5.5: 67.0%, GPT-6 Astra: 63.1% |
| GraphWalks (256K–1M tokens) | 84.2% | GPT-6 Astra: 71.8% |
| Harvey Legal Agent Benchmark | 19.6% | GPT-6 Astra: 5.4% |

And where it doesn't lead:

- **FrontierSWE v2**: Argon 55.0%, GPT-6 Astra 65.5%
- **Terminal-Bench 4.0**: Argon 57.4%, Claude Opus 5.5 66.4%
- **Terminal-Bench Science**: Argon 57.6%, GPT-6 Astra 68.1%

The fair reading is that Argon looks strong on long-context work, legal and business-style tasks, and large-scale software engineering, while OpenAI and Anthropic still lead on some coding-agent and terminal-heavy tests. All of this is vendor-reported. Now that more people can use Argon, independent tests should start to appear, so wait for third-party evaluations before treating the "retook the lead" headline as settled.

## Why the Staged Release

Argon's cybersecurity capabilities are the reason for the staged rollout. Google says the version given to Fairwind defenders has guardrails removed for defensive work, which is exactly the kind of capability that is risky to release broadly. For everyone else, Google says the public version has cyber mitigations that block offensive tasks such as penetration testing and exploitation, while defensive work is supported through tools like CodeMender. It's the same tension we described in the Astra piece, where OpenAI restricted exploit-generation behavior in the public version. Frontier labs are increasingly handling their most capable security-relevant models through gated programs first.

## Who Should Actually Care About This

**If you're an individual user**, you can try Argon in the Gemini app if you subscribe to Google AI Pro or Ultra. Check the model picker, since rollout varies by product and plan.

**If you build with APIs**, budget at the $4/$20 rate that has applied since December 1, and test it against your own workload rather than the leaderboard.

**If you work in security**, the Fairwind Program is the relevant path for the unfiltered version, and the main thing to watch is how Google handles the gap between the restricted and public versions.

## The Gemini 4 Family Since November

Argon is no longer Google's only Gemini 4 model. Prices below are from Google's Gemini API pricing page (Standard, paid tier, per million tokens), checked November 24, 2026:

| Model | Input | Output (incl. thinking) | Cached input | Positioning |
|---|---|---|---|---|
| Gemini 4 Hydrogen | $1.50 | $7.50 | $0.075 | Fast everyday model, launched November 12 |
| Gemini 4 Neon | $3.00 | $15.00 | $0.15 | Between Hydrogen and Carbon, launched November 18 |
| Gemini 4 Argon | $4 (was $2 until Nov 30) | $20 (was $10) | $0.20 (was $0.10) | Code and analysis |
| Gemini 4 Carbon | $4 (was $2 until Nov 30) | $20 (was $10) | $0.20 (was $0.10) | Google's deepest, long-horizon model |

A few points from Google's launch posts and coverage:

- **Hydrogen is the one most people will meet.** Google says it brings Gemini 4 "to everyone," across all Google AI Studio and Gemini API tiers, the Gemini app, and Search, not just paid plans. Reporting describes it as the successor to Gemini 3.8 Flash.
- **Neon is the middle option.** Google pitches it as frontier-level reasoning for frequent coding and analysis work at lower cost and higher speed than Carbon. Reports say it has the same 1M-token context window as Hydrogen with four thinking levels (Low, Medium, High, Extra High).
- **Argon's place is shrinking.** With Neon's launch, coverage reports that the Gemini app's model picker now lists Hydrogen, Neon and Carbon rather than Argon. Argon is still listed on the API pricing page as of November 24, but if you're choosing a model today, Neon or Carbon are the ones Google is pointing people to.

Now that Argon's price has doubled, Neon ($3 / $15) is cheaper than Argon ($4 / $20) per token. Plug your own request sizes into our [LLM API cost calculator](/tools/llm-api-cost-calculator/), which now includes Hydrogen and Neon.

## FAQ

**What's the difference between Gemini 4 Argon, Neon, and Hydrogen?**
Hydrogen is the fast, cheap everyday model ($1.50 / $7.50), Neon sits in the middle ($3 / $15), and Argon and Carbon are the heavier models ($4 / $20 since December 1; $2 / $10 before that). Prices are per million input / output tokens from Google's API pricing page.

**Is Gemini 4 Argon available to the public?**
Mostly, since October 13. Developers can use it through the Gemini API and Google AI Studio on a paid setup, and Google AI Pro and Ultra subscribers can use it in the Gemini app. The version without cyber guardrails is still limited to vetted defenders.

**Is Argon better than GPT-6 Astra and Claude Opus 5.5?**
According to Google's own reported benchmarks, it leads on most of the tests it disclosed, but not all, and none of the figures have been independently verified. Astra and Opus 5.5 still lead on some coding-agent benchmarks.

**How much does Gemini 4 Argon cost?**
Since December 1, 2026, $4 per million input tokens and $20 per million output tokens, with cached input at $0.20. The introductory price of $2 and $10 (cached $0.10) ended on November 30.

**What is the Gemini 4 Argon API model ID?**
`gemini-4-argon`, according to Google's documentation.

**When was Gemini 4 Argon released?**
Google announced it on September 30, 2026, in a limited release, and widened access on October 13, 2026.

## Final Thoughts

Argon is a significant release mostly because it shows the frontier race is back to three serious competitors, with pricing falling at the same time. With access now open to developers and subscribers, the useful move is to run it on your own tasks, watch for independent evaluations, and compare it against your current model, not just the leaderboard.

Related: On December 29, 2026, Google disclosed that an intruder copied code from Gemini 4 Hydrogen and Gemini 4 Carbon out of a testing environment. See our [Gemini 4 code theft explainer](/trends/gemini-4-code-theft-explained/) for what's confirmed.

Sources: [Google Gemini API pricing (checked Nov 24, 2026)](https://aistudio.google.com/docs/pricing), [Google: Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/), [Google: Gemini 4 Hydrogen for developers](https://blog.google/innovation-and-ai/technology/developers-tools/build-with-gemini-4-hydrogen/), [Google Antigravity: Gemini 4 Neon](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity/), [9to5Google on Neon](https://9to5google.com/2026/11/18/gemini-4-neon/), [Android Headlines on Neon](https://androidheadlines.com/2026/11/google-gemini-4-neon-release-pricing-features.html), [Google: Gemini 4 Argon announcement (Sept 30)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/), [Google: Gemini 4 Argon rollout (Oct 13)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/), [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/gemini-4-argon-available-on-google-cloud), [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing), [VentureBeat](https://venturebeat.com/technology/google-unveils-gemini-4-argon-retaking-benchmark-lead-over-openai-and-anthropic-but-in-limited-release), [DataCamp](https://www.datacamp.com/blog/gemini-4-argon), [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/google-gemini-4-argon-closes-235954585.html)
