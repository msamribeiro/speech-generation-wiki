---
id: "interspeech-2026-0942"
title: "Rethinking Speaker Embeddings for Speech Generation: Sub-Center Modeling for Capturing Intra-Speaker Diversity"
authors: ["Ismail Rasim Ulgen", "John Hansen", "Carlos Busso", "Berrak Sisman"]
organization: "Johns Hopkins University / The University of Texas at Dallas / Carnegie Mellon University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [VC]
architecture: [GAN]
conditioning: [speaker-conditioned, zero-shot]
training: [supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["VoxCeleb2", "VCTK (90 speakers)", "LibriSpeech train-clean-100 (k-means for HuBERT units)"]
datasets_eval: ["VCTK (20 unseen speakers)", "VoxCeleb1-E"]
metrics:
  - name: WER
    value: 13.93
    system: "VC w/ Sub-center ECAPA-TDNN (C=20)"
    testset: "VCTK unseen speakers, 20,000 conversions"
  - name: WER
    value: 14.84
    system: "VC w/ ECAPA-TDNN (baseline)"
    testset: "VCTK unseen speakers, 20,000 conversions"
  - name: CER
    value: 6.41
    system: "VC w/ Sub-center ECAPA-TDNN (C=20)"
    testset: "VCTK unseen speakers, 20,000 conversions"
  - name: CER
    value: 6.82
    system: "VC w/ ECAPA-TDNN (baseline)"
    testset: "VCTK unseen speakers, 20,000 conversions"
  - name: SPK-SIM
    value: 65.86
    system: "VC w/ Sub-center ECAPA-TDNN (C=10, T=0.1), SECS % (Resemblyzer d-vector)"
    testset: "VCTK unseen speakers, 20,000 conversions"
  - name: SPK-SIM
    value: 64.59
    system: "VC w/ Sub-center ECAPA-TDNN (C=20), SECS % (Resemblyzer d-vector)"
    testset: "VCTK unseen speakers, 20,000 conversions"
  - name: SPK-SIM
    value: 64.04
    system: "VC w/ ECAPA-TDNN (baseline), SECS % (Resemblyzer d-vector)"
    testset: "VCTK unseen speakers, 20,000 conversions"
  - name: MOS
    value: 3.18
    system: "VC w/ Sub-center ECAPA-TDNN (C=20)"
    testset: "VCTK unseen speakers (120 samples, 12 listeners)"
  - name: MOS
    value: 2.94
    system: "VC w/ ECAPA-TDNN (baseline)"
    testset: "VCTK unseen speakers (120 samples, 12 listeners)"
  - name: SMOS
    value: 2.88
    system: "VC w/ Sub-center ECAPA-TDNN (C=20)"
    testset: "VCTK unseen speakers (120 samples, 12 listeners)"
  - name: SMOS
    value: 2.65
    system: "VC w/ ECAPA-TDNN (baseline)"
    testset: "VCTK unseen speakers (120 samples, 12 listeners)"
  - name: EER
    value: 1.47
    system: "Sub-center ECAPA-TDNN (C=10, T=0.1), speaker verification"
    testset: "VCTK (20M trials)"
  - name: EER
    value: 1.15
    system: "Sub-center ECAPA-TDNN (C=10), speaker verification"
    testset: "VoxCeleb1-E"
  - name: EER
    value: 1.46
    system: "ECAPA-TDNN (baseline), speaker verification"
    testset: "VoxCeleb1-E"
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/ulgen26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2407.04291"
related_concepts: [voice-conversion, gan-vocoder, subjective-evaluation]
related_papers: ["2005.07143", "2104.00355", "2106.07447", "2010.05646", "2106.04624", "2006.11477", "2112.02418", "2210.15418", "2109.13821", "2511.00256", "2105.14762", "icassp-2015-librispeech", "cstr-vctk-2019"]
field_significance:
  level: "moderate"
  type: [architectural-novelty]
generation:
  schema_version: 2
  date: "2026-12-12"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-ingest-agent
  model: "claude-opus-5-5"
  commit: "38f08da"
---

> [!abstract] Interspeech · 2026 · Conference
> **Ismail Rasim Ulgen et al.** (Johns Hopkins University / The University of Texas at Dallas / Carnegie Mellon University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/ulgen26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2407.04291) · Demo: ✓ · Code: ✗
>
> Trains ECAPA-TDNN speaker embeddings with several sub-centers per speaker instead of one class prototype. The goal is to keep intra-speaker variation that recognition-style training removes. Used as the speaker condition of a zero-shot voice conversion system, the embeddings give lower WER, more pitch variation and higher MOS, and they keep strong speaker verification performance.

## Problem

Zero-shot TTS and VC systems often take their speaker condition from embeddings trained for speaker recognition (x-vectors, d-vectors, ECAPA-TDNN). A recognition objective such as AAM-Softmax pulls every utterance of a speaker toward one class center. This reduces intra-speaker variance on purpose. For generation, that variation (prosody, speaking style, emotion) is part of the target output, so a compact embedding may discard information that the generator needs. The paper asks whether loosening this compactness can help generation without losing speaker discriminability. Earlier sub-center methods in face recognition and speaker verification used sub-centers to isolate noisy labels, and they still aimed to minimize intra-class variance.

## Method

The embedding network is the standard ECAPA-TDNN, trained on VoxCeleb2 with the SpeechBrain recipe (Adam, base learning rate 1e-4 with a cyclic schedule, batch size 32, noise and reverberation augmentation). The only change is in the classifier head. In place of one weight vector per speaker, the head holds C sub-centers per speaker (weights of shape L × N × C). For each class, the similarities between an embedding and that class's sub-centers are combined with a temperature-scaled softmax weighting (temperature T). The combined similarity then enters the usual AAM-Softmax loss (margin m = 0.2, scale 30). Each utterance can therefore align with one or more sub-centers and does not have to collapse onto a single prototype. The paper tests C = 10 and C = 20 with T = 1, and C = 10 with T = 0.1. The output embedding is 192-dimensional. Model size is not reported.

To measure embedding spread, the paper uses the ratio of intra-class to inter-class variance of cosine distances. Intra-class distances are taken to each speaker's mean embedding, and inter-class distances to the other speakers' means.

The generation test bed is the speech-resynthesis VC framework of Polyak et al. Content comes from k-means units (K = 100) of HuBERT layer 6, with the k-means trained on LibriSpeech train-clean-100. Pitch comes from VQ-VAE-style discrete units of normalized F0 extracted with the Dio algorithm. Speaker identity comes from the embedding of a reference utterance. A modified HiFi-GAN decoder generates the waveform from all three streams. All three encoders are pretrained and frozen while the HiFi-GAN decoder trains. The decoder trains on 90 VCTK speakers; the other 20 speakers are unseen speakers for zero-shot conversion. Only the speaker encoder changes between the baseline and proposed systems.

![Figure 1: a) Proposed sub-center modeling applied to the traditional ECAPA-TDNN network. b) VC framework using the proposed embeddings](assets/interspeech-2026-0942/figure-6.png)

## Key Results

**Speaker verification and embedding spread (Table 1).** The baseline ECAPA-TDNN gets EER 1.71% on VCTK (20M trials) and 1.46% on VoxCeleb1-E. All three sub-center variants have lower EER on both sets:

- C=10, T=0.1: 1.47% and 1.33%
- C=10: 1.50% and 1.15%
- C=20: 1.55% and 1.21%

On VCTK, C=10 with T=0.1 has the lowest EER of the four. On VoxCeleb1-E it ranks third (after C=10 at 1.15 and C=20 at 1.21), although the text calls it "second-best". With T = 1, the variance ratio rises above the baseline (VCTK 0.42 to 0.45 and 0.47; VoxCeleb1-E 0.66 to 0.82 and 0.91), and C=20 is highest on both sets. With T = 0.1, the ratio drops below the baseline on VCTK (0.36) and stays about level on VoxCeleb1-E (0.65 vs 0.66). The authors attribute this to overconfident sub-center selection, which leaves only a few centers in use.

**Variation in converted speech (Table 2).** Compared with the baseline, VC with the C=20 embeddings raises utterance-level F0 standard deviation (10.25 vs 8.03), F0 range (57.09 vs 52.37) and the variance ratio of d-vectors extracted from the output (0.167 vs 0.147). Only C=20 and the baseline appear in this table.

**Objective VC metrics (Table 3, 20,000 conversions between unseen speakers).** All three sub-center variants beat the baseline on WER, CER and SECS. C=20 has the lowest WER and CER (13.93 / 6.41 vs 14.84 / 6.82 for the baseline). C=10 with T=0.1 has the highest SECS (65.86 vs 64.04). The paper reads this as a trade-off: higher embedding variance helps intelligibility, and lower variance helps speaker similarity. The differences are small: 0.91 WER points at most, and 0.10 to 1.82 SECS points. Absolute WER is about 14% for every system (wav2vec 2.0 ASR), so intelligibility stays poor overall.

**Subjective results (Table 4, Figure 2).** There are 120 samples, rated by 12 participants. MOS is 2.94 for the baseline, 2.89 for C=10 with T=0.1 (below the baseline) and 3.18 for C=20, with ground truth at 4.65. The C=20 result is reported as significant with a one-tailed paired t-test (p < 0.05), but the paper does not say which comparison was tested. SMOS is 2.65, 2.76 and 2.88 for the same three systems, with overlapping 95% confidence intervals (±0.13). In the ABX prosody test between C=20 and C=10 with T=0.1, listeners preferred C=20 in 42.42% of cases, C=10 with T=0.1 in 21.98%, and had no preference in 35.60% (values printed in Figure 2). The baseline was not part of the ABX test.

## Novelty Assessment

The sub-center mechanism is borrowed. Sub-center classifiers come from SoftTriple and Sub-center ArcFace in computer vision, and speaker verification has already used them for noisy labels. The new part is the purpose. Here, sub-centers are a way to keep intra-speaker variance for generation, and the embeddings are judged by downstream VC quality, not only by EER. The change is a modified training objective on an unchanged ECAPA-TDNN backbone, which makes it a small and portable intervention. The evidence is thin, however. There is one VC framework, one small English evaluation corpus and three sub-center settings, and the generation gains are modest. The paper links embedding variance to output quality through correlation across variants. The C=10, T=0.1 variant also beats the baseline on WER and SECS while having lower VCTK variance, so the gains are not explained by variance alone. The VQ-VAE pitch units, HuBERT units and HiFi-GAN decoder all come unchanged from earlier work.

## Field Significance

Moderate. The paper treats intra-speaker variance in speaker embeddings as a design choice for generation, not as noise to suppress. It gives controlled evidence that a recognition-trained speaker encoder can be retrained to help zero-shot VC naturalness while keeping verification accuracy. The intervention changes only the encoder's loss and can be swapped into any embedding-conditioned TTS or VC system. Its effect has been shown only in one speech-resynthesis VC setup.

## Claims

- **refines:** Speaker embeddings trained for speaker recognition are not optimal as conditioning for speech generation, because the compactness that helps discrimination removes intra-speaker prosodic variation that the generator needs.
  > *Evidence:* Swapping a standard ECAPA-TDNN for a sub-center ECAPA-TDNN (C=20), with the VC pipeline otherwise unchanged, raises output F0 std from 8.03 to 10.25 and F0 range from 52.37 to 57.09. MOS rises from 2.94 to 3.18. *(§5.2, Table 2; §5.4, Table 4)*
- **supports:** Relaxing within-speaker compactness in a discriminative speaker-embedding objective need not cost speaker verification accuracy.
  > *Evidence:* Sub-center ECAPA-TDNN variants with a higher intra/inter-class variance ratio than the baseline (C=10 and C=20 at T=1) also lower EER: VCTK 1.71% to 1.50% and 1.55%, and VoxCeleb1-E 1.46% to 1.15% and 1.21%. *(§5.1, Table 1)*
- **complicates:** In embedding-conditioned zero-shot voice conversion, the speaker-encoder setting that gives the highest speaker similarity is not the one that gives the best intelligibility and naturalness.
  > *Evidence:* The lowest-variance sub-center model (C=10, T=0.1) has the highest SECS (65.86) but MOS below the baseline (2.89 vs 2.94). The highest-variance model (C=20) has the lowest WER and CER (13.93 / 6.41) and the best MOS (3.18), with lower SECS (64.59). Listeners preferred C=20 for prosody in the ABX test (42.42% vs 21.98%). *(§5.3, Table 3; §5.4, Table 4, Figure 2)*
- **complicates:** Temperature in a sub-center aggregation softmax decides whether the sub-centers add intra-class spread at all, and a low temperature can make the embedding more compact than single-center training.
  > *Evidence:* With T = 0.1, the VCTK intra/inter-class variance ratio falls to 0.36, below the baseline's 0.42. The authors attribute this to overconfident selection of a few sub-centers, while T = 1 raises the ratio to 0.45 (C=10) and 0.47 (C=20). *(§5.1, Table 1)*

## Limitations and Open Questions

- **Single generation setting.** Every generation result comes from one speech-resynthesis VC system, trained and tested on VCTK (English read speech; 90 training and 20 unseen speakers). The title refers to speech generation in general, but the paper has no TTS experiment and does not test any other VC architecture.
- **Low absolute quality.** All VC systems reach MOS of about 3 against 4.65 for ground truth, and WER of about 14%. The improvements are measured inside a weak operating range, and it is unclear whether they would survive in a stronger generator.
- **Small effects, limited statistics.** The MOS gain of C=20 over the baseline is 0.24. The significance test does not name the compared pair, and the SMOS confidence intervals overlap. Only 12 listeners rated 120 samples.
- **Incomplete grid.** Only C=20 appears in the variation analysis (Table 2), and only C=20 and C=10 with T=0.1 appear in the subjective tests. The C=10 variant at T=1 has no MOS, and the baseline is absent from the ABX prosody comparison.
- **Correlation, not mechanism.** The link between embedding variance and generation quality rests on three variants. The low-variance C=10, T=0.1 model also improves WER and SECS over the baseline, which suggests that gains in objective metrics have causes beyond variance.
- **Unresolved trade-off.** The best C and T depend on whether speaker similarity or naturalness matters more. The paper gives no guidance on how to choose them.

## Wiki Connections

- [[voice-conversion|Voice Conversion]] — Uses zero-shot voice conversion as its generation test bed and shows that the training objective of the speaker encoder alone shifts intelligibility, pitch variation and naturalness.
- [[gan-vocoder|GAN Vocoder]] — The evaluated outputs come from a modified HiFi-GAN decoder conditioned on HuBERT units, pitch units and the speaker embedding, trained here for each speaker encoder.
- [[subjective-evaluation|Subjective Evaluation]] — Reports MOS, SMOS and an ABX prosody preference test from 12 listeners, where the naturalness and similarity rankings point in different directions from SECS.
- [[2005.07143|ECAPA-TDNN]] — Provides the speaker-embedding backbone and the single-center baseline; the paper changes only its AAM-Softmax classifier head.
- [[2104.00355|Speech Resynthesis]] — Supplies the VC framework (discrete content and pitch units, speaker embedding and HiFi-GAN decoder), in which the speaker encoder is swapped.
- [[2106.07447|HuBERT]] — Layer-6 HuBERT features with k-means (K = 100) provide the frozen content units of the VC pipeline.
- [[2010.05646|HiFi-GAN]] — Basis of the decoder that generates the converted waveform.
- [[2106.04624|SpeechBrain]] — Its ECAPA-TDNN recipe is the training base that the paper extends to sub-center modeling.
- [[2006.11477|wav2vec 2.0]] — A wav2vec 2.0 ASR model gives the WER and CER of converted speech.
- [[cstr-vctk-2019|VCTK]] — Provides the 90 training and 20 unseen speakers for zero-shot VC and the 20M-trial verification set.
- [[2511.00256|NaturalVoices]] — Work by the same group, cited as an example of expressive VC that combines speaker embeddings with expressive cues.
