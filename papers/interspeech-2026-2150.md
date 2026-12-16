---
id: "interspeech-2026-2150"
title: "One-to-Many Electrolaryngeal Voice Conversion with Synthetic Data"
authors: ["Bowen Wu", "Haruto Ueno", "Carlos Toshinori Ishi", "Chaoran Liu"]
organization: "RIKEN / The University of Osaka / ATR / National Institute of Informatics"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [VC]
architecture: [VAE, GAN]
conditioning: [speaker-conditioned, prompt-conditioned]
training: [supervised, fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["JVS", "JVS converted to synthetic EL speech (12,998 utterances)", "in-house EL speech (1 laryngectomee, 100 utterances, about 13 minutes)"]
datasets_eval: ["in-house EL speech (1 laryngectomee, JVS parallel scripts)", "JVS (5 target voices)"]
metrics:
  - name: CER
    value: 0.366
    system: ours-10k
    testset: in-house EL speech converted to 5 JVS target voices (Whisper ASR, fraction)
  - name: CER
    value: 0.373
    system: flat-F0 baseline
    testset: in-house EL speech converted to 5 JVS target voices (Whisper ASR, fraction)
  - name: CER
    value: 0.563
    system: QVC baseline
    testset: in-house EL speech converted to 5 JVS target voices (Whisper ASR, fraction)
  - name: F0-RMSE
    value: 0.309
    system: ours-10k
    testset: in-house EL speech (log F0)
  - name: SPK-SIM
    value: 0.923
    system: ours-10k
    testset: in-house EL speech converted to 5 JVS target voices (Resemblyzer)
  - name: SMOS
    value: 3.03
    system: ours-10k
    testset: 3 EL utterances x 5 JVS target voices (ground truth 4.51)
code_available: true
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/wu26l_interspeech.html"
related_concepts: [voice-conversion, gan-vocoder, subjective-evaluation]
related_papers: ["1908.06248", "2212.04356", "cstr-vctk-2019", "2110.13900"]
field_significance:
  level: "low"
  type: [engineering-integration]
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
> **Bowen Wu et al.** (RIKEN / The University of Osaka / ATR / National Institute of Informatics) · [→ Paper](https://www.isca-archive.org/interspeech_2026/wu26l_interspeech.html) · Demo: ✓ · Code: ✓
>
> Fine-tunes a pretrained any-to-many voice conversion model on 13 minutes of real electrolaryngeal (EL) speech to turn a multi-speaker Japanese corpus into time-aligned synthetic EL speech, then uses those pairs to train a one-to-many EL-to-natural voice conversion model.

## Problem

People who have had a laryngectomy often speak with an electrolarynx, a handheld device whose mechanical excitation gives speech a flat, buzzy pitch. Earlier deep-learning EL-to-natural (EL2NL) work either used a source-filter vocoder or sequence-to-sequence conversion that does not preserve timing. The authors target time-aligned conversion, which keeps content and tempo and changes only the voice, to several target voices. Most EL users have no recordings of their pre-surgery voice, so a choice of target voices is useful. The obstacle is data: time-aligned NL/EL pairs are scarce. Earlier fixes do not scale: healthy speakers imitating EL prosody, or manual word segmentation plus dynamic time warping. A prior augmentation flattens the F0 of natural speech to make pseudo-EL speech, but its spectral features do not match real EL speech.

## Method

The framework has three steps, all built on QuickVC (QVC), an existing VITS-style any-to-many VC model. QVC has a VAE whose posterior encoder and decoder are CNNs, a Whisper encoder that extracts content features, a speaker encoder, a CNN normalizing-flow module that maps content and speaker features into the VAE latent, and a CNN discriminator for adversarial and feature-matching losses. It is trained without supervision by reconstructing the same utterance through these paths (mel-spectrogram L1, KL, least-squares adversarial and feature-matching losses) *(§2.1, Eq. 1)*.

1. **Pretraining.** The authors train QVC from scratch on the Japanese JVS corpus with the original QVC hyperparameters for 290k steps, since the original model was trained on English VCTK *(§2.1, §3.1)*.
2. **Synthetic EL generation (NL2EL).** One Japanese male laryngectomee who has used an electrolarynx for more than 20 years read the 100 JVS parallel scripts in a soundproof room, giving 100 utterances of about 8 s each (about 13 minutes). The pretrained QVC is fine-tuned on these EL recordings for 90k steps with the Whisper encoder frozen and the same reconstruction losses, so it learns to render any input in the EL voice. It then converts 12,998 JVS utterances into synthetic time-aligned EL speech. This model is used only to make data and is not part of the final system *(§2.2, §3.1)*.
3. **Supervised EL2NL fine-tuning.** A fresh copy of the pretrained QVC is fine-tuned for 50k steps on up to 10k synthetic pairs. The synthetic EL speech goes to the Whisper encoder and the matching natural speech to the speaker encoder. The objective is a KL term between the posterior (posterior encoder and flow) of the natural utterance and the prior (Whisper and content encoder) of its EL counterpart *(§2.3, Eq. 7)*. Only the content encoder and flow are updated, so the pretrained VAE latent space is reused. The speaker encoder is frozen on purpose, so it cannot learn to copy intonation from the target utterance and instead carries only voice identity.

At inference, EL speech goes into the Whisper encoder and a natural utterance of the chosen target speaker goes into the speaker encoder. The whole pipeline takes about 4 days on one RTX 3090. Converting a roughly 10-second utterance takes about 0.05 s. Model size is not reported *(§3.1)*.

## Key Results

**Synthetic EL fidelity.** Measured by MCD against the real EL recordings, the learned NL2EL synthetic speech scores 5.942, against 11.916 for flat-F0 pseudo-EL speech. Spectrograms show the difference mostly in low-frequency content and in fricatives and plosives *(§3.3, Table 1, Figure 2)*.

**Objective EL2NL results** (EL test speech converted to 5 JVS target voices: 3 male, 2 female) *(§3.3, Table 2)*:

| System | MCD | log F0 RMSE | F0 CORR | CER | Sim. |
|---|---|---|---|---|---|
| QVC | 7.150 | 0.332 | 0.431 | 0.563 | 0.893 |
| QVC-mix | 9.017 | 0.716 | 0.088 | 0.682 | 0.591 |
| flat-F0 | 6.885 | 0.337 | 0.548 | 0.373 | 0.916 |
| ours-100 | 6.600 | 0.315 | 0.555 | 0.375 | 0.907 |
| ours-1k | 6.587 | 0.311 | 0.571 | 0.381 | 0.917 |
| ours-10k | 6.607 | 0.309 | 0.585 | 0.366 | 0.923 |

Lower is better for MCD, F0 RMSE and CER. Higher is better for F0 CORR and voice similarity (Resemblyzer). CER comes from Whisper ASR and is reported as a fraction. ours-10k has the lowest F0 RMSE and CER and the highest F0 correlation and similarity of the six systems. ours-1k has the lowest MCD. The flat-F0 baseline, trained with the same settings on 10k pairs, is close on several columns: CER 0.373 vs 0.366, similarity 0.916 vs 0.923. The scaling trend is not monotonic on every column. For example, ours-1k has a higher CER than ours-100, and ours-10k has a slightly higher MCD than ours-1k. Fine-tuning QVC with EL samples mixed in (QVC-mix) hurts every column compared with plain QVC. The paper says its 0.923 similarity is comparable to the 0.857 reported for QVC in its original paper, but that figure comes from a different test setup.

**Subjective results.** 97 CrowdWorks listeners took part (66 male, 31 female, mean age 42). They compared ours-10k with each baseline on 15 converted EL utterances. On a CMOS scale normalized to [-1, 1], where positive favors ours-10k, ours-10k is preferred over QVC (N-CMOS 0.54 ± 0.10, I-CMOS 0.57 ± 0.08) and over flat-F0 (N-CMOS 0.28 ± 0.10, I-CMOS 0.15 ± 0.09), with p < 0.005 in all four cases. QVC-mix was not tested subjectively *(§3.4, Table 3)*. Voice-similarity S-MOS (3 EL utterances × 5 target speakers, scale 1 to 5) is 3.03 ± 0.44 for ours-10k, against 4.51 ± 0.38 when two ground-truth utterances of the same speaker are compared *(§3.4, Table 4)*.

## Novelty Assessment

The architecture and losses are QuickVC's. The new part is the data recipe. An any-to-many VC model is fine-tuned on a few minutes of real EL speech to become an NL2EL generator, and its output is used as time-aligned supervision for the reverse EL2NL direction. Selective freezing adds to this: the Whisper encoder is frozen for NL2EL, and only the content encoder and flow are trained for EL2NL, with the speaker encoder kept frozen to keep intonation out of the speaker path. Compared with the flat-F0 augmentation, the gain is that synthetic EL speech also matches the spectral character of real EL speech. The contribution is a training pipeline built from existing parts, applied to a clinical niche, rather than a new model structure.

## Field Significance

low — The paper shows a practical way to make time-aligned training pairs for electrolaryngeal speech from very little real EL data, giving one-to-many conversion with better intonation and intelligibility than an F0-flattening augmentation. The evidence comes from one EL speaker, a small test set and objective margins that are often small. That makes it a useful data point for low-resource pathological-speech conversion, not a general result.

## Claims

- **supports:** When real pathological speech is scarce, a voice conversion model fine-tuned on a few minutes of it can synthesize time-aligned pathological counterparts of a large healthy corpus. Those pairs are more acoustically faithful than signal-processing approximations of the pathology.
  > *Evidence:* A JVS-pretrained QuickVC fine-tuned on 100 EL utterances (about 13 minutes) produces synthetic EL speech with MCD 5.942 against real EL recordings, against 11.916 for flat-F0 pseudo-EL speech. Spectrogram differences show up mainly in low frequencies and consonants. *(§3.3, Table 1, Figure 2)*
- **supports:** Training time-aligned pathological-to-natural conversion on synthetic paired data that models the pathology's spectral character improves intonation and intelligibility over training on pairs that model only its pitch contour.
  > *Evidence:* With identical training settings and 10k pairs, ours-10k beats flat-F0 on log F0 RMSE (0.309 vs 0.337), F0 correlation (0.585 vs 0.548) and Whisper CER (0.366 vs 0.373). Listeners prefer it on intonation naturalness (N-CMOS 0.28 ± 0.10) and intelligibility (I-CMOS 0.15 ± 0.09), both p < 0.005. *(§3.3, Table 2; §3.4, Table 3)*
- **complicates:** Exposing an unsupervised reconstruction-trained any-to-many voice conversion model to pathological speech without paired supervision can degrade conversion of that speech instead of helping it.
  > *Evidence:* QVC-mix, which is QVC fine-tuned with EL samples added, is worse than plain QVC on every objective column: MCD 9.017 vs 7.150, F0 correlation 0.088 vs 0.431, CER 0.682 vs 0.563, similarity 0.591 vs 0.893. *(§3.2, §3.3, Table 2)*
- **complicates:** Gains from scaling synthetic paired data for pathological speech conversion are small and not monotonic across metrics, and intelligibility after conversion stays low.
  > *Evidence:* Going from 100 to 10k synthetic pairs changes CER only from 0.375 to 0.366, with ours-1k worse than both (0.381). MCD is lowest for ours-1k, not ours-10k. Every system's CER is at least 0.366, and voice-similarity S-MOS is 3.03 ± 0.44 against 4.51 for ground truth. *(§3.3, Table 2; §3.4, Table 4)*

## Limitations and Open Questions

The evidence base is narrow. All real EL speech comes from one Japanese male laryngectomee: 100 utterances of the JVS parallel scripts. The same recordings serve as the NL2EL fine-tuning data and as the test material, and the paper does not describe a held-out split of speakers, utterances or scripts. So the results do not show generalization to other EL users, devices or texts, and the evaluation may share scripts with the converted JVS training material.

- Several objective margins over the flat-F0 baseline are small (CER 0.366 vs 0.373, MCD 6.607 vs 6.885). No significance tests are reported for the objective metrics, and the data-scaling trend is mixed across columns.
- Intelligibility stays limited. CER is above 0.36 for every system, and the authors say the model struggles with sounds an electrolarynx cannot produce, such as /h/ *(§4)*.
- The output has only neutral intonation and does not reflect the speaker's internal state or emotion *(§4)*.
- Target voices are limited to JVS training speakers (any-to-many). Conversion to unseen target voices, which matters for users choosing a voice close to their own, is not tested.
- The subjective study tests ours-10k against QVC and flat-F0 only, using one target speaker for CMOS. S-MOS uses 3 EL utterances, and its 95% confidence intervals are wide (± 0.44).
- The comparison with the 0.857 similarity reported in the original QuickVC paper uses a different test setup and is not a controlled comparison.
- Only Japanese is tested.

## Wiki Connections

- [[voice-conversion|Voice Conversion]] — Adapts an any-to-many VC model to time-aligned, one-to-many electrolaryngeal-to-natural conversion, using VC in both directions to make paired training data.
- [[gan-vocoder|GAN Vocoder]] — The VITS-style QuickVC backbone generates waveforms through a VAE decoder trained with least-squares adversarial and feature-matching losses, which the authors pretrain from scratch on JVS.
- [[subjective-evaluation|Subjective Evaluation]] — Uses a 97-listener crowdsourced CMOS study of intonation naturalness and intelligibility plus a voice-similarity MOS for converted EL speech.
- [[1908.06248|JVS Corpus]] — Supplies the Japanese multi-speaker corpus used to pretrain QVC, the 12,998 utterances converted into synthetic EL speech, the parallel scripts read by the EL speaker and the 5 target voices.
- [[2212.04356|Whisper]] — Its encoder is QuickVC's content encoder, frozen during NL2EL fine-tuning, and Whisper ASR provides the CER intelligibility metric.
- [[cstr-vctk-2019|CSTR VCTK Corpus]] — The English corpus the original QuickVC was trained on, which the authors replace with JVS for Japanese.
- [[2110.13900|WavLM]] — Cited as earlier work that used self-supervised embeddings to improve EL speech quality. This paper does not use WavLM.
- [[interspeech-2026-1882|Preclinical Study of Electrolaryngeal VC]] — Related electrolaryngeal voice conversion work from a different group at the same conference. This paper does not cite it.
- [[interspeech-2026-1942|Personalized Electrolaryngeal VC]] — Related electrolaryngeal VC work from a different group, focused on personalized target voices. This paper does not cite it.
