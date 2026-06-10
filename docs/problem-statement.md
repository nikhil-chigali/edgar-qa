# EDGAR QA — Problem Statement

## The Domain

Institutional investment research runs on primary source documents — SEC filings (10-Ks, 10-Qs), earnings transcripts, regulatory disclosures. An analyst covering a company is responsible for tracking everything that company discloses: every risk factor update, every segment revenue line, every change in management's language about their business. For a portfolio of 15 companies across five years of filings, that is thousands of pages per analyst per year.

The product of this work is not the reading itself. It is the distilled judgment that comes after — a one-page thesis a portfolio manager can act on. The reading is a prerequisite, not the deliverable.

## The Bottleneck

Roughly half of every analyst's workweek is spent on document intake: opening filings, scanning for the sections they care about (MD&A, risk factors, segment disclosures), extracting relevant passages, and comparing them year-over-year. This intake step is:

- **Repetitive across individuals.** Multiple analysts at the same firm read the same Apple 10-K every January. The work is duplicated but the output is not shared.
- **Unscalable with headcount.** Hiring more analysts does not reduce per-analyst intake burden — it scales linearly with coverage.
- **Necessary but not differentiating.** No firm earns a reputation by reading filings faster. Reputation comes from what analysts conclude after the reading is done.

The bottleneck does not sit at the analysis step. It sits at the step before it.

## What an Analyst Actually Needs

When an analyst asks a question about a filing, they need three things:

1. The answer — grounded strictly in what the document says, not inferred from general knowledge.
2. The citation — the specific filing and page so they can verify it themselves in thirty seconds.
3. The underlying passage — visible immediately, not a click away.

A system that produces confident answers without grounding them in the source document is worse than no system at all. In an environment where a single bad call damages client trust, a plausible-sounding hallucination is a liability, not a feature.

The bar here is not "useful most of the time." It is: *every claim the system makes must be verifiable by the analyst in under a minute.*

## The Build

**edgar-qa** is a browser-based internal tool that lets analysts query a curated corpus of SEC filings in plain English and get cited, grounded answers they can trust enough to base downstream analysis on.

The initial corpus covers 10-K filings for Apple, Amazon, Alphabet, Microsoft, and NVIDIA across fiscal years 2021–2025 — five companies, five years, roughly 50 documents. This is a deliberately bounded scope: small enough to build and evaluate rigorously, large enough to support the multi-year, cross-company comparisons that make up a typical analyst question.

Example questions the system needs to handle:

1. *Across Apple's 2021–2025 10-Ks, how did the revenue mix between iPhone, Services, Mac, iPad, and Wearables change, and which category appears to have contributed most to any mix shift?*
2. *For Amazon, compare AWS operating income and margin against North America and International from 2021–2025. In which years did AWS appear to fund losses or weaker profitability elsewhere?*
3. *How did NVIDIA describe demand drivers, customer concentration, and supply constraints for its Data Center business from fiscal 2021 through fiscal 2025?*
4. *Across Microsoft's 2021–2025 filings, what changed in the way the company describes Azure, AI infrastructure, and cloud capacity constraints?*
5. *For Alphabet, how did Google Search, YouTube ads, Google Network, subscriptions/platforms/devices, and Google Cloud revenue trends differ across the available 10-Ks?*
6. *Which of the five companies added, removed, or materially changed risk-factor language related to AI, cloud infrastructure, export controls, supply chain concentration, or regulation between 2021 and 2025?*
7. *For Apple and NVIDIA, what do the filings say about supplier concentration or dependence on third-party manufacturing, and did the wording become more or less urgent over time?*
8. *Compare capital expenditures and purchase commitments for Microsoft, Alphabet, Amazon, and NVIDIA. What do the filings imply about the scale and timing of AI/cloud infrastructure investment?*
9. *For each company, summarize the most important geographic revenue exposures disclosed in the latest 10-K, then identify any year-over-year changes that could matter to an analyst.*
10. *If an analyst asks whether the filings prove that generative AI improved margins for any of these companies — what evidence exists in the corpus, and where should the system refuse to infer beyond the filings?*

That last question is load-bearing. The system must know where the corpus evidence ends and inference begins, and it must say so explicitly.

## Constraints

- **Corpus:** SEC EDGAR filings (public domain). No external data sources — no news, no social, no alternative data.
- **Grounding requirement:** Every claim cites a specific filing and page. The underlying passage is shown inline.
- **Hallucination posture:** If the answer is not in the corpus, the system says so. Silence is preferable to confabulation.
- **Users:** ~40 analysts, authenticated via work email.
- **Infrastructure:** Small/medium cloud footprint with no dedicated ops team.
- **Scope:** Internal only. No billing, no mobile app, no stock recommendations.

## Definition of Done

A pilot group of five senior analysts uses the system for one week and reports saving at least three hours per analyst. If yes, the system rolls out firm-wide.

---

*This project is a production-grade RAG system built for a domain where accuracy is not negotiable. The interesting engineering challenges are not the standard ones — vector search, chunking strategy, embedding choice. They are the trust ones: how do you build a retrieval system that an expert can verify, that knows the boundary of what it knows, and that fails loudly rather than quietly?*