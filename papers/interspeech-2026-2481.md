---
id: "interspeech-2026-2481"
title: "Deterministic Prompting for Speaker-Stable Low-Resource Greek TTS"
authors: ["Georgios Syllas", "Efthymios Georgiou", "Kosmas Kritsis", "Alexandros Potamianos"]
organization: "Athena Research Center / University of Bern / National Technical University of Athens"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS]
architecture: [autoregressive-LM]
conditioning: [text-conditioned, instruction-conditioned]
training: [fine-tuning]
model_size: "880M params (Parler-TTS multilingual; 500M-parameter decoder fully fine-tuned, ~25M LoRA parameters in the speaker stage)"
codec_used: "DAC (9 RVQ codebooks, frozen)"
datasets_train: ["CSS10 (Greek, ~4 h)", "Mozilla Common Voice Greek (filtered, ~15.5 h)", "Audiobook-1 (curated single-speaker Greek audiobook, ~3.5 h, not redistributable)"]
datasets_eval: ["Mozilla Common Voice Greek test (50 utterances)", "Audiobook-1 held-out (20 utterances)", "listening study, 29 native Greek listeners"]
metrics:
  - name: WER
    value: 10.7
    system: proposed (Det. + LoRA, single-speaker adapted)
    testset: Common Voice Greek test, 50 utterances, WhisperX v3 ASR (Table 3)
  - name: CER
    value: 3.7
    system: proposed (Det. + LoRA)
    testset: Common Voice Greek test, 50 utterances (Table 3)
  - name: WER
    value: 21.1
    system: LLM + LoRA (LLM-generated prompts, single-speaker adapted)
    testset: Common Voice Greek test, 50 utterances (Table 3)
  - name: WER
    value: 18.8
    system: Parler-TTS (Det.), multi-speaker full fine-tuning only
    testset: Common Voice Greek test, 50 utterances (Table 3)
  - name: WER
    value: 15.2
    system: Parler-TTS (LLM), multi-speaker full fine-tuning only
    testset: Common Voice Greek test, 50 utterances (Table 3)
  - name: WER
    value: 7.8
    system: ground-truth recordings (ASR floor)
    testset: Common Voice Greek test, 50 utterances (Table 3)
  - name: SPK-SIM
    value: 0.61
    system: proposed (Det. + LoRA, ECAPA-TDNN cosine, SIM-S)
    testset: Audiobook-1 held-out, 20 utterances (Table 3)
  - name: SPK-SIM
    value: 0.60
    system: LLM + LoRA (ECAPA-TDNN cosine, SIM-S)
    testset: Audiobook-1 held-out, 20 utterances (Table 3)
  - name: MCD
    value: 8.98
    system: proposed (Det. + LoRA)
    testset: Audiobook-1 held-out, 20 utterances (Table 3)
  - name: MCD
    value: 8.37
    system: LLM + LoRA
    testset: Audiobook-1 held-out, 20 utterances (Table 3)
  - name: MOS
    value: 3.68
    system: proposed (Det. + LoRA, MOS-N naturalness, ±0.90 std)
    testset: listening study, n = 25 listeners (Table 4)
  - name: MOS
    value: 4.00
    system: proposed (Det. + LoRA, MOS-I intelligibility, ±1.09 std)
    testset: listening study, n = 25 listeners (Table 4)
  - name: MOS
    value: 4.24
    system: proposed (Det. + LoRA, MOS-C voice consistency, ±0.78 std)
    testset: paired-utterance consistency task, n = 27 listeners (Table 4)
  - name: MOS
    value: 3.56
    system: LLM + LoRA (MOS-C voice consistency, ±1.19 std)
    testset: paired-utterance consistency task, n = 27 listeners (Table 4)
  - name: MOS
    value: 3.76
    system: Parler-TTS (Det.), multi-speaker (MOS-N, ±1.14 std)
    testset: listening study, n = 25 listeners (Table 4)
  - name: MOS
    value: 4.11
    system: Parler-TTS (Det.), multi-speaker (MOS-I, ±1.07 std)
    testset: listening study, n = 25 listeners (Table 4)
  - name: MOS
    value: 4.36
    system: ground-truth recordings (MOS-I, ±0.94 std)
    testset: listening study, n = 25 listeners (Table 4)
  - name: MOS
    value: 4.30
    system: human reference pairs (MOS-C, ±0.79 std)
    testset: paired-utterance consistency task, n = 27 listeners (Table 4)
code_available: true
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/syllas26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2609.10022"
related_concepts: [fine-tuning, autoregressive-codec-tts, instruction-conditioned-tts, speaker-adaptation, subjective-evaluation]
related_papers: ["2402.01912", "2106.06103", "2306.06546", "2411.09943", "2005.07143", "2106.04624", "2301.02111", "1703.10135", "1712.05884", "1905.09263", "2006.04558", "2105.06337", "2010.05646"]
field_significance:
  level: "low"
  type: [engineering-integration]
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
> **Georgios Syllas et al.** (Athena Research Center / University of Bern / National Technical University of Athens) · [→ Paper](https://www.isca-archive.org/interspeech_2026/syllas26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2609.10022) · Demo: ? · Code: ✓
>
> Adapts the multilingual Parler-TTS model to Modern Greek from about 23 h of curated data, and finds that swapping LLM-generated style descriptions for fixed, binned deterministic descriptions, followed by a speaker-specific LoRA stage on 3.5 h of one speaker, yields stable voice identity and WER 10.7% against a 7.8% ASR floor on human speech.

## Problem

Modern Greek lacks the large, clean single-speaker corpora that near-human neural TTS relies on. CSS10 offers about 4 h of clean single-speaker speech, while Common Voice is larger but split across many speakers contributing a few minutes each, with transcription and channel noise. Fine-tuning on such fragmented multi-speaker data drifts toward a diffuse, speaker-averaged voice. The authors also report that a Greek VITS checkpoint fine-tuned on various mixtures of these data produced monotonic prosody, timbre inconsistency and artifacts, below the quality needed for formal evaluation (§3.1). The question is how to get a stable, intelligible single-speaker Greek voice from a few hours of usable data.

## Method

**Data curation.** Public data are CSS10 (~4 h, female) and Greek Common Voice, filtered from ~32 h over 412 speakers to ~17.5 h over 174 speakers by community validation and manual inspection, then trimmed to ~15.5 h for training (§2, Table 1). Two male single-speaker audiobook corpora are built from privately licensed recordings: sources are selected for clean single-speaker material, then WhisperX performs forced alignment and segmentation, and segments are filtered by transcription confidence and SNR and restricted to about 1.5 to 10 s. Audiobook-1 (~3.5 h) is additionally hand-corrected and reserved for the speaker stage. Audiobook-2 (~7.5 h, automatically filtered only) was dropped because residual ASR errors increased hallucinated syllables. Voice-conversion augmentation with Seed-VC (converting Common Voice into the CSS10 voice) was tried and abandoned because of conversion artifacts. The recordings cannot be redistributed; the data-preparation scripts are released.

**Backbone.** Parler-TTS Mini Multilingual (880M parameters) generates residual vector quantization (RVQ) tokens of the DAC codec autoregressively over nine codebook levels with a delay-pattern interleaving. A Transformer decoder (~500M parameters) is conditioned on the transcript and, through cross-attention, on a natural-language style description encoded by a frozen Flan-T5 encoder; a frozen DAC decoder produces the waveform (§3.2). The authors chose the multilingual checkpoint because its pretraining includes Spanish, which they treat as a favourable (not guaranteed) transfer prior for Greek.

**Stage 1: full fine-tuning.** The full 500M-parameter decoder is fine-tuned first on Common Voice alone (~15.5 h) and then on the pooled ~23 h (Common Voice + CSS10 + Audiobook-1) for 50 epochs, AdamW, learning rate 1e-4. Extended training improved prosody and naturalness but brought occasional hallucinated syllables and timbre drift across utterances.

**Deterministic prompts.** The standard Parler-TTS recipe turns extracted acoustic attributes (speaking rate, pitch statistics, SNR, C50 reverberation) into style descriptions via an LLM, which varies wording from sample to sample. The authors instead quantize each attribute into five quantile bins over the training set and concatenate the bin labels in a fixed order (e.g. "male, slightly low pitch, moderate speed, very clear, very close-sounding"). At inference a single canonical description built from the median-bin labels is used for every utterance. The authors report that this alone reduced hallucinated or repeated syllables but did not remove speaker drift.

**Stage 2: speaker LoRA.** LoRA adapters (rank 16, alpha 32, dropout 0.05) on all attention projections of the decoder, about 25M trainable parameters (~5% of the decoder), are trained for 2 epochs on the 3.5 h Audiobook-1 corpus. The authors motivate the low-rank constraint as an implicit regularizer that anchors one voice without overwriting the multilingual priors. Table 2 compares compute: full fine-tuning used an A100 40 GB for about 20 h, LoRA a T4 16 GB for about 2 h. Checkpoints are selected by validation loss on a held-out 10% split; inference uses greedy decoding.

## Key Results

Four Parler-TTS configurations are evaluated against ground-truth recordings: LLM or deterministic prompts, each with multi-speaker full fine-tuning only (MS) or followed by the single-speaker LoRA stage (SS). The VITS baseline is not part of the formal evaluation.

**Objective metrics (Table 3).** WER and CER use WhisperX v3 on 50 held-out Common Voice test utterances; MCD and SIM-S (ECAPA-TDNN cosine via SpeechBrain) use 20 held-out Audiobook-1 utterances and are reported only for the LoRA systems.

| System | Spk. | WER | CER | MCD | SIM-S |
|---|---|---|---|---|---|
| Ground truth | Ref. | 7.8% | 2.3% | – | – |
| Parler-TTS (LLM) | MS | 15.2% | 6.2% | – | – |
| Parler-TTS (Det.) | MS | 18.8% | 8.0% | – | – |
| LLM + LoRA | SS | 21.1% | 7.6% | 8.37 | 0.60 |
| Det. + LoRA | SS | 10.7% | 3.7% | 8.98 | 0.61 |

Prompt type interacts with the LoRA stage: without LoRA, LLM prompts give lower WER than deterministic prompts (15.2% vs. 18.8%); with LoRA, the ordering reverses (10.7% vs. 21.1%). Det. + LoRA has the lowest WER and CER of the four synthetic systems, 2.9 percentage points above the ASR WER on the human recordings (10.7% vs. 7.8%, which the paper calls the ASR floor). It does not improve MCD (8.98 vs. 8.37 for LLM + LoRA), and SIM-S is about 0.60 for both LoRA systems, which the authors read as limited target-speaker matching. Manual inspection of high-WER outputs finds lexical-stress errors, hallucinated syllables and punctuation-prosody mismatch; LoRA sharply reduces the last two while stress errors persist at a low rate (§5.1).

**Listening study (Table 4, §4.2, §5.2).** 29 native Greek listeners (14 non-expert, 15 expert by self-reported AI/ML familiarity) took part; MOS-N and MOS-I are reported over the 25 who completed all ratings (3 clips per system, 5 systems including ground truth), and MOS-C over the 27 who completed the paired consistency task (two utterances from the same system, rated for vocal similarity; only the two LoRA systems and a human reference pair condition).

| System | Spk. | MOS-N | MOS-I | MOS-C |
|---|---|---|---|---|
| Ground truth | Ref. | 3.47 ± 1.26 | 4.36 ± 0.94 | 4.30 ± 0.79 |
| Parler-TTS (Det.) | MS | 3.76 ± 1.14 | 4.11 ± 1.07 | – |
| Parler-TTS (LLM) | MS | 3.49 ± 1.18 | 3.83 ± 1.29 | – |
| LLM + LoRA | SS | 3.60 ± 1.24 | 3.92 ± 1.27 | 3.56 ± 1.19 |
| Det. + LoRA | SS | 3.68 ± 0.90 | 4.00 ± 1.09 | 4.24 ± 0.78 |

The MS deterministic system has the highest synthetic MOS-N (3.76) and MOS-I (4.11). All synthetic systems have higher mean MOS-N than the ground-truth clips (3.47), which the authors attribute to the variable recording conditions of the Common Voice references, not to better-than-human synthesis. Det. + LoRA reaches MOS-C 4.24 against 4.30 for human pairs, while LLM + LoRA scores 3.56. The statistics are deliberately cautious: Friedman tests find no naturalness differences (χ² = 3.83, p = 0.43); the intelligibility omnibus is significant (χ² = 10.26, p = 0.036), but the only Holm-significant pair is the MS LLM system rated below human recordings (p_adj = 0.025, r = −0.735); the MOS-C omnibus is not significant (χ² = 3.30, p = 0.19), with both comparisons against LLM + LoRA marginal (p_adj = 0.076). An exploratory split (12 non-experts, 13 experts among the 25) finds an intelligibility omnibus difference only among experts (χ² = 10.76, p = 0.029), treated as descriptive (Figure 1).

## Novelty Assessment

The contribution is a practical recipe rather than a new model. The backbone (Parler-TTS), the alignment tool (WhisperX), and the adapter method (LoRA) are all used as published. The one design change is the style-description input: fixed, binned attribute labels and a single canonical inference description in place of the LLM paraphrases of the standard Parler-TTS annotation pipeline. That change and its interaction with speaker LoRA are the most transferable findings, but the evidence is narrow (one language, one target speaker, 20 to 50 test utterances, 25 to 27 listeners) and the subjective differences between synthetic systems are mostly not significant. The paper does not isolate why LLM prompts cause drift; the authors list wording variation, semantic mismatch, training-distribution mismatch and prompt-generation quality as candidate causes left for future work. The curated audiobook corpora cannot be redistributed, so the data contribution is the released pipeline scripts, not the data.

## Field Significance

low — Provides a documented low-resource adaptation case for a description-conditioned codec TTS model in Modern Greek, with a reproducible curation pipeline, released code and weights, and a carefully hedged listening study. Its most reusable observation is a cautionary one about natural-language conditioning: stochastic LLM-paraphrased style descriptions can undermine voice stability once a model is specialized to one speaker, while a fixed description does not. The evidence for this comes from a single language and speaker, and the authors do not establish its cause.

## Claims

- **complicates:** Stochastically paraphrased natural-language style descriptions, used as conditioning for description-driven TTS, can destabilize speaker identity and intelligibility when the model is adapted to a single speaker, whereas fixed, discretized descriptions keep the voice stable.
  > *Evidence:* With the speaker LoRA stage, LLM-generated prompts give WER 21.1% and MOS-C 3.56, against WER 10.7% and MOS-C 4.24 with deterministic binned prompts and a single canonical inference prompt; the MOS-C comparisons against LLM + LoRA are marginal after Holm correction (p_adj = 0.076). *(§3.2, §5.1, §5.2, Table 3, Table 4)*
- **refines:** The benefit of a conditioning-design choice in TTS can depend on the adaptation stage: a choice that is worse before speaker specialization can become better after it.
  > *Evidence:* Without LoRA, LLM prompts give lower WER than deterministic prompts (15.2% vs. 18.8%); after LoRA the ordering reverses (21.1% vs. 10.7%). *(§5.1, Table 3)*
- **supports:** Parameter-efficient adapter training on a few hours of a single speaker can counteract the speaker-averaged voice produced by fine-tuning a pretrained multilingual TTS model on fragmented multi-speaker data in a new language.
  > *Evidence:* LoRA on ~5% of the 500M-parameter decoder, trained 2 epochs on 3.5 h of one speaker (about 2 h on a T4 versus about 20 h on an A100 for full fine-tuning), gives MOS-C 4.24 versus 4.30 for human reference pairs, and sharply reduces hallucinated syllables and punctuation-prosody mismatch. *(§3.2, §5.1, Table 2, Table 4)*
- **complicates:** In low-resource TTS data curation, transcription accuracy can matter more than additional automatically aligned hours.
  > *Evidence:* An automatically filtered 7.5 h audiobook corpus was excluded because residual ASR errors propagated into training and increased hallucinated syllables; only the hand-corrected 3.5 h corpus was kept. This is a development observation, not a reported controlled comparison. *(§2)*
- **complicates:** Mean MOS differences between TTS systems from small listening panels, and comparisons against crowd-sourced ground truth, can be misleading without significance testing and attention to reference recording quality.
  > *Evidence:* All synthetic systems have higher mean MOS-N than the Common Voice ground truth (3.47), attributed to its variable recording conditions, and a Friedman test finds no naturalness differences across systems (p = 0.43) with n = 25 listeners. *(§5.2, Table 4)*

## Limitations and Open Questions

> [!warning] Single language, single target speaker, small test sets
> All results are for Modern Greek, with one male read-speech audiobook speaker for the speaker stage. Objective metrics use 50 (WER/CER) and 20 (MCD/SIM-S) utterances, and most differences between synthetic systems in the listening study are not significant after Holm correction, so the prompt-type effect rests mainly on WER and a marginal MOS-C result.

- The drift attributed to LLM-generated prompts is first reported as an observation from early development; the formal evidence is the LLM + LoRA versus Det. + LoRA comparison, and the cause is not decomposed (§1, §6).
- Absolute speaker similarity is modest (SIM-S about 0.60) and the best-WER system has the worse MCD, so target-speaker matching and spectral fidelity remain limited; the subjective speaker evaluation therefore measures intra-system consistency (MOS-C), not similarity to the target speaker (§5.1).
- The deterministic and LLM prompt conditions are evaluated with different prompt distributions at both training and inference, so training-time and inference-time effects of the prompt are confounded.
- Lexical-stress errors persist across all configurations, and ASR-based WER may misestimate perceptual errors for morphologically complex Greek (§5.1, §6).
- The curated audiobook data are privately licensed and cannot be redistributed; only the preparation scripts are public (§2).
- The VITS baseline is reported only qualitatively, so the gain from the multilingual foundation model over a Greek-only model is not quantified (§3.1).
- Non-significant differences from human recordings are, as the authors note, not evidence of equivalence without a non-inferiority margin (§6).

## Wiki Connections

- [[fine-tuning|Fine-Tuning]] — Two-stage adaptation of a pretrained multilingual TTS model to a new language: full decoder fine-tuning on ~23 h, then LoRA on 3.5 h of one speaker, with a compute comparison of the two.
- [[autoregressive-codec-tts|Autoregressive Codec TTS]] — The adapted backbone autoregressively predicts DAC RVQ tokens over nine codebooks with delay-pattern interleaving.
- [[instruction-conditioned-tts|Instruction-Conditioned TTS]] — Studies the natural-language style description itself, replacing LLM-paraphrased descriptions with fixed binned attribute labels and a single canonical inference description.
- [[speaker-adaptation|Speaker Adaptation]] — A speaker-specific LoRA stage on 3.5 h anchors one voice and raises voice-consistency MOS close to human reference pairs.
- [[subjective-evaluation|Subjective Evaluation]] — Separate naturalness, intelligibility and paired voice-consistency tasks with 25 to 27 native listeners, analysed with Friedman and Holm-corrected Wilcoxon tests and an expert/non-expert split.
- [[2402.01912|Parler-TTS (Natural Language Guidance of High-Fidelity TTS)]] — The description-conditioned model and synthetic-annotation pipeline that this paper fine-tunes, replacing its LLM-generated descriptions with deterministic ones.
- [[2106.06103|VITS]] — A pretrained Greek VITS checkpoint is the low-resource baseline, dropped before formal evaluation because of monotonic prosody, timbre inconsistency and artifacts.
- [[2306.06546|DAC (Improved RVQGAN)]] — The frozen audio codec whose RVQ tokens Parler-TTS predicts and whose decoder reconstructs the waveform.
- [[2411.09943|Seed-VC]] — Used to convert Common Voice speech into the CSS10 voice as data augmentation; abandoned because conversion artifacts degraded quality.
- [[2005.07143|ECAPA-TDNN]] — Speaker embedding model behind the SIM-S speaker-similarity metric.
- [[2106.04624|SpeechBrain]] — Toolkit used to extract the ECAPA-TDNN embeddings for SIM-S.
- [[2301.02111|VALL-E]] — Cited as an instance of the codec language-model framing of TTS that Parler-TTS also follows.
</content>
</invoke>
