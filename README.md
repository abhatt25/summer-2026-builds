# Aarush Bhatt — Summer 2026 Builds

I'm a public policy major at GWU, not a CS major. Everything below was built this summer using Claude (Cowork and Claude Code) as the build partner, on a personal laptop, mostly for my own daily use. Some of it is running daily; some is honestly in progress. This page is the real state of the work.

## Forecasting the Future 2026 — Bridgewater × Global Citizen · *submitted August 2026*

Bridgewater's open macro-forecasting competition: how national industrial policy ("Modern Mercantilism") collides with AI over the next decade. I wrote ten binary, resolvable forecasts with calibrated probabilities — US tariff rates, US–China trade, WTO dispute resolution, geoeconomic-confrontation risk, US fiscal and industrial policy, enterprise AI adoption — each backed by base-rate analysis and a sourced evidence appendix (20 references, 10 pages). I owned the forecasts, probabilities, and framework; Claude Code built the Python toolkit (base rates, calibration, Monte Carlo), and an adversarial review pass moved four of my probabilities before I submitted. The forecasts resolve between 2027 and 2029, so it doubles as my first real calibration dataset.

## AI macro & markets research desk · *ongoing*

A research-first workflow that turns fast-moving news and company filings into dated, evidence-tagged market calls, each verified against primary sources (SEC EDGAR, Bigdata.com) and pressure-tested through the LLM Council before anything is recorded. Built to practice the discipline, not to trade — the near-term output is a compounding dataset of calls I can score later.

## Client work — Markan Law (immigration firm) · *in progress*

Summer internship: SEO and technical audit of the firm's website, followed by a full redesign built as a hand-coded design system (two major iterations, WCAG AAA contrast verified before any CSS was written). **[Read the full case study →](markan-law-case-study.html)**

## Shhhh — fully local dictation for macOS · *in progress, started July 2026*

A free, private replacement for Wispr Flow ($15/mo, cloud-based). Hold a hotkey anywhere in macOS, speak, release, and cleaned-up text appears at the cursor. The pipeline: global hotkey listener → mic capture → local speech-to-text (Parakeet on Apple Silicon) → local LLM cleanup that removes filler words and fixes punctuation → text injection into whatever app is focused. No audio or text ever leaves the laptop. Being built phase-by-phase with Claude Code; the repo goes public when Phase 3 (menu bar app + personal dictionary) is done.

## Agentic OS — personal AI infrastructure · *running daily*

A self-hosted stack that runs my day-to-day AI usage:

- **LiteLLM gateway** (Docker): one endpoint that routes every app I build through per-app API keys, so each tool gets its own budget and any model can be swapped in without code changes.
- **Usage hub**: a Postgres sidecar that tracks spend per key, surfaced in a dashboard tab. Built it because you can't optimize token costs you can't see.
- **Hermes agent**: an autonomous agent with written guardrails (a SOUL.md it must follow), token budgets, persistent memory, and custom skills for organizing my Obsidian vault.
- **LLM Council**: a multi-model deliberation tool (forked from karpathy/llm-council) where several models debate a question and a chairman model synthesizes the answer. I use it for market research on venture ideas.
- **Cockpit**: a Next.js dashboard showing agent runs, approvals, health checks, and usage.
- **Telegram bot**: the same agent, reachable from my phone, locked to my user ID.

## Obsidian second brain · *running daily*

A seven-area vault (life, academics, extracurriculars, ventures, automation, resources, meta) with machine-readable instruction files so AI agents can file notes, follow naming conventions, and do mechanical work while I make the decisions.

## The one that didn't ship — AuraLog

A migraine-tracking web app I built through 13 iterations, then killed after market research (run through the LLM Council) showed the market was saturated by better-funded incumbents. Killing it taught me more than shipping it would have: validate demand before polishing a product. That lesson now drives my current venture work, where I interview real buyers before building anything.
