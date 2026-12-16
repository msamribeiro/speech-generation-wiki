---
id: "interspeech-2026-0803"
title: "Learnable Classifier-Free Guidance Null Embeddings for Enhanced Controllable Speech Synthesis"
authors: ["Biel Tura-Vecino", "Yoach Lacombe", "Julian Weber", "Zbigniew Latka", "Haitong Zhang", "Logan Hart", "Eren Golge"]
organization: "Cantina Labs"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
preprint_date: "2026-09-21"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS]
architecture: [autoregressive-LM, diffusion, VAE]
conditioning: [text-conditioned, speaker-conditioned, zero-shot, prompt-conditioned]
training: [supervised]
model_size: "0.6B (Qwen3-based AR backbone) plus lightweight MLP diffusion heads"
codec_used: "causal transformer VAE, 64-dim continuous latents, 48 kHz"
datasets_train: ["not reported"]
datasets_eval: ["in-house expressive set: 65 unseen speaker references x 2 sentences (130 samples)"]
metrics:
  - name: CER
    value: 0.9
    system: "proposed (learnable null embeddings, w = 0.8)"
    testset: "130-sample unseen expressive speaker set (Whisper large-v3)"
  - name: SPK-SIM
    value: 0.817
    system: "proposed (learnable null embeddings, w = 0.8)"
    testset: "130-sample unseen expressive speaker set (ECAPA2 SECS)"
  - name: UTMOS
    value: 2.82
    system: "proposed (learnable null embeddings, w = 0.8)"
    testset: "130-sample unseen expressive speaker set"
  - name: CER
    value: 1.2
    system: "proposed (learnable null embeddings, w_t = 0.4, w_s = 1.2)"
    testset: "130-sample unseen expressive speaker set (Whisper large-v3)"
  - name: SPK-SIM
    value: 0.841
    system: "proposed (learnable null embeddings, w_t = 0.4, w_s = 1.2)"
    testset: "130-sample unseen expressive speaker set (ECAPA2 SECS)"
  - name: UTMOS
    value: 2.75
    system: "proposed (learnable null embeddings, w_t = 0.4, w_s = 1.2)"
    testset: "130-sample unseen expressive speaker set"
  - name: CER
    value: 1.2
    system: "fixed zero null embedding baseline (w = 0.8)"
    testset: "130-sample unseen expressive speaker set (Whisper large-v3)"
  - name: SPK-SIM
    value: 0.755
    system: "fixed zero null embedding baseline (w = 0.8)"
    testset: "130-sample unseen expressive speaker set (ECAPA2 SECS)"
  - name: UTMOS
    value: 3.22
    system: "fixed zero null embedding baseline (w = 0.8)"
    testset: "130-sample unseen expressive speaker set"
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/turavecino26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2609.25411"
related_concepts: [autoregressive-codec-tts, diffusion-tts, zero-shot-tts, subjective-evaluation]
related_papers: ["2301.02111", "2502.04128", "2209.03143", "2507.12197", "2409.00750", "2502.03930", "2508.19205", "2505.17589", "2506.21619", "2502.18924", "2207.12598", "2025.acl-long.313", "2509.24650", "2505.09388", "iclr-2026-MFrJ3NzA5H", "2406.04904", "2411.01156", "2601.15621", "2212.04356", "2502.05139", "2204.02152"]
field_significance:
  level: "moderate"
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
> **Tura-Vecino et al.** (Cantina Labs) · [→ Paper](https://www.isca-archive.org/interspeech_2026/turavecino26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2609.25411) · Demo: ✓ · Code: ✗
>
> Replaces the fixed zero "unconditional" vector used for classifier-free guidance (CFG) in an autoregressive next-token-diffusion TTS model with one learnable null embedding per condition (speaker and text), and shows under identical training that this improves speaker similarity and listener preference, tolerates larger guidance scales, and allows separate speaker and text guidance weights.

## Problem

CFG is a common inference-time device in TTS for improving quality and adherence to the text and the target voice, but it requires the model to produce an unconditional prediction. In autoregressive TTS this is done either by masking the conditions with custom attention masks, which the authors note interacts poorly with compiled inference frameworks, or by substituting the conditions with a fixed null vector, usually zeros. The fixed vector has two weaknesses in multi-condition TTS: a single null state does not distinguish between speaker identity and linguistic content, which control different aspects of the output, and a predefined vector may lie outside the model's input distribution, which the authors argue can cause training instability or, for zero vectors, numerical issues at inference *(§1)*.

## Method

The base model is an in-house next-token-diffusion TTS system (the paradigm of DiTAR, VibeVoice and VoxCPM). A Qwen3-based 0.6B autoregressive GPT backbone consumes BPE text tokens and speaker latents, the latter obtained by encoding a reference mel-spectrogram with a Perceiver encoder. At each step the backbone's acoustic head decides between generating speech and stopping (binary cross-entropy); in speech mode, the last hidden state conditions a lightweight MLP diffusion head that denoises the next 64-dim latent of a causal transformer VAE, which decodes to 48 kHz audio. The predicted latent is fed back to the backbone. Training combines the stop BCE loss with an end-to-end MSE loss on the diffusion heads that back-propagates through the full model *(§2.1, §3.1)*. The paper does not state the training data source or size.

CFG is applied in the diffusion head with the conditional estimate as the baseline: the guided noise prediction is the conditional prediction plus w times the difference between the conditional and the unconditional prediction (Eq. 1). The contribution is how the unconditional hidden state is produced. Instead of a fixed null vector, each condition gets its own learnable null embedding (one for the speaker, one for the text), initialized from a standard normal and trained jointly with the model by replacing each condition independently with probability 0.1. Because the conditions are dropped independently, each null embedding also receives gradients from partially conditioned states (speaker only or text only) *(§1, §2.2.1, §3.1)*. The comparison variant is trained for the same number of steps on the same seeded data subset, with dropped conditions replaced by a fixed zero vector *(§3.1)*.

With two separate null embeddings, guidance can be decoupled in the manner of dual-CFG TTS: two modality-specific unconditional states (speaker nulled, text nulled) give an extended guidance rule with a speaker weight w_s and a text weight w_t. This needs a batch of three forward passes per step instead of two *(§2.2.2, §3.4)*.

## Key Results

Evaluation uses 65 unseen expressive speaker references from various sources, with two new sentences each (130 samples). Objective metrics are CER (Whisper large-v3), speaker similarity SECS (ECAPA2), a WavLM-based prosody embedding similarity (PRO), pitch mean ratio PMR (closer to 1 is better), Audiobox Aesthetics production quality (PQ) and UTMOS, each with a correlation to the reference in brackets, pitch standard deviation, and speech-rate ratio SRR (closer to 1 is better) *(§3.1, §3.2)*.

**Guidance-scale robustness (Figure 1, qualitative).** In the coupled setting (w = w_s = w_t), the fixed zero embedding improves at small w but degrades sharply for w > 0.8 in PQ, UTMOS and speaker similarity, while the learnable embedding reaches a plateau that stays stable for w >= 1.0, and its similarity plateau exceeds the fixed embedding's peak. Across the joint (w_s, w_t) surface, CER and SECS diverge at large weights for the fixed embedding *(§3.3, §3.4, Figure 1)*. The paper reports these as surfaces without tabulated values.

**Fixed versus learnable at w = 0.8 (Table 1).** The comparison point w = 0.8 was chosen as the setting that maximizes the objective metrics of the fixed-zero baseline, so it favours the baseline rather than the proposed variant.

| System | CER | SECS | PRO | PMR | PQ (corr) | UTMOS (corr) | Pitch std | SRR |
|---|---|---|---|---|---|---|---|---|
| Own model, no CFG (w = 0) | 7.3 | 0.725 | 0.758 | 0.94 | 7.02 (0.67) | 2.23 (0.82) | 45.8 | 1.30 |
| Fixed zero, w = 0.8 | 1.2 | 0.755 | 0.807 | 0.88 | 7.20 (0.66) | 3.22 (0.76) | 37.9 | 1.34 |
| Learnable null, w = 0.8 | 0.9 | 0.817 | 0.862 | 0.95 | 7.33 (0.79) | 2.82 (0.93) | 42.6 | 1.41 |
| Learnable null, w_t = 0.4, w_s = 1.2 | 1.2 | 0.841 | 0.877 | 0.96 | 7.27 (0.77) | 2.75 (0.94) | 43.5 | 1.33 |

At the same w, the learnable embedding raises SECS from 0.755 to 0.817 and PRO from 0.807 to 0.862, moves PMR closer to 1 (0.95 vs 0.88), and gives higher pitch variation (42.6 vs 37.9) at a comparable CER (0.9 vs 1.2; the authors call the CER difference not statistically meaningful but report no test). The fixed embedding has the higher UTMOS (3.22 vs 2.82) while the learnable one has the higher PQ (7.33 vs 7.20) and higher reference correlations for both quality metrics (0.79 vs 0.66 for PQ, 0.93 vs 0.76 for UTMOS); the authors read the UTMOS gap as the learnable model tracking the reference speaker's own quality more faithfully, which is an interpretation rather than a measured effect *(§3.3, Table 1)*.

**Decoupled guidance (Table 1, Figure 1).** Raising w_t lowers CER rapidly but also lowers pitch standard deviation and raises predicted quality, a stability-versus-expressiveness trade-off; w_s drives SECS, PRO and PMR and partly influences PQ and UTMOS; stronger text guidance increases speaking rate, amplified by high w_s. The hand-picked setting w_s = 1.2, w_t = 0.4 gives the highest SECS (0.841) and PRO (0.877) among all rows of Table 1, with CER 1.2 and SRR 1.33, at slightly lower PQ and UTMOS than the coupled learnable variant *(§3.4, Table 1)*.

**External systems (Table 1).** FishSpeech v1.4 and Qwen3-TTS 0.6B are run without CFG, VoxCPM v1.5 with w = 1.0 and IndexTTS2 with w = 0.7. The learnable variant at w = 0.8 has the lowest CER of any row (0.9; next lowest 1.2), and the tuned variant's SECS of 0.841 is only 0.001 above IndexTTS2 (0.840). Qwen3-TTS has the highest absolute PQ (7.74) and UTMOS (3.50), and IndexTTS2 the highest UTMOS reference correlation (0.95). These systems differ in training data and model design, so the cross-system comparison is indicative only *(§3.1, Table 1)*.

**Listening test (Table 2).** In a pairwise multi-model CMOS test (90 annotators per pair, 20 cases each, scale -2 to +2, higher is preferred), the fixed zero embedding is least preferred on both axes (naturalness -0.171 ± 0.03, similarity -0.318 ± 0.03). The coupled learnable variant leads on naturalness (0.130 ± 0.02 vs 0.106 ± 0.03), and the tuned (w_s, w_t) variant leads on similarity (0.178 ± 0.03 vs 0.081 ± 0.03) *(§3.4, Table 2)*. The authors attribute this naturalness/similarity trade-off, based on informal listening, to the tuned variant's slightly lower absolute quality and to faithfully reproduced expressive prosody sometimes sounding less natural.

## Novelty Assessment

The change is small: the null input used for CFG becomes a set of learned parameters, one per condition, instead of a fixed zero vector, and the existing dual-guidance idea is applied on top. Decoupled speaker and text guidance follows earlier dual-CFG TTS work (DualSpeech), which the paper cites, so the second contribution is an application of a known formulation enabled by the per-condition null embeddings. What the paper adds is a clean, controlled comparison inside an autoregressive next-token-diffusion TTS model: two models trained identically except for the null representation, compared on both a guidance-scale sweep and listener preference, plus a map of how speaker and text guidance weights separately trade off similarity, stability, expressiveness and speaking rate. The practical motivation (keeping a fixed causal attention pattern compatible with compiled inference while still supporting CFG) is engineering-driven and well argued, though the paper reports no speed or compilation measurements.

## Field Significance

moderate — The paper gives controlled evidence that, in autoregressive TTS over continuous latents with diffusion heads, a learned per-condition null embedding is a better CFG reference than a fixed zero vector, improving speaker similarity and listener preference and tolerating larger guidance scales at no inference cost in the coupled setting. Its decoupled-guidance analysis also documents concrete inference-time trade-offs (text guidance: stability versus expressiveness and speaking rate; speaker guidance: similarity versus absolute predicted quality) that apply to any multi-condition guided TTS model. The evidence comes from one in-house model with undisclosed training data and a 130-sample test set, which limits how far the size of the gains can be generalized.

## Claims

- **supports:** In guided speech generation, learning the unconditional (null) representation used for classifier-free guidance gives a better guidance reference than a fixed zero vector, improving speaker similarity and listener preference at the same guidance weight.
  > *Evidence:* Two identically trained next-token-diffusion TTS models at w = 0.8: learnable null embeddings raise SECS from 0.755 to 0.817 and PRO from 0.807 to 0.862 at comparable CER (0.9 vs 1.2), and listeners prefer them on naturalness (0.130 vs -0.171 CMOS) and similarity (0.081 vs -0.318). *(§3.3, Table 1, Table 2)*
- **supports:** A learned unconditional representation makes classifier-free guidance in TTS more robust to large guidance scales than a fixed null vector.
  > *Evidence:* Along the coupled guidance diagonal, the fixed zero embedding degrades sharply in PQ, UTMOS and speaker similarity for w > 0.8, while the learnable embedding plateaus stably for w >= 1.0, and the fixed variant's CER and SECS diverge at large weights across the joint guidance surface. *(§3.3, §3.4, Figure 1)*
- **refines:** Separating classifier-free guidance into per-condition weights shows that text guidance mainly trades intelligibility against prosodic expressiveness, while speaker guidance mainly drives similarity to the reference.
  > *Evidence:* Increasing w_t lowers CER but also pitch standard deviation and increases speaking rate; increasing w_s improves SECS, PRO and PMR; the setting w_s = 1.2, w_t = 0.4 reaches SECS 0.841 and PRO 0.877 versus 0.817 and 0.862 for coupled w = 0.8. *(§3.4, Table 1, Figure 1)*
- **complicates:** Guidance settings that maximize speaker similarity can reduce perceived naturalness, so similarity and naturalness preferences do not move together under guidance tuning.
  > *Evidence:* In CMOS, the tuned (w_s, w_t) variant is preferred on similarity (0.178 vs 0.081) but the coupled w variant is preferred on naturalness (0.130 vs 0.106); the authors' explanation rests on informal listening. *(§3.4, Table 2)*
- **complicates:** Absolute predicted-quality scores such as UTMOS can rank reference-faithful expressive speech below less faithful output, so they can mislead when judging voice cloning of expressive references.
  > *Evidence:* The fixed zero embedding scores higher UTMOS than the learnable one (3.22 vs 2.82) while having lower speaker similarity and a lower UTMOS correlation with the reference (0.76 vs 0.93). *(§3.3, Table 1)*

## Limitations and Open Questions

The evidence rests on one in-house model whose training data source and size are not reported, and on a 130-sample test set of 65 expressive speakers; the CER difference between variants is described as not statistically meaningful without a reported test. The comparison point w = 0.8 was tuned for the fixed baseline, and the decoupled weights (w_s = 1.2, w_t = 0.4) were hand-picked from the same metric surfaces used to report results, so the tuned variant's gains include selection on the evaluation set. The guidance-scale analysis is presented only as 3D surfaces, without tabulated values or variance across seeds.

The paper does not test whether the benefit carries over to other architectures (codec-token AR models, flow-matching decoders) or to masking-based CFG, and it does not quantify the compilation and speed advantage that motivates avoiding custom attention masks. Decoupled guidance costs a third forward pass per step, whose latency impact is not measured. The explanation of the UTMOS gap as better reference adherence and of the naturalness/similarity CMOS trade-off rely on correlation metrics and informal listening rather than a targeted test. External baselines are run under different guidance settings (two without CFG), so the cross-system comparisons are indicative only. No code is released; audio samples are online.

## Wiki Connections

- [[autoregressive-codec-tts|Autoregressive Codec TTS]] — The proposed model generates continuous VAE latents autoregressively with a Qwen3-based backbone and diffusion heads, and the paper studies how to guide this kind of AR TTS model.
- [[diffusion-tts|Diffusion TTS]] — CFG is applied in the per-frame MLP diffusion heads, and the learnable null embeddings change the unconditional prediction those heads use.
- [[zero-shot-tts|Zero-Shot TTS]] — All evaluation clones 65 unseen expressive speakers from reference audio, and speaker guidance strength is shown to drive similarity to those references.
- [[subjective-evaluation|Subjective Evaluation]] — A pairwise CMOS test with 90 annotators per pair confirms the objective ranking and exposes a naturalness/similarity trade-off between guidance settings.
- [[2207.12598|Classifier-Free Diffusion Guidance]] — The guidance technique whose null representation the paper replaces with learned per-condition embeddings; its conditioning-dropout recipe sets the 0.1 drop rate.
- [[2502.03930|DiTAR]] — The next-token-diffusion paradigm the paper's TTS model follows, and the cited source of both the masked-attention CFG and fixed unconditional representation approaches that the paper replaces.
- [[2508.19205|VibeVoice]] — Cited for the lightweight diffusion head design and the causal transformer VAE latent representation that the paper's model builds on.
- [[2509.24650|VoxCPM]] — A next-token-diffusion TTS whose zero-initialized unconditional token motivates the work; VoxCPM v1.5 (w = 1.0) is an external baseline in Table 1.
- [[2506.21619|IndexTTS2]] — External baseline run with CFG (w = 0.7); the tuned learnable variant matches its SECS (0.841 vs 0.840) with lower CER.
- [[2601.15621|Qwen3-TTS]] — External baseline run without CFG, with the highest absolute PQ and UTMOS in Table 1 but higher CER.
- [[2411.01156|Fish-Speech]] — FishSpeech v1.4 is an external baseline run without CFG.
- [[2505.09388|Qwen3]] — The LLM family on which the paper's 0.6B AR backbone is based.
