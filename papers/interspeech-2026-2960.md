---
id: "interspeech-2026-2960"
title: "CAL-MOS: Bridging Layers with Adapters for Robust MOS Prediction Across Speech Foundation Models"
authors: ["Alef Iury Ferreira", "Pedro Botelho", "Fernanda Silva", "Daniel Casanova", "Rafael Faustino", "Frederico Oliveira", "Arlindo Galvão Filho", "Anderson da Silva Soares"]
organization: "AKCIT / Federal University of Goiás"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [evaluation]
architecture: []
conditioning: []
training: [supervised, fine-tuning]
model_size: "not reported (frozen or fine-tuned backbones span 300M to 1B params; adapter and regression-head sizes not reported)"
codec_used: "none"
datasets_train: ["BVCC", "BRSpeechMOS", "SingMOS", "TMHINT-QI"]
datasets_eval: ["BVCC", "BRSpeechMOS", "SingMOS", "TMHINT-QI"]
metrics:
  - name: MSE (utterance-level, average over four datasets)
    value: 0.388
    system: "w2v-BERT 2.0 + A+M (proposed, frozen backbone, 100 epochs)"
    testset: "BRSpeech / BVCC / SingMOS / TMHINT-QI average (Table 2)"
  - name: SRCC (utterance-level, average over four datasets)
    value: 0.749
    system: "w2v-BERT 2.0 + A+M (proposed, frozen backbone, 100 epochs)"
    testset: "BRSpeech / BVCC / SingMOS / TMHINT-QI average (Table 2)"
  - name: MSE (system-level, average over four datasets)
    value: 0.052
    system: "w2v-BERT 2.0 + A+M (proposed, frozen backbone, 100 epochs)"
    testset: "BRSpeech / BVCC / SingMOS / TMHINT-QI average (Table 2)"
  - name: SRCC (system-level, average over four datasets)
    value: 0.932
    system: "w2v-BERT 2.0 + A+M (proposed, frozen backbone, 100 epochs)"
    testset: "BRSpeech / BVCC / SingMOS / TMHINT-QI average (Table 2)"
  - name: SRCC (utterance-level, average over four datasets)
    value: 0.716
    system: "w2v-BERT 2.0 full fine-tuning (100 epochs)"
    testset: "BRSpeech / BVCC / SingMOS / TMHINT-QI average (Table 2)"
  - name: SRCC (utterance-level, average over four datasets)
    value: 0.747
    system: "WavLM Large + A+M (proposed, frozen backbone, 100 epochs)"
    testset: "BRSpeech / BVCC / SingMOS / TMHINT-QI average (Table 2)"
  - name: SRCC (utterance-level, average over four datasets)
    value: 0.737
    system: "WavLM Large full fine-tuning (100 epochs)"
    testset: "BRSpeech / BVCC / SingMOS / TMHINT-QI average (Table 2)"
  - name: SRCC (utterance-level, average over four datasets)
    value: 0.688
    system: "WavLM Large weighted sum (frozen backbone, 100 epochs)"
    testset: "BRSpeech / BVCC / SingMOS / TMHINT-QI average (Table 2)"
code_available: false
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/ferreira26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2609.14956"
related_concepts: [evaluation-metrics, self-supervised-speech, fine-tuning]
related_papers: ["2204.02152", "2006.11477", "2106.07447", "2110.13900", "2212.04356", "2312.05187"]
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
> **Ferreira et al.** (AKCIT / Federal University of Goiás) · [→ Paper](https://www.isca-archive.org/interspeech_2026/ferreira26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2609.14956) · Demo: ✗ · Code: ✗
>
> Benchmarks how ten speech foundation models should expose their layers to a non-intrusive MOS predictor (last layer, best single layer, learnable weighted sum, full fine-tuning) on four MOS datasets, and shows that per-layer adapters before pooling make frozen-backbone multi-layer fusion more reliable than a plain weighted sum.

## Problem

Non-intrusive MOS predictors increasingly sit on top of large pretrained speech encoders (speech foundation models, SFMs), either by fine-tuning the whole encoder or by training a light head on frozen features. These encoders expose a stack of hidden layers, and earlier layers tend to keep acoustic and phonetic detail while deeper layers drift toward the pretraining objective. Prior MOS work has shown that early-to-mid layers can beat the final layer, but it is unclear how far that holds across backbones and datasets, and whether simply fusing all layers with learnable scalar weights (the SUPERB-style weighted sum) is a safe default.

## Method

The study fixes one MOS-prediction pipeline and varies only how the encoder's layers are used. The ten backbones are wav2vec 2.0 Large, XLS-R 300M and 1B, MMS 300M and 1B, w2v-BERT 2.0 (the paper's "Wav2BERT", the Seamless encoder), WavLM Large, HuBERT Large, data2vec Large, and Whisper Large-v3. Five layer-utilization regimes are compared:

- **Last Layer (LL):** frozen backbone, final hidden layer only.
- **Best Layer (BL):** frozen backbone, one intermediate layer chosen from a layer-wise analysis.
- **Weighted Sum (WS):** frozen backbone, all layers mixed with learnable normalized scalar weights.
- **Full Fine-Tuning (FT):** backbone and head trained jointly.
- **Adapter + Mean (A+M, the "CAL-MOS" variant):** frozen backbone; each layer passes through its own adapter (linear, layer norm, ReLU, linear), the adapted sequences are concatenated across layers and mean-pooled. The adapter design is borrowed from cross-layer aggregation work in speaker verification.

After layer selection or aggregation, masked mean pooling over time yields an utterance embedding that feeds an MLP regression head (linear, ReLU, linear), with predictions clipped to [1, 5]. All variants minimise MSE against reference MOS with AdamW (batch size 64, weight decay 1e-6, gradient clipping at 10) and a cosine schedule with 500 warm-up steps between 1e-5 and 5e-5. Each model is trained and tested on four MOS corpora: BVCC (English synthetic speech), BRSpeechMOS (Brazilian Portuguese), SingMOS (singing voice) and TMHINT-QI (Mandarin noisy and enhanced speech). Results are utterance-level and system-level MSE and Spearman rank correlation (SRCC).

The protocol has two stages. A 20-epoch screening runs LL, WS and FT on all ten backbones (Table 1). Five backbones with the highest average SRCC (WavLM-L, HuBERT-L, XLS-R 300M, MMS 300M, w2v-BERT 2.0) then get a per-layer analysis (normalized-SRCC heatmaps in Figure 1 and layer-importance curves in Figure 2) and a 100-epoch comparison of all five regimes (Table 2). The 1B multilingual variants were dropped because they showed no clear SRCC advantage over their 300M counterparts at much higher cost.

## Key Results

Screening (20 epochs, Table 1) shows that the naive weighted sum is unstable. It is competitive for XLS-R 300M, MMS 300M and w2v-BERT 2.0, but it degrades sharply for WavLM-L (average utterance MSE 0.782 vs. 0.489 for LL), HuBERT-L (0.846 vs. 0.493) and Whisper Large-v3 (0.555 vs. 0.454). The last-layer regime is not safe either: w2v-BERT 2.0 LL collapses to negative utterance SRCC on BRSpeech (−0.045) and SingMOS (−0.086), and data2vec Large LL reaches only 0.390 average utterance SRCC.

In the 100-epoch comparison (Table 2, averages over the four datasets):

| Backbone | LL utt MSE / SRCC | BL utt MSE / SRCC | WS utt MSE / SRCC | FT utt MSE / SRCC | A+M utt MSE / SRCC | A+M sys MSE / SRCC | FT sys MSE / SRCC |
|---|---|---|---|---|---|---|---|
| WavLM-L | 0.412 / 0.727 | 0.410 / 0.731 | 0.498 / 0.688 | 0.417 / 0.737 | 0.392 / 0.747 | 0.065 / 0.917 | 0.074 / 0.916 |
| MMS-300M | 0.444 / 0.684 | 0.483 / 0.734 | 0.431 / 0.716 | 0.439 / 0.719 | 0.486 / 0.737 | 0.142 / 0.903 | 0.074 / 0.897 |
| XLS-R 300M | 0.469 / 0.671 | 0.417 / 0.737 | 0.417 / 0.729 | 0.407 / 0.733 | 0.408 / 0.745 | 0.078 / 0.913 | 0.053 / 0.923 |
| w2v-BERT 2.0 | 0.466 / 0.660 | 0.395 / 0.735 | 0.396 / 0.739 | 0.458 / 0.716 | 0.388 / 0.749 | 0.052 / 0.932 | 0.095 / 0.906 |
| HuBERT-L | 0.422 / 0.715 | 0.413 / 0.723 | 0.485 / 0.689 | 0.426 / 0.731 | 0.414 / 0.738 | 0.062 / 0.913 | 0.070 / 0.904 |

- **Best overall:** w2v-BERT 2.0 with A+M has the lowest average utterance MSE (0.388), the highest average utterance SRCC (0.749), the lowest average system MSE (0.052) and the highest average system SRCC (0.932) of all 25 rows in Table 2. WavLM-L A+M is second on the two averaged utterance-level metrics (0.392 / 0.747).
- **A+M against full fine-tuning:** the abstract says A+M "narrows the gap" to fine-tuning, but on the four averaged metrics A+M is better than FT for WavLM-L, w2v-BERT 2.0 and HuBERT-L. It is mixed for XLS-R 300M (higher utterance SRCC, worse system MSE and SRCC than FT) and for MMS-300M (higher SRCC, clearly worse MSE than FT: 0.486 vs. 0.439 utterance, 0.142 vs. 0.074 system).
- **Best layer vs. last layer:** the largest gains are for XLS-R 300M (average utterance MSE 0.469 to 0.417, system MSE 0.104 to 0.058) and w2v-BERT 2.0 (0.466 to 0.395, 0.116 to 0.061). WavLM-L and HuBERT-L change little, and their BL rows equal their LL rows on BRSpeech, SingMOS and TMHINT-QI. For MMS-300M, BL raises average SRCC (0.684 to 0.734) but worsens average MSE (0.444 to 0.483), driven by a BRSpeech system-level MSE of 0.374.
- **Weighted sum at 100 epochs:** WS is still the weakest regime for WavLM-L and HuBERT-L on average utterance metrics. It is close to BL for w2v-BERT 2.0 and XLS-R 300M.
- **Layer profiles (Figures 1-2):** strong layers often sit in the early-to-mid part of the encoder, but the best layer differs across backbones and datasets. w2v-BERT 2.0 shows a broad band of good middle-to-late layers, and the authors use this to explain why it benefits most from A+M. The figures carry no numeric values beyond the normalized scale.

All comparisons share one head, one optimizer setup and one data split per dataset, so the regime comparison is internally fair. No external MOS predictor (for example UTMOS) is evaluated on the same splits, so the absolute numbers cannot be placed against published systems.

## Novelty Assessment

The paper's main contribution is a controlled benchmark of layer use for SFM-based MOS prediction across ten backbones, four datasets and five regimes. It extends earlier single-layer analyses for MOS prediction (Liang et al., Cooper et al.) by including multi-layer fusion and full fine-tuning under one protocol. The A+M module is a small change: per-layer MLP adapters before pooling, taken from speaker-verification work and applied to MOS prediction. Its value here is that it turns layer fusion from unreliable (WS) into a frozen-backbone option that matches or beats fine-tuning for three of five backbones. The evidence comes from one training run per setting with no variance or significance testing, so the small margins (for example WavLM-L A+M vs. FT system SRCC, 0.917 vs. 0.916) are not separable from noise.

## Field Significance

Low — The paper adds controlled evidence that MOS predictors built on speech foundation models are sensitive to which layers they read and how layers are fused, and that a plain weighted sum is not a safe default. It gives practitioners a cheap frozen-backbone recipe (per-layer adapters plus pooling) that is competitive with full fine-tuning on four mixed-language and mixed-domain MOS corpora. It does not compare against established MOS predictors.

## Claims

- **supports:** In speech-foundation-model MOS predictors, the most informative encoder layer depends on both the backbone and the rating dataset, so the final layer is not a reliable default.
  > *Evidence:* Normalized per-layer SRCC heatmaps for five backbones show top layers often in the early-to-mid encoder but shifting across BRSpeech, BVCC, SingMOS and TMHINT-QI; choosing the best layer cuts average utterance MSE from 0.469 to 0.417 for XLS-R 300M and from 0.466 to 0.395 for w2v-BERT 2.0, while WavLM-L and HuBERT-L barely change. *(§4, Figure 1, Figure 2, Table 2)*
- **complicates:** Learnable scalar weighting of all encoder layers is not a uniformly safe way to exploit multi-layer representations for quality prediction and can do worse than using the last layer alone.
  > *Evidence:* In 20-epoch screening the weighted sum raises average utterance MSE over the last layer for WavLM-L (0.782 vs. 0.489), HuBERT-L (0.846 vs. 0.493) and Whisper Large-v3 (0.555 vs. 0.454); at 100 epochs it remains the weakest regime on average utterance metrics for WavLM-L and HuBERT-L. *(§4, Table 1, Table 2)*
- **supports:** Calibrating each encoder layer with a lightweight adapter before pooling makes frozen-backbone multi-layer MOS prediction competitive with full fine-tuning.
  > *Evidence:* Adapter + Mean is better than full fine-tuning on all four averaged metrics for w2v-BERT 2.0 (utterance SRCC 0.749 vs. 0.716, system SRCC 0.932 vs. 0.906), WavLM-L and HuBERT-L, and w2v-BERT 2.0 A+M is the best configuration on all four averages in the 100-epoch comparison. *(§3, §4, Table 2)*
- **complicates:** Gains from layer selection or layer calibration in MOS prediction can improve rank correlation while worsening absolute error, so SRCC-only reporting can hide calibration losses.
  > *Evidence:* For MMS-300M, best-layer selection raises average utterance SRCC from 0.684 to 0.734 but worsens average utterance MSE from 0.444 to 0.483, and Adapter + Mean beats fine-tuning on SRCC but has higher system-level MSE (0.142 vs. 0.074). *(§4, Table 2)*

## Limitations and Open Questions

> [!warning]
> All results come from single training runs with no variance, confidence intervals or significance tests, and the paper does not state which split the best layer is selected on. Many gaps between regimes are in the second or third decimal place, so rankings between A+M, best-layer and fine-tuned models on individual backbones are not established.

- No established MOS predictor (UTMOS, MOSNet-style models or challenge systems) is evaluated on the same splits, so the absolute performance of the proposed configuration relative to published systems is unknown.
- The paper gives no dataset statistics (utterance and system counts, splits). The BRSpeech system-level SRCC takes only a few discrete values (0.771 to 1.000) across Table 2, which suggests a small number of systems, so system-level results on that dataset are coarse.
- Each model is trained and tested in-domain on each dataset; cross-dataset or out-of-domain generalization is left to future work.
- Adapter dimensions, trainable parameter counts and compute costs of A+M versus fine-tuning are not reported, which weakens the efficiency argument for the frozen-backbone route.
- Only five of the ten backbones reach the 100-epoch comparison with BL and A+M; Whisper Large-v3 and data2vec Large are evaluated only in the 20-epoch screening.
- No code release is mentioned.

## Wiki Connections

- [[evaluation-metrics|Evaluation Metrics]] — benchmarks non-intrusive MOS prediction design choices across four MOS corpora covering synthetic, enhanced and singing speech.
- [[self-supervised-speech|Self-Supervised Speech]] — the studied representations are mostly self-supervised encoders (wav2vec 2.0, XLS-R, MMS, w2v-BERT 2.0, WavLM, HuBERT, data2vec), and the paper characterises which of their layers carry MOS-relevant information.
- [[fine-tuning|Fine-Tuning]] — compares full fine-tuning of the encoder against frozen-backbone probing and adapter-based fusion, finding that the adapter variant matches or beats fine-tuning for three of five backbones.
- [[2312.05187|Seamless]] — source of the w2v-BERT 2.0 encoder, which gives the best overall configuration when combined with per-layer adapters.
- [[2110.13900|WavLM]] — WavLM Large is one of the five main backbones; naive weighted fusion hurts it badly, while A+M gives the second-best averaged utterance-level results.
- [[2106.07447|HuBERT]] — HuBERT Large is a main backbone, with weighted-sum degradation and moderate A+M gains similar to WavLM.
- [[2006.11477|wav2vec 2.0]] — wav2vec 2.0 Large is screened as a backbone, and XLS-R and MMS build on its pretraining.
- [[2212.04356|Whisper]] — Whisper Large-v3 is the only supervised encoder screened; its weighted-sum variant degrades relative to its last layer.
- [[2204.02152|UTMOS]] — cited as a stronger fine-tuned SSL MOS predictor in related work, but not evaluated as a baseline.
