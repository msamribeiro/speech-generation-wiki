---
id: "interspeech-2026-1942"
title: "Personalized Electrolaryngeal Voice Conversion with a Single Pre-operative Utterance"
authors: ["Devin Chang", "Hsin-Te Hwang", "Ming-Chi Yen", "Shu-Wei Tsai", "Yu Tsao", "Hsin-Min Wang"]
organization: "Academia Sinica / National Cheng Kung University Hospital"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [VC]
architecture: [diffusion, flow-matching, VAE, GAN]
conditioning: [speaker-conditioned, zero-shot, prompt-conditioned]
training: [supervised, fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["TMHINT Mandarin EL/NL recordings (4 speaker pairs plus an additional NL speaker per pair, 240 training utterances each)", "LibriSpeech (HiFi-GAN vocoder)", "Sinica COSPRO Mandarin (HiFi-GAN vocoder)"]
datasets_eval: ["TMHINT Mandarin EL/NL recordings (4 speaker pairs, 40 evaluation utterances each)"]
metrics:
  - name: UTMOS
    value: 2.30
    system: "proposed (Refined Cascade, Feature + Seed-VC)"
    testset: "TMHINT EL evaluation set, average over 4 speaker pairs"
  - name: UTMOS
    value: 1.86
    system: "Supervised ELVC baseline (LLE-ELVC, 240 NL utterances)"
    testset: "TMHINT EL evaluation set, average over 4 speaker pairs"
  - name: SPK-SIM
    value: 0.84
    system: "proposed (Refined Cascade, Feature + Seed-VC)"
    testset: "TMHINT EL evaluation set, average over 4 speaker pairs"
  - name: SPK-SIM
    value: 0.75
    system: "Supervised ELVC baseline (LLE-ELVC, 240 NL utterances)"
    testset: "TMHINT EL evaluation set, average over 4 speaker pairs"
  - name: MOS
    value: 3.090
    system: "proposed (Refined Cascade, Feature + Seed-VC), intelligibility MOS, 13 listeners"
    testset: "TMHINT EL evaluation set"
  - name: MOS
    value: 2.869
    system: "Supervised ELVC baseline, intelligibility MOS, 13 listeners"
    testset: "TMHINT EL evaluation set"
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/chang26e_interspeech.html"
related_concepts: [voice-conversion, fine-tuning, subjective-evaluation]
related_papers: ["2411.09943", "2502.07243", "2210.15418", "2204.02152", "2110.13900", "2106.07447", "2212.04356", "2010.05646", "icassp-2015-librispeech", "interspeech-2025-2043"]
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
> **Devin Chang et al.** (Academia Sinica / National Cheng Kung University Hospital) · [→ Paper](https://www.isca-archive.org/interspeech_2026/chang26e_interspeech.html) · Demo: ✓ · Code: ?
>
> Benchmarks one-shot personalized electrolaryngeal voice conversion (ELVC), where a single pre-operative utterance is the only timbre reference. Pretrained zero-shot VC fails when applied directly to electrolaryngeal speech. A cascade that restores intelligibility first and then transfers timbre with a zero-shot VC model succeeds.

## Problem

Electrolaryngeal (EL) speech from laryngectomees is robotic and hard to understand. Existing ELVC systems improve intelligibility, but they usually convert to a predefined target speaker rather than the patient's own voice. Personalized ELVC that restores the patient's identity has relied on parallel pre- and post-operative recordings, and clinics rarely have more than a few pre-operative utterances. The paper asks whether pretrained zero-shot or one-shot VC models can supply the missing timbre information when only one natural (NL) pre-operative utterance exists.

## Method

The setting is simulated with non-laryngectomized speakers. Each of four speaker pairs (three male, one female) records Mandarin TMHINT sentences both with an electrolarynx (EL) and naturally (NL), and the NL recordings stand in for pre-operative speech. Each pair also has an additional NL speaker with full recordings. Each speaker has 320 ten-character sentences, split 240/40/40 for training, development, and evaluation. Only the first development utterance of the target NL speaker serves as the one-shot identity reference.

The intelligibility front end is LLE-ELVC, an exemplar-based locally linear embedding (LLE) VC method that works with small parallel data. It uses Chinese-HuBERT features for neighbor search, WavLM layer-6 features for weight estimation and reconstruction, and a HiFi-GAN vocoder trained on LibriSpeech and COSPRO Mandarin. Three pretrained timbre-conversion backbones are compared:

- FreeVC, a VITS-based one-shot VC model built on WavLM content features.
- The flow-matching transformer of Vevo, which uses HuBERT features.
- Seed-VC, a diffusion-transformer zero-shot VC model with a Whisper-small semantic encoder.

The paper evaluates two personalization strategies:

- **Pseudo-target strategy:** a zero-shot VC model converts the 240 recordings of the additional NL speaker into the target's timbre, using the single reference utterance. LLE-ELVC is then trained on EL speech paired with these pseudo targets.
- **Cascade:** LLE-ELVC first converts EL speech to intelligible NL speech of the additional speaker. A pretrained zero-shot VC model then converts that output to the target timbre, again using the single reference. The paper tests three variants:
  - Waveform-level: the second stage receives the vocoded LLE-ELVC waveform.
  - Feature-level: LLE-ELVC outputs the semantic features each backbone expects, so the vocoding and re-encoding step disappears.
  - Refined: speaker-dependent supervised fine-tuning of the second-stage model (Seed-VC only).

The refinement uses source features from LLE-ELVC run leave-one-utterance-out on the 240 training pairs. Seed-VC pseudo targets supervise the fine-tuning, and DTW aligns sources and targets. All trainable Seed-VC modules except the vocoder are updated, and the best checkpoint within 600 steps is selected. Model sizes are not reported.

## Key Results

All objective numbers in Table 1 average four speaker pairs. The table reports SpeechBERTScore, UTMOS, syllable error rate (SER), and Resemblyzer speaker similarity. A syllable recognizer trained on the 196-hour MATBN corpus computes SER.

- **Direct zero-shot VC fails.** Applied directly to EL speech, all three backbones give a worse SER than the unprocessed EL input (79.48%): Seed-VC 85.03%, Vevo 91.35%, FreeVC 101.48%. Seed-VC still reaches 0.78 speaker similarity, which is above the supervised baseline's 0.75. So timbre transfers, but intelligibility collapses.
- **Cascade versus pseudo-target.** With every backbone, the waveform cascade gives higher speaker similarity and UTMOS than the pseudo-target strategy, but a worse SER (Table 1). With Seed-VC, similarity is 0.82 versus 0.74, UTMOS 1.91 versus 1.64, and SER 69.65% versus 65.70%.
- **Feature-level cascading depends on the backbone.** With Seed-VC, feature input lowers SER from 69.65% to 60.08% and raises UTMOS from 1.91 to 2.08, while similarity moves from 0.82 to 0.81. With Vevo and FreeVC, feature input makes SER worse (69.98% to 72.00%, and 79.70% to 82.20%) and lowers UTMOS (2.17 to 1.96, and 2.64 to 2.40).
- **The refined cascade gives the best SER and the best similarity.** The fine-tuned feature cascade with Seed-VC reaches SER 59.65%, similarity 0.84, UTMOS 2.30, and SpeechBERTScore 0.74. The supervised ELVC baseline, which assumes 240 pre-operative utterances, reaches 61.98%, 0.75, 1.86, and 0.74.
  - Lowest SER: 59.65%, refined cascade.
  - Highest similarity: 0.84, refined cascade.
  - Highest SpeechBERTScore: 0.74, tied between the refined cascade and the supervised baseline.
  - Highest UTMOS: 2.64, the waveform cascade with FreeVC. Its SER is 79.70%.
  - The SER gain over the supervised baseline is small: 2.33 points.
  - The first-stage LLE-ELVC alone (converting to the additional NL speaker) gives SER 65.58%, so the second-stage VC also lowers SER.
- **Subjective test (13 listeners, S1 = supervised ELVC, S2 = refined cascade).**
  - Intelligibility MOS: S2 3.090 ± 0.093 versus S1 2.869 ± 0.102 (95% CI). The authors call this "slightly higher".
  - ABX speaker similarity over 40 trials: S2 is preferred in 77.71% of responses, S1 in 9.38%, and 12.92% are "same" (Table 2). No significance test statistic is reported.

Seed-VC is the only backbone that the paper fine-tunes, so the refined variant is not compared across backbones. All four speaker pairs use the same TMHINT sentence set.

## Novelty Assessment

The authors call this the first systematic benchmark for one-shot personalized ELVC. The individual components are all existing methods: LLE-ELVC, FreeVC, Vevo, Seed-VC, pseudo-target data generation, and a two-stage design borrowed from dysarthric speech reconstruction. The contribution is the problem formulation and a controlled comparison of the ways to combine these components. Feature-level cascading and speaker-dependent fine-tuning on pseudo targets are reasonable engineering refinements, not new structures.

The comparison against the supervised baseline is informative because that baseline has 240 utterances of the target's natural voice. Two caveats apply. The refined system is tuned only for Seed-VC. Its checkpoint is selected on SER and speaker similarity, the same metrics it is evaluated on, although selection appears to use development data.

## Field Significance

Low — The paper gives a clean negative data point: pretrained zero-shot VC models break down on out-of-domain pathological input such as EL speech. It also shows that putting a domain-specific intelligibility stage before timbre transfer recovers usable output from one reference utterance. The evidence is narrow: four simulated speaker pairs, one Mandarin sentence set, and an absolute SER that stays near 60%. It mainly informs clinical voice-restoration work rather than general VC design.

## Claims

- **complicates:** Pretrained zero-shot voice conversion models do not transfer to pathological or device-generated source speech without a domain-specific restoration stage.
  > *Evidence:* Applied directly to electrolaryngeal input, Seed-VC, Vevo, and FreeVC give SER of 85.03%, 91.35%, and 101.48%, all worse than the unprocessed EL input (79.48%). Seed-VC still reaches 0.78 speaker similarity. *(§3.2.1, Table 1)*
- **supports:** Separating intelligibility restoration from timbre transfer is more effective than training a single conversion model on synthetic pseudo-targets when only one reference utterance of the target voice exists.
  > *Evidence:* With all three backbones, the waveform cascade beats the pseudo-target strategy on speaker similarity (Seed-VC 0.82 vs 0.74) and UTMOS (1.91 vs 1.64). It is worse on SER (69.65% vs 65.70% with Seed-VC). *(§3.2.1, Table 1)*
- **complicates:** Passing intermediate features instead of vocoded waveforms between cascaded speech-conversion stages helps only when the features match what the downstream model handles robustly.
  > *Evidence:* Feature-level cascading lowers SER from 69.65% to 60.08% with Seed-VC. It raises SER with Vevo (69.98% to 72.00%) and FreeVC (79.70% to 82.20%), and lowers UTMOS with both. *(§3.2.2, Table 1)*
- **supports:** Fine-tuning a pretrained zero-shot voice conversion model to one speaker on pseudo-target data can match or exceed a supervised system trained on hundreds of genuine target utterances in speaker similarity, without losing intelligibility.
  > *Evidence:* The refined feature cascade with Seed-VC reaches SER 59.65% and similarity 0.84. The supervised LLE-ELVC baseline with 240 target NL utterances reaches 61.98% and 0.75. In the ABX test, listeners preferred the refined cascade in 77.71% of responses and the baseline in 9.38%. *(§3.2.2, §3.2.4, Table 1, Table 2)*

## Limitations and Open Questions

> [!warning]
> The one-shot scenario is simulated with non-laryngectomized speakers who produced both the EL and the NL speech. Real patients' pre-operative recordings, voices changed by surgery, and real post-operative EL use are not tested.

- Only four speaker pairs (three male, one female) and the TMHINT ten-character Mandarin sentences are used. Other languages and spontaneous speech are untested.
- Intelligibility remains poor in absolute terms. The best SER is 59.65%, and intelligibility MOS is around 3 on a 1-5 scale.
- Supervised refinement is applied only to Seed-VC. The DTW-aligned pseudo targets come from Seed-VC itself.
- The listening test uses 13 listeners and compares only two systems. The ABX "significant" preference has no reported test statistic.
- The authors list latency, robustness on larger speaker populations, alternative evaluation methods, and other ELVC front ends as future work.

## Wiki Connections

- [[voice-conversion|Voice Conversion]] — This paper evaluates zero-shot and one-shot VC models as timbre-restoration back ends for electrolaryngeal speech, and shows that they fail when applied directly.
- [[fine-tuning|Fine-Tuning]] — The system with the lowest SER and the highest similarity adapts the pretrained Seed-VC model to each target speaker with supervised fine-tuning on pseudo-target pairs.
- [[subjective-evaluation|Subjective Evaluation]] — A 13-listener intelligibility MOS test and an ABX speaker-similarity test compare the refined cascade with the supervised ELVC baseline.
- [[2411.09943|Seed-VC]] — The authors find it gives the most balanced trade-off of intelligibility, similarity, and quality. It is the only backbone that gains from feature-level input, and the only one they fine-tune.
- [[2502.07243|Vevo]] — Its flow-matching transformer is evaluated as a timbre-conversion backbone. Its intelligibility and quality drop under feature-level cascading.
- [[2210.15418|FreeVC]] — This one-shot backbone gives the highest UTMOS in the waveform cascade but the worst intelligibility.
- [[2204.02152|UTMOS]] — It provides the predicted perceptual-quality metric for all objective comparisons.
- [[2110.13900|WavLM]] — Its layer-6 features drive LLE-ELVC weight estimation and reconstruction, and its content features feed FreeVC.
- [[2106.07447|HuBERT]] — Chinese-HuBERT features drive LLE-ELVC neighbor search, and Vevo's timbre-conversion stage uses HuBERT features.
- [[2010.05646|HiFi-GAN]] — This vocoder synthesizes LLE-ELVC waveforms for the waveform-level cascade and the pseudo-target strategy.
- [[interspeech-2026-1882|Nasal Electrolarynx ELVC]] — A companion Interspeech 2026 ELVC study from the same Academia Sinica group. This paper does not cite it.
