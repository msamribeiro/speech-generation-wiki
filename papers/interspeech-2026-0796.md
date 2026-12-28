---
id: "interspeech-2026-0796"
title: "Improving Model Expressivity and Speaker Matching in Low-Latency Voice Conversion"
authors: ["Anders R. Bargum", "Simon Lajboschitz", "Stefania Serafin", "Cumhur Erkut"]
organization: "Aalborg University / Khora & Heka VR / Technical University of Denmark"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [VC]
architecture: [GAN]
conditioning: [speaker-conditioned, zero-shot, prompt-conditioned]
training: [supervised, distillation]
model_size: "not reported (complementary speaker encoder and attention blocks add about 1.7M parameters)"
codec_used: "none"
datasets_train: ["LibriTTS (all train subsets, 555 h, 2,311 speakers)", "VoxCeleb (speaker encoder pretraining)"]
datasets_eval: ["LibriTTS test-clean (377 source utterances)", "VCTK (6 unseen target speakers)"]
metrics:
  - name: WER
    value: 6.54
    system: proposed
    testset: "LibriTTS test-clean to 6 VCTK targets (HuBERT-Large ASR, %)"
  - name: CER
    value: 2.03
    system: proposed
    testset: "LibriTTS test-clean to 6 VCTK targets (HuBERT-Large ASR, %)"
  - name: SPK-SIM
    value: 80.83
    system: proposed
    testset: "LibriTTS test-clean to 6 VCTK targets (Resemblyzer SECS, %)"
  - name: MOS
    value: 3.60
    system: "proposed (Q-MOS, quality)"
    testset: "6 shared public samples, 120 ratings per condition"
  - name: MOS
    value: 3.44
    system: "proposed (N-MOS, naturalness)"
    testset: "6 shared public samples, 120 ratings per condition"
  - name: SMOS
    value: 3.25
    system: proposed
    testset: "6 shared public samples, 120 ratings per condition"
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/bargum26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2612.28111"
related_concepts: [voice-conversion, streaming-tts, disentanglement, self-supervised-speech, subjective-evaluation]
related_papers: ["2106.07447", "2110.13900", "2412.04724", "2025.acl-demo.37", "2107.03312", "2306.06546", "2206.04658", "interspeech-2025-0305", "iclr-2026-Tf4Lfw85lS", "1904.02882"]
field_significance:
  level: "low"
  type: [architectural-novelty]
generation:
  schema_version: 2
  date: "2026-12-12"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-ingest-agent
  model: "claude-opus-5-5"
  commit: "d093adb"
---

> [!abstract] Interspeech · 2026 · Conference
> **Anders R. Bargum et al.** (Aalborg University / Khora & Heka VR / Technical University of Denmark) · [→ Paper](https://www.isca-archive.org/interspeech_2026/bargum26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2612.28111) · Demo: ✓ · Code: ?
>
> A causal, CPU-real-time voice conversion model that restores prosody through an explicit excitation signal, adds a time-varying complementary speaker encoder fused by causal attention, and uses encoder-specific input perturbations, raising objective speaker similarity over StreamVC and RT-VC at about 65 ms latency.

## Problem

Real-time voice conversion systems such as StreamVC and RT-VC reach low latency but lag non-real-time systems on speaker similarity. The authors name two causes. Lightweight causal models lack the capacity to encode speaker traits beyond one static global embedding. Content representations built from discrete units or articulatory features also discard prosody, so time-varying speaker cues (pitch range, speaking style) have to be recovered somewhere else in the pipeline, and small models often fail to do so.

## Method

The system is a parallel encoder-decoder built from codec-style blocks of dilated residual 1D convolutions (following SoundStream and DAC). A causal content encoder (four downsampling blocks, ratios 8, 4, 4, 2) is trained by knowledge distillation to predict 100 HuBERT-derived soft speech units with a cross-entropy loss, as in StreamVC. The decoder mirrors the content encoder, uses snake activations from BigVGAN, and takes the content embedding concatenated with a speaker embedding.

A smaller prosody encoder predicts F0, periodicity, a voiced/unvoiced flag and loudness. From these features the model builds a sinusoid-plus-noise excitation signal, and downsampled copies of it are injected between the decoder blocks to supply the prosody that the unit-based content embedding drops. At inference the source F0 is scaled by the ratio of target to source mean pitch to move it into the target register.

Speaker identity comes from two encoders. A causal convolutional speaker encoder pretrained on VoxCeleb produces a 256-dimensional global embedding with attentive statistics pooling. A complementary encoder, built like the prosody encoder, produces speaker tokens through multi-head attention. Two causal attention blocks then fuse these tokens with the content and prosody features (content, F0, periodicity and loudness as queries, speaker tokens as values, 50 trainable latent vectors as keys) and the global embedding, giving a time-varying speaker representation. This adds about 1.7M parameters; the total model size is not reported.

![Figure 1: Proposed model pipeline. X denotes the input, X̂ is the reconstruction and Y denotes the target sample used during inference. LN denotes layer normalization, l(·) denotes linear projection and CE denotes categorical cross entropy.](assets/interspeech-2026-0796/figure-3.png)

To push each encoder towards its intended factor, training applies encoder-specific perturbations (Table 1). The content-encoder input receives pitch shifting (±6 semitones), coloured additive noise (10-25 dB SNR) and a 3-band parametric EQ (±15 dB) to remove speaker cues. Both speaker encoders receive unit-based time masking of 25% of unit classes to reduce phonetic leakage. The loss combines a multi-resolution mel loss, an adversarial loss, a feature-matching loss and the content cross-entropy. The model is trained at 16 kHz on all LibriTTS train subsets for 800k steps with batch size 32.

## Key Results

Evaluation follows StreamVC and RT-VC: 377 unseen LibriTTS test-clean source utterances converted to 6 unseen VCTK target speakers (3 male, 3 female). The baseline objective numbers in Table 2 are copied from the baselines' papers rather than recomputed, so the comparison depends on matching the original setup.

- **Speaker similarity (Table 2):** the proposed model reaches 80.83% SECS, against 77.81% for StreamVC and 76.65% for RT-VC. From the table cells this is a gain of 3.02 points over StreamVC and 4.18 points over RT-VC. It also has the highest F0 PCC of the three compared systems (0.885 vs 0.865 and 0.842).
- **Intelligibility:** WER is 6.54% for the proposed model, 6.22% for StreamVC and 6.69% for RT-VC; CER is 2.03%, 2.17% and 2.12%. StreamVC has the lowest WER of the three compared systems, and the proposed model has the lowest CER of the three.
- **Perturbation trade-off:** perturbation raises SECS by 3.22 points in the full model (77.61% to 80.83%) and by 4.72 points in the global-embedding-only variant (70.64% to 75.36%). It also worsens intelligibility: WER rises from 4.92% to 6.54% and from 5.30% to 6.54%, and CER from 1.61% to 2.03% and from 1.44% to 2.04%. The lowest WER among converted systems belongs to the ablation without perturbation (4.92%).
- **Complementary encoder:** adding it beats the global-only variant on SECS with perturbation (80.83% vs 75.36%) and without it (77.61% vs 70.64%).
- **Listening test (Table 3):** 40 listeners in two groups of 20 gave 120 ratings per condition, using only the 6 samples publicly available for every system. The proposed model has the highest S-MOS (3.25 vs 3.16 StreamVC, 2.96 RT-VC), but the paper reports no significant difference. StreamVC scores higher on Q-MOS (3.66 vs 3.60) and N-MOS (3.67 vs 3.44). For Q-MOS the paper prints H(3) = 82.64, p = 0.005, ε² = 0.021; an H of 82.64 with 3 degrees of freedom would normally give a much smaller p-value, and the values are reported here as printed.
- **Latency:** with 16 ms frames and 48.9 ms average processing per chunk on an Intel Xeon CPU, total latency is 64.9 ms, compared with 61.4 ms for RT-VC and 70.8 ms for StreamVC. 1/RTF is 2.7 on CPU and 11.05 on a TITAN X GPU.
- **Visual inspection:** a t-SNE plot (Figure 2) shows tighter speaker clusters for the fused embedding than for the global one. This evidence is qualitative.

## Novelty Assessment

Each ingredient has precedent: HuBERT-unit distillation into a causal encoder comes from StreamVC, the excitation signal and prosody encoder follow PENN pitch estimation and the authors' earlier timbre-transfer model, time-varying attention-based speaker embeddings appear in NANSY++, TVTSyn and DAFMSVC, and unit-based masking comes from prior VC disentanglement work. The contribution is putting these into a strictly causal, low-latency pipeline, with a minimal two-block causal attention fusion and a split perturbation scheme per encoder. The excitation injection and causal fusion are modest structural changes to a StreamVC-style system rather than a new paradigm. The authors' own Discussion concedes that the complementary encoder does not demonstrably capture "dynamic" timbre tied to speech events.

## Field Significance

low — The paper gives a controlled ablation showing that, in a causal real-time VC model, a complementary time-varying speaker path and input perturbations each add objective speaker similarity. It also shows a clear cost: the perturbations that help similarity reduce intelligibility. Because the baseline numbers are copied and the listening test uses six samples per system with mixed results, it is mainly incremental evidence for the streaming VC sub-area.

## Claims

- **supports:** In causal real-time voice conversion, adding a time-varying speaker representation fused with content and prosody features improves speaker similarity over a single global speaker embedding.
  > *Evidence:* The full model reaches 80.83% SECS against 75.36% for the global-embedding-only variant with perturbation, and 77.61% against 70.64% without it, for about 1.7M extra parameters. *(§2.4, §4.1, Table 2)*
- **complicates:** Input perturbations that suppress speaker leakage in the content path trade intelligibility for speaker similarity.
  > *Evidence:* Perturbation raises SECS by 3.22 and 4.72 points in the two variants, while WER rises from 4.92% to 6.54% and from 5.30% to 6.54%, and CER rises in both. *(§2.5, §4.1, Table 2)*
- **complicates:** Objective speaker-similarity gains in low-latency voice conversion do not necessarily carry over to significant listener-rated similarity or naturalness gains.
  > *Evidence:* The proposed model leads on SECS by 3.02 points over StreamVC, but its S-MOS lead (3.25 vs 3.16) is not significant and StreamVC scores higher on Q-MOS and N-MOS, on a test limited to 6 shared samples per system. *(§4.2, Table 3)*
- **refines:** Gains from time-varying speaker embeddings in compact voice conversion models may come from restoring representational capacity rather than from modelling dynamic timbre.
  > *Evidence:* The fused embedding differs from the global embedding over time, but its divergence shows no clear relation to F0 or loudness events, which the authors read as the encoder capturing features the model otherwise misses. *(§4.4, §5, Figure 3)*

## Limitations and Open Questions

> [!warning]
> The baseline objective scores in Table 2 are copied from the StreamVC and RT-VC papers rather than recomputed, and the listening test covers only the 6 publicly shared samples per system. The comparison therefore rests on matching evaluation setups and a very small subjective sample.

- The paper describes the subjective results as "Table 2", but they appear in Table 3.
- The printed Q-MOS statistic (H(3) = 82.64 with p = 0.005) does not match the usual relation between H and p for 3 degrees of freedom; the exact test cannot be checked from the paper.
- The intelligibility cost of perturbation is attributed to reduced leakage, but no analysis separates this from lost linguistic detail in the content path.
- Total model size, training compute and per-component latency beyond the CPU chunk time are not reported.
- Evaluation covers English only, 16 kHz audio and 6 target speakers.
- Public release is limited: code to reproduce the results and a TorchScript export with fixed target speakers are promised, for misuse reasons.

## Wiki Connections

- [[voice-conversion|Voice Conversion]] — proposes a causal any-to-any VC model with excitation-based prosody injection and a complementary time-varying speaker encoder.
- [[streaming-tts|Streaming TTS]] — runs as a cached causal streaming system with 64.9 ms total latency on CPU and reports latency against two real-time baselines.
- [[disentanglement|Disentanglement]] — uses encoder-specific perturbations (timbre perturbation on content input, unit-based masking on speaker inputs) with ablations that show the SECS gain and intelligibility cost.
- [[self-supervised-speech|Self-Supervised Speech]] — distils HuBERT soft units into a causal content encoder trained with a cross-entropy loss.
- [[subjective-evaluation|Subjective Evaluation]] — runs separate Q-MOS, N-MOS and S-MOS tests with 40 listeners on the shared public samples of each baseline.
- [[2025.acl-demo.37|RT-VC]] — main real-time baseline; its published objective scores and latency are compared directly.
- [[2106.07447|HuBERT]] — provides the soft speech units that the causal content encoder learns to predict.
- [[2107.03312|SoundStream]] — the convolutional codec architecture that the encoders, decoder and GAN losses follow.
- [[2306.06546|DAC]] — the second codec recipe behind the network blocks and the multi-resolution mel, adversarial and feature losses.
- [[2206.04658|BigVGAN]] — source of the snake activations used in the decoder.
- [[1904.02882|LibriTTS]] — training corpus and source of the test-clean utterances used for evaluation.
- [[iclr-2026-Tf4Lfw85lS|TVTSyn]] — related streaming VC work on time-varying timbre, which the paper contrasts with its two-block causal fusion.
- [[interspeech-2025-0305|DAFMSVC]] — prior attention-based time-varying speaker embedding work, cited as relying on non-causal or higher-latency architectures.
