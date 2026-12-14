---
id: "interspeech-2026-2749"
title: "Accent-Emotion Entanglement in LM-Based Text-to-Speech Systems"
authors: ["Matthew Hayden", "Jinzuomu Zhong", "Korin Richmond"]
organization: "University of Edinburgh"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS, evaluation]
architecture: []
conditioning: [zero-shot, prompt-conditioned, emotion-conditioned, instruction-conditioned]
training: []
model_size: "not reported"
codec_used: "not reported"
datasets_train: ["not applicable (evaluation study; no model trained)"]
datasets_eval: ["MEAD", "CommonAccent", "VCTK"]
metrics:
  - name: SMOS
    value: 1.17
    system: "CosyVoice 2 (happy, instruction + reference audio)"
    testset: "MEAD M007, target text 021 (accent SMOS)"
  - name: SMOS
    value: 4.13
    system: "CosyVoice 2 (neutral, reference audio only)"
    testset: "MEAD M007, target text 021 (accent SMOS)"
  - name: SMOS
    value: 4.13
    system: "CosyVoice 2 (happy, instruction + reference audio)"
    testset: "MEAD M007, target text 027 (accent SMOS)"
  - name: SMOS
    value: 3.33
    system: "MaskGCT (angry, reference audio only)"
    testset: "MEAD M007, target text 022 (accent SMOS)"
  - name: SMOS
    value: 4.33
    system: "MaskGCT (neutral, reference audio only)"
    testset: "MEAD M007, target text 021 (accent SMOS)"
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/hayden26_interspeech.html"
related_concepts: [evaluation-metrics, subjective-evaluation, zero-shot-tts, emotion-synthesis]
related_papers: ["2412.10117", "2409.00750", "2406.02430", "2409.09098", "interspeech-2025-2283", "2407.04051", "2407.05361", "2406.04904"]
field_significance:
  level: "moderate"
  type: [evaluation-contribution]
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
> **Matthew Hayden et al.** (University of Edinburgh) · [→ Paper](https://www.isca-archive.org/interspeech_2026/hayden26_interspeech.html) · Demo: ✓ · Code: ?
>
> Shows that two zero-shot TTS systems with comparable published speaker-similarity scores differ sharply in accent fidelity under emotion conditioning: CosyVoice 2 hallucinates accents that appear in neither the reference audio nor the instruction ("accent-emotion entanglement"), while MaskGCT stays stable, and only accent-targeted listening tests and accent-embedding analysis reveal the gap.

## Problem

Zero-shot TTS papers usually summarise speaker identity with a single automatic speaker-similarity score. Accent is a central part of speaker identity, but it is hard to evaluate and rarely analysed in zero-shot TTS work. The authors had observed that CosyVoice 2's instruction mode, when asked to produce an emotion, often produced a range of accents unrelated to the reference speaker. The published speaker-similarity results for CosyVoice 2 and MaskGCT give no hint of this: on the Seed-TTS test-en and test-hard sets the two systems are close and the ranking flips between the WavLM-based and ERes2Net-based scorers (Table 1, reproduced from the CosyVoice 2 paper, not measured by the authors). Prior accent work treats "accent hallucination" as leakage of the reference speaker's own accent; here the hallucinated accent is present in neither input.

## Method

The paper is a two-system evaluation case study; it trains no model. CosyVoice 2 (described by the authors as built on the Qwen2.5-0.5B LLM) is run in instruction mode: happy and angry targets receive the instruction "Make this sound x" plus reference audio of the same emotion, and neutral targets receive no instruction. MaskGCT, which the authors group with CosyVoice 2 under the "language model based" umbrella and which is trained on the English part of Emilia, has no instruction interface and receives only emotion-specific reference audio.

**Data and stimulus selection.** Test material comes from MEAD (English acted emotional speech), using the happy, angry and neutral emotions at intensity level 2 (neutral has a single level). The listening-test reference speaker is the male speaker M007, chosen after a pilot accent-SMOS study rated him closest to American-accented CommonAccent speakers, because CosyVoice 2 appears to default to General American. MEAD sentence 001 serves as the reference utterance. Nine candidate target sentences were each synthesised 100 times per emotion by both systems (5,400 utterances). Each was scored by the GenAID accent recogniser (from AccentBox) over 13 accents, and the average entropy of the accent posterior per condition guided the choice of five target texts (021, 022, 023, 026, 027) spanning a spread of outcomes.

**Subjective test.** Accent SMOS: listeners hear a synthesised utterance and the matched MEAD ground truth (same speaker, text and emotion) and rate similarity on accent alone. For each of the 30 conditions (2 systems × 3 emotions × 5 texts) the synthesised utterance with the lowest GenAID-embedding cosine similarity to the ground truth was chosen, a deliberately adversarial pick; some MaskGCT utterances with heavy artefacts were skipped for the next-lowest. Thirty Prolific participants with English as L1, balanced for sex, aged 25-64, were spread equally across the UK, USA, South Africa, Ireland and Australia; the test had 30 items plus 5 attention checks.

**Objective analysis.** Three further MEAD speakers (M012, W018, W033) were added, with 100 synthesised utterances per system, speaker, text and emotion. Penultimate-layer GenAID accent embeddings are (1) projected with UMAP into a 2D accent space fitted on CommonAccent, VCTK and MEAD ground truth, with CommonAccent and VCTK accent reference points, and (2) used to compute the average cosine distance of each utterance to its system-and-emotion centroid as an accent-variability measure.

## Key Results

**Accent SMOS (speaker M007, Table 2).** CosyVoice 2 is the variable system. Its scores range from 1.17 (happy, text 021) to 4.13 (neutral, text 021, and happy, text 027). Several conditions sit near the floor: happy texts 021, 022, 023 and 026 all score 1.42 or below, and angry 021 and 026 score 1.33 and 1.25. No single emotion is uniformly bad: neutral scores 1.67 to 2.04 on texts 022, 023 and 026 but about 4 on 021 and 027. MaskGCT scores between 3.33 (angry, 022) and 4.33 (neutral, 021) in every condition. The authors report a standard deviation of 1.16 for CosyVoice 2's results against 0.26 for MaskGCT's.

**Accent-embedding variability (Table 3).** Across all four speakers and three emotions, CosyVoice 2 has the largest average cosine distance to its centroid in every one of the 12 rows, from 0.029 (W018 neutral) to 0.058 (M012 happy). Happy is CosyVoice 2's most variable emotion for every speaker (0.052 to 0.058). MaskGCT's distances (0.010 to 0.037) are close to those of the ground-truth recordings (0.014 to 0.034), and below them in some rows.

**UMAP accent space (Figure 1, qualitative).** MaskGCT outputs for M007 cluster around the ground-truth centroids and the North American accent references. CosyVoice 2 outputs spread across the space, with happy and angry utterances in Indian/South Asian accent regions, neutral utterances in British/Irish regions, and outputs from all three emotions in East Asian and African accent regions; the authors state the pattern repeats for the other speakers.

**Metric triangulation (§5.1).** The authors report that accent SMOS aligns with the GenAID entropy (high SMOS largely matching low entropy). In one case the metrics disagree: the CosyVoice 2 neutral utterance for text 021 had a low cosine similarity (0.70) to its ground truth, yet sat among North American neutral utterances in the UMAP plot and received an SMOS of 4.13, pointing to a cosine-similarity failure rather than accent hallucination.

The comparison is not symmetric. CosyVoice 2 receives a text instruction for happy and angry while MaskGCT receives only reference audio, so the study cannot separate an instruction effect from a system effect. The listening test also uses one reference speaker and worst-case utterances.

## Novelty Assessment

The contribution is a diagnosis plus an evaluation recipe, not a model. The authors state they found no prior report of emotion control altering accent, and the distinction from "accent leakage" in accent-disentanglement work is clearly drawn. The methods themselves are assembled from existing parts: accent SMOS (pairwise accent similarity from the same group's earlier work), the GenAID accent classifier from AccentBox, UMAP and centroid cosine distance. The new element is combining them into a targeted accent audit and showing that it exposes a failure that published speaker-similarity numbers do not. The evidence is a case study of two systems, one listening-test speaker and 30 listeners, so the size of the effect is well documented for CosyVoice 2's instruction mode but its generality is not established. The causal explanation (automatic emotion labelling with SenseVoice, or accent imbalance in instruction data) is explicitly speculative.

## Field Significance

Moderate — The paper documents a concrete, reproducible failure in an open-source zero-shot TTS system that aggregate speaker-similarity scores do not reveal, and it provides a lightweight subjective-plus-embedding protocol for auditing accent under style control. It also raises a fairness concern, since accent shifts tied to emotion can encode stereotypes linking emotions to particular groups.

## Claims

- **complicates:** Aggregate automatic speaker-similarity scores do not capture accent fidelity, so zero-shot TTS systems with comparable similarity can differ greatly in accent preservation.
  > *Evidence:* CosyVoice 2 and MaskGCT have close published WavLM and ERes2Net similarity scores with mixed rankings, yet CosyVoice 2's accent SMOS falls as low as 1.17 while MaskGCT stays between 3.33 and 4.33 for the same speaker and texts. *(§1, Table 1; §4.1, Table 2)*
- **supports:** Style or emotion control in instruction-conditioned zero-shot TTS can unintentionally change accent, producing accents absent from both the reference audio and the instruction.
  > *Evidence:* With "Make this sound x" instructions plus emotional reference audio, CosyVoice 2 outputs for a General-American-like speaker land in Indian/South Asian, British/Irish, East Asian and African accent regions of a GenAID accent space, and its accent-embedding spread exceeds both MaskGCT and the ground truth for all 4 speakers and 3 emotions. *(§4.2, Figure 1, Table 3)*
- **refines:** Accent consistency in synthesis is better assessed by combining accent-specific listening tests with accent-embedding analysis than by any single objective score.
  > *Evidence:* Cosine similarity flagged the CosyVoice 2 neutral, text 021 utterance as atypical (0.70), but the UMAP plot placed it among North American neutral utterances and listeners gave it an accent SMOS of 4.13, resolving the disagreement in favour of the embedding visualisation. *(§5.1)*
- **complicates:** Accent hallucination in zero-shot TTS depends on the target text as well as the emotion, so evaluations on a few sentences can misstate its prevalence.
  > *Evidence:* CosyVoice 2's neutral accent SMOS is 4.13 on text 021 but 1.67 on text 022, and its happy SMOS is 1.17 on text 021 but 4.13 on text 027. *(§4.1, Table 2)*

## Limitations and Open Questions

> [!warning] Confounded comparison and narrow listening test
> CosyVoice 2 receives a text emotion instruction for happy and angry while MaskGCT, lacking an instruction interface, receives only reference audio, so the contrast mixes system and conditioning-mode effects. The listening test covers one reference speaker and deliberately selects each condition's least accent-similar utterance, which measures worst-case rather than typical behaviour.

- Only two systems are studied, so whether accent-emotion entanglement is widespread among zero-shot TTS systems is untested.
- All objective measures rely on one accent classifier (GenAID); its own biases across accents are not evaluated here.
- The root cause in CosyVoice 2 is not identified. The authors suggest SenseVoice emotion labels confusing accent with emotion, or accent imbalance in the instruction data, but cannot check without access to the training data.
- Only English and three MEAD emotions at a single intensity level are tested; the effect of emotion intensity is unexplored.
- Speaker-similarity numbers in Table 1 come from the CosyVoice 2 paper; the authors did not re-measure speaker similarity on their own stimuli, so the "comparable SSM" premise rests on a different test set.
- The authors report standard deviations of 1.16 and 0.26 for the two systems without specifying over which units they are computed.

## Wiki Connections

- [[evaluation-metrics|Evaluation Metrics]] — Shows a blind spot of automatic speaker-similarity metrics and proposes accent-embedding UMAP projection and centroid cosine distance, checked against human accent ratings.
- [[subjective-evaluation|Subjective Evaluation]] — Uses a 30-listener accent SMOS test across five English-speaking countries to ground the objective accent measures.
- [[zero-shot-tts|Zero-Shot TTS]] — Evaluates two zero-shot cloning systems and argues that accent fidelity should be routinely reported for zero-shot TTS.
- [[emotion-synthesis|Emotion Synthesis]] — Identifies emotion conditioning as a trigger for unintended accent change, a side effect of emotion control.
- [[2412.10117|CosyVoice 2]] — The system under study; its instruction mode exhibits accent-emotion entanglement, and its published speaker-similarity results are reproduced in Table 1.
- [[2409.00750|MaskGCT]] — The comparison system; shows stable accent across emotions despite similarity scores close to CosyVoice 2.
- [[2409.09098|AccentBox]] — Source of the GenAID accent recogniser used for entropy, embeddings and stimulus selection, and of the term "accent hallucination".
- [[interspeech-2025-2283|Pairwise Evaluation of Accent Similarity]] — Earlier work from the same group on accent similarity evaluation that this paper builds on.
- [[2406.02430|Seed-TTS]] — Source of the test-en and test-hard sets on which the reproduced speaker-similarity scores were measured.
- [[2407.04051|FunAudioLLM]] — Source of SenseVoice, whose automatic emotion labels for CosyVoice 2's instruction data the authors suspect as a cause of the entanglement.
- [[2407.05361|Emilia]] — Training data of the evaluated MaskGCT model.
