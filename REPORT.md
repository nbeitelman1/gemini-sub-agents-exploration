# Gemini as Sub-Agents — Full Research Report

> Published research write-up. Originally researched December 31, 2026 against a generic personal voice-pipeline workload (0.5–3 hour recordings, local WhisperX + pyannote + ECAPA stack) and a generic assistant sub-task workload. No personal data, account details, or credentials are included. Prices and limits are December 2026 figures unless a 2027 change date is stated.

---

## Summary

**Verdict in one line: Gemini is a genuine fit as a cheap transcription engine and as the small-task worker tier — and it is NOT a replacement for the diarization / enrolled-voice / song-ID stages of the local pipeline.**

- **Transcription: can-do, and cheap.** The dedicated model is now `gemini-transcribe-1` (released 2026-12-10): up to **8 hours per request**, word-level timestamps to 8 hours, 93 languages, **~$0.19 per audio hour** at Google's own estimate — and on shared benchmarks it beats Whisper large-v3 (AA-WER v2: **2.18% vs 4.1%**). Your 0.5–3 h files fit in one request for plain transcription.
- **Diarization: partial, with a hard trap.** Transcribe 1 diarizes **only recordings ≤15 minutes, ≤8 speakers** (its predecessor allowed 30 min). A 3-hour recording means 12 chunks, and nothing in the docs carries speaker labels consistently across chunks. General Gemini models diarize by prompt with no such stated cap, but that is timbre-plus-content inference, not voiceprint clustering — pyannote-class tools win on overlap, similar voices and long gaps.
- **Enrolled-voice identification: cannot.** No Gemini transcription/audio API offers enrollment, voiceprints, speaker embeddings, or matching against reference clips. Its parameter list is only language hints, custom vocabulary, and mode. Keep pyannote + ECAPA for this stage — it is the one stage Gemini structurally cannot take over.
- **Song ID: cannot (via API).** The API can *detect/describe* music and non-speech sound; it has no documented fingerprint-database lookup for title/artist/album. The song recognition people see in the Android Gemini app is Google Song Search, a consumer-app feature, not an API. Keep a fingerprint service (Shazam/ACRCloud-class).
- **Small-task sub-agents: can-do, cheapest sensible tier is Flash-Lite, not Flash.** `gemini-3.5-flash-lite` at **$0.30 / $2.50 per 1M tokens** (Batch/Flex half that) does a typical 1k-in/500-out task for **~$0.0016 standard, ~$0.0008 batch**. For pure classification, `gemini-decision-2` at $0.10/M input and zero output tokens is ~$0.0001/task. You do **not** need ADK or Gemini CLI to use Gemini as workers from an existing orchestrator — direct API calls with structured output / function calling are the simpler path.
- **Two dated traps dominate a decision made today:** (1) `gemini-3.8-flash` / `3.6-flash` prices **double tomorrow, 2027-01-01**, from $0.75/$3.75 to $1.50/$7.50 — budget at the 2027 rate; (2) model IDs churn fast — `gemini-2.5-pro` and `gemini-2.5-flash` have been silently re-routed to other models since 2026-12-01 and billed at the target's rates.
- **Privacy:** on a **paid** project Google contractually does **not** use prompts/files/responses to improve its products; on the **free** tier it does, and human reviewers may read them. Paid still retains abuse-monitoring logs for **55 days**. For personal voice recordings, paid tier only — never free.

Confidence: pricing, transcribe limits, audio limits and rate-limit structure were **verified live** on Google's own AI Studio docs on 2026-12-31. Accuracy, ADK/CLI status and deprecation details are **index** sources, cross-checked across ≥2 independent sources each where noted.

---

## Findings

### Part A — Gemini API audio input: models, duration, formats

**Two different routes exist, with different caps — do not conflate them:**

1. **General audio understanding** (multimodal models answering prompts about audio):
   - Supported on Gemini 4 Carbon / Neon / Hydrogen / Helium, `gemini-3.8-flash`, `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, `gemini-3.1-pro-preview`, and legacy 2.5 models. Documented uses: describe/summarise/Q&A, transcription and translation, speaker diarization, emotion detection in speech and music, analysing segments by timestamp. [verified live — https://aistudio.google.com/docs/audio ; index — https://firebase.google.com/docs/ai-logic/analyze-audio]
   - **Max 9.5 hours of audio per prompt**; downsampled to **16 Kbps**; multi-channel audio **combined to a single channel** (stereo information is lost). [verified live — https://aistudio.google.com/docs/audio]
   - Formats: WAV, MP3, AIFF, AAC, OGG, FLAC, MPEG, M4A, L16, Opus, ALAW, MULAW, WebM. Inline requests capped at 20 MB total; larger files via the Files API (uploaded files expire after 48 hours). [verified live — https://aistudio.google.com/docs/audio]
   - **Token-rate discrepancy in Google's own docs:** the audio page states a blanket **32 tokens/second** (1,920/min), while the media-resolution/pricing material states **25 tokens/second for Gemini 3/4 models and 32 for Gemini 2.5**. Cost estimates below use 25 tok/s for Gemini 3/4 and flag the uncertainty. [verified live audio page; index — https://aistudio.google.com/docs/media-resolution?generate-content=true&hl=id]

2. **Dedicated transcription models** (speech-to-text only, no chat/function-calling/caching):
   - `gemini-transcribe-1` (stable, released **2026-12-10**) is current; `gemini-3.5-transcribe` (2026-08-26) is previous generation, still listed, no shutdown date announced, with Google recommending upgrade. [verified live — https://aistudio.google.com/docs/pricing ; https://aistudio.google.com/docs/transcribe ; index — https://cloudinsight.cc/en/blog/gemini-transcribe-1-guide]
   - Transcribe 1: **up to 8 hours per request** for transcription and word-level timestamps; up to 93 languages with auto-detection and code-switching; use `background=True` and poll for 1–8 h recordings to avoid HTTP timeouts. [verified live — https://aistudio.google.com/docs/transcribe]
   - 3.5 Transcribe: up to **1 hour** per request; 30 minutes with diarization or word timestamps. [index — https://jaslam94.github.io/Junaid.GoogleGemini.Net/articles/transcription.html ; https://www.reviewramble.com/models/gemini-3-5-transcribe]

### Part A — Diarization / speaker labeling quality

- **Transcribe 1 native diarization: ≤8 speakers, recordings ≤15 minutes only**, labels are anonymous (`spk:0`, `spk:1`…), verbatim mode required. For longer audio Google's own instruction is: disable diarization or split into ≤15-minute segments. [verified live — https://aistudio.google.com/docs/transcribe]
- 3.5 Transcribe: ≤8 speakers, ≤30 minutes, and Google marks **attribution for 3+ speakers as experimental**. [index — https://llms.ninja/google-deepmind/models/gemini-3-5-transcribe ; https://www.beri.net/article/google-gemini-transcribe-1-live-1-0-19-per-hour-37-percent-cut-15-minute-diarization-limit-no-batch-tier-vs-mai-transcribe-2-5-migration-checklist]
- Transcribe 1's model documentation reportedly warns that beyond 15 minutes with diarization on, expect possible "truncation, speaker over-splitting, or timestamp drift." [index — https://computingforgeeks.com/gemini-transcribe-1-api-test/]
- **General-model diarization is prompt-based inference, not voiceprint analysis.** An independent guide puts it plainly: Gemini "isn't doing pure voiceprint analysis. It uses both how a voice sounds and what is being said," passing participant names/roles in the prompt improves it noticeably, and embedding/clustering tools (pyannote, AssemblyAI) "win decisively" on harder cases — overlapping speech, similar voices, many speakers, speakers re-entering after long silences (which can spawn a new label). [index — https://gemilab.net/en/articles/gemini-api/gemini-api-speaker-diarization-meeting-podcast-guide ; https://sureprompts.com/blog/audio-understanding-gemini-long-context-walkthrough]
- **No published diarization error rate (DER)** from Google for either route was found. Treat quality as unproven for multi-speaker long-form until tested on your own recordings.

### Part A — Transcription accuracy vs Whisper-class models

Evidence is consistent that Gemini's dedicated transcribe models are **at or ahead of Whisper large-v3 on shared benchmarks, with the gap shrinking or reversing on messy real-world audio**:

| Test | Gemini | Whisper large-v3 | Source |
|---|---|---|---|
| AA-WER v2 (Artificial Analysis, ~8 h blended agent/parliament/earnings audio) | Transcribe 1: **2.18%**; 3.5 Transcribe: **2.6%** | **4.1%** | index — https://modelbrief.app/gemini-transcribe/articles/vs-whisper/ ; https://metawhisp.com/blog/gemini-3-5-transcribe-vs-deepgram-whisper/ |
| AMI meeting ES2004a (4 speakers, real meeting), independent test 2026-12-11 | Transcribe 1: **15.39%** WER; errors mostly deletions of overlapping speech; 97.4% of word timestamps within 200 ms | **21.23%** WER; 73.6% timestamps within 200 ms | index — https://computingforgeeks.com/gemini-transcribe-1-api-test/ |
| 14-model test, 4.1 h, 10 languages, 2026-12-07 | 3.5 Transcribe clean speech: **4.6%**; with background voices: **31.6%** | hosted large-v3: 9.2% clean; tuned local faster-whisper: 6.6% clean | index — https://dev.to/denis_domino_39c139e9375b/i-tested-14-speech-to-text-models-on-the-same-4-hours-of-audio-open-data-2829 |

Cautions: Google's headline 2.2% is a clean/blended-benchmark number, **not** a meeting number (15.4% on AMI in independent hands). Setup matters — the same Whisper weights scored 9.2% hosted vs 6.6% tuned-locally in one test, so a well-tuned WhisperX pipeline is closer than headline comparisons suggest. Smart mode on Gemini transcribe models **rewrites/removes disfluencies by design** — use verbatim mode where fidelity matters; Smart is incompatible with diarization and word timestamps anyway. [verified live — https://aistudio.google.com/docs/transcribe]

### Part A — Enrolled-voice identification vs anonymous diarization

**Cannot — this is the clearest negative finding.**

- Transcribe 1's complete documented parameter set is `language_codes`, `custom_vocabulary`, and `mode` (verbatim/smart, diarization on/off, timestamp granularity). There is **no enrollment parameter, no reference-audio parameter, no voiceprint/embedding output**. Labels are per-request anonymous `spk:N`. [verified live — https://aistudio.google.com/docs/transcribe]
- A September 2026 API-contract comparison of five diarization services records for Gemini 3.5 Transcribe: **known speakers / voiceprints: no; returns speaker embeddings: no** — versus pyannoteAI (storable voiceprint + identify endpoint) and OpenAI's diarized model (up to 4 named reference clips). [index — https://github.com/sgeraldes/hidock-next-2/blob/HEAD/docs/superpowers/specs/2026-09-24-diarization-provider-apis.md]
- The only workaround is soft: with a general model, put participant names in the prompt, or include reference clips as extra audio in the same prompt and ask the model to match. That is unverified, content-assisted guessing with no documented accuracy, no persistent enrollment, and no cross-recording identity guarantee — and chunked diarization has the same cross-chunk label-consistency problem. It is not equivalent to ECAPA cosine-similarity matching against an enrolled library.
- Note the similarly-named but unrelated feature: Gemini **TTS voice replication** (creating a synthetic copy of a voice from a 60 s reference + consent recording, for speech *generation*) exists — it does not identify speakers in recordings. [index — https://docs.cloud.google.com/gemini/platform/models/text-to-speech/voice-replication]

### Part A — Song / music identification

**Partial for detection/description; cannot for identification via the API.**

- Audio understanding explicitly covers non-speech sound and "emotion detection in speech and music" — Gemini can flag that music is present, give segment timestamps, and describe genre/mood/instrumentation. [verified live — https://aistudio.google.com/docs/audio ; index — https://counterparts.ai/guides/can-ai-listen-to-music/]
- It does **not** do fingerprint matching to a catalogue. A workflow guide that combines both tools states the split explicitly: Gemini describes what music *sounds like* and "does NOT identify specific tracks, artists, or albums"; Shazam-style fingerprinting identifies the specific recording (title, artist, album, year). Any correct naming of a famous song by a general model may be training-data recall, not hearing-based identification, and fails on live/unreleased/personal recordings. [index — https://skillmd.com/skills/tomevault-io/video-toolkit]
- The Gemini **app** on Android can route "what song is this?" to Google Song Search (including hum-to-search) — a consumer feature delivered through the Google app, not a Gemini API capability you can call from a pipeline. [index — https://www.phonearena.com/news/gemini-now-has-one-of-google-assistants-old-features_id171570 ; https://eztoolset.com/gemini-on-android-can-identify-songs-you-hum-heres-how-to-use-it]

### Part A — Glossary handling

- **Transcribe models: can-do, natively.** `custom_vocabulary` biases recognition toward **up to 1,000 terms** (acronyms, proper names, jargon) — acoustic biasing, not just prompting. [verified live — https://aistudio.google.com/docs/transcribe]
- Caveats: for 3.5 Transcribe, secondary documentation reported custom vocabulary as incompatible with diarization/word timestamps; Transcribe 1's official page lists only the Smart-mode incompatibility, so test the exact combination you need before relying on vocab + diarization together. [index — https://www.agskills.dev/Fandhe-AI/agent-reference-skills/google-gemini-api?file=references%2Fmultimodal-input%2Ftranscribe.md ; verified live transcribe page above]
- **General models: partial.** A glossary only works as prompt/system-instruction text (soft biasing, no recognition guarantee), but it can be placed in the cached prefix so you don't pay full price for it on every call (see caching below).

### Part A — Pricing per audio hour, context caching, rate limits

**Dedicated transcription (Google's own blended estimates, 25 audio tok/s in, 175 text tok/min out):** [verified live — https://aistudio.google.com/docs/pricing]

| Model | Input / Output per 1M tokens | Google estimate |
|---|---|---|
| `gemini-transcribe-1` | $1.25 audio / $7.50 text | **$0.0032/min ≈ $0.19/hour** |
| `gemini-3.5-transcribe` | $2.00 / $12.00 | $0.005/min ≈ $0.30/hour |
| `gemini-transcribe-live-1` (streaming) | $2.50 / $15.00 | ≈ $0.38/hour |

Arithmetic check for Transcribe 1: 90,000 input tokens/hr × $1.25/M = $0.1125 + 10,500 output tokens/hr × $7.50/M = $0.0788 → **$0.191/hr**. No Batch/Flex/Priority discount exists for transcribe models (see rate limits). Free tier exists but must not be used for personal recordings (training use — see Part B data handling).

**General-model audio (transcribe/summarise directly from audio), per audio hour** — my arithmetic from live list prices, assuming 25 tok/s input (90,000 tok/hr) and a ~10,500-token transcript output, **excluding thinking tokens, which are billed as output and can add materially**:

| Model (Standard, paid) | In / Out per 1M | ≈ Cost / audio hour | Batch/Flex |
|---|---|---|---|
| `gemini-2.5-flash-lite` (32 tok/s: 115,200 tok in; audio in $0.30) | $0.30 audio / $0.40 | **~$0.04** | ~$0.02 |
| `gemini-3.5-flash-lite` | $0.30 / $2.50 | **~$0.05** | ~$0.03 |
| `gemini-3.1-flash-lite` | $0.50 audio / $1.50 | ~$0.06 | ~$0.03 |
| `gemini-3.8-flash` thru 2026-12-31 | $0.75 / $3.75 | ~$0.11 | ~$0.05 |
| `gemini-3.8-flash` **from 2027-01-01** | $1.50 / $7.50 | ~$0.21 | ~$0.11 |
| `gemini-4-hydrogen` / `gemini-helium` | $1.50 / $7.50 | ~$0.21 | ~$0.11 |
| `gemini-3.1-pro-preview` (≤200k prompt) | $2.00 / $12.00 | ~$0.31 | ~$0.15 |
| `gemini-4-neon` | $3.00 / $15.00 | ~$0.43 | ~$0.21 |
| `gemini-4-carbon` | $4.00 / $20.00 | ~$0.57 | ~$0.29 |

[all rates verified live — https://aistudio.google.com/docs/pricing] If the audio page's 32 tok/s applies to a given Gemini 3/4 endpoint instead of 25, input cost rises ~28% (e.g. 3.8 Flash 2027 ≈ $0.25/hr). These general-model figures are for a *transcript-shaped* output; a summary-shaped output is far cheaper, and a general model asked for a verbatim 3-hour transcript in one call is unreliable for output-cap reasons (see Traps) — the dedicated transcribe model is the right-priced, right-shaped tool anyway.

**Context caching (for repeated reference material — glossaries, system prompts, style guides, prior-notes context):**
- **Implicit caching is on by default** (Gemini 2.5+), no setup, no storage fee: **90% off cached input on Gemini 3/2.5, 95% off on Gemini 4**; minimum shared prefix ~4,096 tokens (Gemini 4/3) / 2,048 (2.5). Practical consequence: short glossaries alone won't trigger hits — put glossary + system instructions + tool schemas together as a stable prefix, longest-common part first. [index — https://aistudio.google.com/docs/optimization ; https://www.developersdigest.tech/blog/gemini-api-context-caching-vs-batch-api-cost-playbook-2027]
- **Explicit caching** (manual cache object + TTL) exists only on **Gemini 3/2.5 via generateContent — not on Gemini 4 and not on the Interactions API**. Storage: $1.00/M tokens/hr on Flash-Lite models; 3.8 Flash $0.50/hr thru 2026-12-31 then $1.00/hr; 3.1 Pro $4.50/hr. Cached read on 3.8 Flash: $0.075/M thru 2026, $0.15/M from 2027. [verified live — https://aistudio.google.com/docs/pricing]
- **Trap dated 2027-01-12:** Gemini 4 cache *writes* start costing **1.25× the base input rate** (today writes are free beyond the read discount). [verified live — https://aistudio.google.com/docs/pricing]
- Transcribe models support **no caching at all** — caching is irrelevant to the transcription stage; it matters for the summarisation/sub-agent stage.

**Rate limits:** [verified live — https://aistudio.google.com/docs/rate-limits]
- Per **project** (not per key), measured as RPM + input TPM + RPD (resets midnight Pacific); exceeding any one triggers 429s. For the main text models Google **no longer publishes the numbers in the docs** — they are shown per-project in AI Studio — plus a **spend-based cap per rolling 10 minutes: Tier 1 $10, Tier 2 $200, Tier 3 $200**.
- Tiers: Free = active project; Tier 1 = billing set up + ~$5 prepay; Tier 2 = $100 total prepay (or $100 paid + 3 days postpay), billing cap $2,000; Tier 3 = $1,000 (or $1,000 + 30 days), cap $20,000–$100,000+.
- Transcribe 1 specifically: Free 30 RPM / 100k TPM / 300 RPD; Tier 1 150 / 1M / 1,500; Tier 2 1,000 / 2M / unlimited; Tier 3 4,000 / 5M / unlimited — and it **does not support Batch, Flex or Priority**. At Tier 1, a personal pipeline (a few recordings/day) is nowhere near these ceilings; the binding constraint is the $10/10-min spend cap only if you burst many long files at once.
- Batch has separate quotas: 100 concurrent batch requests, 2 GB input file, enqueued-token caps at Tier 1 of 3M tokens (3.8 Flash / Hydrogen / Helium) and 10M tokens (Flash-Lite models).

### Part B — ADK and Gemini CLI for sub-agents

**Agent Development Kit (ADK) — real, current, but optional for this stack.**
- ADK is Google's open-source, code-first agent framework, now at **2.x**: Python `google-adk` 2.17.1 (2026-12-17), with TypeScript, Go, Java and Kotlin editions; ADK 2.0's headline is a **graph Workflow Runtime** (GA in Python 2026-05-19, in all five languages by 2026-12-14) where agents, plain functions and tools are nodes with routing, joins, loops, retries and human-in-the-loop pauses — deterministic code orchestrates, models only do reasoning steps. [index — https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/adk ; https://futureagi.com/blog/what-is-google-adk-2026/ ; https://ppc.land/googles-adk-for-java-2-0-gives-ai-agents-a-flowchart-to-follow/]
- Classic patterns remain: `LlmAgent` (model-driven, can hold tools and `sub_agents` and transfer control), `SequentialAgent` (pipeline, zero router-token overhead), `ParallelAgent` (concurrent fan-out), `LoopAgent` (bounded maker-checker iteration), plus a coordinator/dispatcher `LlmAgent`. Shared session state via `output_key`; MCP toolsets and A2A (agent-to-agent) remote delegation are built in; model-agnostic via LiteLLM; deploy to Cloud Run or the managed Agent Engine / Gemini Enterprise Agent Platform. Google's own Dec 2026 codelab builds a six-specialist system on `gemini-3.8-flash` with exactly these primitives. [index — https://codelabs.developers.google.com/devsite/codelabs/build-agents-with-adk-orchestrating-agent-workflows ; https://www.developersdigest.tech/blog/google-adk-multi-agent-workflows-python-and-typescript-guide-2027]
- **Fit assessment:** if the existing personal-assistant orchestrator already does routing/state/retries, ADK buys you little except Google-managed deployment and evals — adopting it is a framework migration, not a model upgrade. It is justified if you want ADK's graph guarantees or Agent Engine hosting, not merely to "use Gemini sub-agents."

**Gemini CLI — do not build on it as a personal-account worker runtime.**
- Gemini CLI is Google's open-source terminal coding agent. It does have subagents: Markdown definitions in `.gemini/agents/*.md` (or `~/.gemini/agents/`) with YAML frontmatter (`name`, `description`, optional `model`, `tools`, `max_turns` default 30, `timeout_mins`), invoked automatically by description match or explicitly with `@agent-name`, running in isolated context with restricted tools, and with recursion protection (subagents cannot call subagents). The feature is documented as **experimental**. [index — https://github.com/kevinjwang1/gemini-cli/blob/9f7691fd882fdfb94259a83b6d4499e9b612cf81/docs/core/subagents.md]
- **Critical status change:** on **2026-06-18 Gemini CLI stopped serving free, Google AI Pro and Ultra personal logins**; those users were moved to **Antigravity CLI (`agy`)**, which inherits skills/subagents/plugins. Gemini CLI continues for paid Gemini API keys and Gemini Code Assist Standard/Enterprise, and its README warns it is **not optimised for the Gemini 4 series**. New Code Assist Standard/Enterprise subscriptions stopped being sold on 2026-10-09. [index — https://www.turboai.dev/blog/antigravity-cli-vs-gemini-cli ; https://aitechmodel.com/what-is-gemini-cli/]
- Fit assessment: a CLI coding agent is the wrong shape for a headless recording pipeline or background sub-task farm regardless — its subagents are for interactive development work. Use the API (below) for programmatic workers; use Antigravity CLI, not Gemini CLI, if you want the interactive terminal experience on a personal account.

### Part B — Calling Gemini as workers from an external orchestrator

This is fully supported without ADK/CLI, via the `google-genai` SDK / REST (`generateContent` and the newer Interactions API):
- **Structured output:** `response_mime_type="application/json"` + a JSON/OpenAPI-subset schema (or Pydantic/Zod models) constrains the final answer to schema-valid JSON — the right tool for triage labels, extracted fields, summary objects. Some schema keywords are not enforced (`minLength`/`maxLength`, `allOf` ignored, `oneOf` treated as `anyOf`) — validate server-side anyway. [index — https://gemini.vi.ki/gemini-structured-outputs-and-function-calling ; http://dev.to/rankedbytask/ai-api-structured-outputs-11-apis-compared-dec-2026-5b48]
- **Function calling:** declared tools with typed parameters; modes AUTO / ANY (force a call, e.g. single-tool extraction) / NONE / VALIDATED; parallel calls in one turn; on Gemini 3+ you must round-trip the opaque `thought_signature` in multi-turn tool use. Tool declarations are input tokens resent every request (and are the most cacheable part) — prune per route rather than declaring everything everywhere. [index — https://www.neurals.ca/tech/gemini/function-calling/ ; https://dthiyagu.com/blog/2026-12-13-valid-json-wrong-answer-gemini-structured-output-and-function-calling.html]
- **Classification shortcut:** the **Decisions API** (`gemini-decision-2`, $0.10/M input, **zero output tokens**) returns calibrated probabilities for up to 1,000 yes/no, choice or rubric questions per call — purpose-built for triage/tagging/moderation at a fraction of even Flash-Lite cost. [verified live — https://aistudio.google.com/docs/pricing ; https://aistudio.google.com/docs/audio]
- **Service tiers for workers:** Standard (interactive), **Batch and Flex at 50% of Standard** (async / opportunistic capacity, 24-hour target turnaround, usually much faster; paid tier only; Batch currently generateContent-format only, not Interactions API), Priority at ~1.8× Standard. [index — https://aistudio.google.com/docs/optimization ; https://freakyjolly.com/gemini-batch-api-tutorial/]
- Every model's output price **includes thinking tokens** — set `thinking_level` low/minimal on worker tasks or a "cheap" task silently costs several× its visible output. On Gemini 3.6+/4 models, legacy sampling parameters (`temperature` etc.) are deprecated/ignored or, combined with schemas on Gemini 4, can error — use `thinking_level` instead. [verified live pricing notes — https://aistudio.google.com/docs/pricing ; index — https://dev.to/tahazemmouri/gemini-25-pro-now-routes-to-gemini-38-flash-f6d]

### Part B — Pricing for high-volume small tasks

**Typical small task defined as 1,000 input tokens + 500 output tokens** (triage / classify / short draft; thinking tokens excluded — keep thinking low or this understates):

| Model (paid Standard) | In / Out per 1M | Per task | Per 1,000 tasks | Batch/Flex per task |
|---|---|---|---|---|
| `gemini-decision-2` (classification only, 0 output tok) | $0.10 / — | **$0.0001** | $0.10 | n/a (no Batch) |
| `gemini-2.5-flash-lite` | $0.10 / $0.40 | $0.0003 | $0.30 | $0.00015 |
| `gemini-3.1-flash-lite` | $0.25 / $1.50 | $0.0010 | $1.00 | $0.0005 |
| `gemini-3.5-flash-lite` | $0.30 / $2.50 | **$0.0016** | $1.55 | $0.0008 |
| `gemini-3.8-flash` thru 2026-12-31 | $0.75 / $3.75 | $0.0026 | $2.63 | $0.0013 |
| `gemini-3.8-flash` from 2027-01-01 (= Hydrogen/Helium) | $1.50 / $7.50 | $0.0053 | $5.25 | $0.0026 |
| `gemini-3.1-pro-preview` ≤200k | $2.00 / $12.00 | $0.0080 | $8.00 | $0.0040 |

[rates verified live — https://aistudio.google.com/docs/pricing]
A larger summarisation task (5,000 in / 1,000 out, e.g. summarising one hour of transcript ≈ 10,500 in / ~1,000 out): 3.5 Flash-Lite ≈ **$0.0057 per audio-hour summarised** standard, ~$0.0028 batch; 3.8 Flash at 2027 prices ≈ $0.023. Summarising *from text transcripts* is an order of magnitude cheaper than re-sending audio.

### Part B — Late-2026 changes that affect a decision made now

1. **2026-12-10:** `gemini-transcribe-1` + `gemini-transcribe-live-1` launch, 37% cheaper than 3.5 Transcribe — but diarization cap tightens 30 → 15 min. [index — https://www.datastudios.org/post/google-gemini-transcribe-1-api-pricing-1-25-per-1m-audio-tokens-37-percent-cheaper ; https://cloudinsight.cc/en/blog/gemini-transcribe-1-guide]
2. **2026-12-01 re-routing:** requests to `gemini-2.5-pro` now execute on `gemini-3.8-flash`, and `gemini-2.5-flash` on `gemini-3.5-flash-lite`, **billed at the target's rates** (deprecated 2026-11-02; `gemini-2.5-flash-lite` is *not* deprecated). Similarly `gemini-3.5-flash` routes to 3.6 Flash, `gemini-3.7-flash` to 3.8 Flash, and from 2026-12-15 `gemini-4-argon` routes to `gemini-4-carbon`. Pinning an old ID no longer pins behaviour or price. [index — https://solamobile.com/en/gemini-api/model-shutdown/ ; https://www.evalshift.dev/blog/gemini-model-deprecation-migration-checklist]
3. **2027-01-01 (tomorrow):** 3.8 Flash and 3.6 Flash (and their TTS siblings) **double** to $1.50/$7.50 — at which point 3.8 Flash costs exactly what Gemini 4 Hydrogen/Helium cost, removing its price advantage. [verified live — https://aistudio.google.com/docs/pricing]
4. **2027-01-12:** Gemini 4 cache writes billed at 1.25× base input. [verified live — https://aistudio.google.com/docs/pricing]
5. **Gemini 4 family is the current flagship line** (Carbon $4/$20, Neon $3/$15, Hydrogen and the newer Helium $1.50/$7.50; 1M context, 65,536 max output on 3.x/4 text models per current docs); the original `gemini-3-pro-preview` was shut down 2026-03-09 and replaced by `gemini-3.1-pro-preview` — which is **still labelled Preview** despite being the Pro-tier API model. Upcoming shutdowns: `gemini-3.1-flash-tts-preview` 2027-01-30, `gemini-2.5-flash-image` 2027-03-15, `gemini-3.1-flash-lite` 2027-05-07 (use 3.5 Flash-Lite). [index — https://9481.org/gemini-3-guide/ ; https://solamobile.com/en/gemini-api/model-shutdown/ ; verified live pricing page]
6. **Gemini CLI → Antigravity CLI** for personal accounts (2026-06-18) — see above.
7. **Billing model:** new paid accounts are prepay (minimum ~$5, credits drawn in near-real time) or postpay via linked Cloud billing; tier upgrades are automatic on cumulative prepay/postpay thresholds. [verified live — https://aistudio.google.com/docs/rate-limits]

### Part B — Data handling: training use and retention

Terms are the Gemini API Additional Terms effective **2026-03-23**; the split is paid vs unpaid, and "paid" means the request goes through a Cloud project with an **active billing account** (an API key alone is not enough): [index — https://frameport.ai/blog/does-gemini-api-train-on-your-data ; https://flatkey.ai/blog/gemini-api-data-privacy]

| | Unpaid / free tier | Paid tier |
|---|---|---|
| Used to improve Google products / train models | **Yes** | **No** (contractual; pricing page repeats "Used to improve our products: Yes / No" per model) [verified live — https://aistudio.google.com/docs/pricing] |
| Human review | Possible (after unlinking from account/key/project) | No product-improvement review; authorised staff may review abuse-flagged content |
| Abuse-monitoring retention | Yes | **55 days** (prompts, context, output; used only for policy enforcement / policy classifiers) |
| Grounding (Search/Maps) retention | — | 30 days, cannot be disabled while using grounding |
| Files API uploads | Stored until expiry — **48 hours** | Same; delete explicitly for earlier removal |
| Interactions API state | 1 day | 55 days, unless `store: false` |
| AI Studio project logs | — | Up to 55 days; configurable 7/14/28; note: since 2026-10-26 new projects log `generateContent` requests by default — check the Logs settings |

Exceptions/notes: in the EEA, Switzerland and UK, paid terms apply even to free-tier use. **Guaranteed zero data retention is not a Developer-API feature** — Google's docs point to Vertex AI / Gemini Enterprise Agent Platform for that. For personal voice recordings (biometric-adjacent, third-party speakers), the practical rule is: paid project only, no free-tier experimentation with real recordings, avoid grounding on recording content, set `store:false` where supported, and delete Files API uploads after processing.

---

## Deliverable 1 — Capability table

| Pipeline stage | Verdict | Evidence (short) |
|---|---|---|
| **Transcribe** | **CAN-DO** | Transcribe 1: 8 h/request, word timestamps, 93 languages, $0.19/hr; AA-WER 2.18% vs Whisper large-v3 4.1%; independent meeting test 15.4% vs 21.2%. Use verbatim mode for fidelity. |
| **Diarize (anonymous)** | **PARTIAL** | Native only ≤15 min / ≤8 speakers (Transcribe 1) or ≤30 min (3.5); 3+ speakers experimental on 3.5; general-model prompt diarization uncapped but unmeasured, degrades on overlap/similar voices/long gaps; no DER published; labels don't persist across chunks. Workable for short, clean, few-speaker clips; not for unattended 0.5–3 h multi-speaker work. |
| **Enrolled-voice ID** | **CANNOT** | No enrollment, voiceprint, embedding or reference-matching parameter/feature in any Gemini audio API; labels are anonymous per-request `spk:N`. Keep local pyannote + ECAPA. |
| **Glossary handling** | **CAN-DO (transcribe) / PARTIAL (general)** | Transcribe: native `custom_vocabulary`, ≤1,000 terms, acoustic biasing (test combination with diarization/timestamps). General models: prompt-only soft biasing, cacheable as prefix. |
| **Song ID** | **CANNOT (API) / PARTIAL (detection)** | API detects/describes music, timestamps segments, reads emotion — no fingerprint catalogue lookup, no reliable title/artist/album. Consumer-app Song Search is not an API. Keep Shazam/ACRCloud-class service; optionally use Gemini to find music segments to fingerprint. |
| **Summarisation / in-depth notes** | **CAN-DO** | General models summarise directly from audio (≤9.5 h) or far more cheaply from transcript text (~$0.006/audio-hour on Flash-Lite); structured output gives notes/action-items as JSON. For 3 h transcripts, chunk or use background/long-output paths rather than one naive call. |
| **Small-task sub-agent work** | **CAN-DO** | Direct API + structured output/function calling from your own orchestrator; Flash-Lite ~$0.0016/task standard, ~$0.0008 batch; Decisions API ~$0.0001/classification; Batch/Flex 50% off. ADK optional; Gemini CLI not suitable as headless runtime (and no longer serves personal logins). |

## Deliverable 2 — Cost summary

- **Per audio hour, transcription only:** Transcribe 1 **$0.19** · 3.5 Transcribe $0.30 · general-model Flash-Lite route ~$0.04–0.06 (transcript-shaped output, thinking excluded, reliability caveats) · 3.8 Flash general route ~$0.11 thru 2026-12-31, ~$0.21 from 2027-01-01.
- **Per audio hour, full Gemini-side pipeline (transcribe + text summarisation, no diarization/ID/song):** ≈ **$0.20** (Transcribe 1 $0.19 + Flash-Lite summary ~$0.006 standard / ~$0.003 batch).
- **Per typical small task (1k in / 500 out):** Decision 2 $0.0001 (classification only) · 3.5 Flash-Lite **$0.0016** standard / $0.0008 Batch-Flex · 3.8 Flash $0.0026 thru 2026-12-31, $0.0053 from 2027-01-01 · 3.1 Pro $0.0080. Thinking tokens are billed as output on every model and are the main way these numbers inflate.

## Deliverable 3 — Verdict and cheapest sensible configuration

**Where Gemini genuinely fits:**
1. **Replace/augment the WhisperX transcription step** with `gemini-transcribe-1` (background mode for >1 h, verbatim + word timestamps, glossary in `custom_vocabulary`, no diarization flag for long files). At $0.19/hr it is cheaper than almost any hosted Whisper and ahead on shared WER benchmarks — while keeping the local WhisperX path as an offline/privacy fallback and cross-check.
2. **Hybrid diarization:** keep **local pyannote segmentation + ECAPA enrolled-voice matching** as the speaker system of record, and merge its turns with Gemini's timestamped transcript. This preserves the one capability (enrolled identity) no cloud LLM API here offers. Optionally experiment with Transcribe 1's 15-minute chunked diarization for short, clean, 1–2-speaker recordings only.
3. **Music-segment detection → fingerprint elsewhere:** Gemini audio understanding to locate/describe music segments, dedicated fingerprint API to name them.
4. **Notes and all small sub-tasks:** summarisation, triage, drafting, classification and research help on **Flash-Lite** from your existing orchestrator via direct API calls — Batch/Flex for anything that can wait, Decisions API for pure classification, escalation to 3.8 Flash / Hydrogen / 3.1 Pro only on quality failure.

**Where it doesn't fit:** enrolled-voice ID (no feature), reliable long-form diarization (15-min cap + cross-chunk label drift + no DER), song identification (no fingerprint DB), free-tier anything involving real voices (training use), Gemini CLI as a worker runtime, and any design that assumes today's 3.8 Flash price or a pinned 2.5 model ID.

**Cheapest sensible configuration (paid project):**
- Transcribe: `gemini-transcribe-1`, Standard (no cheaper tier exists), background mode — **$0.19/audio-hour**.
- Diarize + enrolled ID: local pyannote + ECAPA — $0 API.
- Song ID: local/fingerprint service as today; Gemini only for segment detection if needed.
- Summaries/notes + sub-tasks: `gemini-3.5-flash-lite` Standard for interactive, **Batch/Flex (50% off)** for bulk; `gemini-decision-2` for classification; stable cached prefix (system + glossary + tool schemas first) to harvest implicit-cache discounts; `thinking_level` low/minimal on workers.
- Escalation only: `gemini-3.8-flash` (budget at its **2027** $1.50/$7.50 rate, identical to Hydrogen/Helium) or `gemini-3.1-pro-preview` for hard notes/reasoning.
- Indicative total for the voice pipeline: **≈ $0.20 per audio hour** Gemini-side, plus local compute for diarization/ID as today.

## Deliverable 4 — Traps

1. **Diarization caps are per-request and shrank:** 15 min (Transcribe 1) / 30 min (3.5 Transcribe), ≤8 speakers; chunking breaks speaker-label consistency across chunks — the docs describe no cross-segment identity carry-over.
2. **Input cap ≠ output cap:** general models accept 9.5 h of audio but cap output at 65,536 tokens *including thinking tokens*; a verbatim 3 h transcript (~31k tokens before speaker tags/thinking) is feasible on paper, yet users report `blockReason=OTHER` with zero candidates on 100–195 min files and intermittently at 29 min on 3.8 Flash. Chunk or use the transcribe model + background mode. [index — https://discuss.ai.google.dev/t/gemini-3-8-flash-http-200-with-promptfeedback-blockreason-other-zero-candidates-on-long-audio-100-195-min-m4a-via-files-api-intermittent-even-at-29-min/196676]
3. **Price cliff tomorrow:** 3.8/3.6 Flash double on 2027-01-01; Gemini 4 cache-write surcharge starts 2027-01-12. Any budget built on December Flash prices is wrong within 24 hours.
4. **Silent re-routing:** deprecated IDs (2.5 Pro/Flash, 3.5 Flash, 3.7 Flash, 4 Argon) execute on different models at different prices without a code change. Audit model strings now; re-audit after every release-notes cycle — this lineup shipped 3.5→3.8 Flash in under four months.
5. **Free tier = training data:** free/API-Studio-unpaid use is used to improve Google products and may be human-reviewed. "Paid" requires an actively-billed Cloud project, not just an API key.
6. **Paid ≠ zero retention:** 55-day abuse logs, 30-day grounding retention, 48-hour Files API storage, 55-day Interactions state (unless `store:false`), and default-on project logging for new projects since 2026-10-26.
7. **Rate-limit ceilings are partly invisible:** main-model RPM/TPM/RPD are not in the public docs (AI Studio dashboard only) and "specified rate limits are not guaranteed"; the $10/10-min Tier 1 spend cap is the practical early ceiling. Transcribe models have **no Batch/Flex discount**.
8. **Token-rate ambiguity:** Google's pages state both 25 and 32 audio tokens/second for current models — verify with `countTokens` on a sample file before committing to a per-hour budget for general-model audio.
9. **Downsampling:** all general audio is heard at 16 Kbps mono — fine for speech, lossy for music analysis and any stereo/spatial cues; another reason song ID and fine acoustic work don't belong here.
10. **Smart mode rewrites:** transcribe Smart mode removes fillers and resolves self-corrections (and enables voice editing) — never use it where a verbatim record is the deliverable; it's also incompatible with diarization/timestamps.
11. **CLI/ADK churn:** Gemini CLI subagents are experimental and the CLI no longer serves personal logins (Antigravity CLI does); ADK is on a roughly bi-weekly release cadence with a new graph runtime in 2026 — pin versions if you adopt either.
12. **Preview Pro:** the Pro-tier API model (`gemini-3.1-pro-preview`) is still a preview ID, with a 2× price step above 200k prompt tokens ($4/$18) — long-context escalation costs more than the headline rate.

## Could not verify

- No Google-published diarization error rate (DER) or enrolled-speaker accuracy exists to cite — diarization quality claims rest on independent guides/tests, not vendor benchmarks, and should be validated on the user's own recordings before any migration.
- Exact per-model RPM/TPM/RPD for the main text models could not be verified from public docs — Google now shows them only inside a signed-in project's AI Studio dashboard (not accessible in this signed-out research).
- Whether Transcribe 1's `custom_vocabulary` can be combined with diarization/word timestamps in a single request is not stated on its official page (the incompatibility is documented for 3.5-era material and for Smart mode); needs a live API test with a real key.
- Gemini 4 Helium vs Hydrogen functional differentiation beyond price/description snippets on the pricing page was not established from primary docs in this pass.

## Sources

Verified live, 2026-12-31 (Google AI Studio docs):
- Pricing — https://aistudio.google.com/docs/pricing
- Audio transcription (Transcribe 1) — https://aistudio.google.com/docs/transcribe
- Audio understanding — https://aistudio.google.com/docs/audio
- Rate limits — https://aistudio.google.com/docs/rate-limits

Index, read 2026-12-31:
- Optimisation / Batch / Flex / caching — https://aistudio.google.com/docs/optimization
- Media resolution (25 vs 32 tok/s) — https://aistudio.google.com/docs/media-resolution?generate-content=true&hl=id
- Firebase audio models list — https://firebase.google.com/docs/ai-logic/analyze-audio
- Transcribe 1 launch/pricing — https://cloudinsight.cc/en/blog/gemini-transcribe-1-guide ; https://www.datastudios.org/post/google-gemini-transcribe-1-api-pricing-1-25-per-1m-audio-tokens-37-percent-cheaper ; https://www.beri.net/article/google-gemini-transcribe-1-live-1-0-19-per-hour-37-percent-cut-15-minute-diarization-limit-no-batch-tier-vs-mai-transcribe-2-5-migration-checklist
- 3.5 Transcribe limits — https://jaslam94.github.io/Junaid.GoogleGemini.Net/articles/transcription.html ; https://llms.ninja/google-deepmind/models/gemini-3-5-transcribe ; https://www.reviewramble.com/models/gemini-3-5-transcribe
- Accuracy — https://computingforgeeks.com/gemini-transcribe-1-api-test/ ; https://modelbrief.app/gemini-transcribe/articles/vs-whisper/ ; https://metawhisp.com/blog/gemini-3-5-transcribe-vs-deepgram-whisper/ ; https://dev.to/denis_domino_39c139e9375b/i-tested-14-speech-to-text-models-on-the-same-4-hours-of-audio-open-data-2829
- Diarization/enrollment — https://gemilab.net/en/articles/gemini-api/gemini-api-speaker-diarization-meeting-podcast-guide ; https://github.com/sgeraldes/hidock-next-2/blob/HEAD/docs/superpowers/specs/2026-09-24-diarization-provider-apis.md ; https://sureprompts.com/blog/audio-understanding-gemini-long-context-walkthrough
- Song/music — https://counterparts.ai/guides/can-ai-listen-to-music/ ; https://skillmd.com/skills/tomevault-io/video-toolkit ; https://www.phonearena.com/news/gemini-now-has-one-of-google-assistants-old-features_id171570
- Voice replication (TTS, unrelated to ID) — https://docs.cloud.google.com/gemini/platform/models/text-to-speech/voice-replication
- ADK — https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/adk ; https://codelabs.developers.google.com/devsite/codelabs/build-agents-with-adk-orchestrating-agent-workflows ; https://futureagi.com/blog/what-is-google-adk-2026/ ; https://www.developersdigest.tech/blog/google-adk-multi-agent-workflows-python-and-typescript-guide-2027
- Gemini CLI / Antigravity — https://github.com/kevinjwang1/gemini-cli/blob/9f7691fd882fdfb94259a83b6d4499e9b612cf81/docs/core/subagents.md ; https://www.turboai.dev/blog/antigravity-cli-vs-gemini-cli ; https://aitechmodel.com/what-is-gemini-cli/
- Structured output / function calling — https://gemini.vi.ki/gemini-structured-outputs-and-function-calling ; https://www.neurals.ca/tech/gemini/function-calling/
- Caching/Batch economics — https://www.developersdigest.tech/blog/gemini-api-context-caching-vs-batch-api-cost-playbook-2027 ; https://freakyjolly.com/gemini-batch-api-tutorial/
- Deprecations / model lineage — https://solamobile.com/en/gemini-api/model-shutdown/ ; https://www.evalshift.dev/blog/gemini-model-deprecation-migration-checklist ; https://9481.org/gemini-3-guide/ ; https://dev.to/tahazemmouri/gemini-25-pro-now-routes-to-gemini-38-flash-f6d
- Long-audio failures — https://discuss.ai.google.dev/t/gemini-3-8-flash-http-200-with-promptfeedback-blockreason-other-zero-candidates-on-long-audio-100-195-min-m4a-via-files-api-intermittent-even-at-29-min/196676
- Privacy/retention — https://frameport.ai/blog/does-gemini-api-train-on-your-data ; https://flatkey.ai/blog/gemini-api-data-privacy ; https://aistatus.info/privacy/google/
