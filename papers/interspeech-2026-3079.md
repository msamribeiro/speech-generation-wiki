---
id: "interspeech-2026-3079"
title: "Word-level Emotional Intensity Control in TTS via Emotion Residual Vectors"
authors: ["Ji-Hyun Park", "Nam-Seok Song", "Joon-Hyuk Chang"]
organization: "Hanyang University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS]
architecture: [transformer-enc-dec]
conditioning: [text-conditioned, speaker-conditioned, emotion-conditioned]
training: [supervised, fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["ESD (English subset)"]
datasets_eval: ["ESD (English subset)"]
metrics:
  - name: MOS
    value: 3.83
    system: proposed (NMOS, all word weights 1)
    testset: ESD English test set
  - name: MOS
    value: 3.81
    system: FS2+emo baseline (NMOS)
    testset: ESD English test set
  - name: MOS
    value: 3.78
    system: EME-TTS (NMOS)
    testset: ESD English test set
  - name: MOS
    value: 2.75
    system: HED-TTS (NMOS)
    testset: ESD English test set
  - name: EMOS
    value: 3.56
    system: proposed
    testset: ESD English test set
  - name: EMOS
    value: 3.61
    system: FS2+emo baseline
    testset: ESD English test set
  - name: UTMOS
    value: 3.77
    system: proposed
    testset: ESD English test set
  - name: Emo.Acc.
    value: 0.71
    system: proposed
    testset: ESD English test set
  - name: WER
    value: 8.03
    system: proposed (with predictor)
    testset: ESD English test set
  - name: A/B preference (Win-Tie-Lose)
    value: "55.3% - 16.7% - 28.0%"
    system: proposed vs EME-TTS
    testset: ESD English test set, highlighted-word emphasis
  - name: A/B preference (Win-Tie-Lose)
    value: "87.1% - 7.5% - 5.4%"
    system: proposed vs HED-TTS
    testset: ESD English test set, highlighted-word emphasis
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/park26i_interspeech.html"
related_concepts: [emotion-synthesis, prosody-control, self-supervised-speech, transformer-enc-dec-tts, subjective-evaluation]
related_papers: ["interspeech-2025-0754", "2006.04558", "2110.13900", "2105.14762", "interspeech-2017-1386", "2204.02152", "2312.15185", "2212.04356", "1607.06450", "2006.11477", "2106.07447"]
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
> **Ji-Hyun Park et al.** (Hanyang University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/park26i_interspeech.html) · Demo: ✓ · Code: ?
>
> Represents word-level emotion as the residual between matched emotional and neutral word instances in WavLM space, compresses it through a learned bottleneck, predicts it from text with RoBERTa, and adds it (scaled by per-word weights) to the encoder states of a neutral-conditioned FastSpeech 2, giving continuous word-level emotional intensity control.

## Problem

Emotional TTS systems usually condition on a single utterance-level emotion label, which can place prosodic prominence on the wrong words. Earlier word-level controllers (EmoQ-TTS, HED-TTS, EME-TTS) parameterise intensity as a scalar per word and apply it through word-aligned conditioning. The authors argue that this kind of control often hurts naturalness, causing abrupt pitch shifts, odd durations or overly salient target words. Their goal is word-level intensity control that keeps the surrounding prosody coherent.

## Method

The core representation is the emotion residual vector (ERV). For each speaker and transcript in the English part of ESD, utterances with identical text but different emotion labels are paired. Montreal Forced Aligner provides word boundaries, and WavLM-Base frame features (layers 7 to 12 aggregated, 768 dimensions) are mean-pooled within each word. The ERV for a word is the emotional word embedding minus the neutral one. This draws on prior evidence that self-supervised speech (S3L) residuals between matched word instances encode structured prosodic shifts. From the parallel pairs the authors extract 88,400 word-level ERVs, 22,100 per non-neutral emotion *(§3.1)*.

Training has three stages *(§2)*:

1. A FastSpeech 2 backbone (four FFT blocks in encoder and decoder, hidden size 256) is trained on ESD with speaker and utterance-level emotion embeddings. The authors trained this backbone themselves. It produces 16 kHz mel-spectrograms that an iSTFTNet vocoder, also trained on ESD, turns into audio *(§3.2)*.
2. The backbone is frozen and a residual injection module (RIM) is trained with the global emotion fixed to neutral. The RIM projects each ERV down to an `a`-dimensional bottleneck (matrix B, default `a = 32`), maps it back up to the encoder hidden size (matrix U) and applies LayerNorm. The resulting offset is multiplied by a non-negative per-word weight α_w, spread to that word's tokens, and added to the encoder state together with a neutral speaker-plus-emotion condition. Only B, U and the LayerNorm parameters are trained, using the standard FastSpeech 2 reconstruction loss against the emotional target speech.
3. Ground-truth ERVs are projected through the trained B to give bottleneck targets z*. A RoBERTa-Base predictor is fine-tuned to regress them with a word-wise MSE loss. A trainable emotion-prompt embedding is inserted after the start token, and subword states are mean-pooled per word.

At inference the predictor outputs bottleneck ERVs from text and the target emotion. The frozen RIM turns them into offsets, and the α vector sets intensity word by word, while the backbone's global emotion stays neutral *(§2.4)*. Total parameter count is not reported.

![Figure 1: Overview of the proposed ERV-based emotional TTS framework. (a) Overall architecture with a residual injection module (RIM). (b) Structure of the RIM. (c) RoBERTa-based projected-ERV predictor. (d) ERVs extraction process.](assets/interspeech-2026-3079/figure-5.png)

## Key Results

**Utterance-level quality (Table 1, α_w = 1 for all words).** 15 listeners rated naturalness (NMOS) and emotional expressiveness (EMOS); UTMOS and emotion2vec-based emotion accuracy were also computed.

| System | NMOS | EMOS | UTMOS | Emo.Acc. |
|---|---|---|---|---|
| GT | 4.73 ± 0.15 | 4.04 ± 0.19 | 4.17 ± 0.03 | 0.72 |
| iSTFTNet (resynthesis) | 4.56 ± 0.17 | 4.21 ± 0.17 | 4.11 ± 0.03 | 0.74 |
| FS2+emo (own backbone) | 3.81 ± 0.19 | 3.61 ± 0.21 | 3.70 ± 0.04 | 0.70 |
| EME-TTS | 3.78 ± 0.19 | 3.50 ± 0.20 | 3.76 ± 0.03 | 0.71 |
| HED-TTS | 2.75 ± 0.19 | 2.97 ± 0.21 | 2.90 ± 0.04 | 0.54 |
| Proposed | 3.83 ± 0.19 | 3.56 ± 0.21 | 3.77 ± 0.04 | 0.71 |

Against FS2+emo and EME-TTS, the proposed system's NMOS and UTMOS intervals overlap with the baselines' (narrowly for UTMOS against FS2+emo: 3.77 ± 0.04 vs 3.70 ± 0.04). Its EMOS is slightly below FS2+emo (3.56 vs 3.61), and its emotion accuracy ties EME-TTS. The paper's statement that the method is "substantially outperforming baselines" holds clearly only against HED-TTS, which trails on every column. The fair reading is that ERV injection into a neutral-conditioned backbone **matches** utterance-level emotional rendering without degrading quality *(§3.3, Table 1)*.

**Word-level emphasis naturalness (Table 2).** In an A/B test with 15 listeners judging which sample renders the highlighted words more naturally, the proposed system scored 55.3% win, 16.7% tie and 28.0% loss against EME-TTS, and 87.1% win, 7.5% tie and 5.4% loss against HED-TTS *(§3.4)*. A single F0-contour example (Figure 3, happy condition, target weight 1.0 and other words 0.5) shows a smoother pitch rise around the target words than HED-TTS's local excursion.

**Intensity scaling.** Figure 2 plots average pitch per emotion as utterance-level α goes from 0 to 2. Pitch rises for happy and surprise, falls for sad, and stays roughly flat for neutral. These trends continue past α = 1 even though training used only α = 1 *(§3.3, Figure 2)*. No numbers are printed for this figure.

**Ablation (Table 3).** Without the bottleneck (a single projection from ground-truth ERVs), WER is 7.53, the lowest of all settings, but Emo.Acc. is only 0.55. With a bottleneck, Emo.Acc. is 0.47 at a = 4, 0.57 at a = 16, 0.62 at a = 32, and 0.61 at both a = 64 and a = 128. WER ranges from 7.97 to 9.00. The full system with predicted ERVs reaches the highest Emo.Acc. (0.71) at WER 8.03. UTMOS stays between 3.71 and 3.75 in every setting, mostly within the confidence intervals *(§3.5)*.

## Novelty Assessment

The new idea is to use word-level residuals in an S3L embedding space, taken from parallel neutral/emotional recordings, as an annotation-free target for local emotion. Emotion is then controlled by additive, scalable offsets in the hidden space of a TTS model whose global emotion is fixed to neutral. The bottleneck projection and the predictor that regresses in that compressed space are reasonable but modest design choices. The backbone (FastSpeech 2), vocoder (iSTFTNet), feature extractor (WavLM) and predictor (RoBERTa) are all off-the-shelf. The experiments are small: one dataset, ten speakers and English only. Against the strongest baselines the improvement shows up in the word-emphasis A/B test, not in the utterance-level MOS.

## Field Significance

low — The paper shows that a frozen neutral TTS backbone can be steered toward an emotion, word by word, by adding scaled offsets derived from self-supervised residuals, without losing naturalness at utterance level. It is a small, ESD-scale demonstration on a FastSpeech 2 backbone. Its main contribution to the field is evidence that compressed S3L residuals act as a smooth, extrapolatable intensity knob.

## Claims

- **supports:** Differences between matched emotional and neutral word instances in self-supervised speech representations can act as annotation-free supervision for word-level emotional prosody in TTS.
  > *Evidence:* ERVs taken from WavLM-Base features of parallel ESD word pairs and injected into a neutral-conditioned FastSpeech 2 reach NMOS 3.83 and Emo.Acc. 0.71, against 3.81 and 0.70 for the same backbone with utterance-level emotion embeddings. *(§3.3, Table 1)*
- **supports:** Controlling emotional intensity by scaling an additive offset in the encoder hidden space gives monotonic, emotion-specific pitch trends that continue beyond the intensity range seen in training.
  > *Evidence:* As the intensity factor α increases from 0 to 2, average pitch rises for happy and surprise and falls for sad, although training used only α = 1. *(§3.3, Figure 2)*
- **refines:** Compressing high-dimensional self-supervised residuals into a low-dimensional bottleneck before injection gives a stronger emotion control signal than direct projection, with a capacity threshold below which emotion rendering collapses.
  > *Evidence:* Emotion accuracy is 0.55 without a bottleneck, 0.47 at a = 4, 0.62 at a = 32, and flat at 0.61 for a = 64 and a = 128. UTMOS stays within 3.71 to 3.75 across settings. *(§3.5, Table 3)*
- **complicates:** Higher emotion rendering through residual injection can come with some loss in intelligibility compared with the simplest injection path.
  > *Evidence:* Direct projection without a bottleneck has the lowest WER (7.53). All bottleneck settings fall between 7.97 and 9.00, and the full system with predicted ERVs sits at 8.03. *(§3.5, Table 3)*
- **supports:** Word-level emotion control that works through residual offsets on a neutral backbone can render emphasised words more naturally than scalar-intensity or emphasis-conditioned word-level controllers.
  > *Evidence:* In A/B tests on highlighted-word naturalness with 15 listeners, the proposed system wins 55.3% vs 28.0% (16.7% tie) against EME-TTS and 87.1% vs 5.4% (7.5% tie) against HED-TTS. *(§3.4, Table 2)*

## Limitations and Open Questions

> [!warning] Requires parallel emotional data
> ERV extraction needs parallel, word-aligned neutral and emotional recordings of the same text by the same speaker. ESD provides this, but most expressive corpora do not, so the method cannot yet be trained on non-parallel or in-the-wild data. The authors name this as the main limitation *(§4)*.

- Every experiment uses the English subset of ESD: ten speakers, four non-neutral emotions, read speech, and a small FastSpeech 2 at 16 kHz. Nothing tests transfer to zero-shot or large-scale TTS backbones.
- The utterance-level gains over the authors' own FS2+emo backbone and over EME-TTS are within the confidence intervals, and EMOS is slightly lower than the backbone's. The evidence for the method is mainly the word-level A/B test.
- The A/B test asks only which sample renders the highlighted words more naturally. It does not measure whether listeners perceive the intended intensity level, and no objective word-level intensity metric is reported. The F0 comparison with HED-TTS is a single example.
- The paper does not say how the EME-TTS and HED-TTS baselines were obtained (reimplementation or released models), which matters given HED-TTS's very low scores.
- The global emotion is fixed to neutral at inference, so all emotional character must come from the predicted offsets. How well this scales to emotions or styles absent from ESD is untested.
- Code release is not mentioned. Audio samples are online.

## Wiki Connections

- [[emotion-synthesis|Emotion Synthesis]] — Proposes word-level emotional intensity control through emotion residual vectors injected into a neutral-conditioned backbone.
- [[prosody-control|Prosody Control]] — Per-word weights α give continuous control over local emotional prominence, with pitch moving in emotion-specific directions as α grows.
- [[self-supervised-speech|Self-Supervised Speech]] — Word-pooled WavLM-Base residuals are the method's supervision targets and define the control space.
- [[transformer-enc-dec-tts|Transformer Encoder-Decoder TTS]] — Builds on a FastSpeech 2 backbone, trained by the authors and then frozen, whose encoder states receive the additive offsets.
- [[subjective-evaluation|Subjective Evaluation]] — Reports NMOS/EMOS from 15 listeners and a Win-Tie-Lose A/B test on highlighted-word naturalness.
- [[interspeech-2025-0754|EME-TTS]] — Main word-level baseline: matched on utterance-level MOS, and the proposed system wins the word-emphasis A/B test against it (55.3% vs 28.0%).
- [[2006.04558|FastSpeech 2]] — Acoustic backbone: pretrained with emotion conditioning, then frozen while the residual injection module is learned.
- [[2110.13900|WavLM]] — Its Base layers 7 to 12 supply the word-level embeddings from which emotion residual vectors are computed.
- [[2105.14762|ESD]] — Its parallel neutral/emotional utterances make residual extraction possible and provide all training and test data.
- [[interspeech-2017-1386|Montreal Forced Aligner]] — Supplies the word boundaries used to pool S3L features into word-level ERVs.
- [[2312.15185|emotion2vec]] — The emotion2vec-plus-large classifier provides the objective emotion-accuracy metric.
- [[2204.02152|UTMOS]] — Objective naturalness predictor used in both the main comparison and the ablation.
- [[neurips-2025-SYcggdxX6W|Word-Level Emotional Expression Control in Zero-Shot TTS]] — Not cited by this paper. Tackles the same word-level emotion-control problem in a zero-shot TTS setting, whereas this paper works on a small FastSpeech 2 trained on ESD.
