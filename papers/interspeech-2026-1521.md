---
id: "interspeech-2026-1521"
title: "A Large-Scale Dataset of Listener Impressions of Emotional TTS"
authors: ["Erica Cooper", "Xiaoxue Gao", "Takuma Okamoto", "Tomoki Toda", "Nancy Chen", "Hisashi Kawai"]
organization: "National Institute of Information and Communications Technology / A*STAR / Nagoya University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS, evaluation]
architecture: []
conditioning: []
training: []
model_size: "not reported"
codec_used: "none"
datasets_train: ["none (no model trained; predictors used zero-shot)"]
datasets_eval: ["ESD (English test split)", "DailyTalk (test set)", "proposed emotional TTS listening-test dataset (18,208 samples)"]
metrics:
  - name: MOS
    value: 3.48
    system: DailyTalk (natural, QMOS)
    testset: DailyTalk test set
  - name: MOS
    value: 2.80
    system: GPT-Talker (QMOS)
    testset: DailyTalk test set
  - name: MOS
    value: 2.07
    system: ECSS (QMOS)
    testset: DailyTalk test set
  - name: MOS
    value: 3.71
    system: ESD (natural, QMOS)
    testset: ESD English test split
  - name: MOS
    value: 3.77
    system: Tortoise (QMOS)
    testset: ESD English test split
  - name: MOS
    value: 3.64
    system: EmoDPO (QMOS)
    testset: ESD English test split
  - name: MOS
    value: 3.42
    system: MaskGCT (QMOS)
    testset: ESD English test split
  - name: MOS
    value: 2.63
    system: EmoSpeech (QMOS)
    testset: ESD English test split
  - name: MOS
    value: 2.59
    system: VALL-E X (QMOS)
    testset: ESD English test split
  - name: MOS
    value: 2.51
    system: EmoKnob (QMOS)
    testset: ESD English test split
  - name: MOS
    value: 2.20
    system: Vevo (QMOS)
    testset: ESD English test split
  - name: MOS
    value: 3.17
    system: ParaSpeechCaps (QMOS)
    testset: ESD sentences, text-prompted speakers
  - name: MOS
    value: 2.74
    system: MiMo-Audio (QMOS)
    testset: ESD sentences, text-prompted speakers
  - name: MOS
    value: 2.65
    system: PromptTTS++ (QMOS)
    testset: ESD sentences, text-prompted speakers
  - name: MOS
    value: 4.21
    system: Gemini 2.5 Flash Preview TTS (QMOS)
    testset: ESD sentences, pre-set API voices
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/cooper26_interspeech.html"
related_concepts: [subjective-evaluation, emotion-synthesis, evaluation-metrics]
related_papers: ["2105.14762", "2204.02152", "2312.15185", "2305.07243", "2409.00750", "2303.03926", "2502.07243", "2025.emnlp-main.180", "2512.23808", "2006.11477", "2006.04558"]
field_significance:
  level: "moderate"
  type: [dataset-contribution, evaluation-contribution]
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
> **Erica Cooper et al.** (National Institute of Information and Communications Technology / A*STAR / Nagoya University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/cooper26_interspeech.html) · Demo: ? · Code: ?
>
> Builds a listening-test dataset of 18,208 emotional speech samples from 13 synthesis systems plus natural speech, rated by 262 listeners for quality, target-emotion match, perceived emotion category, and valence, arousal and dominance, and tests how well existing MOS predictors, emotion recognizers and an audio LLM judge predict those ratings zero-shot.

## Problem

Automatic quality predictors such as UTMOS are trained on rated datasets like BVCC and SOMOS. Those datasets contain neutral, general-purpose synthesis, so predictors trained on them are not expected to transfer to emotional TTS. Emotional TTS also needs more than naturalness: researchers want to measure whether the speech conveys the target emotion. Raw listening-test results from emotional TTS papers are rarely released, and rated natural emotional corpora (IEMOCAP, MSP-Podcast) contain no synthesized speech. No training data therefore exists for predictors of human opinion on emotional synthesized speech.

## Method

The contribution is a listening-test dataset, not a model. The audio comes from four groups that differ in text and speaker conditions (§2):

- **DailyTalk group:** 74 natural recordings (two speakers, Neutral and Happy) from the DailyTalk test set, plus the matching outputs of two conversational TTS systems, ECSS and GPT-Talker (§2.1).
- **ESD group:** natural English speech from the Emotional Speech Dataset (ESD; five emotions, 10 speakers), collected test-split outputs from EmoDPO and EmoSpeech, and newly generated ESD test sentences from five systems that clone ESD speakers: EmoKnob (pre-computed emotion vectors, scale 0.2), Tortoise (prompt "I am really [emotion]" plus three neutral reference clips), and MaskGCT, VALL-E X and Vevo (one audio prompt carrying both speaker and target emotion) (§2.1, §2.2).
- **Text-prompted group:** PromptTTS++, ParaSpeechCaps (parler-tts-mini-v1-paraspeechcaps) and MiMo-Audio, prompted with 10 speaker descriptions (five ages by two genders) plus the target emotion (§2.3).
- **API group:** Gemini (`gemini-2.5-flash-preview-tts`) with 10 pre-set voices and the prompt "Say [emotion]ly:" (§2.4).

All samples are volume-normalized with sv56. The test has three parts to reduce fatigue (§3). Listeners first rate QMOS (quality based on pronunciation, intonation and signal quality). They then choose perceived emotions (multiple choice allowed) before seeing the target label and rating EMOS (match to the target emotion). A third part rates valence, arousal and dominance with a Self-Assessment Manikin reference. All non-categorical ratings use five-point scales. Listeners had to be native US English speakers residing in the US. 262 listeners took part, giving 4 to 9 ratings per sample (mostly 7). The paper does not name a recruitment platform.

The analysis uses Mann-Whitney U tests with Bonferroni correction, only within groups (§4.1). It also computes the earth mover's distance (EMD) between valence/arousal/dominance rating distributions of each ESD-group system and natural ESD, then correlates those distances with QMOS and EMOS (§4.3). The prediction experiments are all zero-shot (§5): SSL-MOS (wav2vec 2.0 fine-tuned on BVCC), UTMOS and Gemini prompted with the listener instructions predict QMOS. Three emotion2vec variants (base, large, seed), using the probability of the target emotion, and Gemini predict EMOS. Gemini is also tested on emotion-category choice and valence/arousal/dominance ratings.

## Key Results

**System ratings (Table 1).** The authors stress that the test was designed to build a dataset, not to rank TTS systems, and that only within-group comparisons are fair (§4.1).

| Group | System | QMOS | EMOS |
|---|---|---|---|
| DailyTalk | DailyTalk (natural) | 3.48 | 3.75 |
| DailyTalk | GPT-Talker | 2.80 | 3.53 |
| DailyTalk | ECSS | 2.07 | 3.50 |
| ESD | ESD (natural) | 3.71 | 3.90 |
| ESD | Tortoise | 3.77 | 2.61 |
| ESD | EmoDPO | 3.64 | 3.59 |
| ESD | MaskGCT | 3.42 | 3.43 |
| ESD | EmoSpeech | 2.63 | 2.86 |
| ESD | VALL-E X | 2.59 | 2.83 |
| ESD | EmoKnob | 2.51 | 2.88 |
| ESD | Vevo | 2.20 | 2.53 |
| Text-prompted | ParaSpeechCaps | 3.17 | 3.10 |
| Text-prompted | MiMo-Audio | 2.74 | 2.80 |
| Text-prompted | PromptTTS++ | 2.65 | 2.47 |
| API | Gemini | 4.21 | 3.89 |

Quality and emotion match diverge. In the ESD group, Tortoise has the highest QMOS (3.77, above natural ESD at 3.71) but the second-lowest EMOS (2.61; only Vevo is lower at 2.53). Within this group all QMOS differences are significant except EmoSpeech vs VALL-E X, and EMOS differences are significant except among EmoSpeech, VALL-E X and EmoKnob. In the DailyTalk group, ECSS has the lowest QMOS (2.07) but an EMOS (3.50) not significantly different from the natural recordings; the only significant EMOS difference there is GPT-Talker vs DailyTalk. Gemini has the highest QMOS of any row (4.21), but it sits alone in its group with different voices, so the paper makes no significance comparison for it.

**Rating relationships (§4.2, §4.3).** The share of listeners who choose the target emotion correlates with utterance-level EMOS at Pearson 0.92. Neutral plus Sad is the most common multi-label choice (6,425 ratings). In Table 2, all system-level SRCCs between valence/arousal/dominance EMD and the ratings are negative, as expected: a smaller distance from natural speech goes with higher ratings. The correlations are strong for EMOS in every emotion (−0.79 to −0.98, strongest for Angry). For QMOS they are strong for Neutral (−0.90) but weak for Sad (−0.17) and Surprise (−0.19).

**QMOS prediction (Table 3, system-level SRCC).** UTMOS is best overall (0.80, vs Gemini 0.67 and SSL-MOS 0.27). It is weakest on Angry (0.55), where Gemini scores higher (0.73). SSL-MOS is poor on Neutral (0.15) but matches UTMOS on Surprise (0.81).

**EMOS prediction (Table 4, system-level SRCC).** Gemini has the highest overall correlation (0.84) against emotion2vec-large (0.82), base (0.81) and seed (0.70), and it is highest on Neutral (0.76). The emotion2vec variants are much stronger on Angry (0.90 to 0.94 vs 0.62) and Happy (0.77 to 0.82 vs 0.65). Overall differences between Gemini and the large and base variants are small, and the paper reports no significance test for them.

**Other LLM-judge tasks (§5.3).** On emotion-category choice, Gemini's mean error against the share of listeners choosing each category is 0.41. Random coin tosses give 0.50, and emotion2vec-large category probabilities give 0.38. Utterance-level Spearman correlations between Gemini and averaged human ratings are 0.45 for valence, 0.42 for dominance and 0.58 for arousal.

## Novelty Assessment

The novelty is the data. The authors present it as the first large-scale rated dataset of emotional synthesized speech. It combines quality, target-match, categorical and dimensional emotion labels on the same samples, which existing MOS datasets (neutral synthesis) and emotion corpora (natural speech only) do not. The listening-test design follows standard emotional TTS practice (QMOS and EMOS) and established dimensional annotation protocols, so the method itself is not new. The prediction experiments are baselines: existing predictors applied zero-shot, with no model trained on the new data. The EMD analysis of dimensional rating distributions is an exploratory observation, not a proposed metric.

## Field Significance

Moderate — The paper provides human-rated training and test data for quality prediction on emotional TTS, a case that existing MOS datasets do not cover. Its baseline experiments show that a neutral-speech MOS predictor already ranks systems well overall but unevenly across emotions, and that an audio LLM judge competes with a dedicated emotion recognizer on target-emotion match. Its value depends on the promised public release.

## Claims

- **complicates:** Perceived quality and perceived emotional match are separable dimensions of emotional TTS, so a quality score alone can misrank systems on expressiveness.
  > *Evidence:* Among ESD-based systems, Tortoise has the highest QMOS (3.77, above natural ESD at 3.71) but the second-lowest EMOS (2.61). In the DailyTalk group, ECSS has the lowest QMOS (2.07) while its EMOS (3.50) is not significantly different from natural speech. *(§4.1, Table 1)*
- **supports:** Automatic MOS predictors trained only on neutral synthesized speech can still rank emotional TTS systems by quality reasonably well, but their accuracy varies by emotion.
  > *Evidence:* Zero-shot UTMOS (trained on BVCC) reaches a system-level SRCC of 0.80 with QMOS overall, ranging from 0.86 on Sad to 0.55 on Angry. SSL-MOS reaches only 0.27 overall. *(§5.1, Table 3)*
- **supports:** Zero-shot audio LLM judges prompted with listening-test instructions can approach dedicated models at predicting human judgments of emotional speech, with emotion-dependent weaknesses.
  > *Evidence:* Gemini reaches an overall system-level SRCC of 0.84 with EMOS (emotion2vec-large 0.82) and beats UTMOS on Angry QMOS (0.73 vs 0.55). It trails emotion2vec on Angry EMOS (0.62 vs 0.90 to 0.94) and Happy EMOS (0.65 vs 0.77 to 0.82). On utterance-level valence, arousal and dominance its correlations are only 0.42 to 0.58. *(§5.1, §5.2, §5.3, Tables 3 and 4)*
- **refines:** Similarity between the distributions of dimensional emotion ratings for synthesized and natural speech tracks perceived emotion match more consistently than perceived quality.
  > *Evidence:* Across ESD-based systems, the EMD between valence/arousal/dominance rating distributions correlates with EMOS at system-level SRCC −0.79 to −0.98 for all five emotions. With QMOS, correlations range from −0.90 (Neutral) down to −0.17 (Sad) and −0.19 (Surprise). *(§4.3, Table 2)*

## Limitations and Open Questions

> [!warning]
> The paper states that the dataset will be made public but gives no release link, so the ratings cannot yet be reused or checked.

- **Uncontrolled cross-system comparisons.** Systems differ in text (DailyTalk vs ESD sentences) and speaker conditions (cloned ESD speakers, text-prompted speakers, pre-set API voices). The authors limit significance testing to within groups. The single-system Gemini group cannot be compared with anything, and its high QMOS should not be read as a ranking.
- **Scope.** English only (ESD English part and DailyTalk), five acted emotion categories, and US-resident native US English listeners. The DailyTalk subset covers only Neutral and Happy.
- **Prompt and setting choices affect several systems.** EmoKnob uses a low intensity scale (0.2) chosen informally to avoid synthesis errors. Tortoise is steered by a textual "I am really [emotion]" prompt. The ParaSpeechCaps prompt adds "measured pace" after informal listening. These choices shape the emotional content being rated.
- **Prediction baselines are zero-shot only.** No predictor is fine-tuned on the new data, so the dataset's value for training emotion-aware quality predictors remains untested. The Gemini version used as judge is not specified, and Gemini also generated one of the rated systems.
- **Dimensional ratings are hard to predict.** The authors use utterance-level correlations for valence, arousal and dominance because these values do not rank TTS systems. How to turn them into an evaluation signal, for example via distributional distances, remains open.

## Wiki Connections

- [[evaluation-metrics|Evaluation Metrics]] — Tests existing automatic predictors zero-shot against its human ratings: UTMOS correlates best with quality ratings (system-level SRCC 0.80) and a Gemini judge best with emotion-match ratings (0.84), with large differences by emotion category.
- [[subjective-evaluation|Subjective Evaluation]] — Contributes a large listening test (262 listeners) with QMOS, EMOS, categorical and dimensional emotion ratings designed as training data for opinion predictors.
- [[emotion-synthesis|Emotion Synthesis]] — Rates emotional speech from 13 synthesis systems across five emotions and shows that quality and target-emotion match diverge.
- [[2105.14762|ESD]] — Supplies the natural emotional reference speech, the speaker prompts and the test sentences for most of the dataset.
- [[2204.02152|UTMOS]] — Serves as the strongest zero-shot QMOS predictor overall (0.80 SRCC), with its weakest result on Angry speech.
- [[2312.15185|emotion2vec]] — Its target-emotion probabilities serve as zero-shot EMOS predictors and outperform the Gemini judge on Angry and Happy speech.
- [[2305.07243|Tortoise]] — One of the rated ESD-group systems: highest QMOS in its group but the second-lowest EMOS.
- [[2409.00750|MaskGCT]] — Rated ESD-group system that clones speaker and emotion from one audio prompt.
- [[2502.07243|Vevo]] — Rated ESD-group system with the lowest QMOS and EMOS in that group.
- [[2025.emnlp-main.180|ParaSpeechCaps]] — Highest-rated text-prompted system on both QMOS and EMOS.
- [[2512.23808|MiMo-Audio]] — Rated text-prompted system, prompted the same way as PromptTTS++.
