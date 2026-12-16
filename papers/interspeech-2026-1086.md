---
id: "interspeech-2026-1086"
title: "Spiking Vocos: An Energy-Efficient Neural Vocoder"
authors: ["Yukun Chen", "Zhaoxi Mu", "Andong Li", "Peilin Li", "Xinyu Yang"]
organization: "Xi'an Jiaotong University / Institute of Acoustics, Chinese Academy of Sciences"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [GAN]
conditioning: []
training: [supervised, distillation]
model_size: "not reported"
codec_used: "none"
datasets_train: ["LibriTTS (full training set, 24 kHz)"]
datasets_eval: ["LibriTTS test-clean"]
metrics:
  - name: UTMOS
    value: 3.74
    system: "Spiking Vocos (4-step, + TSM & Distillation)"
    testset: LibriTTS test-clean
  - name: PESQ
    value: 3.45
    system: "Spiking Vocos (4-step, + TSM & Distillation)"
    testset: LibriTTS test-clean
  - name: UTMOS
    value: 3.80
    system: "Spiking Vocos (8-step)"
    testset: LibriTTS test-clean
  - name: PESQ
    value: 3.49
    system: "Spiking Vocos (8-step)"
    testset: LibriTTS test-clean
  - name: UTMOS
    value: 3.82
    system: "Vocos (ANN baseline)"
    testset: LibriTTS test-clean
  - name: PESQ
    value: 3.65
    system: "Vocos (ANN baseline)"
    testset: LibriTTS test-clean
  - name: MOS
    value: 3.69
    system: "Spiking Vocos (variant not stated)"
    testset: LibriTTS test-clean
  - name: SMOS
    value: 3.69
    system: "Spiking Vocos (variant not stated)"
    testset: LibriTTS test-clean
  - name: MOS
    value: 3.80
    system: "Vocos"
    testset: LibriTTS test-clean
  - name: SMOS
    value: 3.79
    system: "Vocos"
    testset: LibriTTS test-clean
  - name: MOS
    value: 3.61
    system: "HiFi-GAN (pretrained on LibriTTS)"
    testset: LibriTTS test-clean
  - name: SMOS
    value: 3.72
    system: "HiFi-GAN (pretrained on LibriTTS)"
    testset: LibriTTS test-clean
code_available: true
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/chen26j_interspeech.html"
url_preprint: "https://arxiv.org/abs/2509.13049"
related_concepts: [gan-vocoder, subjective-evaluation]
related_papers: ["2306.00814", "2010.05646", "1904.02882", "2204.02152", "icassp-2001-pesq", "2206.04658", "2025.naacl-long.110", "1609.03499"]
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
> **Yukun Chen et al.** (Xi'an Jiaotong University / Institute of Acoustics, Chinese Academy of Sciences) · [→ Paper](https://www.isca-archive.org/interspeech_2026/chen26j_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2509.13049) · Demo: ✓ · Code: ✓
>
> Converts the Vocos frequency-domain vocoder into a spiking neural network (SNN) whose 4-timestep version stays close to the original on perceptual metrics at an estimated 14.7% of its energy, by combining spiking ConvNeXt blocks with an amplitude shortcut, layer-wise distillation from the ANN Vocos, and a temporal shift module.

## Problem

Frequency-domain vocoders such as Vocos avoid the costly upsampling stacks of time-domain GAN vocoders by predicting STFT coefficients and reconstructing the waveform with an inverse STFT, but they are still not designed for low power consumption. Spiking neural networks replace most multiply-accumulate (MAC) operations with cheaper accumulate (AC) operations on sparse binary spikes, which makes them attractive for low-resource hardware. Naively replacing an ANN with an SNN costs quality, however: binary spikes erase amplitude information (an information bottleneck), and the causal membrane dynamics give each layer no view of future timesteps. The authors state that no prior SNN had been applied to a frequency-domain vocoder.

## Method

Spiking Vocos keeps the Vocos macro-architecture: a 100-bin mel spectrogram (24 kHz audio, n_fft 1024, hop 256) passes through a stack of ConvNeXt-style blocks at constant temporal resolution, and an iSTFT head reconstructs the waveform from predicted magnitude and phase. Training is adversarial (GAN, generator and discriminator), as in Vocos.

The core change is the **Spiking ConvNeXt block**. Because the two 1×1 pointwise convolutions dominate the compute, a Parametric Leaky Integrate-and-Fire (PLIF) neuron, which has a learnable membrane time constant, is placed directly before each of them, so these layers operate on binary spikes and their MACs become ACs. The 7×1 depthwise convolution still takes continuous values and stays a MAC operation. To counter the loss of amplitude information when supra-threshold inputs all map to the same spike, an **amplitude shortcut** multiplies the block output element-wise by the absolute value of the block input, re-injecting magnitude into the stream. Surrogate gradients enable direct training.

![(a) The overall architecture of the Spiking Vocos generator. The input mel-spectrogram is processed by a stack of Spiking ConvNeXt blocks, where the Temporal Shift Module (TSM) is applied in each block. (b) A comparison between the standard ConvNeXt block (left) and our proposed Spiking ConvNeXt block (right). Our design introduces two PLIF neurons before the computationally intensive pointwise convolutions and adds an amplitude shortcut path to mitigate the information bottleneck.](assets/interspeech-2026-1086/figure-2.png)

**Self-architectural distillation** uses the ANN Vocos, which shares the same macro-architecture, as teacher. Lightweight adapters (a linear layer plus activation) project student block features into the teacher's feature space under an MSE feature loss; at the output, an L1 loss on log magnitudes and a phase loss built from the APNet2-style anti-wrapping function (instantaneous phase, group delay and phase time difference terms) align the spectra. The three terms are combined as a weighted sum.

A **Temporal Shift Module (TSM)** in each block shifts one channel group a timestep forward, keeps one in place and shifts one a timestep back (split at 1/4 and 3/4 of the channels), and adds the shifted tensor back to the original with residual weight α = 0.5, letting each block see neighbouring frames. When TSM and distillation are combined, the distillation points are moved to the following block so the shift does not disrupt feature alignment.

All variants and the baseline are trained on the full LibriTTS training set for 1M generator and discriminator steps with AdamW. Model size is not reported; the paper says the Spiking Vocos variants have nearly identical parameter counts.

## Key Results

Evaluation is on LibriTTS test-clean (Table 1). The ANN Vocos baseline scores UTMOS 3.82, PESQ 3.65, ViSQOL 4.67, V/UV F1 0.9600 and periodicity error 0.108. Gaps below are Spiking variant minus Vocos.

- **Vanilla 4-step SNN:** UTMOS 3.46 (−0.36), PESQ 3.31 (−0.34), periodicity 0.127.
- **+ TSM:** UTMOS 3.71, PESQ 3.36. **+ Distillation:** UTMOS 3.70, PESQ 3.43; distillation gives the larger PESQ gain of the two single additions (+0.12 against +0.05 for TSM).
- **+ TSM & Distillation (final 4-step model):** UTMOS 3.74 (−0.08), PESQ 3.45 (−0.20), ViSQOL 4.65, V/UV F1 0.9558, periodicity 0.116. This is the highest UTMOS and PESQ among the 4-step variants.
- **8-step vanilla SNN:** UTMOS 3.80, PESQ 3.49, ViSQOL 4.66, so the plain 8-step model is closer to Vocos than the final 4-step model on every Table 1 metric, at twice the timesteps and about 1.7× the estimated energy (14.4 against 8.5 mJ).

Subjective scores (Table 2, 5-point scale, 95% CIs): MOS is 3.92 ± 0.14 for ground truth, 3.80 ± 0.14 for Vocos, 3.69 ± 0.13 for Spiking Vocos and 3.61 ± 0.13 for HiFi-GAN; SMOS is 4.14 ± 0.12, 3.79 ± 0.12, 3.69 ± 0.13 and 3.72 ± 0.12. The three vocoders' confidence intervals overlap on both scales, so they are statistically comparable; Spiking Vocos has the lowest SMOS of the three point estimates. The number of listeners and which Spiking Vocos variant was rated are not reported. The HiFi-GAN baseline appears only in the listening test; its footnoted checkpoint is a SpeechBrain LibriTTS model at 22.05 kHz while the other systems run at 24 kHz, and the paper does not say how the difference was handled.

Energy (Table 3) is a theoretical estimate for a 1,000-frame sequence using 45 nm per-operation costs (AC ≈ 0.9 pJ, MAC ≈ 4.6 pJ), not a hardware measurement. Vocos is estimated at 58.0 mJ and the final 4-step Spiking Vocos at 8.5 mJ (14.7%, about 6.8× lower) with an average firing rate of 17.6%. Adding TSM and distillation raises the firing rate from 12.9% to 17.6% and the energy from 6.4 to 8.5 mJ, which the authors describe as the cost of better spectral reconstruction. Spike activity increases with network depth (Figure 2).

## Novelty Assessment

The contribution is primarily architectural: spiking neurons placed before the pointwise convolutions of a ConvNeXt vocoder block, plus the amplitude shortcut, are a new structural design for a frequency-domain vocoder. The two quality-recovery techniques are adapted from the SNN literature (self-architectural distillation for SNNs, temporal shift modules for SNNs); the vocoding-specific part is the distillation loss on magnitude and anti-wrapped phase. The ablation in Table 1 shows that each addition helps at 4 timesteps. The amplitude shortcut has no ablation of its own, so its separate effect is not shown.

## Field Significance

moderate — Spiking Vocos shows that a GAN-trained iSTFT vocoder can run as a spiking network with only small perceptual losses (UTMOS within 0.08 of the ANN, overlapping MOS intervals), opening an energy-efficiency route for vocoders that differs from the usual reductions of parameter count or upsampling cost. The evidence is limited to one English read-speech dataset and theoretical energy figures, so it establishes feasibility rather than a deployable efficiency gain.

## Claims

- **supports:** Spiking-neural-network vocoders can approach the perceptual quality of their ANN counterparts at a fraction of the estimated energy when quality-recovery techniques are added.
  > *Evidence:* The final 4-step Spiking Vocos reaches UTMOS 3.74 against 3.82 for the ANN Vocos and MOS 3.69 ± 0.13 against 3.80 ± 0.14, at an estimated 8.5 mJ against 58.0 mJ. *(§3.2, Table 1, Table 2; §3.3, Table 3)*
- **supports:** Distilling layer-wise features and output magnitude and phase from an architecturally identical ANN teacher improves signal-level fidelity of a low-precision student vocoder.
  > *Evidence:* Adding self-architectural distillation to the 4-step SNN raises PESQ from 3.31 to 3.43 and UTMOS from 3.46 to 3.70, the largest PESQ gain among the single additions. *(§2.2; §3.2, Table 1)*
- **refines:** Binary-spike quantization hurts signal-matching metrics more than perceptual ones, so perceptual and signal-level vocoder metrics can diverge.
  > *Evidence:* The final model is 0.08 below Vocos on UTMOS and 0.02 below on ViSQOL but 0.20 below on PESQ, a gap the authors attribute to reduced reconstruction precision of the complex spectrum. *(§3.2, Table 1)*
- **complicates:** In spiking vocoders, the techniques that recover quality also raise spike activity, trading part of the energy saving for fidelity.
  > *Evidence:* TSM and distillation raise the average firing rate from 12.9% to 17.6% and estimated energy from 6.4 to 8.5 mJ; the plain 8-step model reaches higher UTMOS (3.80) and PESQ (3.49) than the final 4-step model at 14.4 mJ. *(§3.3, Table 3; Table 1)*

## Limitations and Open Questions

> [!warning] Energy savings are theoretical
> The 14.7% energy figure is computed from per-operation costs for 45 nm technology and a fixed 1,000-frame sequence, not measured on neuromorphic or any other hardware; no latency or real-time factor is reported. The depthwise convolutions remain continuous-valued MACs.

- Training and evaluation use only LibriTTS (English read speech at 24 kHz); generalization to other speakers, languages, singing or out-of-domain audio is untested, and the vocoder is not evaluated inside a TTS pipeline on predicted mel spectrograms.
- The listening test does not report the number of listeners, the number of utterances, or which Spiking Vocos variant was rated, and SMOS is not further defined.
- The HiFi-GAN baseline is a third-party 22.05 kHz checkpoint that appears only in the subjective test, so the time-domain comparison is not controlled.
- No other spiking vocoder or spiking TTS system is compared; SpikeVoice is cited only for the depth-dependent firing-rate pattern.
- The amplitude shortcut is not ablated, and a residual PESQ gap to the ANN remains (3.45 against 3.65).

## Wiki Connections

- [[gan-vocoder|GAN Vocoder]] — Spiking Vocos converts a GAN-trained iSTFT vocoder into a spiking network and studies the quality and energy trade-off of that conversion.
- [[subjective-evaluation|Subjective Evaluation]] — The paper runs a MOS and SMOS listening test with 95% confidence intervals comparing Spiking Vocos with Vocos, HiFi-GAN and ground truth.
- [[2306.00814|Vocos]] — Vocos serves as the architecture template, the ANN baseline and the distillation teacher for Spiking Vocos.
- [[2010.05646|HiFi-GAN]] — A pretrained LibriTTS HiFi-GAN serves as the time-domain vocoder baseline in the listening test.
- [[1904.02882|LibriTTS]] — LibriTTS provides all training data and the test-clean evaluation set.
- [[2204.02152|UTMOS]] — UTMOS is the main perceptual objective metric for the variant ablation.
- [[icassp-2001-pesq|PESQ]] — PESQ measures the signal-level fidelity gap that remains between the spiking and ANN vocoders.
