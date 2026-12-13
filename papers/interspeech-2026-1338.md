---
id: "interspeech-2026-1338"
title: "BridgeCodec: Mamba Enhanced Neural Audio Codec with Schrödinger Bridge at Low Bitrate"
authors: ["Zijian Lin", "Jing Yang", "Jinghao Luo", "Zhuo Wang", "Fan Fan", "Zhiyong Wu"]
organization: "Tsinghua University / Huawei"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [codec]
architecture: [diffusion]
conditioning: []
training: [supervised]
model_size: "not reported (translator); source codec 2.8 MB, target codec 134 MB"
codec_used: "self-trained AudioCraft RVQ codecs: 8 kHz source (4-layer RVQ, 128-dim at 25 Hz, 1 kbps) and 48 kHz target (24-layer RVQ, 128-dim at 25 Hz, 6 kbps)"
datasets_train: ["ICASSP 2022 DNS Challenge clean speech (about 2,425 h, six languages)"]
datasets_eval: ["ICASSP 2022 DNS Challenge clean speech test split (10,000 clips; WER on the English subset)"]
metrics:
  - name: STOI
    value: 0.88
    system: BridgeCodec (10 NFE)
    testset: DNS Challenge 2022 clean test split
  - name: STOI
    value: 0.23
    system: source codec (8 kHz, 1 kbps)
    testset: DNS Challenge 2022 clean test split
  - name: STOI
    value: 0.96
    system: target codec (48 kHz, 6 kbps)
    testset: DNS Challenge 2022 clean test split
  - name: DNSMOS
    value: 3.17
    system: BridgeCodec (10 NFE)
    testset: DNS Challenge 2022 clean test split
  - name: WER
    value: 2.11
    system: BridgeCodec (10 NFE)
    testset: DNS Challenge 2022 clean test split, English subset (Whisper-large-v3)
  - name: WER
    value: 1.92
    system: source codec (8 kHz, 1 kbps)
    testset: DNS Challenge 2022 clean test split, English subset (Whisper-large-v3)
  - name: WER
    value: 1.70
    system: target codec (48 kHz, 6 kbps)
    testset: DNS Challenge 2022 clean test split, English subset (Whisper-large-v3)
  - name: SPK-SIM
    value: 0.96
    system: BridgeCodec (10 NFE)
    testset: DNS Challenge 2022 clean test split (WavLM-base-sv)
  - name: MOS
    value: 4.12
    system: BridgeCodec (10 NFE)
    testset: 15 test-set clips, 30 listeners
  - name: MOS
    value: 3.80
    system: source codec (8 kHz, 1 kbps)
    testset: 15 test-set clips, 30 listeners
  - name: MOS
    value: 4.24
    system: target codec (48 kHz, 6 kbps)
    testset: 15 test-set clips, 30 listeners
  - name: WER
    value: 2.39
    system: BridgeCodec (1 NFE)
    testset: DNS Challenge 2022 clean test split, English subset (Whisper-large-v3)
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/lin26d_interspeech.html"
url_preprint: "https://arxiv.org/abs/2610.15453"
related_concepts: [neural-codec, subjective-evaluation]
related_papers: ["2107.03312", "2210.13438", "2306.06546", "2405.00233", "2308.16692", "2410.00037", "2408.17175", "2506.23325", "1711.00937", "2408.16532", "2409.05377", "2210.02747", "2212.04356", "2110.13900"]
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
> **Zijian Lin et al.** (Tsinghua University / Huawei) · [→ Paper](https://www.isca-archive.org/interspeech_2026/lin26d_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2610.15453) · Demo: ✓ · Code: ✗
>
> Trains a Schrödinger-bridge translator with a Mamba-enhanced U-Net that maps the quantized latents of a frozen 8 kHz, 1 kbps codec encoder into the latent space of a frozen 48 kHz codec decoder, so that a narrowband low-bitrate sender can be decoded as wideband speech without retraining either codec.

## Problem

Neural audio codecs are trained as encoder-decoder pairs, so a bitstream produced by one codec can only be decoded by its own decoder. The authors call this an "interoperability gap": devices that deploy different codecs (for example, a constrained sender with a small narrowband codec and a receiver with a large wideband decoder) cannot exchange compressed speech without re-encoding or retraining an endpoint. Prior codec work improves compression and reconstruction within one pair but does not address translation between independently trained, frozen pairs. The concrete case studied is narrowband-to-wideband: recovering 48 kHz speech from an 8 kHz, 1 kbps latent stream, which also makes the translator perform latent-space bandwidth extension.

## Method

BridgeCodec keeps a source encoder and a target decoder frozen and inserts a latent translator between them (§2.1). The source encoder and quantizer produce the quantized latent H^s_q; the translator maps it to an estimate of the target codec's quantized latent H^t_q, which the frozen target decoder turns into a waveform. The bitrate on the channel is the source codec's bitrate.

The translator is a Schrödinger bridge (SB) (§2.2), a diffusion-type generative model that learns a stochastic transport between two empirical distributions instead of between data and Gaussian noise. Using the closed-form Gaussian SB with a linear drift (following Bridge-TTS), the source latent is the terminal mean x_T and the target latent the initial mean x_0; the network is trained to predict x_0 from a sampled bridge state x_t and the source latent x_T with an L2 "bridge" loss. Inference uses an SDE sampler with a VP noise schedule and 10 function evaluations (NFE) by default (§3.2).

The prediction network is a U-Net with 4 resolution levels (2× downsampling per level), each with 4 convolutional residual blocks followed by 5 Mamba (selective state-space) layers of hidden size 128 (§2.3, §3.2). Inside each level the convolutional feature map is flattened into a time sequence, processed by the Mamba layers for long-range temporal context, and reshaped back; the decoder mirrors this structure. The translator's parameter count is not reported.

![The BridgeCodec framework consists of En s ( · ) , Mamba-enhanced backbone, and De t ( · ) . The source codec is marked with straight lines and the target codec with wavy lines, indicating they can use different model architectures and quantization methods.](assets/interspeech-2026-1338/figure-2.png)

Training has two stages (§2.4, §3.2). Stage 1 optimizes the bridge loss in latent space only (learning rate 5e-5, batch size 32, 100k steps). Stage 2 cascades the translator with the frozen target decoder and fine-tunes the translator on the decoded waveform against the ground-truth 48 kHz audio with a weighted sum of the bridge loss, a time-domain L1 loss and a mel-spectrogram L1 loss (learning rate 5e-6, batch size 8, 10k steps); the loss weights are not reported.

Both endpoint codecs were trained by the authors with the open-source AudioCraft library (§3.2). The source codec (8 kHz, strides [2, 4, 5, 8]) produces 128-dimensional latents at 25 Hz with a 4-layer RVQ of 1024-entry codebooks, giving 1 kbps with 2.8 MB of parameters. The target codec (48 kHz, strides [2, 4, 5, 6, 8]) also produces 128-dimensional latents at 25 Hz, with a 24-layer RVQ of 1024-entry codebooks, giving 6 kbps with 134 MB of parameters. Training and evaluation use the clean-speech set of the ICASSP 2022 DNS Challenge (about 2,425 hours, 1.09M clips, six languages), with 10,000 clips held out for validation and 10,000 for test (§3.1).

## Key Results

All results are on the DNS Challenge test split (Table 1). STOI, STFT and MEL distances are computed after resampling all audio to 48 kHz; DNSMOS, WER and speaker similarity after resampling to 16 kHz. WER uses Whisper-large-v3 on the English subset only; speaker similarity (SIM) uses WavLM-base-sv embeddings; the cited DNSMOS reference is DNSMOS P.835, and the paper does not say which sub-score is reported. The MOS test used 30 listeners rating 15 clips on a 5-point scale with 95% confidence intervals (§3.3).

| System | STOI ↑ | STFT ↓ | MEL ↓ | DNSMOS ↑ | WER ↓ | SIM ↑ | MOS ↑ |
|---|---|---|---|---|---|---|---|
| Target codec (48 kHz, 6 kbps) | 0.96 | 1.63 | 1.05 | 3.26 | 1.70 | 0.99 | 4.24 ± 0.10 |
| Source codec (8 kHz, 1 kbps) | 0.23 | 12.24 | 10.01 | 3.11 | 1.92 | 0.81 | 3.80 ± 0.11 |
| BridgeCodec UNet (no Mamba) | 0.86 | 2.27 | 1.74 | 3.09 | 2.16 | 0.93 | not rated |
| BridgeCodec | 0.88 | 2.22 | 1.65 | 3.17 | 2.11 | 0.96 | 4.12 ± 0.11 |
| BridgeCodec w/o two-stage training | 0.87 | 2.19 | 1.68 | 3.15 | 2.04 | 0.95 | not rated |

- **Against the endpoints.** At the source codec's 1 kbps, BridgeCodec improves on the source codec's own decoder in STOI (0.23 to 0.88), MEL distance (10.01 to 1.65), STFT distance (12.24 to 2.22), DNSMOS (3.11 to 3.17), SIM (0.81 to 0.96) and MOS (3.80 to 4.12). It remains below the 6 kbps target codec on every metric. Its WER (2.11) is higher than both the source codec (1.92) and the target codec (1.70); the text compares it only with the source codec. The MOS confidence intervals of BridgeCodec (4.12 ± 0.11) and the target codec (4.24 ± 0.10) overlap.
- **Mamba ablation.** The full model is better than the U-Net without Mamba layers on all six objective metrics in Table 1 (for example SIM 0.96 vs. 0.93, MEL 1.65 vs. 1.74, WER 2.11 vs. 2.16).
- **Two-stage training ablation.** Stage-2 waveform fine-tuning improves STOI (0.88 vs. 0.87), MEL (1.65 vs. 1.68), DNSMOS (3.17 vs. 3.15) and SIM (0.96 vs. 0.95), but the latent-only model is better on STFT distance (2.19 vs. 2.22) and WER (2.04 vs. 2.11) (§4.3).
- **Sampling steps (Table 2).** With 1 NFE the translator reaches STOI 0.89, STFT 2.13, MEL 1.58 and DNSMOS 3.18, slightly better than 10 NFE (0.88, 2.22, 1.65, 3.17), while WER rises from 2.11 to 2.39 and SIM drops from 0.96 to 0.95; 5 NFE gives 0.88 / 2.16 / 1.63 / 3.17 / WER 2.37 / SIM 0.95. The authors describe 1 NFE as the better balance. No latency or real-time factor is reported for any setting.

Comparisons are limited to the two endpoint codecs and internal ablations: no external bandwidth-extension, audio super-resolution or other codec-to-codec system is evaluated. The spectral distances (STFT, MEL) are measured against 48 kHz references, so any output with high-frequency content is favored over the narrowband source decoder on those metrics; the very low source-codec STOI (0.23) is reported after resampling to 48 kHz and is not discussed further in the paper.

## Novelty Assessment

The new element is the problem framing and its implementation: translating between the quantized latent spaces of two independently trained, frozen codecs, with a Schrödinger bridge whose endpoints are the source and target latents rather than noise and data. Schrödinger bridges were already applied to TTS, speech enhancement, bandwidth extension, audio super-resolution and vocoding (refs [15]-[20]), and Mamba layers in speech backbones are also prior work, so the bridge formulation and the Mamba-U-Net are adaptations; the specific combination of a latent-to-latent SB translator, Mamba-augmented U-Net and a second stage that fine-tunes through a frozen codec decoder is the paper's contribution. In practice, the evaluated system is a latent-domain narrowband-to-wideband bandwidth extension between two codecs trained with the same library, same latent dimension (128) and same frame rate (25 Hz), differing in sample rate, bitrate and RVQ depth. The broader claim of translation between codecs with different architectures, dimensions and quantization schemes (§2.1, §4.4) is argued but not tested.

## Field Significance

low — The paper introduces cross-codec latent translation as a way to decode a frozen low-bitrate codec's stream with a different frozen, higher-fidelity decoder, and shows on one self-trained 8 kHz/48 kHz codec pair that a Schrödinger-bridge translator can lift the narrowband codec's objective and subjective quality toward the wideband codec at the same 1 kbps channel rate. Because only one closely matched codec pair is tested and no external baselines are compared, it is mainly an early proof of concept for codec interoperability and a data point for Schrödinger bridges on codec latents with few sampling steps.

## Claims

- **supports:** A generative latent translator can let a frozen high-fidelity codec decoder reconstruct speech from the bitstream of a different, lower-bandwidth frozen codec encoder, recovering much of the quality gap without raising the transmitted bitrate.
  > *Evidence:* With the channel fixed at the 8 kHz source codec's 1 kbps, the Schrödinger-bridge translator into the 48 kHz target decoder raises STOI from 0.23 to 0.88, SIM from 0.81 to 0.96 and MOS from 3.80 to 4.12, against 0.96 / 0.99 / 4.24 for the 6 kbps target codec itself. *(§4.1, §4.2, Table 1)*
- **complicates:** Generative bandwidth extension of a low-bitrate speech representation can improve spectral fidelity and perceived quality while degrading ASR-measured intelligibility.
  > *Evidence:* BridgeCodec's WER (2.11) is higher than both the narrowband source codec (1.92) and the target codec (1.70), even as its MEL distance falls from 10.01 to 1.65; the authors attribute this to generated high-frequency content perturbing Whisper. *(§4.1, Table 1)*
- **complicates:** Fine-tuning a latent generator through a frozen decoder with waveform losses trades content accuracy for perceptual and speaker-similarity gains.
  > *Evidence:* Adding the second, waveform-domain training stage improves STOI, MEL, DNSMOS and SIM but worsens WER (2.04 to 2.11) and STFT distance (2.19 to 2.22) relative to latent-only training. *(§4.3, Table 1)*
- **refines:** Bridge models between two informative latent distributions can be sampled in a single step with little loss in signal-level quality, but the effect of fewer steps differs across metrics.
  > *Evidence:* Reducing the SDE sampler from 10 to 1 NFE slightly improves STOI, STFT, MEL and DNSMOS (0.88 to 0.89, 2.22 to 2.13, 1.65 to 1.58, 3.17 to 3.18) while WER rises from 2.11 to 2.39 and SIM falls from 0.96 to 0.95. *(§4.3, Table 2)*
- **supports:** Adding sequence-level state-space layers to a convolutional U-Net improves latent-to-latent speech translation over a purely convolutional backbone.
  > *Evidence:* The Mamba-enhanced translator beats an otherwise matched NCSN++-style U-Net without Mamba layers on all six objective metrics, e.g. SIM 0.96 vs. 0.93 and MEL 1.65 vs. 1.74. *(§4.3, Table 1)*

## Limitations and Open Questions

> [!warning] The interoperability claim rests on a single, closely matched codec pair
> The paper argues that BridgeCodec translates between codecs with different architectures, latent dimensions and quantization methods, and calls it a "universal translation framework" (§2.1, §4.4). The only pair evaluated consists of two codecs the authors trained with the same AudioCraft library, the same 128-dimensional latent and the same 25 Hz frame rate; they differ in sample rate, bitrate and RVQ depth. Translation between unrelated published codecs (different dimensions, frame rates or quantizers) is not tested.

- **No external baselines.** Only the two endpoint codecs and internal ablations are compared; there is no comparison with a waveform-domain bandwidth-extension or super-resolution model applied to the source codec's output, or with directly transmitting a 1 kbps wideband codec.
- **Narrow intelligibility evaluation.** WER is computed on the English subset only, although the data cover six languages, and BridgeCodec's WER is above both endpoints.
- **Small perceptual gains on some metrics.** The DNSMOS gain over the source codec is small (3.11 to 3.17), and the MOS confidence intervals of BridgeCodec and the target codec overlap.
- **Evaluation detail.** The ablated variants were not included in the MOS test; the DNSMOS sub-score is not stated; MEL and STFT distances against 48 kHz references favor any wideband output over the narrowband source decoder.
- **Cost not reported.** The translator's parameter count, inference latency and real-time factor are not reported, although low-latency communication is the stated motivation for the 1-NFE result.
- **Reproducibility.** Code and the trained codecs are not released (a demo page is provided); the stage-2 loss weights are not given.

## Wiki Connections

- [[neural-codec|Neural Audio Codec]] — Proposes translating quantized latents between two frozen RVQ codecs so a low-bitrate narrowband encoder can be decoded by a wideband decoder at the same bitrate.
- [[subjective-evaluation|Subjective Evaluation]] — Reports a 30-listener MOS test on 15 clips comparing BridgeCodec with both endpoint codecs.
- [[2210.13438|EnCodec]] — Cited as an RVQ codec; both endpoint codecs are self-trained RVQ codecs built with the open-source AudioCraft library, and BridgeCodec operates on their quantized latents.
- [[2107.03312|SoundStream]] — Cited as the origin of the end-to-end RVQ codec design that the source and target codecs follow.
- [[2306.06546|DAC (Improved RVQGAN)]] — Source of the mel and multi-scale STFT distance metrics and of the mel L1 loss used in stage-2 training.
- [[2210.02747|Flow Matching]] — Cited as an alternative generative transport; the paper chooses a Schrödinger bridge instead but does not compare against flow matching.
- [[2212.04356|Whisper]] — Whisper-large-v3 is the ASR model used to compute WER on the English test subset.
- [[2110.13900|WavLM]] — WavLM-base-sv embeddings are used to compute speaker similarity.
