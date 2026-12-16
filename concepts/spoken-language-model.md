---
slug: spoken-language-model
concept: spoken-language-model
render_type: overview
title: Spoken Language Models
aliases: [speech language model, spoken conversational model, speech-native language model, audio language model]
status: established
last_reviewed: 2026-12-16
source_digest_date: 2026-11-29
paper_count: 246
generation:
  schema_version: 2
  date: "2026-12-16"
  stage: render
  mode: light
  runtime: codex
  provider: openai
  agent: speech-generation-render-agent
  model: "gpt-6.2-sol"
  commit: "275c3ba"
---

> [!abstract]
> Spoken language models process and generate speech within a language-model framework, aiming to
> combine reasoning, voice, timing, and conversation without reducing every interaction to an
> offline transcript. Shared speech–text backbones now support streaming and duplex systems, but
> acoustic representation, paralinguistic reasoning, memory, latency, and safety remain material
> gaps relative to fluent demonstrations.

## Current State

**Q2 2026 update.** Q2 2026 work shifts spoken-language modeling toward full-duplex control, streaming and interleaved reasoning, multilingual speech-to-speech translation, and explicit affect conditioning, while semantic state revision, paralinguistic grounding, and speech-native evaluation remain persistent weaknesses. Reassessment changed the strength of evidence for: Generating an explicit intermediate reasoning trace before or alongside speech can improve the factual accuracy of spoken responses. Representative evidence includes [[iclr-2026-CcmDDh070o|ParaS2S: Benchmarking and Aligning Spoken Language Models for Paralinguistic-aware Speech-to-Speech Interaction]], [[2604.06356|In-Context Learning in Speech Language Models: Analyzing the Role of Acoustic Features, Linguistic Structure, and Induction Heads]] and [[2604.15804|Qwen3.5-Omni Technical Report]].

Unified speech models are gaining more ways to share representations, while paralinguistic reasoning and long-context behavior still lag simpler semantic tasks ([[2601.17761]], [[2602.04683]]).

**Discrete tokens make speech-scale language modeling tractable.** Semantic and codec tokens turn
waveforms into compact sequences, while low or variable frame rates reduce context and latency.
Aggressive compression eventually harms intelligibility, timing, identity, or prosody
([[2209.03143|AudioLM]], [[2408.16725|Mini-Omni]]).

**Speech–text alignment preserves much of a text LM's intelligence.** Modality connectors and
interleaved training add speech input and output to pretrained language models. They transfer
transcript-accessible reasoning efficiently, but underrepresent acoustic-only information and can
inherit errors from synthetic interleaving ([[2305.11000|SpeechGPT]], [[2409.06666|LLaMA-Omni]]).

**Interactive latency and full duplex are feasible, not solved.** Incremental tokenization,
generation, and decoding allow responsive systems. Natural overlap requires listening while
speaking, interruption handling, backchannels, and turn transitions; many results use constrained or
simulated conversations ([[2408.02622|Language Model Can Listen While Speaking]],
[[2410.00037|Moshi]]).

**Reasoning can begin during listening, but acting early is a control problem.** Q4 systems such as
[[2510.02044|Stream RAG]] and [[2510.06917|SHANKS]] perform retrieval, reasoning, or tool work from
partial speech to reduce response latency. Ambiguous prefixes can trigger the wrong action, so
preemptible computation, learned trigger policies, and full-context fallbacks remain necessary.

**Semantic competence exceeds paralinguistic competence.** Models perform better on transcript-level
content than prosody, emotion, speaker traits, and non-verbal cues. Replacing text with speech also
introduces measurable reasoning and instruction-following gaps through representation, alignment,
and robustness errors.

**Conversation requires memory, evaluation, and alignment beyond audio quality.** Multi-turn systems
need explicit state retrieval and long-horizon planning. Preference optimization improves helpfulness
or naturalness but can exploit incomplete rewards. Benchmarks must separate reasoning, voice,
turn-taking, memory, latency, and safety.

**Data breadth is capability and risk.** Large instruction and conversational corpora expand task
coverage, while synthetic labels, demographic imbalance, and scripted interaction patterns can
create fluent behavior that transfers poorly to live users.

**Safety evaluation is becoming audio-native.** Bias, privacy, harmful-audio generation, jailbreaks,
and provenance cannot be inferred from text safety alone. [[2511.10913|Synthetic Voices, Real
Threats]] illustrates why deployment assessment must include the generated voice and acoustic
context, not only the transcript.

## Method Landscape

- **Autoregressive speech language models** predict semantic or codec tokens causally and form the
  largest family.
- **Hybrid multistage systems** combine text reasoning, speech tokens, and specialized acoustic
  decoders or dynamically route through cascaded components.
- **Flow and latent speech decoders** render continuous acoustics from a language-model plan,
  reducing fully autoregressive audio prediction.
- **Transformer encoder–decoder speech models** retain explicit input–output structure for
  translation or conversation.
- **Adversarial codec and variational front ends** define the speech interface rather than the
  reasoning backbone; their information loss sets the downstream ceiling.

## Key Trade-offs

- **Semantic abstraction versus acoustic richness:** compact tokens aid reasoning while losing voice
  and paralinguistic detail.
- **End-to-end immediacy versus cascaded controllability:** direct speech paths preserve timing;
  cascades retain strong text reasoning and inspectable components.
- **Low latency versus complete context:** early response improves interaction while increasing
  endpoint and interruption errors.
- **Incremental work versus premature action:** reasoning during listening saves time, but tools and
  commitments need confidence-aware triggers and cancellation paths.
- **Unified breadth versus specialized quality:** one backbone supports many tasks without matching
  the best component on every dimension.
- **Alignment gains versus reward blind spots:** post-training improves selected behavior while
  risking unmeasured acoustic or interaction regressions.

## Open Questions

- Which representation best balances semantics, acoustics, sequence length, and latency?
- How can duplex systems learn overlap and interruption from natural rather than scripted dialogue?
- Which alignment objectives add acoustic competence without eroding text-LM reasoning?
- When should deployment use end-to-end, cascaded, or dynamically routed hybrid systems?
- What live multilingual protocol can jointly measure reasoning, voice, timing, memory, and safety?
- Which audio-native safeguards and provenance mechanisms survive adversarial speech, overlap, and
  long interrupted conversations?

## Go Deeper

Read [[concepts/spoken-language-model-in-depth|Spoken Language Models: In Depth]] for the evidence on
tokenization, speech–text transfer, streaming, duplex interaction, memory, paralinguistics,
evaluation, alignment, and deployment choices.

## Scope

The review covers 207 papers through Q1 2026. The claim graph contains 19 clusters (18 strongly supported, 1 emerging). Spoken
agents provide most direct evidence, with TTS, codecs, and evaluation supplying infrastructure and
controls. System comparisons frequently change the base LM, data, tokenizer, and decoder
together. Live multilingual and full-duplex evidence remains much narrower than offline benchmark
coverage, so deployment conclusions require additional qualification. Infrastructure and historical
papers establish interfaces and lineage, while fluent demonstrations support feasibility rather
than equal competence across reasoning, acoustics, interaction, and safety. The assessment is
strongest for recurring architectural capabilities and narrower for real-world user outcomes.
That distinction governs the deployment guidance here.

---

_This page is generated from `wiki/_claims/spoken-language-model.yaml` (digest date: 2026-11-29).
For complete structured claims and paper-level provenance, use the source YAML._
