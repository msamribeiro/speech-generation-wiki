---
id: "interspeech-2026-2942"
title: "Unified Prosody Restoration Using Diffusion Models for Controllable Text-to-Speech Synthesis"
authors: ["Yuki Ito", "Junki Ohmura", "Hayato Futami", "Toshiyuki Sekiya", "Toshiyuki Kumakura"]
organization: "Sony Group Corporation"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS]
architecture: [diffusion, flow-matching]
conditioning: [text-conditioned, speaker-conditioned, emotion-conditioned, prosody-conditioned]
training: [supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["IH (in-house Japanese emotional speech, 31 h, 4 speakers, 4 styles)", "JVNV (verbal segments)"]
datasets_eval: ["IH (in-house) test set", "JVNV (verbal segments) test set"]
metrics:
  - name: F0-RMSE
    value: 162.1
    system: "Diff-U-B (unsupervised DPR, GibbsDDRM), log F0 RMSE in cents"
    testset: "IH, InpRef-S (averaged over degradation conditions)"
  - name: F0-RMSE
    value: 225.1
    system: "CVAE baseline, log F0 RMSE in cents"
    testset: "IH, InpRef-S (averaged over degradation conditions)"
  - name: F0-RMSE
    value: 55.0
    system: "Diff-S (supervised DPR), log F0 RMSE in cents"
    testset: "IH, Ref-S (averaged over degradation conditions)"
  - name: F0-RMSE
    value: 108.3
    system: "Det baseline, log F0 RMSE in cents"
    testset: "IH, Ref-S (averaged over degradation conditions)"
  - name: "PA-ER (pitch-accent symbol error rate, %)"
    value: 3.58
    system: "Diff-U-B (unsupervised DPR, GibbsDDRM)"
    testset: "IH, InpRef-S, synthesized speech"
  - name: F0-RMSE
    value: 176.5
    system: "Diff-U-B (unsupervised DPR, GibbsDDRM), log F0 RMSE in cents"
    testset: "JVNV, InpRef-S"
  - name: "Prosodic naturalness (deduction-based 1-5 scale)"
    value: 4.74
    system: "Diff-U-B (unsupervised DPR, GibbsDDRM), 95% CI ±0.08"
    testset: "IH 32-utterance subset, InpRef-S (r, σG) = (0.5, 12)"
  - name: "Prosodic naturalness (deduction-based 1-5 scale)"
    value: 4.35
    system: "Diff-U-NB (unsupervised DPR, DDRM), 95% CI ±0.12"
    testset: "IH 32-utterance subset, InpRef-A (r, l_win) = (0.5, 20)"
  - name: "Prosodic naturalness (deduction-based 1-5 scale)"
    value: 4.86
    system: "GT prosody (backbone TTS with ground-truth prosody), 95% CI ±0.06"
    testset: "IH 32-utterance subset"
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/ito26_interspeech.html"
related_concepts: [prosody-control, diffusion-tts, subjective-evaluation]
related_papers: ["2006.04558", "1905.09263", "2309.03199", "2010.05646", "2106.06103", "interspeech-2025-1940", "2106.07447"]
field_significance:
  level: "low"
  type: [architectural-novelty]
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
> **Yuki Ito et al.** (Sony Group Corporation) · [→ Paper](https://www.isca-archive.org/interspeech_2026/ito26_interspeech.html) · Demo: ? · Code: ?
>
> Treats the recovery of frame-level pitch, voiced/unvoiced flags and energy from partial, coarse, or partial-and-coarse user input as one linear inverse problem, and solves five such tasks with a single diffusion prosody model, trained either on simulated degradations or on clean prosody with DDRM/GibbsDDRM inverse-problem samplers at inference.

## Problem

Controllable TTS systems conditioned on explicit frame-level prosody (pitch, V/UV flags, energy) allow fine control, which matters for expressive and emotional speech. Writing frame-level contours by hand is a heavy burden. In a pitch-accent language such as Japanese, contours that break accent regularities also hurt naturalness and intelligibility. Prior work predicts prosody from simplified input, either partial prosody (inpainting) or smoothed sketches, but each method targets one use case. These methods also predict phoneme-averaged prosody, which discards variation within phonemes. No single model handles the range of simplified inputs a user might give.

## Method

The paper defines degraded prosody as F^(deg) = H ⊛ F + Z, where F holds the three frame-level prosody streams, H is a per-feature degradation matrix and Z is observation noise. The structure of H defines five tasks:

- **Inpainting (Inp):** binary diagonal mask with block-wise masking. This task comes from prior work.
- **Refinement from smoothed prosody (Ref-S):** Toeplitz Gaussian-smoothing matrix. This task comes from prior work.
- **Refinement from piecewise-averaged prosody (Ref-A):** block-diagonal averaging matrix. This task is new and gives segment-level control.
- **InpRef-S and InpRef-A:** masking composed with smoothing or averaging. These tasks are new and let users give coarse values only for target segments.

In the refinement tasks, V/UV flags are treated as fully unobserved.

The diffusion-based prosody restorer (DPR) restores prosody only, not audio. It has two parts:

- **Context encoder:** a Transformer text encoder that maps phoneme-and-accent symbols, speaker and style (emotion) IDs, and duration to frame-level context through a length regulator.
- **Score estimator:** a 1D U-Net that takes noisy prosody, the diffusion time and the conditioning features.

Both DPR variants are trained as continuous-time score-based diffusion models with a linear log-SNR schedule (12 to -12) and use 64 inference steps.

- **Supervised DPR (Diff-S):** at each step it samples one of the five tasks and its degradation parameters, then simulates the degradation. It is conditioned on F^(deg) and on a frame-level degradation-ID embedding (masked, clean, smoothed or averaged). Inference uses an Euler ODE solver.
- **Unsupervised DPR:** trained only as a context-conditional prior on clean prosody. Degradations are handled at inference. For non-blind tasks with known H (Inp, Ref-A, InpRef-A), Diff-U-NB uses the DDRM sampler, which updates the noisy state in the SVD space of H. For the blind smoothing tasks (Ref-S, InpRef-S), Diff-U-B uses GibbsDDRM. This sampler alternates between restoration and Langevin updates of per-feature smoothing kernels, regularized by a smoothness prior. The kernels are initialized by running DDRM in parallel over Gaussian candidates and keeping the one with the lowest observation error. The authors call this setting more precisely semi-blind, because the kernel parameterization assumes the degradation is a smoothing.

The restored prosody drives a separate backbone TTS model, a FastSpeech 2-based acoustic model. It is modified to take V/UV as an extra variance and speaker and style IDs as global conditions. Its Transformer decoder is replaced by a conditional flow matching decoder, and a HiFi-GAN vocoder produces the waveform. Features are computed at 22.05 kHz with a 256-sample hop, and pitch is extracted with pYIN. Ground-truth durations are used for all restorers in training and evaluation. Model size is not reported.

![Figure 2: Inference pipeline of the proposed system. LR: length regulator in [1], Emb: embedding operation.](assets/interspeech-2026-2942/figure-8.png)

## Key Results

The evaluation uses two Japanese emotional corpora: an in-house corpus (IH; 31 h, four professional speakers, neutral, happy, angry and sad styles, 128 test utterances) and the verbal segments of JVNV (96 test utterances). There are two non-diffusion baselines trained on the same simulated degradations. **Det** is a deterministic Transformer that extends the DrawSpeech sketch-to-contour predictor. **CVAE** is a conditional VAE with frame-level latents. Diff-U-NB on the blind tasks (Ref-S, InpRef-S) has the true degradation and is an oracle, not a proposed system.

On IH (Table 1, averaged over degradation settings), the DPRs lower log F0 RMSE in every task:

| Task | Best baseline (log F0 RMSE, cents) | Best proposed DPR (log F0 RMSE, cents) |
|------|------------------------------------|----------------------------------------|
| InpRef-S | CVAE 225.1 | Diff-U-B 162.1 |
| InpRef-A | Det 216.6 | Diff-S 184.2 |
| Inp | CVAE 278.0 | Diff-S 253.9 |
| Ref-S | Det 108.3 | Diff-S 55.0 |
| Ref-A | Det 107.2 | Diff-S 65.3 |

The clearest effect on synthesized speech is accent preservation. Phoneme error rates (P-ER) are close across methods (2.20 to 2.98%). The baselines have pitch-accent symbol error rates (PA-ER) of 4.40 to 5.83%, while the proposed DPRs reach 3.46 to 4.52%. Diff-U-B on InpRef-S reaches 3.58%, which is below the 3.90% of the backbone synthesized with ground-truth prosody. MCD and SpeechBERTScore also favour the DPRs in every task.

The gains are not uniform:

- **Inpainting:** the margins are small. Diff-U-NB's energy RMSE (4.93) equals CVAE's.
- **Log F0 1-Wasserstein distance:** Det is lower than both supervised and unsupervised DPRs on InpRef-A (1.18 vs 1.59) and Inp (2.28 vs 3.38 and 4.09). Det is also lower than Diff-S on InpRef-S (1.38 vs 2.30).
- **Supervised vs unsupervised:** among non-oracle systems, the supervised Diff-S has lower log F0 RMSE than the unsupervised DPR in four of five tasks. The unsupervised Diff-U-B has the lowest value only on InpRef-S. The authors summarize this as "comparable".

JVNV (Table 2, log F0 and energy RMSE only) follows the same pattern. For example, on InpRef-S Diff-U-B scores 176.5 cents against 275.8 for CVAE and 283.2 for Det.

In the listening test, six professional Japanese annotators rated a 32-utterance IH subset (Table 3). They used a deduction-based prosodic-naturalness scale, max(5 − 2·major − minor, 1), under two heavy degradations:

- **InpRef-S (r = 0.5, σG = 12):** Diff-U-B scores 4.74 ± 0.08, close to ground-truth prosody at 4.86 ± 0.06 with overlapping 95% CIs. Diff-S scores 4.21 ± 0.15, and the baselines score 3.36 to 3.48.
- **InpRef-A (r = 0.5, l_win = 20):** Diff-U-NB scores 4.35 ± 0.12 and Diff-S 4.22 ± 0.13. The baselines score 3.49 to 3.55.

## Novelty Assessment

The new parts are the framing and the unsupervised solver. The framing puts inpainting, smoothing-based refinement and averaging-based refinement under one linear-inverse-problem formulation, and three of the five tasks (Ref-A, InpRef-S, InpRef-A) are new. The unsupervised solver applies DDRM and GibbsDDRM, which come from image restoration, to frame-level prosody. Here the blind smoothing kernel is estimated jointly with the contour. The supervised DPR is a fairly direct conditional diffusion model trained on randomized simulated degradations. The architecture (Transformer context encoder, 1D U-Net score estimator) is standard.

The baselines are reasonable but limited to two in-house reimplementations. MICVAE, the closest prior inpainting system, was excluded after preliminary tests. No external diffusion or flow prosody predictor is compared. The objective metrics average over many degradation settings, and only two settings get a listening test.

## Field Significance

Low: the paper shows that one diffusion prior over frame-level prosody, combined with inverse-problem samplers, can serve several kinds of simplified user prosody input without task-specific training. It also gives evidence, through accent-symbol error rates, that a generative prior keeps the accent structure of a pitch-accent language intact under heavy degradation. The evidence is limited to Japanese emotional speech, mostly in-house data, and ground-truth durations, so it is a narrow step for prosody-editing interfaces rather than a general advance.

## Claims

- **supports:** A diffusion prior over frame-level prosody, conditioned on linguistic context, restores natural contours from partial or coarse user input more accurately than deterministic or VAE-based predictors.
  > *Evidence:* Across all five restoration tasks on the in-house Japanese corpus, the best proposed DPR has lower log F0 RMSE than both the deterministic Transformer and CVAE baselines (e.g. Ref-S: Diff-S 55.0 vs Det 108.3 cents). In the listening test, prosodic naturalness rises from 3.36 to 3.55 for the baselines to 4.21 to 4.74 for the DPRs. *(§4.2, Table 1, Table 3)*
- **supports:** Generative prosody models keep the accent structure of pitch-accent languages better than regression-style predictors when the input contour is degraded, even when segmental intelligibility is unaffected.
  > *Evidence:* Phoneme error rates of synthesized speech are similar across all methods (2.20 to 2.98%), but the baselines' pitch-accent symbol error rates (4.40 to 5.83%) exceed the DPRs' (3.46 to 4.52%), measured with a HuBERT-Conformer accent estimator. *(§4.1, §4.2, Table 1)*
- **refines:** A prosody model trained only on clean data can handle unseen input degradations at inference through linear-inverse-problem samplers, reaching accuracy close to a model trained on the degradations, though not uniformly better.
  > *Evidence:* The unsupervised DPR (DDRM for known degradations, GibbsDDRM for blind smoothing) has the lowest log F0 RMSE on InpRef-S (162.1 vs 181.7 cents for supervised Diff-S) and higher prosodic naturalness there (4.74 ± 0.08 vs 4.21 ± 0.15). The supervised model has lower log F0 RMSE on the other four tasks (e.g. Ref-S 55.0 vs 70.3). *(§3.3, §4.2, Table 1, Table 3)*
- **complicates:** Lower frame-wise contour error from a generative prosody restorer does not imply a better match to the ground-truth pitch distribution.
  > *Evidence:* On the in-house corpus, the deterministic baseline has a lower log F0 1-Wasserstein distance than every proposed DPR on InpRef-A (1.18 vs 1.59) and Inp (2.28 vs 3.38 and 4.09), and lower than Diff-S on InpRef-S (1.38 vs 2.30), although the DPRs have lower log F0 RMSE on all three tasks. *(§4.2, Table 1)*
- **complicates:** For pure inpainting of masked prosody segments, the advantage of diffusion restorers over non-generative predictors is small.
  > *Evidence:* On Inp, the best DPR log F0 RMSE is 253.9 cents against 278.0 for CVAE (in-house), energy RMSE of Diff-U-NB equals CVAE (4.93), and on JVNV the energy RMSE gap is 7.60 vs 7.69. The margins are much larger on the refinement tasks. *(§4.2, Table 1, Table 2)*

## Limitations and Open Questions

> [!warning]
> All restorers use ground-truth phoneme durations in training and evaluation, so duration is never restored and the reported accuracy assumes perfect timing. All synthesized-speech metrics and the listening test use only the in-house corpus (four speakers, Japanese).

- The restorer only covers pitch, V/UV and energy; durations come from ground truth rather than from a prediction or from user input.
- Japanese only; the accent-preservation evidence is specific to a pitch-accent language and relies on an internal accent-symbol estimator and internally annotated phoneme-and-accent input.
- The listening test covers two settings (InpRef-S and InpRef-A at 50% masking) with six annotators on 32 utterances, on a custom deduction-based scale rather than standard MOS. No statistical test beyond 95% confidence intervals is reported.
- The claim that simplified input reduces user burden is untested; the authors leave a human-in-the-loop study to future work.
- The "blind" GibbsDDRM setting assumes the degradation is a smoothing kernel (semi-blind), and inference costs (64 steps plus 200 Langevin iterations per alternating step, plus parallel DDRM runs for kernel initialization) are not reported.
- Neither code nor audio samples are linked in the paper.

## Wiki Connections

- [[prosody-control|Prosody Control]] — Provides a unified restorer that converts partial, coarse or partial-and-coarse user prosody into full frame-level pitch, V/UV and energy contours for a prosody-controllable TTS backbone.
- [[diffusion-tts|Diffusion TTS]] — Uses a score-based diffusion model in the prosody domain (not the acoustic domain), trained supervised on simulated degradations or as a clean prior with DDRM/GibbsDDRM inverse-problem samplers.
- [[subjective-evaluation|Subjective Evaluation]] — Evaluates restored prosody with six professional annotators on a deduction-based prosodic-naturalness scale that counts major and minor prosodic errors.
- [[2006.04558|FastSpeech 2]] — The backbone acoustic model is FastSpeech 2-based, extended with a V/UV variance, speaker and style IDs, and a flow matching decoder.
- [[1905.09263|FastSpeech]] — Its length regulator expands phoneme-level context to frame level in the context encoder and backbone.
- [[2309.03199|Matcha-TTS]] — Cited as the source of the conditional flow matching decoder that replaces the FastSpeech 2 decoder in the backbone, and of the 1D U-Net design used for the score estimator.
- [[2010.05646|HiFi-GAN]] — The vocoder of the backbone TTS model.
- [[interspeech-2025-1940|Stochastic Prosody Modeling]] — Cited as prior work on stochastic prosody modeling that motivates using a generative model for prosody restoration.
- [[2106.06103|VITS]] — Cited among prior generative approaches that model pitch, energy or duration stochastically.
- [[2106.07447|HuBERT]] — A pre-trained Japanese HuBERT-large inside the internal accent-symbol estimator used to measure pitch-accent error rates.
