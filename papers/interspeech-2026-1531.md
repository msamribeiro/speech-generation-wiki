---
id: "interspeech-2026-1531"
title: "Decoupling Search and Evaluation: Efficient Beam Decoding for Language Model-Based Text-to-Speech Synthesis"
authors: ["Chenlin Liu", "Jie Gao", "Wei Zhou", "Guangyan Zhang", "Minghui Fang", "Jiqing Han"]
organization: "Harbin Institute of Technology / Tsinghua University / Zhejiang University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [autoregressive-LM, flow-matching, hybrid]
conditioning: [text-conditioned, zero-shot, prompt-conditioned, multilingual]
training: [distillation]
model_size: "CosyVoice 2-0.5B teacher; student LMs with 1 or 2 hidden layers (parameter count not reported)"
codec_used: "CosyVoice 2 speech tokens (token rate not reported)"
datasets_train: ["LibriTTS", "WenetSpeech4TTS (premium subset)"]
datasets_eval: ["SeedTTS-Eval test-en", "SeedTTS-Eval test-zh", "SeedTTS-Eval test-hard"]
metrics:
  - name: WER
    value: 1.83
    system: "SaVE-Beam-2h (CosyVoice 2)"
    testset: "SeedTTS-Eval test-en (Table 2)"
  - name: WER
    value: 3.69
    system: "CosyVoice 2 sampling baseline"
    testset: "SeedTTS-Eval test-en (Table 2)"
  - name: WER
    value: 5.51
    system: "TRAD-BS on CosyVoice 2"
    testset: "SeedTTS-Eval test-en (Table 2)"
  - name: CER
    value: 0.84
    system: "SaVE-Beam-2h (CosyVoice 2)"
    testset: "SeedTTS-Eval test-zh (Table 2)"
  - name: CER
    value: 1.26
    system: "CosyVoice 2 sampling baseline"
    testset: "SeedTTS-Eval test-zh (Table 2)"
  - name: CER
    value: 0.91
    system: "TRAD-BS on CosyVoice 2"
    testset: "SeedTTS-Eval test-zh (Table 2)"
  - name: CER
    value: 7.57
    system: "SaVE-Beam-2h (CosyVoice 2)"
    testset: "SeedTTS-Eval test-hard (Table 2)"
  - name: CER
    value: 7.32
    system: "SaVE-Beam-1h (CosyVoice 2)"
    testset: "SeedTTS-Eval test-hard (Table 2)"
  - name: CER
    value: 7.86
    system: "CosyVoice 2 sampling baseline"
    testset: "SeedTTS-Eval test-hard (Table 2)"
  - name: CER
    value: 8.54
    system: "TRAD-BS on CosyVoice 2"
    testset: "SeedTTS-Eval test-hard (Table 2)"
  - name: SPK-SIM
    value: 0.82
    system: "SaVE-Beam-2h (CosyVoice 2)"
    testset: "SeedTTS-Eval test-en (Table 2)"
  - name: SPK-SIM
    value: 0.84
    system: "SaVE-Beam-2h (CosyVoice 2)"
    testset: "SeedTTS-Eval test-zh (Table 2)"
  - name: MOS
    value: 4.28
    system: "SaVE-Beam-2h (CosyVoice 2)"
    testset: "SeedTTS-Eval test-en (Table 2)"
  - name: MOS
    value: 3.92
    system: "CosyVoice 2 sampling baseline"
    testset: "SeedTTS-Eval test-en (Table 2)"
  - name: MOS
    value: 4.03
    system: "SaVE-Beam-2h (CosyVoice 2)"
    testset: "SeedTTS-Eval test-zh (Table 2)"
  - name: MOS
    value: 3.89
    system: "CosyVoice 2 sampling baseline"
    testset: "SeedTTS-Eval test-zh (Table 2)"
  - name: MOS
    value: 3.84
    system: "SaVE-Beam-2h (CosyVoice 2)"
    testset: "SeedTTS-Eval test-hard (Table 2)"
  - name: MOS
    value: 3.88
    system: "CosyVoice 2 sampling baseline"
    testset: "SeedTTS-Eval test-hard (Table 2)"
  - name: RTF
    value: 1.19
    system: "SaVE-Beam-2h (CosyVoice 2), RTX 3090"
    testset: "SeedTTS-Eval test-zh (Table 3)"
  - name: RTF
    value: 4.95
    system: "TRAD-BS on CosyVoice 2, RTX 3090"
    testset: "SeedTTS-Eval test-zh (Table 3)"
code_available: false
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/liu26l_interspeech.html"
related_concepts: [autoregressive-codec-tts, zero-shot-tts, multilingual-tts, subjective-evaluation]
related_papers: ["2412.10117", "2407.05407", "2406.02430", "1904.02882", "2212.04356", "2206.08317", "2303.00332", "2508.15442", "2025.acl-long.1498", "2301.02111", "2406.07855", "2406.05370", "2403.16973", "2406.04904", "2401.07333"]
field_significance:
  level: "moderate"
  type: [architectural-novelty]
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
> **Chenlin Liu et al.** (Harbin Institute of Technology / Tsinghua University / Zhejiang University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/liu26l_interspeech.html) · Demo: ✗ · Code: ✗
>
> SaVE-Beam makes beam search affordable for an autoregressive speech-token TTS model by handing hypothesis expansion to a distilled 1-2 layer student LM and keeping the full LM only for scoring and selection, with hard repetition masking to stop the silence and noise loops that maximization-based decoding otherwise falls into.

## Problem

LM-based TTS systems such as [[2412.10117|CosyVoice 2]] usually decode with conservative top-k or nucleus sampling, which keeps catastrophic failures rare but stays non-deterministic and still produces occasional tail-sample errors. Beam search is the obvious maximization-based alternative, but on speech tokens it runs into two problems. First, speech token sequences are long, highly autocorrelated and contain many low-energy segments (pauses, breaths, background noise), so greedy likelihood maximization drifts into "temporal collapse": prolonged silence or repeated noise tokens. Soft repetition penalties, as used in the prior beam-search TTS method TRAD-BS (Tu et al., ICASSP 2025), do not reliably prevent this. Second, beam search multiplies the autoregressive cost by the beam width. Reimplementing TRAD-BS on CosyVoice 2 (beam size 5) on SeedTTS-Eval test-zh, the authors measure a 4.86x slowdown of LM decoding and an end-to-end real-time factor of 4.95 against 1.14 for sampling, with 98% of decoding time spent in the search (expansion) stage and 2% in evaluation (§2.3, Table 1).

## Method

SaVE-Beam (Search-and-eValuatE beam decoding) builds on the observation that search dominates beam-search cost: it delegates search to a small model and keeps evaluation with the original LM, so the decoding objective (cumulative teacher log-probability) is unchanged (§2.4).

**Student model.** A compact student LM with 1 or 2 hidden layers is distilled from the CosyVoice 2-0.5B LM. Since beam construction depends on relative token ranking rather than calibrated probabilities, training uses temperature-scaled knowledge distillation (τ = 2, with the standard τ² gradient rescaling) to preserve the ordering of high-probability tokens. Following the "training-time test" idea of EAGLE-3, the student is trained on its own recursive predictions so that it sees its rollout errors during training (§2.4.1). Distillation uses LibriTTS and the WenetSpeech4TTS premium subset on 8 H800 GPUs (§3.1, §3.2).

**Chunk-wise beam expansion.** To limit error accumulation from the weaker student, search and evaluation alternate in short chunks of L = 5 tokens (§2.4.2):

- *Search.* The student expands a beam tree (width B = 8) for L steps. A hard repetition constraint masks every token seen in the last w = 10 positions (probability set to zero, mass renormalized) instead of a soft penalty, and dynamic pruning keeps only the top N = 100 nodes by cumulative score.
- *Evaluation.* The teacher LM scores the whole candidate tree in one tree-structured decoding pass. An LM filter discards branches whose token is outside the teacher's top K = 5, and a deterministic speculative-style acceptance check accepts a student token if min(1, p_T / p_S) ≥ α = 0.5. The path with the longest accepted prefix is chosen, ties broken by teacher log-probability. At the first rejected position, the teacher emits one fallback token by argmax under a hard repetition mask with window w = 15, and the next chunk starts.

The authors distinguish this from speculative decoding: the goal is to make beam search cheaper while keeping its maximization objective, not to maximize draft acceptance. The speech-token-to-waveform stage of CosyVoice 2 is used unchanged; the paper does not alter it.

![Figure 1: Decoding pipeline of SaVE-Beam.](assets/interspeech-2026-1531/figure-2.png)

## Key Results

All systems use CosyVoice 2 and are evaluated on SeedTTS-Eval (§3.1). Intelligibility is measured with Whisper-large-v3 (English WER) and Paraformer-zh (Mandarin CER), speaker similarity (SS) with CAM++, and naturalness by MOS from 13 Mandarin and 12 English native raters, 40 utterances per method (§3.3.1). The baseline is CosyVoice 2's own sampling-based decoding.

**Against sampling (Table 2).** SaVE-Beam-2h lowers test-en WER from 3.69 to 1.83 (about 50% relative) and test-zh CER from 1.26 to 0.84 (about 33%). MOS rises from 3.92 to 4.28 on test-en and from 3.89 to 4.03 on test-zh, though the 95% confidence intervals (±0.10 to ±0.16) overlap on test-zh. Gains on test-hard are small: CER goes from 7.86 to 7.57 (2h) or 7.32 (1h), and MOS does not improve (3.88 baseline, 3.84 for 2h, 3.86 for 1h). SS is unchanged on test-en and test-zh (0.82 vs 0.81 and 0.84 vs 0.84) and slightly lower on test-hard (0.80 vs 0.82). LM decoding speed stays near the baseline: speed ratios of 0.83-0.84 on test-en, 0.94 on test-zh, and 0.97-1.02 on test-hard.

**Against TRAD-BS (Table 2).** Full beam search with TRAD-BS runs at 4.93-5.63 tokens/s against 21.85-25.69 for SaVE-Beam. The authors report a 3.9x to 5.1x speedup. Taking the TPS cells directly, SaVE-Beam-2h is 3.9x faster on test-en (22.21 vs 5.63), 4.6x on test-zh (23.92 vs 5.22) and 5.2x on test-hard (25.69 vs 4.93); the 1h variant gives 3.9x, 4.6x and 4.9x. SaVE-Beam-2h also has lower error than TRAD-BS on all three sets (1.83 vs 5.51 WER on test-en, where TRAD-BS is worse than sampling; 0.84 vs 0.91 CER on test-zh; 7.57 vs 8.54 CER on test-hard). MOS is close to TRAD-BS on test-en (4.28 vs 4.25) and test-zh (4.03 vs 3.95), and higher on test-hard (3.84 vs 3.70). The comparison is not at matched beam width: TRAD-BS uses B = 5 and SaVE-Beam B = 8, and the authors attribute part of the quality gain to the larger beam that the speedup allows (§3.3.2).

**Cost profile (Table 3, test-zh).** The search share of LM time drops from 98% (TRAD-BS) to 71% (1h) and 74% (2h). End-to-end RTF on an RTX 3090 is 1.18 (1h) and 1.19 (2h), against 1.14 for sampling and 4.95 for TRAD-BS; all systems are above 1 on this GPU. The 1h student needs more decoding steps (173,577 vs 148,442) because its candidates are rejected more often, so it is not faster than the 2h student despite its smaller size (§3.3.3).

**Ablations (Table 4).** Replacing TRAD-BS's soft penalties with the hard repetition constraint (TRAD-BS-HRC) brings test-en WER from 5.51 to 1.90, consistent with the authors' finding that the test-en failures are temporal collapse, but does not help on test-hard (8.86 vs 8.54 CER). No numbers are reported for SaVE-Beam-2h without the hard repetition constraint (the row contains only dashes); the text states that degeneration "frequently occurs" with soft penalties. Removing dynamic pruning gives slightly lower error (1.79 WER on test-en, 7.17 CER on test-hard) at lower speed (20.84 and 19.56 tokens/s), so pruning trades a small amount of accuracy for speed (§3.3.4).

**Bad-case analysis (§3.3.4).** The authors attribute TRAD-BS's test-hard degradation to LM hallucination on hard sentences that beam search, by favouring locally optimal hypotheses, can amplify. They conjecture that the weaker student adds controlled stochasticity that helps SaVE-Beam escape such local optima, citing the no-pruning result as supporting evidence; this explanation is not tested further.

## Novelty Assessment

The new element is an inference procedure: beam search in which a distilled draft model builds chunk-level beam trees and the full LM only verifies and selects them, with acceptance and fallback rules borrowed from speculative decoding and a hard (masking) repetition constraint replacing soft penalties. Each ingredient has precedent (knowledge distillation, EAGLE-3-style training-time test, tree verification, speculative acceptance, repetition handling in TRAD-BS), and the combination is specific to making maximization-based decoding cheap for speech-token LMs. The profiling result that search takes 98% of beam-search time is a simple but useful diagnosis that motivates the design. The validation is narrow: one backbone (CosyVoice 2), one prior beam-search baseline, and no comparison with sampling at other temperatures or with existing speculative-decoding TTS methods (the authors note there is no open-source implementation directly comparable).

## Field Significance

moderate — The paper shows that beam search on an autoregressive speech-token TTS model can be run at roughly the cost of sampling (RTF 1.19 vs 1.14 on test-zh) while roughly halving English WER, which makes maximization-based decoding a realistic option rather than a 4-5x slower one. It also gives a concrete diagnosis of where beam-search cost goes and evidence that hard repetition masking, not soft penalties, is what keeps beam decoding from collapsing into silence or noise loops. The evidence comes from one backbone, and the benefit is small on the hardest test set.

## Claims

- **supports:** Beam-search decoding of autoregressive speech-token TTS models spends almost all of its cost on hypothesis expansion rather than on sequence scoring, so expansion can be delegated to a much smaller model without changing the scoring objective.
  > *Evidence:* TRAD-BS on CosyVoice 2 spends 98% of LM decoding time in search and 2% in evaluation, with RTF 4.95 vs 1.14 for sampling; with a 1-2 layer distilled student doing the search and the full LM scoring chunks, the search share falls to 71-74% and RTF to 1.18-1.19 on test-zh. *(§2.3, Table 1; §3.3.3, Table 3)*
- **supports:** Maximization-based decoding can reduce intelligibility errors of LM-based TTS relative to conservative sampling at similar decoding speed, when degeneration is controlled.
  > *Evidence:* SaVE-Beam-2h lowers test-en WER from 3.69 to 1.83 and test-zh CER from 1.26 to 0.84 against CosyVoice 2 sampling, with LM decoding speed ratios of 0.84 and 0.94 of the baseline and MOS up from 3.92 to 4.28 (en) and 3.89 to 4.03 (zh). *(§3.3.2, Table 2)*
- **refines:** Under beam search on speech tokens, hard masking of recently generated tokens prevents temporal collapse (prolonged silence or noise loops) more reliably than soft repetition penalties.
  > *Evidence:* Replacing TRAD-BS's soft temporal and beam-wise penalties with a hard window-10 mask cuts test-en WER from 5.51 to 1.90, where the authors observe collapse failures; with soft penalties instead of the hard mask, SaVE-Beam degenerates frequently (no numbers reported for that row). *(§3.3.4, Table 4)*
- **complicates:** Beam search does not reliably fix hallucination-type errors on hard sentences and can make them worse, so its intelligibility gains on ordinary text do not carry over to difficult inputs.
  > *Evidence:* On SeedTTS-Eval test-hard, TRAD-BS raises CER from 7.86 (sampling) to 8.54 and hard repetition masking does not recover it (8.86); SaVE-Beam improves CER only slightly (7.57 for 2h, 7.32 for 1h) and MOS does not improve (3.84-3.86 vs 3.88). *(§3.3.4, Tables 2 and 4)*
- **complicates:** In draft-then-verify decoding for speech-token LMs, a smaller draft model does not necessarily give faster decoding, because more rejected drafts mean more verification rounds.
  > *Evidence:* The 1-layer student needs 173,577 decoding steps on test-zh against 148,442 for the 2-layer student and reaches the same LM speed (23.98 vs 23.92 tokens/s) and a similar RTF (1.18 vs 1.19). *(§3.3.3, Table 3)*

## Limitations and Open Questions

The method is evaluated only on CosyVoice 2, so it is not shown that the student/teacher split, the chunk length or the hard repetition windows transfer to other speech-token LMs (for example multi-codebook codec LMs). The headline comparison with TRAD-BS is not at equal beam width (B = 8 vs B = 5), and the authors attribute part of the quality gain to the larger beam. Each backbone needs a separately distilled student, an extra training cost that the paper does not quantify beyond reporting 8 H800 GPUs.

Gains are concentrated on test-en and test-zh. On test-hard, CER improves only slightly, MOS does not improve, and SS drops from 0.82 to 0.80. The explanation for SaVE-Beam's robustness on test-hard (student-induced stochasticity helping escape local optima) is a conjecture supported only by the no-pruning ablation. The ablation without the hard repetition constraint reports no numbers, so its effect inside SaVE-Beam is described but not quantified. RTF stays above 1 for every system on the RTX 3090 used for evaluation (1.18-1.19 for SaVE-Beam), so the "real-time" framing depends on the hardware. The MOS test uses 12-13 raters and 40 utterances per method, and several MOS differences fall within the reported 95% confidence intervals. Code and samples are not released.

## Wiki Connections

- [[autoregressive-codec-tts|Autoregressive Codec TTS]] — Proposes a decoding procedure for autoregressive speech-token TTS, making beam search nearly as fast as sampling and adding hard repetition masking against temporal collapse.
- [[zero-shot-tts|Zero-Shot TTS]] — Evaluated as zero-shot voice cloning on SeedTTS-Eval, with speaker similarity unchanged on test-en and test-zh and slightly lower on test-hard.
- [[multilingual-tts|Multilingual TTS]] — The student is distilled on English (LibriTTS) and Mandarin (WenetSpeech4TTS) data, and decoding is evaluated on both English and Mandarin test sets.
- [[subjective-evaluation|Subjective Evaluation]] — Reports MOS from 13 Mandarin and 12 English native raters with 95% confidence intervals for every decoding method.
- [[2412.10117|CosyVoice 2]] — The backbone LM: the 0.5B model is the teacher and evaluator, its sampling decoder is the baseline, and the students are distilled from it.
- [[2406.02430|Seed-TTS]] — Supplies the SeedTTS-Eval test-en, test-zh and test-hard sets on which all decoding methods are compared.
- [[1904.02882|LibriTTS]] — English training data for distilling the student model.
- [[2212.04356|Whisper]] — Whisper-large-v3 computes the English WER.
- [[2206.08317|Paraformer]] — Paraformer-zh computes the Mandarin CER.
- [[2303.00332|CAM++]] — Speaker verification model used for the speaker-similarity scores.
- [[2508.15442|GFlowNet Hallucination Mitigation]] — Earlier work by the same group on hallucination in LM-based TTS, cited to explain why beam search degrades on test-hard.
- [[2025.acl-long.1498|Discrete Speech Token Inconsistency]] — Cited for the claim that single-token errors in speech-token LMs cascade irreversibly, which motivates more careful decoding.
