---
id: "interspeech-2026-2055"
title: "SALT: Selective Allophone-Level Tokenization for Korean Text-to-Speech Synthesis"
authors: ["Kwangsung Kim", "Cellik Adams", "EunKyoung Jo"]
organization: "CBS / Sogang University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [flow-matching]
conditioning: [text-conditioned]
training: [fine-tuning]
model_size: "not reported"
codec_used: "none (mel spectrogram with Vocos vocoder)"
datasets_train: ["KSS (12.75 h)", "KSS (1 h subset)"]
datasets_eval: ["KSS (50-sentence held-out test split)"]
metrics:
  - name: CER
    value: 3.30
    system: SALT-N (F5-TTS fine-tuned, 12.75 h)
    testset: KSS test (Table 4)
  - name: WER
    value: 11.24
    system: SALT-N (F5-TTS fine-tuned, 12.75 h)
    testset: KSS test (Table 4)
  - name: UTMOS
    value: 2.96
    system: SALT-N (F5-TTS fine-tuned, 12.75 h)
    testset: KSS test (Table 4)
  - name: SPK-SIM
    value: 0.80
    system: SALT-N (F5-TTS fine-tuned, 12.75 h)
    testset: KSS test (Table 4)
  - name: CER
    value: 4.74
    system: grapheme baseline (12.75 h)
    testset: KSS test (Table 4)
  - name: CER
    value: 3.74
    system: phoneme baseline (12.75 h)
    testset: KSS test (Table 4)
  - name: CER
    value: 6.03
    system: SALT-VCP (all tags, 12.75 h)
    testset: KSS test (Table 4)
  - name: CER
    value: 3.88
    system: ground-truth recordings
    testset: KSS test (Table 4)
  - name: MOS
    value: 3.10
    system: SALT-N (NMOS, ±0.12 95% CI)
    testset: KSS test, 15 utterances, 27 listeners (Table 5)
  - name: MOS
    value: 3.01
    system: SALT-VCP (NMOS, ±0.13 95% CI)
    testset: KSS test, 15 utterances, 27 listeners (Table 5)
  - name: MOS
    value: 2.62
    system: grapheme baseline (NMOS, ±0.11 95% CI)
    testset: KSS test, 15 utterances, 27 listeners (Table 5)
  - name: MOS
    value: 2.53
    system: phoneme baseline (NMOS, ±0.12 95% CI)
    testset: KSS test, 15 utterances, 27 listeners (Table 5)
  - name: MOS
    value: 4.25
    system: ground-truth recordings (NMOS, ±0.09 95% CI)
    testset: KSS test, 15 utterances, 27 listeners (Table 5)
  - name: CER
    value: 8.19
    system: SALT-N (1 h)
    testset: KSS test (Table 6)
  - name: WER
    value: 20.08
    system: SALT-N (1 h)
    testset: KSS test (Table 6)
  - name: CER
    value: 12.21
    system: grapheme baseline (1 h)
    testset: KSS test (Table 6)
  - name: CER
    value: 10.78
    system: phoneme baseline (1 h)
    testset: KSS test (Table 6)
  - name: CER
    value: 12.21
    system: SALT-VCP (1 h)
    testset: KSS test (Table 6)
code_available: false
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/kim26p_interspeech.html"
related_concepts: [fine-tuning, subjective-evaluation]
related_papers: ["2025.acl-long.313", "interspeech-2025-1344", "2306.00814", "2212.04356", "2204.02152", "2110.13900", "2412.10117", "2406.18009", "2406.04904", "2601.15621", "2407.05361", "icassp-2015-librispeech"]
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
> **Kwangsung Kim et al.** (CBS / Sogang University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/kim26p_interspeech.html) · Demo: ✗ · Code: ✗
>
> Adds rule-based allophone tags to Korean G2P phoneme input for TTS, and shows that tagging only nasal codas (SALT-N) lowers CER and raises listener naturalness when fine-tuning F5-TTS on a single-speaker corpus, while tagging every allophone rule makes results worse.

## Problem

Recent Korean TTS systems often feed raw jamo (graphemes) to the model and rely on it to learn pronunciation implicitly. Korean spelling is morphophonemic, so the written form often differs from the spoken form. With little Korean speech data, a model may not see enough contexts to learn these mappings. G2P conversion fixes the spelling mismatch, but a phoneme can still have several allophones, so phoneme input keeps some acoustic ambiguity. Korean ASR and pronunciation-assessment work has used allophone units. Adding every allophone, however, enlarges the vocabulary and creates rare tokens, which the authors argue (citing vocabulary-size work in machine translation) hurts learnability.

## Method

SALT (Selective Allophone-Level Tokenization) runs after text normalization (N2gk+) and G2P. It attaches tags to phoneme tokens to mark their allophonic context (§3.1):

- **Onset rules.** The `i` tag marks word-initial lax consonants, which are voiceless (V). The voiced intervocalic form is the untagged base token because it is more frequent. The `j` tag marks consonants palatalized (P) before /i/ or /j/-series vowels (Table 1).
- **Coda rules.** The `c` tag marks coda consonants: unreleased obstruents (O), unreleased nasals (N), and the lateral (L) (Table 2). It also separates coda ㅇ [ŋ], which has no sound value in onset position.

Applying all rules (SALT-VCP) can split one phoneme into up to three tokens and grows the unigram vocabulary to 56 (Table 3). The authors compare tag subsets on the training text with two distribution measures: the Gini coefficient of token frequencies (lower means more even) and Rényi efficiency. Rényi efficiency is the Rényi entropy at α = 2.5 divided by the maximum entropy log2|V|. This choice penalizes dominance by high-frequency tokens (§2.2). The main variant, SALT-N, tags only nasal codas (ㅁ, ㄴ, ㅇ). The paper states that nasal codas make up 72.5% of codas in Korean spontaneous speech, so splitting them breaks up the most frequent tokens while adding only three vocabulary items (43 versus 40 for phonemes) (§3.3).

The acoustic model is F5-TTS, a flow-matching non-autoregressive model with a DiT backbone, pretrained on English and Mandarin. It is adapted with the PEFT-TTS recipe (§4.1.2). The text embedding and the ConvNeXt V2 text encoder are fully fine-tuned so they can learn the new token inventory. The other modules use LoRA (prompt adapter rank 64, DiT LoRA rank 16). Training uses KSS audio at 24 kHz, AdamW at lr 1e-5 and 150K steps (33-36 hours per model on two A100 GPUs). Vocos converts the generated mel spectrograms to waveforms. Because F5-TTS overfits on small single-speaker data, each model's test checkpoint is the one with the lowest validation CER, checked every 10K steps. The paper does not report the parameter count of the adapted model.

## Key Results

Evaluation uses the 50-sentence KSS test split. CER and WER come from Whisper-large-v3 transcripts, naturalness from UTMOS, and speaker similarity (SIM) from WavLM embeddings. NMOS uses 27 native Korean listeners rating 15 utterances per system for five systems (§4.1.3).

**12.75 h training (Table 4).** SALT-N has the lowest CER of all rows, 3.30. Grapheme input gives 4.74 and phoneme input 3.74. The ground-truth recordings score 3.88 under the same Whisper transcription; the paper reports both numbers without comment. SALT-N's WER of 11.24 is the lowest among synthesized systems; the recordings score 10.44. Tagging everything hurts: SALT-VCP reaches a CER of 6.03, worse than the grapheme baseline. SALT-V (5.75), SALT-C (6.03), SALT-VC (5.89) and SALT-NL (5.32) are also worse than graphemes. Among synthesized systems, SALT-VCP has the highest UTMOS (3.00), with SALT-VN at 2.99 and SALT-N at 2.96. SIM stays between 0.80 and 0.82 for all synthesized systems.

**Listening test (Table 5).** NMOS is 3.10 ± 0.12 for SALT-N, 3.01 ± 0.13 for SALT-VCP, 2.62 ± 0.11 for graphemes, 2.53 ± 0.12 for phonemes and 4.25 ± 0.09 for the recordings. A repeated-measures ANOVA finds a significant system effect (F(4, 104) = 130.51, p < .001). Holm-Bonferroni post-hoc tests show SALT-N above both baselines (p < .05). The SALT-N versus SALT-VCP difference is not significant (p = 0.0523), and their confidence intervals overlap. The authors read the UTMOS/NMOS disagreement as listeners penalizing mispronunciations that UTMOS does not capture (§4.2).

**1 h training (Table 6, Figure 1).** Only SALT-N falls below 10% CER: 8.19 against 10.78 for phonemes and 12.21 for both graphemes and SALT-VCP. Its WER (20.08) is also the lowest among synthesized systems. In this setting, however, SALT-N has the lowest UTMOS (2.93; graphemes 3.03) and the lowest SIM (0.79; graphemes 0.82). The ground-truth UTMOS is listed as 3.17 in Table 6 and 3.23 in Table 4, while its CER, WER and SIM are the same in both tables; the paper does not explain the difference.

The distribution analysis matches the CER ranking only partly. SALT-NL has higher Rényi efficiency than SALT-N at all three n-gram orders (unigram 0.798 vs 0.790, Table 3), but its CER is 5.32 against SALT-N's 3.30 (Table 4). Rényi efficiency therefore does not explain why SALT-N works best.

All comparisons use the same backbone, recipe and checkpoint-selection rule, so the tokenization comparison is internally controlled. No other Korean TTS system serves as an external baseline.

## Novelty Assessment

The contribution is an input representation: hand-written phonological rules applied after a standard G2P, using allophone categories taken from earlier Korean ASR work. The acoustic model, adaptation recipe and vocoder all come from prior work and are unchanged. What is new for TTS is the systematic comparison of tag subsets under token-distribution measures. That comparison shows that the most detailed input (all allophone tags) performs worse than a selective one. The work is careful engineering for one language, not a structural advance.

## Field Significance

low — The paper gives a controlled, Korean-specific data point: front-end input granularity matters when a pretrained TTS model is adapted to a new language with little data. A selective allophone tag beats grapheme input, phoneme input and an exhaustive tag set. The effect is largest at 1 h of training data, and listeners confirm it. The evidence covers one speaker, one backbone and a 50-sentence test set, so it shows the trade-off without establishing how general it is.

## Claims

- **supports:** Explicit pronunciation information in the text input reduces intelligibility errors when a pretrained TTS model is adapted to a new language with limited data.
  > *Evidence:* Fine-tuning F5-TTS on 12.75 h of KSS, phoneme input lowers CER from 4.74 (graphemes) to 3.74, and nasal-coda allophone tags lower it to 3.30. With 1 h of data, only SALT-N stays below 10% CER (8.19 vs 12.21 for graphemes). *(§4.2, Table 4; §4.3, Table 6)*
- **complicates:** Finer phonetic detail in the input token inventory does not reliably improve TTS, because a larger vocabulary creates rare tokens that limited training data cannot cover.
  > *Evidence:* Tagging all five allophone phenomena (SALT-VCP, 56 unigram tokens) gives a CER of 6.03 at 12.75 h, worse than grapheme input (4.74). At 1 h it ties graphemes at 12.21, while the nasal-coda-only variant reaches 8.19. *(§3.2, Table 3; §4.2, Table 4; §4.3, Table 6)*
- **complicates:** Corpus-level token-distribution statistics do not reliably predict which input tokenization will give the best synthesis quality.
  > *Evidence:* SALT-NL has higher Rényi efficiency than SALT-N at the unigram, bigram and trigram levels (e.g. 0.798 vs 0.790), yet its CER is 5.32 against 3.30. SALT-C has the second-highest bigram efficiency (0.750) but a CER of 6.03. *(§3.2, Table 3; Table 4)*
- **supports:** Automatic naturalness predictors can rank TTS systems differently from human listeners when the systems differ mainly in pronunciation accuracy.
  > *Evidence:* SALT-VCP has a higher UTMOS than SALT-N (3.00 vs 2.96), but listeners give SALT-N the higher NMOS (3.10 vs 3.01). This difference is not significant (p = 0.0523), but SALT-N's lead over the grapheme and phoneme baselines is (p < .05). *(§4.2, Tables 4 and 5)*

## Limitations and Open Questions

> [!warning] Narrow experimental scope
> All results come from one Korean speaker (KSS), one backbone (F5-TTS with PEFT adaptation) and a 50-sentence test set. The authors name the single-speaker, small-scale setting as the main limitation and leave multi-speaker corpora and other languages to future work (§5).

- **ASR-based intelligibility ceiling.** SALT-N's CER (3.30) is lower than that of the ground-truth recordings (3.88) under Whisper-large-v3. On this test set, CER therefore partly reflects how well Whisper handles the audio, not only pronunciation correctness. The WER values are also inflated by flexible Korean spacing, as the paper notes (§4.2).
- **Checkpoint selection on CER.** Each system's test checkpoint has the lowest validation CER on a 50-sentence validation set. This favours the headline metric and can amplify small differences between tokenizations.
- **Hand-written rules.** The tag rules encode Standard Korean pronunciation and rely on an upstream G2P. The paper does not measure G2P or rule errors, and it does not test dialects or spontaneous speech.
- **Quality trade-off at 1 h.** At 1 h, SALT-N has the lowest UTMOS and SIM of the four systems. No listening test was run in this setting, so the naturalness cost of the CER gain is not known.
- **Partial explanation.** Rényi efficiency is the stated rationale, but it does not rank the variants by CER (SALT-NL scores higher yet performs worse). Why nasal-coda tagging in particular helps remains open.
- **Missing details.** The paper does not report model size or the speaker reference used at inference, and it releases no code or samples.

## Wiki Connections

- [[fine-tuning|Fine-Tuning]] — Every system adapts a pretrained English/Mandarin F5-TTS to Korean with a new token inventory, using full text-encoder updates plus LoRA, and compares input representations under that adaptation.
- [[subjective-evaluation|Subjective Evaluation]] — A 27-listener NMOS test with repeated-measures ANOVA and Holm-Bonferroni post-hoc tests ranks the systems differently from UTMOS.
- [[2025.acl-long.313|F5-TTS]] — The flow-matching backbone that is fine-tuned for every tokenization variant. The paper cites its observation that small single-speaker fine-tuning overfits.
- [[interspeech-2025-1344|PEFT-TTS]] — The parameter-efficient cross-lingual adaptation recipe (LoRA ranks, fully tuned text modules) used to adapt F5-TTS to Korean.
- [[2306.00814|Vocos]] — The vocoder that converts the generated mel spectrograms to waveforms.
- [[2212.04356|Whisper]] — Whisper-large-v3 produces the transcripts for CER and WER, and transcribes the ground-truth audio at a higher CER than SALT-N.
- [[2204.02152|UTMOS]] — The automatic naturalness predictor, which disagrees with NMOS on the SALT-N versus SALT-VCP ranking.
- [[2110.13900|WavLM]] — Provides the speaker embeddings for the SIM metric.
- [[interspeech-2026-0887|G2P Precision for Korean TTS]] — Not cited by this paper. It is a same-venue study of how Korean G2P precision affects TTS, and SALT builds on G2P output.
