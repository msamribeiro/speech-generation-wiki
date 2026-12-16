---
concept: speaker-adaptation
render_type: in-depth
title: "Speaker Adaptation: In Depth"
source_digest_date: 2026-12-01
paper_count: 116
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

For the concise view, see [[concepts/speaker-adaptation|Speaker Adaptation]]. Complete provenance remains in `wiki/_claims/speaker-adaptation.yaml`.

## Findings at a Glance

- Multi-speaker training learns shared acoustic structure that improves synthesis and generalization across speakers. (strongly supported, high confidence.)
- Reference-audio conditioning enables synthesis or conversion for unseen speakers without full speaker-specific retraining. (strongly supported, high confidence.)
- Task-trained or locally conditioned speaker representations can preserve identity better than fixed global verification embeddings. (strongly supported, high confidence.)
- Speaker-cloning quality is sensitive to prompt duration, acoustic quality, and where the prompt enters the generation pipeline. (strongly supported, high confidence.)
- Few-shot speaker-specific fine-tuning generally improves identity and naturalness for distinctive, low-resource, or out-of-domain voices. (strongly supported, high confidence.)
- Adapters, LoRA, speaker vectors, and other parameter-efficient updates can personalize voices while limiting catastrophic forgetting. (strongly supported, high confidence.)
- Separating speaker identity from style, emotion, content, and prosody improves controllable personalization. (strongly supported, high confidence.)
- Speaker identity, naturalness, intelligibility, and expressive-style transfer frequently trade off during adaptation. (strongly supported, high confidence.)
- Cross-lingual and multilingual adaptation can preserve speaker identity, but language coverage and duration modeling create persistent variability. (strongly supported, high confidence.)
- Continuous acoustic representations often preserve speaker detail better than discrete content-oriented units in adaptation systems. (strongly supported, high confidence.)
- Generated or cross-modally inferred speaker representations enable reference-free voice creation. (strongly supported, high confidence.)
- Speaker information is distributed unevenly across network depth and generative timesteps, making location-aware supervision a promising but still emerging strategy. (emerging, medium confidence.)

## Scope

The review covers 111 papers through Q1 2026. The claim graph contains 19 clusters (17 strongly supported, 2 emerging). It combines direct experiments, architecture variants, controls, evaluation cautions, infrastructure, and historical context. Repeated use of one backbone, dataset, organization, codec, or survey is not treated as fully independent confirmation. Numerical results are not pooled across unmatched protocols.

The graph records 17 strongly supported, 2 emerging, and 0 contested clusters. The emerging findings concern automatic metric validity and the single-paper result on where speaker information resides within a generation trajectory.

## Research Landscape

**Autoregressive prompt-conditioned adaptation** groups 30 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Flow-matching speaker adaptation** groups 26 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**GAN-based speaker transfer and adaptation** groups 21 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Transformer encoder–decoder adaptation** groups 14 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**VAE latent speaker adaptation** groups 14 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Hybrid semantic–acoustic adaptation** groups 15 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

**Diffusion-based speaker adaptation** groups 12 paper memberships around a shared practical pattern. It overlaps with other families when a system combines representation, conditioning, and generation mechanisms.

## What the Research Shows

### Shared training and prompting

**Current assessment:** Multi-speaker training learns shared acoustic structure that improves synthesis and generalization across speakers. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[1609.03499|WaveNet: A Generative Model for Raw Audio]], [[1904.02882|LibriTTS: A Corpus Derived from LibriSpeech for Text-to-Speech]], [[2025.naacl-short.65|kNN Retrieval for Simple and Effective Zero-Shot Multi-speaker Text-to-Speech]]. Dataset balance, recording quality, and speaker coverage often vary together.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Reference-audio conditioning enables synthesis or conversion for unseen speakers without full speaker-specific retraining. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2301.02111|Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers]], [[2406.04904|XTTS: a Massively Multilingual Zero-Shot Text-to-Speech Model]], [[2505.07916|MiniMax-Speech: Intrinsic Zero-Shot Text-to-Speech with a Learnable Speaker Encoder]]. Performance depends on reference duration, cleanliness, content, and match to the training domain.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Speaker-cloning quality is sensitive to prompt duration, acoustic quality, and where the prompt enters the generation pipeline. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2301.02111|Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers]], [[2406.05370|VALL-E 2: Neural Codec Language Models are Human Parity Zero-Shot Text to Speech Synthesizers]], [[2409.03283|FireRedTTS: A Foundation Text-To-Speech Framework for Industry-Level Generative Speech Applications]]. Longer references do not uniformly help across architectures, and enhancement can damage already-clean prompts.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Codec-token language modeling supports in-context voice cloning through acoustic prompts without explicit speaker-specific training. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2301.02111|Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers]], [[2406.05370|VALL-E 2: Neural Codec Language Models are Human Parity Zero-Shot Text to Speech Synthesizers]]. Codec hierarchy and prompt placement affect how identity and acoustic detail are distributed.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Representations and factorization

**Current assessment:** Task-trained or locally conditioned speaker representations can preserve identity better than fixed global verification embeddings. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2505.07916|MiniMax-Speech: Intrinsic Zero-Shot Text-to-Speech with a Learnable Speaker Encoder]], [[2506.18296|JIS: A Speech Corpus of Japanese Idol Speakers with Various Speaking Styles]], [[interspeech-2025-0816|Bridging Speech and Singing: Multi-stage Speech-Prompted Singing Voice Conversion with Speaker Embedding Adaptation]]. Dedicated encoders may improve synthesis while becoming less comparable to verification embeddings.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Separating speaker identity from style, emotion, content, and prosody improves controllable personalization. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2508.08399|Exploring Disentangled Neural Speech Codecs from Self-Supervised Representations]], [[interspeech-2025-1440|FreeCodec: A Disentangled Neural Speech Codec with Fewer Tokens]], [[2509.16010|Fed-PISA: Federated Voice Cloning via Personalized Identity-Style Adaptation]]. Identity and expressive behavior overlap, so hard separation can erase speaker-specific phrasing and timing.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Continuous acoustic representations often preserve speaker detail better than discrete content-oriented units in adaptation systems. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2305.07243|Better speech synthesis through scaling]], [[2407.08551|Autoregressive Speech Synthesis without Vector Quantization]], [[iclr-2025-cuFzE8Jlvb|Continuous Autoregressive Modeling with Stochastic Monotonic Alignment for Speech Synthesis]]. Representation comparisons depend on token rate, decoder capacity, and whether semantic invariance is desirable.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Choosing an update strategy

**Current assessment:** Few-shot speaker-specific fine-tuning generally improves identity and naturalness for distinctive, low-resource, or out-of-domain voices. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2406.04904|XTTS: a Massively Multilingual Zero-Shot Text-to-Speech Model]], [[2409.03283|FireRedTTS: A Foundation Text-To-Speech Framework for Industry-Level Generative Speech Applications]], [[2025.findings-naacl.279|BnTTS: Few-Shot Speaker Adaptation in Low-Resource Setting]]. Benefits depend on data quality and can trade against the base model's generalization.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Adapters, LoRA, speaker vectors, and other parameter-efficient updates can personalize voices while limiting catastrophic forgetting. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2505.07916|MiniMax-Speech: Intrinsic Zero-Shot Text-to-Speech with a Learnable Speaker Encoder]], [[2508.09767|UtterTune: LoRA-Based Target-Language Pronunciation Edit and Control in Multilingual Text-to-Speech]], [[interspeech-2025-1344|Parameter-Efficient Fine-Tuning for Low-Resource Text-to-Speech via Cross-Lingual Continual Learning]]. Lightweight updates may underfit highly expressive voices or new linguistic coverage.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Flow-matching and diffusion generators support high-quality speaker adaptation with parallel generation and effective distillation. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2305.07243|Better speech synthesis through scaling]], [[2502.18924|MegaTTS 3: Sparse Alignment Enhanced Latent Diffusion Transformer for Zero-Shot Speech Synthesis]], [[2507.08319|Active Learning for Text-to-Speech Synthesis with Informative Sample Collection]]. Matched comparisons against autoregressive systems remain limited across data scale and inference budgets.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Generalization and robustness

**Current assessment:** Cross-lingual and multilingual adaptation can preserve speaker identity, but language coverage and duration modeling create persistent variability. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2406.04904|XTTS: a Massively Multilingual Zero-Shot Text-to-Speech Model]], [[2025.findings-naacl.279|BnTTS: Few-Shot Speaker Adaptation in Low-Resource Setting]], [[2503.11026|MAVFlow: Preserving Paralinguistic Elements with Conditional Flow Matching for Zero-Shot AV2AV Multilingual Translation]]. Language, accent, phonetic coverage, and training-data scale are rarely controlled independently.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Training-data scale and speaker diversity are major drivers of unseen-speaker similarity and robustness. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2301.02111|Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers]], [[2305.07243|Better speech synthesis through scaling]], [[2025.naacl-short.65|kNN Retrieval for Simple and Effective Zero-Shot Multi-speaker Text-to-Speech]]. Scale effects are confounded by filtering, transcription quality, architecture, and proprietary data.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Noise, channel, domain, and atypical-speech mismatch degrade reference-conditioned speaker adaptation unless explicitly addressed. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2301.02111|Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers]], [[2508.04996|REF-VC: Robust, Expressive and Fast Zero-Shot Voice Conversion with Diffusion Transformers]], [[2508.09702|M3PDB: A Multimodal, Multi-Label, Multilingual Prompt Database for Speech Generation]]. Robustness interventions can alter timbre or normalize speaker-specific characteristics.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Perception, assistance, and privacy

**Current assessment:** Speaker identity, naturalness, intelligibility, and expressive-style transfer frequently trade off during adaptation. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2406.04904|XTTS: a Massively Multilingual Zero-Shot Text-to-Speech Model]], [[2406.05370|VALL-E 2: Neural Codec Language Models are Human Parity Zero-Shot Text to Speech Synthesizers]], [[2502.18924|MegaTTS 3: Sparse Alignment Enhanced Latent Diffusion Transformer for Zero-Shot Speech Synthesis]]. The apparent trade-off changes with listener task and automatic metric choice.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Automatic speaker-similarity metrics can diverge from perceptual identity and adaptation suitability judgments. The graph rates this conclusion **emerging** with medium confidence. Examples include [[2406.18009|E2 TTS: Embarrassingly Easy Fully Non-Autoregressive Zero-Shot TTS]], [[2509.09631|DiFlow-TTS: Compact and Low-Latency Zero-Shot Text-to-Speech with Factorized Discrete Flow Matching]]. Embedding metrics reward consistency in their own representation space and may miss identity, style, or assistive suitability.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Speaker adaptation enables personalized assistive voices from limited or atypical reference speech. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2507.09282|ClaritySpeech: Dementia Obfuscation in Speech]], [[interspeech-2025-0596|Facilitating Personalized TTS for Dysarthric Speakers Using Knowledge Anchoring and Curriculum Learning]], [[interspeech-2025-1536|Fairness in Dysarthric Speech Synthesis: Understanding Intrinsic Bias in Dysarthric Speech Cloning using F5-TTS]]. Perceived communicative suitability may matter more than strict timbre matching in assistive settings.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

**Current assessment:** Speaker anonymization removes identity cues that adaptation systems otherwise seek to preserve, exposing a privacy–personalization tension. The graph rates this conclusion **strongly supported** with high confidence. Examples include [[2506.18296|JIS: A Speech Corpus of Japanese Idol Speakers with Various Speaking Styles]], [[2508.15565|Any-to-any Speaker Attribute Perturbation for Asynchronous Voice Anonymization]], [[2509.04667|DarkStream: real-time speech anonymization with low latency]]. Privacy gains can collapse under adaptive attacks and may not transfer across speaker extractors.

The practical consequence is to evaluate this mechanism under the intended speakers, languages, references, and operating conditions rather than infer a universal ranking from one system. Confidence would change most through matched, independently developed comparisons that preserve the same data, decoder, and perceptual protocol.

### Reference-free identities and supervision

**Current assessment:** Generated or cross-modally inferred speaker representations can create controllable voices without conventional target-speaker recordings. [[2025.findings-emnlp.1381|UniSpeaker]] aligns face, text, and other conditioning modalities to a shared speaker space, while [[2511.06246|IDMap]] and [[2511.07135|Generating Novel and Realistic Speakers for Voice Conversion]] generate pseudo-speaker embeddings directly. The evidence establishes feasibility across more than one mechanism, but not unique identity recovery: a description, face, or index defines a set of plausible voices rather than one acoustically verifiable target.

Q4 also adds a narrower architectural result. [[2511.09995|Time-Layer Adaptive Alignment]] finds speaker information distributed unevenly across flow layers and timesteps, and improves similarity by targeting alignment supervision accordingly. This remains emerging because the cluster rests on one study. It nevertheless changes the adaptation question from only *which embedding* to *where and when the generator should be supervised*.

## Where Findings Disagree

Codec-token in-context cloning is now strongly supported within the graph, while codec hierarchy and prompt placement still determine how identity and acoustic detail are distributed.

**Automatic speaker-similarity metrics can diverge from perceptual identity and adaptation suitability judgments.** remains emerging. Embedding metrics reward consistency in their own representation space and may miss identity, style, or assistive suitability. This limitation is retained in both render depths rather than averaged away.

## How the Field Is Changing

**Q2 2026 update.** Q2 2026 speaker-adaptation evidence adds sequence-level prompt representations, extreme low-resource architecture comparisons, continual speaker unlearning, and short fine-tuning of multilingual flow-matching backbones. Identity gains remain coupled to alignment stability, language-specific pronunciation, retained-speaker quality, and metric disagreement. Representative evidence includes [[2602.04160|PFluxTTS: Hybrid Flow-Matching TTS with Robust Cross-Lingual Voice Cloning and Inference-Time Model Fusion]], [[2608.26146|Vagdhenu: A Vrutta (Meter) Aware Shloka-to-Chant (TTS) System for Sanskrit]] and [[2605.25962|Continual Speaker Identity Unlearning with Minimal Interference]].

Reference conditioning preserves identity in many settings, with prompt quality and identity–style separation remaining central to adaptation. New reference-conditioned systems broaden the evidence for unseen voices ([[2601.12966]], [[2601.15596]], [[2601.13948]]). Their evidence also highlights dependence on reference conditions and the tension between identity and expressive variation. Compare speaker matching with listener judgments and test whether the requested style transfers without copying unrelated reference attributes.

Speaker adaptation has shifted from speaker-ID lookup and fixed embeddings toward reference-conditioned zero-shot and few-shot generation.

Codec language models, flow matching, and diffusion increasingly support adaptation without a dedicated per-speaker acoustic model.

Recent work increasingly combines global identity embeddings with local, semantic, prosodic, or style-specific conditioning.

Parameter-efficient personalization is expanding through adapters, LoRA, speaker vectors, and federated style modules.

Evaluation is moving beyond verification embeddings toward perceptual identity, robustness, expressive suitability, fairness, and privacy.

Q4 extends the design space toward reference-free identity generation and location-aware supervision inside continuous generators. Robustness work also broadens beyond clean read speech to whispered, spontaneous, cross-lingual, and singing inputs.

## Implications

- What reference duration, content, and acoustic quality are sufficient for robust adaptation across architectures and languages; design experiments and reporting so this question can be answered under matched conditions.
- Which speaker representation best preserves perceptual identity without importing prompt noise, prosody, or linguistic content; design experiments and reporting so this question can be answered under matched conditions.
- When should personalization use in-context prompting, parameter-efficient adaptation, or full speaker-specific fine-tuning; design experiments and reporting so this question can be answered under matched conditions.
- How can identity and expressive style be separated without erasing speaker-specific phrasing, timing, and accent; design experiments and reporting so this question can be answered under matched conditions.
- What listener-calibrated metric can compare speaker identity across TTS, voice conversion, atypical speech, and assistive use; design experiments and reporting so this question can be answered under matched conditions.
- How should speaker adaptation systems balance personalization with consent, privacy, misuse resistance, and revocation; design experiments and reporting so this question can be answered under matched conditions.

## Representative Reading Path

1. **Investigate multi speaker training learns shared voice structure.** Read [[1609.03499|WaveNet: A Generative Model for Raw Audio]], [[1904.02882|LibriTTS: A Corpus Derived from LibriSpeech for Text-to-Speech]], [[2025.naacl-short.65|kNN Retrieval for Simple and Effective Zero-Shot Multi-speaker Text-to-Speech]] to understand the mechanism, then use the recorded caveat to frame comparisons.
2. **Investigate reference conditioning enables unseen speaker adaptation.** Read [[2301.02111|Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers]], [[2406.04904|XTTS: a Massively Multilingual Zero-Shot Text-to-Speech Model]], [[2505.07916|MiniMax-Speech: Intrinsic Zero-Shot Text-to-Speech with a Learnable Speaker Encoder]] to understand the mechanism, then use the recorded caveat to frame comparisons.
3. **Investigate learned speaker encoders outperform fixed global embeddings.** Read [[2505.07916|MiniMax-Speech: Intrinsic Zero-Shot Text-to-Speech with a Learnable Speaker Encoder]], [[2506.18296|JIS: A Speech Corpus of Japanese Idol Speakers with Various Speaking Styles]], [[interspeech-2025-0816|Bridging Speech and Singing: Multi-stage Speech-Prompted Singing Voice Conversion with Speaker Embedding Adaptation]] to understand the mechanism, then use the recorded caveat to frame comparisons.
4. **Investigate prompt length and quality control cloning quality.** Read [[2301.02111|Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers]], [[2406.05370|VALL-E 2: Neural Codec Language Models are Human Parity Zero-Shot Text to Speech Synthesizers]], [[2409.03283|FireRedTTS: A Foundation Text-To-Speech Framework for Industry-Level Generative Speech Applications]] to understand the mechanism, then use the recorded caveat to frame comparisons.
5. **Investigate few shot fine tuning improves distinctive voice matching.** Read [[2406.04904|XTTS: a Massively Multilingual Zero-Shot Text-to-Speech Model]], [[2409.03283|FireRedTTS: A Foundation Text-To-Speech Framework for Industry-Level Generative Speech Applications]], [[2025.findings-naacl.279|BnTTS: Few-Shot Speaker Adaptation in Low-Resource Setting]] to understand the mechanism, then use the recorded caveat to frame comparisons.
6. **Investigate parameter efficient adaptation limits forgetting.** Read [[2505.07916|MiniMax-Speech: Intrinsic Zero-Shot Text-to-Speech with a Learnable Speaker Encoder]], [[2508.09767|UtterTune: LoRA-Based Target-Language Pronunciation Edit and Control in Multilingual Text-to-Speech]], [[interspeech-2025-1344|Parameter-Efficient Fine-Tuning for Low-Resource Text-to-Speech via Cross-Lingual Continual Learning]] to understand the mechanism, then use the recorded caveat to frame comparisons.
7. **Examine Q4 reference-free identities and supervision location.** Compare [[2025.findings-emnlp.1381|UniSpeaker]], [[2511.07135|Generating Novel and Realistic Speakers for Voice Conversion]], and [[2511.09995|Time-Layer Adaptive Alignment]] to separate identity generation from identity preservation and understand where supervision enters.

## Structured Source

Complete structured claims and provenance are in [`wiki/_claims/speaker-adaptation.yaml`](../_claims/speaker-adaptation.yaml).

---

_This page is generated from `wiki/_claims/speaker-adaptation.yaml` (digest date: 2026-12-01)._
