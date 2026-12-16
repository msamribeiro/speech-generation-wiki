---
id: "interspeech-2026-1777"
title: "Spashta Audio-Bench: Unified ASR and TTS Evaluation Framework across Indian Languages"
authors: ["Bikash Dutta", "Siddhant Gahankari", "Abhinav Kumar", "Siddarth Modugu", "Shalini Kapoor", "Mayank Vatsa", "Richa Singh"]
organization: "Indian Institute of Technology Jodhpur / EkStep Foundation"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS, evaluation]
architecture: []
conditioning: []
training: []
model_size: "not applicable (benchmark of public checkpoints: Indic Parler-TTS 0.9B, Veena 3B, Bark 1.1B, Kokoro 82M, MMS-TTS not reported)"
codec_used: "not applicable"
datasets_train: ["not applicable (evaluation only; public checkpoints, no fine-tuning)"]
datasets_eval: ["IndicTTS", "IndicVoices", "IndicVoices-R", "RASA", "Nirantar", "OpenSLR", "SVARAH"]
metrics:
  - name: WER
    value: 36.14
    system: MMS-TTS (TTS-to-ASR, IndicConformer oracle)
    testset: aggregate TTS-to-ASR evaluation
  - name: CER
    value: 9.60
    system: MMS-TTS (TTS-to-ASR, IndicConformer oracle)
    testset: aggregate TTS-to-ASR evaluation
  - name: WER
    value: 39.97
    system: Bark (TTS-to-ASR, IndicConformer oracle)
    testset: aggregate TTS-to-ASR evaluation
  - name: WER
    value: 42.76
    system: Indic Parler-TTS (TTS-to-ASR, IndicConformer oracle)
    testset: aggregate TTS-to-ASR evaluation
  - name: WER
    value: 50.05
    system: Kokoro (TTS-to-ASR, IndicConformer oracle)
    testset: aggregate TTS-to-ASR evaluation
  - name: WER
    value: 53.79
    system: Veena (TTS-to-ASR, IndicConformer oracle)
    testset: aggregate TTS-to-ASR evaluation
  - name: CER
    value: 27.34
    system: Veena (TTS-to-ASR, IndicConformer oracle)
    testset: aggregate TTS-to-ASR evaluation
  - name: DNSMOS
    value: 4.13
    system: Indic Parler-TTS (predicted MOS)
    testset: IndicTTS
  - name: DNSMOS
    value: 3.89
    system: Kokoro (predicted MOS)
    testset: IndicTTS
  - name: DNSMOS
    value: 4.14
    system: Kokoro (predicted MOS)
    testset: SVARAH
  - name: DNSMOS
    value: 3.37
    system: Veena (OVR)
    testset: IndicTTS
  - name: DNSMOS
    value: 1.48
    system: Kokoro (OVR)
    testset: IndicTTS
code_available: true
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.html"
related_concepts: [multilingual-tts]
related_papers: ["2010.15258", "2212.04356"]
field_significance:
  level: "low"
  type: [empirical-benchmark]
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
> **Dutta et al.** (Indian Institute of Technology Jodhpur / EkStep Foundation) · [→ Paper](https://www.isca-archive.org/interspeech_2026/dutta26_interspeech.html) · Demo: ? · Code: ✓
>
> Spashta Audio-Bench is a plug-in evaluation framework that scores public ASR and TTS checkpoints on seven existing Indian-language test sets with one preprocessing and metric pipeline. Its TTS results show that predicted naturalness, FAD and ASR-measured intelligibility rank the five tested systems differently.

## Problem

Speech systems for Indian languages are evaluated on disjoint datasets, with different preprocessing and different metrics. This makes published numbers hard to compare or reproduce. Existing Indian-language benchmarks (IndicSUPERB, Vistaar, LAHAJA) are fixed, ASR-only test suites rather than extensible tooling. The authors state that TTS evaluation for Indian languages has relied mostly on isolated subjective scoring, which is hard to reproduce and does not capture intelligibility failures (§1.1).

## Method

The framework has four layers (§1.1, Figure 2). A data layer registers any test set. A preprocessing layer resamples all audio to 16 kHz mono and normalizes transcripts (UTF-8, lowercasing, punctuation removal). A model layer runs standardized inference for any registered ASR or TTS checkpoint. A scoring and visualization layer computes all metrics and fills a leaderboard dashboard. The design is modelled on HuggingFace Evaluate: new models or datasets plug in without changes to the core pipeline. The paper gives a code link (footnote 1).

The release covers seven public evaluation sets (Table 1): IndicTTS, IndicVoices, IndicVoices-R, RASA, Nirantar, OpenSLR and SVARAH (Indian-accented English). Together they hold 329,802 samples and 644.07 hours across up to 22 Indian languages plus Indian-accented English. Ten public checkpoints are evaluated with no fine-tuning (Table 2):

- ASR: Vakyansh-C (Conformer), Vakyansh-W2V (wav2vec 2.0), IndicConformer (600M, CTC + RNNT), AudioX-N and AudioX-S (about 2B, Whisper-style encoder-decoder).
- TTS: Indic Parler-TTS (0.9B, decoder-only), Veena (3B, LLaMA-based autoregressive), MMS-TTS (VITS), Bark (1.1B) and Kokoro (82M, StyleTTS 2).

ASR is scored with WER and CER. TTS is scored on three sets (IndicTTS, IndicVoices-R, SVARAH) with four automatic quality metrics and one intelligibility measure (§2.3):

- Predicted MOS (pMOS), P.808 and OVR from DNSMOS neural estimators. The paper states these are model predictions, not human judgements.
- FAD on VGGish embeddings, comparing real and synthetic audio.
- "TTS-ASR degradation": WER and CER of IndicConformer transcripts of the synthesized audio against the input text. IndicConformer was chosen as the ASR oracle because it has the lowest average WER in the ASR part of the benchmark.

## Key Results

**TTS (Table 3b).** The five systems rank differently on each metric:

| System | pMOS I-TTS / IV-R / SV | FAD I-TTS / IV-R / SV | OVR I-TTS / IV-R / SV | TTS-to-ASR WER / CER |
|---|---|---|---|---|
| Indic Parler-TTS | 4.13 / 4.15 / 4.15 | 7.71 / 10.33 / 15.54 | 3.23 / 3.17 / 3.07 | 42.76 / 17.45 |
| Kokoro | 3.89 / 3.90 / 4.14 | 21.19 / 23.86 / 16.06 | 1.48 / 1.48 / 3.26 | 50.05 / 23.37 |
| MMS-TTS | 4.08 / 4.09 / 4.12 | 6.38 / 11.60 / 11.01 | 3.23 / 3.21 / 3.14 | 36.14 / 9.60 |
| Bark | 4.04 / 4.03 / 4.12 | 7.90 / 11.70 / 11.34 | 2.64 / 2.64 / 3.18 | 39.97 / 14.42 |
| Veena | 4.06 / 4.06 / 4.11 | 3.52 / 10.85 / 9.63 | 3.37 / 3.35 / 3.25 | 53.79 / 27.34 |

- Indic Parler-TTS has the highest pMOS on all three sets (4.13 to 4.15). On SVARAH its 4.15 is only 0.01 above Kokoro (4.14), and all five systems sit between 4.11 and 4.15.
- MMS-TTS has the lowest TTS-to-ASR error (36.14% WER, 9.60% CER). Its pMOS (4.08 on IndicTTS) is 0.05 below Parler's, and its IndicTTS OVR (3.23) ties Parler's.
- Veena has the lowest FAD on IndicTTS (3.52) and SVARAH (9.63) and the highest OVR on IndicTTS (3.37) and IndicVoices-R (3.35). It also has the highest TTS-to-ASR WER (53.79%) and CER (27.34%). On IndicVoices-R the lowest FAD is Parler's (10.33), not Veena's.
- Kokoro's scores fall sharply between English and Indian-language sets. On SVARAH it has pMOS 4.14, P.808 3.82 and OVR 3.26 (the highest SVARAH P.808 and OVR). On IndicTTS it drops to pMOS 3.89, P.808 2.21 and OVR 1.48, with FAD 21.19. Bark's OVR shows the same pattern in a weaker form (3.18 on SVARAH, 2.64 on both Indian-language sets).
- No system leads on all metrics. The authors attribute part of the gap between pMOS and intelligibility to DNSMOS and P.808 being poorly calibrated for Indian-language phonology (§3.3). The paper does not test this explanation.

**Per-language TTS (Table 4).** These scores are averaged over all five TTS systems. pMOS barely varies across 23 languages (4.05 for Hindi to 4.16 for several languages). FAD varies more: 4.05 (Punjabi) to 19.59 (Konkani). OVR ranges from 2.80 (Hindi) to 3.31 (Bengali). Table 4 reports no per-language TTS-to-ASR error.

**ASR (Table 3a, Table 4).** No ASR model leads on every set. IndicConformer has the lowest WER on IndicVoices (22.66), IndicVoices-R (20.20), Nirantar (21.07) and OpenSLR (17.88). AudioX-S leads on IndicTTS (26.74) and SVARAH (23.47), and AudioX-N leads on RASA (20.90). Vakyansh-W2V has the highest WER on every set except OpenSLR, where AudioX-N is higher (33.98 vs 28.20). Per-language ASR WER, averaged over models, ranges from 9.38 (Urdu) to 58.29 (Maithili). Dogri (56.71) and Malayalam (51.47) are also high, against 23.76 for Hindi.

All comparisons use public checkpoints under one shared pipeline, so the rankings compare off-the-shelf releases, not tuned systems.

## Novelty Assessment

The contribution is evaluation infrastructure plus a benchmark run. The datasets, models and metrics already exist. What is new is that one extensible pipeline normalizes and scores them for both ASR and TTS across 22 Indian languages. The "TTS-ASR degradation" measure is the usual ASR-WER-on-synthesized-speech intelligibility check, applied with an Indic-specific ASR oracle. It is not a new metric, and the paper does not validate it against human intelligibility judgements. The TTS evaluation covers five systems and uses only automatic estimators. The finding that naturalness and intelligibility diverge rests on DNSMOS-family predictions whose spread across systems is often a few hundredths of a point.

## Field Significance

Low — For Indian-language TTS, the paper offers a reproducible automatic scoring pipeline and a snapshot of five public systems. It shows that DNSMOS-style quality predictions, FAD and ASR-based intelligibility rank the systems differently. It adds evidence that one automatic metric is not enough for low-resource multilingual TTS. Without human ratings, it cannot show which metric tracks perceived quality.

## Claims

- **complicates:** DNSMOS-style predicted MOS separates TTS systems poorly in low-resource multilingual settings, so it cannot stand in for intelligibility or listener judgement.
  > *Evidence:* Across five public TTS systems, pMOS spans only 4.11 to 4.15 on SVARAH and 4.03 to 4.15 on IndicVoices-R. Averaged per language, it spans only 4.05 to 4.16 across 23 languages. Over the same systems, TTS-to-ASR WER spans 36.14% to 53.79%. *(§3.3, Table 3b, Table 4)*
- **supports:** Acoustic-realism and naturalness proxies can rank TTS systems in the opposite order from ASR-measured intelligibility.
  > *Evidence:* Veena has the lowest IndicTTS FAD (3.52) and highest IndicTTS OVR (3.37) but the highest TTS-to-ASR WER (53.79%) and CER (27.34%). MMS-TTS has the lowest TTS-to-ASR WER (36.14%) and CER (9.60%) with mid-range FAD and pMOS. *(§3.3, Table 3b)*
- **supports:** TTS systems not trained for a target language can score well on in-language quality predictors yet degrade sharply on out-of-domain languages, so English-only evaluation overstates multilingual quality.
  > *Evidence:* Kokoro reaches pMOS 4.14, P.808 3.82 and OVR 3.26 on Indian-accented English (SVARAH), but drops to pMOS 3.89, P.808 2.21, OVR 1.48 and FAD 21.19 on IndicTTS. Its TTS-to-ASR WER is 50.05%. *(§3.3, Table 3b)*
- **complicates:** ASR-based intelligibility scores for synthesized speech depend on the ASR oracle's quality, which varies sharply by language and domain in low-resource settings.
  > *Evidence:* The oracle, IndicConformer, has real-speech WER from 17.88% (OpenSLR) to 35.49% (RASA). It does not support English, and average ASR WER across languages ranges from 9.38% (Urdu) to 58.29% (Maithili). The TTS-to-ASR numbers are still reported as one aggregate per system. *(§2.3, §3.2, Table 3a, Table 4)*

## Limitations and Open Questions

> [!warning] No human evaluation
> Every TTS quality number is an automatic estimate: DNSMOS-family predictions, VGGish FAD, and ASR error from IndicConformer. No listening test validates any of them for Indian languages. The paper itself suggests DNSMOS and P.808 are poorly calibrated for Indian-language phonology (§3.3). The naturalness-versus-intelligibility conclusions therefore remain unverified against human perception.

- The TTS-to-ASR WER and CER are reported as one number per system. The paper does not say which test sets or languages the aggregate covers. It also does not explain how English (SVARAH) was handled, given that IndicConformer does not support English.
- Language coverage per TTS system is not reported. Bark and Kokoro are scored on Indian-language sets, but the paper does not say which languages each checkpoint supports or how unsupported text was handled. Per-language TTS scores (Table 4) average over all five systems, so they mix language-capable and language-incapable models.
- The TTS side is small: five public checkpoints, no zero-shot or speaker-similarity evaluation, and no prosody or expressiveness metric.
- The framework's extensibility (plug-in registration, leaderboard dashboard) is described but not demonstrated beyond the ten bundled models. The paper gives a code link but no interface specification.
- Some narrative statements go further than the tables. §3.4 says no Dravidian language falls below 45% WER, but Table 4 lists Telugu at 41.09%. The Discussion cites Kokoro's IndicTTS FAD of 21.19 as an example of a system optimized for perceptual objectives, but that is the worst FAD on that set.

## Wiki Connections

- [[multilingual-tts|Multilingual TTS]] — Benchmarks five public TTS checkpoints across Indian languages and Indian-accented English with predicted-MOS, FAD and TTS-to-ASR error, showing that naturalness and intelligibility rankings diverge and that quality varies widely by language; no human evaluation and no system of its own.
- [[2010.15258|DNSMOS]] — Supplies the predicted-MOS estimators (pMOS, P.808, OVR) that the benchmark uses as its naturalness axis for TTS. Its results suggest these estimators separate TTS systems poorly outside English.
- [[2212.04356|Whisper]] — Cited as background for large pretrained multilingual ASR; the AudioX ASR checkpoints evaluated here use a Whisper-style encoder-decoder.
