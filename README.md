# BriefReady — Evidence-Grounded Project Brief Review
**Team:** Diamond (Solo Builder: Disha Pandurang Patil)  
**Hackathon:** CodeEncoders Hackathon — Round 2 (The Build)  
**Live Demo:** https://dishapatil861-dot.github.io/briefready-diamond/

## Problem Statement
Clients often send vague, incomplete project requests using subjective words like *"modern"*, *"simple"*, or *"ASAP"*. Developers either make silent assumptions that lead to scope creep or spend cycles chasing basic missing details.

## What BriefReady Does (End-to-End Core Workflow)
1. **Raw Request Ingestion:** Paste any rough client message or test with 3 built-in real-world presets.
2. **Evidence-Grounded Breakdown:** Separates **Confirmed**, **Unclear**, and **Missing** items with exact phrase-level citations from the original message.
3. **Ambiguity Detection:** Automatically highlights subjective buzzwords (*modern, quickly, clean, ASAP, scalable*, etc.) inline.
4. **Zero-Assumption Editable Draft Brief:** Populates a structured brief where every unspecified parameter is explicitly marked **"To be confirmed"**—never guessed.
5. **Deliverables Checklist & Prioritized Client Questions:** Generates `P1 (High)` and `P2 (Medium)` clarification questions and an editable checklist with one-click copy.

## Tech Stack
- **Frontend:** HTML5, CSS3 (Responsive Split-Pane Grid), Vanilla JavaScript
- **Analysis Engine:** Deterministic sentence segmentation, regex signal extraction (budget, timeline, platforms, features), and ambiguity rule matching
- **Hosting:** GitHub Pages (Zero login, instant browser execution)

## Planned Round 3 Improvements
1. **Adaption AI Hybrid LLM Grounding:** Multi-paragraph RFP parsing with character-offset evidence citations.
2. **Client Reply Re-Ingest & Diff Tracker:** Automatically resolves `"To be confirmed"` fields when a client replies and highlights scope changes.
3. **Domain Presets & Client Sign-Off Export:** Industry-specific templates (Web, Mobile, SaaS) with clean sign-off PDF/Markdown export.
