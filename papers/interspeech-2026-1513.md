---
id: "interspeech-2026-1513"
title: "Bridging the Gap: A Hierarchical Framework for Cross-Modal Style Modeling in Expressive TTS"
authors: ["Jiale Chen", "Jiaxun Li", "Wei Li", "Yuanpeng Wang", "Yuehai Wang"]
organization: "Zhejiang University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [flow-matching]
conditioning: [text-conditioned, instruction-conditioned, emotion-conditioned, speaker-conditioned]
training: [supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["TextrolSpeech"]
datasets_eval: ["TextrolSpeech (balanced 8-emotion test split)"]
metrics:
  - name: MOS
    value: 4.15
    system: "OTAFlow (naturalness MOS, Track-1 text-only)"
    testset: "TextrolSpeech balanced test split"
  - name: UTMOS
    value: 2.90
    system: "OTAFlow (Track-1 text-only)"
    testset: "TextrolSpeech balanced test split"
  - name: SPK-SIM
    value: 89.80
    system: "OTAFlow (SECS x100, WavLM-SV, Track-1 text-only)"
    testset: "TextrolSpeech balanced test split"
  - name: MOS
    value: 4.15
    system: "OTAFlow (naturalness MOS, Track-2 timbre reference)"
    testset: "TextrolSpeech balanced test split"
  - name: UTMOS
    value: 2.88
    system: "OTAFlow (Track-2 timbre reference)"
    testset: "TextrolSpeech balanced test split"
  - name: SPK-SIM
    value: 92.61
    system: "OTAFlow (SECS x100, WavLM-SV, Track-2 timbre reference)"
    testset: "TextrolSpeech balanced test split"
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/chen26p_interspeech.html"
related_concepts: [instruction-conditioned-tts, flow-matching, emotion-synthesis, subjective-evaluation]
related_papers: ["2504.12867", "2506.21619", "2412.10117", "2309.03199", "interspeech-2025-2586", "2006.04558", "2106.06103", "2403.03100"]
field_significance:
  level: "moderate"
  type: [architectural-novelty]
generation:
  schema_version: 2
  date: "2026-12-13"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-ingest-agent
  model: "claude-opus-5-5"
  commit: "38f08da"
---

> [!abstract] Interspeech · 2026 · Conference
> **Jiale Chen et al.** (Zhejiang University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/chen26p_interspeech.html) · Demo: ✓ · Code: ✗
>
> OTAFlow builds a shared text-prompt/audio style space on a frozen CLAP model with optimal-transport, contrastive and attribute-classification losses, then uses a conditional flow-matching sampler to draw diverse audio-style embeddings from one natural-language style prompt for a flow-matching TTS backbone.

## Problem

Natural-language style prompts are a flexible way to control expressive TTS, but two problems make the control unreliable. First, prompt text and speech audio live in different embedding spaces, and off-the-shelf audio-text encoders do not map a style description close to matching speech. Second, one prompt corresponds to many valid acoustic realizations, so point-wise alignment objectives (one prompt, one target embedding) are unstable. Prior prompt-TTS systems use cross-modal metric learning or sample attributes with diffusion, while large LLM-based systems absorb the variability with data scale but give weaker explicit control over style factors (§1).

## Method

OTAFlow has three stages (§2).

**Stage 1: unified style space (§2.1).** A frozen CLAP text encoder and audio encoder embed the style prompt and the speech clip. Two lightweight trainable adapters, one per modality, map both into a shared style space, so both sides move toward a common geometry. Three losses train the adapters:

- an entropy-regularized optimal-transport loss, solved with the Sinkhorn algorithm over cosine distances, which treats a mini-batch of prompt and audio embeddings as two empirical distributions and aligns them at the distribution level;
- a symmetric InfoNCE contrastive loss through a projection head, which keeps instance-level text-audio correspondence that OT alone does not enforce;
- three auxiliary classification heads on the audio embedding (emotion, pitch, energy) trained with cross-entropy on dataset labels, to make the space separable along these expressive factors. The heads are dropped at inference.

**Stage 2: prompt-to-style sampler (§2.2).** With CLAP and the adapters frozen, a lightweight time-conditioned residual MLP learns a conditional flow-matching vector field that maps Gaussian noise to an audio-style embedding, conditioned on the text-style embedding. Classifier-free guidance (condition dropout in training, a guidance scale at inference) controls prompt adherence. Different noise draws give different audio-style embeddings for the same prompt, which is how the system addresses the one-to-many mapping.

![Figure 1: Overview of the proposed OTAFlow framework.](assets/interspeech-2026-1513/figure-2.png)

**Stage 3: downstream TTS (§2.3, §3.1).** The acoustic model is Matcha-TTS with its estimator replaced by a Diffusion Transformer (DiT) and conditions injected through AdaLN. It generates mel-spectrograms with a standard flow-matching objective, conditioned on phonemes, the sampled style embedding and a speaker condition (Figure 1), and a vocoder (not named) produces the waveform. Only the TTS model trains in this stage; the other modules stay frozen. The authors describe the style space as backend-agnostic, but test it only with this backbone.

Training uses TextrolSpeech (about 330 h of English expressive speech with natural-language style prompts), resampled to 22.05 kHz. Both training stages use Adam with a cosine schedule from 1e-4 to 1e-5, batch size 8, and 16-bit mixed precision (§3.1). Model sizes, the CLAP checkpoint, training steps and the OT regularization strength are not reported.

## Key Results

**Cross-modal retrieval (Table 1, gallery of 400).** The joint InfoNCE + OT space gives the highest recall and the lowest median rank in both directions: text-to-audio R@1 0.135, R@10 0.875, MedR 4; audio-to-text R@1 0.142, R@10 0.912, MedR 4. InfoNCE alone reaches text-to-audio R@10 0.560 (MedR 8) and audio-to-text R@10 0.530 (MedR 10). Frozen CLAP is near chance (text-to-audio R@10 0.037, MedR 178). OT alone barely moves text-to-audio retrieval (R@10 0.027, below raw CLAP; MedR 175), but it helps audio-to-text somewhat (R@10 0.072, MedR 73 vs 180 for raw CLAP). All trained variants include the auxiliary heads, so this table isolates the alignment losses, not the heads.

**Expressive TTS (Table 2).** The baselines are EmoVoice, IndexTTS2 and CosyVoice2, all used as pretrained on their own data. OTAFlow's TTS is trained in-domain on TextrolSpeech and evaluated on a TextrolSpeech split; the paper does not discuss this setting difference.

| Track | System | nMOS | sMOS | UTMOS | ESIM | SECS |
|---|---|---|---|---|---|---|
| 1: text only | EmoVoice | 4.06 ± 0.07 | 3.72 ± 0.08 | 2.56 | 61.47 | 87.74 |
| 1: text only | IndexTTS2 | 4.10 ± 0.06 | 3.80 ± 0.07 | 3.04 | 60.80 | 89.55 |
| 1: text only | CosyVoice2 | 4.12 ± 0.06 | 3.75 ± 0.07 | 2.87 | 67.76 | 86.97 |
| 1: text only | OTAFlow | 4.15 ± 0.08 | 3.88 ± 0.06 | 2.90 | 69.19 | 89.80 |
| 2: timbre reference | EmoVoice | 4.08 ± 0.04 | 3.90 ± 0.07 | 2.57 | 89.13 | 91.75 |
| 2: timbre reference | IndexTTS2 | 4.17 ± 0.06 | 4.05 ± 0.06 | 2.65 | 91.55 | 93.56 |
| 2: timbre reference | CosyVoice2 | 4.16 ± 0.06 | 3.98 ± 0.06 | 2.96 | 85.42 | 88.69 |
| 2: timbre reference | OTAFlow | 4.15 ± 0.05 | 4.10 ± 0.05 | 2.88 | 92.21 | 92.61 |

- In both tracks, OTAFlow has the highest style MOS (sMOS) and emotion similarity (ESIM, computed with emotion2vec). This supports the authors' claim of the best style consistency.
- The style margins are small. Track-1 sMOS is 3.88 vs 3.80 for IndexTTS2, and Track-2 sMOS is 4.10 vs 4.05; the reported intervals overlap.
- Naturalness does not improve. In Track 1, OTAFlow's nMOS 4.15 is within the intervals of CosyVoice2 (4.12) and IndexTTS2 (4.10), and IndexTTS2 has the higher UTMOS (3.04 vs 2.90). In Track 2, IndexTTS2 (4.17) and CosyVoice2 (4.16) have higher nMOS, and CosyVoice2 has the higher UTMOS (2.96 vs 2.88).
- Speaker similarity (SECS, WavLM-base-plus-sv) is highest for OTAFlow in Track 1 (89.80 vs 89.55 for IndexTTS2) but second in Track 2 (92.61 vs 93.56 for IndexTTS2).
- The paper does not report the number of listeners or the listening-test protocol.

**CFM ablation (Table 3).** A deterministic regression head that predicts one style embedding from the same text condition is compared with the flow-matching sampler. The sampler raises sMOS from 3.52 to 3.88, UTMOS from 2.75 to 2.90 and ESIM from 66.80 to 69.19. Its average pairwise style distance across samples for one prompt is 0.1279; the deterministic head gives 0 by construction. A 2-D embedding visualization (Figure 2) shows emotion clusters in the style space and sampled embeddings overlapping the audio-embedding distribution; it is qualitative only.

## Novelty Assessment

The contribution is a new training recipe for a prompt-style encoder, not a new TTS model. The parts are known: frozen CLAP encoders, InfoNCE, Sinkhorn OT and auxiliary attribute heads for the space; a small CFM network for sampling; and a Matcha-TTS/DiT acoustic model. Sampling style representations from a prompt with a generative model already appears in PromptTTS 2, which the paper cites. What is new is the combination: distribution-level OT alignment with instance-level contrastive learning in a shared prompt/audio style space, followed by a flow-matching sampler in that space. Table 1 shows that the two alignment losses are complementary, and Table 3 shows that the stochastic sampler beats a matched deterministic head.

The evidence for downstream benefit is weaker. The TTS comparison pits an in-domain model against general-purpose pretrained systems on that domain's test data, the style gains are a few hundredths to about 0.1 sMOS, and no ablation removes the OT term or the auxiliary heads from the full TTS pipeline. The paper also says the style space "disentangles text-driven style from acoustic timbre" in Track 2. That is supported only by the Track-2 sMOS/ESIM scores; there is no leakage test or ablation.

## Field Significance

Moderate — The paper shows that combining distribution-level OT with contrastive alignment closes much of the gap between a frozen audio-text encoder's prompt and speech embeddings: R@10 rises from near chance to about 0.9 in both directions. It also shows that a conditional flow-matching sampler over style embeddings outperforms a deterministic prompt-to-style mapping on style accuracy. The downstream TTS evidence comes from one small in-domain English dataset, so it is a useful data point for prompt-conditioned expressive TTS rather than a general result.

## Claims

- **supports:** Combining distribution-level optimal-transport alignment with instance-level contrastive learning yields a better shared text-prompt/speech style space than either objective alone.
  > *Evidence:* On frozen CLAP features with the same auxiliary heads, InfoNCE alone gives text-to-audio R@10 0.560 (MedR 8). OT alone gives 0.027 (MedR 175), against 0.037 (MedR 178) for raw CLAP. The joint objective gives 0.875 (MedR 4), with the same pattern for audio-to-text (0.530, 0.072 and 0.912). *(§3.2, Table 1)*
- **complicates:** Distribution-level alignment without an instance-level correspondence term does little to make prompt and speech embeddings retrievable from each other.
  > *Evidence:* The OT-only (Sinkhorn) variant stays near raw CLAP for text-to-audio retrieval (R@1 0.002, R@10 0.027 vs 0.000 and 0.037) and improves audio-to-text only modestly (R@10 0.072, MedR 73). *(§3.2, Table 1)*
- **supports:** Modeling the one-to-many mapping from a natural-language style prompt to acoustic style with a stochastic generative sampler improves style accuracy over a deterministic prompt-to-style mapping.
  > *Evidence:* With the conditional flow-matching sampler, sMOS is 3.88, UTMOS 2.90 and ESIM 69.19, against 3.52, 2.75 and 66.80 for a computation-matched deterministic regression head. Samples for the same prompt have an average pairwise style distance of 0.1279, against 0 for the deterministic head. *(§3.3, Table 3)*
- **refines:** A dedicated prompt-to-style module can give better style adherence than large pretrained instruction or emotion TTS systems without improving naturalness or speaker similarity.
  > *Evidence:* On a TextrolSpeech test split, OTAFlow has the highest sMOS and ESIM in both tracks (Track 1: 3.88 and 69.19; Track 2: 4.10 and 92.21). IndexTTS2 has higher UTMOS in Track 1 (3.04 vs 2.90), higher nMOS and SECS in Track 2 (4.17 vs 4.15, 93.56 vs 92.61), and CosyVoice2 has higher UTMOS in Track 2. The baselines are not trained on TextrolSpeech. *(§3.2, Table 2)*

## Limitations and Open Questions

> [!warning]
> All TTS results come from one English corpus (TextrolSpeech). OTAFlow is trained in-domain on it, while the EmoVoice, IndexTTS2 and CosyVoice2 baselines are used as pretrained on other data. The test set is a small emotion-balanced sample (described as 50 utterances across eight emotions), and the listener count is not reported, so the small style margins over baselines are hard to interpret.

- The claim that the style space separates prompt style from reference timbre (Track 2) is not tested directly. There is no leakage measurement or ablation of the auxiliary heads or the OT term inside the TTS pipeline.
- The style space is described as backend-agnostic but is evaluated with one backbone (Matcha-TTS with a DiT estimator). Transfer to codec-LM or larger flow-matching systems is untested.
- Style diversity is measured only as embedding distance; the paper does not show whether listeners perceive the sampled variants as distinct and all prompt-consistent.
- Model sizes, the CLAP checkpoint, the vocoder, the OT regularization weight, the guidance scale and the number of sampling steps are not reported, and no code is released.
- The auxiliary heads rely on dataset-provided emotion, pitch and energy labels, which limits the method to corpora with such labels.

## Wiki Connections

- [[instruction-conditioned-tts|Instruction-Conditioned TTS]] — Conditions TTS on natural-language style descriptions through a learned prompt/audio style space and a prompt-to-style sampler.
- [[flow-matching|Flow Matching]] — Uses conditional flow matching twice: a small MLP vector field samples style embeddings, and a DiT-based Matcha-TTS generates mel-spectrograms.
- [[emotion-synthesis|Emotion Synthesis]] — Emotion is the main evaluated style factor, through an emotion auxiliary head, an 8-emotion test set and emotion2vec-based ESIM.
- [[subjective-evaluation|Subjective Evaluation]] — Reports human naturalness and style MOS with confidence intervals for the system and three baselines, though without listener details.
- [[2309.03199|Matcha-TTS]] — Provides the downstream acoustic model, with its estimator replaced by a DiT and AdaLN conditioning.
- [[2504.12867|EmoVoice]] — Baseline for prompt-controlled emotional TTS in both tracks; it has the lowest sMOS and UTMOS in both.
- [[2506.21619|IndexTTS2]] — Baseline in both tracks; it has the highest UTMOS in Track 1 and the highest nMOS and SECS in Track 2, but lower sMOS and ESIM than OTAFlow.
- [[2412.10117|CosyVoice 2]] — Baseline in both tracks; it has the highest Track-2 UTMOS and the second-highest Track-1 ESIM.
- [[interspeech-2025-2586|Spotlight-TTS]] — Cited as a reference- and tag-based expressive TTS approach that motivates moving to natural-language prompts.
- [[2403.03100|NaturalSpeech 3]] — Cited as prior factorized speech modeling for disentangling speech attributes, which OTAFlow contrasts with distribution-level alignment.
