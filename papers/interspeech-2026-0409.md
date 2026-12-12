---
id: "interspeech-2026-0409"
title: "Dual-Space Constrained Face-Based Zero-Shot Text-to-Speech Synthesis"
authors: ["Jianrong Wang", "Shengjie Zhou", "Ju Zhang", "Dengcheng Hu", "Qi Li"]
organization: "Tianjin University / Tianjin University of Technology"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS]
architecture: [VAE, GAN]
conditioning: [text-conditioned, speaker-conditioned, zero-shot]
training: [supervised, fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["VoxCeleb2", "LibriTTS (train-clean-100, train-clean-360)", "LJSpeech"]
datasets_eval: ["VoxCeleb2 (24 unseen speakers)", "LibriTTS test-clean (text prompts)", "LRS2"]
metrics:
  - name: WER
    value: 0.072
    system: DSC-TTS (fraction, Whisper transcription)
    testset: VoxCeleb2 unseen speakers (Table 1)
  - name: CER
    value: 0.037
    system: DSC-TTS (fraction, Whisper transcription)
    testset: VoxCeleb2 unseen speakers (Table 1)
  - name: SPK-SIM
    value: 0.677
    system: DSC-TTS (SECS, Resemblyzer)
    testset: VoxCeleb2 unseen speakers (Table 1)
  - name: SMOS
    value: 3.172
    system: DSC-TTS (± 1.06 SD, 10 listeners per sample)
    testset: VoxCeleb2 unseen speakers (Table 1)
  - name: WER
    value: 0.057
    system: DSC-TTS (fraction, Whisper transcription)
    testset: LRS2 (Table 1)
  - name: CER
    value: 0.032
    system: DSC-TTS (fraction, Whisper transcription)
    testset: LRS2 (Table 1)
  - name: SPK-SIM
    value: 0.653
    system: DSC-TTS (SECS, Resemblyzer)
    testset: LRS2 (Table 1)
  - name: SMOS
    value: 3.416
    system: DSC-TTS (± 0.92 SD)
    testset: LRS2 (Table 1)
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/wang26f_interspeech.html"
related_concepts: [zero-shot-tts, gan-vocoder, subjective-evaluation]
related_papers: ["2112.02418", "2005.07143", "2212.04356", "1904.02882", "keithito-ljspeech-2017", "2509.07376"]
field_significance:
  level: "low"
  type: [architectural-novelty]
generation:
  schema_version: 2
  date: "2026-12-12"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-ingest-agent
  model: "claude-opus-5-5"
  commit: "d093adb"
---

> [!abstract] Interspeech · 2026 · Conference
> **Jianrong Wang et al.** (Tianjin University / Tianjin University of Technology) · [→ Paper](https://www.isca-archive.org/interspeech_2026/wang26f_interspeech.html) · Demo: ✓ · Code: ✗
>
> DSC-TTS adds speaker-consistency losses in two spaces (a speech speaker-embedding space and a face-voice shared identity space) while it fine-tunes the acoustic model, so a face image can drive zero-shot TTS for unseen speakers with less identity drift.

## Problem

Face-based zero-shot TTS synthesizes speech for an unseen person from a face image, with no enrollment audio. Modular systems train a face-to-voice mapping that predicts the speaker conditioning of a pretrained multi-speaker TTS model. They give better intelligibility than end-to-end face-conditioned models, but they suffer from identity drift. The paper names three causes. Speaker embeddings learned on mixed corpora carry corpus-dependent variation. Face-voice alignment is often weak or one-directional. Most importantly, the acoustic model only ever sees speech-derived speaker embeddings during training, while face-derived embeddings appear only at inference, which creates a training-inference mismatch.

## Method

DSC-TTS is a three-stage modular pipeline (§2).

**Stage 1, speech encoder (§2.1).** An ECAPA-TDNN encoder maps log-Mel spectrograms to ℓ2-normalized speaker embeddings. It trains with AAM-softmax speaker classification plus two auxiliary losses. A gradient-reversal domain classifier removes corpus-dependent variation (the "domain" here is the source corpus). Supervised contrastive learning (SupCon) restores intra-speaker compactness and inter-speaker separability, which the domain adversary may weaken. The encoder trains on VoxCeleb2 and LibriTTS and is then frozen.

**Stage 2, face-voice latent alignment (§2.2).** For each video, K = 5 frames go through a pretrained AntelopeV2 face model and are combined by attention pooling into one face embedding. The frozen speech encoder produces the matching speaker embedding. Two-layer residual MLP projectors map face and voice embeddings into a 256-dimensional shared space, and decoders map each back to its source space. Training combines a symmetric CLIP-style InfoNCE loss (face-to-voice and voice-to-face), a cross-modal reconstruction loss (the face latent decodes to the speaker embedding, and the voice latent decodes to the average-pooled face embedding), and a latent-consistency loss with detached decoded embeddings. This stage trains on VoxCeleb2.

**Stage 3, dual-space constrained TTS (§2.3, §3.2).** The acoustic model is YourTTS, a VITS-based model, pretrained on LJSpeech for 120K steps and fine-tuned on LibriTTS (train-clean-100 and train-clean-360) for 165K steps. During fine-tuning, two losses join the standard TTS objective, with the speech encoder and the voice projection frozen. The speaker consistency loss (SCL) is the negative cosine between encoder embeddings of synthesized and ground-truth speech. The shared identity consistency loss (SICL) is the same quantity after the voice projection into the shared space. The loss weights are λSCL = 9.0 and λSICL = 3.0. At inference, the face-derived representation provides the speaker conditioning. All audio is 16 kHz. All training runs on one RTX 4090 (24 GB). Model size is not reported.

## Key Results

Evaluation uses 24 VoxCeleb2 speakers unseen in training (12 male, 12 female), with text prompts sampled from LibriTTS test-clean. LRS2 serves as a sample-level test under corpus mismatch (§3.1). WER and CER come from Whisper transcripts and are reported as fractions (0.072 means 7.2%). Resemblyzer gives SECS (similarity to the reference speech), SEC (intra-speaker consistency across synthesized utterances) and SED. The paper calls SED "speaker embedding diversity" and describes it as inter-speaker separability, yet both tables mark it lower-is-better. This page reports SED values and their direction as printed. SMOS uses a five-point scale with 10 listeners per sample, and the ± values in Table 1 are standard deviations (§3.3).

The baselines are FaceTTS (end-to-end) and three modular methods: Face2Speech, SYNTHE-SEES and Face-StyleSpeech. The authors re-implement the face-voice alignment designs of the modular baselines inside their own shared framework, with the same acoustic model and speaker encoder architecture. These are therefore not the original systems (Table 1 caption, §3.4).

| System | Vox WER ↓ | Vox SECS ↑ | Vox SEC ↑ | Vox SED ↓ | Vox SMOS ↑ | LRS2 WER ↓ | LRS2 SECS ↑ | LRS2 SMOS ↑ |
|---|---|---|---|---|---|---|---|---|
| FaceTTS | 0.113 | 0.603 | 0.823 | 0.854 | 2.074 ± 1.03 | 0.119 | 0.552 | 2.143 ± 1.12 |
| Face2Speech | 0.098 | 0.613 | 0.760 | 0.842 | 2.725 ± 1.12 | 0.077 | 0.569 | 2.911 ± 1.16 |
| SYNTHE-SEES | 0.087 | 0.614 | 0.768 | 0.833 | 2.466 ± 1.04 | 0.084 | 0.567 | 2.838 ± 1.01 |
| Face-StyleSpeech | 0.087 | 0.635 | 0.744 | 0.848 | 2.658 ± 1.07 | 0.091 | 0.583 | 3.066 ± 1.00 |
| DSC-TTS | 0.072 | 0.677 | 0.842 | 0.748 | 3.172 ± 1.06 | 0.057 | 0.653 | 3.416 ± 0.92 |

*(Table 1; CER is omitted here: DSC-TTS has 0.037 on VoxCeleb2 and 0.032 on LRS2, the lowest values in both columns.)*

- DSC-TTS has the best value in every Table 1 column on both test sets. Its SMOS lead over the next-best system is about 0.45 on VoxCeleb2 (3.172 vs 2.725) and 0.35 on LRS2 (3.416 vs 3.066). Rating standard deviations are around 1.0, and the paper reports no significance tests.
- All modular systems have lower WER than FaceTTS. The modular baselines also have lower SEC than FaceTTS (0.744 to 0.768 vs 0.823). DSC-TTS is the only modular system above FaceTTS on SEC (0.842).

The Table 2 ablation shows the components do not add up uniformly. Each figure below is from a single run.
- Adding the domain adversary alone lowers VoxCeleb2 SECS (0.664 to 0.643) and raises LRS2 WER (0.067 to 0.073) compared with the plain TTS baseline. Only with SupCon added does SECS rise above the baseline (0.673). The text states more broadly that the two embedding objectives improve SECS.
- From the Domain+SupCon row, adding SICL alone gives the highest SEC in the table (0.843, vs 0.842 for the full model). Adding SCL alone gives the lowest SED (0.736, vs 0.748 for the full model).
- The full model gives the best VoxCeleb2 WER, CER and SECS, and the best LRS2 WER, CER and SECS (0.057 / 0.032 / 0.653). The gains over Domain+SupCon are larger on LRS2 (SECS 0.641 to 0.653, WER 0.070 to 0.057) than on VoxCeleb2 (SECS 0.673 to 0.677).

Figures 2 to 4 are qualitative: attention weights over face frames, face-voice embedding discrepancy distributions on LRS2, and t-SNE plots against FaceTTS (§3.6).

## Novelty Assessment

The new part is the training-time constraint. The paper adds speaker-consistency losses in both the speech embedding space and the face-voice shared space while it fine-tunes a standard multi-speaker acoustic model, which addresses the mismatch between speech-derived training conditioning and face-derived inference conditioning. Each building block is established: AAM-softmax, gradient-reversal domain adaptation, SupCon, CLIP-style InfoNCE, and speaker-consistency losses on synthesized speech. The contribution is their combination for face-based TTS. The evidence is limited. The modular baselines are the authors' re-implementations inside their own framework, the test set has 24 speakers, every result is a single run, and the main SMOS gaps are smaller than the rating standard deviations, with no significance testing.

## Field Significance

Low — DSC-TTS shows a training-side fix for identity drift in modular face-based TTS: constrain the acoustic model in the space its inference-time conditioning comes from. The paper supports this with consistent but modest gains over re-implemented baselines on a small test set. It is useful evidence in a narrow sub-area rather than a general advance in zero-shot TTS.

## Claims

- **supports:** Training a zero-shot TTS model with speaker-consistency losses in the embedding space used for inference-time conditioning reduces identity drift when a different modality supplies that conditioning.
  > *Evidence:* With the same speech encoder, adding SCL and SICL during YourTTS fine-tuning raises LRS2 SECS from 0.641 to 0.653 and lowers LRS2 WER from 0.070 to 0.057 under face conditioning. The VoxCeleb2 gains are smaller (SECS 0.673 to 0.677, SEC 0.841 to 0.842); all results are single runs. *(§2.3, §3.5, Table 2)*
- **complicates:** Domain-adversarial invariance objectives on speaker encoders can reduce speaker similarity unless a speaker-discriminative objective is added alongside them.
  > *Evidence:* The gradient-reversal corpus adversary alone lowers VoxCeleb2 SECS from 0.664 to 0.643 and raises LRS2 WER from 0.067 to 0.073. Adding supervised contrastive learning brings SECS to 0.673. *(§2.1, §3.5, Table 2)*
- **complicates:** Modular face-based TTS improves intelligibility over end-to-end face-conditioned training but can lose speaker-identity consistency across utterances.
  > *Evidence:* All three modular baselines have lower VoxCeleb2 WER than end-to-end FaceTTS (0.087 to 0.098 vs 0.113) but lower intra-speaker consistency (SEC 0.744 to 0.768 vs 0.823). The modular baselines are re-implemented by the authors within one framework. *(§3.4, Table 1)*

## Limitations and Open Questions

> [!warning]
> The modular baselines are the authors' re-implementations of earlier alignment designs inside their own YourTTS framework, not the original systems. The evaluation covers 24 unseen VoxCeleb2 speakers plus an LRS2 subset, with single runs and no significance tests. SMOS differences of 0.35 to 0.45 sit inside rating standard deviations of about 1.0.

- SED is described as inter-speaker separability but scored lower-is-better, so it is unclear what a lower SED means. The paper's claim of "comparable speaker diversity" for DSC-TTS sits beside a VoxCeleb2 SED of 0.748, against 0.833 to 0.854 for the baselines.
- The ablation does not support every claim in the text. The domain adversary alone hurts SECS and LRS2 WER, and the full model is not best on SEC or SED within Table 2.
- The study is English-only, uses 16 kHz audio and a VITS-based backbone, and does not test whether the dual-space constraints transfer to current large zero-shot TTS models.
- The SMOS protocol (listener recruitment, number of samples) is only partly described beyond 10 listeners per sample. Naturalness is not rated.

## Wiki Connections

- [[zero-shot-tts|Zero-Shot TTS]] — Synthesizes speech for unseen VoxCeleb2 speakers from a face image alone, a cross-modal variant of zero-shot speaker conditioning without an audio prompt.
- [[gan-vocoder|GAN Vocoder]] — The acoustic model is YourTTS, a VITS-based model with an adversarially trained waveform decoder, and it is fine-tuned with the dual-space losses.
- [[subjective-evaluation|Subjective Evaluation]] — Reports SMOS speaker-similarity ratings from 10 listeners per sample on both test sets, with standard deviations.
- [[2112.02418|YourTTS]] — Serves as the acoustic model, pretrained on LJSpeech and fine-tuned on LibriTTS with the added SCL and SICL losses.
- [[2005.07143|ECAPA-TDNN]] — Backbone of the speech encoder that defines the speaker embedding space and the SCL target.
- [[2509.07376|Progressive Facial Granularity Face-to-Speech]] — Cited as an end-to-end face-based TTS approach, the paradigm DSC-TTS contrasts with its modular design.
- [[2212.04356|Whisper]] — Provides the transcriptions used for WER and CER.
- [[1904.02882|LibriTTS]] — Supplies multi-speaker fine-tuning data, speech-encoder training data, and the test-clean text prompts.
- [[keithito-ljspeech-2017|LJ Speech]] — Used for single-speaker pretraining of the acoustic model.
