---
id: "interspeech-2026-1882"
title: "A Preclinical Study of Electrolaryngeal Voice Conversion for a Novel Nasal Electrolarynx: Feature Choice and Data Augmentation"
authors: ["Qi-Yan Chen", "Ming-Chi Yen", "Fo-Rui Li", "Hsin-Te Hwang", "Ching-Hung Lai", "Shu-Wei Tsai", "Ping-Cheng Yeh", "Jyh-Shing Roger Jang", "Yu Tsao", "Hsin-Min Wang"]
organization: "Academia Sinica / National Taiwan University / National Central University / National Cheng Kung University Hospital"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [VC]
architecture: [transformer-enc-dec, GAN]
conditioning: []
training: [supervised, fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["TMHINT NL/CEL/NEL parallel recordings (single healthy speaker, 240 training pairs)", "COSPRO (45k utterances, 44 h, TTS and encoder pretraining)", "TWnews synthetic sNL/sNEL pairs (1k/5k/10k, F5-TTS + LLE-VC)"]
datasets_eval: ["TMHINT CEL/NEL-to-NL test set (40 utterances, single speaker)"]
metrics:
  - name: CER
    value: "90.8 ± 2.41%"
    system: unprocessed NEL speech
    testset: TMHINT NEL test set (Whisper-Large)
  - name: CER
    value: "72.0 ± 6.64%"
    system: VTN-VC (Mel-spectrogram)
    testset: TMHINT NEL-to-NL test set (Whisper-Large)
  - name: CER
    value: "63.0 ± 7.37%"
    system: ETN-VC (Mel-spectrogram, 10K TWnews augmentation)
    testset: TMHINT NEL-to-NL test set (Whisper-Large)
  - name: SER
    value: "53.8 ± 4.8%"
    system: ETN-VC (Mel-spectrogram, 10K TWnews augmentation)
    testset: TMHINT NEL-to-NL test set (Mandarin syllable recognizer trained on MATBN)
  - name: MCD
    value: 5.56
    system: ETN-VC (Mel-spectrogram, 10K TWnews augmentation)
    testset: TMHINT NEL-to-NL test set
  - name: F0-RMSE
    value: 34.11
    system: ETN-VC (Mel-spectrogram, 10K TWnews augmentation)
    testset: TMHINT NEL-to-NL test set
  - name: UTMOS
    value: "2.666 ± 0.084"
    system: ETN-VC (Mel-spectrogram)
    testset: TMHINT NEL-to-NL test set
  - name: UTMOS
    value: "2.998 ± 0.094"
    system: ETN-VC (WavLM)
    testset: TMHINT NEL-to-NL test set
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/chen26t_interspeech.html"
related_concepts: [voice-conversion, self-supervised-speech, subjective-evaluation]
related_papers: ["2110.13900", "2025.acl-long.313", "2411.09943", "interspeech-2025-2043", "2502.07243", "2204.02152", "2212.04356", "2010.05646", "2407.05407"]
field_significance:
  level: "low"
  type: [empirical-benchmark, engineering-integration]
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
> **Qi-Yan Chen et al.** (Academia Sinica / National Taiwan University / National Central University / National Cheng Kung University Hospital) · [→ Paper](https://www.isca-archive.org/interspeech_2026/chen26t_interspeech.html) · Demo: ✓ · Code: ?
>
> A preclinical study of electrolaryngeal voice conversion (ELVC) for a newly invented nasal electrolarynx (NEL), comparing Mel-spectrogram and WavLM inputs to seq2seq VC and adding LLE-VC-synthesized paired data for VC pretraining, with all EL speech recorded by one healthy speaker.

## Problem

Laryngectomy patients commonly speak with a cervical electrolarynx (CEL) pressed against the neck, which produces loud mechanical noise and a flat pitch. A nasal electrolarynx (NEL) places the excitation source at the nasal cavity entrance. It is hands-free and couples more stably, but its speech has different acoustics: mid-to-high-frequency resonances, low-frequency attenuation and raised vowel formants. Prior ELVC work targets CEL speech almost exclusively. It is therefore unclear whether CEL-tuned systems and features transfer to NEL speech, and paired NEL data is very scarce.

## Method

The study builds two Transformer seq2seq VC systems on the Voice Transformer Network (VTN) framework, both trained to map EL speech to natural speech (NL):

- **VTN-VC** (baseline, following the group's earlier Mandarin ELVC work) is trained in three stages. First, a TTS model is trained on COSPRO (45k utterances, 44 h) to obtain a strong speech decoder. Second, the input is switched to speech features with the decoder frozen, so that the encoder learns compatible hidden representations. Third, the encoder and decoder are trained on the 240 parallel NEL-NL (or CEL-NL) training pairs.
- **ETN-VC** adds a VC pretraining stage before the final stage. This stage uses synthetic paired sNEL-sNL data combined with the real NEL-NL pairs, and the final stage then trains on the real pairs only.

The synthetic data is the paper's augmentation strategy (§2.3). A pretrained F5-TTS model, prompted with the first NL training utterance, reads TWnews sentences to produce synthetic NL (sNL) speech. The authors tried BreezyVoice, a CosyVoice-based Mandarin TTS model, and rejected it because it inserted overly long pauses. Locally linear embedding VC (LLE-VC) then converts each sNL utterance into synthetic NEL (sNEL) speech. Its dictionary is built from the real NEL-NL training pairs, and the neighbour search uses layer-6 WavLM-Large features. The converted output is reconstructed either as WavLM features or as the Mel-spectrograms that correspond to the neighbouring WavLM frames. Unlike duration-perturbation augmentation, this produces new sentence content (1k, 5k or 10k pairs) without training a dedicated EL TTS model.

Each system is trained on one of two input/output representations: 80-dim Mel-spectrograms or 1024-dim layer-6 WavLM-Large features. A separate HiFi-GAN vocoder is trained on COSPRO for each representation. The authors report that the two vocoders score very similarly on objective metrics, so vocoder quality should not bias the feature comparison. Model sizes are not reported.

## Key Results

All EL data comes from one healthy speaker reading 320 TMHINT Mandarin sentences in NL, CEL and NEL (240/40/40 split). NL and CEL were recorded in a studio and NEL in a hospital ward. CER uses Whisper-Large, and SER uses an in-house syllable recognizer trained on MATBN.

**Device-dependent feature preference (Table 1, VTN-VC).** Raw NEL speech is harder to recognise than raw CEL speech: CER is 90.8% vs 75.3% and SER is 89.5% vs 69.3%. After conversion, the two devices end up at similar error levels.
- For CEL, WavLM inputs beat Mel inputs on CER (69.0% vs 73.3%), SER (57.5% vs 64.5%) and both F0 metrics. Mel inputs give lower MCD and DDUR.
- For NEL, the picture is mixed. Mel inputs give lower SER (58.8% vs 62.0%), MCD (5.66 vs 6.12) and DDUR (0.25 vs 0.29). WavLM is slightly ahead on CER (71.5% vs 72.0%), F0 RMSE (33.32 vs 34.62) and F0 CORR (0.31 vs 0.25).
- The paper's "Mel is better for NEL" conclusion therefore rests mainly on SER, MCD and the listening tests, not on every metric. The CER and SER confidence intervals (about ±6-8 points) overlap across all of these comparisons.

**Data augmentation (Table 2, ETN-VC on NEL).** Adding the synthetic pairs lowers intelligibility errors, most clearly at 10K pairs.
- With Mel inputs, CER falls from 66.5% (1K) to 63.0% (10K), against 72.0% for VTN-VC. SER falls from 58.8% (1K, equal to VTN-VC) to 53.8% (10K), with a bump to 59.3% at 5K.
- With WavLM inputs, CER falls from 71.3% to 65.8% and SER from 61.8% to 54.3%. These are larger drops than with Mel, which matches the claim that WavLM benefits more from augmentation. MCD slightly worsens as data grows (6.01 to 6.09).
- Mel ETN-VC with 10K pairs has the lowest NEL CER (63.0%), SER (53.8%) and MCD (5.56) of all converted systems in Tables 1 and 2. CER still stays above 60%, so the converted speech remains hard for an ASR system.

**Zero-shot VC is not enough (§4.1).** General-purpose zero-shot converters give much worse SER on CEL and NEL respectively: Seed-VC 71.8% and 84.8%, MKL-VC 85.0% and 99.5%, Vevo 84.0% and 101.5%.

**Spectrogram analysis (§4.3, Figure 3).** Mel-spectrograms reconstructed directly by LLE-VC keep NEL's mid-to-high-frequency resonance. sNEL reconstructed through WavLM features loses that resonance and adds low-frequency noise. This is a qualitative, spectrogram-based observation.

**Neural quality scores vs intelligibility (Table 3).** On these predictors, the WavLM systems score higher than the Mel systems:
- UTMOS: 2.944 vs 2.469 for VTN-VC and 2.998 vs 2.666 for ETN-VC.
- MOSA-Net+ quality: 3.783 vs 3.511 for VTN-VC and 3.788 vs 3.584 for ETN-VC.

SpeechBERTScore barely varies (0.674-0.678), and all converted systems sit far above raw NEL (UTMOS 1.299) and below NL (UTMOS 3.261). The authors describe this as a trade-off between naturalness and intelligibility. Because the use case is medical, they prioritise CER, SER and listening tests.

**Listening tests (§4.4, Figure 4).** Thirty native Mandarin listeners took three A/B intelligibility tests. The figure readings below are preference shares, A / B / no preference:
- VTN-VC Mel vs VTN-VC WavLM: 34.19% / 24.35% / 41.45%.
- ETN-VC Mel vs ETN-VC WavLM: 36.77% / 27.58% / 35.65%.
- ETN-VC Mel vs VTN-VC Mel: 33.55% / 24.52% / 41.94%.

In every pair, "no preference" is the largest or nearly the largest share. No significance test is reported.

## Novelty Assessment

The VC architectures, VTN-VC and ETN-VC, come from the authors' earlier work and are reused unchanged. The augmentation pipeline (TTS for sNL, then LLE-VC for sNEL) combines existing tools: F5-TTS and the group's own LLE-VC. Its new element is producing paired EL-NL training data for a new device without an EL TTS model. The main new contribution is empirical. It is the first ELVC evaluation on a nasal electrolarynx, compared with CEL under a matched speaker and sentence set. It also shows that the better input representation depends on the device. The evidence is thin, however: one speaker, 40 test utterances, mixed metric directions and overlapping confidence intervals.

## Field Significance

Low. The paper adds a narrow but clinically motivated data point: SSL features that help CEL conversion do not automatically suit speech from a device with different acoustics, and TTS-plus-exemplar-VC synthesis can partly offset scarce paired data. Its value is mainly as a preclinical baseline for a new assistive device, not as a general VC advance.

## Claims

- **complicates:** Self-supervised speech features do not uniformly outperform spectral features as VC inputs; their advantage depends on how far the source speech departs from the natural speech the SSL model was pretrained on.
  > *Evidence:* With the same VTN-VC model, layer-6 WavLM-Large inputs give lower CER and SER than Mel inputs for cervical EL speech (69.0% vs 73.3% CER, 57.5% vs 64.5% SER). For nasal EL speech, Mel inputs give lower SER (58.8% vs 62.0%) and MCD (5.66 vs 6.12), and listeners prefer them in A/B tests (34.19% vs 24.35%). *(§4.1, Table 1; §4.4, Figure 4)*
- **supports:** Synthetic paired data built from TTS output and exemplar-based conversion can improve low-resource pathological-speech VC when used for an intermediate pretraining stage.
  > *Evidence:* ETN-VC pretrained on 10K F5-TTS + LLE-VC sNEL-sNL pairs lowers NEL-to-NL CER from 72.0% to 63.0% and SER from 58.8% to 53.8% relative to VTN-VC (Mel inputs). It is also preferred over VTN-VC in an A/B intelligibility test (33.55% vs 24.52%, 41.94% no preference). *(§4.2, Table 2; §4.4, Figure 4)*
- **complicates:** Non-intrusive neural quality predictors and intelligibility measures can rank VC systems in opposite orders on atypical speech.
  > *Evidence:* WavLM-based systems score higher on UTMOS (2.998 vs 2.666 for ETN-VC) and MOSA-Net+ quality, while Mel-based systems have lower SER and win the human A/B intelligibility tests. *(§4.4, Table 3, Figure 4)*
- **complicates:** General-purpose zero-shot VC models fail to restore intelligibility for electrolaryngeal speech without device-specific adaptation.
  > *Evidence:* Seed-VC, MKL-VC and Vevo reach SER of 71.8-85.0% on CEL and 84.8-101.5% on NEL speech, against 57.5-64.5% for the parallel-data VTN-VC systems. *(§4.1, Table 1)*
- **refines:** Reconstructing in the spectral domain preserves device-specific acoustic characteristics in synthetic pathological speech better than reconstructing through SSL features.
  > *Evidence:* LLE-VC sNEL built from Mel-spectrograms keeps NEL's mid-to-high-frequency resonance. sNEL built from reconstructed WavLM features loses it and adds low-frequency noise (qualitative spectrogram comparison). *(§4.3, Figure 3)*

## Limitations and Open Questions

> [!warning] Single healthy speaker, no patients
> All NL, CEL and NEL speech comes from one healthy speaker simulating electrolarynx use, with only 40 test utterances. The device-dependent conclusions are not validated on laryngectomy patients or across speakers. The authors name patient validation as the next step.

- **Recording confound.** NEL was recorded in a hospital ward and NL/CEL in a studio. Room acoustics and background noise may therefore account for part of the NEL-vs-CEL differences attributed to the device or to the features.
- **High absolute error rates.** Even the best system keeps a CER of 63.0% and an SER of 53.8% on NEL, so converted speech is still far from natural intelligibility.
- **Weak statistical separation.** CER and SER confidence intervals of about ±5-8 points overlap across most compared systems. Feature preferences are mixed across metrics (WavLM is better on NEL CER and F0). The A/B tests have large "no preference" shares and no reported significance test.
- **Narrow feature sweep.** Only layer 6 of WavLM-Large is tested. Other layers and encoders are left for future work.
- **No naturalness MOS.** Naturalness is judged only through neural predictors (UTMOS, MOSA-Net+). A formal perceptual MOS is deferred to patient data collection.
- **Unclear Table 3 configuration.** Table 3 does not state which augmentation size its ETN-VC rows use.

## Wiki Connections

- [[voice-conversion|Voice Conversion]] — Applies parallel seq2seq VC to map nasal and cervical electrolaryngeal speech to natural speech, a pathological-speech enhancement use of VC.
- [[self-supervised-speech|Self-Supervised Speech]] — WavLM-Large layer-6 features serve as VC input/output features and as the LLE-VC neighbour-search space; whether they help depends on the device.
- [[subjective-evaluation|Subjective Evaluation]] — Three A/B intelligibility tests with 30 native Mandarin listeners decide the Mel vs WavLM and augmentation comparisons.
- [[2110.13900|WavLM]] — Its layer-6 features are one of the two compared representations and drive the neighbour search in the augmentation pipeline.
- [[2025.acl-long.313|F5-TTS]] — Used off the shelf to synthesise the natural-speech side (sNL) of the augmentation pairs from TWnews text.
- [[2411.09943|Seed-VC]] — Zero-shot VC comparison system; its SER on CEL and NEL speech shows that general-purpose VC fails on electrolaryngeal input.
- [[interspeech-2025-2043|MKL-VC]] — Training-free kNN-VC variant used as a zero-shot comparison; it performs poorly on NEL speech.
- [[2502.07243|Vevo]] — Zero-shot voice imitation comparison system with the highest NEL SER of the systems tested.
- [[2204.02152|UTMOS]] — Neural MOS predictor; it favours WavLM-based outputs, while intelligibility measures favour Mel-based ones.
- [[2212.04356|Whisper]] — Whisper-Large computes the CER used as the main intelligibility metric.
- [[2606.01905|Speech-Text Representation Learning for EL Speech Enhancement]] — Related electrolaryngeal-speech VC work in the corpus. This paper does not cite it, but both target EL-to-natural conversion with seq2seq models.
