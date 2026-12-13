---
id: "interspeech-2026-2090"
title: "Singing Voice Conversion via Shared Speaker Space and Min-Pooling Adversarially Enhanced Flow Matching"
authors: ["Yuye Hu", "Ayiduosi Tuohan", "Tianqi Ning", "CuiCui Zhu", "Hao Huang"]
organization: "Xinjiang University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [singing, VC]
architecture: [flow-matching, GAN]
conditioning: [speaker-conditioned, zero-shot]
training: [supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["M4Singer"]
datasets_eval: ["OpenSinger (6 speakers, 10 sentences each)"]
metrics:
  - name: MOS
    value: 3.83
    system: MinFlow-SVC-10 (naturalness MOS, 5-point)
    testset: OpenSinger (6 speakers)
  - name: MOS
    value: 3.68
    system: So-VITS-SVC (baseline, retrained on M4Singer)
    testset: OpenSinger (6 speakers)
  - name: SMOS
    value: 2.65
    system: MinFlow-SVC-10 (4-point scale)
    testset: OpenSinger (6 speakers)
  - name: SMOS
    value: 2.51
    system: So-VITS-SVC (baseline, 4-point scale)
    testset: OpenSinger (6 speakers)
  - name: SPK-SIM
    value: 0.663
    system: MinFlow-SVC-10 (SECS)
    testset: OpenSinger (6 speakers)
  - name: SPK-SIM
    value: 0.671
    system: So-VITS-SVC (baseline, SECS)
    testset: OpenSinger (6 speakers)
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/hu26g_interspeech.html"
related_concepts: [singing, voice-conversion, flow-matching, disentanglement, self-supervised-speech, subjective-evaluation]
related_papers: ["2109.13821", "2309.03199", "2110.13900", "2010.05646", "2403.03100"]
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
> **Yuye Hu et al.** (Xinjiang University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/hu26g_interspeech.html) · Demo: ✓ · Code: ?
>
> MinFlow-SVC strips source-singer timbre by regressing WavLM features onto their nearest neighbours from one shared training singer, then generates the target singer's mel-spectrogram with conditional flow matching. Two min-pooling adversarial losses target the worst-scoring segment rather than the average: one smooths kNN splicing discontinuities in the content features, the other sharpens harmonics in the generated spectrogram.

## Problem

Singing voice conversion (SVC) must remove the source singer's timbre while keeping lyrics, pitch contour, melody and singing expression. The authors argue that common disentanglement tools trade one goal against the other. Vector quantization with a small codebook loses fine content and causes artifacts, while a larger codebook lets timbre back in. Adversarial training and mutual-information minimization give only limited gains. Too little disentanglement leaks source timbre; too much discards content and lowers quality. Separately, flow-matching mel generators tend to blur high-frequency harmonics and add metallic noise in non-harmonic regions, which global discriminators do not catch.

## Method

A frozen WavLM-large model (final layer) extracts features from the source singing. A content encoder maps them into a shared, singer-independent space, following the idea of kNN-VC (author term: "shared speaker space") *(§2.1)*. During training, one singer with a moderate amount of data in the multi-speaker corpus serves as the shared speaker. All of that singer's WavLM frames form a matching pool. Each source frame is paired with its most cosine-similar pool frame, which yields a target sequence x_knn. The content encoder is trained with an L2 loss to predict x_knn from the source features x_src. Its output x_cont is meant to carry pitch, phonetic and expressive content without the source timbre.

Frame-by-frame kNN pairing ignores context, so x_cont can contain discontinuities. A min-pooling adversarial strategy, inspired by the max-pooling keyword-spotting loss in WeKWS, addresses this *(§2.2)*. A discriminator D_T outputs a continuity probability for each downsampled segment. Only the lowest-probability patch is used: from x_cont as the negative sample and from real shared-speaker features as the positive sample, trained with an LS-GAN loss. The content encoder is trained with the kNN regression loss plus a min-pooling generator loss that pushes its worst patch towards "continuous".

![The architecture of MinFlow-SVC. Dashed lines: train-only.](assets/interspeech-2026-2090/figure-2.png)

A vector field estimator then generates the target singer's mel-spectrogram with optimal-transport conditional flow matching (OT-CFM, σ_min = 1e-4). It is conditioned on x_cont, a target-singer timbre embedding from a pretrained speaker encoder, and F0 *(§2.3)*. Inference uses an Euler ODE solver, and a HiFi-GAN vocoder produces the waveform. Both the content encoder and the vector field estimator are U-Nets similar to Diff-VC; the content encoder adds projection layers that halve and then restore the feature dimension *(§3.1.2)*. The two discriminators follow StyleGAN, with a sigmoid output added.

A harmonic-aware min-pooling adversarial loss refines the estimator *(§2.4)*. A dynamic harmonic mask (DHM) is computed from the predicted F0: Gaussian bands around the first N harmonics on the mel scale, with a bandwidth hyperparameter σ. The mask is applied to the one-step estimate of the clean spectrogram. The masked spectrogram goes to a discriminator D_V, and the generator loss uses only the minimum of D_V's output over time. This sets a worst-case constraint aimed at short harmonic defects such as blurring at pitch transitions.

Training is two-stage. The content encoder is trained first (batch 10, Adam, lr 1e-4, 35K steps) and then frozen while the vector field estimator is trained (batch 32, 70K steps), on two RTX 3090 GPUs. Audio is downsampled to 16 kHz. Model size is not reported.

## Key Results

The model is trained on M4Singer (Mandarin, multi-singer), with 10 sentences per singer held out for validation. All subjective and objective results come from 6 singers randomly drawn from OpenSinger, 10 sentences each, which the paper presents as zero-shot conversion *(§3.1.1)*. The baselines are So-VITS-SVC, DiffSVC and NeuCoSVC, retrained on M4Singer from their official code. Fifteen listeners rated naturalness (NMOS, 5-point scale) and timbre similarity (SMOS, 4-point scale). The objective metrics are RTF, F0CORR (Pearson correlation of RMVPE F0 between source and converted audio), SECS (speaker-embedding cosine similarity) and MOSNet. Results (Table 2):

| System | RTF | NMOS | SMOS | F0CORR | SECS | MOSNet |
|---|---|---|---|---|---|---|
| Ground truth | - | 4.24 ± 0.05 | - | - | - | 4.37 |
| So-VITS-SVC | 0.09 | 3.68 ± 0.05 | 2.51 ± 0.09 | 0.939 | 0.671 | 3.86 |
| DiffSVC | 0.28 | 3.49 ± 0.06 | 2.33 ± 0.08 | 0.906 | 0.609 | 3.27 |
| NeuCoSVC | 0.17 | 3.59 ± 0.07 | 2.50 ± 0.09 | 0.942 | 0.629 | 3.41 |
| MinFlow-SVC, 1 step | 0.04 | 3.58 ± 0.06 | 2.49 ± 0.06 | 0.939 | 0.664 | 4.11 |
| MinFlow-SVC, 5 steps | 0.07 | 3.79 ± 0.07 | 2.62 ± 0.06 | 0.945 | 0.665 | 4.15 |
| MinFlow-SVC, 10 steps | 0.10 | 3.83 ± 0.07 | 2.65 ± 0.06 | 0.948 | 0.663 | 4.26 |

- With 10 steps, MinFlow-SVC has the highest NMOS (3.83), SMOS (2.65), F0CORR (0.948) and MOSNet (4.26) of the converted systems. Against So-VITS-SVC, the strongest baseline, the 95% confidence intervals only just fail to overlap for NMOS (3.76 to 3.90 vs 3.63 to 3.73) and overlap slightly for SMOS (2.59 to 2.71 vs 2.42 to 2.60).
- So-VITS-SVC has the highest SECS (0.671), against 0.663 to 0.665 for the MinFlow-SVC variants. The authors attribute the reversal between SECS and SMOS to better perceptual timbre conversion.
- More sampling steps raise quality. With 1 step, MinFlow-SVC is the fastest system (RTF 0.04), but its NMOS (3.58) is below So-VITS-SVC (3.68) and level with NeuCoSVC (3.59), while its MOSNet (4.11) is still above every baseline. The 5-step variant beats all baselines on NMOS at a lower RTF (0.07) than any of them.

Ablations at 10 steps (Table 2, §3.2.3):

| Variant | NMOS | SMOS | F0CORR | SECS | MOSNet |
|---|---|---|---|---|---|
| Full model | 3.83 | 2.65 | 0.948 | 0.663 | 4.26 |
| w/o content encoder | 3.78 | 2.29 | 0.945 | 0.602 | 4.10 |
| w/o min-pooling loss (content encoder) | 3.64 | 2.58 | 0.935 | 0.664 | 4.13 |
| w/o harmonic adversarial loss (CFM only) | 3.37 | 2.47 | 0.939 | 0.652 | 3.92 |
| w/o DHM (plain adversarial loss) | 3.58 | 2.61 | 0.928 | 0.662 | 4.11 |

Removing the content encoder (feeding WavLM features directly) produces the largest timbre drop of any ablation, with SMOS 2.29 and SECS 0.602, which the authors attribute to source timbre leakage. Removing the harmonic adversarial loss produces the largest naturalness drop (NMOS 3.37). Removing the min-pooling content loss lowers NMOS to 3.64, and the spectrogram comparisons in Figure 2 show discontinuities that the loss removes. Removing DHM gives the lowest F0CORR of any variant (0.928).

A separate probe (Table 1, §3.2.1) trains a WavLM-feature speaker classifier (256-unit LSTM, linear layer, classification head) on 86 singers from M4Singer and OpenSinger. It reports 95% accuracy on original source features and 98% on converted content features. The paper reads this as evidence that seen and unseen source singers are mapped to the shared speaker. It does not state the label used to score the converted features; in context, 98% is the rate at which converted features are classified as the shared speaker.

## Novelty Assessment

The pipeline combines known parts: kNN matching on WavLM features (from kNN-VC), a Diff-VC-style U-Net, OT-CFM as in Matcha-TTS, a pretrained speaker encoder and HiFi-GAN. Three elements are new: (1) a learned content encoder trained to regress onto kNN matches from one fixed shared singer, rather than matching against the target speaker at inference as kNN-VC does; (2) a min-pooling adversarial objective that trains only on the least-continuous segment, carried over from keyword-spotting max-pooling; (3) an F0-driven harmonic mask applied before a min-pooled discriminator on the flow-matching output. The contribution is mainly a set of new training objectives on standard backbones. The ablation shows each part helping on at least one metric. The gains are moderate and come from a small single-corpus evaluation.

## Field Significance

moderate: MinFlow-SVC shows that projecting self-supervised features onto one shared singer's feature space can replace vector quantization as the timbre-removal step in singing voice conversion. It also shows that adversarial losses focused on the worst segment (min-pooling) improve both the kNN-derived content features and the flow-matching output. It provides ablation evidence that targeting harmonic regions with an F0-based mask matters for singing. The evidence comes from one Mandarin training corpus and a 60-utterance test set, so this is a useful method data point rather than a general result.

## Claims

- **supports:** Mapping self-supervised content features onto the feature space of a single shared reference speaker can remove source timbre in voice conversion without a quantization bottleneck.
  > *Evidence:* Removing the kNN-trained content encoder and feeding WavLM features directly drops SMOS from 2.65 to 2.29 and SECS from 0.663 to 0.602 on 6 unseen OpenSinger singers. NMOS changes only from 3.83 to 3.78. *(§3.2.3, Table 2)*
- **supports:** Frame-wise nearest-neighbour feature matching introduces temporal discontinuities that a learned mapping trained with segment-level adversarial supervision can smooth.
  > *Evidence:* Removing the min-pooling adversarial loss from the content encoder lowers NMOS from 3.83 to 3.64 and F0CORR from 0.948 to 0.935. Spectrograms show discontinuities in the highlighted regions that the loss removes. *(§2.2, §3.2.3, Table 2, Figure 2)*
- **supports:** Flow-matching mel-spectrogram generators for singing benefit from an auxiliary adversarial loss that targets harmonic structure, since the flow-matching objective alone blurs high-frequency harmonics.
  > *Evidence:* Training the vector field estimator with the flow-matching loss only drops NMOS from 3.83 to 3.37 and MOSNet from 4.26 to 3.92. Replacing the F0-based harmonic mask with a plain adversarial loss lowers F0CORR to 0.928. *(§2.4, §3.2.3, Table 2, Figure 3)*
- **complicates:** In singing voice conversion, speaker-embedding cosine similarity and human timbre-similarity ratings can rank systems differently.
  > *Evidence:* So-VITS-SVC has the highest SECS (0.671 against 0.663 for MinFlow-SVC-10), but MinFlow-SVC-10 has the higher SMOS (2.65 ± 0.06 against 2.51 ± 0.09). *(§3.2.2, Table 2)*
- **complicates:** Few-step flow-matching inference trades perceived naturalness for speed in singing voice conversion.
  > *Evidence:* MinFlow-SVC with 1 step has the lowest RTF (0.04) but an NMOS of 3.58, below So-VITS-SVC (3.68). With 10 steps it reaches 3.83 at RTF 0.10. *(§3.2.2, Table 2)*

## Limitations and Open Questions

> [!warning] Small, single-language evaluation
> All reported numbers come from 60 utterances (6 OpenSinger singers × 10 sentences), with a model trained only on Mandarin M4Singer. The paper does not say whether the target singers are also unseen or which singers serve as conversion targets, so the scope of the "zero-shot" label is unclear.

- The baselines are retrained by the authors on M4Singer, which the paper presents as a fairness measure. Their scores may not match the systems as released.
- Timbre similarity is low for every system (SMOS at most 2.65 on a 4-point scale), and the NMOS and SMOS confidence intervals against So-VITS-SVC only just separate.
- MOSNet was built to assess converted speech, not singing. The authors use it as a supporting naturalness signal on the grounds that it tracked speech quality in their own experiments.
- The Table 1 probe does not state the label used to score converted features, which leaves what the 98% figure measures open to interpretation.
- The choice of shared speaker ("a speaker with a moderate amount of data") is not studied. How sensitive the method is to that choice, and whether the singer's range limits the content that can be represented, remains open.
- Audio is downsampled to 16 kHz, so results do not show performance at the higher sampling rates usual for singing. Model size, the number of harmonics N and the mask bandwidth σ are not reported.

## Wiki Connections

- [[singing|Singing]] — Proposes a singing voice conversion method with a harmonic mask built for the harmonic structure of singing.
- [[voice-conversion|Voice Conversion]] — Contributes a content-timbre separation scheme (kNN projection to a shared speaker) and compares it with three singing VC baselines.
- [[flow-matching|Flow Matching]] — Uses OT-CFM as the mel-spectrogram generator and adds a min-pooled harmonic adversarial loss to address flow-matching blur.
- [[disentanglement|Disentanglement]] — Removes timbre with an explicit regression onto shared-speaker kNN targets, with ablation evidence on SMOS and SECS.
- [[self-supervised-speech|Self-Supervised Speech]] — Uses WavLM-large features as the representation both for kNN matching and as input to the content encoder.
- [[subjective-evaluation|Subjective Evaluation]] — Reports NMOS and SMOS from 15 listeners with 95% confidence intervals.
- [[2109.13821|Diff-VC]] — Adopts its U-Net design for both the content encoder and the vector field estimator.
- [[2309.03199|Matcha-TTS]] — Cited as the source of the conditional flow matching formulation and Euler sampling used for mel generation.
- [[2110.13900|WavLM]] — Provides the frozen self-supervised features on which kNN matching and the content encoder operate.
- [[2010.05646|HiFi-GAN]] — Used as the vocoder that converts generated mel-spectrograms to waveforms.
