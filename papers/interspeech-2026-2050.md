---
id: "interspeech-2026-2050"
title: "Lightweight Cross-Lingual Speaker Adaptation for Indic TTS"
authors: ["Tarun Kumar", "Keshav Agarwal", "Pawan Goyal", "Laxmidhar Behera", "Hema A. Murthy"]
organization: "Indian Institute of Technology Mandi / Indian Institute of Technology Madras / Indian Institute of Technology Kharagpur"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [transformer-enc-dec]
conditioning: [text-conditioned, speaker-conditioned, multilingual]
training: [supervised, fine-tuning, distillation]
model_size: "71.4M params (acoustic model)"
codec_used: "none"
datasets_train: ["IndicVoices-R (Hindi, Marathi, Tamil, Telugu)", "IndicTTS (story subset)", "IN-F5 synthetic target-speaker corpus (2,088 filtered utterances, 2.34 h)"]
datasets_eval: ["In-house test sentences: 50 Hindi, 30 each Marathi, Tamil, Telugu"]
metrics:
  - name: WER
    value: "9.6%"
    system: proposed (fine-tuned FastSpeech 2)
    testset: Hindi (Table 2)
  - name: WER
    value: "11.8%"
    system: IN-F5
    testset: Hindi (Table 2)
  - name: WER
    value: "10.8%"
    system: proposed (fine-tuned FastSpeech 2)
    testset: Marathi (Table 2)
  - name: WER
    value: "12.1%"
    system: proposed (fine-tuned FastSpeech 2)
    testset: Tamil (Table 2)
  - name: WER
    value: "11.6%"
    system: proposed (fine-tuned FastSpeech 2)
    testset: Telugu (Table 2)
  - name: SPK-SIM
    value: 0.88
    system: proposed (fine-tuned FastSpeech 2), ECAPA-TDNN SECS vs 10 s Hindi reference
    testset: Hindi (Table 2)
  - name: SPK-SIM
    value: 0.91
    system: IN-F5, ECAPA-TDNN SECS vs 10 s Hindi reference
    testset: Hindi (Table 2)
  - name: SPK-SIM
    value: 0.84
    system: proposed (fine-tuned FastSpeech 2), ECAPA-TDNN SECS vs 10 s Hindi reference
    testset: Marathi (Table 2)
  - name: MOS
    value: "4.14 ± 0.17"
    system: proposed (fine-tuned FastSpeech 2)
    testset: Hindi, 15 native listeners (Table 4)
  - name: MOS
    value: "3.68 ± 0.21"
    system: IN-F5
    testset: Hindi, 15 native listeners (Table 4)
  - name: MOS
    value: "3.96 ± 0.20"
    system: proposed (fine-tuned FastSpeech 2)
    testset: Marathi, 15 native listeners (Table 4)
  - name: MOS
    value: "3.82 ± 0.22"
    system: proposed (fine-tuned FastSpeech 2)
    testset: Tamil, 15 native listeners (Table 4)
  - name: MOS
    value: "3.91 ± 0.21"
    system: proposed (fine-tuned FastSpeech 2)
    testset: Telugu, 15 native listeners (Table 4)
  - name: SMOS
    value: "4.02 ± 0.19"
    system: proposed (fine-tuned FastSpeech 2)
    testset: Hindi, 15 native listeners (Table 4)
  - name: SMOS
    value: "4.12 ± 0.18"
    system: IN-F5
    testset: Hindi, 15 native listeners (Table 4)
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/kumar26e_interspeech.html"
related_concepts: [speaker-adaptation, multilingual-tts, transformer-enc-dec-tts, subjective-evaluation]
related_papers: ["interspeech-2026-3366", "2025.acl-long.313", "2006.04558", "2010.05646", "2005.08100", "interspeech-2025-2031", "interspeech-2017-1386", "1712.05884", "2112.02418", "2304.09116", "2403.03100"]
field_significance:
  level: "low"
  type: [engineering-integration]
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
> **Tarun Kumar et al.** (Indian Institute of Technology Mandi / Indian Institute of Technology Madras / Indian Institute of Technology Kharagpur) · [→ Paper](https://www.isca-archive.org/interspeech_2026/kumar26e_interspeech.html) · Demo: ✓ · Code: ?
>
> The paper adapts a compact multilingual FastSpeech 2 model to a new voice from a single 10-second Hindi reference. It trains on filtered synthetic speech from the IN-F5 voice-cloning model, then synthesizes that voice in Hindi, Marathi, Tamil and Telugu with lower WER, higher MOS and faster inference than IN-F5, but lower speaker similarity.

## Problem

Zero-shot voice-cloning models for Indian languages reach high speaker similarity, but they are slow and large. The authors also report that they drop words, which raises WER. The paper targets IN-F5, an F5-TTS model fine-tuned on Indian-language data. It is a 337M-parameter DiT that runs a 32-step ODE solver for each utterance and needs about 3 days on 32 H100s to train (§1, §4.1, Table 3). The goal is a deployable target voice in several Indian languages, built from one short reference clip and without any recordings of the speaker in the other languages.

## Method

The pipeline has three stages (§2).

**Stage 1, base model.** A multi-speaker FastSpeech 2 model, built in ESPnet2, is trained on about 119 h of Hindi, Marathi, Tamil and Telugu speech from IndicVoices-R and the story subset of IndicTTS (§3.1). The encoder and decoder each have 4 Conformer layers, 2 attention heads and d = 384. The model generates 160-bin mel spectrograms at 48 kHz, and HiFi-GAN V1 produces the waveform. The acoustic model has 71.4M parameters (§3.3, Table 3). All text is converted to the Common Label Set (CLS), a 78-phoneme inventory shared across Indo-Aryan and Dravidian languages. Kaldi-based forced alignment supplies duration targets (§2.1, §3.2). The paper adds two speaker-related components:

- **Dual-site speaker conditioning.** A 192-dimensional ECAPA-TDNN embedding, fine-tuned on IndicVoices-R Hindi speakers, is added twice through separate learned projections. One copy goes into the encoder output before the variance adapter, so it affects duration, pitch and energy. The other goes into the length-regulated features before the decoder, so it affects the spectrum (§2.1). During pretraining, the embeddings for each speaker are averaged into a single prototype (§3.3).
- **Cosine speaker-consistency loss.** A small head mean-pools the decoder activations and projects them to a predicted speaker embedding. A cosine-distance loss pulls this prediction toward the input embedding. The loss weight ramps up linearly over the first 10 epochs and is added to the standard FastSpeech 2 mel, duration, pitch and energy losses (§2.1, Eq. 6).

**Stage 2, synthetic data.** IN-F5 clones a 10-second reference of a male Hindi speaker (from PIB India). It reads a Hindi text corpus that covers all 78 CLS phonemes, producing about 2,400 utterances, roughly 2 h of audio, in about 50 minutes on one A6000 (§2.2). Four filters then clean the data (§2.2, Table 1):

- phoneme-level CER above 10%, measured with a data2vec-based Indian-language ASR model (removes 5.3%)
- pitch outliers (3.0%)
- utterances shorter than 2 s (1.1%)
- mean alignment log-likelihood more than two standard deviations below the corpus mean (1.7%)

This leaves 2,088 of 2,339 utterances (2.34 h).

**Stage 3, fine-tuning.** The base model is fine-tuned on the filtered synthetic corpus for 50 epochs on one A6000 (lr 10⁻⁴, batch 16). The goal is to adapt the speaker-conditioning layers while keeping the multilingual phoneme knowledge (§2.3, §3.3). Only Hindi synthetic data is used. The adapted voice reaches Marathi, Tamil and Telugu through the shared CLS inventory. In effect, the setup distils a large stochastic voice-cloning teacher into a deterministic non-autoregressive student for one speaker.

## Key Results

Three systems are compared: IN-F5 (zero-shot teacher), Base FS2 (the Stage 1 model without fine-tuning) and Ours (the fine-tuned model). The test sets are 50 Hindi sentences and 30 sentences each in Marathi, Tamil and Telugu (§4.1).

- **Intelligibility (Table 2).** Ours has the lowest WER in all four languages: 9.6% vs 11.8% for IN-F5 on Hindi, 10.8% vs 13.4% on Marathi, 12.1% vs 15.7% on Tamil and 11.6% vs 14.9% on Telugu. Relative to IN-F5, that is an 18.6% reduction on Hindi and about 19–23% on the other three languages. Base FS2 already beats IN-F5 on WER in every language (11.2–14.3%). Fine-tuning reduces WER by a further 14–16% relative.
- **Speaker similarity (Table 2).** IN-F5 has the highest SECS in every language (0.89–0.91). Ours reaches 0.88 (Hindi), 0.84 (Marathi), 0.87 (Tamil) and 0.87 (Telugu), up 6–8 points from Base FS2 (0.78–0.81). The text quotes 0.87–0.88 for Ours, but Table 2 lists 0.84 for Marathi. All SECS values are computed against the Hindi reference, including for the other languages. The authors attribute the remaining gap to the student being limited by how similar the synthetic corpus is to the reference.
- **Subjective (Table 4, 15 native listeners per language, 10 utterances per system).** Ours has the highest MOS in all four languages. It scores 4.14 vs 3.68 (IN-F5) and 3.72 (Base FS2) on Hindi, +0.46 over IN-F5 with p < 0.05. On the other languages it scores 3.82–3.96, which is 0.41–0.44 above IN-F5. On SMOS, IN-F5 is higher than Ours in every language: 4.12 vs 4.02 on Hindi (−0.10, p = 0.38) and 0.10–0.12 higher elsewhere. The authors call this difference comparable. Base FS2 has the lowest SMOS throughout (3.48–3.71).
- **Determinism (Table 2).** Each sentence is synthesized 10 times. Both FastSpeech 2 variants have a run-to-run σF0 and σsyl of 0.000, while IN-F5 averages 5.228 Hz and 0.1935 syl/s. This metric favours a deterministic model by construction. It measures repeatability, not prosodic quality.
- **Efficiency (Tables 2–3).** The acoustic-model comparison in Table 3 gives 0.25 s vs 13.3 s per utterance (53×) and 71.4M vs 337.1M parameters (4.7×). The mean inference times in Table 2 are 0.42–0.87 s for the FastSpeech 2 systems and 10.56–15.45 s for IN-F5, about 12–36× depending on the language. The training-cost comparison (16 h on one A6000 vs about 3 days on 32 H100) sets this paper's base-model training against IN-F5's own training. It excludes the teacher, which this pipeline still needs.

The comparison is fair in that all systems are scored on the same sentences against the same reference. However, the baselines are only the teacher and the student's own base model. No other non-autoregressive multi-speaker system and no other adaptation method is included.

## Novelty Assessment

The contribution is mainly engineering integration. Several established techniques are combined for one deployment case:

- distilling a large teacher into a fast student through teacher-generated data
- ASR-based filtering of synthetic speech
- a FastSpeech 2 student with explicit durations
- a shared CLS phone set for cross-lingual transfer

The two model changes are dual-site speaker injection and a cosine speaker-consistency loss. Both are small additions to multi-speaker FastSpeech 2, and the paper does not ablate either one. The conclusion lists a single-site vs dual-site comparison as future work. The useful finding is practical. Filtered output from a zero-shot cloning model can stand in for real target-speaker data, and the student trades a small loss in speaker similarity for lower WER, higher MOS, deterministic output and much faster inference.

## Field Significance

Low — The paper gives one confirmatory data point for distilling a slow zero-shot voice-cloning model into a compact explicit-duration TTS model for a single target voice, here in four Indian languages. Its evidence is narrow: one speaker, one teacher, and no ablation of the proposed conditioning components.

## Claims

- **supports:** Filtered synthetic speech from a zero-shot voice-cloning teacher can replace real target-speaker recordings when adapting a compact multi-speaker TTS model to a new voice from a seconds-long reference.
  > *Evidence:* The FastSpeech 2 model is fine-tuned only on 2,088 filtered IN-F5 utterances (2.34 h) cloned from a 10 s Hindi reference. SECS rises from 0.78–0.81 (Base FS2) to 0.84–0.88, and SMOS rises over Base FS2 in all four languages (e.g. 3.71 to 4.02 on Hindi). *(§2.2, §3.1, §4.1, Table 2, §4.2, Table 4)*
- **supports:** Explicit-duration non-autoregressive acoustic models can be more intelligible and rated more natural than zero-shot voice-cloning models with implicit alignment in low-resource languages.
  > *Evidence:* Even without fine-tuning, the forced-alignment-supervised Base FS2 has lower WER than the flow-matching IN-F5 in all four languages (e.g. 11.2% vs 11.8% Hindi, 14.3% vs 15.7% Tamil) and a MOS at or above it. The fine-tuned model has the lowest WER and highest MOS in every language. *(§4.1, Table 2, §4.2, Table 4)*
- **complicates:** A student TTS model distilled from teacher-generated data stays below the teacher on speaker similarity, because the student is limited by how close the synthetic corpus is to the reference voice.
  > *Evidence:* IN-F5 has higher SECS than the adapted model in every language (0.89–0.91 vs 0.84–0.88) and higher SMOS in every language (by 0.10–0.12; Hindi −0.10, p = 0.38). The authors attribute the gap to IN-F5 conditioning on the reference directly at inference. *(§4.1, Table 2, §4.2, Table 4)*
- **supports:** A phoneme inventory shared across languages lets a voice adapted in one language be synthesized in related languages without any target-speaker data in those languages.
  > *Evidence:* The voice is adapted only on Hindi synthetic speech. Through CLS phonemization, it reaches MOS 3.82–3.96 and SMOS 3.68–3.82 on Marathi, Tamil and Telugu, ahead of IN-F5 on MOS and behind it on SMOS. The base model had seen other speakers in those languages. *(§2.1, §2.3, §4.2, Table 4)*
- **complicates:** Run-to-run variability metrics for prosody reward deterministic synthesis by construction and do not measure the quality or appropriateness of prosody.
  > *Evidence:* Both FastSpeech 2 systems score exactly 0.000 on σF0 and σsyl over 10 repetitions because their output is deterministic. The stochastic IN-F5 averages 5.228 Hz and 0.1935 syl/s, and the paper presents this gap as an advantage. *(§4.1, Table 2)*

## Limitations and Open Questions

> [!warning]
> All results come from one target voice: a single male Hindi speaker cloned from one 10-second clip. The paper itself limits its claims to this speaker. Whether the pipeline generalizes to other speakers, female voices or other teachers is untested.

- The training data for the adapted voice comes entirely from IN-F5. The student therefore inherits the teacher's rendering of the speaker, and it still needs the large teacher to run once per new voice.
- Dual-site conditioning and the cosine consistency loss are not ablated. Their individual contributions are unknown, and the authors defer the single-site vs dual-site comparison to future work.
- Speaker similarity for Marathi, Tamil and Telugu is measured against the Hindi reference, both for SECS and in the listening test. No real recordings of the target speaker exist in those languages.
- The test sets are small (50 Hindi sentences, 30 per other language), and each listener rated 10 utterances per system. Significance is reported only for the Hindi MOS and SMOS differences.
- Only four languages are covered. The 53× speedup in Table 3 is an acoustic-model figure. The end-to-end mean inference times in Table 2 give a smaller ratio of about 12–36×.
- Code release is not mentioned. Audio samples are available on the project page.

## Wiki Connections

- [[speaker-adaptation|Speaker Adaptation]] — Adapts a multi-speaker model to a new voice from a 10-second reference by fine-tuning on filtered teacher-generated speech instead of real recordings.
- [[multilingual-tts|Multilingual TTS]] — Trains on four Indian languages with a shared CLS phone set and evaluates the adapted voice in all four, three of them cross-lingual.
- [[transformer-enc-dec-tts|Transformer Encoder-Decoder TTS]] — Uses a Conformer FastSpeech 2 student and shows its explicit durations give lower WER and deterministic output relative to a flow-matching teacher.
- [[subjective-evaluation|Subjective Evaluation]] — Reports MOS and SMOS from 15 native listeners per language, with cross-lingual similarity judged against a Hindi reference.
- [[2006.04558|FastSpeech 2]] — The non-autoregressive acoustic model the paper extends with dual-site speaker conditioning and a cosine consistency loss.
- [[2010.05646|HiFi-GAN]] — The V1 vocoder used, unchanged, for all FastSpeech 2 outputs.
- [[2005.08100|Conformer]] — Provides the 4-layer encoder and decoder blocks of the FastSpeech 2 model.
- [[2025.acl-long.313|F5-TTS]] — The flow-matching voice-cloning model that the IN-F5 teacher fine-tunes on Indian-language data.
- [[interspeech-2025-2031|Kinship in Speech]] — Prior work using a shared CLS phone set for zero-shot TTS in unseen Indian languages, which motivates the paper's cross-lingual transfer.
- [[interspeech-2017-1386|Montreal Forced Aligner]] — Cited for the Kaldi-based forced alignment that supplies phoneme durations for training.
