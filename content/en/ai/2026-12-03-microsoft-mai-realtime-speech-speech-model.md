---
title: "Microsoft MAI Realtime speech-to-speech model: how it compares to OpenAI"
date: 2026-12-03T21:35:18+0900
draft: false
author: "Jake Park"
categories: ["ai"]
tags: ["subtopic-ai", "microsoft", "mai", "realtime"]
description: "Microsoft MAI Realtime costs $0.01/min vs OpenAI's $0.05 — a 5x price gap that saves enterprises hundreds of thousands annually. Here's how they compare."
image: "/images/20261203-microsoft-mai-realtime-speech.webp"
faq:
  - question: "How much cheaper is MAI Realtime compared to OpenAI per minute?"
    answer: "Microsoft MAI Realtime 1 is priced at $0.01 per audio minute, while OpenAI's GPT-Live-1 costs $0.05 per minute — making it 80% cheaper at the base rate. However, if calls involve heavy reasoning, the effective cost can climb to around $0.03/minute, which narrows the gap."
  - question: "Can I swap MAI Realtime into my existing voice agent without rewriting everything?"
    answer: "Microsoft has declared OpenAI Realtime API compatibility, so in theory you can swap the endpoint and test it without major code changes. That said, the model is still in limited preview and production use is explicitly prohibited under current Azure preview terms."
  - question: "Is Microsoft's voice model actually end-to-end or just stitched-together APIs?"
    answer: "MAI Realtime 1 is a native speech-to-speech model — it takes audio in and returns audio out as a single system, not a pipeline of transcription plus LLM plus text-to-speech. That architecture matters because cascaded systems lose prosody and stack up latency at every handoff."
  - question: "What's the catch with MAI Realtime being so cheap right now?"
    answer: "The model is still in limited preview with no published benchmark scores, latency figures, or confirmed language support counts as of late November 2026. Microsoft explicitly prohibits production use under current Azure preview terms, so it's a 'test it, don't ship it' situation."
  - question: "Does reasoning mode on MAI Realtime cost extra on top of the per-minute fee?"
    answer: "Yes — MAI Realtime 1 uses a two-layer architecture where a reasoning engine handles complex requests and is billed separately at $1 per million input tokens and $5 per million output tokens. On reasoning-heavy calls, this can push the effective cost to roughly $0.03 per minute."
---

Voice AI just got dramatically cheaper. On November 17, 2026, Microsoft launched MAI Realtime 1 at Ignite in San Francisco — priced at $0.01 per audio minute, one-fifth the cost of OpenAI's GPT-Live-1 at $0.05/minute. That's not a rounding error. At enterprise call volumes, the gap becomes hundreds of thousands of dollars annually.

The Microsoft MAI Realtime speech-to-speech model is the first native voice model from Microsoft's MAI group — not a wrapper around transcription plus LLM plus TTS, but a single end-to-end system that takes audio in and returns audio out. That architectural shift matters as much as the pricing.

For teams running production voice agents, this announcement lands at a consequential moment. OpenAI's Realtime API has been the default choice since late 2024, but the cost ceiling has quietly blocked enterprise-scale deployments. Customer service operations averaging 5,000 calls per day at four minutes each would spend over $1,000 daily on GPT-Live-1 session fees alone, [according to data from DataStudios](https://www.datastudios.org/post/microsoft-mai-realtime-1-speech-to-speech-0-01-per-audio-minute). MAI Realtime 1 cuts that to roughly $210.50.

But cheap doesn't mean ready. The model is still in limited preview. Benchmark scores are absent. Production use is explicitly prohibited under current Azure preview terms.

> **Key Takeaways**
> - Microsoft MAI Realtime 1 launched November 17, 2026, priced at $0.01/minute base — 80% cheaper than OpenAI's GPT-Live-1 at $0.05/minute.
> - The model uses a two-layer architecture: a fast conversational component for routine turns and a reasoning engine for complex requests, billed separately at $1/million input tokens and $5/million output tokens.
> - Reasoning-heavy calls can push effective cost to roughly $0.03/minute, narrowing (but not eliminating) the pricing advantage over competitors.
> - No independent benchmark scores, latency figures, or supported language counts have been published as of late November 2026.
> - MAI Realtime 1 declares OpenAI Realtime API compatibility, meaning existing voice agent deployments can test it via a simple endpoint swap.

---

## Background & Context

The enterprise voice agent market has been building pressure for two years. Contact centers started deploying AI voice agents seriously in 2024, mostly on cascaded stacks — separate speech-to-text, a large language model, then text-to-speech stitched together. Those systems are fragile. Latency compounds across each handoff. Prosody gets lost between transcription and synthesis.

OpenAI's Realtime API, released in late 2024, changed the baseline by processing audio natively. But the pricing reflected early-mover positioning. GPT-Realtime-2.1 High runs approximately $10.75/hour, or about $0.18/minute, [according to Artificial Analysis benchmarks cited by BERI](https://www.beri.net/article/microsoft-mai-realtime-1-speech-to-speech-0-01-per-minute-limited-preview-foundry-vs-gpt-realtime-openai-realtime-api-compatible-contact-center-cost-model). Google entered the space with Gemini Flash Live at $1.75/hour and later brought Gemini 3.8 Live down to $0.84/hour.

Microsoft's MAI group spent most of 2025 and early 2026 developing native voice capability rather than licensing OpenAI's models for voice use cases — a notable strategic separation given the two companies' broader partnership. MAI Realtime 1 is the first public output of that effort.

The November 17 Ignite announcement came alongside six other new AI models from Microsoft, all positioned around price-performance rather than raw capability claims. That framing is deliberate. The enterprise AI market in late 2026 isn't asking "can it reason?" It's asking "can we afford to run this at scale?"

Early testing access went to Agoda and Reservations.ai — both companies with high-volume, repetitive voice interaction patterns that make cost-per-minute the dominant variable. Planned integrations with Dynamics 365 Contact Center and Dragon Copilot suggest Microsoft's primary target is existing enterprise customers already in the Microsoft stack, not greenfield deployments.

---

## Main Analysis

### The Pricing Math at Enterprise Scale

The headline $0.01/minute figure needs unpacking. That rate covers routine conversational turns handled by the fast layer. When calls require lookups, complex reasoning, or multi-step tasks, the reasoning engine activates — billed at $1/million input tokens and $5/million output tokens.

[According to BERI's analysis](https://www.beri.net/article/microsoft-mai-realtime-1-speech-to-speech-0-01-per-minute-limited-preview-foundry-vs-gpt-realtime-openai-realtime-api-compatible-contact-center-cost-model), lookup-heavy calls can push effective cost to around $0.03/minute — three times the base rate. That's still dramatically below OpenAI's $0.18/minute for GPT-Realtime-2.1 High, but the gap narrows in complex workflows. For simple booking confirmations and FAQ-style interactions, $0.01 holds. For agentic calls requiring real-time data retrieval and decision branching, model selection gets more nuanced.

The practical implication: call type classification matters. Routing simple calls to MAI Realtime 1 and reserving more capable (or more expensive) models for complex escalations could become a standard architecture pattern by mid-2027.

### Architecture: Two Layers vs. Cascaded Stacks

MAI Realtime 1's design eliminates the transcription-LLM-TTS pipeline that most enterprise voice systems still run. Audio goes in; audio comes out. The fast conversational layer handles routine dialogue with minimal latency. The reasoning engine handles complexity.

Microsoft claims this eliminates noticeable latency gaps during layer handoffs — a known problem in multi-component voice stacks where the pause between hearing a question and generating a response feels unnatural. No published latency numbers exist yet to verify this claim, which is a meaningful gap.

For comparison: OpenAI's Realtime API processes audio natively as well, and has the advantage of two years of production refinement. Developers on GPT-Realtime-2.1 know what latency to expect. With MAI Realtime 1, they're working partially blind until Microsoft publishes figures or the preview opens wider.

### The Benchmark Gap Problem

Worth flagging directly. Microsoft claims MAI Realtime 1 outperforms GPT Realtime 2.1 on Big Bench Audio, τ-Voice, and internal Dynamics 365 tests. But [as DataStudios notes](https://www.datastudios.org/post/microsoft-mai-realtime-1-speech-to-speech-0-01-per-minute-limited-preview-foundry-vs-gpt-realtime-openai-realtime-api-compatible-contact-center-cost-model), no actual benchmark scores were published. The model page showed benchmark slots rendering as zero as of November 23, 2026. Artificial Analysis hasn't listed it on their independent leaderboard.

For engineers evaluating this for production, that's a red flag — not a disqualifier, but a gap that demands internal testing before any commitment.

### Comparison: MAI Realtime 1 vs. The Voice AI Field

| Feature | MAI Realtime 1 | GPT-Realtime-2.1 High | Gemini 3.8 Live |
|--------|---------------|----------------------|-----------------|
| Base price/minute | $0.01 | ~$0.18 | ~$0.014 |
| Architecture | Native audio (2-layer) | Native audio | Native audio |
| Independent benchmarks | None published | Available (Artificial Analysis) | Available |
| Production-ready | No (preview only) | Yes | Yes |
| OpenAI API compatible | Yes | Native | No |
| Enterprise integrations | Dynamics 365 (planned) | Broad ecosystem | Google Workspace |
| Data residency terms | Unspecified | Documented | Documented |
| Best for | High-volume simple interactions | Complex, latency-sensitive production | Cost-performance balance |

The table tells a clear story. MAI Realtime 1 wins on price — even against Gemini 3.8 Live, which at $0.014/minute is now the nearest competitor. But it loses on maturity, documentation, and production readiness. GPT-Realtime-2.1 High is the proven option; you're paying for certainty.

One additional concern: Microsoft's preview terms explicitly prohibit production and live-environment use. Data retention and residency terms remain unspecified, and Modified Abuse Monitoring is unavailable for models released after November 1, 2026 — a compliance consideration for regulated industries like healthcare and financial services.

---

## Practical Implications: Who Moves First, and When

The core challenge isn't whether MAI Realtime 1 is cheaper. It is. The challenge is that enterprise voice deployments can't absorb uncertainty about latency, language support, rate limits, and compliance terms. Those gaps aren't minor — they're the actual decision variables.

**Scenario 1 — High-volume, low-complexity call centers (e.g., booking confirmations, order status):** This is the clearest fit. Agoda and Reservations.ai are already testing for a reason. If call scripts are constrained and reasoning layer activation is predictable, the cost math strongly favors MAI Realtime 1 over both OpenAI and Gemini. *Recommendation:* Register for Foundry limited-access preview now. Test with synthetic call data. Build cost projection models using both base and reasoning-layer pricing scenarios.

**Scenario 2 — Existing OpenAI Realtime API deployments:** The declared API compatibility means an endpoint swap is technically possible. That's a low-friction path to benchmarking cost and quality in parallel. *Recommendation:* Don't swap production. Run shadow traffic on MAI Realtime 1 during the preview window to gather real latency and quality data before Microsoft publishes official figures.

**Scenario 3 — Regulated industries (healthcare, finance):** The missing data residency terms and compliance gaps are blockers today. *Recommendation:* Watch the public preview launch announcement closely. Expect Microsoft to clarify compliance posture then — that's historically how they've handled Azure AI preview-to-GA transitions.

**What to watch:** Public preview launch date (no announcement yet), first independent latency benchmarks from Artificial Analysis or similar, and whether Dynamics 365 Contact Center pricing differs from standard Foundry rates.

---

## Conclusion & Future Outlook

Microsoft's MAI Realtime speech-to-speech model versus OpenAI comes down to a straightforward trade-off in late 2026: price certainty versus deployment certainty. MAI Realtime 1 offers an 80-95% cost reduction depending on call complexity, with architecture that matches OpenAI's native audio approach. But it lacks the documentation, independent validation, and production clearance that mature enterprise deployments require.

**Key recap:**
- $0.01/minute base rate, rising to ~$0.03 on reasoning-heavy calls
- No published benchmarks or latency figures as of late November 2026
- OpenAI API compatibility makes parallel testing low-effort
- Compliance and data residency terms remain unresolved for regulated industries

Over the next 6-12 months, expect Microsoft to push toward general availability with Dynamics 365 integration — which will force OpenAI to respond on pricing. If Artificial Analysis picks up MAI Realtime 1 on their leaderboard and the numbers hold up, it becomes very difficult to justify GPT-Realtime-2.1 pricing for high-volume, constrained-script applications.

This approach can fail when call complexity is underestimated. Teams that project $0.01/minute without modeling reasoning-layer activation rates are going to see budget surprises. Build the full cost model before committing.

The clearest action right now: register for the Foundry preview, run shadow traffic against your existing voice stack, and build the cost model before the public launch. Don't wait to start gathering data.

What's the highest-cost voice workflow in your current stack — and have you calculated what $0.01/minute would actually save?

## References

1. [Microsoft unveils MAI Realtime 1, a speech-to-speech AI model costing just $0.01 per audio minute](https://gadgetbond.com/microsoft-mai-realtime-1/)
2. [MAI Realtime 1 at $0.01/min: What a Phone Minute Costs — wpnews](https://wpnews.pro/news/mai-realtime-1-at-0-01-min-what-a-phone-minute-costs)
3. [Microsoft Unveils Seven New AI Models Pitched for Price-Performance on Nov 17 – Archyde](https://www.archyde.com/microsoft-unveils-seven-new-ai-models-pitched-for-price-performance-on-nov-17/)


---

*Photo by [Steve A Johnson](https://unsplash.com/@steve_j) on [Unsplash](https://unsplash.com/photos/a-computer-circuit-board-with-a-brain-on-it-_0iV9LmPDn0)*
