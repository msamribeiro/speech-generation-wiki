---
id: "interspeech-2026-2412"
title: "Improving Flow Matching based Text-to-Speech with Dual-Model Preference Optimization and Classifier-Free Guidance"
authors: ["Minchuan Chen", "Chenchen Wan", "Junjie Li", "Peng Qi", "Shaojun Wang", "Jing Xiao"]
organization: "Ping An Technology / Shanghai Jiao Tong University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [flow-matching]
conditioning: [text-conditioned, zero-shot, prompt-conditioned, multilingual]
training: [supervised, RLHF]
model_size: "158M params per model (F5-TTS Small; two such models at inference)"
codec_used: "none (mel-spectrogram with pretrained Vocos vocoder)"
datasets_train: ["WenetSpeech4TTS Premium", "LibriTTS", "internal multi-speaker dataset (DT1 preference pairs)", "DeepSeek-generated texts with self-generated audio (DT2, DT3 preference pairs)"]
datasets_eval: ["Seed-TTS-eval test-zh", "Seed-TTS-eval test-en"]
metrics:
  - name: WER
    value: 2.87
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-zh (Table 1)"
  - name: WER
    value: 4.24
    system: "Baseline (F5-TTS Small)"
    testset: "Seed-TTS test-zh (Table 1)"
  - name: SPK-SIM
    value: 0.634
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-zh (Table 1)"
  - name: UTMOS
    value: 2.728
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-zh (Table 1)"
  - name: CMOS
    value: -0.28
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-zh, relative to ground truth (Table 1)"
  - name: SMOS
    value: 3.71
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-zh (Table 1)"
  - name: WER
    value: 2.38
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-en (Table 1)"
  - name: WER
    value: 3.46
    system: "Baseline (F5-TTS Small)"
    testset: "Seed-TTS test-en (Table 1)"
  - name: SPK-SIM
    value: 0.625
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-en (Table 1)"
  - name: UTMOS
    value: 3.916
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-en (Table 1)"
  - name: CMOS
    value: -0.19
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-en, relative to ground truth (Table 1)"
  - name: SMOS
    value: 3.85
    system: "PA-Dual (w/ DT3)"
    testset: "Seed-TTS test-en (Table 1)"
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/chen26y_interspeech.html"
related_concepts: [rlhf-speech, flow-matching, zero-shot-tts, multilingual-tts, subjective-evaluation]
related_papers: ["2025.acl-long.313", "2406.02430", "2504.02407", "2025.acl-long.598", "2207.12598", "2406.18009", "2306.15687", "2312.15821", "2210.02747", "2301.02111", "2407.05407", "2412.10117", "2402.03300", "1904.02882", "2306.00814", "2212.04356", "2204.02152"]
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
> **Minchuan Chen et al.** (Ping An Technology / Shanghai Jiao Tong University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/chen26y_interspeech.html) · Demo: ✓ · Code: ?
>
> Splits DPO for a flow-matching TTS model into two separately trained models, one for preferred and one for dispreferred outputs, and combines them at sampling time through a classifier-free-guidance-style rule with an optimized scale and zero-init.

## Problem

Flow-matching TTS models are trained with a regression objective that does not match the metrics used to judge them (intelligibility, speaker similarity, naturalness). Their outputs also vary in quality across samples for the same input. Preference optimization such as DPO can close this gap, but it usually tunes a single model to both raise preferred outputs and push down dispreferred ones. The authors argue that this creates parameter conflict: one set of weights must compromise between two opposing targets. Standard classifier-free guidance (CFG) also contrasts only conditional and unconditional predictions, so it cannot use preference information at sampling time (§1, §2.2, §3).

## Method

The base model is F5-TTS Small: a flow-matching Diffusion Transformer trained on text-guided speech infilling, with 18 DiT layers, 12 attention heads, 768-dim embeddings and a 4-layer, 512-dim ConvNeXt V2 text module (158M parameters). The authors pretrain it themselves for 600K updates on WenetSpeech4TTS Premium (945 h Mandarin) and LibriTTS (about 585 h English). Inference uses the Euler ODE solver, sway sampling (coefficient -1.0), 32 NFE and a pretrained Vocos vocoder (§3, §4.1).

**Dual-model preference optimization.** Two copies of the pretrained model act as a preferred model and a dispreferred model, both initialized from the same reference model. Following CHATS (a text-to-image method), the training objective replaces the standard DPO loss with a unified loss. It maximizes the sum of two reward terms: the preferred model's log-likelihood ratio (against the reference) on the winning sample, and the dispreferred model's ratio on the losing sample. This is applied over the whole denoising chain of the flow model (§3.1, Eq. 3-4).

**Preference-guided sampling.** At inference the two models replace the conditional and unconditional branches of CFG. The preferred model receives the real condition c. The dispreferred model receives a proxy prompt ĉ = -αc + (1+α)ϕ, a linear mix of the condition and the null prompt. The guided velocity is (1+ω)·v_w(x_t, c) − ω·v_l(x_t, ĉ). Folding c and ϕ into one proxy prompt keeps two forward passes per step instead of three (§3.2, Eq. 5-6). Settings are α = 1.0 and ω = 2.5 (§4.1).

![Figure 1: The training and inference processes of the proposed method.](assets/interspeech-2026-2412/figure-2.png)

**Improved CFG.** Two techniques from CFG-Zero\* are added. An optimized scale s, the projection of the preferred velocity onto the dispreferred velocity, multiplies the dispreferred term. Zero-init zeroes the early ODE steps: §3.3 says "the first few steps", and §4.3.4 says the first step (§3.3, Eq. 7-8).

**Preference data.** Three 2,000-pair preference sets are built (§4.1):
- **DT1:** ground-truth speech from an internal multi-speaker dataset as the winner, and the pretrained model's output as the loser.
- **DT2:** regular texts generated by DeepSeek. Five samples per text are synthesized with different CFG strengths, ranked by Pareto optimal ranking on WER and SSIM, and the best and worst are kept.
- **DT3:** the same procedure as DT2 on challenging texts (repetitions, tongue twisters).

DPO runs for 10 epochs. The single-model comparison system, PA-Base, applies standard DPO to F5-TTS Small and samples with the original CFG (§4.1).

## Key Results

Evaluation uses Seed-TTS-eval test-zh and test-en. WER comes from Paraformer (zh) and Whisper-large-v3 (en), SSIM from a WavLM-large speaker-verification model, and naturalness from UTMOS. 24 listeners rate 30 randomly selected samples for CMOS (naturalness against ground truth, -2 to 2) and SMOS (similarity to the prompt, 1 to 5) (§4.2).

Table 1 (§4.3), ground truth / Baseline / PA-Base DT2 / PA-Dual DT2 / PA-Dual DT3:

| Test set | Metric | GT | Baseline | PA-Base (DT2) | PA-Dual (DT2) | PA-Dual (DT3) |
|---|---|---|---|---|---|---|
| test-zh | WER ↓ | 1.26 | 4.24 | 3.45 | 3.06 | 2.87 |
| test-zh | SSIM ↑ | 0.766 | 0.553 | 0.592 | 0.628 | 0.634 |
| test-zh | UTMOS ↑ | 2.782 | 2.575 | 2.686 | 2.733 | 2.728 |
| test-zh | CMOS ↑ | 0.00 | -1.08 | -0.65 | -0.43 | -0.28 |
| test-zh | SMOS ↑ | 3.76 | 3.49 | 3.62 | 3.68 | 3.71 |
| test-en | WER ↓ | 2.06 | 3.46 | 2.83 | 2.45 | 2.38 |
| test-en | SSIM ↑ | 0.732 | 0.591 | 0.614 | 0.608 | 0.625 |
| test-en | UTMOS ↑ | 3.535 | 3.817 | 3.881 | 3.909 | 3.916 |
| test-en | CMOS ↑ | 0.00 | -0.65 | -0.37 | -0.25 | -0.19 |
| test-en | SMOS ↑ | 3.95 | 3.69 | 3.86 | 3.89 | 3.85 |

- Every preference-trained row improves on the baseline on all ten metrics. Among trained systems, PA-Dual (DT3) has the lowest WER and the highest SSIM and CMOS on both test sets, plus the highest SMOS on test-zh and UTMOS on test-en. PA-Dual (DT2) is slightly higher on test-zh UTMOS (2.733 vs 2.728) and test-en SMOS (3.89 vs 3.85).
- Dual vs. single model on the same data: with DT1, PA-Dual beats PA-Base on every metric (e.g. test-zh WER 3.71 vs 3.93). With DT2, PA-Dual is better on nine of ten metrics. The exception is test-en SSIM, where PA-Base is higher (0.614 vs 0.608).
- No system reaches ground truth on WER, SSIM, CMOS or SMOS; all CMOS values are negative. On test-en, UTMOS rates every system above ground truth (3.535), so UTMOS gains there should not be read as moving closer to natural speech.
- Preference data: DT1 (real vs. generated pairs) gives the smallest gains. The authors attribute this to real and generated samples being too easy to tell apart. Self-generated pairs ranked by WER and SSIM (DT2, DT3) work better, and challenging texts (DT3) give the lowest WER (§4.3.1).
- Data efficiency (Figure 2, test-zh, plot only): WER stabilizes at about 250 preference pairs and SSIM plateaus at about 500 pairs (§4.3.2).
- CFG scale (Figure 3, test-zh, plot only): raising ω from 1 to 3 lowers WER and raises SSIM for all three PA-Dual variants. ω = 2.5 is chosen (§4.3.3).
- CFG ablation (Table 2, §4.3.4): removing the optimized scale, zero-init or both degrades every metric. The full PA-Dual reaches WER 2.86, SSIM 0.634, UTMOS 2.728 and CMOS -0.28. Without zero-init it reaches 3.09 / 0.601 / 2.682 / -0.42, and without both 3.13 / 0.578 / 2.616 / -0.61. The paper does not name Table 2's test set. Its SSIM, UTMOS and CMOS equal the test-zh PA-Dual (DT3) row of Table 1, but WER is printed as 2.86 in Table 2 and 2.87 in Table 1. Zero-init contributes more than the optimized scale.

Every comparison is internal: one baseline the authors pretrained themselves, plus their own single-model DPO variant. No external TTS system or published preference method for TTS appears in the tables.

## Novelty Assessment

The dual-model training objective and the three-term guidance come almost directly from CHATS (text-to-image), and the guidance improvements come from CFG-Zero\*. The new step is moving these into flow-matching TTS, with WER and SSIM as the preference proxies, and testing three preference-data constructions. The changed training objective and sampling rule fit `architectural-novelty`, but the method is a cross-domain transfer, not a new design. The preference-data analysis (real vs. self-generated pairs, regular vs. challenging texts) is a useful practical finding. The dual-vs-single comparison has a confound: PA-Base uses the original CFG while PA-Dual uses the improved CFG, so Table 1 does not isolate the dual-model effect. Table 2 suggests the improved CFG alone accounts for a large share of the gain.

## Field Significance

Moderate — The paper shows that preference information can be moved from training into sampling for flow-matching TTS. A separately aligned dispreferred model replaces the unconditional branch of classifier-free guidance, and a few hundred self-generated pairs ranked by WER and SSIM are enough to improve both automatic and listener scores. The evidence comes from one small backbone with internal baselines only, so it shows the method is feasible but does not establish where it stands against other alignment methods.

## Claims

- **supports:** Preference optimization with ASR-based intelligibility and speaker-similarity proxies improves both automatic and human-rated quality of flow-matching zero-shot TTS.
  > *Evidence:* Every DPO-trained variant of F5-TTS Small improves on the pretrained baseline on all ten Table 1 metrics. With DT3, test-zh WER drops from 4.24 to 2.87, CMOS against ground truth rises from -1.08 to -0.28, and SMOS from 3.49 to 3.71. *(§4.3, Table 1)*
- **refines:** Preference pairs drawn from the model's own output distribution are more effective for speech DPO than pairs that contrast real recordings with generated speech.
  > *Evidence:* Ground-truth-vs-generated pairs (DT1) give the smallest gains, e.g. PA-Dual test-zh WER 3.71. Pareto-ranked self-generated pairs reach 3.06 (regular texts, DT2) and 2.87 (challenging texts, DT3). *(§4.3.1, Table 1)*
- **supports:** Preference alignment of speech generators needs only a small number of preference pairs before gains saturate.
  > *Evidence:* For dual-model DPO on test-zh, WER stabilizes at about 250 pairs and SSIM plateaus at about 500 pairs. More data brings no significant benefit. *(§4.3.2, Figure 2)*
- **supports:** Correcting classifier-free guidance in the early, near-noise steps of flow-matching sampling improves the intelligibility, speaker similarity and naturalness of synthesized speech.
  > *Evidence:* In the ablation, removing zero-init raises WER from 2.86 to 3.09 and lowers SSIM from 0.634 to 0.601. Removing both zero-init and the optimized scale gives WER 3.13, SSIM 0.578 and CMOS -0.61 (vs -0.28). *(§4.3.4, Table 2)*
- **complicates:** Separating preferred and dispreferred modelling into two networks does not uniformly beat single-model DPO on every metric, and comparisons that also change the guidance rule overstate the separation's effect.
  > *Evidence:* With the same DT2 data, single-model PA-Base keeps a higher test-en SSIM than PA-Dual (0.614 vs 0.608). PA-Base uses the original CFG while PA-Dual uses the improved CFG, and Table 2 attributes sizeable gains to the CFG changes alone. *(§4.1, §4.3.4, Tables 1-2)*

## Limitations and Open Questions

> [!warning]
> All comparisons are internal to one 158M F5-TTS Small model pretrained by the authors. PA-Base and PA-Dual also differ in guidance (original vs. improved CFG), and PA-Base was never trained on the best-performing DT3 data. The tables therefore do not isolate the dual-model contribution or compare against other published TTS preference methods.

- Inference needs two full models. Per-step forward passes stay at two, as in standard CFG, but the parameters to store double. The paper does not report memory or latency and lists distillation and LoRA as future work to reduce this overhead (§3.2, §5).
- The listening tests use 30 samples and 24 listeners. Confidence intervals overlap for several neighbouring rows, e.g. test-en SMOS for PA-Base (DT2) and PA-Dual (DT2) (Table 1).
- UTMOS rates every system above ground truth on test-en, which limits its value as a naturalness signal there.
- DT1 relies on an internal dataset, and DT2/DT3 rely on DeepSeek-generated texts that are not released. Hyperparameters such as β for the DPO loss are not reported.
- The zero-init description differs between sections: §3.3 says the first few steps and §4.3.4 says the first step. The number of zeroed steps used in the experiments is therefore unclear.
- Preference is defined only through WER and SSIM proxies. Prosody and expressiveness are not part of the preference signal.

## Wiki Connections

- [[rlhf-speech|RLHF Speech]] — Contributes a dual-model DPO variant for flow-matching TTS that uses WER and SSIM proxy preferences, and compares preference-data constructions.
- [[flow-matching|Flow Matching]] — Changes both the training (DPO over the denoising chain) and the sampling (preference-model guidance with optimized scale and zero-init) of a flow-matching DiT.
- [[zero-shot-tts|Zero-Shot TTS]] — Evaluates prompt-based voice cloning of unseen speakers on Seed-TTS-eval with SSIM and SMOS.
- [[multilingual-tts|Multilingual TTS]] — One model pretrained on Mandarin and English is preference-aligned and evaluated on both test-zh and test-en.
- [[subjective-evaluation|Subjective Evaluation]] — Reports CMOS against ground truth and SMOS from 24 listeners for all systems.
- [[2025.acl-long.313|F5-TTS]] — Its Small configuration is the backbone and baseline that the paper pretrains and then preference-aligns.
- [[2406.02430|Seed-TTS]] — Provides the Seed-TTS-eval test-zh and test-en sets used for all evaluation.
- [[2207.12598|Classifier-Free Diffusion Guidance]] — The guidance rule that the paper reformulates with a separately trained dispreferred model in place of the unconditional branch.
- [[2504.02407|F5R-TTS]] — Prior preference alignment of F5-TTS with GRPO, cited as related work on reinforcement-style alignment of flow-matching TTS.
- [[2025.acl-long.598|Zero-shot TTS Intelligibility via Preference Alignment]] — Cited prior work on preference alignment for intelligibility in zero-shot TTS.
- [[1904.02882|LibriTTS]] — The English half of the pretraining data.
- [[2306.00814|Vocos]] — The pretrained vocoder used to render mel-spectrograms to waveform.
- [[2204.02152|UTMOS]] — The automatic naturalness predictor used throughout, which rates all systems above ground truth on test-en.
