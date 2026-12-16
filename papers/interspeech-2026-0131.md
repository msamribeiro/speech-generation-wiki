---
id: "interspeech-2026-0131"
title: "Towards Chinese Yue Opera Singing Voice Synthesis: A Benchmark with Dataset, Data Augmentation and Baseline Model"
authors: ["Peng Bai", "Chenyang Lyu", "Yue Zhou", "Wujin Sun", "Longyue Wang", "Weihua Luo", "Xiaodong Shi"]
organization: "Xiamen University / Alibaba Group"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [singing]
architecture: [flow-matching]
conditioning: [text-conditioned, speaker-conditioned]
training: [supervised]
model_size: "24.678M params (acoustic model)"
codec_used: "none"
datasets_train: ["YOAT (543 clips)", "Yue Opera recitation collected online (DA1, ~1 h)", "synthetic concatenated Yue Opera recitation (DA2, 1.5 / 4.0 / 8.0 h)", "Gezi Opera aligned singing (DA3, 4.5 h)"]
datasets_eval: ["YOAT test set (22 clips)"]
metrics:
  - name: F0-RMSE
    value: 0.2133
    system: YueOpera-Singer-10 (log F0 RMSE, YOAT training data only)
    testset: YOAT test set
  - name: MOS
    value: 3.92
    system: YueOpera-Singer-10 (MOS-N, naturalness and quality, ±0.07, YOAT training data only)
    testset: YOAT test set
  - name: MOS
    value: 3.81
    system: FT-GAN baseline (MOS-N, ±0.07)
    testset: YOAT test set
  - name: F0-RMSE
    value: 0.1834
    system: YueOpera-Singer-10 trained on YOAT+DA3-4.5 (Gezi Opera augmentation)
    testset: YOAT test set
  - name: MOS
    value: 4.01
    system: YueOpera-Singer-10 trained on YOAT+DA3-4.5 (MOS-N, ±0.09)
    testset: YOAT test set
  - name: MOS
    value: 3.82
    system: YueOpera-Singer-10 trained on YOAT+DA2-8.0 (MOS-P, pronunciation, ±0.05)
    testset: YOAT test set
  - name: MOS
    value: 4.42
    system: ground truth (MOS-N, ±0.07)
    testset: YOAT test set
code_available: true
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/bai26_interspeech.html"
related_concepts: [singing, flow-matching, subjective-evaluation]
related_papers: ["2210.02747", "1706.03762", "2006.04558", "2010.05646", "interspeech-2017-1386"]
field_significance:
  level: "low"
  type: [dataset-contribution, empirical-benchmark]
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
> **Peng Bai et al.** (Xiamen University / Alibaba Group) · [→ Paper](https://www.isca-archive.org/interspeech_2026/bai26_interspeech.html) · Demo: ✓ · Code: ✓
>
> Builds the first singing voice synthesis benchmark for Yue Opera (Wu dialect): a 1.35-hour single-singer dataset with manual phoneme, duration and pitch annotation, three data augmentation strategies, and a conditional flow-matching baseline.

## Problem

Chinese opera singing voice synthesis (SVS) has covered only four genres (Peking, Gezi, Cantonese and Huangmei Opera). Yue Opera, sung in the Wu dialect, had no SVS dataset or model. The authors describe opera SVS as inherently low-resource: professional performers are scarce, standard electronic scores are rare and do not match actual performances, the data are too small to train automatic aligners such as the Montreal Forced Aligner, and source separation fails on opera audio. A Yue Opera system therefore needs both a hand-built dataset and ways to compensate for its small size.

## Method

**YOAT dataset.** A professional Yue Opera actress specializing in the Xiaosheng (young male) role recorded three arias from her repertoire in a studio, wearing headphones for the accompaniment, so the recordings contain clean, isolated vocals. The 1.35 hours of 48 kHz, 16-bit mono audio are segmented into 565 sentence-level clips (2.03 to 25.18 s, mean 8.61 s). Phonemes come from the public "Yueyinyitong" Yue Opera pronunciation application, with annotators resolving characters that have several pronunciations by listening to the recording; silences and breaths receive the special tokens SP and AP. Phoneme boundaries are labelled by hand in Praat, and note pitches are extracted with Parselmouth, with several pitch annotations allowed per final to capture opera melisma. The note range spans F3 to F#5. Each clip carries aligned phoneme, duration and note sequences. The split is 543 training clips and 22 test clips, and the dataset is released under CC BY-NC-ND 4.0.

**Data augmentation.** Three strategies target pronunciation and pitch:
- **DA1:** about 1 hour of real Yue Opera recitation (spoken dialogue) by a professional performer, collected online.
- **DA2:** synthetic sentence-level recitation built by concatenating per-word recordings from the pronunciation application over the scripts of 31 Yue Opera plays, up to 8 hours (1.5, 4.0 and 8.0 hour subsets are tested).
- **DA3:** 4.5 hours of aligned Gezi Opera singing from the group's earlier work, which shares Yue Opera's pitch and duration annotation system after phoneme adjustment.

**YueOpera-Singer.** The baseline is an acoustic model plus a vocoder. A 4-layer Transformer encoder processes lyric phonemes combined with a singer identity embedding. A length regulator expands this to frame level using the ground-truth durations from the score, so there is no duration predictor. The expanded sequence is fused with pitch embeddings and positional encodings to form the condition. The decoder is a U-Net with convolutional residual and Transformer blocks trained with the optimal-transport conditional flow matching (OT-CFM) objective to generate 80-bin mel-spectrograms at 24 kHz, and inference uses an Euler ODE solver. The acoustic model has 24.678M parameters and is trained for 100k steps on one NVIDIA A40. All systems share the same pretrained HiFi-GAN singing vocoder from the DiffSinger repository. Baselines (FFT-Singer, DiffSinger and the opera-specific FT-GAN) are retrained from their official implementations on the same split. Evaluation uses log F0 RMSE and two 5-point MOS scores rated blind by ten Yue Opera professionals: MOS-P for word pronunciation and MOS-N for overall naturalness and quality.

## Key Results

All results are on the 22-clip YOAT test set.

- **Baseline comparison (Table 1):** YueOpera-Singer with 10 steps has the lowest F0 RMSE (0.2133 vs 0.2195 DiffSinger, 0.2309 FFT-Singer, 0.2322 FT-GAN) and the highest MOS-N (3.92 ± 0.07 vs 3.81 ± 0.07 FT-GAN, 3.69 ± 0.11 DiffSinger, 3.41 ± 0.09 FFT-Singer; ground truth 4.42 ± 0.07). The MOS-N margin over FT-GAN is 0.11 and the 95% confidence intervals overlap; no significance test is reported. It has the smallest GPU memory footprint (1296 MB) and the second-smallest size (24.678M, just above FFT-Singer's 24.257M). It is only third-fastest: its RTF of 0.0364 is slower than FFT-Singer (0.0193) and FT-GAN (0.0213), and faster than DiffSinger (0.0842).
- **Inference steps (Table 2):** going from 1 to 5 to 10 Euler steps lowers F0 RMSE (0.2175, 0.2146, 0.2133) and raises MOS-N (3.83, 3.89, 3.92) while RTF rises from 0.0269 to 0.0364. Even one step beats all three baselines on F0 RMSE and MOS-N, though the MOS-N intervals across step counts overlap.
- **Data augmentation (Table 3):** against the YOAT-only model (F0 RMSE 0.2133, MOS-P 3.72, MOS-N 3.92):
  - DA1 (1 h real recitation) raises MOS-P to 3.78 but makes F0 RMSE worse (0.2173).
  - DA2 lowers F0 RMSE at every scale, but not monotonically: 0.2114 at 1.5 h, 0.2001 at 4.0 h and 0.2075 at 8.0 h. MOS-P rises with scale (3.75, 3.78, 3.82) and MOS-N moves from 3.94 to 3.97.
  - DA3 (Gezi Opera singing) gives the lowest F0 RMSE (0.1834) and the highest MOS-N (4.01 ± 0.09), but only 3.75 on MOS-P. The best MOS-P comes from DA2-8.0 (3.82).

The authors call DA3's +0.09 MOS-N gain significant, but its interval (4.01 ± 0.09) overlaps the baseline's (3.92 ± 0.07) and no test is given. Their explanations, that recitation data has a narrow pitch distribution and Gezi Opera singing a wider and more realistic one, are interpretations and are not measured. Combinations of augmentations are not tested.

## Novelty Assessment

The contribution is primarily the dataset. YOAT is the first Yue Opera SVS corpus, with careful manual alignment and expert-level recording. YueOpera-Singer is a standard design: a Transformer encoder, a ground-truth length regulator and a U-Net OT-CFM decoder in the style of existing flow-matching acoustic models, applied to a new genre without structural changes. The augmentation ideas (spoken recitation of the same dialect, concatenated dictionary pronunciations, and singing from a related opera genre) are simple and practical. Of these, cross-genre singing transfer gives the clearest gain on pitch. The baseline comparison is reasonably fair, since all systems are retrained on the same split and share one vocoder. The evaluation scale is small, and the comparisons rely on overlapping confidence intervals.

## Field Significance

Low — The paper adds Yue Opera to the small set of Chinese opera genres with an SVS resource, providing a public, aligned single-singer corpus and a reproducible flow-matching baseline for a low-resource singing style. Beyond the dataset, its evidence is narrow (one singer, three arias, a 22-clip test set and ten raters). Its augmentation results suggest that related-genre singing data can help pitch accuracy more than spoken data in the target dialect.

## Claims

- **supports:** In low-resource singing voice synthesis, augmenting with aligned singing from a related genre improves pitch accuracy more than augmenting with speech in the target language.
  > *Evidence:* Adding 4.5 h of Gezi Opera singing lowers F0 RMSE from 0.2133 to 0.1834, while 1 h of real Yue Opera recitation raises it to 0.2173 and up to 8 h of synthetic recitation lowers it at most to 0.2001; DA3 also gives the highest MOS-N (4.01 vs 3.92), with overlapping intervals. *(§5.3, Table 3)*
- **complicates:** Adding speech data in the target language or dialect helps singing pronunciation more than pitch, and more of it does not steadily improve pitch accuracy.
  > *Evidence:* Real recitation (DA1) raises MOS-P from 3.72 to 3.78 while F0 RMSE gets worse; synthetic recitation (DA2) raises MOS-P with scale (3.75, 3.78, 3.82), but its F0 RMSE is best at 4.0 h (0.2001) and worse at 8.0 h (0.2075). *(§5.3, Table 3)*
- **supports:** Flow-matching acoustic models for singing voice synthesis keep most of their quality at very few ODE steps.
  > *Evidence:* With 1, 5 and 10 Euler steps, F0 RMSE is 0.2175, 0.2146 and 0.2133 and MOS-N is 3.83, 3.89 and 3.92, while RTF rises from 0.0269 to 0.0364; the 1-step model already beats retrained FFT-Singer, DiffSinger and FT-GAN on both quality measures. *(§5.2, Tables 1 and 2)*
- **supports:** A general-purpose conditional flow-matching acoustic model can match or exceed a genre-specialized GAN model on small opera singing datasets.
  > *Evidence:* With the same split and the same pretrained HiFi-GAN vocoder, YueOpera-Singer reaches F0 RMSE 0.2133 and MOS-N 3.92 ± 0.07 vs 0.2322 and 3.81 ± 0.07 for the opera-specific FT-GAN, with less than half its parameters (24.678M vs 57.801M) and GPU memory (1296 vs 3692 MB); the MOS intervals overlap. *(§5.1, Table 1)*

## Limitations and Open Questions

> [!warning]
> All results come from one singer, three arias and a 22-clip test set rated by ten listeners. MOS differences between systems and between augmentation settings are within overlapping 95% confidence intervals, and no significance test is reported.

- The model uses ground-truth score durations and has no duration predictor, so it depends on manually aligned scores at inference and does not model timing.
- Only the Xiaosheng role and one voice are covered. Generalization to other roles, singers or the wider Yue Opera repertoire is untested.
- Each augmentation is tested alone. Whether combining DA2's pronunciation gains with DA3's pitch gains helps is open.
- The explanations for the augmentation results (pitch distribution of recitation vs Gezi Opera singing) are the authors' interpretations and are not measured.
- The dataset licence (CC BY-NC-ND 4.0) forbids derivative works and commercial use.
- The dataset, code and demo link printed in the paper points to an anonymous review repository (anonymous.4open.science), not a permanent release.
- The authors plan to use the 8000-hour WenetSpeech-Wu dialect speech corpus once it is released.

## Wiki Connections

- [[singing|Singing Voice Synthesis]] — contributes the first Yue Opera singing voice synthesis dataset, augmentation study and baseline, extending opera SVS to a fifth genre.
- [[flow-matching|Flow Matching]] — YueOpera-Singer trains its U-Net decoder with the OT-CFM objective and shows that quality holds down to one Euler step on opera singing.
- [[subjective-evaluation|Subjective Evaluation]] — ten Yue Opera professionals rate pronunciation (MOS-P) and naturalness (MOS-N) blind, using genre experts rather than general listeners.
- [[2210.02747|Flow Matching]] — provides the conditional flow matching objective that the decoder adopts.
- [[1706.03762|Transformer]] — the encoder and the decoder blocks use the Transformer architecture.
- [[2006.04558|FastSpeech 2]] — the FFT-Singer baseline is a FastSpeech 2 adaptation for singing, retrained on YOAT for comparison.
- [[2010.05646|HiFi-GAN]] — a pretrained HiFi-GAN singing vocoder is shared unchanged by all compared systems.
- [[interspeech-2017-1386|Montreal Forced Aligner]] — cited as the kind of automatic aligner that the small dataset cannot train, motivating manual Praat alignment.
