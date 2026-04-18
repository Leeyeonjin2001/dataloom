# Dataloom

> Weaving messy enterprise data into your workflow.

**Built with Opus 4.7 — Claude Code Hackathon (Apr 21–26, 2026)**

## The Problem

Enterprise data is unstructured. Sales, operations, and product teams each 
store data in their own formats, in their own silos. When a company wants 
to adopt AI, the first wall isn't "what AI to use" — it's "our data and 
our ways of working don't line up."

I see this every day as an AX (AI Transformation) consultant. The biggest 
bottleneck isn't the AI. It's that combining **the data** and 
**the practitioner's knowhow** takes weeks, because practitioners are too 
busy to respond in time.

## The Approach

Dataloom turns your workflow definition into a "loom" — a structured frame 
that messy data threads can be woven into.

Inspired by Karpathy's AutoResearch pattern: instead of waiting for human 
review on all 100 items, humans review only the 20 that matter 
(low-confidence cases). AI handles the rest.

### Core design principles

- **Cost-conscious**: Opus 4.7 for complex workflow parsing, 
  Haiku 4.5 for bulk classification
- **Graceful fallback**: AI + keyword dual parsing — the demo never stalls
- **Built on real consulting problems**: dummy data modeled on three 
  years of real AX engagements

## Foundation

This hackathon project builds on prior research in 
[embition-PoC](https://github.com/Leeyeonjin2001/embition-PoC), where the 
core workflow → classification pipeline was first validated on telecom 
and e-commerce datasets.

During the hackathon (Apr 21–26), dataloom will:
1. Integrate Opus 4.7 as the Coordinator model
2. Run a 4-model comparison (Opus / Opus 4.7 / Sonnet / Haiku)
3. Unify the workflow schema across domains
4. Ship a clean, single-screen demo

## Status

🚧 Under active development during the hackathon week.

— Yeonjin Lee (@Leeyeonjin2001), Blast
