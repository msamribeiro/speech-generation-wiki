---
id: "interspeech-2026-1881"
title: "Improving Stable Speech Synthesis Post-Training with ChatScorer and Margin-Based Preference Construction"
authors: ["Shihao Niu", "Jianguo Wei", "Wenhuan Lu", "Xianghu Yue", "Wei Li", "Ming Zhou", "Ming Cai", "Luo Si"]
organization: "Tianjin University / Banma Network Technology"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [autoregressive-LM, flow-matching, hybrid]
conditioning: [text-conditioned, speaker-conditioned]
training: [RLHF, fine-tuning]
model_size: "0.5B (CosyVoice2-0.5B base); ChatScorer size not reported"
codec_used: "CosyVoice 2 speech tokens (inherited from the base model; rate not reported)"
datasets_train: ["2,000 GPT-5-generated, manually filtered chat-style prompts (in-house), 15 candidates per prompt", "In-house target-speaker recordings, 5 h per speaker (SFT candidate generator only)", "ChatScorer: conversational recordings and synthetic speech with human quality annotations (in-house, size not reported)"]
datasets_eval: ["500 GPT-5-generated chat-style test prompts (in-house)", "ChatScorer validation: 200 synthesized utterances, about 1,000 human A/B pairs from 4 annotators"]
metrics:
  - name: CER
    value: 1.17
    system: "Rank3DPO (proposed, CER+SIM+ChatScore, margin-based)"
    testset: "500 chat-style test prompts (Table 1)"
  - name: CER
    value: 1.28
    system: "DPO"
    testset: "500 chat-style test prompts (Table 1)"
  - name: CER
    value: 1.46
    system: "GRPO"
    testset: "500 chat-style test prompts (Table 1)"
  - name: CER
    value: 1.53
    system: "SFT"
    testset: "500 chat-style test prompts (Table 1)"
  - name: SPK-SIM
    value: 0.82
    system: "Rank3DPO (proposed)"
    testset: "500 chat-style test prompts (Table 1, WavLM embeddings)"
  - name: SPK-SIM
    value: 0.81
    system: "SFT"
    testset: "500 chat-style test prompts (Table 1, WavLM embeddings)"
  - name: BadRate (%)
    value: 2.44
    system: "Rank3DPO (proposed)"
    testset: "500 chat-style test prompts (Table 1, ChatScore below threshold)"
  - name: BadRate (%)
    value: 12.66
    system: "SFT"
    testset: "500 chat-style test prompts (Table 1, ChatScore below threshold)"
  - name: FR@SIM>0.75
    value: 0.10
    system: "Rank3DPO (proposed)"
    testset: "500 chat-style test prompts (Table 1)"
  - name: FR@SIM>0.75
    value: 0.42
    system: "SFT"
    testset: "500 chat-style test prompts (Table 1)"
  - name: MOS
    value: 4.42
    system: "Rank3DPO + ChatScore (proposed)"
    testset: "50 utterances per model, 10 listeners (Table 2)"
  - name: MOS
    value: 4.23
    system: "Rank3DPO without ChatScore"
    testset: "50 utterances per model, 10 listeners (Table 2)"
  - name: MOS
    value: 3.91
    system: "GRPO without ChatScore"
    testset: "50 utterances per model, 10 listeners (Table 2)"
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/niu26c_interspeech.html"
related_concepts: [rlhf-speech, autoregressive-codec-tts, evaluation-metrics, subjective-evaluation]
related_papers: ["2412.10117", "2110.13900", "2010.15258", "2409.09305", "2406.00654", "2504.02407", "2511.21270", "2403.03100", "2301.02111", "2406.05370", "2006.11239"]
field_significance:
  level: "moderate"
  type: [architectural-novelty, evaluation-contribution]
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
> **Shihao Niu et al.** (Tianjin University / Banma Network Technology) · [→ Paper](https://www.isca-archive.org/interspeech_2026/niu26c_interspeech.html) · Demo: ✓ · Code: ✗
>
> Post-trains CosyVoice 2 for stable chat-style synthesis by adding a learned "machine-likeness" reward (ChatScorer) to CER and speaker similarity, keeping only candidate groups with clear quality gaps, and optimizing a ranked three-way DPO objective (Rank3DPO).

## Problem

Preference post-training for codec-language-model TTS usually scores sampled candidates with automatic metrics such as CER and speaker similarity (SIM), often fused into one weighted scalar. The authors argue that this fused score separates candidates only weakly, so the preferred and rejected samples in a pair can be close in quality and the supervision becomes ambiguous. They also argue that CER and SIM do not penalize outputs that are intelligible and on-voice but sound overly machine-like, which matters for long, conversational ("chat-style") prompts.

## Method

The policy is CosyVoice2-0.5B. For each text prompt it samples K = 15 candidates with different random seeds. A separate supervised fine-tuned (SFT) model, trained on 5 hours of real recordings per target speaker, is used only to generate candidates; all preference post-training is applied to the original base model (§3.1.1). Each candidate gets a normalized CER score, a SIM score, and a ChatScore, combined into a weighted composite score S. The composite is used only to rank candidates, not as a direct optimization target (§2.1).

![Figure 1: Overall framework for stable speech synthesis post-training. Here, ∆ denotes the score difference between two candidates, while the selected best and worst candidates are further required to satisfy predefined validity conditions.](assets/interspeech-2026-1881/figure-2.png)

ChatScorer is a frozen WavLM encoder followed by a lightweight Transformer block and masked mean pooling. An MLP head predicts a Gaussian mean and log-variance for the quality score, trained with Gaussian negative log-likelihood. An auxiliary speaker classifier behind a gradient reversal layer adds an adversarial cross-entropy loss to reduce speaker leakage into the embedding (§2.2). It is trained on conversational recordings and synthetic speech with human quality annotations, then refined on manually annotated utterances; dataset sizes are not reported (§3.1.2). Its target is "unsuitable for realistic chat-style synthesis", not general MOS.

![Figure 2: Architecture of ChatScorer with a score head and a GRL-based speaker classification branch for mitigating speaker leakage.](assets/interspeech-2026-1881/figure-3.png)

Margin-based preference construction (§2.3) takes the best candidate from the top-3 of the ranked list and the worst from the bottom-3. The best candidate must pass all positive thresholds (CER ≤ 0, SIM ≥ 0.8, ChatScore ≥ 0.7). The worst must fail at least two of three negative thresholds (CER ≥ 0.15, SIM ≤ 0.7, ChatScore ≤ 0.67). Intermediate candidates must be separated by a minimum fused-score gap δ = (S(X⁺) − S(X⁻)) / RankSize. Prompts with no valid group are dropped, which discards about 40% of prompts for DPO and 60 to 80% for the ranked variant. Each valid prompt yields one DPO pair or a ranked subset of three (Rank3DPO) or five (Rank5DPO) candidates. The ranked loss is a weighted pairwise logistic loss over all valid pairs in the subset, using policy-minus-reference log-likelihood as the score and larger weights for pairs with clearer quality gaps (§2.4). Training uses AdamW at 1e-5 on two A800 GPUs (§3.1.3).

GRPO is the online baseline. It is trained on the same 2,000 prompts with a scalar reward fused from the same metrics and without margin filtering (§3.1.3). Two reward configurations are compared: CER+SIM and CER+SIM+ChatScore.

## Key Results

The paper introduces two stability metrics (§3.2.1). The group failure rate FR@τ is the fraction of prompts for which at least one of the K candidates fails a threshold: CER < 0.05, or SIM > 0.75. BadRate is the fraction of all candidates whose ChatScore falls below a preference threshold τ_C; the value of τ_C is not reported.

Table 1 (500 chat-style test prompts):

| System | CER (%) | CER=0 | FR@CER<0.05 | SIM | FR@SIM>0.75 | BadRate (%) |
|---|---|---|---|---|---|---|
| SFT | 1.53 | 0.54 | 0.38 | 0.81 | 0.42 | 12.66 |
| DPO | 1.28 | 0.59 | 0.22 | 0.81 | 0.14 | 3.35 |
| GRPO | 1.46 | 0.44 | 0.27 | 0.80 | 0.22 | 10.83 |
| Rank3DPO | 1.17 | 0.62 | 0.17 | 0.82 | 0.10 | 2.44 |

Rank3DPO has the best value of every column in Table 1. Its SIM advantage is 0.01, and the authors note that SIM barely moves because post-training updates only the autoregressive LM, not the flow-matching decoder. GRPO has a lower CER=0 rate than SFT (0.44 vs 0.54) and a higher CER than both offline methods. The table does not state which reward configuration each row uses. The values for DPO and Rank3DPO match the "+ ChatScore" rows of Table 2.

The Table 2 ablation reports CER, BadRate and MOS (10 listeners, 50 utterances per model, 1 to 5 scale, 95% CIs):

- **Margin-based vs direct fused-score selection.** DPO: CER 1.21 vs 1.31, BadRate 3.35 vs 6.28. Rank3DPO: CER 1.17 vs 1.19, BadRate 2.44 vs 7.31. MOS is reported only for the margin-based rows (4.28 and 4.42).
- **Adding ChatScore to the reward.** BadRate falls sharply for DPO (10.26 to 3.35) and Rank3DPO (12.69 to 2.44), and modestly for GRPO (11.70 to 10.47). MOS rises for all three: DPO 4.11 to 4.28, GRPO 3.91 to 4.05, Rank3DPO 4.23 to 4.42. CER rises slightly for DPO (1.21 to 1.28) and Rank3DPO (1.09 to 1.17), and is unchanged for GRPO (1.46). The lowest CER in either table, 1.09, belongs to Rank3DPO trained without ChatScore.

Some Table 2 cells do not line up with the rest of the paper. "DPO-m" lists CER 1.21, while "DPO + ChatScore" and the Table 1 DPO row list 1.28; all three list BadRate 3.35. "GRPO + ChatScore" lists BadRate 10.47, while Table 1's GRPO row lists 10.83. Rank3DPO without ChatScore has a BadRate of 12.69, slightly above SFT's 12.66 in Table 1.

In the ChatScorer validation (Figure 3, values printed on the bars), ChatScorer agrees with human A/B preference on 0.958 of about 1,000 pairs, against 0.232 for UTMOSv2 and 0.174 for DNSMOS (§3.1.2). The baseline agreement rates are far below the 0.5 expected by chance for a binary choice. The paper does not explain how ties are counted or why the MOS predictors anti-correlate with the annotators.

All comparisons use one base model, one in-house prompt set and in-house target speakers. There is no comparison with other published TTS preference-optimization methods.

## Novelty Assessment

The new parts are the training-procedure pieces: a learned chat-suitability reward with speaker-adversarial training, and a margin-based rule that turns ranked candidates into well-separated pairs or ranked subsets and drops prompts with no clear gap. The ranked DPO loss adapts existing ranked and listwise preference objectives from text and image generation, and DPO and GRPO are standard. FR@τ is a pass@K-style failure count over sampled candidates. BadRate depends on the authors' own ChatScorer. The ablation separates the contributions of data construction and the ChatScore reward. Overall this is an incremental but well-ablated training-recipe contribution to preference optimization for LM-based TTS.

## Field Significance

moderate: The paper provides ablation evidence that selecting preference data matters as much as choosing the optimizer: filtering for clear quality margins improves CER and BadRate for both pairwise and ranked DPO, even though it discards 40 to 80% of prompts. It also shows that CER and SIM rewards can leave many machine-sounding outputs, and that adding a learned perceptual reward improves listener MOS for DPO, ranked DPO and GRPO at a small CER cost. Because evaluation is limited to one model, in-house data and a partly self-referential metric, the results are suggestive rather than general.

## Claims

- **supports:** In preference optimization for speech synthesis, keeping only candidate pairs with a clear quality margin produces better models than pairing candidates directly by a fused automatic score, even though it discards much of the data.
  > *Evidence:* Margin-based construction lowers CER and BadRate compared with direct fused-score selection for both DPO (1.21 vs 1.31 CER; 3.35 vs 6.28 BadRate) and Rank3DPO (1.17 vs 1.19; 2.44 vs 7.31), while filtering discards about 40% of prompts for DPO and 60 to 80% for ranked DPO on CosyVoice 2. *(§2.3, §3.2.3, Table 2)*
- **complicates:** Intelligibility and speaker-similarity rewards alone do not suppress machine-sounding outputs in conversational TTS, and adding a perceptual reward trades a small intelligibility cost for listener-rated quality.
  > *Evidence:* Adding ChatScore to CER+SIM raises MOS for DPO (4.11 to 4.28), GRPO (3.91 to 4.05) and Rank3DPO (4.23 to 4.42), but raises CER for DPO (1.21 to 1.28) and Rank3DPO (1.09 to 1.17). *(§3.2.3, Table 2)*
- **supports:** Ranked multi-candidate preference objectives make better use of filtered sampling data than single-pair DPO for post-training codec-language-model TTS.
  > *Evidence:* Rank3DPO beats pairwise DPO on CER (1.17 vs 1.28), CER=0 rate (0.62 vs 0.59), both group failure rates (0.17 vs 0.22; 0.10 vs 0.14) and Table 2 MOS (4.42 vs 4.28), using the same 2,000 prompts. *(§2.4, §3.2.2, Table 1, Table 2)*
- **complicates:** Online RL with a fused scalar reward can underperform offline margin-filtered preference optimization at small data scale in TTS post-training.
  > *Evidence:* GRPO on the same 2,000 prompts reaches CER 1.46 and a CER=0 rate of 0.44 (below SFT's 0.54), compared with 1.28 and 0.59 for DPO; the authors attribute this to the lack of margin filtering and to the limited data scale. *(§3.2.2, §4, Table 1)*
- **refines:** General-purpose MOS predictors can disagree with human preference when judging whether synthetic speech suits a conversational use, and a target-specific learned scorer tracks that preference more closely.
  > *Evidence:* On about 1,000 human A/B pairs from 200 synthesized utterances and four annotators, preference agreement is 0.958 for ChatScorer, 0.232 for UTMOSv2 and 0.174 for DNSMOS. *(§3.1.2, Figure 3)*

## Limitations and Open Questions

> [!warning] BadRate is measured with ChatScorer, which is also a training reward and a data-selection threshold in the "+ ChatScore" and margin-based settings. The large BadRate reductions for those models are therefore partly circular. The 10-listener MOS gains are the independent evidence for the ChatScore effect.

- **Single base model and in-house data.** Only CosyVoice2-0.5B is post-trained. The prompts are GPT-5-generated, and the target-speaker recordings and ChatScorer training data are in-house with sizes not reported. The number of target speakers, the BadRate threshold τ_C and the metric weights in the composite score are not reported. No code is released.
- **Small and possibly overlapping human validation.** ChatScorer's validation uses 200 utterances and four annotators. The paper does not say whether these utterances or annotators overlap with the manually annotated data used to refine ChatScorer. The baseline agreement rates (0.174, 0.232) sit well below chance level for a binary choice, which needs an explanation.
- **Reporting gaps.** Table 1 does not state the reward configuration for each row. Several Table 2 cells disagree with each other and with Table 1 (see Key Results). Rank5DPO is defined, but no results are reported. MOS is missing for SFT and for the direct-selection rows.
- **Scope of the margin rule.** The positive threshold requires a CER of exactly 0 and uses ChatScore thresholds. The paper does not explain how the rule applies in the CER+SIM-only configuration.
- **GRPO at limited scale.** The authors acknowledge that GRPO runs on a small data budget, so the comparison between offline and online methods may not hold at larger scale (§4).

## Wiki Connections

- [[rlhf-speech|RLHF Speech]] — Compares DPO, ranked DPO and GRPO post-training of an LM-based TTS model, with a learned perceptual reward and margin-filtered preference data.
- [[autoregressive-codec-tts|Autoregressive Codec TTS]] — Post-training updates only the autoregressive speech-token LM of CosyVoice 2 and leaves the flow-matching decoder unchanged, which the authors use to explain why SIM barely moves.
- [[evaluation-metrics|Evaluation Metrics]] — Introduces ChatScorer, validated against human A/B preference, plus pass@K-style group failure rates and a ChatScore-based BadRate.
- [[subjective-evaluation|Subjective Evaluation]] — A 10-listener MOS test is the independent check that the ChatScore reward improves perceived quality.
- [[2412.10117|CosyVoice 2]] — The base model that is post-trained; all preference optimization is applied to CosyVoice2-0.5B.
- [[2110.13900|WavLM]] — Frozen encoder inside ChatScorer and the embedding model for the SIM metric.
- [[2409.09305|UTMOSv2]] — MOS-predictor baseline in the human-preference agreement test, where it scores 0.232 against ChatScorer's 0.958.
- [[2010.15258|DNSMOS]] — MOS-predictor baseline in the same agreement test, at 0.174.
- [[2406.00654|Enhancing Zero-Shot TTS with Human Feedback]] — Earlier human-feedback alignment work for LM-based TTS; this paper replaces its reward signal with a fused CER, SIM and learned-scorer composite.
- [[2504.02407|F5R-TTS]] — GRPO for flow-matching TTS with WER and speaker-similarity rewards, the kind of fused automatic reward this paper argues gives ambiguous supervision.
- [[2511.21270|Multi-Reward GRPO for Single-Codebook TTS LLMs]] — Related multi-reward GRPO approach to TTS stability; here GRPO serves as the online baseline that underperforms margin-filtered DPO.
- [[2403.03100|NaturalSpeech 3]] — Cited as earlier use of RLHF-style alignment to improve TTS controllability.
