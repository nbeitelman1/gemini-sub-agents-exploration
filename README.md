# Gemini Sub-Agents Exploration

**Can Google Gemini replace parts of a working voice pipeline — and run as cheap sub-agents underneath an existing orchestrator?**

This repo publishes a December 31, 2026 research pass that tested that question stage by stage, with prices and limits verified live against Google's own documentation.

## What was explored

Two workloads:

- **A voice-recording pipeline** — 0.5–3 hour recordings currently handled locally with WhisperX large-v3, pyannote diarization, and ECAPA enrolled-voice matching, plus custom glossaries, song identification, and in-depth summary notes.
- **A personal-assistant sub-task farm** — summarization, triage, drafting, classification, and research help, where a cheaper/faster worker model could take load off a primary model.

For each pipeline stage the research asked: can Gemini do it, partially do it, or not do it at all — and what does it cost?

## What was learned

- **Transcription: can-do, and cheap.** `gemini-transcribe-1` (released 2026-12-10) handles up to 8 hours per request with word-level timestamps, at roughly **$0.19 per audio hour**, and beats Whisper large-v3 on shared benchmarks (AA-WER v2: 2.18% vs 4.1%).
- **Diarization: partial, with a hard trap.** Native diarization caps at **15 minutes and 8 speakers**. A 3-hour file means 12 chunks with no documented way to keep speaker labels consistent across them.
- **Enrolled-voice identification: cannot.** No Gemini audio API offers enrollment, voiceprints, speaker embeddings, or matching against reference clips. Labels are anonymous per-request `spk:N`. Local pyannote + ECAPA stays.
- **Song ID: cannot via the API.** Gemini can detect and describe music. It has no fingerprint-database lookup for title/artist/album. The song recognition in the Android app is a consumer feature, not an API.
- **Small-task sub-agents: can-do — and you don't need a new framework.** Direct API calls with structured output and function calling from an existing orchestrator beat adopting ADK or Gemini CLI for this job. `gemini-3.5-flash-lite` runs a typical 1k-in / 500-out task for ~$0.0016 standard, ~$0.0008 on Batch/Flex. Pure classification on the Decisions API is ~$0.0001 per task.
- **Privacy is tier-dependent.** Paid projects are contractually not used to improve Google products. Free-tier traffic is — and may be human-reviewed. Personal voice recordings belong on paid only, never free.

## Verdict

> Gemini is a genuine fit as a cheap transcription engine and as the small-task worker tier — and it is **not** a replacement for the diarization, enrolled-voice, or song-ID stages of a local pipeline.

Cheapest sensible configuration (paid project): Transcribe 1 for transcription (~$0.20/audio hour including a Flash-Lite summary), local pyannote + ECAPA for diarization and identity, a fingerprint service for songs, Flash-Lite + Batch/Flex for sub-tasks, Decisions API for classification.

## Traps worth knowing before you build

- Flash prices doubled on **2027-01-01** — any December budget for `gemini-3.8-flash` is already wrong.
- Deprecated model IDs are **silently re-routed** to different models at different prices. Pinning an old ID no longer pins behavior or cost.
- Thinking tokens are billed as output on every model. Leave `thinking_level` high on worker tasks and a "cheap" task costs several times its visible output.
- Transcribe models have **no Batch/Flex discount** and no caching.

Full evidence, capability table, cost tables, and sources: **[REPORT.md](REPORT.md)**

## Contents

- `REPORT.md` — full scrubbed write-up: capability table, per-hour and per-task costs, ADK / Gemini CLI assessment, data-handling terms, and 12 traps
- `LICENSE` — MIT

## Author

Nathan Beitelman — Senior Software Engineer III. Research conducted December 31, 2026; prices and limits are December 2026 figures unless a 2027 change date is stated in the report.
