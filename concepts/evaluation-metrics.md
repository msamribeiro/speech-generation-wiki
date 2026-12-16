---
slug: evaluation-metrics
concept: evaluation-metrics
render_type: overview
title: Evaluation Metrics
aliases: [speech quality metrics, TTS evaluation metrics, objective evaluation, automatic evaluation]
status: mature-infrastructure
last_reviewed: 2026-12-16
source_digest_date: 2026-11-29
paper_count: 449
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
> Evaluation determines which improvements we can see and which failures remain hidden. Across 396
> reviewed papers, the main finding is consistent: no single automatic score measures all aspects
> of speech quality. A metric is useful only when it matches the target property, domain, level of
> detail, and intended use.

## Current State

**Q2 2026 update.** Q2 2026 evaluation increasingly combines multidimensional metric batteries, distributional comparisons, task-specific diagnostics, and calibrated audio-language judges; the same evidence strengthens the need to report domain, language, recognizer, and listener-population confounds explicitly. Reassessment changed the strength of evidence for: Deception-rate (Turing-test-style) evaluation, asking listeners to judge whether speech is human or synthetic, surfaces gaps between synthetic and human speech that standard naturalness/preference scales do not. Representative evidence includes [[2602.05770|Zero-Shot TTS With Enhanced Audio Prompts: BSc Submission For The 2026 Wildspoof Challenge TTS Track]], [[2603.19798|Borderless Long Speech Synthesis]] and [[2604.22225|TTS-PRISM: A Perceptual Reasoning and Interpretable Speech Model for Fine-Grained Diagnosis]].

Multiturn, full-duplex, and multilingual systems need tests that expose failures hidden by aggregate speech scores ([[2026.iwsds-1.10]], [[2601.13742]]).

- **Automatic metrics are useful tools, but they do not replace targeted judgment.** WER and CER
  can disagree with human intelligibility. Speaker embeddings can rank a synthetic voice above its
  reference. Automatic MOS predictors can reverse human rankings. PESQ, STOI, and MCD can also
  disagree with perceived quality ([[2403.16973|VoiceCraft]], [[2406.18009|E2 TTS]],
  [[2508.00317]], [[2507.01611]]).
- **Speech quality has several separate dimensions.** Naturalness, intelligibility, identity,
  prosody, diversity, emotion, latency, and robustness can change independently. An evaluation
  should use a small set of metrics chosen for the intended use. A long generic leaderboard does
  not solve the problem.
- **Clean, in-domain tests hide real-world failures.** Performance gaps often grow under noise,
  reverberation, spontaneous speech, unfamiliar speakers, or domain shift
  ([[2403.16973|VoiceCraft]], [[2506.21875|WildSpeech-Bench]]).
- **Text-only tests miss important parts of spoken interaction.** Transcripts and text judges do
  not capture timing, emotion, speaker traits, background sound, or non-verbal behavior. This is a
  major limit for spoken agents and full-duplex systems ([[2508.18240|MTalk-Bench]],
  [[2507.23159|Full-Duplex-Bench v1.5]]).
- **Learned judges work well only for some capabilities.** SSL-based MOS predictors are useful and
  mature. LLM and audio-LM judges work better for instruction following and rubric checks than for
  fine prosody or raw-waveform cues ([[2204.02152|UTMOS]],
  [[2506.16381|InstructTTSEval]], [[2509.19928]]).
- **New tests cover behavior and social impact.** Recent work measures multi-turn reasoning,
  full-duplex timing, fairness, clinical suitability, and watermark robustness. Aggregate MOS or
  accuracy cannot expose these failures.
- **Q4 makes evaluation more specific to each intervention.** Full-duplex tests separate fast
  response from false interruption. Fairness audits expose group differences hidden by averages.
  Watermark tests use realistic transformations, not only basic noise
  ([[2507.23159|Full-Duplex-Bench v1.5]],
  [[interspeech-2025-2328|A Watermark for Auto-Regressive Speech Generation Models]]).

## Method Landscape

| Evaluation layer | Best use | Main limit |
|---|---|---|
| **Human listening and interaction tests** | Naturalness, preference, identity, emotion, and complete behavior | Expensive and sensitive to test design; scores can saturate near the quality ceiling |
| **Task proxies** | WER/CER for content, speaker embeddings for identity, and classifiers for emotion | Measures the proxy model as well as the speech |
| **Signal and perceptual metrics** | Fast checks of distortion, reconstruction, or intelligibility | Rankings can change across architectures, sampling rates, and domains |
| **Learned quality and LLM judges** | Large-scale screening and rubric scoring | Sensitive to domain shift, level of detail, and fine acoustic differences |
| **Capability-specific benchmarks** | Dialogue, timing, fairness, clinical use, and codec behavior | Protocols remain fragmented across papers |

## Key Trade-offs

- **Scale versus validity.** Automatic scores support large tests. Human tests remain necessary for
  subtle, perceptual, or poorly modeled properties.
- **Common metrics versus task fit.** MOS or WER helps comparison across papers. A metric designed
  for prosody, accent, identity, timing, or clinical speech can be more informative.
- **System ranking versus sample diagnosis.** A predictor can rank complete systems well but fail
  on individual utterances ([[2507.06116]]).
- **Reconstruction versus downstream use.** A codec can reconstruct speech well and still produce
  poor tokens for a generative model ([[2025.naacl-srw.6]], [[2506.10274]]).
- **Target-score gains versus hidden losses.** Preference optimization, distillation, or alignment
  can improve one metric while reducing prosodic diversity ([[2507.14988]], [[2509.19928]]).
- **Standard protocols versus population validity.** Shared tests improve comparison. Clinical,
  accented, low-resource, and assistive speech still need validation for the target population.

## Open Questions

- Can LLM and audio-LM judges measure fine prosody and non-verbal audio reliably?
- What should complement or replace MOS and MUSHRA near the quality ceiling?
- Can full-duplex and spoken-dialogue evaluation use shared protocols instead of separate lab
  pipelines?
- How should codec tests combine reconstruction, semantic retention, noise robustness, and
  downstream generation?
- Will fairness, accessibility, and multi-turn tests become standard parts of evaluation?

## Go Deeper

Read [[concepts/evaluation-metrics-in-depth|Evaluation Metrics: In Depth]] for the detailed evidence
on metric disagreement, learned judges, subjective-test limits, codec evaluation, spoken-agent
benchmarks, and fit-for-purpose test design.

## Scope

The review covers 396 papers through Q1 2026. The claim graph contains 32 clusters (25 strongly supported, 6 emerging, 1 contested). Many entries are TTS, voice
conversion, codec, or spoken-agent papers that expose one evaluation problem rather than introduce
a metric. The graph is broad, but it is not a formal meta-analysis. Citations are representative;
complete evidence remains in `wiki/_claims/evaluation-metrics.yaml`.

---

_This page is generated from `wiki/_claims/evaluation-metrics.yaml` (digest date: 2026-11-29). For complete structured claims and paper-level provenance, use the source YAML._
