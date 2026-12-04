---
title: "Amazon Ergo Explained: Open Weights, $1/$3 Pricing, the License, and Who Should Actually Use It"
description: "Amazon announced Ergo at AWS re:Invent on December 1, 2026: a 1.1-trillion-parameter open-weights model for coding agents, priced at $1/$3 per million tokens on Bedrock. Here's what it is, what the license allows, how fast it is, how it compares with Mistral Large 4, and what to do now."
pubDate: 2026-12-04
tags: ["AI Trends", "Amazon", "AWS", "Open Source AI", "AI Coding"]
mainKeyword: "Amazon Ergo"
draft: false
---

**TL;DR:** On December 1, 2026, at AWS re:Invent, Amazon released **Ergo**, an open-weights model built for coding and agentic software work. Per AWS, it's a mixture-of-experts model with **1.1 trillion total parameters and 55 billion active per token**, a **1M-token context window**, and up to 128K tokens of output. On Amazon Bedrock it costs **$1 per million input tokens, $3 per million output tokens, and $0.03 per million cached input tokens**, and runs at about 400 output tokens per second, with a faster "Turbo" mode (up to 2,200 tokens per second) in limited preview. The weights are on Hugging Face under the **Amazon Ergo Open-Weights License**, which allows commercial use; only Model-as-a-Service providers with more than $20 million in annual revenue need a separate agreement. Amazon says it leads U.S. open-weights models on its seven reported coding benchmarks but trails the newest closed models. For most teams, the practical move is to try it through Bedrock or a coding tool you already use, not to self-host.

## A Quick Note on How This Was Put Together

This is a research explainer, not a hands-on test. We haven't run Ergo. Facts come from Amazon's official pages, all checked December 4, 2026: the [Amazon Ergo product page](https://aws.amazon.com/ergo), the AWS What's New posts on [Ergo in Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) and [AgentCore support](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/), Amazon's [Trainium3SR announcement](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip), and its [re:Invent 2026 roundup](https://www.aboutamazon.com/md/news/aws/aws-re-invent-2026-ai-news-updates). We couldn't open the Hugging Face model card, Amazon's launch blog, or the Bedrock model card page, so checkpoint sizes and numeric benchmark scores are left out. Anything that comes only from press coverage is marked as reported.

## What It Is

Ergo is Amazon's first open-weights frontier-class model, and it's aimed squarely at software engineering. AWS describes it as "an open weight foundation model for software engineering and agentic AI workflows," with use cases like building features, debugging and modernizing code, and automating multistep workflows.

| Item | Detail (per AWS) |
|---|---|
| Announced | December 1, 2026, at AWS re:Invent |
| Architecture | Mixture-of-experts transformer |
| Parameters | 1.1T total, 55B active per token |
| Context / max output | 1M tokens / 128K tokens |
| Bedrock price (per 1M tokens) | $1 input, $3 output, $0.03 cached input |
| Speed on Bedrock | About 400 output tokens/sec; Turbo mode up to 2,200 tokens/sec (limited preview) |
| Weights | Hugging Face (`Amazon-FMR/Ergo`), self-hostable with vLLM or SGLang |
| Bedrock model ID | `amazon.ergo-1.0` (cross-Region profiles `us.amazon.ergo-1.0` and `global.amazon.ergo-1.0`) |
| Works with | Claude Code, OpenAI Codex, OpenCode and Kiro, per the product page |

The speed story is tied to hardware. Ergo runs on Amazon's Trainium3 chips, and the faster Turbo numbers come from **Trainium3SR**, a new system that pairs Trainium3 (which handles prefill) with a new SRAM-based chip that handles decode. Amazon says Trainium3SR "is available today in limited preview, with more capacity to be added over the next few months," and that it plans to tune more Bedrock models, including partner models, for it over time.

## What Changed

Until now, Amazon's own models (the Nova family) were closed and available only through AWS. Ergo flips that: anyone can download the weights. According to GeekWire's re:Invent coverage, AWS executives framed it as filling a gap for a competitive U.S.-built open-weights model, and said the $1/$3 Bedrock price is not an introductory rate (reported, not confirmed on Amazon's own pages we could open).

### The license

The weights ship under the **Amazon Ergo Open-Weights License**. Per AWS's product page, it allows commercial use subject to Amazon's acceptable use policy, and a separate written agreement is needed only for **Model-as-a-Service providers whose combined revenue with affiliates exceeds US$20 million** in any 12-month period. Using Ergo on Bedrock falls under the normal AWS Customer Agreement instead.

That structure is close to Meta's approach with [Muse Spark Open](/trends/muse-spark-open-explained/) (also a $20M threshold for API-style services) and a bit looser than Mistral's, which requires a commercial license for any Model-as-a-Service business. Because of that condition, "open weights" is the accurate label rather than "open source." As always, the LICENSE file in the Hugging Face repository is the authoritative text.

### The benchmarks: what Amazon claims

AWS lists four public coding benchmarks (DeepSWE, FrontierSWE v2, Terminal-Bench 4.0, ProgramBench) and three internal ones (AI SWE, Ultra Long Horizon, Code Quality). Its claims:

- **First among U.S. open-weights models** on all seven.
- **First among all open-weights models compared** on four of the seven.

The product page shows the scores only in a chart image, so we're not quoting numbers. Press reports add that Amazon says Ergo beats the previous generation of closed OpenAI and Anthropic models but trails their newest ones, and that Amazon measured it finishing tasks 50% faster at 10% lower cost than Moonshot's Kimi K3.1 Pro (reported via GeekWire). All of these are vendor-run evaluations; independent results will take a few weeks.

## How It Compares With Mistral Large 4

The closest recent release is [Mistral Large 4](/trends/mistral-large-4-open-weights-explained/), whose weights came out in late October:

| | Amazon Ergo | Mistral Large 4 |
|---|---|---|
| Total / active parameters | 1.1T / 55B | ~1T / ~52B |
| Hosted price (input / output per 1M) | $1 / $3 (Bedrock) | $0.70 / $2.10 (Mistral API) |
| Cached input | $0.03 | $0.07 |
| License condition | MaaS providers over $20M revenue need an agreement | Any MaaS business needs a commercial license |
| Focus | Coding and agentic software work | General-purpose, multimodal |

Using the same 4:1 input-to-output assumption as our Mistral article, Ergo's blended Bedrock price works out to (4 × $1 + $3) ÷ 5 = **$1.40 per million tokens**, versus $0.98 for Mistral Large 4 (our arithmetic). Ergo's much cheaper cached input can narrow that gap for agent workloads that resend the same long context over and over. Run your own token mix through our [LLM API cost calculator](/tools/llm-api-cost-calculator/) to compare against closed models.

## Who It Matters For

**Developers using coding agents.** This is the main audience. If you use Claude Code, Codex, OpenCode or Kiro, AWS says Ergo works with them, so you can test it as a cheaper backend for routine tasks without changing tools. Whether it holds up on your codebase is something only your own trials will show.

**AWS-centric companies.** Ergo on Bedrock comes with zero data retention and zero operator access (subject to automated abuse detection), no training on your prompts, and IP indemnity for outputs, per AWS. You can also fine-tune it on SageMaker AI. US cross-Region inference stays within four US Regions; the global profile can route to EU and Asia Pacific Regions. It isn't available in China.

**Teams that want to self-host.** The weights are downloadable, but this is a server-class model. We couldn't confirm official checkpoint sizes, but simple arithmetic says 1.1 trillion parameters at 8 bits each is roughly 1.1 TB before any context cache, which puts it in multi-GPU H200/B200 territory, similar to Mistral Large 4. Our guides on [renting a GPU to run a giant open model](/guides/rent-gpu-to-run-open-models/) and [deploying an open LLM with vLLM on Runpod Serverless](/guides/runpod-serverless-vllm-deploy-guide-2026/) cover the costs and setup involved.

**Hobbyists with one GPU.** Not realistic. Use the API.

## What to Do Now

1. **Curious developers:** try Ergo through Bedrock (`amazon.ergo-1.0`) or a coding tool that supports it, on a few real tasks from your backlog, and compare cost per finished task rather than per token.
2. **Agent builders on AWS:** AgentCore's managed harness supports switching to Ergo per invocation, even mid-session, so you can route cheaper tasks to it without rewriting agent logic.
3. **Anyone considering self-hosting:** read the LICENSE file first, especially if you plan to offer hosted access to others, and price out the hardware before downloading a terabyte of weights.
4. **Everyone:** wait for independent benchmark results before treating Amazon's rankings as settled.

## FAQ

**When was Amazon Ergo released?**
Amazon announced it and made it available on Amazon Bedrock on December 1, 2026, at AWS re:Invent.

**How much does Amazon Ergo cost?**
On Bedrock: $1 per million input tokens, $3 per million output tokens, and $0.03 per million cached input tokens. The weights themselves are free to download.

**Is Amazon Ergo open source?**
It's open weights. The license allows commercial use, but large Model-as-a-Service providers (over $20 million in revenue) need a separate agreement, so it doesn't meet the OSI open-source definition.

**How big is Amazon Ergo?**
About 1.1 trillion total parameters, with 55 billion active per token, and a 1M-token context window, per AWS.

**What is Ergo Turbo?**
A faster mode running on Amazon's new Trainium3SR system, at up to 2,200 output tokens per second. It's in limited preview.

**Can I use Amazon Ergo with Claude Code or Codex?**
AWS's product page says Ergo works with Claude Code, OpenAI Codex, OpenCode and Kiro.

## Final Thoughts

Ergo matters less as "the best model" (Amazon itself says it isn't) and more as a signal: the largest cloud provider now has a fast, cheap, downloadable coding model with a fairly permissive license. For developers, that means one more credible, low-cost option to route routine agent work to. For the open-weights field, it means Mistral and Meta have a well-funded new competitor.

Sources: [Amazon Ergo product page](https://aws.amazon.com/ergo), [AWS What's New: Ergo on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) (Dec 1, 2026), [AWS What's New: AgentCore harness supports Ergo](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/) (Dec 1, 2026), [Amazon: Trainium3SR announcement](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) (Dec 1, 2026), [Amazon: re:Invent 2026 AI news](https://www.aboutamazon.com/md/news/aws/aws-re-invent-2026-ai-news-updates), [Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo) (launch blog; not opened), [GeekWire re:Invent coverage](https://geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system) (reported details). All checked December 4, 2026.
