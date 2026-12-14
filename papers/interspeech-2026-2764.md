---
id: "interspeech-2026-2764"
title: "FlowEdit: Associative Memory for Lifelong Pronunciation Adaptation in Flow-Matching TTS"
authors: ["Harshit Singh", "Ayush Pratap Singh", "Nityanand Mathur"]
organization: "University of Maryland / TU Darmstadt / Smallest AI"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS]
architecture: [flow-matching]
conditioning: [text-conditioned]
training: []
model_size: "335M params (frozen F5-TTS backbone; only per-correction perturbations and the Hopfield memory are learned)"
codec_used: "none (mel-spectrogram with HiFi-GAN vocoder)"
datasets_train: ["not applicable (no weight training; each correction is optimized from one user reference recording)"]
datasets_eval: ["POLYGLOT-NOUNS (312 proper nouns, 18 language families, 1,560 utterances; new)", "LibriTTS-R (500 held-out utterances, general-speech forgetting)", "VCTK (12 speakers, cross-speaker transfer)"]
metrics:
  - name: PER (target word, wav2vec 2.0)
    value: "3.1 ± 0.3"
    system: FlowEdit
    testset: POLYGLOT-NOUNS
    source: Table 1
  - name: PER (target word, wav2vec 2.0)
    value: "42.5 ± 1.2"
    system: F5-TTS zero-shot
    testset: POLYGLOT-NOUNS
    source: Table 1
  - name: PER (target word, wav2vec 2.0)
    value: "8.2 ± 0.5"
    system: full fine-tuning
    testset: POLYGLOT-NOUNS
    source: Table 1
  - name: PER (target word, wav2vec 2.0)
    value: "11.8 ± 0.9"
    system: LoRA
    testset: POLYGLOT-NOUNS
    source: Table 1
  - name: PER (general speech)
    value: 4.1
    system: FlowEdit
    testset: LibriTTS-R (500 utterances)
    source: Table 1
  - name: PER (general speech)
    value: 15.3
    system: full fine-tuning
    testset: LibriTTS-R (500 utterances)
    source: Table 1
  - name: MCD
    value: 3.22
    system: FlowEdit
    testset: POLYGLOT-NOUNS
    source: Table 1
  - name: Human evaluation score
    value: 78.6
    system: FlowEdit
    testset: POLYGLOT-NOUNS (24 listeners, hidden anchor; scale not reported)
    source: Table 1
  - name: Human evaluation score
    value: 72.1
    system: F5-TTS zero-shot
    testset: POLYGLOT-NOUNS (24 listeners, hidden anchor; scale not reported)
    source: Table 1
  - name: PER (morphological transfer, overall)
    value: 8.4
    system: FlowEdit
    testset: POLYGLOT-NOUNS unseen inflected variants
    source: Table 4
code_available: false
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/singh26c_interspeech.html"
url_preprint: "https://arxiv.org/abs/2606.20518"
related_concepts: [flow-matching, subjective-evaluation]
related_papers: ["2025.acl-long.313", "2601.17086", "2309.03199", "2301.02111", "2010.05646", "2305.18802"]
field_significance:
  level: "moderate"
  type: [architectural-novelty, evaluation-contribution]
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
> **Harshit Singh et al.** (University of Maryland / TU Darmstadt / Smallest AI) · [→ Paper](https://www.isca-archive.org/interspeech_2026/singh26c_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2606.20518) · Demo: ✗ · Code: ✗
>
> FlowEdit fixes proper-noun mispronunciations in a frozen flow-matching TTS model by optimizing a small text-embedding perturbation against one reference recording. It stores each correction in a gated Modern Hopfield memory, so later inputs retrieve it and no model weights change.

## Problem

Deployed end-to-end TTS models such as F5-TTS read raw text or BPE without an explicit phoneme bottleneck. As a result, a mispronounced proper noun or loanword stays wrong until the model is retrained. The usual fixes scale poorly. G2P lexicons fail on polyglot names that follow no standard rules. Forcing user-supplied phonemes requires IPA knowledge. Fine-tuning risks catastrophic forgetting and voice drift. Weight-editing methods such as null-space editing (SonoEdit, by an overlapping author group) can interfere with each other as edits accumulate. The paper asks for a correction mechanism that needs only audio feedback, persists across sessions and leaves the base model untouched.

## Method

The backbone is F5-TTS (a 22-layer DiT, d = 1024, 335M parameters, conditional flow matching), used with a HiFi-GAN vocoder and kept fully frozen. Synthesis integrates the learned ODE with 32 fixed Euler steps. The authors rely on the fact that this sampling pass is differentiable with respect to the text conditioning c. They therefore optimize the input, not the weights θ (latent input optimization).

A correction runs in three stages:

1. **Detection and grounding.** The user supplies a reference recording of the target word said correctly, paired with its text. Whisper-Large-v3 forced alignment locates the word and gives the target token indices. The span is widened by one token on each side to absorb tokenizer boundary errors.
2. **Latent input optimization.** A perturbation δ, initialized at zero and masked to the target tokens, is added to the text-encoder embeddings. It minimizes the mel-spectrogram distance between the frozen model's output and the reference, plus an L2 penalty (λ = 0.001). Gradients pass back through the ODE solver with the adjoint sensitivity method, so memory stays at about 3.2 GB whatever the step count. Optimization uses Adam for 50 steps with gradient clipping, a cosine learning-rate schedule (0.01 to 0.001) and time-stretch and gain augmentation of the reference. One correction takes about 15 s on an A100 at N = 32 (8 s at N = 16, 54 s at N = 128).
3. **Associative memory.** A Hopfield Refiner, inserted after the text encoder, stores each correction as a key-value pair. The key is the pooled text embedding of the corrected span; the value is the pooled δ\*. At inference, queries attend over the stored keys with a Modern Hopfield (softmax) update. A sigmoid similarity gate with a learned threshold (τ ≈ 5.0) scales the retrieved edit, which suppresses retrieval for unrelated words. Soft retrieval also gives fuzzy morphological matching: a correction for "Linux" partly applies to "Linux's". Near-duplicate corrections (cosine above 0.95) are merged with an exponential moving average. LRU pruning caps the memory size. For homographs, keys use a Gaussian-weighted context window of ±3 tokens.

![Figure 1: FlowEdit architecture. Left: Inference pipeline. Input text is encoded by a frozen Text Encoder and refined by the Hopfield Refiner, which retrieves stored corrections via soft attention. The refined embeddings are decoded by the frozen DiT. Right: Correction loop. User reference audio triggers forced alignment, optimization of δ∗, and a memory write to the Hopfield memory.](assets/interspeech-2026-2764/figure-2.png)

The evaluation set, POLYGLOT-NOUNS, is new. It has 312 proper nouns from 18 language families, each in 5 carrier sentences recorded by native speakers (1,560 clips). The words are stratified by family, syllable count and phoneme complexity, rated by 6 native-speaker annotators (Cohen's κ = 0.71). Target-word PER comes from a wav2vec 2.0 phoneme recognizer fine-tuned on CommonVoice 13.0. This avoids circularity with the Whisper alignment. Native-speaker transcription of a 60-word subset serves as a cross-check.

## Key Results

On POLYGLOT-NOUNS (Table 1), FlowEdit has the lowest target-word PER of the six methods. It reaches 3.1 ± 0.3% against 42.5 ± 1.2% for zero-shot F5-TTS, a 92.7% relative reduction ((42.5 − 3.1) / 42.5). The other baselines score 8.2% (full fine-tuning, 500 steps), 11.8% (LoRA, r = 16), 18.3% (8-token prompt tuning) and 18.7% (eSpeak-NG lexicon override). FlowEdit also has the lowest MCD (3.22) and the highest human-evaluation score (78.6, against 74.8 for fine-tuning and 72.1 for zero-shot). The paper does not state the scale of that score; it reports 24 listeners and a hidden anchor. Human transcription of the 60-word subset gives a FlowEdit PER of 3.4%, close to the automatic figure.

General-speech PER on 500 LibriTTS-R utterances stays at 4.1% for FlowEdit, tied with the zero-shot and lexicon systems. Full fine-tuning raises it to 15.3% and LoRA to 6.7%, so the target-word gains of weight updates come with clear forgetting. A correction takes about 15 s, against about 20 minutes for fine-tuning (the paper's "80×").

The ablations (Table 2) show what each component adds:

- **Memory:** re-optimizing δ from scratch at every call, with no memory, gives 6.9% target PER.
- **Gate:** removing the similarity gate keeps target PER at 3.1% but raises general PER to 5.8%.
- **Retrieval:** hard 1-nearest-neighbour lookup gives 3.8%.
- **Optimization steps:** 25 steps instead of 50 gives 6.8%.

Across the nine language families in Table 3, baseline PER of 27 to 61% falls to 1.5 to 9.1%. Mandarin is the weakest at 9.1%. Over 200 sequential edits (Table 4), FlowEdit shows a drift of 0.1 and 96.8% retention, against a drift of 6.8 and 89.4% retention for sequential fine-tuning. On unseen inflected variants, FlowEdit's PER is 8.4% against 36.4% for the lexicon. A correction learned from one VCTK speaker and applied to 11 others gives 3.6% PER (3.1% for the source speaker).

Two caveats affect how far these numbers carry. All comparisons use one backbone and the authors' own benchmark. The baselines are tuned by the authors, and SonoEdit is discussed but not run as a baseline.

## Novelty Assessment

The new part is the mechanism. It backpropagates through the frozen flow-matching sampler with the adjoint method to learn per-word conditioning edits, then holds those edits in a gated Hopfield memory placed between the text encoder and the DiT. That moves pronunciation correction from weight editing to input editing, and it gives soft matching across morphological variants, which a lexicon cannot do. Each piece is established on its own: input or embedding optimization through a differentiable generator, adjoint gradients for neural ODEs, and Modern Hopfield retrieval. The contribution is their combination for post-deployment TTS correction. POLYGLOT-NOUNS is a second, smaller contribution. Its release status is not stated.

The "zero forgetting" framing holds only within limits. The gate is a soft sigmoid, so unrelated words still receive a scaled edit. The paper's own τ sweep shows general PER of 4.2% at τ = 7.0 with gating on, so the base model's behaviour is preserved in practice but not by construction. Several scale results, such as memory sizes up to 10k, use synthetic embeddings sampled from the δ\* distribution rather than real corrections.

## Field Significance

Moderate — The paper shows that a frozen flow-matching TTS model can be corrected word by word through its text conditioning, from one audio example and with no weight change. This gives a non-destructive alternative to fine-tuning and weight editing for pronunciation repair. The evidence comes from one backbone and the authors' own benchmark, so it supports the approach without establishing its generality.

## Claims

- **supports:** Pronunciation errors in a frozen flow-matching TTS model can be corrected by gradient-based optimization of the text conditioning through the differentiable ODE sampler, without updating model weights.
  > *Evidence:* Optimizing a masked perturbation on F5-TTS text embeddings against one reference recording, with adjoint gradients through 32 Euler steps, lowers target-word PER on POLYGLOT-NOUNS from 42.5% to 3.1%. Full fine-tuning reaches 8.2% and LoRA 11.8%. *(§3.2, §4.2, Table 1)*
- **supports:** Weight-update adaptation of a pretrained TTS model to fix specific words degrades general speech, while edits confined to the input conditioning leave general output close to the base model.
  > *Evidence:* General PER on 500 LibriTTS-R utterances rises from 4.1% to 15.3% after full fine-tuning and to 6.7% after LoRA, but stays at 4.1% with FlowEdit. Over 200 sequential edits, fine-tuning drifts by 6.8 against 0.1 for FlowEdit. *(§4.2, §4.4, Table 1, Table 4)*
- **refines:** Conditioning edits that are stored and retrieved at inference need a similarity gate, otherwise corrections leak onto unrelated words.
  > *Evidence:* Removing the sigmoid similarity gate keeps target PER at 3.1% but raises general PER from 4.1% to 5.8%. In the no-gate condition, general PER varies from 4.3% to 6.9% with the threshold τ. *(§4.3, Table 2)*
- **complicates:** Pronunciation correction driven by a mel-spectrogram reconstruction loss under-corrects tonal languages, because the loss underweights pitch trajectory relative to spectral envelope.
  > *Evidence:* Residual PER is highest for Mandarin (9.1%) and Vietnamese (5.3%). F0 RMSE is 18.3 Hz for tonal words against 4.7 Hz for non-tonal ones. Adding a CREPE pitch loss lowers Mandarin PER to 6.4% and Vietnamese to 4.1%. *(§4.5, Table 3)*
- **supports:** Corrections made in a text-embedding space can transfer across speaker voices without per-voice optimization.
  > *Evidence:* Corrections learned from one VCTK speaker and applied to 11 others (four English accent groups) give a mean PER of 3.6%, against 3.1% for the source speaker. No accent group exceeds 4.2%. *(§4.5)*

## Limitations and Open Questions

> [!warning]
> All results use one frozen backbone (F5-TTS) and the authors' own POLYGLOT-NOUNS benchmark, whose release is not stated. No code or demo link is given. The human-evaluation score's scale and protocol are described only as "24 listeners, hidden anchor", so the 78.6 versus 72.1 gap is hard to interpret.

- **Feedback requirement:** Each correction needs a reference recording of the word said correctly, plus Whisper forced alignment to find it. The method cannot fix a word for which no good recording exists.
- **Short words and tones:** Residual errors concentrate on monosyllabic names with a single-phoneme target (e.g. "Xi") and on tonal languages. The F0 loss that helps the tonal case is only a preliminary experiment.
- **Partial per-family results:** Table 3 reports 9 rows, although the benchmark covers 18 families. Some rows (Mandarin, Vietnamese) are languages, not families.
- **Memory scaling:** Retrieval dilutes beyond about 1,000 stored corrections. The 5k and 10k results come from synthetic memory entries. Sharding by domain or language family is proposed but left to future work.
- **Lexicon baseline:** The paper does not describe how the eSpeak-NG lexicon override is fed into F5-TTS, a character-input model.
- **No same-task baseline:** SonoEdit, the closest pronunciation-editing method, is discussed but not compared.

## Wiki Connections

- [[flow-matching|Flow Matching]] — FlowEdit uses the differentiability of a conditional flow-matching sampler to optimize text conditioning through the ODE with adjoint gradients, leaving the flow-matching model frozen.
- [[subjective-evaluation|Subjective Evaluation]] — The paper reports a 24-listener human evaluation with a hidden anchor and native-speaker transcription of a 60-word subset alongside automatic PER.
- [[2025.acl-long.313|F5-TTS]] — The frozen backbone that FlowEdit corrects; its zero-shot output is the main baseline (42.5% target PER) on POLYGLOT-NOUNS.
- [[2601.17086|SonoEdit]] — Earlier pronunciation-correction work by an overlapping author group that uses null-space weight editing in LLM-based TTS; FlowEdit moves the edit into input conditioning and an external memory to avoid accumulated weight interference.
- [[2309.03199|Matcha-TTS]] — Cited as another conditional flow-matching TTS model that, like F5-TTS, has no post-deployment pronunciation-correction mechanism; not evaluated.
- [[2010.05646|HiFi-GAN]] — The vocoder used with the frozen F5-TTS backbone in all experiments.
- [[2305.18802|LibriTTS-R]] — Source of the 500 held-out utterances used to measure general-speech forgetting.
