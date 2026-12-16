---
id: "interspeech-2026-1242"
title: "TC-DBI: A Plug-and-Play Trajectory Confidence-Guided Dynamic Block Inference Strategy for Speech Synthesis with Continuous Block Flow Matching"
authors: ["Ren Wang", "Zhiyu Cui", "Shun Lei", "Jiawei Jin", "Dongfu Song", "Zhiyong Wu"]
organization: "Tsinghua University / Ant Group"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [flow-matching, VAE]
conditioning: [text-conditioned, zero-shot, prompt-conditioned, multilingual]
training: [supervised]
model_size: "not reported (22-layer DiT, hidden dimension 1024, 16 heads)"
codec_used: "VoxCPM VAE (frozen; 44.1 kHz waveform to 25 Hz continuous latents)"
datasets_train: ["Emilia (Chinese and English subsets, ~100k hours)"]
datasets_eval: ["Seed-eval (seed-test-zh)", "Seed-eval (seed-test-en)"]
metrics:
  - name: WER
    value: "1.568%"
    system: BFM with TC-DBI (tau = 0.75)
    testset: seed-test-zh
  - name: SPK-SIM
    value: 0.753
    system: BFM with TC-DBI (tau = 0.75)
    testset: seed-test-zh
  - name: MOS
    value: "3.809 ± 0.157 (N-MOS)"
    system: BFM with TC-DBI (tau = 0.75)
    testset: seed-test-zh
  - name: WER
    value: "1.798%"
    system: BFM with TC-DBI (tau = 0.75)
    testset: seed-test-en
  - name: SPK-SIM
    value: 0.676
    system: BFM with TC-DBI (tau = 0.75)
    testset: seed-test-en
  - name: MOS
    value: "3.973 ± 0.134 (N-MOS)"
    system: BFM with TC-DBI (tau = 0.75)
    testset: seed-test-en
  - name: WER
    value: "1.628%"
    system: BFM fixed block (reproduced baseline)
    testset: seed-test-zh
  - name: WER
    value: "1.921%"
    system: BFM fixed block (reproduced baseline)
    testset: seed-test-en
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/wang26v_interspeech.html"
related_concepts: [flow-matching, zero-shot-tts, multilingual-tts, subjective-evaluation]
related_papers: ["2509.24650", "2412.10117", "2025.acl-long.313", "2409.00750", "2406.05551", "2507.22746", "1712.05884", "2301.02111", "2406.02430", "2409.03283", "2407.05407", "2505.17589", "2401.07333", "2403.16973", "2006.04558", "2304.09116", "2403.03100", "2406.18009"]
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
> **Ren Wang et al.** (Tsinghua University / Ant Group) · [→ Paper](https://www.isca-archive.org/interspeech_2026/wang26v_interspeech.html) · Demo: ✓ · Code: ?
>
> Turns the straightness of each frame's ODE sampling path into a training-free confidence score, and uses it at inference to cut a block flow matching TTS block at its first unreliable frame and regenerate the rest with the reliable prefix as fresh context, so the effective block size adapts to local difficulty without retraining.

## Problem

Block flow matching TTS generates speech block by block: blocks are produced autoregressively, while all frames inside a block are generated in parallel by an ODE solver. The block size is fixed at inference, which ignores the uneven difficulty of speech. Fast phonetic transitions and prosodically complex regions need strong context, while steady segments do not. A small block gives better conditioning but loses parallelism; a large block is efficient but can give unstable velocity estimates in hard regions, and errors then propagate into later blocks. Confidence-guided adaptive blocks exist for discrete block-wise models, which can use token probabilities, but continuous ODE sampling exposes no explicit probability. The paper asks whether the geometry of the sampling trajectory can serve as that missing reliability signal *(§1)*.

## Method

**Backbone.** The authors reproduce a block flow matching (BFM) TTS model because no public BFM model at their training scale exists. A frozen pretrained VAE (the VoxCPM VAE) compresses 44.1 kHz waveforms into 25 Hz continuous latents. A 22-layer Diffusion Transformer (DiT; hidden dimension 1024, 16 heads) predicts the flow for the current block, conditioned on the previously generated blocks, the text and a reference latent from the prompt audio. Training uses conditional flow matching with optimal-transport (linear) interpolation and an independent noise level per block, with a block size of 32 frames. During training the history is ground truth; at inference it is the model's own generated blocks. End-of-Prediction (EOP) frames are appended to the latents and modelled under the same flow objective, so generation stops when EOP is detected. The model is trained on about 100k hours of Chinese and English speech from Emilia on 16 A100 GPUs for about two weeks; inference uses 32 ODE steps *(§2.1, §2.2, §3.1)*. The parameter count is not reported.

**Trajectory Confidence (TC).** Under ideal optimal-transport interpolation, each frame should travel a straight line from noise to data. For frame *k*, TC is the straight-line distance from the first to the last of the S solver points, divided by the total path length travelled across the steps (plus a small ε). It lies in (0, 1], and values near 1 mean a straight, consistent trajectory. Curved paths indicate velocity predictions that change across steps, which the authors read as model uncertainty. TC costs nothing extra: it is computed from the trajectory points the solver already produces *(§2.3)*.

**TC-Guided Dynamic Block Inference (TC-DBI).** At each stage the model generates a candidate block of maximum length L_max as usual, then computes TC for every frame. With a threshold τ, the truncation point is the first frame whose TC falls below τ, kept at no less than position 2 so that at least one frame is accepted per iteration. Without that rule, an unchanged context could reproduce the same rejected trajectory forever. Frames before the cut are appended to the output; the low-confidence suffix is discarded, and generation resumes from the cut with the accepted prefix as updated context. Blocks therefore stay long where trajectories are straight and shrink where they bend. The method needs no retraining or architectural change; the default threshold is τ = 0.75 *(§2.4, §3.1)*.

![Figure 1: Overview of Our Method: (a) Our reproduced Block Flow Matching architecture; (b) Details of TC-DBI.](assets/interspeech-2026-1242/figure-2.png)

## Key Results

Evaluation uses Seed-eval (seed-test-zh and seed-test-en): WER with Paraformer-zh (Chinese) and Whisper-large-v3 (English), speaker similarity (SIM) from a fine-tuned WavLM-large, and naturalness MOS (N-MOS) from 15 experienced listeners on 10 utterances per language. Baselines are CosyVoice 2, F5-TTS, MaskGCT and the authors' fixed-block BFM. The paper does not say whether the baseline WER and SIM values were re-measured or taken from published results *(§3.2.1)*.

| System | zh WER ↓ | zh SIM ↑ | zh N-MOS ↑ | en WER ↓ | en SIM ↑ | en N-MOS ↑ |
|---|---|---|---|---|---|---|
| CosyVoice 2 | 1.504% | 0.752 | 3.391 ± 0.149 | 2.634% | 0.658 | 3.700 ± 0.129 |
| F5-TTS | 1.640% | 0.760 | 3.509 ± 0.137 | 1.830% | 0.672 | 3.545 ± 0.144 |
| MaskGCT | 2.330% | 0.773 | 3.191 ± 0.148 | 3.936% | 0.715 | 3.409 ± 0.136 |
| BFM (fixed block) | 1.628% | 0.764 | 3.673 ± 0.123 | 1.921% | 0.676 | 3.727 ± 0.145 |
| BFM + TC-DBI | 1.568% | 0.753 | 3.809 ± 0.157 | 1.798% | 0.676 | 3.973 ± 0.134 |

*(Table 1)*

- **Effect of TC-DBI on its own backbone.** Compared with fixed-block BFM, WER drops from 1.628% to 1.568% (zh) and from 1.921% to 1.798% (en). N-MOS rises from 3.673 to 3.809 (zh) and from 3.727 to 3.973 (en). SIM falls slightly on zh (0.764 to 0.753) and is unchanged on en (0.676). The zh N-MOS intervals overlap (3.809 ± 0.157 against 3.673 ± 0.123); the en intervals overlap only narrowly (3.973 ± 0.134 against 3.727 ± 0.145). The paper does not say what the ± values represent *(Table 1)*.
- **Against the other systems.** BFM + TC-DBI has the lowest en WER (1.798% against F5-TTS 1.830%). On zh its WER is second to CosyVoice 2 (1.504%). It has the highest N-MOS point estimates on both sets. MaskGCT has the highest SIM on both sets (0.773 / 0.715). The authors call the result "the most balanced performance", not the best on every metric *(§3.2.1, Table 1)*.
- **TC predicts errors.** Each utterance is scored by its minimum frame TC. Filtering utterances below a threshold enriches recognition errors (WER > 0): the global error rate is 21.36%, and the subset below 0.65 has a 35.0% error rate (1.64×). The rate falls back toward the global level as the threshold relaxes to 0.85 and above *(§3.2.2, Figure 3)*.
- **Threshold ablation.** Every tested τ lowers WER relative to the fixed block. τ = 0.75 gives the lowest WER on both sets at 1.08× relative RTF. τ = 0.65 already lowers en WER to 1.810% at 1.00× RTF, with little change on zh (1.621%). τ = 0.80 raises relative RTF to 1.63× while WER gets worse again (1.608% / 1.876%). τ = 0.70 and above lowers zh SIM to 0.753–0.754. RTF is reported only relative to the fixed-block baseline; no absolute RTF is given *(§3.2.3, Table 2)*.

| τ | Rel. RTF | zh WER | zh SIM | en WER | en SIM |
|---|---|---|---|---|---|
| 0 (fixed block) | 1.00× | 1.628% | 0.764 | 1.921% | 0.676 |
| 0.65 | 1.00× | 1.621% | 0.764 | 1.810% | 0.676 |
| 0.70 | 1.01× | 1.619% | 0.753 | 1.839% | 0.676 |
| 0.75 | 1.08× | 1.568% | 0.753 | 1.798% | 0.676 |
| 0.80 | 1.63× | 1.608% | 0.754 | 1.876% | 0.675 |

*(Table 2)*

- **Regeneration raises confidence.** Among frames originally below τ = 0.75, more than 90% exceed the threshold after truncation and regeneration, and nearly half exceed 0.85 *(§3.2.4, Figure 4)*.

## Novelty Assessment

The new part is the inference procedure. Using trajectory straightness as a per-frame reliability signal for continuous flow matching TTS, and using it to set block boundaries at inference, is the contribution. Confidence-driven adaptive blocks were already used for discrete block diffusion (token probabilities), and trajectory geometry had been used for ODE step scheduling. The paper combines the two ideas for continuous block-wise speech generation. The backbone is a reproduction of existing block flow matching designs (of the kind used by ARDiT and DragonFM) on a VoxCPM VAE, so it is not new. The method is simple (a ratio of path lengths plus truncate-and-resume) and needs no training, which makes it cheap to try. The evidence, however, comes from one model, and the gains are small.

## Field Significance

moderate — The paper offers a training-free reliability signal, computed from solver states already available, for continuous flow matching TTS, filling the gap left by missing token probabilities in ODE sampling. It shows that this signal enriches recognition errors and that truncating and regenerating low-confidence suffixes improves WER and naturalness on one reproduced block flow matching model. The improvements are modest and come from a single backbone. The paper is best read as a proof of concept for confidence-guided decoding in continuous block-wise generators, not as an established gain.

## Claims

- **supports:** In flow matching speech generation, the straightness of a frame's ODE sampling trajectory can serve as a training-free confidence signal that is associated with generation errors.
  > *Evidence:* Ranking Seed-eval utterances by minimum frame trajectory confidence, those below 0.65 have a 35.0% rate of WER > 0, against a 21.36% global rate (1.64×). The enrichment shrinks as the threshold relaxes toward 0.85. *(§3.2.2, Figure 3)*
- **supports:** Block-wise autoregressive flow matching TTS can benefit from adapting the effective block size at inference, by discarding low-confidence suffixes and regenerating them with the reliable prefix as context, without retraining.
  > *Evidence:* On a reproduced block flow matching model, TC-DBI lowers WER from 1.628% to 1.568% (zh) and from 1.921% to 1.798% (en), and raises N-MOS from 3.673 to 3.809 (zh) and from 3.727 to 3.973 (en). More than 90% of regenerated sub-threshold frames rise above the threshold. *(§3.2.1, §3.2.4, Table 1, Figure 4)*
- **complicates:** The rejection threshold in confidence-guided regeneration trades intelligibility against compute, and stricter rejection does not keep improving quality.
  > *Evidence:* Relative RTF grows from 1.00× (τ = 0.65) to 1.08× (τ = 0.75) and 1.63× (τ = 0.80). WER is lowest at τ = 0.75 on both test sets and gets worse again at 0.80 (1.608% zh, 1.876% en). *(§3.2.3, Table 2)*
- **complicates:** Inference-time robustness gains in zero-shot TTS can come with a small loss of speaker similarity.
  > *Evidence:* With TC-DBI at τ ≥ 0.70, zh SIM falls from 0.764 to 0.753–0.754, while en SIM stays at 0.675–0.676. *(§3.2.3, Table 1, Table 2)*

## Limitations and Open Questions

> [!warning] Single reproduced backbone, small and uncertain gains
> All evidence comes from one block flow matching model the authors reproduced themselves; TC-DBI is not tested on any other block-wise or continuous generator. WER gains are small (0.06 points on zh, 0.12 points on en). The zh N-MOS improvement lies within overlapping ± intervals, from a 15-listener test on only 10 utterances per language.

- **Efficiency is reported only in relative terms.** RTF is normalized to the fixed-block baseline. No absolute RTF or latency is given, so the cost of the regeneration loop on real hardware is unclear.
- **The confidence proxy is validated against a coarse signal.** TC is validated only through enrichment of WER > 0 at the utterance level. No frame-level check links low-TC frames to specific audible errors or prosody problems.
- **No comparison with alternative inference strategies.** Smaller fixed blocks, other adaptive-block or confidence-based decoding methods, and more ODE steps are not compared at matched compute.
- **Baseline provenance is not stated.** The paper does not say whether the WER and SIM numbers for CosyVoice 2, F5-TTS and MaskGCT were re-measured under its own evaluation setup.
- **The threshold needs tuning.** τ = 0.75 is chosen from the same Seed-eval test sets used for the main results, and the best threshold may depend on the backbone and the number of ODE steps.
- **No code release is mentioned.** An audio-sample page is provided.

## Wiki Connections

- [[flow-matching|Flow Matching]] — Proposes a training-free inference procedure for block-wise conditional flow matching that reads per-frame ODE trajectory straightness as a confidence score.
- [[zero-shot-tts|Zero-Shot TTS]] — Evaluated on prompt-based voice cloning on Seed-eval, where TC-DBI improves WER and N-MOS but lowers Chinese speaker similarity slightly.
- [[multilingual-tts|Multilingual TTS]] — The reproduced backbone is trained on Chinese and English Emilia data and evaluated on both seed-test-zh and seed-test-en.
- [[subjective-evaluation|Subjective Evaluation]] — Reports naturalness MOS from 15 experienced listeners on 10 utterances per language, with overlapping intervals on Chinese.
- [[2509.24650|VoxCPM]] — Supplies the frozen VAE that maps 44.1 kHz audio to the 25 Hz continuous latents the block flow matching model generates.
- [[2406.05551|ARDiT]] — Cited as a representative block flow matching TTS design of the kind the paper reproduces and decodes with TC-DBI.
- [[2507.22746|DragonFM (Next Tokens Denoising)]] — Cited as a second representative block flow matching speech system that motivates the fixed-block-size problem.
- [[2412.10117|CosyVoice 2]] — Baseline; has the lowest Chinese WER (1.504%) in Table 1, ahead of BFM with TC-DBI.
- [[2025.acl-long.313|F5-TTS]] — Non-autoregressive flow matching baseline, close to TC-DBI on English WER (1.830% against 1.798%).
- [[2409.00750|MaskGCT]] — Masked generative baseline with the highest speaker similarity on both test sets but the highest WER.
