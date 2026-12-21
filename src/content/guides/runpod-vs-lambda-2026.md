---
title: "Runpod vs. Lambda (2026): GPU Prices, Billing Rules, and Which Cloud Fits Your Project"
description: "Runpod and Lambda both rent NVIDIA GPUs by the hour, but they bill, store data, and package machines very differently. A side-by-side look at December 2026 list prices, prepaid vs. invoiced billing, storage, and who each one suits."
pubDate: 2026-12-22
tags: ["GPU Rental", "Runpod", "Lambda", "Comparison", "AI Hardware"]
affiliate: true
draft: false
---

**TL;DR:** Runpod and Lambda look similar from a distance: both rent NVIDIA GPUs at an hourly list price with no egress fees. Up close they're built for different people. **Runpod** has a wide menu, from a $0.27/hour RTX A5000 to a $9.29/hour B300, runs everything as containers, bills by the second from a prepaid balance, and adds a separate Serverless product. **Lambda** has a short list of data-center GPUs (V100, A100, H100, B200, B300), gives you a full virtual machine with its Lambda Stack software preinstalled, bills in one-minute increments, and sends weekly invoices. On the big cards the gap is small and goes both ways: Lambda's H100 is $4.59 per GPU-hour vs. Runpod's $4.39 for an H100 SXM, but Lambda's B200 is $7.69 vs. Runpod's $8.99. If you want a cheap consumer GPU for an afternoon, Runpod is the only one of the two that offers one. If you want an 8-GPU VM that behaves like a normal Linux server, Lambda is the more natural fit.

## A Quick Note on How This Was Put Together

This is a research guide, not a hands-on test. We haven't run the same job on both clouds, so there are no speed, uptime, or availability claims here. Everything comes from each company's own pages, checked on **December 22, 2026**:

- **Runpod:** the [pricing page](https://www.runpod.io/pricing) (labeled "Updated December 15, 2026"), the [billing docs](https://docs.runpod.io/accounts-billing/billing), the [network volumes docs](https://docs.runpod.io/storage/network-volumes), and Runpod's own [Lambda migration guide](https://docs.runpod.io/migrate/lambda), which we use only for how the two platforms' concepts map, not for any claim about which is better.
- **Lambda:** the [pricing page](https://lambda.com/pricing), the [instances page](https://lambda.com/instances), and the [billing docs](https://docs.lambda.com/public-cloud/billing/).

GPU prices change often. Treat every number below as a December 2026 snapshot and confirm it before you budget. Lambda's prices are listed "plus applicable sales tax/VAT/GST"; the per-month examples are our own arithmetic and are labeled that way.

**About the link in this guide:** the Runpod link near the end is a referral link. Per Runpod's [referral program page](https://www.runpod.io/referral-program), new users who sign up through a referral link and spend $10 get a one-time random credit, and the referrer earns a share of their spend for a limited period. It doesn't change what you pay. We don't have a referral or affiliate relationship with Lambda, and its links here are plain links.

## The Short Version

| | Runpod | Lambda |
|---|---|---|
| What you rent | A Pod (a container started from an image) | An instance (a virtual machine) |
| GPU range | Consumer and data-center cards, from RTX A5000 to B300 | Data-center cards only: V100, A100, H100, B200, B300 |
| GPU counts | Pick a GPU type and a count | 1x, 2x, 4x, or 8x configurations |
| Billing increment | Per second | One-minute increments |
| How you pay | Prepaid credits (non-refundable) | Weekly invoices for the previous week's usage |
| Preinstalled software | Official PyTorch templates | Lambda Stack (PyTorch and CUDA) |
| Persistent storage | Network volumes, $0.09/GB/month standard | Filesystems, billed per GiB used (current rate not shown on the pricing page) |
| Egress fees | None (per Runpod's billing docs) | None (per Lambda's pricing and billing pages) |
| Serverless option | Yes, separate price list | Not part of the instances product |
| Multi-node | Clusters "up to 64 GPUs"; reserved via sales | 1-Click Clusters (16 to 2,000+ GPUs); reserved via sales |

## GPU Prices Side by Side

Here are the GPUs both clouds list on demand, using each pricing page as of December 22, 2026. Lambda quotes prices per GPU per hour, so a multi-GPU instance costs that rate times the number of GPUs.

| GPU | Runpod Pod (per hour) | Lambda instance (per GPU-hour) |
|---|---|---|
| A100 40 GB | not listed | $1.99 |
| A100 80 GB | $2.09 (PCIe) / $2.19 (SXM) | $3.19 (HGX) |
| H100 80 GB | $2.89 (PCIe) / $4.39 (SXM) / $3.19 (NVL, 94 GB) | $4.59 (HGX) |
| B200 180 GB | $8.99 | $7.69 (HGX) |
| B300 288 GB | $9.29 | $9.50 (SXM6) |
| H200 141 GB | $5.29 | named on the page, no price in the table |

Three things stand out:

- **There's no overall "cheaper" winner.** Runpod is lower on the A100 80 GB and slightly lower on the H100 SXM and B300. Lambda is lower on the B200 by $1.30 per GPU-hour, roughly $1,040 over 100 hours on an 8× B200 machine by our arithmetic, before tax.
- **The H100 labels aren't identical.** Lambda lists "NVIDIA HGX H100"; HGX boards use SXM GPUs, so Runpod's $4.39 H100 SXM is the closest like-for-like match. Runpod's cheaper PCIe version has lower memory bandwidth, which matters for multi-GPU work.
- **Lambda's list stops at data-center cards.** The cheapest Lambda instance on the page is a Tesla V100 16 GB at $0.79 per GPU-hour. Runpod lists 24 GB cards such as the RTX A5000 ($0.27), RTX 3090 ($0.50), and RTX 4090 ($0.89), plus 48 GB options like the L40S ($1.09). If your model fits in 24 or 48 GB, Runpod gives you options Lambda doesn't sell. Our guide to [choosing a GPU on Runpod](/guides/runpod-which-gpu-to-choose-2026/) walks through matching VRAM to model size.

## How Billing Works

This is where the two clouds differ most, and where surprises tend to come from.

### Runpod: prepaid, by the second

Runpod's [billing docs](https://docs.runpod.io/accounts-billing/billing) describe a prepaid model:

- You can start with as little as **$10**. Prepaid cards must deposit at least $100 per transaction.
- Credits are **non-refundable** and can only be spent on Runpod.
- To deploy a Pod, your balance must cover **at least one hour** of the configuration you chose.
- Compute and storage are billed **per second**; network volumes are billed hourly.
- The default spending limit is **$80 per hour** across all resources, rising with usage tiers.
- **At $0, running Pods are stopped.** A Pod with a network volume keeps its data on the volume. A Pod without one is terminated, and its data can't be recovered.

### Lambda: invoiced, in one-minute increments

Lambda's [billing docs](https://docs.lambda.com/public-cloud/billing/) say it "prices on-demand instances by hourly usage and bills in one-minute increments." Billing starts once an instance launches and passes health checks, and instances are billed "for as long as they're running, regardless if they're actively being used." Instead of a prepaid balance, you receive **weekly invoices** for the previous week's usage, and charges include sales tax based on your billing address.

A couple of details worth knowing:

- Refunds, when issued, come as **service credits** that can't be redeemed for cash and expire 12 months after they're issued.
- The billing page doesn't say how a stopped instance is billed, and the instances page mentions that you can stop and restart instances. If you plan to stop rather than terminate between sessions, confirm in the console what keeps billing.

**What this means in practice:** Runpod's prepaid model caps your exposure at whatever you deposited, but a $0 balance can end a job and, without a network volume, wipe its data. Lambda won't stop a job because a balance ran out, but nothing limits the bill except you terminating the instance. An idle 8× H100 instance at $4.59 per GPU-hour costs about $36.72 an hour, or roughly $881 a day, by our arithmetic.

## Storage and Data Transfer

**Runpod** bills storage separately from GPU time. As of December 22, 2026, its pricing page lists container disk at $0.10/GB/month, volume disk at $0.10/GB/month while a Pod runs and **$0.20/GB/month while it's idle**, standard network storage at **$0.09/GB/month**, and high-performance network storage at $0.14/GB/month. Per the [network volumes docs](https://docs.runpod.io/storage/network-volumes), a network volume keeps its data when Pods terminate, is tied to one data center, and can be made larger but not smaller.

**Lambda** calls its persistent storage "filesystems." Its billing docs say filesystems are "billed per GiB used per month in one-hour increments" and that billing continues "as long as a filesystem exists, even if it's not mounted." The docs give $0.20 per GiB per month only as an example that "might not reflect current pricing," and the pricing page we checked doesn't list a filesystem rate, so we're not quoting one. Runpod's migration guide points out one structural difference: a Runpod network volume has a provisioned size, while a Lambda filesystem bills for what you use.

**Data transfer:** neither charges for it. Runpod's billing docs say there are "no data transfer fees," and Lambda's pages say "no egress fees," with its billing docs adding that you're "not charged for ingress or egress."

## Containers vs. Virtual Machines

This difference affects day-to-day work more than the price list does.

A **Lambda instance** is a virtual machine. You SSH in, install what you need, and it behaves like any Linux server. Lambda Stack comes with PyTorch and CUDA preinstalled, and the instances page says no driver installs are needed. Instances can also run inside your own VPC with security groups.

A **Runpod Pod** is a container started from an image. Runpod's [migration guide](https://docs.runpod.io/migrate/lambda) frames the switch this way: setup you'd do by hand on a Lambda VM moves into a Dockerfile or template. It also lists limits that come with containers: only `/workspace` persists across stops and restarts, Docker Compose and UDP don't run inside Pods, and exposed ports are public, so access control has to live in your application.

If your workflow already starts from a container image, Runpod's model is quick to repeat. If you need things a container can't do, such as running Docker yourself, a VM is simpler.

## Serverless and Scaling Up

**Runpod** has a separate Serverless product, priced higher per hour (an H100 worker is $5.89 an hour on the pricing page) but able to scale to zero. It suits serving a model to an app with uneven traffic. Our [Runpod Serverless + vLLM guide](/guides/runpod-serverless-vllm-deploy-guide-2026/) covers the settings that decide what you pay. Lambda's instance pages don't offer an equivalent; you'd keep an instance running or build your own scaling.

**For multi-node training**, both sell larger setups. Runpod's pricing page lists clusters that "scale up to 64 GPUs," with per-GPU rates such as $5.27 for H100 SXM and $10.79 for B200. Lambda's 1-Click Clusters list B200 pricing from $9.86 per GPU-hour for 16 GPUs down to $8.87 for 256 or more, on terms of 2 weeks to 1 year. Both send reserved capacity at their lowest prices through sales.

## Which One Fits

**Choose Runpod if:**
- Your model fits on a 24 GB or 48 GB card and you want the cheapest hourly rate. Lambda doesn't list those GPUs.
- You want to deposit a small, fixed amount and know you can't spend more than that.
- You need Serverless endpoints that scale to zero.
- Your setup already lives in a container image.

**Choose Lambda if:**
- You want a full VM with drivers and PyTorch ready, and you'd rather not package your environment as a container.
- You're running B200s, where Lambda's list price is lower.
- You want invoiced billing instead of prepaid credits, and you're disciplined about terminating instances.
- You need 8 GPUs in one machine with large local SSD.

**For a first experiment**, Runpod's low-end GPUs and $10 minimum make it cheaper to try. For a large run on top-end cards, compare both launch screens on the day you start. If you're sizing hardware for a very large open model, our guide to [renting a GPU to run a giant open model](/guides/rent-gpu-to-run-open-models/) works through the math, and our [Runpod pricing guide](/guides/runpod-pricing-explained-2026/) covers Runpod's billing in more depth.

## If You Decide to Try Runpod

You can create an account through our referral link: <a href="https://runpod.io?ref=l8ji19h4" rel="sponsored noopener">Runpod (referral link)</a>. Before your first session:

1. Deposit a small amount first; $10 is the stated minimum.
2. Turn on low-balance emails or auto-pay so a job doesn't stop at $0.
3. Keep model weights and checkpoints on a network volume, not the container disk.
4. Stop **and delete** Pods you're finished with, so an idle volume disk doesn't keep billing at $0.20/GB/month.

To compare with Lambda, its [pricing page](https://lambda.com/pricing) shows the current instance rates.

## FAQ

**Is Lambda cheaper than Runpod?**
It depends on the GPU. On December 22, 2026, Lambda was lower on the B200 ($7.69 vs. $8.99 per GPU-hour) and Runpod was lower on the A100 80 GB, H100 SXM, and B300. Lambda's prices also exclude sales tax.

**Does Lambda have RTX 4090s or other consumer GPUs?**
Not on the pricing page we checked. Its on-demand list was B300, B200, H100, A100 (80 GB and 40 GB), and V100.

**Have you used both?**
No. This guide compares the two companies' published prices and documentation. We haven't benchmarked them against each other.

## Final Thoughts

On the big GPUs the list prices are close, so the structural differences matter more: containers vs. VMs, prepaid credits vs. weekly invoices, and a wide GPU menu vs. a short data-center list. Pick the one that fits how you work, then compare the exact configuration on both sites before you launch.

Sources: [Runpod pricing](https://www.runpod.io/pricing) (labeled "Updated December 15, 2026"), [Runpod docs: Billing](https://docs.runpod.io/accounts-billing/billing), [Runpod docs: Network volumes](https://docs.runpod.io/storage/network-volumes), [Runpod docs: Migrate from Lambda](https://docs.runpod.io/migrate/lambda), [Lambda pricing](https://lambda.com/pricing), [Lambda instances](https://lambda.com/instances), [Lambda docs: Billing](https://docs.lambda.com/public-cloud/billing/), all checked December 22, 2026. Referral terms are summarized from the [Runpod referral program](https://www.runpod.io/referral-program) page as described in our earlier Runpod guides.
