---
id: "interspeech-2026-2384"
title: "ARTIST: Universal Articulatory Space Modeling for Multilingual Indic-to-English Speech-to-Speech Translation"
authors: ["Khushal Yadav", "Vinayak Abrol"]
organization: "IIIT-Delhi"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [transformer-enc-dec]
conditioning: [multilingual]
training: [supervised]
model_size: "166M params at inference (S2A encoder-decoder 83M, A2Mel generator 50M, HiFi-GAN 31M, frozen VQAE decoder 2M)"
codec_used: "none (20-entry VQ codebook over articulatory features, not an audio codec)"
datasets_train: ["BhashaAnuvad subset (IndicVoices-ST, MannKiBaat, NPTEL, WordProject), 11 Indic-to-English directions, 9.99 to 355.69 h per language"]
datasets_eval: ["BhashaAnuvad IndicVoices-ST long-form test set (20-50 s utterances, 1.15 to 4 h per language)"]
metrics:
  - name: BLEU
    value: 22.14
    system: ARTIST
    testset: "BhashaAnuvad Hindi-to-English long-form test (Table 2)"
  - name: BLEU
    value: 13.21
    system: SeamlessM4T (SM4T, 1.2B)
    testset: "BhashaAnuvad Hindi-to-English long-form test (Table 2)"
  - name: BLEU
    value: 13.71
    system: SeamlessM4T v2 (SM4T-v2)
    testset: "BhashaAnuvad Hindi-to-English long-form test (Table 2)"
  - name: chrF
    value: 46.41
    system: ARTIST
    testset: "BhashaAnuvad Hindi-to-English long-form test (Table 2)"
  - name: COMET
    value: 0.726
    system: ARTIST
    testset: "BhashaAnuvad Hindi-to-English long-form test (Table 2)"
  - name: COMET
    value: 0.697
    system: SeamlessM4T v2 (SM4T-v2)
    testset: "BhashaAnuvad Hindi-to-English long-form test (Table 2)"
  - name: BLEU
    value: 16.91
    system: ARTIST
    testset: "BhashaAnuvad Gujarati-to-English long-form test, 9.99 h training (Table 2)"
  - name: COMET
    value: 0.695
    system: ARTIST
    testset: "BhashaAnuvad Gujarati-to-English long-form test (Table 2)"
  - name: COMET
    value: 0.698
    system: SeamlessM4T (SM4T, 1.2B)
    testset: "BhashaAnuvad Gujarati-to-English long-form test (Table 2)"
  - name: BLEU
    value: 14.67
    system: ARTIST
    testset: "BhashaAnuvad Kannada-to-English long-form test, 21 h training (Table 2)"
  - name: BLEU
    value: 1.07
    system: ARTIST without intermediate CTC supervision
    testset: "BhashaAnuvad Hindi-to-English long-form test (Table 3)"
  - name: BLEU
    value: 12.95
    system: ARTIST trained on Hindi only
    testset: "BhashaAnuvad Hindi-to-English long-form test (Table 3)"
  - name: MOS
    value: "not reported"
    system: ARTIST
    testset: "not reported"
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/yadav26_interspeech.html"
related_concepts: [speech-to-speech]
related_papers: ["2308.11596", "2306.12925", "2005.08100", "2006.04558", "2010.05646"]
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
> **Yadav et al.** (IIIT-Delhi) · [→ Paper](https://www.isca-archive.org/interspeech_2026/yadav26_interspeech.html) · Demo: ✓ · Code: ✗
>
> ARTIST performs direct Indic-to-English speech-to-speech translation by predicting a 20-entry discrete code over articulatory features instead of text, phonemes or acoustic units. A single 166M-parameter model covers 11 source languages and scores higher than the 1.2B-parameter SeamlessM4T on BLEU and chrF in all 11 languages.

## Problem

Direct speech-to-speech translation (S2ST) systems such as SeamlessM4T, UnitY and Translatotron reach good quality through large parameter counts and large amounts of parallel data. Many Indic languages have little parallel speech. The authors argue that large autoregressive models overfit acoustic variation in this setting and hallucinate on long inputs. The paper asks whether a physically grounded intermediate target, the state of the vocal tract, can make cross-lingual transfer more data-efficient. It extends the authors' earlier monolingual articulatory-space translation system (ArticulateX) to a multilingual setting.

## Method

ARTIST has two training stages and a four-part inference chain.

**Articulatory space.** IMS Toucan extracts 64-dimensional binary articulatory feature vectors from source and target speech. A fully convolutional ResNet-style vector-quantized autoencoder (VQAE) has a 128-dimensional latent, three kernel-7 residual blocks and a very small codebook of K = 20 entries. Source and target sequences are concatenated into one batch, so both sides share the codebook. The VQAE trains with a masked binary cross-entropy reconstruction loss plus the standard VQ codebook and commitment terms (β = 0.25). Its encoder and codebook are then frozen and provide discrete targets for both the source and target sides *(§3.1, §4.2)*.

**Speech-to-articulator (S2A) model.** The encoder takes 80-dimensional mel filterbanks through convolutional subsampling and three Conformer blocks. It then applies a "CTC conditioning" block: a projection predicts the frozen VQAE's *source* articulatory tokens under a CTC loss, and the block's output is added back residually before six further Conformer blocks (9 blocks in total, d_model 512, 2 heads, kernel 31). The autoregressive decoder has six blocks. Each block pairs Differential Attention (self- and cross-attention) with a causal Conformer convolution module (kernel 5). The decoder predicts the *target* articulatory tokens from a 33-symbol vocabulary: the 20 codes plus control symbols. The training loss is 0.8 × cross-entropy + 0.2 × CTC *(§3.2, §4.2)*.

![Figure 1: Overview of ARTIST.](assets/interspeech-2026-2384/figure-4.png)

**Synthesis.** At inference, the frozen VQAE decoder maps the predicted target tokens back to continuous articulatory features. An articulator-to-mel-spectrogram (A2Mel) generator inspired by FastSpeech 2 converts these to mel spectrograms, and a pretrained HiFi-GAN V1 vocoder produces the English waveform. The paper does not say what data the A2Mel generator is trained on or which voice the output uses. The inference footprint is 166M parameters: 83M for the S2A model, 50M for A2Mel, 31M for HiFi-GAN and 2M for the VQAE decoder. Training ran for 53 epochs on one H100 *(§3.3, §4.2)*.

## Key Results

All results come from long-form test sets drawn from the IndicVoices-ST portion of BhashaAnuvad (average utterance length about 25 to 26 s). The models train only on 3 to 20 s clips, so the authors call these test sets out-of-distribution. The metrics are BLEU, chrF and COMET. The paper does not say how text is obtained from the generated English speech for scoring, and it does not name an ASR system *(§4.1, §5.1, Table 1)*.

- **Against SeamlessM4T (Table 2).** ARTIST has higher BLEU and chrF than SM4T in all 11 languages. It has higher COMET in 10 of 11: on Gujarati, SM4T scores 0.698 and ARTIST 0.695. The text says ARTIST outpaces SM4T "across all performance metrics", but the Gujarati COMET cell does not support this. On Hindi, ARTIST reaches 22.14 BLEU, 46.41 chrF and 0.726 COMET. SM4T scores 13.21, 32.86 and 0.654, and SM4T-v2 (the only other baseline, run on Hindi only) scores 13.71, 35.17 and 0.697. The largest BLEU gap is on Malayalam (18.82 vs 7.57). The smallest is on Gujarati (16.91 vs 13.74), the language with only 9.99 h of training data.
- **Joint Efficiency Score (JES).** The paper defines JES = BLEU / (training hours × parameters in billions). ARTIST's values range from 0.419 (Hindi) to 10.065 (Gujarati), against 0.005 to 0.084 for SM4T. The authors summarize this as a 23× to 231× improvement. JES combines BLEU with training-data size and model size. It is not an independent quality measure. The SM4T training-hour figures used in the text (for example 584 h for Hindi and 905 h for Tamil) are given without a source. For Hindi, §5.1 states 314 training hours for ARTIST, while Table 1 lists 355.69 h *(§5.1, Table 1, Table 2)*.
- **Ablations on Hindi (Table 3).** Removing the intermediate CTC supervision makes training collapse (1.07 BLEU, 13.70 chrF, 0.396 COMET). Moving the CTC layer to deeper encoder layers gives 19.68 BLEU, and removing the decoder convolution module gives 19.81 BLEU, against 22.14 for the full model. A Hindi-only model reaches 12.95 BLEU against 22.14 for the 11-language model. This is the paper's main evidence that the shared articulatory space transfers across languages *(§5.2)*.
- **Speech output.** The paper reports no MOS, intelligibility, speaker or prosody measure for the generated English speech. Output quality is shown only through one mel-spectrogram comparison (Figure 2). The predicted transcript in that example differs from the reference in several words *(§5.1, Figure 2)*.
- **Efficiency.** The abstract claims better VRAM efficiency, but the paper body reports no memory measurement.

Comparison fairness is limited. SM4T is used off the shelf. ARTIST is trained on the same corpus that supplies the test sets, and only one baseline family is evaluated. A fine-tuned Indic SeamlessM4T is excluded because it is speech-to-text only (footnote 2).

## Novelty Assessment

The new parts are architectural. They are a shared 20-entry articulatory codebook used as the translation target for many source languages, intermediate CTC supervision against source-side articulatory tokens, and a decoder that interleaves causal Conformer convolutions with Differential Attention. Each component (Conformer, intermediate CTC, Differential Transformer, VQ autoencoders, FastSpeech-2-style acoustic models, HiFi-GAN) exists separately. The contribution is that they are combined around an articulatory intermediate for multilingual S2ST, building directly on the authors' monolingual ArticulateX. The ablations support each component on Hindi. The headline comparison is weaker evidence: it uses one off-the-shelf baseline on in-domain test data, translation scores whose transcription method is not described, and no evaluation of the synthesized speech.

## Field Significance

Moderate — ARTIST shows that a small, low-dimensional articulatory token space can serve as a shared target for direct multilingual S2ST. In this setup, multilingual training nearly doubles BLEU on the highest-resource language compared with monolingual training. The evidence is limited to translation-quality scores against one off-the-shelf baseline, with no measure of the quality of the generated speech.

## Claims

- **supports:** A compact, language-agnostic discrete intermediate target lets multilingual direct speech-to-speech translation transfer knowledge across source languages, so that adding languages improves even a high-resource direction instead of competing for capacity.
  > *Evidence:* On Hindi-to-English, the 11-language model reaches 22.14 BLEU, 46.41 chrF and 0.726 COMET, while the same pipeline trained on Hindi alone reaches 12.95, 38.18 and 0.639, with a 20-entry articulatory codebook as the shared target. *(§5.2, Table 3)*
- **supports:** Intermediate alignment supervision inside the encoder can be required for stable training of direct speech-to-speech translation models that predict discrete target units, and it helps most when applied to early encoder layers.
  > *Evidence:* Without the intermediate CTC loss on source articulatory tokens, the model collapses to 1.07 BLEU, 13.70 chrF and 0.396 COMET. Moving the CTC layer to deeper Conformer layers gives 19.68 BLEU, against 22.14 for the early placement. *(§5.2, Table 3)*
- **refines:** In autoregressive decoders over discrete speech-production tokens, explicit local convolution adds to global attention instead of being redundant with it.
  > *Evidence:* Removing the causal Conformer convolution module from each Differential Attention decoder block lowers Hindi-to-English BLEU from 22.14 to 19.81 and COMET from 0.726 to 0.717. This is a single ablation on one language pair. *(§3.2, §5.2, Table 3)*
- **supports:** Small, task-specific direct speech-to-speech translation models trained on modest in-domain data can score higher on translation-quality metrics than much larger general-purpose multilingual models for low-resource language pairs.
  > *Evidence:* The 166M-parameter ARTIST scores higher than the 1.2B-parameter SeamlessM4T on BLEU and chrF in all 11 Indic-to-English directions, including Gujarati with 9.99 h of training (16.91 vs 13.74 BLEU). It also scores higher than SeamlessM4T v2 on Hindi (22.14 vs 13.71 BLEU). *(§5.1, Table 1, Table 2)*
- **complicates:** Translation-score comparisons between speech-to-speech translation systems are hard to interpret when the test data come from one system's training corpus, the method for transcribing generated speech is not specified, and the quality of the output speech is not evaluated.
  > *Evidence:* The test sets come from the IndicVoices-ST split of BhashaAnuvad, which ARTIST trains on, while SeamlessM4T is used off the shelf. No ASR system is named for BLEU, chrF or COMET scoring. No MOS or intelligibility score is reported for the synthesized English. SeamlessM4T keeps a higher COMET on Gujarati (0.698 vs 0.695) despite the paper's statement that ARTIST is better on all metrics. *(§4.1, §5.1, Table 2)*

## Limitations and Open Questions

> [!warning]
> The paper does not evaluate the generated speech: there is no MOS, no intelligibility measure and no speaker or prosody metric. It also does not say how BLEU, chrF and COMET are computed from the output audio, so the translation scores cannot be checked as ASR-based S2ST metrics.

- **One baseline family on in-domain data.** SeamlessM4T (v1 for all languages, v2 for Hindi only) is the only external comparison. It is run off the shelf on test sets taken from the corpus ARTIST trains on. No cascaded or other direct S2ST baselines are evaluated.
- **English output only.** All directions are Indic-to-English, and the paper does not test whether the articulatory target generalizes to other target languages.
- **Unclear synthesis back-end.** The A2Mel generator's training data and output voice are not described. Source-speaker voice is not preserved and not measured.
- **Efficiency claims.** JES depends on SM4T training-hour figures given without a source. The VRAM efficiency claimed in the abstract is not measured in the paper. The Hindi training-data figure differs between §5.1 (314 h) and Table 1 (355.69 h).
- **Single-run ablations.** All ablations use Hindi only and report no variance.

## Wiki Connections

- [[speech-to-speech|Speech-to-Speech]] — ARTIST is a direct multilingual speech-to-speech translation system that uses discrete articulatory tokens instead of text or acoustic units as the intermediate target.
- [[2308.11596|SeamlessM4T]] — the main baseline (cited through its Nature 2025 version), run off the shelf on all 11 language pairs, where ARTIST scores higher on BLEU and chrF everywhere and on COMET everywhere except Gujarati.
- [[2312.05187|Seamless]] — introduces SeamlessM4T v2, which ARTIST evaluates as a second baseline on Hindi only. The ARTIST reference list does not cite this paper.
- [[2005.08100|Conformer]] — ARTIST's encoder is a 9-block Conformer, and its decoder reuses the Conformer convolution module with causal padding.
- [[2006.04558|FastSpeech 2]] — the articulator-to-mel generator is inspired by FastSpeech 2 and retrained to take sparse articulatory features as input.
- [[2010.05646|HiFi-GAN]] — a pretrained HiFi-GAN V1 vocoder turns ARTIST's predicted mel spectrograms into waveforms.
