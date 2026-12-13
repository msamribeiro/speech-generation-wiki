---
id: "interspeech-2026-2018"
title: "CraftTTS: Fine-Grained Prosody Control for Text-to-Speech"
authors: ["Wenbing Yang", "Qihang Lu", "Bingsong Bai", "Zihan Sun", "Yueran Hou", "Peilei Jia", "Yingming Gao", "Ya Li", "Jun Gao"]
organization: "Beijing University of Posts and Telecommunications / Hello Group"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [autoregressive-LM, flow-matching, hybrid]
conditioning: [text-conditioned, zero-shot, prompt-conditioned, prosody-conditioned]
training: [fine-tuning, RLHF]
model_size: "not reported"
codec_used: "not reported (inherits the CosyVoice 2 discrete speech tokens)"
datasets_train: ["AISHELL-3 (text subset)", "THCHS-30 (text subset)", "StoryTTS (style prompts)", "internal speech dataset (speaker prompts)", "9,330 synthesized tag-conditioned utterances (Stage 2)", "3,224 text prompts (Stage 3)"]
datasets_eval: ["InstructTTSEval (Chinese subset, re-tagged, 200 utterances)", "seed-tts-eval (speaker references)", "120 tagged short utterances (tag sensitivity analysis)"]
metrics:
  - name: CER
    value: 7.01
    system: proposed (CraftTTS, %)
    testset: InstructTTSEval Chinese subset (200 utterances)
  - name: CER
    value: 6.36
    system: baseline (CosyVoice 2, %)
    testset: InstructTTSEval Chinese subset (200 utterances)
  - name: SPK-SIM
    value: 0.682
    system: proposed (CraftTTS)
    testset: InstructTTSEval Chinese subset (200 utterances)
  - name: SPK-SIM
    value: 0.6999
    system: baseline (CosyVoice 2)
    testset: InstructTTSEval Chinese subset (200 utterances)
  - name: SMOS
    value: 3.73
    system: proposed (CraftTTS)
    testset: 20 samples (5 per tag), 14 listeners
  - name: SMOS
    value: 3.61
    system: baseline (CosyVoice 2)
    testset: 20 samples (5 per tag), 14 listeners
  - name: MOS
    value: 3.87
    system: proposed (CraftTTS, NMOS prosodic naturalness)
    testset: 20 samples (5 per tag), 14 listeners
  - name: MOS
    value: 3.67
    system: baseline (CosyVoice 2, NMOS prosodic naturalness)
    testset: 20 samples (5 per tag), 14 listeners
  - name: MOS
    value: 3.41
    system: proposed (CraftTTS, STMOS stress matching)
    testset: 20 samples (5 per tag), 14 listeners
  - name: MOS
    value: 3.35
    system: proposed (CraftTTS, SPMOS speed matching)
    testset: 20 samples (5 per tag), 14 listeners
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/yang26l_interspeech.html"
related_concepts: [prosody-control, rlhf-speech, fine-tuning, autoregressive-codec-tts, zero-shot-tts, subjective-evaluation]
related_papers: ["2412.10117", "2506.21619", "2402.03300", "2212.04356", "2412.19437", "2506.16381", "2406.02430", "2511.21270", "neurips-2025-SYcggdxX6W", "2509.26514", "2025.coling-main.518", "2510.18308", "2025.emnlp-main.40", "2512.14291", "2505.17589", "2601.15621", "iclr-2026-F7GmbfyVg9", "2510.22588", "2509.14946"]
field_significance:
  level: "low"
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
> **Wenbing Yang et al.** (Beijing University of Posts and Telecommunications / Hello Group) · [→ Paper](https://www.isca-archive.org/interspeech_2026/yang26l_interspeech.html) · Demo: ? · Code: ?
>
> Adds four word-level prosody tags (strong/weak stress, fast/slow tempo) to CosyVoice 2 through a three-stage alignment recipe: automatically built preference pairs from a teacher TTS, joint SFT plus DPO, then GRPO with decoupled intelligibility, emotion and tempo rewards.

## Problem

LLM-based zero-shot TTS systems clone voices well at the utterance level but follow strict word-level prosodic instructions poorly: forcing local intensity or tempo changes tends to introduce artifacts, unnatural pauses or global emotional leakage. The authors attribute this to two causes: a scarcity of precisely aligned expressive speech data without human annotation, and a conflict inside autoregressive LLMs where aggressive local conditioning disturbs the global acoustic prior. Prior approaches rely on reference-based transfer, structured prosody tags, natural-language instructions or explicit word-level acoustic planning.

## Method

CraftTTS is a training recipe applied to an existing backbone, CosyVoice 2, whose text-to-speech-token LLM is updated while the rest of the pipeline is inherited. Four span-level tags are defined: `<strong>` and `<weak>` for local intensity, `<fast>` and `<slow>` for speaking rate. All data is Chinese.

**Stage 1: preference data construction (§2.2).** DeepSeek-V3 is prompted as a "language expert" to insert the four tags into plain text (texts from AISHELL-3 and THCHS-30). A separate teacher TTS, IndexTTS2, then synthesizes the tagged text in multiple rounds: each tagged segment is driven by a randomly sampled style prompt (emphatic or attenuated utterances from StoryTTS), and each segment is prefixed with the terminal acoustic tokens of the previous segment so pitch and energy carry across control boundaries. Several candidates are sampled per input; the one with the highest speaker-embedding cosine similarity to the reference is kept (timbre preservation), and for tempo tags the shortest (fast) or longest (slow) candidate is kept, using acoustic token length as a proxy for speaking rate. The selected multi-round output is the preferred sample $y_w$ of a DPO pair; the backbone's synthesis without tags is the rejected sample $y_l$. This yields 9,330 utterances for Stage 2.

**Stage 2: joint SFT + DPO (§2.3).** CosyVoice 2 is trained on the loss $\mathcal{L}_{SFT} + \lambda \mathcal{L}_{DPO}$, where SFT is negative log-likelihood on the winning samples and DPO maximizes the implicit-reward margin between $y_w$ and $y_l$ against a frozen reference policy (β = 0.1, 13 epochs, Adam at 1e-5).

**Stage 3: GRPO with multi-dimensional prosody rewards (§2.4).** Starting from the Stage 2 model, GRPO samples G = 8 candidates per input (3,224 text prompts) and normalizes a composite reward within each group, with a clipped objective (ε = 0.2) and a token-level KL penalty (β = 0.01). The reward combines three terms with weights 0.6 / 0.15 / 0.25 (§3.1):

- a **pause-aware ASR reward**, exp(−γ·CER) between Whisper output and ground truth after mapping all punctuation to a shared boundary token, so phrasing errors are penalized (γ = 3.0);
- a **decoupled emotion reward** that pulls the emotion posterior of generated speech toward neutral while partially retaining a non-neutral reference emotion (λ = 0.6), intended to stop a strongly emotional prompt from masking local intensity contrasts;
- a **tempo regularizer** that rewards the ratio between generated duration and a text-derived base duration in the direction of the tempo tag (active only for fast/slow), smoothly scaled (e.g. tanh) to avoid over-optimization.

![Figure 1: Overview of the proposed three-stage framework for achieving fine-grained word-level prosodic controllability.](assets/interspeech-2026-2018/figure-2.png)

Training uses one node of 8 A100 GPUs. Model size is not reported.

## Key Results

Evaluation uses 200 utterances from the Chinese subset of InstructTTSEval, re-annotated with the same LLM tagging pipeline, with speaker references from seed-tts-eval. Subjective tests use 14 listeners on 5 randomly selected samples per tag (20 per system), with four 5-point scores: SMOS (speaker similarity), NMOS (prosodic naturalness), STMOS (stress matching) and SPMOS (speed matching) *(§3.2, §3.3)*.

| System | CER ↓ | Sim. ↑ | SMOS | NMOS | STMOS | SPMOS |
|---|---|---|---|---|---|---|
| CosyVoice 2 (baseline) | 6.36% | 0.6999 | 3.61 ± 0.14 | 3.67 ± 0.14 | 3.18 ± 0.19 | 3.09 ± 0.16 |
| + SFT | 7.34% | 0.6841 | 3.62 ± 0.17 | 3.57 ± 0.14 | 3.43 ± 0.22 | 3.15 ± 0.17 |
| + Stage 2 (SFT+DPO) | 7.38% | 0.6873 | 3.64 ± 0.15 | 3.57 ± 0.15 | 3.30 ± 0.19 | 3.22 ± 0.18 |
| CraftTTS (full) | 7.01% | 0.682 | 3.73 ± 0.15 | 3.87 ± 0.13 | 3.41 ± 0.21 | 3.35 ± 0.21 |

*(§3.4, Table 1)*

- The full model has the highest SMOS, NMOS and SPMOS of the four systems. Stress matching (STMOS) is highest for the SFT-only stage (3.43), with CraftTTS at 3.41; the authors say SFT "yields the strongest stress matching" but reduces naturalness.
- Objective intelligibility and similarity go the other way: CER rises from 6.36% (baseline) to 7.01%, and speaker similarity drops from 0.700 to 0.682. The authors attribute the CER change to the pause-aware ASR reward, which penalizes unnatural pauses rather than only character accuracy. Stage 3 does recover part of the CER lost in Stages 1 and 2 (7.38% to 7.01%).
- The 95% confidence intervals are wide relative to the gaps (±0.13 to ±0.22), and most of the MOS intervals of neighbouring systems overlap; no significance test is reported.
- The only comparison system is the unmodified backbone; no other prosody-controllable or instruction-following TTS system is evaluated, so the abstract's "state-of-the-art" statement rests on this in-backbone comparison.

**Tag sensitivity (§3.4, Table 2).** On 120 short tagged utterances (30 per tag, 3 speakers), each text is synthesized with and without tags and acoustic deltas are computed (units not stated in the paper):

| Tag | ΔP std | ΔP rng | ΔI mean | ΔI rng | ΔCPS |
|---|---|---|---|---|---|
| strong | +6.48 | +13.37 | −4.78 | +11.67 | −0.26 |
| weak | −5.85 | −2.98 | −0.51 | +5.24 | +0.29 |
| fast | +3.73 | +12.61 | −3.94 | +15.12 | +0.54 |
| slow | +1.68 | +18.67 | −3.86 | +12.42 | −0.39 |

`strong` raises pitch variability and range and lowers characters per second; `weak` compresses pitch dynamics and slightly raises speaking rate; `fast` gives the largest CPS increase and `slow` the largest decrease. Mean intensity falls for every tag, including `strong` (−4.78), while intensity range rises for every tag; the paper does not comment on the negative mean-intensity change under `strong`.

## Novelty Assessment

The individual components are known: CosyVoice 2 as backbone, SFT, DPO and GRPO as alignment methods, and ASR-based rewards for TTS RL. The new parts are the word-level prosody-tag task setup on an LLM TTS, the annotation-free preference-pair pipeline (LLM tagging, a different teacher TTS with segment-wise style prompts and acoustic-token prefix continuation, best-of-N selection on speaker similarity and token length), and the reward design (punctuation-aware CER, an emotion reward anchored toward neutral, a direction-signed duration reward). The contribution is primarily a training recipe rather than an architectural change. Its evidence base is thin: a single backbone, a single language, no external baselines and a small listening test.

## Field Significance

low — CraftTTS provides a complete, annotation-free recipe for teaching an LLM-based TTS discrete word-level stress and tempo tags, and its stage-wise table shows how SFT, DPO and GRPO each shift the balance between tag adherence and naturalness. The gains over the backbone are small relative to the listening-test confidence intervals and come with a rise in CER and a drop in speaker similarity, so the paper is best read as a worked example of preference and RL alignment for local prosody control rather than as a demonstrated step change.

## Claims

- **supports:** Preference data for local prosody control can be built without human annotation by having an LLM assign span-level prosody tags and a separate teacher TTS realize them, with the untagged synthesis of the target model serving as the rejected sample.
  > *Evidence:* DeepSeek-V3 inserts strong/weak/fast/slow tags; IndexTTS2 synthesizes each tagged segment with a matching style prompt and best-of-N selection on speaker similarity and token length, producing 9,330 preference utterances used to train CosyVoice 2 *(§2.2, §3.1)*.
- **complicates:** Supervised fine-tuning on tag-conditioned targets maximizes tag adherence for stress but reduces perceived naturalness, so imitation alone does not give stable local control.
  > *Evidence:* The +SFT stage has the highest STMOS (3.43) but its NMOS drops from the baseline's 3.67 to 3.57 *(§3.4, Table 1)*.
- **supports:** A reinforcement stage with decoupled intelligibility, emotion and tempo rewards after preference optimization can recover naturalness lost while learning local prosody tags.
  > *Evidence:* Going from Stage 2 (SFT+DPO) to full CraftTTS, NMOS rises from 3.57 to 3.87, SPMOS from 3.22 to 3.35 and CER falls from 7.38% to 7.01% *(§3.4, Table 1)*.
- **complicates:** Aligning an LLM TTS toward fine-grained prosodic control costs some objective intelligibility and speaker similarity relative to the unaligned backbone, even with an ASR reward in the loop.
  > *Evidence:* CER rises from 6.36% to 7.01% and speaker similarity falls from 0.6999 to 0.682 for the full model versus CosyVoice 2; the authors attribute the CER change to the pause-aware reward *(§3.4, Table 1)*.
- **refines:** Discrete tempo tags realized by a token-level LLM TTS change pitch and intensity statistics alongside speaking rate, rather than acting as pure duration scaling.
  > *Evidence:* Paired synthesis with and without tags shows `fast` (+0.54 CPS) and `slow` (−0.39 CPS) also shifting pitch range (+12.61, +18.67) and intensity range (+15.12, +12.42) *(§3.4, Table 2)*.

## Limitations and Open Questions

> [!warning] Evidence rests on an in-backbone comparison with a small listening test
> The only comparison is the unmodified CosyVoice 2 backbone and its intermediate stages; no other controllable TTS system is evaluated. The subjective test covers 20 samples per system rated by 14 listeners, the MOS confidence intervals of neighbouring systems largely overlap, and no significance test is reported. The objective metrics (CER, similarity) are worse than the baseline.

- **Single language and backbone.** All data are Chinese and only CosyVoice 2 is adapted; transfer to other languages or LLM TTS backbones is untested.
- **Small tag inventory.** Only four tags (two intensity, two tempo) are supported; the authors name richer prosodic attributes as future work.
- **Teacher dependence.** Positive samples come from IndexTTS2 with StoryTTS style prompts and best-of-N selection, so the learned behaviour is bounded by what that teacher produces; the teacher's own tag adherence is not measured.
- **Evaluation tagging is automatic.** The test texts are tagged by the same LLM pipeline as the training data, so the evaluation does not test whether the tags match human emphasis judgments.
- **Acoustic deltas lack units and checks.** Table 2 does not state units, reports means only (no variance), and the mean intensity falls under the `strong` tag without discussion.
- **No ablation of individual rewards.** The three GRPO reward terms and their weights (0.6/0.15/0.25) are not ablated individually, so the contribution of the emotion reward in particular is not isolated.
- Code and demo availability are not stated on the paper.

## Wiki Connections

- [[prosody-control|Prosody Control]] — Introduces explicit word-level stress and tempo tags for an LLM TTS and measures their acoustic effect with paired tagged/untagged synthesis.
- [[rlhf-speech|RLHF Speech]] — Applies DPO on automatically built preference pairs followed by GRPO with model-based intelligibility, emotion and tempo rewards.
- [[fine-tuning|Fine-Tuning]] — Adapts a pretrained TTS foundation model through SFT on tag-conditioned targets, evaluated as its own stage.
- [[autoregressive-codec-tts|Autoregressive Codec TTS]] — The alignment updates the autoregressive speech-token LLM of CosyVoice 2.
- [[zero-shot-tts|Zero-Shot TTS]] — Evaluates prompt-based cloning with seed-tts-eval speaker references and reports how much speaker similarity the alignment costs.
- [[subjective-evaluation|Subjective Evaluation]] — Reports four MOS variants (SMOS, NMOS, STMOS, SPMOS) from 14 listeners with 95% confidence intervals.
- [[2412.10117|CosyVoice 2]] — The backbone that CraftTTS fine-tunes and the sole comparison baseline.
- [[2506.21619|IndexTTS2]] — Used as the frozen teacher TTS that synthesizes the preferred samples in Stage 1.
- [[2402.03300|DeepSeekMath]] — Source of the GRPO algorithm used in Stage 3.
- [[2212.04356|Whisper]] — whisper-large-v3 computes the CER metric and the pause-aware ASR reward.
- [[2412.19437|DeepSeek-V3]] — The LLM that inserts word-level prosody tags into training and test texts.
- [[2506.16381|InstructTTSEval]] — Its Chinese subset, re-tagged, provides the evaluation texts.
- [[2406.02430|Seed-TTS]] — seed-tts-eval provides the speaker reference prompts for evaluation.
- [[2511.21270|Multi-Reward GRPO for TTS LLMs]] — Cited among word-level acoustic planning approaches; it also uses multi-reward GRPO on an LLM TTS but is not compared experimentally.
