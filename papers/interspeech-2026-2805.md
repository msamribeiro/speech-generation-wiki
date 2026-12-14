---
id: "interspeech-2026-2805"
title: "How Do Instructions Shape Speech? Cross-Attention Attribution for Style-Captioned Text-to-Speech"
authors: ["Nityanand Mathur", "Hamees Sayed", "Wasim Madha", "Apoorv Singh", "Sameer Khurana", "Akshat Mandloi", "Sudarshan Kamath"]
organization: "Smallest.ai"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS]
architecture: [flow-matching]
conditioning: [text-conditioned, instruction-conditioned]
training: []
model_size: "not reported"
codec_used: "none (mel-spectrogram with HiFi-GAN vocoder)"
datasets_train: ["not applicable (analysis of the pretrained CapSpeech model; no training)"]
datasets_eval: ["authors' synthetic prompt set: 120 style captions x 30 transcripts (3,600 combinations, 3,520 successful generations)"]
metrics: []
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/mathur26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2606.20532"
related_concepts: [instruction-conditioned-tts, flow-matching]
related_papers: ["2506.02863", "2210.02747", "2212.09748", "2025.acl-long.313", "2306.15687", "2403.03100", "2304.09116", "1703.10135", "1712.05884", "1905.09263", "2006.04558", "2112.02418", "2105.06337", "2006.11239", "1706.03762", "2010.05646"]
field_significance:
  level: "low"
  type: [empirical-benchmark]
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
> **Nityanand Mathur et al.** (Smallest.ai) · [→ Paper](https://www.isca-archive.org/interspeech_2026/mathur26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2606.20532) · Demo: ? · Code: ?
>
> Adapts Diffusion Attentive Attribution Maps (DAAM) from text-to-image diffusion to a style-captioned flow-matching TTS model (CapSpeech), extracting per-caption-token temporal attention maps over all 25 transformer layers and 24 ODE steps to show how style words condition the generated speech.

## Problem

Style-captioned TTS lets a user describe the voice in natural language ("a calm, deep voice speaking slowly"), but it is unknown how individual caption words influence the acoustic output. In text-to-image generation, DAAM and Prompt-to-Prompt established cross-attention maps as a way to attribute image regions to prompt tokens; no equivalent analysis existed for speech. Speech adds two complications: attention maps caption tokens onto a time axis rather than a spatial grid, and the field distinguishes global properties (style, emotion) from local ones (phoneme identity, duration). The authors argue that understanding this mapping matters for diagnosing failure modes and improving controllability.

## Method

The paper analyses a single pretrained model, CapSpeech, without retraining it. As described in §3.1, CapSpeech encodes the style caption with a T5 encoder, adds a global CLAP style-tag embedding, and generates a mel-spectrogram with a flow-matching Diffusion Transformer (DiT) of L = 25 layers run for S = 24 ODE steps; a HiFi-GAN vocoder produces the waveform. Each DiT layer has a cross-attention sublayer in which audio-frame queries attend to caption-token keys, which the authors treat as the place where style conditioning happens.

The DAAM adaptation (§3.2) registers forward hooks on every cross-attention module, captures the attention tensor at every layer and step, averages over heads, and then averages over all 25 x 24 = 600 matrices to obtain a one-dimensional temporal heatmap per caption token. Subword pieces from T5's SentencePiece tokenizer are merged back into words, and each word is assigned to one of three categories (§3.3): style (30 adjectives such as "calm", "harsh"), content (20 nouns such as "voice", "male"), and function (articles, prepositions, punctuation).

Five analysis quantities are defined on each heatmap (§3.4): temporal variance (low means temporally diffuse, i.e. global, influence), peak-to-mean ratio (PMR), temporal entropy, Pearson correlation with frame-level F0 (pYIN) and RMS energy of the generated waveform, and per-category layer and step importance. Layer and step importance are summarised as a late-to-early layer ratio R (mean importance in layers 13 to 24 divided by layers 0 to 12) and a step decay ratio D (importance at the first step divided by importance at the last step, so D > 1 means decay and D < 1 means rising importance).

The probe set (§3.5) combines 30 style adjectives and 20 content nouns in 6 caption templates to make 120 captions, each paired with 30 transcripts: 3,600 combinations, of which 3,520 generated successfully (80 failed duration estimation). This yields 54,880 token instances and 2,112,000 attention matrices. Statistical comparisons use Mann-Whitney U tests and Cohen's d.

## Key Results

**Global vs. local conditioning (§4.1, Table 1).** Style tokens have the lowest mean temporal variance of the three categories (2.1 x 10^-5, against 7.0 x 10^-5 for content and 19.2 x 10^-5 for function tokens). Against style, content has d = -1.16 (p < 10^-43) and function d = -0.72 (p < 10^-44). Style tokens also have the highest PMR (1.74 vs. 1.48 content and 1.36 function; all p < 10^-10). Mean temporal entropy is nearly identical across categories (8.72, 8.74, 8.76 bits; no significant difference, p > 0.05). The authors read low variance plus high PMR as a compact, characteristic attention shape spread evenly over the utterance.

**Per-word variance (Table 2).** Among the 14 listed style words, "cheerful" has the lowest variance (1.0 x 10^-5), followed by "deep" and "harsh" (1.1); "loud" has the highest (6.3), then "nasal" (4.2). Even "loud" is about 3.1 times below the function-token mean.

**Acoustic grounding (§4.2, Table 3).** Mean attention-to-acoustics correlation is r = +0.21 (F0) and +0.28 (energy) for style tokens, +0.11 and +0.09 for function tokens (energy difference p < 10^-8, F0 difference p = 0.02), and +0.50 and +0.54 for content tokens, the highest category; the authors attribute this to speaker-identity words such as "male" and "female" constraining the whole pitch and energy envelope. Among the seven listed style words, "nasal" has the highest energy correlation (+0.67), then "loud" (+0.64) and "robotic" (+0.56); "loud" has the highest F0 correlation (+0.49). "Confident" is the only listed word whose F0 correlation (+0.40) exceeds its energy correlation (+0.30).

**Layer and step dynamics (§4.3, Table 4, Figure 4).**

| Category | Peak layer | Peak layer importance | R (late/early layers) | Peak step | D (first/last step) |
|---|---|---|---|---|---|
| Style | 17 | 0.034 | 1.28 | 0 | 5.2x (falling) |
| Content | 22 | 0.061 | 1.07 | 0 | 1.7x (falling) |
| Function | 18 | 0.108 | 0.98 | 23 | 0.84x (rising) |

Style importance falls from 0.053 at step 0 to 0.010 at step 23, the largest decay of the three categories; function-token importance rises from 0.086 to 0.103. Layer-wise attention entropy spans 8.54 to 8.76 bits, with its minimum (8.54 bits) at layer 18, next to the style-importance peak at layer 17; step-wise entropy varies by less than 0.03 bits across all 24 steps.

No synthesis-quality metrics (MOS, WER, speaker similarity) are reported: the study measures the model's internals, not its output quality.

## Novelty Assessment

The contribution is an analysis, not a new system. The attribution procedure is DAAM transferred from Stable Diffusion to a speech DiT, with the spatial map replaced by a temporal one; the authors' additions are the token categorisation, the speech-specific summary statistics (temporal variance, PMR, F0/energy correlation, layer ratio R and step decay ratio D) and a systematic probe set. The authors describe it as the first cross-attention attribution study for TTS. The findings are descriptive and correlational: no attention editing or other intervention tests whether the attributed tokens cause the observed acoustic effects, and no comparison against an untrained or randomised model establishes how much of the structure is learned.

## Field Significance

low — The paper provides a reusable recipe for inspecting how caption tokens condition a flow-matching DiT TTS model across layers and ODE steps, and reports a consistent picture for one model: style words act as temporally diffuse, global modulators that dominate early denoising steps and deeper layers, while function tokens gain weight in late steps. Its value is as an interpretability data point and tooling template for instruction-conditioned TTS; the conclusions rest on a single model, synthetic template captions and correlational evidence.

## Claims

- **supports:** In cross-attention-conditioned non-autoregressive TTS, natural-language style descriptors act as global conditioning signals spread across the whole utterance rather than aligning to specific time regions.
  > *Evidence:* Across 54,880 token instances in 3,520 CapSpeech generations, style-adjective heatmaps have mean temporal variance 2.1 x 10^-5 against 7.0 x 10^-5 for content nouns (d = -1.16, p < 10^-43) and 19.2 x 10^-5 for function tokens (d = -0.72, p < 10^-44). *(§4.1, Table 1)*
- **refines:** In flow-matching TTS, caption conditioning on style is concentrated in the early ODE steps, while later steps shift attention toward grammatical tokens linked to sequential structure, giving a coarse-to-fine conditioning schedule.
  > *Evidence:* Style-token importance falls 5.2x from step 0 (0.053) to step 23 (0.010) and content-token importance 1.7x, while function-token importance rises from 0.086 to 0.103 (D = 0.84x). *(§4.3, Table 4, Figure 4B)*
- **supports:** Cross-attention to style words in a caption-conditioned TTS model tracks acoustic correlates of those words in the generated speech, so attention maps carry acoustically interpretable information.
  > *Evidence:* Style-token attention correlates with energy at mean r = +0.28 vs. +0.09 for function tokens (p < 10^-8); "loud" reaches r = +0.64 and "nasal" r = +0.67 with energy, and "confident" correlates more with F0 (+0.40) than energy (+0.30). *(§4.2, Table 3)*
- **complicates:** Attention-based attribution for TTS does not isolate style words cleanly: speaker-identity nouns in the caption show stronger acoustic coupling than style adjectives, and the evidence remains correlational without causal intervention.
  > *Evidence:* Content tokens have the highest mean correlations (F0 +0.50, energy +0.54) against +0.21 and +0.28 for style tokens; the authors list causal attention editing and baseline attention patterns as future work. *(§4.2, Table 3; §5)*

## Limitations and Open Questions

> [!warning] Single model, correlational evidence
> All findings come from one pretrained model (CapSpeech) probed with synthetic template captions built from 30 style adjectives and 20 nouns. Attention weights are used as a proxy for influence without any causal intervention or untrained-model baseline, so the reported layer, step and acoustic patterns are not shown to generalise to other flow-matching or diffusion TTS models or to cause the acoustic effects.

- The authors themselves list the open items (§5): other flow-matching and diffusion TTS architectures, naturally occurring user prompts, causal intervention via attention editing, per-head analysis, and comparison with baseline attention patterns.
- Averaging over heads, and over all 600 layer-step matrices for the per-token heatmap, may hide head-specific or step-specific roles.
- The CLAP style-tag embedding is a second conditioning pathway that the cross-attention analysis does not cover, so caption influence through that pathway is not attributed.
- The text is inconsistent about where the entropy minimum sits: the abstract places it at layer 17, while §4.3 gives layer 18 (H = 8.54 bits), adjacent to the style-importance peak at layer 17. Likewise §4.2 calls "loud" the word that "correlates most strongly with energy" (r = +0.64), but Table 3 shows "nasal" higher (r = +0.67).
- No output-quality or controllability metrics are reported, so the link between the attention patterns and how well the captions are actually followed is not measured.
- Code availability is not stated in the paper.

## Wiki Connections

- [[instruction-conditioned-tts|Instruction-Conditioned TTS]] — Provides an interpretability analysis of how natural-language style captions condition a TTS model, token by token.
- [[flow-matching|Flow Matching]] — Characterises how caption conditioning changes across the 24 ODE steps of a flow-matching DiT, with style influence concentrated in early steps.
- [[2506.02863|CapSpeech]] — The pretrained style-captioned flow-matching TTS model whose cross-attention is analysed; it is not retrained.
- [[2210.02747|Flow Matching for Generative Modeling]] — Supplies the ODE formulation whose integration steps define the step-wise attention analysis.
- [[2212.09748|DiT]] — The Diffusion Transformer backbone whose per-layer cross-attention is hooked for attribution.
- [[2025.acl-long.313|F5-TTS]] — Cited as the flow-matching DiT TTS design that CapSpeech's generator follows.
- [[2010.05646|HiFi-GAN]] — The vocoder that converts CapSpeech's mel-spectrograms into the waveforms used for F0 and energy correlation.
- [[2306.15687|Voicebox]] — Cited in related work as a text-guided speech generation system exploring a similar conditioning paradigm; not analysed.
- [[1703.10135|Tacotron]] — Cited as an earlier attention-based TTS, where attention mainly serves alignment, the role the paper contrasts with global style modulation.
