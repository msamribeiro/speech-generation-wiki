---
concept: prosody-control
render_type: in-depth
title: "Prosody Control: In Depth"
source_digest_date: 2026-12-19
paper_count: 184
generation:
  schema_version: 2
  date: "2026-12-25"
  stage: render
  mode: full
  runtime: codex
  provider: openai
  agent: speech-generation-render-agent
  model: "gpt-5"
  commit: "320cbc5"
---

For the concise view, see [[concepts/prosody-control|Prosody Control]]. Complete provenance remains in `wiki/_claims/prosody-control.yaml`.

## Findings at a Glance

- Explicit prediction or conditioning of pitch, energy, and duration enables interpretable prosodic control and reduces variation left unresolved by text alone. (strongly supported, high confidence.)
- Stochastic prosody models preserve one-to-many variation better than deterministic regression while maintaining competitive synthesis quality. (strongly supported, high confidence.)
- Increasing prosodic diversity or transformation strength can reduce naturalness, intelligibility, or speaker similarity beyond a task-dependent operating range. (strongly supported, high confidence.)
- Separating prosody from linguistic content and speaker timbre enables more independent transfer and manipulation of speaking style. (strongly supported, high confidence.)
- Reference prompts transfer prosodic style effectively, but can leak speaker identity, content, pitch, or recording conditions into the output. (strongly supported, high confidence.)
- Linguistic and conversational context improves prediction of phrasing, prominence, stress, pitch, and duration over sentence-isolated or word-level conditioning. (strongly supported, high confidence.)
- Duration, pause, and alignment modeling are central to intelligible rhythm, stress, phrasing, and cross-modal synchronization. (strongly supported, high confidence.)
- Word- and phoneme-level prosodic control is less reliable than utterance-level style control because local timing and linguistic interactions must be modeled explicitly. (strongly supported, high confidence.)
- Targeted expressive data or fine-tuning improves prosodic contrasts that broad read-speech training does not reliably produce. (strongly supported, high confidence.)
- Self-supervised speech representations provide strong prosodic signals, but remain entangled with speaker identity, content, or task-specific information. (strongly supported, high confidence.)
- Fine-grained multi-attribute control exposes cross-attribute interference unless representations and guidance explicitly separate the controlled factors. (strongly supported, high confidence.)
- Reward-guided post-training can improve emotion, emphasis, and melody control, but evidence is still limited to a small set of reward definitions and tasks. (emerging, medium confidence.)

## Scope

The review covers 184 distinct papers published through September 30, 2026. Of the 22 claims, 19 have strong support and 3 remain preliminary. It combines direct experiments, architecture variants, controls, evaluation cautions, infrastructure, and historical context. Repeated use of one backbone, dataset, organization, codec, or survey is not treated as fully independent confirmation. Numerical results are not pooled across unmatched protocols.

These labels describe encoded evidence, not complete field coverage. The remaining emerging cluster concerns reward-guided post-training, where encouraging control gains have not yet been matched across reward definitions and tasks.

## Research Landscape

**Explicit acoustic variance control** groups 89 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Emotion and expressive prosody control** groups 62 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Latent and reference-based prosody transfer** groups 47 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Disentangled prosody, content, and timbre** groups 44 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Linguistic and dialogue-context prosody prediction** groups 26 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Structured and language-mediated prosody control** groups 39 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Language- and domain-specific prosody modeling** groups 36 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Stochastic generative prosody models** groups 21 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Multimodal and visual prosody conditioning** groups 11 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Signal-level pitch and contour modification** groups 18 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Shared speech–singing prosody representations** groups 15 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Implicit scale- and data-driven prosody modeling** groups 18 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Prosody analysis and evaluation methods** groups 24 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Voice-quality and paralinguistic feature control** groups 13 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Reward-based control** can focus an update on a single word. [[interspeech-2026-2018|CraftTTS]] uses marked examples of stress and speed. Check adjacent words to see whether the edit has changed the rhythm of the entire phrase.

## What the Research Shows

### Acoustic and stochastic control

**Current assessment:** Explicit prediction or conditioning of pitch, energy, and duration enables interpretable prosodic control and reduces variation left unresolved by text alone. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2006.04558|FastSpeech 2: Fast and High-Quality End-to-End Text to Speech]], [[2104.00355|Speech Resynthesis from Discrete Disentangled Self-Supervised Representations]], [[2025.coling-main.352|DiffStyleTTS: Diffusion-based Hierarchical Prosody Modeling for Text-to-Speech with Diverse and Controllable Styles]]. Evidence spans different acoustic backbones and attribute subsets; improvements in one variable do not guarantee joint control.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Stochastic prosody models preserve one-to-many variation better than deterministic regression while maintaining competitive synthesis quality. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2025.coling-main.352|DiffStyleTTS: Diffusion-based Hierarchical Prosody Modeling for Text-to-Speech with Diverse and Controllable Styles]], [[2025.coling-main.518|ProsodyFlow: High-fidelity Text-to-Speech through Conditional Flow Matching and Prosody Modeling with Large Speech Language Models]], [[2025.acl-long.346|ControlSpeech: Towards Simultaneous and Independent Zero-shot Speaker Cloning and Zero-shot Language Style Control]]. Reported gains use different latent spaces, inference budgets, and diversity metrics.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Increasing prosodic diversity or transformation strength can reduce naturalness, intelligibility, or speaker similarity beyond a task-dependent operating range. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2025.coling-main.352|DiffStyleTTS: Diffusion-based Hierarchical Prosody Modeling for Text-to-Speech with Diverse and Controllable Styles]]. The location of the operating point depends on representation, sampling scale, and evaluation protocol.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Transfer and factorization

**Current assessment:** Separating prosody from linguistic content and speaker timbre enables more independent transfer and manipulation of speaking style. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2406.07855|VALL-E R: Robust and Efficient Zero-Shot Text-to-Speech Synthesis via Monotonic Alignment]], [[2025.acl-long.346|ControlSpeech: Towards Simultaneous and Independent Zero-shot Speaker Cloning and Zero-shot Language Style Control]], [[2508.08399|Exploring Disentangled Neural Speech Codecs from Self-Supervised Representations]]. Several systems still retain speaker-correlated information or pay an intelligibility cost.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Reference prompts transfer prosodic style effectively, but can leak speaker identity, content, pitch, or recording conditions into the output. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2025.naacl-long.242|StyleTTS-ZS: Efficient High-Quality Zero-Shot Text-to-Speech Synthesis with Distilled Time-Varying Style Diffusion]], [[2508.11273|EmoSSLSphere: Multilingual Emotional Speech Synthesis with Spherical Vectors and Discrete Speech Tokens]], [[interspeech-2025-0948|PromptEVC: Controllable Emotional Voice Conversion with Natural Language Prompts]]. Prompt duration, pairing policy, and same-speaker training assumptions materially affect both transfer and leakage.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Self-supervised speech representations provide strong prosodic signals, but remain entangled with speaker identity, content, or task-specific information. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2104.00355|Speech Resynthesis from Discrete Disentangled Self-Supervised Representations]], [[2025.coling-main.518|ProsodyFlow: High-fidelity Text-to-Speech through Conditional Flow Matching and Prosody Modeling with Large Speech Language Models]], [[2507.03912|Prosody Labeling with Phoneme-BERT and Speech Foundation Models]]. Which SSL layer or objective is best depends on whether the downstream task values reconstruction, transfer, or factor separation.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Context and local timing

**Current assessment:** Linguistic and conversational context improves prediction of phrasing, prominence, stress, pitch, and duration over sentence-isolated or word-level conditioning. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2507.03912|Prosody Labeling with Phoneme-BERT and Speech Foundation Models]], [[2025.acl-long.1471|The time scale of redundancy between prosody and linguistic context]], [[2025.unlp-1.11|Context-Aware Lexical Stress Prediction and Phonemization for Ukrainian TTS Systems]]. Different attributes depend on asymmetric past and future context windows, and longer context is not uniformly beneficial.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Duration, pause, and alignment modeling are central to intelligible rhythm, stress, phrasing, and cross-modal synchronization. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2006.04558|FastSpeech 2: Fast and High-Quality End-to-End Text to Speech]], [[2406.07855|VALL-E R: Robust and Efficient Zero-Shot Text-to-Speech Synthesis via Monotonic Alignment]], [[2025.coling-main.352|DiffStyleTTS: Diffusion-based Hierarchical Prosody Modeling for Text-to-Speech with Diverse and Controllable Styles]]. Fine-grained duration control can become unstable, and alignment supervision is costly or language-dependent.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Word- and phoneme-level prosodic control is less reliable than utterance-level style control because local timing and linguistic interactions must be modeled explicitly. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2406.07855|VALL-E R: Robust and Efficient Zero-Shot Text-to-Speech Synthesis via Monotonic Alignment]], [[2025.coling-main.352|DiffStyleTTS: Diffusion-based Hierarchical Prosody Modeling for Text-to-Speech with Diverse and Controllable Styles]], [[2507.03912|Prosody Labeling with Phoneme-BERT and Speech Foundation Models]]. Local control results are concentrated in emphasis, emotion, and duration tasks rather than a shared comprehensive benchmark.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Data, structure, and language

**Current assessment:** Targeted expressive data or fine-tuning improves prosodic contrasts that broad read-speech training does not reliably produce. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[interspeech-2025-2159|Generating Consistent Prosodic Patterns from Open-Source TTS Systems]]. Improvements often fail to generalize uniformly across contrast types, speakers, or domains.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Structured tags, SSML, or numerical vocal plans provide more precise prosodic control than unconstrained free-form generation. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2508.17494|Improving French Synthetic Speech Quality via SSML Prosody Control]]. Structured plans increase precision but require an interpretation layer and may constrain unanticipated attributes.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Tonal, stress-marked, low-resource, and historical languages require language-specific representations or preprocessing for reliable prosody. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2507.03912|Prosody Labeling with Phoneme-BERT and Speech Foundation Models]], [[2025.acl-industry.42|Scaling Under-Resourced TTS: A Data-Optimized Framework with Advanced Acoustic Modeling for Thai]], [[2025.unlp-1.11|Context-Aware Lexical Stress Prediction and Phonemization for Ukrainian TTS Systems]]. Evidence is distributed across languages and tasks with few shared evaluation sets.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Model scale and broad training data improve implicit prosody rendering even without explicit prosodic annotation. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2402.08093|BASE TTS: Lessons from building a billion-parameter Text-to-Speech model on 100K hours of data]], [[2502.04128|Llasa: Scaling Train-Time and Inference-Time Compute for Llama-based Speech Synthesis]], [[2025.acl-long.1471|The time scale of redundancy between prosody and linguistic context]]. Scale is confounded with data quality, architecture, and evaluation difficulty.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Emotion and multimodal evidence

**Current assessment:** Objective prosody and alignment metrics do not consistently predict perceived naturalness, expressiveness, or control success. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2509.00675|Speaker-Conditioned Phrase Break Prediction for Text-to-Speech with Phoneme-Level Pre-trained Language Model]]. Disagreement varies by task and metric; objective measures remain useful for diagnosis even when unsuitable as sole endpoints.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Visual and other multimodal cues add information for prosody, emotion, timing, or duration beyond text-only conditioning. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2025.ccl-1.77|HFSD-V2C: Zero-Shot Visual Voice Cloning Via Hierarchical Face-Styled Diffusion Model]], [[2508.04585|UniTalker: Conversational Speech-Visual Synthesis]], [[interspeech-2025-1494|VisualSpeech: Enhancing Prosody Modeling in TTS Using Video]]. Benefits are dimension-specific and cross-modal fusion designs do not transfer uniformly between speech, dubbing, and singing.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Hierarchical or localized emotion modeling improves expressive prosody compared with a single global emotion representation. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2025.findings-naacl.38|Prompt-Guided Selective Masking Loss for Context-Aware Emotive Text-to-Speech]], [[2507.04598|Multi-Step Prediction and Control of Hierarchical Emotion Distribution in Text-to-Speech Synthesis]], [[2025.ccl-1.77|HFSD-V2C: Zero-Shot Visual Voice Cloning Via Hierarchical Face-Styled Diffusion Model]]. Local emotion targets are harder to infer from text and can accumulate prediction errors across levels.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Joint speech–singing learning and shared pitch or rhythm representations can improve expressive generation across both domains. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2304.09116|NaturalSpeech 2: Latent Diffusion Models are Natural and Zero-Shot Speech and Singing Synthesizers]], [[interspeech-2025-0347|PeriodCodec: A Pitch-Controllable Neural Audio Codec Using Periodic Signals for Singing Voice Synthesis]], [[2508.16332|Vevo2: A Unified and Controllable Framework for Speech and Singing Voice Generation]]. Cross-domain gains coexist with distribution mismatch in pitch range, rhythm, and annotation conventions.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Joint control and reward guidance

Q4 2025 work shifts the control problem from changing one attribute at a time to coordinating several attributes without collateral effects. [[2512.09504|DMP-TTS]] and [[2510.25566|PitchFlower]] reinforce the graph-wide finding that manipulating pitch, emotion, emphasis, or another local factor can disturb intelligibility, identity, naturalness, or a second control target. The result is not evidence against fine-grained control; it makes factor separation, guidance calibration, and multi-dimensional evaluation part of the control method itself.

Reward-guided post-training provides a complementary route. [[2510.05758|EMORL-TTS]] shows how a learned or automatic reward can sharpen emotion-oriented behavior after supervised training, while related melody and emphasis work extends the idea beyond a single attribute. The cluster remains emerging because reward definitions, training procedures, and evaluation tasks differ, and the broader alignment literature shows that optimizing a narrow proxy can displace an unmeasured quality. The practical standard is therefore a matched supervised baseline plus held-out checks for intelligibility, speaker similarity, naturalness, and untargeted prosodic dimensions.

## Where Findings Disagree

**Increasing prosodic diversity or transformation strength can reduce naturalness, intelligibility, or speaker similarity beyond a task-dependent operating range.** is now strongly supported. What remains unresolved is where that operating point lies for each representation, sampling scale, speaker, and evaluation protocol.

**Targeted expressive data or fine-tuning improves prosodic contrasts that broad read-speech training does not reliably produce.** is now strongly supported. Generalization still varies across contrast types, speakers, and domains, so the disagreement concerns transfer rather than the direction of the effect.

**Objective prosody and alignment metrics do not consistently predict perceived naturalness, expressiveness, or control success.** is strongly supported, while disagreement remains about which diagnostic metrics transfer across tasks and how much weight they deserve beside listening tests.

**Structured tags, SSML, or numerical vocal plans provide more precise prosodic control than unconstrained free-form generation.** is strongly supported, while the cost of an interpretation layer and the constraint on unanticipated attributes remain design trade-offs.

## How the Field Is Changing

### Can a system change speed without changing identity?

[[2609.33810|A speaking-rate study]] adjusted internal activations in three autoregressive systems. Settings calibrated on LibriTTS slowed speech to roughly 68–77% of its original rate or sped it up to 121–133% on another test set. These ranges describe the tested models. The same setting need not produce the same rate in a different voice.

[[2604.26281|DiffAnon]] illustrates why a privacy test needs to accompany a prosody test. Reducing the influence of prosody made verification harder under one attacker setting and weakened pitch tracking. A privacy application may accept that cost. A dubbing system may need to preserve the original pitch contour.

Duration, pauses, and alignment provide direct rhythm controls, with local precision and attribute leakage remaining difficult. [[2603.07550|Rule-based L2 accent synthesis]] varies timing independently of phoneme substitutions, making the rhythm contribution to perceived accent measurable. [[2603.11683|Causal prosody mediation]] shows that duration, pitch, and energy miss some voice-quality cues. Evaluate the chosen prosody controls at the span where they act and track changes in other attributes.

Prosody control moves from explicit pitch, energy, and duration predictors toward stochastic latent generators and flow matching by 2024–2025.

The 2025 literature increasingly targets word- and phoneme-level control rather than utterance-level style alone.

Reference prompting remains common, but 2025 work increasingly treats prompt leakage and speaker–prosody entanglement as first-class failure modes.

Language models appear both as prosody predictors and as interfaces that translate free-form requests into structured tags, SSML, or numerical plans.

Evaluation broadens in 2025 from contour reconstruction toward perceptual diversity, contextual appropriateness, attribute leakage, and human–metric disagreement.

Q4 2025 adds a distinct systems-level concern: control methods are increasingly judged by interactions among attributes rather than success on one requested dimension. It also introduces reward-guided post-training as a promising but not yet mature control mechanism, linking prosody control to the wider speech-alignment literature.

## Implications

- How should prosodic control be represented so local timing, global style, and speaker identity remain independently editable; design experiments and reporting so this question can be answered under matched conditions.
- Which objective and automatic metrics reliably predict human judgments of prosodic naturalness, diversity, and instruction adherence; design experiments and reporting so this question can be answered under matched conditions.
- Where is the practical operating frontier between prosodic diversity and naturalness for stochastic generators; design experiments and reporting so this question can be answered under matched conditions.
- How much linguistic, dialogue, and acoustic context is needed for each prosodic attribute; design experiments and reporting so this question can be answered under matched conditions.
- Can language-independent prosody models retain tonal, stress, and phonemic-length distinctions without language-specific supervision; design experiments and reporting so this question can be answered under matched conditions.
- Which SSL representations and layers preserve useful prosody while minimizing speaker and content leakage; design experiments and reporting so this question can be answered under matched conditions.

## Representative Reading Path

1. **Investigate explicit pitch energy duration enable controllability.** Read [[2006.04558|FastSpeech 2: Fast and High-Quality End-to-End Text to Speech]], [[2104.00355|Speech Resynthesis from Discrete Disentangled Self-Supervised Representations]], [[2025.coling-main.352|DiffStyleTTS: Diffusion-based Hierarchical Prosody Modeling for Text-to-Speech with Diverse and Controllable Styles]] to understand the mechanism, then use the recorded caveat to frame comparisons.
2. **Investigate stochastic models preserve one to many prosody.** Read [[2025.coling-main.352|DiffStyleTTS: Diffusion-based Hierarchical Prosody Modeling for Text-to-Speech with Diverse and Controllable Styles]], [[2025.coling-main.518|ProsodyFlow: High-fidelity Text-to-Speech through Conditional Flow Matching and Prosody Modeling with Large Speech Language Models]], [[2025.acl-long.346|ControlSpeech: Towards Simultaneous and Independent Zero-shot Speaker Cloning and Zero-shot Language Style Control]] to understand the mechanism, then use the recorded caveat to frame comparisons.
3. **Investigate prosodic diversity trades off with naturalness.** Read [[2025.coling-main.352|DiffStyleTTS: Diffusion-based Hierarchical Prosody Modeling for Text-to-Speech with Diverse and Controllable Styles]] to understand the mechanism, then use the recorded caveat to frame comparisons.
4. **Investigate disentanglement enables independent prosody transfer.** Read [[2406.07855|VALL-E R: Robust and Efficient Zero-Shot Text-to-Speech Synthesis via Monotonic Alignment]], [[2025.acl-long.346|ControlSpeech: Towards Simultaneous and Independent Zero-shot Speaker Cloning and Zero-shot Language Style Control]], [[2508.08399|Exploring Disentangled Neural Speech Codecs from Self-Supervised Representations]] to understand the mechanism, then use the recorded caveat to frame comparisons.
5. **Investigate reference prompts transfer prosody but leak attributes.** Read [[2025.naacl-long.242|StyleTTS-ZS: Efficient High-Quality Zero-Shot Text-to-Speech Synthesis with Distilled Time-Varying Style Diffusion]], [[2508.11273|EmoSSLSphere: Multilingual Emotional Speech Synthesis with Spherical Vectors and Discrete Speech Tokens]], [[interspeech-2025-0948|PromptEVC: Controllable Emotional Voice Conversion with Natural Language Prompts]] to understand the mechanism, then use the recorded caveat to frame comparisons.
6. **Investigate linguistic context improves prosody prediction.** Read [[2507.03912|Prosody Labeling with Phoneme-BERT and Speech Foundation Models]], [[2025.acl-long.1471|The time scale of redundancy between prosody and linguistic context]], [[2025.unlp-1.11|Context-Aware Lexical Stress Prediction and Phonemization for Ukrainian TTS Systems]] to understand the mechanism, then use the recorded caveat to frame comparisons.
7. **Investigate Q4 2025 multi-attribute control and reward guidance.** Read [[2510.25566|PitchFlower]], [[2512.09504|DMP-TTS]], and [[2510.05758|EMORL-TTS]] together; compare the requested gain with interference in identity, intelligibility, naturalness, and untargeted prosodic attributes.

## Structured Source

Complete structured claims and provenance are in [`wiki/_claims/prosody-control.yaml`](../_claims/prosody-control.yaml).

---

_This page is generated from `wiki/_claims/prosody-control.yaml` (digest date: 2026-12-19)._
