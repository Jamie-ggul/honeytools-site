---
title: "Which GPU Should You Rent on Runpod? A VRAM-First Guide With 2026 Prices"
description: "Runpod lists more than 20 GPUs, from a $0.27/hour RTX A5000 to a $9.29/hour B300. Here's how to size VRAM for your model, which cards are the cheapest per GB of memory, and worked examples for 8B, 32B, and 70B models."
pubDate: 2026-12-08
updatedDate: 2026-12-23
tags: ["GPU Rental", "Runpod", "LLM", "AI Hardware", "How-To"]
affiliate: true
draft: false
---

**TL;DR:** On Runpod, the first question isn't "which GPU is fastest?" It's "how much GPU memory (VRAM) does my model need?" Runpod's own docs suggest about **2 GB of VRAM per billion parameters** for an unquantized LLM, and about half a gigabyte per billion for a 4-bit version. Once you know the number, pick the cheapest card that clears it with some headroom. On Runpod's pricing page (labeled "Updated December 3, 2026"), the cheapest options per GB of memory are older workstation cards: an **RTX A5000 (24 GB) at $0.27/hour**, an **A40 (48 GB) at $0.59**, and an **RTX A6000 (48 GB) at $0.69**. The famous data-center chips cost more per GB: an **H100 SXM (80 GB) is $4.39/hour**. You pay for them when you need speed, very large memory, or fast multi-GPU links, not by default.

## A Quick Note on How This Was Put Together

This is a research guide, not a hands-on test. We haven't benchmarked these GPUs against each other, so there are no tokens-per-second figures here, and we don't rank cards by speed. What you'll find is memory sizes, list prices, Runpod's own sizing guidance, and our arithmetic on top.

Sources:

- Prices: Runpod's [pricing page](https://www.runpod.io/pricing), checked December 7–8, 2026 (the page itself says "Updated December 3, 2026"). Prices are on-demand Pod prices, which the page's FAQ identifies as Secure Cloud rates.
- Memory sizes: Runpod's [GPU types reference](https://docs.runpod.io/references/gpu-types).
- Sizing guidance: Runpod's [Choose a Pod](https://docs.runpod.io/pods/choose-a-pod) docs.

We couldn't load fresh copies of the two docs pages today, so the memory sizes and sizing rules come from the latest copies we could read (late October 2026). Memory sizes for a given GPU model don't change, but check the docs if you want the current wording.

**About the link in this guide:** the Runpod link near the end is a referral link. It doesn't change what you pay. See our [Runpod pricing guide](/guides/runpod-pricing-explained-2026/) for how the referral program works.

## Step 1: Work Out How Much VRAM You Need

Runpod's "Choose a Pod" docs give a simple rule for language models: "Allocate approximately 2 GB of VRAM per billion parameters." Their examples:

| Model size | Approx. VRAM (16-bit, per Runpod's rule) |
|---|---|
| 7B | ~14 GB |
| 13B | ~26 GB |
| 70B | ~140 GB (multi-GPU) |

That rule assumes the model is stored at 16-bit precision (2 bytes per parameter). **Quantization** shrinks it. The same docs say a 4-bit 70B model can run in about 35 GB, which works out to roughly 0.5 GB per billion parameters. An 8-bit version would land in between, at roughly 1 GB per billion (our arithmetic from the same logic).

Two things those numbers don't include:

1. **Context and batch size.** Serving a model also needs memory for the context cache (often called the KV cache), which grows with longer prompts and more simultaneous requests. That's why a model that "just fits" can still fail to load, or only work with a short context window.
2. **Training.** Fine-tuning needs much more memory than inference because gradients and optimizer state also live on the GPU. Runpod's docs point training and fine-tuning work to A100 or H100 cards (40–80 GB) and note that memory bandwidth is "critical" there.

A practical rule: take the weight size, then leave meaningful headroom on top. If you're unsure, the Choose a Pod page links to estimators such as Hugging Face's Model Memory Calculator.

For non-LLM work, Runpod's docs suggest 16–24 GB for image generation such as SDXL and Flux (SDXL needs about 8 GB minimum, with more giving room for larger batches and LoRA training), and 8–16 GB for computer vision.

## Step 2: Match the Memory Tier to a Card

Here's Runpod's on-demand Pod lineup grouped by memory, with the list price and a **price per GB of VRAM** column. That last column is our arithmetic (hourly price ÷ memory), and it's the quickest way to spot good value when memory is your constraint.

### 24–32 GB: small models, quantized mid-size models, image generation

| GPU | VRAM | Price/hour | $ per GB-hour |
|---|---|---|---|
| RTX A5000 | 24 GB | $0.27 | $0.011 |
| RTX 3090 | 24 GB | $0.50 | $0.021 |
| L4 | 24 GB | $0.69 | $0.029 |
| PRO 6000 MIG 24GB | 24 GB | $0.69 | $0.029 |
| RTX 4090 | 24 GB | $0.89 | $0.037 |
| RTX 5090 | 32 GB | $1.39 | $0.043 |

Runpod's docs list the RTX 4090, L4, and PRO 6000 MIG 24GB as typical picks for 7B–13B inference, calling 24 GB "sufficient for most quantized models." On price alone, the A5000 and 3090 are much cheaper for the same 24 GB. The newer cards cost more because they're newer and generally faster, but we haven't measured by how much, so whether that's worth paying for depends on how long your jobs run.

The "MIG" entries are slices of a larger RTX PRO 6000. Runpod's docs say MIG slices are Secure Cloud only, use the Blackwell architecture, and that you should verify CUDA and framework support before relying on them.

### 48 GB: quantized 30B–70B models, roomier image work

| GPU | VRAM | Price/hour | $ per GB-hour |
|---|---|---|---|
| A40 | 48 GB | $0.59 | $0.012 |
| RTX A6000 | 48 GB | $0.69 | $0.014 |
| L40 | 48 GB | $0.82 | $0.017 |
| L40S | 48 GB | $1.09 | $0.023 |
| RTX 6000 Ada | 48 GB | $1.09 | $0.023 |
| PRO 6000 MIG 48GB | 48 GB | $1.39 | $0.029 |

This is the tier where the price-per-GB math is most striking: an A40 gives you twice the memory of an RTX 4090 for about two-thirds of the price. If your workload is memory-bound rather than speed-bound (for example, a 4-bit 70B model for occasional testing), the 48 GB workstation cards are worth a look before jumping to an A100.

### 80–96 GB: unquantized mid-size models, fine-tuning

| GPU | VRAM | Price/hour | $ per GB-hour |
|---|---|---|---|
| A100 PCIe | 80 GB | $2.09 | $0.026 |
| A100 SXM | 80 GB | $2.19 | $0.027 |
| H100 PCIe | 80 GB | $2.89 | $0.036 |
| H100 NVL | 94 GB | $3.19 | $0.034 |
| H100 SXM | 80 GB | $4.39 | $0.055 |
| RTX Pro 6000 | 96 GB | $2.69 | $0.028 |

The H100 SXM is the most expensive per GB on this whole list. People pick it for speed and for multi-GPU training, where the SXM versions are designed for fast GPU-to-GPU connections. If you're running inference on one GPU and memory is the constraint, an A100 or the 96 GB RTX Pro 6000 gets you similar or more memory for less.

### 141 GB and up: very large models

| GPU | VRAM | Price/hour | $ per GB-hour |
|---|---|---|---|
| H200 | 141 GB | $5.29 | $0.038 |
| B200 | 180 GB | $8.99 | $0.050 |
| B300 | 288 GB | $9.29 | $0.032 |

(Runpod's docs list the H200 SXM at 141 GB and an H200 NVL at 143 GB; the pricing page shows a single "H200" line.)

Interestingly, the B300 costs only 30 cents an hour more than the B200 but has 60% more memory, which makes it the better value per GB among the top-end cards on today's price list. For models that need several hundred gigabytes, our guide to [renting a GPU to run a giant open model](/guides/rent-gpu-to-run-open-models/) walks through multi-GPU setups.

## Step 3: Worked Examples

These use Runpod's 2 GB-per-billion rule (16-bit) and ~0.5 GB-per-billion (4-bit). The costs are list prices and our arithmetic, not benchmarks.

**An 8B model.** At 16-bit, about 16 GB of weights. A 24 GB card fits it with room for context. Cheapest option: RTX A5000 at $0.27/hour. Ten hours of testing costs about $2.70 on the A5000, or $8.90 on an RTX 4090.

**A 32B model.** At 16-bit, about 64 GB, so you need an 80 GB card: A100 PCIe at $2.09/hour, or the 96 GB RTX Pro 6000 at $2.69 if you want more room for context. At 4-bit, about 16 GB, which fits on a 24 GB card for $0.27–$0.89/hour. That's the quantization trade in a nutshell: roughly a tenth of the hourly cost in exchange for some quality loss that you should test on your own prompts.

**A 70B model.** At 16-bit, about 140 GB. An H200's 141 GB technically holds the weights but leaves almost nothing for context, so it's not a realistic single-GPU choice. Realistic options: two A100 80 GB cards (160 GB, $4.18–$4.38/hour), two RTX Pro 6000s (192 GB, $5.38/hour), or one B200 (180 GB, $8.99/hour). At 4-bit, about 35 GB, which fits on a single 48 GB card: an A40 at $0.59/hour.

If you just need answers from a model and don't need to host it yourself, compare these hourly numbers with a hosted API first. Our [LLM API cost calculator](/tools/llm-api-cost-calculator/) makes that comparison quick, and for many personal projects the API comes out cheaper than keeping any GPU running.

## Other Things That Affect the Choice

**Pods vs. Serverless.** Everything above is Pod pricing. If you're serving a model to an app with uneven traffic, Runpod Serverless has its own (higher) hourly rates but scales to zero. For example, a 4090 is $1.34/hour as a Serverless worker vs. $0.89 as a Pod. Our [Runpod Serverless + vLLM guide](/guides/runpod-serverless-vllm-deploy-guide-2026/) covers setup and the settings that drive cost.

**Storage is separate.** The GPU price doesn't include your files. Runpod's pricing page lists container disk at $0.10/GB/month, volume disk at $0.10 running and $0.20 idle, and standard network storage at $0.09/GB/month (rechecked December 22, 2026). Runpod's docs recommend network volumes for model weights and datasets because they persist after a Pod is deleted.

**Secure vs. Community Cloud.** Runpod's docs describe Secure Cloud as running in "T3/T4 data centers" and Community Cloud as "peer-to-peer providers" with variable reliability. The same docs say Runpod is "no longer accepting new hosts for Community Cloud," while existing Community resources remain available. The prices in this guide are Secure Cloud list prices.

**Availability.** A card being on the price list doesn't mean it's free right now. The Deploy screen shows what's available at that moment. Having a second-choice GPU in the same memory tier saves time.

**Comparing providers.** If price per hour matters more than predictability, our [Runpod vs. Vast.ai comparison](/guides/runpod-vs-vast-ai-2026/) explains how a marketplace model prices the same GPUs differently.

## If You Decide to Try Runpod

You can create an account through our referral link: <a href="https://runpod.io?ref=l8ji19h4" rel="sponsored noopener">Runpod (referral link)</a>. A sensible first session:

1. Estimate your VRAM need with the rule above and add headroom.
2. Start with the cheapest card in that memory tier; move up only if speed is a real problem.
3. Keep model weights on a network volume so you can swap GPUs without re-downloading.
4. Stop **and delete** Pods you're done with, since idle volume disks bill at twice the running rate.

## FAQ

**What's the cheapest GPU on Runpod?**
Among the on-demand Pods on the pricing page we checked, the RTX A5000 at $0.27/hour. It has 24 GB of memory, enough for small models and quantized mid-size ones.

**Is the RTX 4090 a good choice on Runpod?**
It's a popular one and Runpod's docs list it for 7B–13B inference. But on price per GB of memory, the A5000 and RTX 3090 (also 24 GB) are cheaper. The 4090 makes sense if its speed matters for your workload, which we haven't measured.

**Do I need an H100?**
Usually not for single-GPU inference. Its memory (80 GB) matches the cheaper A100. Runpod's docs point to A100 or H100 for training and fine-tuning, where speed and bandwidth matter more.

**How accurate is the 2 GB-per-billion rule?**
It's a starting estimate for weights at 16-bit. Longer contexts and more simultaneous requests need extra memory on top, so leave headroom.

**Have you tested these GPUs?**
No. This guide is based on Runpod's published prices and documentation plus simple arithmetic. It doesn't include speed benchmarks.

## Final Thoughts

Pick by memory first, price second, and speed third. For most people experimenting with open models, that means a 24 GB or 48 GB card, and the cheapest ones in those tiers cost well under a dollar an hour. Save the H100s and B200s for when you've confirmed you need their speed or their memory.

Sources: [Runpod pricing](https://www.runpod.io/pricing) (checked December 7–8, 2026; page labeled "Updated December 3, 2026"), [Runpod GPU types reference](https://docs.runpod.io/references/gpu-types), [Runpod Choose a Pod docs](https://docs.runpod.io/pods/choose-a-pod) (both docs pages as last read in late October 2026).
