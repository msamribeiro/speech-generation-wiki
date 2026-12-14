---
id: "interspeech-2026-2784"
title: "HybridCodec: Modeling Discrete and Continuous Representations For Efficient Speech Language Models"
authors: ["Artem Ploujnikov", "Francesco Verdini", "Samir Sadok", "Mirco Ravanelli"]
organization: "Mila / Concordia University / Sapienza University of Rome / Inria"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [codec, TTS]
architecture: [autoregressive-LM, VAE, hybrid]
conditioning: [text-conditioned, speaker-conditioned]
training: [supervised]
model_size: "not reported (HybridLM: 12 layers, 4 heads, d_model 512, d_ffn 2048)"
codec_used: "HybridCodec (FocalCodec-based BSQ tokens plus continuous residuals; 50, 25, 12.5 or 6.25 Hz)"
datasets_train: ["LibriTTS (960 h, clean and other subsets, utterances up to 20 s)"]
datasets_eval: ["LibriTTS test-clean (full set for ASR; 1,000-utterance subset for TTS)"]
metrics:
  - name: WER
    value: 1.47
    system: "HybridCodec 12.5 Hz (resynthesis dWER, Whisper Small)"
    testset: LibriTTS test-clean
  - name: SPK-SIM
    value: 96.2
    system: "HybridCodec 12.5 Hz (resynthesis, WavLM-SV, x100)"
    testset: LibriTTS test-clean
  - name: UTMOS
    value: 4.09
    system: "HybridCodec 12.5 Hz (resynthesis)"
    testset: LibriTTS test-clean
  - name: WER
    value: 1.50
    system: "HybridCodec 6.25 Hz (resynthesis dWER)"
    testset: LibriTTS test-clean
  - name: UTMOS
    value: 4.10
    system: "HybridLM TTS, hybrid 12.5 Hz (discrete-only: 1.99)"
    testset: LibriTTS test-clean (1,000 utterances)
  - name: WER
    value: 14.79
    system: "HybridLM TTS, hybrid 12.5 Hz (dWER; discrete-only: 32.97)"
    testset: LibriTTS test-clean (1,000 utterances)
  - name: SPK-SIM
    value: 0.905
    system: "HybridLM TTS, hybrid 12.5 Hz (discrete-only: 0.853)"
    testset: LibriTTS test-clean (1,000 utterances)
  - name: UTMOS
    value: 3.08
    system: "HybridLM TTS, hybrid 6.25 Hz (discrete-only: 1.44)"
    testset: LibriTTS test-clean (1,000 utterances)
  - name: WER
    value: 23.36
    system: "HybridLM ASR, hybrid 50 Hz (discrete-only: 28.11)"
    testset: LibriTTS test-clean
  - name: CER
    value: 12.36
    system: "HybridLM ASR, hybrid 50 Hz (discrete-only: 14.48)"
    testset: LibriTTS test-clean
code_available: null
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/ploujnikov26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2606.27627"
related_concepts: [neural-codec, autoregressive-codec-tts, self-supervised-speech]
related_papers: ["neurips-2025-7Z3wQSu3mH", "2509.16195", "2306.06546", "2410.00037", "2409.05377", "2301.02111", "2209.03143", "2305.11000", "2406.14294", "2506.10274", "2508.19098", "2306.00814", "2110.13900", "1904.02882", "2204.02152", "2104.09494", "2212.04356", "1706.03762"]
field_significance:
  level: "moderate"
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
> **Artem Ploujnikov et al.** (Mila / Concordia University / Sapienza University of Rome / Inria) · [→ Paper](https://www.isca-archive.org/interspeech_2026/ploujnikov26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2606.27627) · Demo: ✗ · Code: ?
>
> HybridCodec adds a compressed continuous-residual stream to the FocalCodec token stream, and HybridLM generates the low-rate tokens autoregressively and then predicts all residuals in one non-autoregressive pass, so TTS keeps much of its quality at 12.5 Hz and 6.25 Hz token rates where a discrete-only model collapses.

## Problem

Discrete codec tokens make speech easy to model with a language model, but quantization discards fine acoustic detail such as speaker timbre and microprosody. The loss grows as the token rate drops, yet a low token rate is what makes autoregressive generation cheap. Prior remedies that reintroduce continuous features (diffusion heads, continuous autoregression, masked modeling) are task-specific. The authors ask whether one model can keep the efficiency of a low-rate discrete track and recover the lost detail from a continuous one, for both generation (TTS) and recognition (ASR).

## Method

**HybridCodec.** The codec extends FocalCodec ([[neurips-2025-7Z3wQSu3mH|FocalCodec]]). FocalCodec takes features from the first six layers of a pretrained WavLM, compresses them with a focal-modulation encoder, quantizes them with lookup-free Binary Spherical Quantization (BSQ), reconstructs the WavLM features with a focal decoder, and synthesizes the waveform with a Vocos decoder. HybridCodec keeps this discrete path and adds a second path. It computes the residual between the WavLM features and their dequantized approximation, and a dedicated residual focal encoder compresses that residual into a dimensionality-reduced continuous bottleneck. The residual encoder strides set the residual frame rate: 50, 25, 12.5 or 6.25 Hz. At decoding time, a residual focal decoder upsamples the residual back to the base resolution, the two streams are summed, and Vocos produces audio. The paper does not report codec parameter counts or the codec training objective in the text; the architecture figure shows a discriminator on the decoder output.

![Figure 1: Overview of the proposed architecture: HybridCodec (left) provides dual-path discrete-continuous compression, and HybridLM (right) unifies these representations through interleaved autoregressive and non-autoregressive decoding.](assets/interspeech-2026-2784/figure-2.png)

**HybridLM.** HybridLM is a GPT-style decoder-only Transformer (12 layers, 4 heads, d_model 512, d_ffn 2048) that runs in two modes with shared weights. In AR mode it generates the discrete tokens one step at a time. In NAR mode it receives the conditioning sequence concatenated with the upsampled generated tokens and predicts all continuous residuals in a single forward pass. Adaptive Layer Normalization (AdaLN) injects a learned mode embedding (AR or NAR) at every layer, to keep the classification and regression objectives from interfering. Training uses teacher forcing on both paths and sums an NLL loss on tokens with an MSE loss on residuals; residual targets pass through a signed-log transform. Speaker identity enters as a pretrained ECAPA-TDNN embedding, linearly projected and added to every source token embedding. The same model serves TTS (characters in, tokens and residuals out) and ASR (tokens and residuals in, text out).

![Figure 1 (right half): HybridLM, with autoregressive discrete-token prediction followed by a single non-autoregressive residual prediction step, applied to TTS and ASR.](assets/interspeech-2026-2784/figure-3.png)

**Step count.** With a discrete track downsampled by factor r, inference needs n_full / r + 1 Transformer steps. A 10-second sample at 50 Hz needs 500 AR steps; at a 12.5 Hz discrete rate it needs 126 (125 AR steps plus one NAR pass). The paper reports step counts only; it does not report wall-clock latency or real-time factor.

## Key Results

All experiments use LibriTTS (960 h for training, test-clean for evaluation). All metrics are objective: UTMOS, dWER from Whisper Small with greedy decoding, speaker similarity from WavLM-SV, plus code usage and normalized entropy for the codec. There is no listening test. NISQA is listed among the metrics in §4.1 but no NISQA value appears in either table.

**Resynthesis (Table 1).** The external baselines are DAC (50 Hz), Mimi (12.5 Hz), BigCodec (50 Hz) and FocalCodec (12.5 and 25 Hz), all using their released discrete tokens only. HybridCodec reaches a dWER of 1.47 to 1.50 at every residual rate (50, 25, 12.5 and 6.25 Hz), lower than every baseline (BigCodec 2.55, FocalCodec 25 Hz 3.30, Mimi 5.73, FocalCodec 12.5 Hz 7.94, DAC 20.04). On UTMOS, HybridCodec scores 3.98 to 4.09, below FocalCodec 12.5 Hz (4.22), FocalCodec 25 Hz (4.14) and BigCodec (4.11), and close to the reference recordings (4.09). On speaker similarity, BigCodec has the highest score (98.5); HybridCodec ranges from 96.2 (12.5 Hz) to 97.2 (50 Hz), above FocalCodec at 12.5 Hz (93.9) and Mimi (96.0). The comparison is not bitrate-matched: HybridCodec transmits a continuous residual on top of the discrete tokens, and the paper does not state the residual's dimensionality or an equivalent bitrate.

**TTS with HybridLM (Table 2).** The baseline here is the authors' own ablation, a discrete-only HybridLM on the frame-rate-matched public FocalCodec tokens; no external TTS system is compared. The hybrid gain grows as the token rate drops:

| Frame rate | UTMOS discrete / hybrid | dWER discrete / hybrid | SpkSim discrete / hybrid |
|---|---|---|---|
| 50 Hz | 4.07 / 4.14 | 16.10 / 11.67 | 0.924 / 0.926 |
| 25 Hz | 3.98 / 4.22 | 10.09 / 10.33 | 0.866 / 0.914 |
| 12.5 Hz | 1.99 / 4.10 | 32.97 / 14.79 | 0.853 / 0.905 |
| 6.25 Hz | 1.44 / 3.08 | 121.00 / 48.00 | 0.707 / 0.834 |

The hybrid model improves UTMOS and speaker similarity at every rate. dWER improves at 50, 12.5 and 6.25 Hz but is slightly worse at 25 Hz (10.33 vs 10.09). Absolute TTS intelligibility stays weak: the best hybrid dWER is 10.33, and 6.25 Hz reaches 48.00.

**ASR with HybridLM (Table 2).** Adding residuals lowers WER and CER at every rate, for example from 28.11 to 23.36 WER at 50 Hz and from 29.13 to 27.36 at 6.25 Hz. Absolute WERs of 23 to 31 on LibriTTS test-clean are high; the authors use greedy search and present ASR as a relative comparison, not a competitive recognizer.

## Novelty Assessment

The new components are the residual focal encoder and decoder that compress the quantization residual into a low-rate continuous stream, and the single-network AR plus one-step NAR decoding scheme with AdaLN mode switching. Coarse discrete tokens followed by a refinement stage are a familiar pattern (VALL-E's AR plus NAR split is the paper's own point of reference), but here the refinement is a continuous regression of the codec residual in one forward pass, with the same weights used for TTS and ASR.

The evidence is thinner than the framing. The only downstream comparison is against the authors' own discrete-only model; no external TTS or ASR system is evaluated. Speech quality is measured only with automatic predictors. The "fewer AR steps" benefit is relative to a 50 Hz discrete model: a discrete-only model at the same low rate needs the same number of AR steps, so the gain at a fixed rate is quality, not speed. The models are small (12 layers, d_model 512) and trained only on LibriTTS, so scaling behaviour is untested.

## Field Significance

Moderate — The paper offers controlled evidence that predicting a continuous codec residual in one non-autoregressive pass recovers most of the quality a discrete token LM loses at 12.5 and 6.25 Hz token rates. It suggests that low-rate discrete tracks do not have to carry all acoustic detail. Its LibriTTS-only, objective-only evaluation against an in-house ablation makes it a promising design point rather than a demonstrated replacement for existing codec LMs.

## Claims

- **supports:** Pairing low-rate discrete codec tokens with a continuous residual stream reduces the reconstruction degradation that discrete-only codecs show at low frame rates.
  > *Evidence:* In resynthesis on LibriTTS test-clean, HybridCodec keeps dWER between 1.47 and 1.50 from 50 Hz down to 6.25 Hz, while discrete-only FocalCodec rises from 3.30 at 25 Hz to 7.94 at 12.5 Hz, and Mimi at 12.5 Hz reaches 5.73. *(§5, Table 1)*
- **supports:** In codec-token TTS, a single non-autoregressive pass that predicts continuous residuals after autoregressive token generation recovers naturalness and speaker similarity lost at low token rates, and the benefit grows as the rate falls.
  > *Evidence:* Against the same HybridLM trained on discrete tokens only, the hybrid model raises UTMOS from 1.99 to 4.10 and SpkSim from 0.853 to 0.905 at 12.5 Hz, and UTMOS from 1.44 to 3.08 and SpkSim from 0.707 to 0.834 at 6.25 Hz, while adding one forward pass to the AR steps. *(§3.3, §5, Table 2)*
- **complicates:** Continuous refinement does not fully remove the intelligibility cost of very low token rates in codec-LM TTS, and its effect on intelligibility is not uniform across rates.
  > *Evidence:* The hybrid model's dWER is 48.00 at 6.25 Hz and 14.79 at 12.5 Hz, against 1.50 and 1.47 in resynthesis at the same rates; at 25 Hz it is slightly worse than discrete-only (10.33 vs 10.09). *(§5, Tables 1 and 2)*
- **supports:** Continuous acoustic information alongside discrete speech tokens improves, rather than interferes with, speech recognition by a token language model.
  > *Evidence:* Feeding tokens plus residuals to HybridLM lowers ASR WER at every rate (28.11 to 23.36 at 50 Hz, 31.48 to 28.36 at 25 Hz, 28.50 to 25.94 at 12.5 Hz, 29.13 to 27.36 at 6.25 Hz), with CER falling in step. *(§5, Table 2)*

## Limitations and Open Questions

> [!warning]
> All quality results come from automatic predictors (UTMOS, Whisper-based dWER, WavLM-SV similarity) on LibriTTS only, and the downstream TTS and ASR baselines are the authors' own discrete-only ablations; no listening test and no external TTS or ASR system is reported.

- The codec comparison is not bitrate-matched. The continuous residual adds information beyond the discrete tokens, and the paper does not report its dimensionality or an equivalent bitrate, so HybridCodec's lower dWER than DAC, Mimi or BigCodec is not a like-for-like comparison.
- The speed argument rests on AR step counts. No wall-clock latency, real-time factor or model size is reported, and the extra NAR pass runs over the full-rate sequence.
- §5 describes the TTS evaluation as a zero-shot setting, but speaker identity is supplied as an ECAPA-TDNN embedding rather than an audio prompt, and the paper does not state whether the 1,000 evaluation utterances come from speakers unseen in training.
- The resynthesis prose in §5 cites a 12.5 Hz speaker similarity of 97.1; in Table 1 that value belongs to the 6.25 Hz row, and the 12.5 Hz row reads 96.2. This page uses the table values.
- Code and models are announced for release within SpeechBrain; no repository link is given in the paper.
- Absolute TTS intelligibility (best dWER 10.33) and ASR accuracy (best WER 23.36) are far from competitive systems, so it is open whether the hybrid gains hold for larger, stronger models.

## Wiki Connections

- [[neural-codec|Neural Audio Codec]] — HybridCodec adds a compressed continuous-residual path to a BSQ-quantized focal-modulation codec and keeps resynthesis dWER near 1.5 down to 6.25 Hz.
- [[autoregressive-codec-tts|Autoregressive Codec TTS]] — HybridLM generates low-rate codec tokens autoregressively for TTS and appends a single non-autoregressive residual prediction step.
- [[self-supervised-speech|Self-Supervised Speech]] — the codec encodes and reconstructs features from the first six layers of a pretrained WavLM, so the whole representation depends on self-supervised pre-training.
- [[neurips-2025-7Z3wQSu3mH|FocalCodec]] — HybridCodec extends FocalCodec with a residual pathway, and the discrete-only baselines in both tables use the public FocalCodec tokens.
- [[2509.16195|FocalCodec-Stream]] — cited alongside FocalCodec as the codec family that HybridCodec builds on.
- [[2410.00037|Moshi]] — its Mimi codec is the external 12.5 Hz baseline in resynthesis, with higher dWER (5.73) and slightly lower speaker similarity (96.0) than HybridCodec at 12.5 Hz.
- [[2409.05377|BigCodec]] — 50 Hz resynthesis baseline that keeps the highest speaker similarity (98.5) and comparable UTMOS, but higher dWER (2.55) than HybridCodec.
- [[2306.06546|DAC]] — 50 Hz resynthesis baseline, the weakest in Table 1 on UTMOS (1.29) and dWER (20.04).
- [[2301.02111|VALL-E]] — the AR plus NAR codec-LM reference point; HybridLM differs by predicting continuous residuals and accepting mixed discrete-continuous prompts.
- [[2406.14294|DASB]] — supplies the dWER protocol with Whisper Small and greedy decoding that the paper adopts.
- [[2110.13900|WavLM]] — its first six layers form the codec's base encoder, and a WavLM speaker-verification model scores speaker similarity.
