---
id: "interspeech-2026-1798"
title: "Continuous Time-Varying Emotion Control Zero-Shot Text-To-Speech With Emotion Orthogonal LoRA"
authors: ["Chenchen Wan", "Minchuan Chen", "Yan Shi", "Peng Qi", "Shaojun Wang", "Jing Xiao"]
organization: "Shanghai Jiao Tong University / Ping An Technology"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [flow-matching]
conditioning: [text-conditioned, zero-shot, prompt-conditioned, emotion-conditioned]
training: [fine-tuning, RLHF]
model_size: "about 10M trainable EO-LoRA parameters on the F5-TTS Base checkpoint (total size not reported)"
codec_used: "none"
datasets_train: ["EmoVoice-DB (about 40 h)", "ESD (English subset)"]
datasets_eval: ["JVNV S2ST (Japanese prompt, English text)", "EMO-Change (RAVDESS prompts with an emotion shift)"]
metrics:
  - name: SPK-SIM
    value: 0.449
    system: EO-LoRA + Flow-DGPO (SIM-o)
    testset: JVNV S2ST
  - name: WER
    value: 4.1
    system: EO-LoRA + Flow-DGPO
    testset: JVNV S2ST
  - name: Emo SIM
    value: 0.701
    system: EO-LoRA + Flow-DGPO
    testset: JVNV S2ST
  - name: Aro-Val SIM
    value: 0.692
    system: EO-LoRA + Flow-DGPO
    testset: JVNV S2ST
  - name: AutoPCP
    value: 3.37
    system: EO-LoRA + Flow-DGPO
    testset: JVNV S2ST
  - name: SPK-SIM
    value: 0.751
    system: EO-LoRA + Flow-DGPO (SIM-o)
    testset: EMO-Change
  - name: WER
    value: 0.2
    system: EO-LoRA + Flow-DGPO
    testset: EMO-Change
  - name: Emo SIM
    value: 0.778
    system: EO-LoRA + Flow-DGPO
    testset: EMO-Change
  - name: Aro-Val SIM
    value: 0.914
    system: EO-LoRA + Flow-DGPO
    testset: EMO-Change
  - name: AutoPCP
    value: 3.60
    system: EO-LoRA + Flow-DGPO
    testset: EMO-Change
  - name: SMOS
    value: 2.69
    system: EO-LoRA + Flow-DGPO
    testset: JVNV S2ST
  - name: MOS
    value: 3.31
    system: EO-LoRA + Flow-DGPO (NMOS)
    testset: JVNV S2ST
  - name: EMOS
    value: 3.63
    system: EO-LoRA + Flow-DGPO
    testset: JVNV S2ST
  - name: SMOS
    value: 3.52
    system: EO-LoRA + Flow-DGPO
    testset: EMO-Change
  - name: MOS
    value: 3.58
    system: EO-LoRA + Flow-DGPO (NMOS)
    testset: EMO-Change
  - name: EMOS
    value: 3.50
    system: EO-LoRA + Flow-DGPO
    testset: EMO-Change
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/wan26b_interspeech.html"
related_concepts: [emotion-synthesis, fine-tuning, flow-matching, rlhf-speech, zero-shot-tts, subjective-evaluation]
related_papers: ["2025.acl-long.313", "2106.09685", "2504.02407", "2504.12867", "2105.14762", "2312.15185", "2506.21619", "2402.03300", "2210.02747", "2212.09748", "2212.04356"]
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
> **Chenchen Wan et al.** (Shanghai Jiao Tong University / Ping An Technology) · [→ Paper](https://www.isca-archive.org/interspeech_2026/wan26b_interspeech.html) · Demo: ✓ · Code: ?
>
> EO-LoRA adds three low-rank branches to a pretrained F5-TTS, one each for valence, arousal and dominance, and scales each branch per frame by its VAD value. An orthogonality loss keeps the branches apart, and a group-preference RL stage (Flow-DGPO) then improves emotion control. Training uses about 50 hours of emotional speech.

## Problem

Most emotional TTS systems control emotion with a few discrete categories. Categories cannot express intensity or a gradual change of emotion. Reference-prompt control entangles emotion with speaker traits and content prosody. Time-varying control within one utterance is harder still: the target emotion change can be smoothed away, or the output can drift towards the emotion of the prompt. EmoCtrl-TTS showed frame-level VAD (valence, arousal, dominance) control in zero-shot flow-matching TTS, but it needs very large emotional training resources (about 87k hours). The authors ask whether a pretrained flow-matching TTS model can learn continuous, time-varying emotion control from a small emotional corpus. They also ask whether reinforcement learning can strengthen that control.

## Method

The backbone is the pretrained F5-TTS Base checkpoint, a DiT conditional flow-matching model on mel spectrograms. Its weights stay frozen. In each adapted linear layer, EO-LoRA (Emotion Orthogonal LoRA) adds three parallel low-rank updates ΔW_k = A_k B_k for k in {V, A, D}. At frame t, each update is scaled by that frame's VAD value: h*_t = h_t W + Σ_k k_t · h_t ΔW_k. Constant VAD values give utterance-level control, and a VAD trajectory gives frame-level control, with no change to the backbone's input interface. The branches use rank 16 and α 32. They sit in the attention Value and Output projections and the feed-forward layers, adding about 10M trainable parameters. An ablation selected this injection location.

An orthogonality regularizer, L_orth, averages the normalized Frobenius inner product between the effective updates of the three branch pairs (V-A, V-D, A-D). A stop-gradient on the denominator keeps the scale stable. The inner products use an r×r trace form, so the full D×D updates are never built. B_k starts as a small random matrix, not zeros, because a zero start makes the normalized term numerically unstable.

![Figure 1: Overall architecture of EO-LoRA TTS. Left: training. The model takes noisy speech, a speech prompt, text, and a VAD sequence, and predicts the flow for reconstruction. EO-LoRA injects three V/A/D-aligned low-rank branches into selected linear layers. The dashed links indicate the orthogonality loss L orth applied between pairs of LoRA branches. Here h denotes the hidden representation, and h t in EO-LoRA refers to the t -th frame of h . Right: inference. A reference speech segment provides speaker identity and reference VAD sequence, and the model generates speech for the generated text under the VAD sequence.](assets/interspeech-2026-1798/figure-2.png)

Frame-level VAD targets come from a pretrained wav2vec2-based predictor fine-tuned on MSP-Podcast (0.5 s window, 0.30 s hop). The VAD values are interpolated to mel frames and normalized to [−0.5, 0.5]. Training has two stages:

- **Stage 1** is supervised fine-tuning with the flow-matching loss plus 0.05 · L_orth.
- **Stage 2** is Flow-DGPO, adapted from Direct Group Preference Optimization. For each condition, the model samples a group of 8 candidates (32 sampling steps) and scores each with a composite reward. The reward is 3 · Emo + 1 · SIM + 1 · (1 − WER). Emo is the similarity between the candidate's VAD sequence and the target VAD sequence, and all three terms are normalized to [0, 1]. The paper does not name the speaker or ASR models used inside the reward.

Flow-DGPO computes GRPO-style group-normalized advantages and splits candidates into preferred and non-preferred sets by the sign of the advantage. Each candidate is weighted by |advantage|. The objective is a sigmoid preference loss (β = 20) on the flow-matching loss margin against a frozen reference model. It lowers the flow-matching loss for preferred candidates and raises it for non-preferred ones. At inference, the model takes the target text, a reference speech prompt and a target VAD sequence, and solves the ODE.

## Key Results

Training uses EmoVoice-DB (about 40 h) and the English subset of ESD, listed as 40 + 10 hours in Table 1. Evaluation follows the EmoCtrl-TTS protocols on two sets. JVNV S2ST uses a Japanese emotional prompt with translated English text, so it tests cross-lingual transfer of emotion and speaker. EMO-Change uses RAVDESS prompts built by joining two same-text utterances with different emotions, so each prompt contains an emotion shift. EmoCtrl-TTS is not public. Its rows are copied from the EmoCtrl-TTS paper, and that system trains on about 87k hours (LibriLight 60k, in-house emotional 27k, laughter 460). The F5-TTS baseline is the authors' own: it is fine-tuned on the same 50 hours, with VAD as an extra input stream fused before the DiT.

Objective results (Table 1), per column:

| Metric | JVNV S2ST, top row | EO-LoRA + Flow-DGPO | EMO-Change, top row | EO-LoRA + Flow-DGPO |
|---|---|---|---|---|
| SIM-o ↑ | EmoCtrl-TTS (+) 0.497 | 0.449 | EO-LoRA + Flow-DGPO 0.751 | 0.751 |
| WER (%) ↓ | EmoCtrl-TTS (+) 3.2 | 4.1 | EmoCtrl-TTS 0.0 | 0.2 |
| AutoPCP ↑ | EmoCtrl-TTS (+) 3.50 | 3.37 | EO-LoRA + Flow-DGPO 3.60 | 3.60 |
| Emo SIM ↑ | EO-LoRA + Flow-DGPO 0.701 | 0.701 | EO-LoRA + Flow-DGPO 0.778 | 0.778 |
| Aro-Val SIM ↑ | EO-LoRA + Flow-DGPO 0.692 | 0.692 | EO-LoRA + Flow-DGPO 0.914 | 0.914 |

- **Against the F5-TTS fine-tuned baseline**, EO-LoRA without RL improves every column on both sets. On JVNV S2ST, WER falls from 8.4 to 4.9, Emo SIM rises from 0.632 to 0.688 and Aro-Val SIM from 0.601 to 0.679. On EMO-Change, WER falls from 7.1 to 0.6 and Aro-Val SIM rises from 0.837 to 0.905. The baseline's high WER on both sets suggests that fusing VAD at the input disrupts the pretrained model, so it is a weak reference point.
- **Against EmoCtrl-TTS** on cross-lingual JVNV S2ST, the proposed system has the higher emotion-trajectory scores (Emo SIM 0.701 vs 0.697, Aro-Val SIM 0.692 vs 0.647). EmoCtrl-TTS (+) keeps the higher speaker similarity, intelligibility and prosody similarity. The authors explain the gap by noting that the F5-TTS backbone has not seen Japanese. On EMO-Change, the proposed system leads on four of five columns. EmoCtrl-TTS keeps the lowest WER (0.0 vs 0.2).
- **Orthogonality ablation.** Without L_orth, emotion scores drop on both sets: EMO-Change Emo SIM falls from 0.753 to 0.708 and Aro-Val SIM from 0.905 to 0.843. On JVNV S2ST the no-L_orth variant has the lower WER (4.2 vs 4.9), so removing the regularizer is not worse on every column.
- **Flow-DGPO** improves all five objective columns over EO-LoRA on both sets. For example, JVNV S2ST WER falls from 4.9 to 4.1 and EMO-Change Emo SIM rises from 0.753 to 0.778.
- **Injection location (Table 3, EMO-Change).** v+o+ff gives the highest AutoPCP (3.51) and Emo SIM (0.753) and the highest Aro-Val SIM (0.905, against 0.903 and 0.900). The authors also report less stable optimization when q and k are adapted.

Subjective results (Table 2) come from 20 native English listeners rating 20 utterances on 5-point scales. They compare only the authors' three systems; EmoCtrl-TTS is not rated. EO-LoRA beats the fine-tuned F5-TTS baseline by margins well outside the 95% confidence intervals: JVNV S2ST EMOS 3.57 ± 0.13 vs 2.85 ± 0.12, and EMO-Change EMOS 3.41 ± 0.12 vs 2.82 ± 0.15. Flow-DGPO's further gains are small and fall inside overlapping intervals on every column, for example JVNV S2ST EMOS 3.63 ± 0.12 vs 3.57 ± 0.13. The listening test therefore does not separate Flow-DGPO from EO-LoRA. That is weaker than the paper's statement that adding Flow-DGPO "brings further gains".

## Novelty Assessment

The architectural contribution is the per-dimension LoRA design. Three control-scaled low-rank branches with a mutual orthogonality regularizer act as a frame-rate emotion interface inside a frozen flow-matching backbone. LoRA and VAD emotion conditioning are each established. The new part is using the adapter branches themselves as the control path, scaled frame by frame, with an orthogonality term to reduce cross-dimension interference. Flow-DGPO is an adaptation of an existing diffusion preference method (DGPO) to the flow-matching loss with a composite emotion, speaker and WER reward. It is closely related to earlier GRPO-style RL for flow-matching TTS such as F5R-TTS, so it is an incremental training-recipe contribution.

The evaluation is limited. The strongest external baseline is copied from its paper, not rerun, and the in-house baseline is weak. The L_orth ablation supports the regularizer's effect on emotion scores, but it reports no direct measure of branch disentanglement, such as varying one VAD dimension and measuring the others.

## Field Significance

Moderate. The paper shows that a small parameter-efficient adapter can add continuous, frame-level emotion control to a frozen zero-shot flow-matching TTS model from about 50 hours of emotional data. On the emotion-trajectory metrics it reaches or exceeds the reported numbers of a system trained on about 87k hours. It also adds one data point that group-preference RL on the flow-matching loss can improve controllability and intelligibility together in objective metrics, although the listening test cannot confirm the RL gain.

## Claims

- **supports:** Parameter-efficient adapters on a frozen pretrained flow-matching TTS backbone can learn continuous, time-varying emotion control from a few tens of hours of emotional speech.
  > *Evidence:* EO-LoRA (about 10M trainable parameters, trained on about 50 h of EmoVoice-DB and ESD English) beats an F5-TTS fine-tuned with VAD as an input stream on every objective column of both test sets. On EMO-Change it reaches Emo SIM 0.753 and Aro-Val SIM 0.905, against 0.685 and 0.822 reported for EmoCtrl-TTS trained on about 87k hours. *(§3.1, §3.3, Table 1)*
- **supports:** Injecting a continuous control signal by scaling adapter weights inside the backbone gives stronger control and intelligibility than fusing the same signal with the model's inputs.
  > *Evidence:* With the same data and backbone, input-fused VAD conditioning gives WER 8.4 and 7.1 and Aro-Val SIM 0.601 and 0.837 on JVNV S2ST and EMO-Change. EO-LoRA's in-weight VAD modulation gives WER 4.9 and 0.6 and Aro-Val SIM 0.679 and 0.905. Listener EMOS rises from 2.85 to 3.57 and from 2.82 to 3.41, outside the 95% confidence intervals. *(§3.1, §3.3, Tables 1-2)*
- **refines:** Separating emotion dimensions into distinct adapter branches helps controllability mainly when the branches are explicitly regularized to be orthogonal, and the choice of adapted projection layers matters.
  > *Evidence:* Removing the orthogonality loss lowers EMO-Change Emo SIM from 0.753 to 0.708 and Aro-Val SIM from 0.905 to 0.843, although JVNV S2ST WER improves from 4.9 to 4.2. Adapting value, output and feed-forward layers beats configurations that include query and key projections (AutoPCP 3.51 vs 3.34 and 3.39), and the q/k configurations train less stably. *(§3.3, Tables 1 and 3)*
- **supports:** Group-preference reinforcement learning on the flow-matching loss with a composite emotion, speaker-similarity and WER reward can improve emotion controllability in TTS without degrading intelligibility or speaker similarity.
  > *Evidence:* Flow-DGPO (group size 8, β 20, reward weights 3/1/1) improves all five objective metrics over EO-LoRA on both sets, for example JVNV S2ST WER from 4.9 to 4.1 and EMO-Change Emo SIM from 0.753 to 0.778. *(§2.2, §3.3, Table 1)*
- **complicates:** Objective gains from reward-model RL alignment in TTS can be too small to separate in a listening test of modest size.
  > *Evidence:* With 20 listeners and 20 utterances, Flow-DGPO's gains over EO-LoRA in SMOS, NMOS and EMOS fall inside overlapping 95% confidence intervals on both sets (for example JVNV S2ST EMOS 3.63 ± 0.12 vs 3.57 ± 0.13). Its objective emotion reward is also built from VAD similarity, the quantity that the Aro-Val SIM metric measures. *(§2.2, §3.2, Table 2)*

## Limitations and Open Questions

> [!warning]
> The strongest external comparison, EmoCtrl-TTS, is not rerun. Its numbers are copied from its own paper, so the comparison may differ in sampling, test construction and evaluation tools. The only rerun baseline is the authors' input-fused F5-TTS, which shows high WER (8.4 and 7.1) and is a weak reference point.

- **Possible metric-reward overlap.** The RL reward's emotion term is VAD-trajectory similarity. The only VAD predictor the paper describes is the wav2vec2 model that also produces the VAD conditioning and the Aro-Val SIM metric, so that metric may partly measure the reward signal. The reward's speaker and ASR models are not named, so their overlap with the SIM-o (WavLM) and WER (Whisper-large-v3) evaluators is unknown.
- **No human test of the RL gain or of time-varying control.** The listening test rates only the authors' three systems, and Flow-DGPO's gains in it are within the confidence intervals. Listeners do not judge whether an emotion change happens at the intended point in time.
- **Narrow data and evaluation.** Training covers about 50 hours of English emotional speech, and output is English only. The cross-lingual test uses only a Japanese prompt, and the backbone has no Japanese training, which the authors give as the reason for the speaker-similarity and WER gap. EMO-Change synthesizes a fixed text from constructed RAVDESS prompts.
- **Disentanglement is not measured directly.** The orthogonality loss is justified by downstream emotion scores, not by a test that varies one VAD dimension and measures the other two.
- **Missing details.** The paper gives no information about code release, total training steps, or the size of the RL training set. An audio demo page is linked.

## Wiki Connections

- [[emotion-synthesis|Emotion Synthesis]] — Contributes continuous, frame-level VAD emotion control through per-dimension adapter branches, evaluated on emotion-transition and cross-lingual emotion-transfer sets.
- [[fine-tuning|Fine-Tuning]] — The method adapts a frozen pretrained F5-TTS through a structured LoRA variant (about 10M parameters), with ablations on adapter placement and regularization.
- [[flow-matching|Flow Matching]] — Both the backbone and the RL stage are flow-matching specific: Flow-DGPO optimizes a preference loss on the flow-matching loss margin.
- [[rlhf-speech|RLHF Speech]] — Flow-DGPO is a group-preference RL alignment stage with an AI-feedback reward that combines emotion similarity, speaker similarity and WER.
- [[zero-shot-tts|Zero-Shot TTS]] — The system clones unseen speakers from JVNV and RAVDESS prompts and is evaluated with SIM-o and SMOS.
- [[subjective-evaluation|Subjective Evaluation]] — Reports SMOS, NMOS and EMOS from 20 native English listeners with 95% confidence intervals, which do not separate the RL stage from the base adapter.
- [[2025.acl-long.313|F5-TTS]] — The frozen backbone (Base checkpoint); a VAD-input fine-tuned F5-TTS is the main rerun baseline.
- [[2106.09685|LoRA]] — EO-LoRA splits the single LoRA update into three control-scaled, orthogonality-regularized branches.
- [[2504.02407|F5R-TTS]] — Earlier GRPO-style RL for flow-matching TTS, which Flow-DGPO extends towards emotion controllability.
- [[2402.03300|DeepSeekMath]] — The source of the GRPO group-normalized advantage that Flow-DGPO uses to split candidates.
- [[2504.12867|EmoVoice]] — Provides EmoVoice-DB, the main training corpus (about 40 h).
- [[2105.14762|ESD]] — The English subset of ESD is the second training corpus.
- [[2312.15185|emotion2vec]] — Supplies the frame-level emotion embeddings behind the Emo SIM metric.
- [[2506.21619|IndexTTS2]] — Cited as a discrete-category emotion control approach that this paper's continuous VAD interface is meant to go beyond.
