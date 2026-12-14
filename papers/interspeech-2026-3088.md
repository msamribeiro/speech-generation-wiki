---
id: "interspeech-2026-3088"
title: "ETC-TTS: Emotion Trajectory Learning for Controllable Emotional Text-to-Speech"
authors: ["Gaeun Kim", "Jaeuk Lee", "Joon-Hyuk Chang"]
organization: "Hanyang University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS]
architecture: [transformer-enc-dec, flow-matching]
conditioning: [text-conditioned, emotion-conditioned]
training: [supervised]
model_size: "34.1M trainable parameters"
codec_used: "none"
datasets_train: ["AIHub Korean emotional speech (approx. 80 h, 4 speakers, 7 emotions)", "ESD (Emotional Speech Dataset)"]
datasets_eval: ["AIHub Korean emotional speech (500-utterance test split)", "ESD (100-utterance test split)"]
metrics:
  - name: MOS
    value: 3.14
    system: ETC-TTS (N-MOS, naturalness)
    testset: ESD (Table 1)
  - name: CER
    value: 0.0647
    system: ETC-TTS
    testset: ESD (Table 1)
  - name: F0-RMSE
    value: 0.1493
    system: ETC-TTS
    testset: ESD (Table 1)
  - name: UTMOS
    value: 2.51
    system: ETC-TTS
    testset: ESD (Table 1)
  - name: MOS
    value: 3.71
    system: ETC-TTS (N-MOS, naturalness)
    testset: AIHub Korean (Table 1)
  - name: CER
    value: 0.1454
    system: ETC-TTS
    testset: AIHub Korean (Table 1)
  - name: F0-RMSE
    value: 0.1409
    system: ETC-TTS
    testset: AIHub Korean (Table 1)
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/kim26u_interspeech.html"
related_concepts: [emotion-synthesis, flow-matching, prosody-control, transformer-enc-dec-tts, subjective-evaluation]
related_papers: ["2006.04558", "2210.02747", "2312.15185", "2204.02152", "2010.05646", "interspeech-2017-1386", "1711.00937", "1905.09263", "1712.05884", "2212.04356"]
field_significance:
  level: "low"
  type: [architectural-novelty]
generation:
  schema_version: 2
  date: "2026-12-14"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-ingest-agent
  model: "claude-opus-5-5"
  commit: "ee8f286"
---

> [!abstract] Interspeech · 2026 · Conference
> **Gaeun Kim et al.** (Hanyang University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/kim26u_interspeech.html) · Demo: ? · Code: ?
>
> ETC-TTS trains emotion intensity as a flow-matching trajectory from a neutral style prototype to an emotion prototype in latent style space, so intensity at inference is set by the trajectory time instead of by scaling or interpolating an embedding.

## Problem

Emotional TTS systems usually expose intensity through post-hoc manipulation at inference: relative-attribute ranking scores, a scaling factor on the emotion embedding, or interpolation between neutral and emotion vectors. The model is trained only on discrete emotional endpoints, so the intermediate states it is asked to produce at inference were never supervised. The authors argue that this training-inference mismatch makes intensity control unstable: a larger control value does not always give stronger perceived emotion, and out-of-distribution embeddings can reduce naturalness.

## Method

ETC-TTS keeps a FastSpeech 2 acoustic backbone (text encoder, variance adaptor, mel decoder, post-net) and replaces only its style module. The style module has two parts. A style extractor encodes the ground-truth mel-spectrogram with a reference encoder and decomposes it with a three-level residual vector quantizer. Each level's codebook has exactly as many entries as there are emotion classes, so each code vector acts as a learnable prototype (anchor) for one emotion. Codebooks are initialized from k-means centroids after one epoch. A level-wise triplet loss pulls style vectors toward their emotion prototype and away from other prototypes, and inactive code vectors are periodically re-initialized from high-usage entries to avoid codebook collapse.

The style predictor is a conditional rectified-flow model in style space, not a speech generator. For each RVQ level, the source is the neutral prototype plus small Gaussian noise and the target is the emotion prototype. A velocity network conditioned on phoneme-level encoder states and the emotion tag (style tag) learns the straight-line velocity between them. A neutral alignment loss with stop-gradient ties the learned source state to the neutral prototype. During training the extracted style vector supervises the flow; at inference the predicted style replaces it, so no reference audio is needed, and intensity is set by the trajectory parameter t between 0 (neutral) and 1 (full emotion).

![Figure 1: Overall architecture of ETC-TTS. h p denotes the phoneme-level hidden representation of the text encoder; style tags indicate target emotion labels; s and ˆ s represent extracted and predicted style vectors; and FM refers to flow matching.](assets/interspeech-2026-3088/figure-2.png)

The total loss adds the RVQ, clustering and flow losses (weights 0.1, 0.1 and 30) and the neutral alignment loss to the FastSpeech 2 reconstruction loss. After the k-means initialization, the style extractor and backbone train for 300k steps with the flow predictor frozen, followed by joint training to 500k steps (batch size 32). The model has about 34.1M trainable parameters. Waveforms come from HiFi-GAN: a version fine-tuned on AIHub at 22.05 kHz, and the SpeechBrain 16 kHz HiFi-GAN for ESD.

## Key Results

Experiments use about 80 hours of AIHub Korean emotional speech (four speakers, seven emotions) and the English ESD corpus (ten speakers, five emotions). Results are reported per dataset with a different vocoder for each, and the paper does not say that one model is trained on both languages. All baselines share the same FastSpeech 2 backbone: an emotion-label model, relative-attribute (RA) control, and scaling-factor (SF) control. MOS tests used 30 listeners and the intensity AB test used 25 (Table 1, §3.3).

- **ESD (Table 1):** ETC-TTS gets N-MOS 3.14 and E-MOS 3.78, against 2.93 to 3.01 and 3.33 to 3.43 for the three baselines. It also has the lowest CER (0.0647) and the highest emotion accuracy (92.93% vs. 78.79% to 87.88%) among the synthesized systems. On F0 RMSE (0.1493 vs. 0.1496 for SF) the margin is negligible, and UTMOS (2.51) ties the SER-extractor ablation.
- **AIHub (Table 1):** ETC-TTS has the highest N-MOS (3.71 vs. 3.66 for SF) and E-MOS (3.76) and the lowest CER (0.1454 vs. 0.1487 for RA). On F0 RMSE, SF is better (0.1399 vs. 0.1409). MOS standard deviations are around ±1.1, so the naturalness gaps are well inside one standard deviation, and no significance tests are reported.
- **Ablations (Table 1, §3.4):** Swapping the RVQ prototypes for a speech-emotion-recognition embedding lowers ESD emotion accuracy from 92.93% to 69.80%. Swapping the neutral-centred source for a plain Gaussian prior lowers ESD N-MOS to 2.87 and UTMOS to 2.30.
- **Intensity monotonicity (Table 2, AIHub):** In pairwise AB tests, a listener picking the lower-intensity sample counts as an error. ETC-TTS has the lowest error rate in 11 of the 12 emotion-by-pair cells, e.g. Anxiety 0.1<0.2: 7.0% vs. 27.9% (RA) and 30.0% (SF). The exception is Anxiety 0.5<0.8, where SF is lower (13.3% vs. 14.8%).
- **Classifier probability (Figure 2):** emotion2vec target-emotion probability rises more steadily over 0.1-step intensity values for ETC-TTS. SF and the interpolation baseline (Mix) stay flat at low intensities and rise sharply only near 0.8 to 1.0.
- **Quality across intensity (Table 3, ESD):** ETC-TTS UTMOS stays between 2.5187 and 2.6033 and CER between 0.0586 and 0.0676 from t = 0 to 1. RA UTMOS falls from 2.5085 to 2.2796. SF CER reaches 0.1131 at t = 0, against 0.0624 to 0.0869 at the higher intensities.

## Novelty Assessment

The new element is the training objective: intensity is learned as a rectified-flow path between two learned prototypes, not imposed by manipulating an embedding at inference. Anchoring the flow source to a neutral prototype, instead of an isotropic Gaussian, is the specific design choice, and the Gaussian-prior ablation supports it. The RVQ style extractor builds on the authors' group's earlier RVQ style predictor (TSP-TTS, cited), with codebook size tied to the number of emotions and a triplet loss added. The evaluation is narrow. Every system uses a FastSpeech 2 backbone, and the baselines are older control schemes (relative attributes, scaling, interpolation) reimplemented in that backbone. The paper does not compare against the diffusion-based or spherical-coordinate intensity methods it cites.

## Field Significance

Low: the paper adds a small-scale but controlled data point that supervising intermediate emotional states during training gives more monotonic intensity control than inference-time embedding scaling. The evidence comes from a 34M-parameter FastSpeech 2 system on two four-to-ten-speaker datasets, so it is not yet clear whether the approach carries over to large zero-shot TTS models.

## Claims

- **supports:** Learning intermediate emotional states during training, rather than scaling or interpolating emotion embeddings at inference, gives more monotonic perceived emotion-intensity control.
  > *Evidence:* In AIHub pairwise AB tests, the flow-trajectory model has the lowest monotonicity-violation rate in 11 of 12 emotion-by-intensity-pair cells against relative-attribute and scaling-factor baselines on the same FastSpeech 2 backbone (e.g. Sad 0.2<0.5: 4.0% vs. 23.8% and 66.7%). Classifier probability also rises more gradually across 0.1-step intensities. *(§3.5, Table 2, Figure 2)*
- **complicates:** Inference-time emotion-embedding scaling can degrade intelligibility at the low-intensity end of the control range, not only at extreme intensities.
  > *Evidence:* On ESD, the scaling-factor baseline reaches CER 0.1131 at t = 0.0 against 0.0624 to 0.0869 at higher intensities, while relative-attribute control instead loses UTMOS as intensity rises (2.5085 to 2.2796). *(§3.6, Table 3)*
- **refines:** In flow-based style modelling, a source distribution centred on a neutral style anchor gives better speech quality than a generic Gaussian prior.
  > *Evidence:* Replacing the neutral-prototype source with a Gaussian prior lowers ESD N-MOS from 3.14 to 2.87, UTMOS from 2.51 to 2.30, and emotion accuracy from 92.93% to 87.88%. *(§3.4, Table 1)*
- **supports:** Discrete emotion prototypes learned with class-tied codebooks give more emotion-discriminative style representations than continuous embeddings from a speech emotion recognizer.
  > *Evidence:* Replacing the RVQ prototype extractor with an SER-based continuous embedding lowers ESD emotion accuracy from 92.93% to 69.80% and E-MOS from 3.78 to 3.28. t-SNE plots show more compact emotion clusters for the prototyped RVQ than for a plain RVQ. *(§3.4, §3.7, Table 1, Figure 3)*

## Limitations and Open Questions

> [!warning]
> All systems, baselines included, are small FastSpeech 2 models trained per dataset. The baselines are reimplemented older intensity-control schemes, and the cited diffusion-based and spherical-vector intensity methods are not compared. The naturalness gaps fall within MOS standard deviations of about ±1.1 with no significance testing, so only the monotonicity and emotion-accuracy gains are clearly supported.

- The intensity AB test (Table 2) covers only three AIHub emotions (Angry, Anxiety, Sad) and four intensity pairs. ESD intensity is assessed only with automatic metrics (Table 3) and the emotion2vec classifier (Figure 2).
- Emotion accuracy and UTMOS are reported for ESD only. For AIHub, Table 1 gives MOS, CER and F0 RMSE.
- Absolute quality is modest: ESD UTMOS for ETC-TTS is 2.51 against 3.91 for ground truth, and the ESD vocoder reconstruction already falls to 2.81. This points to a vocoder ceiling that limits what the style module can show.
- Intensity is a single scalar along a neutral-to-emotion path. Mixed emotions, transitions between two non-neutral emotions, and speakers unseen in training are not tested.
- The paper states no code or demo release.

## Wiki Connections

- [[emotion-synthesis|Emotion Synthesis]] — The paper's main contribution is a method for continuous emotion-intensity control in emotional TTS.
- [[flow-matching|Flow Matching]] — The paper uses a conditional rectified-flow objective to learn neutral-to-emotion trajectories in latent style space, not to generate acoustic features.
- [[prosody-control|Prosody Control]] — The trajectory parameter t gives an explicit scalar control over expressive intensity, which the paper evaluates with listener monotonicity tests.
- [[transformer-enc-dec-tts|Transformer Encoder-Decoder TTS]] — The paper trains a FastSpeech 2 non-autoregressive Transformer acoustic model as the shared backbone for the proposed system and all baselines.
- [[subjective-evaluation|Subjective Evaluation]] — The paper reports naturalness and emotion MOS from 30 listeners and a 25-listener pairwise AB test for intensity ordering.
- [[2006.04558|FastSpeech 2]] — The paper uses it as the acoustic backbone for ETC-TTS and every baseline, replacing only the style module.
- [[2210.02747|Flow Matching for Generative Modeling]] — The paper builds its trajectory objective on flow matching, with the neutral prototype as the source instead of a Gaussian.
- [[1711.00937|Neural Discrete Representation Learning (VQ-VAE)]] — The paper's RVQ style extractor builds on vector quantization and uses codebook entries as emotion prototypes.
- [[2312.15185|emotion2vec]] — The paper uses the emotion2vec classifier for emotion accuracy and for the intensity-probability curves in Figure 2.
- [[2010.05646|HiFi-GAN]] — The paper uses HiFi-GAN vocoders for both datasets (fine-tuned on AIHub, SpeechBrain's 16 kHz model for ESD).
- [[2204.02152|UTMOS]] — The paper uses UTMOS as the automatic naturalness metric across systems and intensity levels.
- [[interspeech-2017-1386|Montreal Forced Aligner]] — The paper uses MFA to extract phoneme durations for FastSpeech 2 training.
- [[2212.04356|Whisper]] — The paper cites Whisper as the ASR source for its CER measurements.
