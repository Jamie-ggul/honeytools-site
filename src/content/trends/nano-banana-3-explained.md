---
title: "Nano Banana 3 Explained: Layers, Transparent Backgrounds, API Pricing, and Where You Can Use It"
description: "Google released Nano Banana 3 on December 8, 2026: an image model that edits single objects, splits pictures into layers, makes transparent cutouts and exports layered SVGs. Here's what changed, what it costs in the Gemini API, who can use it where, and what to do now."
pubDate: 2026-12-11
tags: ["AI Trends", "Google", "Gemini", "AI Images"]
mainKeyword: "Nano Banana 3"
draft: false
---

**TL;DR:** On December 8, 2026, Google released **Nano Banana 3**, which it calls its "best and most precise image model yet." The big change is control rather than raw image quality: you can edit one object while leaving the rest of the picture alone, split a flat image into separate layers (background, objects, text), recolor things with an exact hex code, make transparent backgrounds and cutouts, and, through the API or Google Flow, get a **layered SVG with live, editable text**. It's rolling out globally in the Gemini app, Google Search and Gemini Notebook for users 18 and older, and in Google Pics, Docs, Slides and Drive for Google AI Pro and Ultra subscribers and some Workspace plans. In the Gemini API there's no free tier; Google's pricing page lists about **$0.034 per 1K image** (the same as Nano Banana 2.1), $0.05 at 2K, and half that in Batch mode. If you make social graphics, product shots or slide visuals, it's worth trying on a real task this week.

## A Quick Note on How This Was Put Together

This is a research explainer, not a hands-on test. We haven't generated images with Nano Banana 3. Facts come from Google's official pages, all checked December 11, 2026: the [Nano Banana 3 announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) (Google DeepMind, December 8), the [Gemini app post](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/), the [Search post](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/), the [Workspace Updates post on Google Pics](https://workspaceupdates.googleblog.com/2026/12/google-pics-upgrades-to-nano-banana-3-with-layer-editing-one-click-image-tools-and-visual-inspiration.html), the Google Cloud [launch post](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3) and [developer guide](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3), and the [Gemini Developer API pricing page](https://aistudio.google.com/docs/pricing). Google didn't publish benchmark scores or usage limits in these posts, so we don't quote any.

## What It Is

Nano Banana is Google's family of image generation and editing models inside Gemini. Nano Banana 3 is the newest member, listed in Google's docs alongside Nano Banana 2.1, Nano Banana 2, Nano Banana Pro and the original Nano Banana. In the API its model ID is `gemini-nano-banana-3`.

| Item | Detail (per Google) |
|---|---|
| Released | December 8, 2026 (Cloud/API post dated December 9) |
| Model ID | `gemini-nano-banana-3` |
| Native resolution | 1K and 2K, with upscaling to 4K and 8K |
| Output formats | PNG, JPEG, and layered SVG (API and Flow) |
| Age requirement | 18+ in the Gemini app and Search |
| API free tier | None listed |
| API price, Standard | $0.0336 (1K), $0.0504 (2K), $0.113 (4K), $0.3402 (8K) per image |
| API price, Batch | Half of Standard ($0.0168 at 1K) |
| Provenance | SynthID watermark + C2PA Content Credentials on every image |

## What Changed

Earlier image models were good at making a new picture from a prompt but clumsy at small fixes. Ask for "make the mug blue" and you'd often get a slightly different scene. Nano Banana 3 focuses on that problem. Per Google, the new capabilities are:

- **Edit one object, keep the rest.** Select an object with a tap, a doodle, a text prompt, or (in the API) a mask, and change only that region. The developer guide says the mask is a lossless PNG where white marks what to edit and black marks what to keep.
- **Split an image into layers.** A flat image can be separated into background, object, and text layers, and Google says the model fills in the hidden background behind each object so you can move things around.
- **Exact colors and fonts.** Recolor an object with a specific hex code, or restyle text by naming a font. Useful for brand colors.
- **Transparent backgrounds and cutouts.** Generate stickers, icons and product shots on a transparent background, or cut a subject out of an existing photo.
- **Layered SVG with live text.** In the API or Google Flow, you can ask for an SVG file with named layers and editable text, plus a flattened PNG preview. Designers can open it and fix a typo without regenerating the image.

Google also lists improvements to existing strengths: character and product consistency across scenes, steadier multi-round edits, better text rendering and in-image translation, and Google Search grounding.

### Pricing: same as 2.1, plus an 8K tier

Google's Cloud post says Nano Banana 3 costs $0.034 per image at 1K, "at the same price as Nano Banana 2.1." The Gemini Developer API pricing page confirms identical per-image prices for both models at 1K, 2K and 4K, and lists an 8K price ($0.3402) only for Nano Banana 3. Under the hood, image output is billed at $30 per million tokens, with text input at $1.50 per million. Neither model has a free API tier.

## Where You Can Use It

Google says availability and features vary by product. Here's the breakdown from its posts:

**Everyone (18+):** the Gemini app, Google Search, and Gemini Notebook. The Gemini app also got a redesigned image experience: a template and style gallery, saved custom styles you call with an @mention, and batch generation of up to four images at once (up to 10 for Google AI Pro and Ultra subscribers). Google says all Gemini users 18 and older get Nano Banana 3, "though limits vary depending on your subscription," without publishing the limits. In Search you can ask for an image, upload one through the + menu or AI Mode to edit it, or choose Create in Google Lens, in all supported AI Mode locations and languages.

**Google AI Pro, Ultra, and AI Pro for Education subscribers:** Google Pics, plus Docs, Slides and Drive. On the Workspace side, Pics is upgrading for Business Standard and Plus, Enterprise Standard and Plus, and the AI Expanded Access add-on. Rapid Release domains started December 8; Scheduled Release domains start December 15, and features can take 1–3 days to appear. **The new Pics features are English-only for now.** Pics adds layer editing, one-click background and object removal, and an inspiration gallery.

**Creatives:** Google Flow (with extra tools for AI Pro and Ultra), and partner apps including Adobe, Comfy and Figma Weave, per Google.

**Developers and companies:** the Gemini API (paid tier only), Google AI Studio (with a paid API key or an AI Pro/Ultra subscription), Google Antigravity, and Gemini for business on Google Cloud, where Google says it's generally available. The developer guide notes that existing `generateContent` code keeps working when you switch the model ID.

## Who It Matters For

**Marketers and small businesses.** Transparent product cutouts, exact brand colors and editable text are the cleanup jobs people have been doing by hand after generating an image. Nano Banana 3 targets exactly that step.

**People who build slides and docs in Google Workspace.** If your company is on Business Standard or above, image generation in Slides and Docs is getting noticeably more editable over the next week or two, as long as you work in English.

**Developers.** Layered SVG and mask-based editing make "edit this banner" features more practical to build, at roughly 3 cents per 1K image (1.7 cents in Batch). For text workloads, our [LLM API cost calculator](/tools/llm-api-cost-calculator/) covers Google's Gemini 4 models.

**Anyone worried about fake images.** Every Nano Banana 3 output carries Google's invisible SynthID watermark and C2PA Content Credentials, and you can check an image in the Gemini app, Search, Gemini in Chrome, or SynthID Detector. That's similar in spirit to OpenAI's text watermark (see our [ChatGPT watermark explainer](/trends/chatgpt-text-watermark-explained/)), with the same caveat: a watermark can show an image came from Google's tools, but a missing one doesn't prove a picture is real.

## What to Do Now

1. **Casual users:** open the Gemini app or Google Search and try an edit you'd normally avoid, like changing one object's color or removing a background. That's where this version is supposed to be better.
2. **Workspace admins:** there's no separate admin switch for this update, per Google. If Pics is on for your users, the upgrade arrives with Rapid or Scheduled Release (from December 15). Let non-English teams know the new features may not show up for them yet.
3. **Developers:** switch your model ID to `gemini-nano-banana-3` in a test branch and compare costs at the resolution you actually ship. Use Batch for anything that doesn't need an instant result, since it's half price.
4. **Designers:** test the layered SVG output on one real asset and see how much cleanup it saves before you change your workflow.

## FAQ

**When was Nano Banana 3 released?**
Google announced it on December 8, 2026, rolling out globally starting that day. The Google Cloud and API launch post is dated December 9.

**Is Nano Banana 3 free?**
In the Gemini app and Google Search, adults 18+ can use it, with limits that depend on your subscription. In the Gemini API there's no free tier.

**How much does Nano Banana 3 cost in the API?**
Per Google's pricing page: $0.0336 per 1K image, $0.0504 per 2K image, $0.113 at 4K and $0.3402 at 8K, with Batch mode at half those prices.

**What's the difference between Nano Banana 3 and Nano Banana 2.1?**
Same per-image prices at 1K to 4K. Nano Banana 3 adds object-level editing, layer splitting, hex-code colors, transparent backgrounds, layered SVG output and an 8K tier, per Google.

**Can Nano Banana 3 make transparent PNGs?**
Yes. In the API you set the background to "transparent" with PNG output, per Google's developer guide; the Gemini app and Pics offer it as an option too.

**Are Nano Banana 3 images watermarked?**
Yes. Every image gets an invisible SynthID watermark and C2PA Content Credentials.

## Final Thoughts

Nano Banana 3 isn't pitched as a leap in how pretty images look. It's pitched as the point where AI image tools start behaving like design tools: layers, exact colors, editable text, clean cutouts. Google hasn't published benchmarks or usage caps, so how well that works on messy real-world images is still an open question, and independent comparisons should follow over the next few weeks. If you follow Google's model lineup, our [Gemini 4 Argon explainer](/trends/gemini-4-argon-explained/) covers the text side, and our [Google Workspace MCP explainer](/trends/google-workspace-mcp-ai-agents-explained/) covers how AI agents will reach Workspace data.

Sources: [Google: Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) (Dec 8, 2026), [Google: Nano Banana 3 in the Gemini app](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) (Dec 8, 2026), [Google: Nano Banana 3 in Search](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/) (Dec 8, 2026), [Google Workspace Updates: Google Pics upgrades to Nano Banana 3](https://workspaceupdates.googleblog.com/2026/12/google-pics-upgrades-to-nano-banana-3-with-layer-editing-one-click-image-tools-and-visual-inspiration.html) (Dec 8, 2026), [Google Cloud: Announcing Nano Banana 3](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3) (Dec 9, 2026), [Google Cloud: Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3), [Gemini Developer API pricing](https://aistudio.google.com/docs/pricing). All checked December 11, 2026.
