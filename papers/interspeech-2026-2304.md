---
id: "interspeech-2026-2304"
title: "Scalable Neural TTS for Latin-Script Low-Resource Languages of Manipur"
authors: ["Hoomexsun Pangsatabam", "Khumanthem Chanchanbi", "Kansham Tungran Maring", "Yambem Jina Chanu"]
organization: "National Institute of Technology Manipur"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [transformer-enc-dec, GAN]
conditioning: [text-conditioned]
training: [supervised]
model_size: "15.32M params (Tacotron 2) / 37.10M params (FastSpeech 2)"
codec_used: "none"
datasets_train: ["Tangkhul TTS corpus (new, 9.58 h, single female speaker)", "Maring TTS corpus (new, 10.79 h, single female speaker)"]
datasets_eval: ["Tangkhul TTS corpus (250-clip evaluation split)", "Maring TTS corpus (250-clip evaluation split)"]
metrics:
  - name: MCD
    value: 8.26
    system: FastSpeech 2 + StyleMelGAN
    testset: Tangkhul eval
  - name: F0-RMSE
    value: 0.20
    system: FastSpeech 2 + StyleMelGAN
    testset: Tangkhul eval
  - name: MOS (blind)
    value: 3.06
    system: FastSpeech 2 + StyleMelGAN
    testset: Tangkhul eval
  - name: MOS (seen)
    value: 3.84
    system: FastSpeech 2 + StyleMelGAN
    testset: Tangkhul eval
  - name: Intelligibility MOS
    value: 3.77
    system: FastSpeech 2 + Griffin-Lim
    testset: Tangkhul eval
  - name: Naturalness MOS
    value: 3.46
    system: FastSpeech 2 + Griffin-Lim
    testset: Tangkhul eval
  - name: MCD
    value: 8.31
    system: FastSpeech 2 + StyleMelGAN
    testset: Maring eval
  - name: F0-RMSE
    value: 0.28
    system: FastSpeech 2 + StyleMelGAN
    testset: Maring eval
  - name: MOS (blind)
    value: 3.51
    system: FastSpeech 2 + StyleMelGAN
    testset: Maring eval
  - name: MOS (seen)
    value: 4.00
    system: FastSpeech 2 + StyleMelGAN
    testset: Maring eval
  - name: Intelligibility MOS
    value: 4.36
    system: FastSpeech 2 + StyleMelGAN
    testset: Maring eval
  - name: Naturalness MOS
    value: 4.05
    system: Tacotron 2 + StyleMelGAN
    testset: Maring eval
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/pangsatabam26_interspeech.html"
related_concepts: [transformer-enc-dec-tts, gan-vocoder, subjective-evaluation]
related_papers: ["1712.05884", "2006.04558", "interspeech-2025-0469", "interspeech-2025-0989", "keithito-ljspeech-2017"]
field_significance:
  level: "low"
  type: [dataset-contribution, empirical-benchmark]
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
> **Pangsatabam et al.** (National Institute of Technology Manipur) · [→ Paper](https://www.isca-archive.org/interspeech_2026/pangsatabam26_interspeech.html) · Demo: ? · Code: ?
>
> Builds the first single-speaker TTS corpora for two Latin-script Tibeto-Burman tribal languages of Manipur, Tangkhul (9.58 h) and Maring (10.79 h), and reports Tacotron 2 and FastSpeech 2 baselines with Griffin-Lim and StyleMelGAN vocoders.

## Problem

All 34 tribal languages of Manipur are written in adapted, unstandardised forms of the Latin script, with diacritics or special characters for consonant, vowel and tone contrasts the 26-letter alphabet cannot express. Existing Indic TTS resources (IndicTTS, IndicVoices-R) cover mainland languages and Manipuri (Meitei), and regional Northeast India corpora target ASR, so no TTS data or pipeline exists for hill tribal languages such as Tangkhul (about 178 thousand speakers) and Maring (about 26 thousand, classed as endangered). Web text was scarce and mostly image-only PDFs, so neither existing recordings nor scraped text could be repurposed.

## Method

**Text corpus.** Text comes mainly from school textbooks, plus storybooks, poetry books and Bible translations; the textbook dialect is taken as the standard. Native-speaker annotators caught misspellings and removed inappropriate text. Tangkhul needs extended characters: three variants of "a" (plain, macron above, and a bar below encoded as two characters) mark distinct phonemes.

**Recording.** One female native speaker per language (23 years old for Tangkhul, standard Ukhrul dialect; 24 years old for Maring, the dialect of recently published textbooks) read the texts in a low-noise studio on a Tascam DR-05X recorder, mono at 48 kHz, in sessions capped at two hours per day. Speakers were told to favour natural delivery over word-by-word precision.

**Preprocessing pipeline.** An energy-based voice activity detector marks silence below -40 dB (minimum silence 0.5 s), keeps up to 0.05 s leading and 0.10 s trailing room tone, and greedily merges adjacent regions into 2.0 to 8.0 s segments with 0.2 to 0.7 s gaps (Table 1). Segments are resampled to 22.05 kHz and loudness-normalized to -16 LUFS with a -1.0 dBTP true-peak limiter; segments shorter than the 0.4 s normalization window fall back to peak limiting (Table 2). Native-speaker annotators then transcribe segments in parallel, flag problems, re-concatenate badly split neighbours and expand numbers and abbreviations. Processing reduces the raw 12.14 h (Tangkhul) and 13.32 h (Maring) to 9.58 h and 10.79 h (Table 3). The authors state they are releasing the processing pipeline as open source; the paper gives no link.

**Models.** Separate monolingual, character-input acoustic models are trained per language in ESPnet: Tacotron 2 (autoregressive, location-sensitive attention, 15.32M parameters, 100k iterations) and FastSpeech 2 (non-autoregressive feed-forward Transformer with duration and F0 predictors, 37.10M parameters, 320k iterations) (Table 4). Mel spectrograms are converted to waveforms either with Griffin-Lim (GL) or with the StyleMelGAN (SM) GAN vocoder, which the paper describes as using style tokens and a global style vector. 250 clips each form the development and evaluation sets; training ran on one NVIDIA Quadro RTX 5000 (16 GB). The authors also ran existing English TTS models trained on LJ Speech on the new languages as a check.

## Key Results

All numbers are from Table 5 (± values are reported without stating whether they are standard deviations or confidence intervals).

| Language | System | MCD ↓ | F0-RMSE ↓ | Blind MOS ↑ | Seen MOS ↑ | Intelligibility ↑ | Naturalness ↑ |
|---|---|---|---|---|---|---|---|
| Tangkhul | Taco2 + GL | 11.77 | 0.20 | 2.17 | 2.92 | 2.80 | 2.12 |
| Tangkhul | Taco2 + SM | 8.45 | 0.21 | 2.56 | 3.42 | 3.45 | 2.97 |
| Tangkhul | Fast2 + GL | 11.64 | **0.19** | 2.63 | 3.65 | **3.77** | **3.46** |
| Tangkhul | Fast2 + SM | **8.26** | 0.20 | **3.06** | **3.84** | 3.74 | 3.22 |
| Maring | Taco2 + GL | 11.45 | 0.25 | 2.42 | 2.42 | 2.40 | 2.05 |
| Maring | Taco2 + SM | 8.89 | 0.30 | 3.22 | 3.42 | 3.41 | **4.05** |
| Maring | Fast2 + GL | 10.65 | **0.23** | 3.08 | 3.65 | 3.97 | 2.04 |
| Maring | Fast2 + SM | **8.31** | 0.28 | **3.51** | **4.00** | **4.36** | 3.94 |

- **Vocoder.** Replacing Griffin-Lim with StyleMelGAN lowers MCD in every pairing: by 3.32 and 3.38 points on Tangkhul (about 28% and 29%) and by 2.56 and 2.34 points on Maring (about 22% each). Blind and Seen MOS also rise in all four pairings. F0-RMSE does not follow: Griffin-Lim gives the lowest value in both languages (FastSpeech 2 + GL, 0.19 and 0.23).
- **Acoustic model.** FastSpeech 2 + SM has the lowest MCD and the highest Blind and Seen MOS in both languages, and the highest intelligibility on Maring. It is not the top system on every subjective column: on Tangkhul, FastSpeech 2 + GL scores higher on intelligibility (3.77 vs 3.74) and naturalness (3.46 vs 3.22), and on Maring, Tacotron 2 + SM has the highest naturalness (4.05 vs 3.94). Maring naturalness for FastSpeech 2 + GL (2.04) is roughly half that of FastSpeech 2 + SM. The two acoustic models were trained for different numbers of iterations (100k vs 320k), so the architecture comparison is not budget-matched.
- **Listening tests.** Raters are L1 speakers; the paper does not report the number of raters or stimuli. Intelligibility is rated as a MOS because no ASR exists for either language. The text glosses Blind MOS and Seen MOS as overall and seen-speaker MOS, and the conclusion contrasts unseen with seen text; the exact protocol difference is not specified. Maring raters found the speech hard to follow, which the authors attribute to a dialect mismatch between raters and the recorded speaker; the raters understood it once shown the text.
- **English models.** The authors report that English TTS models trained on LJ Speech fail on Tangkhul and Maring despite the shared Latin script; no numbers are reported for this check.

## Novelty Assessment

The new material is the two corpora and the documented recording and preprocessing recipe for Latin-script tribal languages with nonstandard orthographies; the paper describes them as the first TTS datasets for either language. The modelling side uses Tacotron 2, FastSpeech 2 and StyleMelGAN unchanged through ESPnet defaults, trained per language with character input. The VAD, loudness-normalization and annotation steps are standard signal processing. There is no tone or diacritic modelling, no multilingual or transfer-learning experiment, and no comparison with recent TTS systems.

## Field Significance

low — The paper provides first-time single-speaker TTS corpora and reference baselines for two low-resource, partly endangered Tibeto-Burman languages, and demonstrates a reusable recipe for building such corpora from textbook text and studio recordings. Its modelling results are confirmatory: a GAN vocoder beats Griffin-Lim on spectral distortion and MOS, and a non-autoregressive model leads on most columns. Its main cautionary data point is that rater dialect affects MOS in languages without a long-standardized dialect.

## Claims

- **supports:** Neural GAN vocoders substantially reduce spectral distortion and raise overall perceived quality compared with Griffin-Lim phase reconstruction, even for acoustic models trained on about ten hours of single-speaker low-resource data.
  > *Evidence:* StyleMelGAN lowers MCD from 11.77 to 8.45 (Tacotron 2) and 11.64 to 8.26 (FastSpeech 2) on Tangkhul and from 11.45 to 8.89 and 10.65 to 8.31 on Maring, and Blind and Seen MOS increase in all four model-language pairings. *(§4, Table 5)*
- **complicates:** Gains in spectral-distortion metrics from a neural vocoder do not translate uniformly into pitch accuracy or into every perceptual dimension.
  > *Evidence:* Griffin-Lim gives the lowest F0-RMSE in both languages (FastSpeech 2 + GL, 0.19 Tangkhul and 0.23 Maring); on Tangkhul, FastSpeech 2 + GL is rated above FastSpeech 2 + SM on intelligibility (3.77 vs 3.74) and naturalness (3.46 vs 3.22). *(§4, Table 5)*
- **supports:** Non-autoregressive acoustic models with explicit duration and pitch predictors produce better-rated speech than attention-based autoregressive models on small single-speaker corpora of tonal low-resource languages.
  > *Evidence:* FastSpeech 2 + StyleMelGAN has the lowest MCD and the highest Blind and Seen MOS in both Tangkhul and Maring, though it was trained for 320k iterations against 100k for Tacotron 2, and Tacotron 2 + StyleMelGAN has the highest Maring naturalness (4.05). *(§3.2, Table 4; §4, Table 5)*
- **complicates:** In languages without a long-standardized dialect, mismatch between the listeners' dialect and the recorded speaker's dialect can depress intelligibility judgements in listening tests independently of synthesis quality.
  > *Evidence:* Maring MOS raters found the synthesized speech hard to understand; the authors attribute this to dialect differences (the Maring standard comes from recently published textbooks) and report that raters understood the speech once given the text. *(§4, Maring; §5)*
- **complicates:** A shared writing system is not sufficient for TTS models trained on one language to serve another language with different phonology and lexical tone.
  > *Evidence:* The authors report that English TTS models trained on LJ Speech fail on Tangkhul and Maring because of orthographic and phonetic divergence and the absence of tone in English; this is a qualitative observation with no numbers reported. *(§3.2; §4, Discussion on Script)*

## Limitations and Open Questions

> [!warning] Dataset availability and listening-test protocol are underspecified
> The paper states that the processing pipeline will be released but does not say whether the Tangkhul and Maring recordings themselves are released, and gives no link for either. The number of raters, number of stimuli, the meaning of the ± values and the precise difference between Blind MOS and Seen MOS are not reported, which limits how far the subjective results can be compared or reproduced.

- Each corpus has a single female speaker, so the data supports single-speaker synthesis only.
- Only monolingual baselines are trained; no multilingual model, transfer from a related or high-resource language, or comparison with recent TTS architectures is evaluated, even though the conclusion names a shared phoneme space as the way to scale.
- Input is raw characters with no explicit tone modelling; the Tangkhul bar-below "a", encoded as two characters, can produce incomprehensible output when the bar is treated as a non-silent character.
- The Tacotron 2 and FastSpeech 2 comparison is not budget-matched (100k vs 320k iterations).
- The English LJ Speech cross-check is reported only qualitatively.
- Rater dialect confounds the Maring subjective scores, and the paper does not report a dialect-matched rater group.

## Wiki Connections

- [[transformer-enc-dec-tts|Transformer Encoder-Decoder TTS]] — Trains Tacotron 2 and FastSpeech 2 from scratch as monolingual baselines for two new low-resource languages, with FastSpeech 2 leading on most columns.
- [[gan-vocoder|GAN Vocoder]] — Evaluates StyleMelGAN against Griffin-Lim on both languages, with 22-29% lower MCD and higher MOS but no F0-RMSE gain.
- [[subjective-evaluation|Subjective Evaluation]] — Runs blind, seen, intelligibility and naturalness MOS tests with L1 raters and reports rater-speaker dialect mismatch as a confound.
- [[1712.05884|Tacotron 2]] — One of the two acoustic models trained per language as a baseline.
- [[2006.04558|FastSpeech 2]] — The non-autoregressive acoustic model that gives the best Blind and Seen MOS in both languages.
- [[interspeech-2025-0469|Punjabi and Urdu TTS]] — Cited as prior work building Tacotron 2 TTS for South Asian languages.
- [[interspeech-2025-0989|HiFiTTS-2]] — Cited as a TTS dataset built from existing recordings and as the source for the 22.05 kHz target sample rate.
- [[keithito-ljspeech-2017|LJ Speech]] — Training data of the English TTS models that the authors report fail on Tangkhul and Maring.
