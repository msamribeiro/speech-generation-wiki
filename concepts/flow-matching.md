---
slug: flow-matching
concept: flow-matching
render_type: overview
title: Flow Matching
aliases: [conditional flow matching, CFM, OT-CFM, rectified flow, flow-based speech generation]
status: established
last_reviewed: 2026-12-16
source_digest_date: 2026-11-29
paper_count: 196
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
> Flow matching trains a model to move noise into a speech representation along a continuous
> path. It is now a main continuous-output method for TTS and voice conversion. Across 148 reviewed
> papers, it often reaches high quality with fewer sampling steps than conventional diffusion.

## Current State

**Q2 2026 update.** Q2 2026 flow-matching work broadens discrete-state paths, direct-waveform generation, continuous latents, conditional guidance, and one-step objectives, while representation choice and aggressive acceleration continue to expose intelligibility, speaker-fidelity, and prosody trade-offs. Reassessment changed the strength of evidence for: Discrete flow matching defined directly over factorized speech-attribute token subspaces, using multi-head velocity prediction with a separate head per subspace, can achieve competitive naturalness and superior prosody reconstruction compared to continuous-space flow-matching and diffusion TTS baselines trained on comparable data, while matching the inference latency of single-step continuous flow-matching systems at higher NFE; Conditioning a flow-matching trajectory on the original speech density path can support end-to-end speech editing while preserving unedited context. Representative evidence includes [[2605.06407|WavCube: Unifying Speech Representation for Understanding and Generation via Semantic-Acoustic Joint Modeling]], [[2606.03455|WavTTS: Towards High-Quality Zero-Shot TTS via Direct Raw Waveform Modeling]] and [[2606.09048|BareWave: Waveform-Native Flow-Matching Text-to-Speech]].

Flow matching retains its speed advantage in several reviewed settings, with solver, target representation, and streaming constraints shaping the usable step budget ([[2602.09041]], [[2602.11477]]).

- **Flow matching often reduces sampling cost without reducing speech quality.** This pattern
  appears across TTS, voice conversion, vocoding, and other target representations. The size of
  the advantage still depends on the solver and step budget
  ([[2210.02747]], [[2025.acl-long.313|F5-TTS]], [[2412.04724|StableVC]],
  [[iclr-2025-tQ1PmLfPBL|PeriodWave]]).
- **Acceleration is a family of strategies, not one technique.** Distillation, learned priors,
  non-uniform scheduling, caching, coupled source distributions, and specialized solvers can cut
  generation to roughly one to four steps. Each method makes a different trade-off among speed,
  naturalness, diversity, memory, and retraining cost ([[2025.acl-long.1043|OZSpeech]],
  [[2507.14988|DMOSpeech 2]]).
- **Alignment-free non-autoregressive TTS is feasible but not free of trade-offs.**
  [[2406.18009|E2 TTS]] and [[2025.acl-long.313|F5-TTS]] learn text-speech alignment without a
  conventional duration model, while later work finds slower convergence, language-specific
  failures, hallucination risk, and reduced prosodic diversity.
- **The method has expanded beyond mel-spectrogram generation.** It now appears in raw-waveform
  vocoders, codec postfilters, auxiliary prosody and speaker latents, continuous autoregressive
  heads, multilingual adaptation, and control modules.
- **Classifier-free guidance is useful but not a solved conditioning recipe.** Naive transfer from
  image diffusion can require language-, architecture-, and timestep-dependent tuning for
  zero-shot speaker similarity ([[2509.19668]]).
- **Many frontier claims remain architecture-specific.** Single-step generation, data-efficient
  learned priors, training-free emotion steering, discrete-space flow matching, and several
  low-resource adaptations need broader replication.
- **Q4 connects flow to autoregressive planning, adaptation, streaming, and post-training.**
  [[2502.11128|FELLE]] uses token-wise coarse-to-fine flow inside an autoregressive system;
  [[2510.08373|DialoSpeech]] applies flow to long dialogue; and preference alignment can operate in
  velocity space. These results broaden utility, but do not make pure flow, AR–flow hybrids, and
  chunked causal flow interchangeable.

## Method Landscape

| Family | Practical role | Main trade-off |
|--------|----------------|----------------|
| **Pure non-autoregressive flow TTS/VC** | Generate an utterance in parallel from text and reference speech | Fast utterance generation but implicit alignment can reduce robustness or diversity |
| **AR + flow acoustic decoder** | Let an autoregressive model plan style/content and a flow model render acoustics | Strong control and decoupling at the cost of sequential latency |
| **Accelerated or few-step flow** | Distill, reshape, cache, or solve the trajectory more efficiently | Different methods sacrifice different quality dimensions and are not directly interchangeable |
| **Flow vocoders and codec refiners** | Generate waveforms or restore detail lost through quantization | Higher quality than some GAN baselines but often slower in raw waveform generation |
| **Flow over auxiliary or continuous latents** | Model prosody, speaker embeddings, VAE latents, or AR output blocks | Modular and flexible, but evidence is thinner than for primary acoustic generation |

## Key Trade-offs

- **Sampling speed versus perceptual diversity.** Low step counts can preserve spectral quality
  while narrowing prosodic variation.
- **Implicit alignment versus robustness.** Removing duration supervision can improve naturalness,
  yet explicit alignment can reduce hallucination and improve difficult-language intelligibility.
- **Pure parallelism versus autoregressive control.** AR+flow hybrids provide stronger style or
  timbre separation but reintroduce sequential decoding.
- **Compactness versus speaker fidelity.** Efficient backbones can match larger systems on quality
  and intelligibility while trailing them on speaker similarity.
- **Guidance strength versus compute and stability.** CFG adds control but doubles per-step
  inference and requires careful scheduling.
- **Fast sampling versus fast training and streaming.** Few ODE steps do not guarantee rapid
  convergence, bounded-memory generation, or low end-to-end latency once alignment and decoding are
  included.

## Open Questions

- Which acceleration technique best preserves naturalness, speaker identity, and prosodic diversity
  at one to four steps?
- Does implicit alignment remain advantageous for expressive, spontaneous, and typologically
  diverse speech?
- Can flow vocoders close the remaining throughput gap with GAN vocoders?
- Which findings transfer across flow-matching backbones rather than one architectural lineage?
- Can conditioning and guidance become principled rather than empirically tuned per system?
- Which training-depth supervision and chunking strategy preserves long-form continuity without
  sacrificing the parallel advantage?

## Go Deeper

Read [[concepts/flow-matching-in-depth|Flow Matching: In Depth]] for the theoretical foundation,
acceleration landscape, alignment debate, conditioning evidence, architecture families, and newer
applications beyond acoustic modeling.

## Scope

The review covers 148 papers through Q1 2026. The claim graph contains 39 clusters (22 emerging, 17 strongly supported). It combines foundational theory with
evidence from TTS, voice conversion, vocoders, codecs, control, and adaptation. Several conclusions
hold across systems, but many newer branches still rely on one paper or one model lineage. The full
record is in
`wiki/_claims/flow-matching.yaml`.

---

_This page is generated from `wiki/_claims/flow-matching.yaml` (digest date: 2026-11-29).
Complete structured claims and paper-level provenance remain in the source YAML._
