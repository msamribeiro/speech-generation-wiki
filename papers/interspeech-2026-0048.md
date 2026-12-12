---
id: "interspeech-2026-0048"
title: "CFLOW-VC: An unsupervised cycle training strategy based on normalizing flows for Voice Conversion"
authors: ["FeiBao Song"]
organization: "Anhui University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [VC]
architecture: [VAE, GAN]
conditioning: [speaker-conditioned, prompt-conditioned]
training: [supervised, fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["VCTK (with WavAugment noise and reverberation augmentation)"]
datasets_eval: ["VCTK (target speakers)", "LibriTTS test-clean (source speakers)", "LibriTTS test-clean with added noise and reverberation", "Speech Accent Archive (SAR)"]
metrics:
  - name: WER
    value: 4.96
    system: CFLOW-VC
    testset: LibriTTS test-clean sources (Table 1)
  - name: SPK-SIM
    value: 73.50
    system: CFLOW-VC
    testset: LibriTTS test-clean sources, ERes2Net cosine % (Table 1)
  - name: UTMOS
    value: 3.948
    system: CFLOW-VC
    testset: LibriTTS test-clean sources (Table 1)
  - name: WER
    value: 12.09
    system: CFLOW-VC
    testset: noisy LibriTTS test-clean sources (Table 1)
  - name: SPK-SIM
    value: 73.89
    system: CFLOW-VC
    testset: noisy LibriTTS test-clean sources, ERes2Net cosine % (Table 1)
  - name: UTMOS
    value: 3.911
    system: CFLOW-VC
    testset: noisy LibriTTS test-clean sources (Table 1)
  - name: WER
    value: 18.85
    system: CFLOW-VC
    testset: SAR accented sources (Table 1)
  - name: SPK-SIM
    value: 77.68
    system: CFLOW-VC
    testset: SAR accented sources, ERes2Net cosine % (Table 1)
  - name: UTMOS
    value: 3.652
    system: CFLOW-VC
    testset: SAR accented sources (Table 1)
  - name: MOS
    value: 4.39
    system: CFLOW-VC
    testset: LibriTTS test-clean sources, 30 listeners (Table 2)
  - name: MOS
    value: 4.11
    system: CFLOW-VC
    testset: noisy LibriTTS test-clean sources, 30 listeners (Table 2)
  - name: MOS
    value: 3.74
    system: CFLOW-VC
    testset: SAR accented sources, 30 listeners (Table 2)
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/song26_interspeech.html"
related_concepts: [voice-conversion, gan-vocoder, self-supervised-speech, disentanglement, subjective-evaluation]
related_papers: ["2210.15418", "2106.06103", "2110.13900", "2403.03100", "2010.05646", "2206.08317", "2204.02152"]
field_significance:
  level: "low"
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
> **FeiBao Song** (Anhui University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/song26_interspeech.html) · Demo: ✓ · Code: ✗
>
> Adds a flow-based cycle training stage to FreeVC: the VITS normalizing flow is run backwards and forwards with a different target timbre so the model sees mismatched content-timbre pairs during training, trained with StarGANv2-VC-style adversarial and consistency losses.

## Problem

Non-parallel voice conversion models are usually trained by reconstructing an utterance from its own content and its own timbre, but at inference they must combine content from one speaker with timbre from another. The author argues that this train-test mismatch limits disentanglement. FreeVC, the end-to-end VITS-based baseline the paper builds on, never samples unseen content-timbre combinations during training. Earlier fixes either derive all factors from one latent (the FACodec of NaturalSpeech 3), rely on pitch features that are hard to separate from timbre, perturb pitch or rhythm (EAD-VC) at a cost to authenticity, or use GAN cycle training on mel-spectrograms (CycleGAN-VC, StarGAN-VC, StarGANv2-VC), which the author describes as unstable and prone to artifacts. Real inputs with noise, reverberation or accents are also outside the clean training distribution.

## Method

CFLOW-VC keeps the FreeVC structure. WavLM features of the source waveform go into the prior encoder, a pre-trained speaker encoder extracts a timbre embedding from a reference utterance, a posterior encoder maps linear spectrograms plus the timbre embedding to a Gaussian posterior, a normalizing flow links posterior and prior, and a HiFi-GAN decoder generates the waveform. Two components are added to this backbone. A Mel-Style encoder (from Meta-StyleSpeech) extracts style features that are concatenated with the WavLM features at the prior-encoder input. A speaker classifier behind a gradient reversal layer is applied to the prior-encoder output to push timbre out of the prior (§2, §2.1.1).

The cycle training strategy (CTS) exploits the flow's invertibility. The source prior z_p is mapped through the inverse flow conditioned on a second speaker's timbre g_t to give a converted posterior z_q1. This is mapped back to a prior with the forward flow and g_t, then inverted again with the source timbre g_s to give z_q2 (§2.1.2, Fig 1(b)). The losses are:

- a StarGANv2-VC star discriminator (shared layers plus per-speaker real/fake heads) applied in the latent space, scoring z_q as real for the source speaker and z_q1 as fake for the target speaker;
- a bidirectional KL loss between prior and posterior through the forward and inverse flow, following NaturalSpeech and HierSpeech++;
- a cycle KL loss between z_p and z_q2;
- the HiFi-GAN adversarial and feature-matching losses, applied to waveforms decoded from z_q2 so that the cycled latent can still reconstruct the source.

The author maps these terms onto StarGANv2-VC's cycle-consistency, norm-consistency and adversarial losses. Because the discriminator works on Gaussian latents (obtained with the reparameterization trick) rather than mel-spectrograms, the author argues that its task is easier (§1, §2.1.2).

![System diagram depicting (a) train-test procedure and (b) CTS-flow. x_src is the source input that contains content and style information, x_ref is the reference input that contains the timbre information, and x_rec represents the converted audio.](assets/interspeech-2026-0048/figure-3.png)

For robustness, WavAugment adds noise from the OpenSLR RIR collection and then random reverberation. Five augmented copies are made of each training clip and mixed with the originals (§2.2, §3.1). Training uses VCTK (109 speakers, 16 kHz). The backbone is pre-trained for 500k steps on four RTX 4090 GPUs with batch size 64 and FreeVC hyperparameters. CTS then runs for 200k steps from that initialization, with the posterior encoder and decoder frozen (§3, §3.1). Model size is not reported.

## Key Results

Evaluation converts LibriTTS test-clean speech from 3 male and 3 female source speakers to 5 male and 5 female VCTK target speakers. The VCTK targets come from the training corpus, so this is seen-speaker conversion, not zero-shot. Two harder source sets are added: test-clean with added noise and reverberation, and accented speech from the Speech Accent Archive (SAR). The number of converted samples is not reported. The objective metrics are WER from Paraformer-en, speaker similarity as ERes2Net cosine similarity in %, and UTMOS. The subjective metric is a single MOS from 30 listeners that combines intelligibility, prosody and sound quality (§3.2). The baselines DiffVC, Diff-HierVC, StarGANv2-VC and FreeVC were trained on VCTK from their public repositories (§3.2).

**Objective (Table 1, WER% / SIM% / UTMOS):**

| System | Clean | Noise | Accent |
|---|---|---|---|
| DiffVC | 23.29 / 68.86 / 3.591 | 84.89 / 60.81 / 3.178 | 80.19 / 67.48 / 3.059 |
| Diff-HierVC | 4.06 / 47.08 / 3.482 | 34.17 / 43.86 / 3.059 | 24.53 / 50.40 / 2.719 |
| StarGANv2-VC | 8.75 / 59.77 / 3.212 | 25.92 / 58.03 / 2.553 | 30.11 / 61.12 / 2.229 |
| FreeVC | 4.61 / 65.51 / 3.712 | 25.04 / 66.87 / 3.143 | 20.72 / 72.82 / 3.127 |
| CFLOW-VC | 4.96 / 73.50 / 3.948 | 12.09 / 73.89 / 3.911 | 18.85 / 77.68 / 3.652 |
| w/o CTS | 14.41 / 70.11 / 3.419 | 25.17 / 71.78 / 3.462 | 36.27 / 76.12 / 3.014 |
| w/o data augmentation | 4.25 / 70.52 / 3.776 | 25.41 / 70.01 / 3.203 | 19.08 / 76.33 / 3.303 |
| w/o style encoder | 4.57 / 69.64 / 3.863 | 11.86 / 70.82 / 3.882 | 18.54 / 75.21 / 3.587 |

- On clean sources, CFLOW-VC has the highest SIM (73.50) and UTMOS (3.948) of all eight rows. Its WER (4.96) is higher than Diff-HierVC (4.06), FreeVC (4.61), the variant without data augmentation (4.25) and the variant without the style encoder (4.57).
- On noisy sources, CFLOW-VC has the lowest WER of the five compared systems (12.09 against FreeVC's 25.04) and the highest SIM (73.89) and UTMOS (3.911) of all rows. The variant without the style encoder has a slightly lower WER (11.86).
- On accented sources, CFLOW-VC has the lowest WER among the compared systems (18.85 against FreeVC's 20.72) and the highest SIM (77.68) and UTMOS (3.652) of all rows. Again the variant without the style encoder has a slightly lower WER (18.54).

**Subjective (Table 2, MOS ± 95% CI):** CFLOW-VC scores 4.39 ± 0.11 (Clean), 4.11 ± 0.10 (Noise) and 3.74 ± 0.09 (Accent), against FreeVC's 4.19 ± 0.10, 3.54 ± 0.09 and 2.91 ± 0.07. Diff-HierVC scores 3.78 / 3.04 / 2.13, DiffVC 3.31 / 2.89 / 2.17 and StarGANv2-VC 3.09 / 1.92 / 1.75. CFLOW-VC has the highest MOS in every condition. The text calls the gain statistically significant, but no significance test is reported, and on clean sources the CFLOW-VC and FreeVC intervals overlap (4.28 to 4.50 against 4.09 to 4.29) (§4.2).

**Ablations (Table 1):** Removing CTS is the largest regression: WER rises to 14.41 / 25.17 / 36.27 and UTMOS falls in every condition. The author says this variant (FreeVC plus the style encoder and augmentation) is worse than FreeVC. That holds for WER in all three conditions and for UTMOS on Clean (3.419 vs 3.712) and Accent (3.014 vs 3.127). It does not hold for SIM, which is higher than FreeVC in every condition (for example 70.11 vs 65.51 on Clean), or for Noise UTMOS (3.462 vs 3.143). Removing data augmentation mainly hurts noisy inputs (WER 25.41 vs 12.09, UTMOS 3.203 vs 3.911). Removing the style encoder lowers SIM and UTMOS everywhere while slightly lowering WER (§4.3).

The architectural explanations for the gains (better modelling of the speech distribution, style-timbre disentanglement) are the author's interpretations and are not tested separately.

## Novelty Assessment

The new element is the training objective. CTS applies StarGAN-style cycle and adversarial training to the latent space of a VITS normalizing flow rather than to spectrograms, with the star discriminator judging posterior latents and KL terms replacing spectrogram cycle losses. Each building block is borrowed: the FreeVC backbone, the StarGANv2-VC discriminator and loss roles, bidirectional KL from NaturalSpeech and HierSpeech++, the Mel-Style encoder from Meta-StyleSpeech, gradient reversal, and WavAugment. The architectural change to FreeVC is small (an added style encoder and GRL classifier). The contribution is a new training procedure on an existing architecture, supported by an ablation showing that removing it causes the largest regression.

## Field Significance

low — The paper shows that cycling a VITS-style flow through a different speaker's timbre during training, with a latent-space star discriminator, can improve speaker similarity and robustness to noisy and accented inputs in a FreeVC-type converter. The evidence is limited: one seen-speaker VCTK setup, a small source set, clean-speech WER that does not beat the strongest baselines, and a significance claim with no reported test.

## Claims

- **supports:** Exposing a voice conversion model to mismatched content-timbre pairs during training, rather than only reconstructing utterances from their own timbre, improves conversion quality and robustness.
  > *Evidence:* Removing the flow-based cycle training stage from CFLOW-VC raises WER from 4.96 / 12.09 / 18.85 to 14.41 / 25.17 / 36.27 on clean, noisy and accented sources and lowers UTMOS and SIM in every condition. *(§4.3, Table 1)*
- **supports:** Training a voice conversion model on noise- and reverberation-augmented data improves robustness to degraded source speech, with little effect on clean inputs.
  > *Evidence:* Without augmentation, noisy-source WER rises from 12.09 to 25.41 and UTMOS falls from 3.911 to 3.203, while clean WER is slightly lower (4.25 vs 4.96). *(§4.3, Table 1)*
- **complicates:** Gains in speaker similarity and perceived quality in voice conversion can come with no gain, or a small loss, in content preservation as measured by ASR WER.
  > *Evidence:* On clean sources CFLOW-VC has the highest SIM (73.50) and UTMOS (3.948) but a higher WER (4.96) than Diff-HierVC (4.06) and FreeVC (4.61). Removing the style encoder lowers SIM and UTMOS but also lowers WER in all three conditions. *(§4.1, §4.3, Table 1)*
- **complicates:** Adding a style encoder to an SSL-feature voice conversion backbone without a mechanism that exposes mismatched speaker pairs does not reliably help, and it can trade intelligibility for speaker similarity.
  > *Evidence:* The variant without CTS (FreeVC plus style encoder and augmentation) has higher SIM than FreeVC in every condition but higher WER everywhere (14.41 vs 4.61 on clean) and lower UTMOS on clean and accented sources. *(§4.3, Table 1)*

## Limitations and Open Questions

> [!warning]
> The evaluation covers only seen-speaker conversion: the 10 target speakers come from the VCTK training corpus, the sources are 6 LibriTTS speakers, and the number of converted utterances is not reported. The paper calls the MOS gain statistically significant but reports no test, and on clean sources the 95% intervals of CFLOW-VC and FreeVC overlap.

- No zero-shot or cross-dataset target-speaker evaluation is reported, so it is unknown whether the claimed disentanglement extends to unseen voices.
- Baselines were trained from their public repositories with each repository's own settings. They did not get the augmented data that CFLOW-VC uses, so the Noise and Accent comparisons partly reflect training data, not only the method. Without augmentation, CFLOW-VC's noisy-source WER (25.41) is no better than FreeVC's (25.04), so augmentation accounts for most of the WER gain on noisy inputs.
- The disentanglement framing is not measured directly. There is no ablation of the gradient-reversal speaker classifier and no probing of timbre leakage in the prior.
- The single MOS mixes intelligibility, prosody and sound quality, and there is no SMOS similarity test.
- Code is not released (audio samples are at https://bigdan12.github.io/CFLOW_VC_demo/), model size and inference cost are not reported, and the extensions to singing voice conversion and larger datasets are left as future work.

## Wiki Connections

- [[voice-conversion|Voice Conversion]] — a non-parallel many-to-many VC method that targets the train-test content-timbre mismatch with flow-based cycle training.
- [[gan-vocoder|GAN Vocoder]] — the VITS-style HiFi-GAN decoder is trained with adversarial and feature-matching losses, here also applied to waveforms decoded from the cycled latent.
- [[self-supervised-speech|Self-Supervised Speech]] — WavLM features are the content input to the prior encoder.
- [[disentanglement|Disentanglement]] — combines a gradient-reversal speaker classifier on the prior with cycle training framed as content-timbre separation; only the cycle stage is ablated.
- [[subjective-evaluation|Subjective Evaluation]] — reports a 30-listener MOS with 95% confidence intervals on clean, noisy and accented sources.
- [[2210.15418|FreeVC]] — the direct backbone and main baseline; CFLOW-VC adds a style encoder, a GRL classifier, augmentation and the cycle training stage.
- [[2106.06103|VITS]] — supplies the conditional VAE, normalizing flow and adversarial end-to-end framework whose invertible flow makes the cycle possible.
- [[2110.13900|WavLM]] — the self-supervised model that provides content features.
- [[2010.05646|HiFi-GAN]] — its adversarial and feature-matching losses are reused for the decoder, including on the cycle reconstruction.
- [[2403.03100|NaturalSpeech 3]] — its FACodec factorization is cited as prior disentanglement work that derives all factors from one latent.
- [[2206.08317|Paraformer]] — the ASR model (Paraformer-en) used for WER.
- [[2204.02152|UTMOS]] — the automatic quality predictor used as a MOS surrogate.
