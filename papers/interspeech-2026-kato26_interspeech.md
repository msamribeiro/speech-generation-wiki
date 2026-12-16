---
id: "interspeech-2026-kato26_interspeech"
title: "Coco-VC: Degradation-Robust Streaming Voice Conversion System on the Listener Side"
authors: ["Ryo Kato", "Ryutaro Matsunaga", "Toshio Imamura", "Akinori Maeda", "Shuhei Takahara", "Shinnosuke Takamichi"]
organization: "SoftBank / University of Tokyo / Keio University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [VC]
architecture: []
conditioning: [speaker-conditioned]
training: [distillation, supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["960-hour public data (corpus not named)", "61,840-hour in-domain private telephony data"]
datasets_eval: ["FLEURS-8k (simulated noisy telephony)", "VCTK", "private simulated complaint calls"]
metrics:
  - name: WER
    value: 0.338
    system: Coco-VC
    testset: FLEURS-8k (simulated noisy telephony)
  - name: UTMOS
    value: 3.214
    system: Coco-VC
    testset: FLEURS-8k (simulated noisy telephony)
  - name: WER
    value: 0.097
    system: Coco-VC
    testset: VCTK
  - name: UTMOS
    value: 4.041
    system: Coco-VC
    testset: VCTK
  - name: WER
    value: 0.451
    system: StreamVC
    testset: FLEURS-8k (simulated noisy telephony)
  - name: UTMOS
    value: 3.271
    system: StreamVC
    testset: FLEURS-8k (simulated noisy telephony)
  - name: WER
    value: 0.083
    system: StreamVC
    testset: VCTK
  - name: UTMOS
    value: 3.701
    system: StreamVC
    testset: VCTK
  - name: WER
    value: 0.125
    system: Coco-VC (61,840-hour private data)
    testset: private simulated complaint calls
  - name: UTMOS
    value: 3.35
    system: Coco-VC (61,840-hour private data)
    testset: private simulated complaint calls
  - name: WER
    value: 0.363
    system: Coco-VC (960-hour public data)
    testset: private simulated complaint calls
  - name: UTMOS
    value: 3.08
    system: Coco-VC (960-hour public data)
    testset: private simulated complaint calls
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/kato26_interspeech.html"
related_concepts: [voice-conversion, streaming-tts, self-supervised-speech]
related_papers: ["2204.02152", "2212.04356", "2306.00814", "2205.12446"]
field_significance:
  level: "low"
  type: [engineering-integration]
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
> **Ryo Kato et al.** (SoftBank / University of Tokyo / Keio University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/kato26_interspeech.html) · Demo: ? · Code: ?
>
> Coco-VC is a Show & Tell demonstration of streaming voice conversion run on the listener's side of a telephone call: a causal content encoder, trained to map degraded 8 kHz telephony speech onto clean features distilled from ContentVec and the Whisper encoder, lets the listener convert a hard-to-understand caller into a clear target voice on a CPU-only laptop.

## Problem

Voice conversion is normally deployed on the speaker's side, where the speaker can control the microphone, room and speaking style. In a phone call, the listener receives speech degraded by the caller's timbre, the acoustic environment and the telephone channel, and the speaker has no way to know how clearly they come across. A listener-side system has to convert speech that is already degraded, in a streaming setting with low latency. Streaming VC encoders trained on clean speech are not built for this input.

## Method

The system follows the StreamVC layout (Figure 3 of the paper): a content encoder, a frozen F0 estimator and a speaker encoder conditioned on a target speaker ID feed a decoder that synthesizes the converted waveform. Target speakers are a set of predefined profiles that the listener can switch mid-stream through a GUI.

The content encoder is a lightweight student built from causal ConvNeXt blocks with zero look-ahead padding. It processes 20 ms frames (20 ms base algorithmic latency); overlap-add raises the total algorithmic latency to 40 ms. The demo decoder is a lightweight Vocos-based decoder trained on large in-domain data. Model size is not reported.

Training uses two ideas together:

- **Multi-teacher distillation.** A dual-head projection on the student output predicts the features of two frozen teachers: ContentVec (a self-supervised model, chosen for speaker-invariant content and prosodic information) and the Whisper encoder (chosen for robust linguistic features). The authors motivate the second teacher by the biases of a single self-supervised teacher.
- **Asymmetric telephony augmentation.** The teachers see clean 16 kHz speech, while the student sees the same speech corrupted to 8 kHz by a telephony degradation pipeline (codec artifacts, signal distortion, reverberation and noise). The student therefore learns enhancement and content extraction in one encoder.

The paper gives no loss weights, teacher layers, degradation parameters or training-set composition for the public-data model. On a CPU-only Apple M2 laptop the demo reaches about 80 ms end-to-end latency; a Windows laptop with an integrated GPU reaches about 160 ms, which the authors attribute to OS audio buffering rather than the model (§2).

## Key Results

All evaluation is objective (WER from an ASR system and UTMOS); there is no listening test and no speaker-similarity metric.

- **Public benchmark against StreamVC (Table 1).** Both systems use the same StreamVC decoder, so the comparison isolates the encoder. On FLEURS-8k with simulated noisy telephony, Coco-VC lowers WER from 0.451 to 0.338 (about 25% relative), while UTMOS drops slightly (3.271 to 3.214). On clean VCTK, Coco-VC raises UTMOS from 3.701 to 4.041 but its WER is higher than StreamVC's (0.097 vs 0.083). The paper's text does not comment on the VCTK WER regression.
- **Training data (Table 2).** On a private test set of simulated complaint calls, a model trained on 61,840 hours of in-domain private data reaches WER 0.125 and UTMOS 3.35, against WER 0.363 and UTMOS 3.08 for a variant trained on 960 hours of public data (a 0.238 absolute WER reduction).

The Table 2 comparison changes data scale and domain together, so it does not show what the distillation or augmentation contributes. Neither table ablates the second teacher or the telephony augmentation.

## Novelty Assessment

The contribution is engineering integration. The base layout is StreamVC; knowledge distillation from ContentVec and Whisper into a causal encoder and training on synthetically degraded inputs against clean-feature targets are known techniques. The new elements are the listener-side framing for telephony, the combination of two teachers with asymmetric clean/degraded training, and a working CPU-only demo. As a 2-page Show & Tell paper, the evidence is thin: one baseline, two objective metrics, and no ablation of the components the paper presents as its method.

## Field Significance

Low — The paper is a deployment-oriented demonstration that a distilled streaming content encoder can make voice conversion usable on degraded telephone speech at the receiving end. Its main value for the field is the listener-side use case and the objective evidence that degradation-aware encoder training lowers WER on noisy narrowband input, at a small naturalness cost on that input.

## Claims

- **supports:** Training a streaming VC content encoder to predict clean-speech features from degraded narrowband input improves the intelligibility of converted speech under telephony conditions.
  > *Evidence:* With the decoder held fixed, the degradation-trained Coco-VC encoder lowers WER on simulated noisy telephony FLEURS-8k from 0.451 (StreamVC encoder) to 0.338. *(§4, Table 1)*
- **complicates:** Robustness gains for degraded input in voice conversion do not transfer uniformly across intelligibility and naturalness, or across clean and degraded conditions.
  > *Evidence:* On FLEURS-8k, Coco-VC's UTMOS is slightly below StreamVC's (3.214 vs 3.271) despite the WER gain; on clean VCTK the pattern reverses, with higher UTMOS (4.041 vs 3.701) but higher WER (0.097 vs 0.083). *(§4, Table 1)*
- **supports:** In-domain training data at scale strongly improves voice conversion on degraded telephony speech.
  > *Evidence:* On private simulated complaint calls, training on 61,840 hours of in-domain private data gives WER 0.125 and UTMOS 3.35, against WER 0.363 and UTMOS 3.08 for a model trained on 960 hours of public data. *(§4, Table 2)*
- **supports:** Causal streaming voice conversion can run with tens of milliseconds of latency on CPU-only consumer hardware.
  > *Evidence:* A causal ConvNeXt encoder with 40 ms algorithmic latency gives about 80 ms end-to-end latency on a CPU-only Apple M2 laptop. *(§2, §3)*

## Limitations and Open Questions

> [!warning]
> The components the paper presents as its method (multi-teacher distillation and telephony augmentation) are never ablated, and the strongest result (Table 2) comes from a private test set and private training data that change data scale and domain at the same time.

- There is no human listening test and no speaker-similarity measure, so conversion quality toward the target voice is not evaluated, only intelligibility and predicted naturalness.
- The training data for the Table 1 Coco-VC model is not specified, so it is unclear whether the comparison with StreamVC also differs in training data.
- Training details (loss weights, teacher layers, degradation parameters, model size) are not reported.
- Converting a caller into a different voice on the listener's side raises consent and identity questions that the paper does not discuss.

## Wiki Connections

- [[voice-conversion|Voice Conversion]] — Contributes a listener-side, telephony-robust streaming VC system with predefined target speakers.
- [[streaming-tts|Streaming TTS]] — A causal, zero-look-ahead content encoder (40 ms algorithmic latency) gives about 80 ms end-to-end streaming VC latency on a CPU-only laptop.
- [[self-supervised-speech|Self-Supervised Speech]] — Distills the self-supervised ContentVec model (with the Whisper encoder) into a lightweight causal content encoder.
- [[2212.04356|Whisper]] — Whisper's encoder is one of the two frozen distillation teachers, used for robust linguistic features.
- [[2306.00814|Vocos]] — The demo system's lightweight waveform decoder is Vocos-based.
- [[2204.02152|UTMOS]] — UTMOS is the naturalness metric in both evaluation tables.
- [[2205.12446|FLEURS]] — A narrowband, noise-corrupted FLEURS variant (FLEURS-8k) is the public telephony test set.
