---
id: "interspeech-2026-2941"
title: "ZipCodec: Simple and Pretrained-Model-Free Speech Tokenizer via Flow-Matching"
authors: ["Lingxuan Ye", "Han Zhu", "Liyong Guo", "Zengwei Yao", "Wei Kang", "Fangjun Kuang", "Zhifeng Han", "Long Lin", "Daniel Povey"]
organization: "Xiaomi"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [codec, TTS]
architecture: [flow-matching]
conditioning: [text-conditioned, zero-shot, prompt-conditioned]
training: [self-supervised, distillation, supervised]
model_size: "4.4M encoder params; 136.5M total (including the Vocos vocoder); downstream TTS model size not reported"
codec_used: "ZipCodec (proposed): FSQ, 23.44 Hz, ~1.97 kbps, mel-spectrogram output with Vocos vocoder"
datasets_train: ["Emilia (Chinese and English subsets, ~96.7k h)", "LibriTTS (~585 h, ablation models)", "downstream TTS training data not reported"]
datasets_eval: ["LibriSpeech-PC test-clean", "Seed-TTS test-en", "Seed-TTS test-zh"]
metrics:
  - name: WER
    value: 2.21
    system: ZipCodec (reconstruction)
    testset: LibriSpeech-PC test-clean (Table 1)
  - name: SPK-SIM
    value: 0.884
    system: ZipCodec (reconstruction, SIM-o)
    testset: LibriSpeech-PC test-clean (Table 1)
  - name: PESQ
    value: 2.778
    system: ZipCodec (reconstruction)
    testset: LibriSpeech-PC test-clean (Table 1)
  - name: WER
    value: 2.52
    system: ZipCodec (reconstruction)
    testset: Seed-TTS test-en (Table 1)
  - name: SPK-SIM
    value: 0.871
    system: ZipCodec (reconstruction, SIM-o)
    testset: Seed-TTS test-en (Table 1)
  - name: WER
    value: 1.57
    system: ZipCodec (reconstruction; Paraformer-zh ASR)
    testset: Seed-TTS test-zh (Table 1)
  - name: SPK-SIM
    value: 0.893
    system: ZipCodec (reconstruction, SIM-o)
    testset: Seed-TTS test-zh (Table 1)
  - name: PESQ
    value: 2.862
    system: ZipCodec-distill (reconstruction, 3 NFE)
    testset: LibriSpeech-PC test-clean (Table 1)
  - name: WER
    value: 2.16
    system: NAR zero-shot TTS on ZipCodec tokens
    testset: LibriSpeech-PC test-clean (Table 3)
  - name: SPK-SIM
    value: 0.597
    system: NAR zero-shot TTS on ZipCodec tokens (SIM-o)
    testset: LibriSpeech-PC test-clean (Table 3)
  - name: UTMOS
    value: 4.08
    system: NAR zero-shot TTS on ZipCodec tokens
    testset: LibriSpeech-PC test-clean (Table 3)
code_available: true
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/ye26d_interspeech.html"
related_concepts: [neural-codec, flow-matching, zero-shot-tts]
related_papers: ["2502.06490", "2210.13438", "2308.16692", "2410.00037", "2506.23325", "2412.10117", "2405.00233", "2503.01710", "interspeech-2025-0468", "2309.07405", "2408.17175", "2502.04128", "2106.07447", "2025.acl-long.313", "2506.13053", "2306.00814", "2407.05361", "2406.02430", "2409.00750", "2604.00688", "2110.13900", "2204.02152"]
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
> **Lingxuan Ye et al.** (Xiaomi) · [→ Paper](https://www.isca-archive.org/interspeech_2026/ye26d_interspeech.html) · Demo: ? · Code: ✓
>
> ZipCodec shows that a speech tokenizer with a 4.4M-parameter encoder, trained in one stage with no pretrained teacher, can match or beat much larger semantic tokenizers. A Zipformer flow-matching decoder handles acoustic reconstruction, and a self-supervised consistency loss strengthens the encoder's semantic content.

## Problem

Speech tokenizers for LLM-based speech generation try to close the "semantic gap" of pure compression codecs such as EnCodec. Current solutions use one of two routes. Some distill from pretrained models or add supervised ASR objectives. Others attach pretrained semantic encoders such as HuBERT or Whisper as side models. Both routes need extra pretrained models, labelled data or multi-stage training, and they make tokenizer encoders very large. The paper asks whether this encoder size and pipeline complexity are needed to get semantically rich tokens.

## Method

ZipCodec is a flow-matching autoencoder with a quantization bottleneck. It works on 24 kHz mel-spectrograms (Vocos settings) rather than waveforms or STFT, and a Vocos vocoder converts the output to a waveform. Two stride-2 convolution layers downsample the mel frames by 4. A small Zipformer encoder follows (4 layers, dimension 192, feedforward 512, 4.4M parameters). The Finite Scalar Quantization (FSQ) bottleneck has 11 groups of 3 channels with levels [8, 5, 5]. This gives a 23.44 Hz token rate and about 1.97 kbps.

For decoding, the dequantized embeddings are repeated 4 times along the time axis. They condition a Zipformer flow-matching decoder (embedding 512, feedforward 1536, five stacks with downsampling rates [1, 2, 4, 2, 1] and layer counts [2, 2, 4, 4, 4]). The decoder is trained with the optimal-transport conditional flow-matching (CFM) loss. Condition dropout during training enables classifier-free guidance (CFG) at inference. Inference uses an Euler solver with 10 NFE, guidance scale 0.5 and a logit-normal time schedule. Encoder, quantizer and decoder are trained jointly in one stage. The total model has 136.5M parameters, including the vocoder.

![Figure 1: Overall illustration of the proposed method: the ZipCodec architecture (left) and the ECR loss (right).](assets/interspeech-2026-2941/figure-2.png)

The Encoder Consistency Regularization (ECR) loss adds a self-supervised semantic signal without a teacher. Each clean utterance gets an augmented copy with additive Gaussian noise at an SNR drawn from {10, 20, 30} dB. Both copies pass through the shared encoder. A symmetric stop-gradient cosine loss pulls the two encoder outputs together. The total loss averages the CFM losses of the clean and augmented branches and adds ECR with weight λ = 0.25. The authors argue that small additive noise changes local spectral detail but not linguistic content, so ECR pushes the encoder toward noise-invariant (semantic) structure.

ZipCodec-distill reduces inference cost by flow distillation. The student decoder takes the guidance scale as an extra embedding. It learns to match the teacher's two-step CFG ODE trajectory in a single velocity prediction. The encoder stays frozen, so the tokens do not change, and inference needs 3 NFE without a separate unconditional pass. Models are trained on the Chinese and English subsets of Emilia (about 96.7k hours, 400k iterations). Ablation models are trained on LibriTTS.

For the downstream check, the authors build a discrete-token non-autoregressive (NAR) zero-shot TTS model in the style of MaskGCT and OmniVoice. They train it separately on each tokenizer's tokens with an identical configuration. The paper does not report the TTS model's size or training data.

## Key Results

**Reconstruction (Table 1).** The comparison covers six tokenizers, evaluated from official checkpoints, on LibriSpeech-PC test-clean, Seed-TTS test-en and Seed-TTS test-zh. ZipCodec or ZipCodec-distill gives the best value in every WER, SIM-o, PESQ and ViSQOL column. On LibriSpeech-PC, ZipCodec reaches WER 2.21, SIM-o 0.884, PESQ 2.778 and ViSQOL 4.46. The strongest baseline values in those columns are 2.36 (XY-Tokenizer), 0.852, 2.583 and 4.26 (all SpeechTokenizer). On Seed-TTS test-zh, ZipCodec reaches WER 1.57 (distill 1.56), against 1.77 for XY-Tokenizer, and SIM-o 0.893 against 0.865. The phrase "encoders more than 20 times larger" refers to four of the outperformed baselines: XCodec (121.9M encoder), XY-Tokenizer (263.4M), BiCodec (360.0M) and XCodec 2.0 (635.8M). SpeechTokenizer (67.7M encoder) and EnCodec (8.0M encoder) are also outperformed.

Bitrate is not matched across the comparison. ZipCodec runs at 1.97 kbps. That is about twice XY-Tokenizer (1.00), BiCodec (1.04) and XCodec 2.0 (0.80), and above EnCodec (1.50). Only XCodec (2.00) and SpeechTokenizer (4.00) run at the same or a higher bitrate. Even so, ZipCodec beats SpeechTokenizer at half its bitrate on every metric. Its 23.44 Hz frame rate is the second lowest, after XY-Tokenizer at 12.5 Hz. Vocos resynthesis from ground-truth mels sets a ceiling: on LibriSpeech-PC, Vocos alone drops PESQ from 4.644 to 3.600.

**Distillation (Table 1).** At 3 NFE, ZipCodec-distill stays close to the 10-NFE CFG model. It improves PESQ (2.862 vs 2.778 on LibriSpeech-PC) and slightly lowers ViSQOL (4.37 vs 4.46). WER and SIM-o are about equal.

**ECR ablation (Table 2, LibriTTS-trained models).** Setting λ = 0.25 lowers WER from 2.41 (no ECR) to 2.28, a 5.4% relative reduction. SIM-o rises from 0.885 to 0.892, PESQ from 2.79 to 2.86 and ViSQOL from 4.45 to 4.47. Higher weights (0.5, 0.75) give smaller WER gains.

**Downstream NAR zero-shot TTS (Table 3, LibriSpeech-PC test-clean).** The TTS backbone is fixed and only the codec changes. ZipCodec tokens give WER 2.16, SIM-o 0.597 and UTMOS 4.08. XY-Tokenizer gives 2.47 / 0.436 / 3.97, and XCodec gives 4.45 / 0.493 / 3.67. ZipCodec is best on all three metrics. This comparison includes only two baselines and does not include the lower-bitrate XCodec 2.0 or BiCodec.

## Novelty Assessment

The new parts are (1) the claim, with evidence, that a lightweight encoder is enough when a strong flow-matching decoder does the acoustic work, and (2) the ECR loss. Flow-matching (diffusion) autoencoders for tokenization, FSQ, CFG and flow distillation for few-step inference are all established. Flow distillation follows the same group's ZipVoice recipe. ECR applies the clean-versus-augmented consistency regularization of CR-CTC to a tokenizer encoder without labels. It is a simple, cheap addition, but its measured benefit is modest (5.4% relative WER on LibriTTS-trained models). The "semantic" benefit is measured only as WER of reconstructed speech and as downstream TTS intelligibility. The paper runs no understanding probe, such as ASR or a spoken-LLM task on the tokens. So the claim that the tokens are "semantic-rich" rests on intelligibility rather than linguistic content as such.

## Field Significance

Moderate — The paper offers a clean counterpoint to the trend of attaching ever-larger pretrained semantic encoders to speech tokenizers. A 4.4M-parameter encoder trained from scratch in one stage, paired with a strong flow-matching decoder, matches or beats teacher-distilled and side-model tokenizers on reconstruction intelligibility and on a controlled downstream TTS test. The bitrate mismatch with the lowest-rate baselines and the lack of understanding-task probes limit how far the "semantic" conclusion extends.

## Claims

- **supports:** In a speech tokenizer, a strong generative decoder can take over acoustic reconstruction, so a very small encoder trained from scratch is enough for high intelligibility and speaker fidelity.
  > *Evidence:* ZipCodec's 4.4M-parameter encoder with a Zipformer flow-matching decoder (or its distilled variant) gives the best WER, SIM-o, PESQ and ViSQOL in Table 1 on LibriSpeech-PC test-clean and Seed-TTS en/zh. The outperformed baselines include tokenizers with 121.9M to 635.8M-parameter encoders (XCodec, XY-Tokenizer, BiCodec, XCodec 2.0). *(§3.5, Table 1)*
- **supports:** Self-supervised consistency between clean and noise-augmented inputs can raise the linguistic content of speech tokens without pretrained teachers or labels.
  > *Evidence:* With the ECR loss at weight 0.25, reconstruction WER falls from 2.41 to 2.28 (5.4% relative) on LibriSpeech-PC test-clean. SIM-o, PESQ and ViSQOL also improve slightly. Larger weights give smaller gains. *(§2.2, §3.6, Table 2)*
- **supports:** When the downstream TTS model is held fixed, the choice of speech tokenizer substantially changes zero-shot TTS intelligibility, speaker similarity and naturalness.
  > *Evidence:* An NAR zero-shot TTS backbone trained identically on each codec's tokens gives WER 2.16 / SIM-o 0.597 / UTMOS 4.08 with ZipCodec, 2.47 / 0.436 / 3.97 with XY-Tokenizer, and 4.45 / 0.493 / 3.67 with XCodec. *(§3.7, Table 3)*
- **supports:** Flow distillation can cut a flow-matching codec decoder to a few function evaluations, with guidance absorbed into the student, at little cost in reconstruction quality.
  > *Evidence:* ZipCodec-distill uses 3 NFE without a separate unconditional pass, instead of 10 NFE with CFG. It keeps WER and SIM-o roughly unchanged (LibriSpeech-PC WER 2.26 vs 2.21), improves PESQ (2.862 vs 2.778) and lowers ViSQOL (4.37 vs 4.46). *(§2.3, §3.5, Table 1)*
- **complicates:** Comparisons between speech tokenizers often mix bitrates and vocoder ceilings, which limits conclusions about which design is better.
  > *Evidence:* ZipCodec runs at 1.97 kbps against 0.80 to 1.04 kbps for XCodec 2.0, XY-Tokenizer and BiCodec. Its external Vocos vocoder alone lowers PESQ from 4.644 to 3.600 on ground-truth mels, so the vocoder caps the tokenizer's acoustic scores. *(§3.5, Table 1)*

## Limitations and Open Questions

- The reconstruction comparison is not bitrate-matched. ZipCodec uses about twice the bitrate of XY-Tokenizer, BiCodec and XCodec 2.0. The paper does not show a lower-bitrate ZipCodec variant, so its advantage over the low-rate tokenizers may partly come from bitrate.
- Only the encoder is lightweight. The decoder is iterative: 10 NFE with CFG (20 forward passes) or 3 NFE after distillation. With Vocos, the model has 136.5M parameters in total. The paper reports no decoding speed or latency, and does not state whether the model supports streaming.
- The "semantic" capacity is measured only as WER of reconstructed or generated speech. There is no ASR probe, spoken-language-understanding task or LLM-based downstream task on the tokens, although the paper motivates tokenizers as an interface to LLMs.
- The ECR ablation uses LibriTTS-trained models from a single run, and the gains are small. Whether ECR helps equally at Emilia scale is not shown.
- The downstream TTS check covers one NAR backbone, two baselines (XCodec and XY-Tokenizer) and one English test set. The TTS model size and training data are not reported. There is no autoregressive LM-based TTS test and no human listening test; UTMOS is the only naturalness measure.

## Wiki Connections

- [[neural-codec|Neural Audio Codec]] — Proposes a single-stage, pretrained-model-free FSQ speech tokenizer whose 4.4M-parameter encoder rivals far larger semantic tokenizers.
- [[flow-matching|Flow Matching]] — Uses a Zipformer conditional flow-matching decoder with CFG as the tokenizer's reconstruction path, plus flow distillation for 3-NFE decoding.
- [[zero-shot-tts|Zero-Shot TTS]] — Tests the tokens in a discrete-token NAR zero-shot TTS model with prompt-based speaker cloning on LibriSpeech-PC test-clean.
- [[2210.13438|EnCodec]] — Acoustic-compression codec baseline, given as the example of codecs whose tokens lack semantic content; ZipCodec beats it on every reconstruction metric.
- [[2308.16692|SpeechTokenizer]] — Semantic-distillation baseline (67.7M encoder, 4.00 kbps), the strongest baseline on several acoustic metrics, which ZipCodec beats at half the bitrate.
- [[2408.17175|X-Codec]] — Semantic side-model baseline (XCodec) in both the reconstruction comparison and the downstream TTS test.
- [[2502.04128|Llasa]] — Source of the XCodec 2.0 tokenizer, the largest-encoder baseline (635.8M) and the lowest-bitrate one (0.80 kbps).
- [[2506.23325|XY-Tokenizer]] — Strongest low-bitrate baseline in reconstruction WER and the second baseline in the downstream TTS comparison.
- [[2503.01710|Spark-TTS]] — Source of the BiCodec tokenizer baseline (360.0M encoder).
- [[2506.13053|ZipVoice]] — Earlier flow-matching TTS work from the same group, whose flow-distillation recipe ZipCodec-distill follows.
- [[2306.00814|Vocos]] — Vocoder that turns ZipCodec's mel output into waveform; it sets the upper bound on reconstruction quality.
