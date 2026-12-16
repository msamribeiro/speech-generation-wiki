---
id: "interspeech-2026-0616"
title: "K-DIALECT : Korean Dialect-Aware Face-Based Speech Synthesis"
authors: ["Seongyeon Yang", "Juyeob Lee", "Eunil Park"]
organization: "Sungkyunkwan University / Jaume I University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS]
architecture: [autoregressive-LM]
conditioning: [text-conditioned, speaker-conditioned, zero-shot, prosody-conditioned]
training: [supervised]
model_size: "not reported"
codec_used: "VQ-VAE audio codes (shown in Figure 1; configuration not reported)"
datasets_train: ["AI Hub Korean Dialect Dataset (6 dialects)"]
datasets_eval: ["AI Hub Korean Dialect Dataset (29 Seoul test speakers, 1,015 utterances, each synthesized in 6 dialects)"]
metrics:
  - name: SPK-SIM
    value: 0.70
    system: proposed (K-DIALECT, face-based)
    testset: AI Hub Korean dialect test set (SECS, Table 1)
  - name: SPK-SIM
    value: 0.79
    system: XTTS-v2 (voice-based baseline)
    testset: AI Hub Korean dialect test set (SECS, Table 1)
  - name: WER
    value: 0.25
    system: proposed (K-DIALECT, face-based)
    testset: AI Hub Korean dialect test set (Table 1)
  - name: WER
    value: 0.29
    system: XTTS-v2 (voice-based baseline)
    testset: AI Hub Korean dialect test set (Table 1)
  - name: F0-RMSE
    value: 0.24
    system: proposed (K-DIALECT)
    testset: average over 6 dialects (F0-DTW-RMSE, Table 2)
  - name: F0-RMSE
    value: 0.27
    system: XTTS-v2
    testset: average over 6 dialects (F0-DTW-RMSE, Table 2)
  - name: MOS
    value: 3.96
    system: proposed (full, dialectal fluency MOS-F)
    testset: average over 6 dialects, 30 listeners (Table 3)
  - name: MOS
    value: 3.90
    system: proposed (full, naturalness MOS-N)
    testset: average over 6 dialects, 30 listeners (Table 3)
  - name: MOS
    value: 2.18
    system: XTTS-v2 (dialectal fluency MOS-F)
    testset: average over 6 dialects, 30 listeners (Table 3)
  - name: MOS
    value: 1.90
    system: XTTS-v2 (naturalness MOS-N)
    testset: average over 6 dialects, 30 listeners (Table 3)
code_available: true
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/yang26d_interspeech.html"
related_concepts: [prosody-control, zero-shot-tts, subjective-evaluation]
related_papers: ["1905.09263", "2508.07426", "1712.05884", "2112.02418", "2006.04558", "2509.07376", "2406.04904"]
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
> **Seongyeon Yang et al.** (Sungkyunkwan University / Jaume I University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/yang26d_interspeech.html) · Demo: ✓ · Code: ✓
>
> K-DIALECT synthesizes speech in six Korean dialects from a face image, a dialect ID and text, with no reference audio, by adding a dialect-conditioned pitch predictor (fused through FiLM) and a dual-branch face encoder to a GPT-based TTS decoder, plus a T5 translator that rewrites standard Korean into the target dialect.

## Problem

Most TTS systems are trained on standard-language corpora and flatten regional prosody, which matters for Korean, where the five major regional dialects (Gangwon, Gyeongsang, Jeolla, Jeju, Chungcheong) differ from the Seoul standard mainly in sentence-final boundary tones and dynamic pitch movement. Dialect speech data are scarce, so methods that need clean reference audio for each target voice are hard to apply, and reference-based cloning also copies artifacts from the reference. Face-based TTS (face-to-speech) removes the need for reference audio, but earlier face-based work targets speaker identity only and does not model dialectal prosody.

## Method

The system conditions an autoregressive TTS model on three inputs at inference: text, a face image and a target dialect ID. Samples and code are released at https://dxlabskku.github.io/K-Dialect/.

**Dialect translator.** A T5-based translator, pre-trained on a 42 GB Korean corpus and fine-tuned on a parallel corpus of standard Korean and the six regional varieties, rewrites the input sentence into the target dialect (lexical choices and sentence-final endings) before synthesis (§2.4).

**Dialect-conditioned pitch predictor.** A dialect ID embedding passes through a two-hidden-layer MLP that outputs per-phoneme relative pitch offsets in semitones. Training targets are the difference between the reference log-F0 contour and a speaker-specific baseline F0 estimated from the speaker embedding, with an MSE loss. The predicted pitch embedding modulates the synthesizer's hidden states through FiLM (feature-wise affine transforms), so dialect intonation is controlled by the ID alone, without reference speech (§2.1).

**Face encoder.** A dual-branch encoder combines an ArcFace branch (identity features) and a CLIP branch (broader stylistic and visual context), each 512-dimensional; the 1,024-dimensional concatenation goes through a fusion MLP with LayerNorm and GELU and is l2-normalized. Figure 1c marks both branches as locked (frozen). Four losses train it: contrastive image-audio alignment, an MSE loss on predicted style embeddings, distillation toward a pretrained teacher speaker encoder, and an orthogonality constraint intended to separate identity and style subspaces (§2.2).

**Backbone and objective.** A text encoder and GPT-based decoder (autoregressive) are trained with cross-entropy losses for text alignment and mel or audio-token prediction; Figure 1a shows GPT blocks, LM heads, a VQ-VAE producing audio codes and a decoder, and §2.4 says the acoustic model outputs either a mel-spectrogram or discrete audio tokens. The paper does not state where the backbone comes from or how it is initialized, and it does not report model size. The total loss is a weighted sum of the text, mel, four face-encoder and pitch losses (§2.3, Eq. 1).

![Figure 1: Overview of K-DIALECT](assets/interspeech-2026-0616/figure-2.png)

**Data and training.** The AI Hub Korean Dialect Dataset covers six dialects and 2,749 speakers (22.05 kHz). Only the Seoul subset has face images, so the face encoder is trained on Seoul data only, and the other subsets train the remaining modules. The training split has 1,245 Seoul utterances (244.17 min) and 3,000 utterances for each other dialect (230.92 to 293.22 min). Training uses one RTX A6000 Ada GPU, batch size 10, AdamW at 5e-6 for 1.2M steps, with different face images of the same speaker sampled at each step against the same utterance (§3.1, §3.2).

## Key Results

Evaluation uses 1,015 utterances from 29 Seoul test speakers (83.70 min), each synthesized in all six dialects with Seoul faces, for 6,090 samples. The only external baseline is XTTS-v2, which receives reference speech; the paper chose it as one of the few public Korean multi-speaker models and appears to use it off the shelf, without stating whether it received the dialect-translated text or any dialect adaptation (§3.2, §3.3.1).

**Speaker similarity, intelligibility, spectral distance (Table 1).** XTTS-v2 has the highest SECS (0.79 vs 0.70 for K-DIALECT, 0.66 without the style encoder, 0.65 without the identity encoder), which is expected given that it sees reference audio. K-DIALECT has lower WER (0.25 vs 0.29) and MCD (14.66 vs 18.93) than XTTS-v2; the paper calls this "significantly outperforming" but reports no significance test. Removing either face-encoder branch lowers SECS and raises MCD, but the variant without the identity encoder ties the full model on WER (0.25), so the degradation is not across all metrics as the text states. Table 1's caption refers to a "lips-dataset", and the paper does not say whether these numbers pool all six dialect conditions.

**Dialect prosody (Table 2, lower is better).** Averaged over dialects, K-DIALECT improves on XTTS-v2 on every pitch metric: F0-DTW-RMSE 0.24 vs 0.27, global shape distance (G-SHAPE) 2.45 vs 3.03, phrase-final scalar distance (F-SCALAR) 1.02 vs 1.09, phrase-final shape distance (F-SHAPE) 1.27 vs 1.29, modulation distance (MOD) 1.45 vs 1.58. Per dialect the picture is mixed. G-SHAPE is lower for K-DIALECT in all six dialects (largest gap on Jeolla, 2.60 vs 3.62). F0-DTW-RMSE is higher (worse) for K-DIALECT on Seoul (0.23 vs 0.12) and Gangwon (0.27 vs 0.26). F-SHAPE is worse on Jeolla (1.36 vs 1.30) and Chungcheong (1.33 vs 1.31) and tied on Gangwon (1.29); F-SCALAR is worse on Chungcheong (1.11 vs 1.04); MOD is tied on Gyeongsang (1.50). As printed, the XTTS-v2 average F0-DTW-RMSE (0.27) equals its highest per-dialect value (Jeju) rather than sitting inside the per-dialect range. The largest average gains are on G-SHAPE (0.58) and MOD (0.13); F-SCALAR improves by 0.07 and F-SHAPE by only 0.02.

**Listening test (Table 3, Figure 2).** Thirty native Korean listeners rated 54 samples (3 per dialect, 6 dialects, 3 systems) for dialectal fluency (MOS-F) and naturalness (MOS-N) on a 5-point scale, and ranked the three systems (Rank-F, Rank-N; 3 = best). The full model scores highest of the three systems in every dialect on all four measures; averaged, MOS-F is 3.96 ± 0.06 vs 2.93 ± 0.07 without the pitch predictor and 2.18 ± 0.07 for XTTS-v2, and MOS-N is 3.90 ± 0.07 vs 3.15 ± 0.07 and 1.90 ± 0.06. The pitch predictor adds about 1.0 MOS-F on average (3.96 vs 2.93), and the gap is widest on Jeolla (4.17 vs 2.65) and Gyeongsang (3.89 vs 2.47). XTTS-v2 drops sharply outside Seoul (MOS-N 2.65 on Seoul vs 1.52 to 1.94 on the other dialects), consistent with a model not built for dialects. In the face-speech matching test (Rank-M), listeners preferred K-DIALECT in 66.7% of judgments, XTTS-v2 in 18.3%, with 15.0% equivalent; the text says this test covers the Seoul dialect only, although the Figure 2 caption says "across Korean dialects".

## Novelty Assessment

The new pieces are the dialect-ID pitch predictor that outputs semitone offsets relative to a speaker baseline and injects them through FiLM, and the combination of face-based speaker conditioning with dialect prosody control, which the authors present as the first attempt at face-based dialect TTS. The dual ArcFace/CLIP face encoder with contrastive, distillation and orthogonality losses follows the existing face-to-speech recipe, and the T5 dialect translator is a standard text-to-text model fine-tuned on parallel data. The evaluation is thin for the claims: one off-the-shelf voice-based baseline that was not trained on dialects, no comparison to an earlier face-based TTS system, no comparison to a dialect-adapted audio-conditioned model, and no ablation of the translator, so the gains cannot be split between text translation, pitch prediction and the backbone. The pitch-predictor ablation in the listening test is the cleanest evidence.

## Field Significance

Low. The paper shows that a small dialect-ID pitch module can noticeably improve listener-rated dialectal fluency in face-conditioned Korean TTS, and adds evidence that contour- and phrase-final pitch metrics separate dialect prosody better than frame-level F0 error. Its comparisons rest on a single baseline not trained for dialects, and the face side is tested only with Seoul faces, so it is a narrow application rather than a general result.

## Claims

- **supports:** An explicit, dialect-conditioned pitch-trajectory predictor improves perceived dialectal fluency and naturalness in TTS beyond what the dialect label and translated text provide on their own.
  > *Evidence:* Removing the pitch predictor drops average MOS-F from 3.96 to 2.93 and MOS-N from 3.90 to 3.15, with the full model ahead in every one of six Korean dialects, largest gaps on Jeolla and Gyeongsang (30 listeners). *(§3.5, Table 3)*
- **supports:** Contour-shape and phrase-final pitch metrics capture dialectal intonation differences that frame-level F0 error misses.
  > *Evidence:* On Seoul, the proposed model has worse F0-DTW-RMSE than XTTS-v2 (0.23 vs 0.12) yet lower G-SHAPE (2.37 vs 2.66), F-SHAPE (1.14 vs 1.29) and MOD (1.34 vs 1.47), and it is preferred by listeners there (MOS-F 4.27 vs 3.25). *(§3.3.1, §3.4.2, Table 2, Table 3)*
- **complicates:** Reference-audio zero-shot TTS models trained on standard language preserve speaker identity well but degrade sharply in perceived naturalness when asked to speak regional dialects.
  > *Evidence:* XTTS-v2 has the highest SECS (0.79) but its MOS-N falls from 2.65 on Seoul to 1.52 to 1.94 on the five regional dialects. *(§3.4.1, Table 1, Table 3)*
- **complicates:** Face-conditioned TTS trades speaker similarity against reference-free operation: a face image yields lower speaker similarity than reference speech.
  > *Evidence:* The face-based model reaches SECS 0.70 against 0.79 for reference-conditioned XTTS-v2, while removing either face-encoder branch lowers SECS further (0.66, 0.65). *(§3.4.1, Table 1)*

## Limitations and Open Questions

> [!warning] Narrow evaluation base
> The only external baseline is XTTS-v2 used off the shelf, a reference-audio model not trained on dialect data, and all test speakers and faces come from the Seoul subset, so whether faces predict the voice of regional-dialect speakers is never tested.

- Gains in Table 1 and Table 2 come without significance tests, and per-dialect pitch results are mixed (F0-DTW-RMSE worse on Seoul and Gangwon, F-SHAPE worse on Jeolla and Chungcheong, F-SCALAR worse on Chungcheong).
- The text says removing either face-encoder branch degrades all metrics; Table 1 shows a WER tie (0.25) for the variant without the identity encoder.
- The orthogonality loss that is meant to separate identity and style is not ablated, and the only evidence of separation is an attention visualization (Figure 3, §3.6), with no leakage or swap test.
- The dialect translator is not evaluated or ablated, so its contribution to dialectal fluency is unknown; MOS-F may partly reflect translated wording rather than prosody.
- Backbone provenance, initialization and model size are not reported, and the paper is inconsistent about whether the decoder predicts mel-spectrograms or discrete audio tokens.
- The listening test is small (54 samples, 3 per dialect per system), and the Rank-M test scope is ambiguous between the text (Seoul only) and the Figure 2 caption (across dialects).
- Intra-dialect variation is left to future work (§4).

## Wiki Connections

- [[prosody-control|Prosody Control]] — the dialect-ID pitch predictor generates semitone offset trajectories and injects them through FiLM, giving explicit control of dialect intonation independent of the face-derived speaker identity.
- [[zero-shot-tts|Zero-Shot TTS]] — the system synthesizes voices for 29 unseen Seoul test speakers from a single face image rather than a reference audio prompt.
- [[subjective-evaluation|Subjective Evaluation]] — 30 native Korean listeners rate dialectal fluency and naturalness with MOS and ranking, plus a face-speech matching preference test.
- [[2406.04904|XTTS]] — the only external baseline, used with reference speech; it wins on speaker similarity but scores far lower on dialectal fluency and naturalness.
- [[2509.07376|Progressive Facial Granularity Aggregation]] — prior face-to-speech work on fine-grained facial attributes for voice prediction, which K-DIALECT extends toward dialect prosody.
- [[2508.07426|Scalable Controllable Accented TTS]] — cited as evidence that standard-language TTS struggles with regional and accent variation, the gap K-DIALECT targets.
- [[2112.02418|YourTTS]] — cited as a reference-speech-driven multi-speaker approach whose dependence on clean reference audio motivates face conditioning.
- [[2006.04558|FastSpeech 2]] — cited among reference- or speaker-guided TTS methods and for the observation that F0-RMSE overlooks flattened pitch contours, which motivates the contour-based pitch metrics.
- [[1712.05884|Tacotron 2]] — cited as a standard-language neural TTS system that relies on a designated speaker.
- [[1905.09263|FastSpeech]] — cited for the progress of neural TTS toward human-level naturalness.
