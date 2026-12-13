---
id: "interspeech-2026-1596"
title: "MeanVoiceFlow2: Joint Optimization of Mean Flow and Content Encoder for Fast One-Step Zero-Shot Voice Conversion"
authors: ["Takuhiro Kaneko", "Hirokazu Kameoka", "Kou Tanaka", "Yuto Kondo"]
organization: "NTT"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [VC]
architecture: [flow-matching, GAN]
conditioning: [speaker-conditioned, zero-shot]
training: [distillation]
model_size: "not reported"
codec_used: "none"
datasets_train: ["VCTK", "LibriTTS"]
datasets_eval: ["VCTK (10 held-out speakers, 10 held-out sentences)", "LibriTTS (held-out speakers)"]
metrics:
  - name: MOS
    value: 3.93
    system: proposed (MVF2, nMOS, 95% CI ±0.10)
    testset: VCTK unseen-to-unseen
  - name: MOS
    value: 3.76
    system: MeanVoiceFlow (teacher, nMOS)
    testset: VCTK unseen-to-unseen
  - name: MOS
    value: 3.72
    system: FasterVoiceGrad (nMOS)
    testset: VCTK unseen-to-unseen
  - name: SMOS
    value: 2.70
    system: proposed (MVF2, 4-point sMOS, 95% CI ±0.11)
    testset: VCTK unseen-to-unseen
  - name: SMOS
    value: 2.74
    system: MeanVoiceFlow (teacher, 4-point sMOS)
    testset: VCTK unseen-to-unseen
  - name: UTMOS
    value: 4.05
    system: proposed (MVF2)
    testset: VCTK unseen-to-unseen
  - name: DNSMOS
    value: 3.81
    system: proposed (MVF2)
    testset: VCTK unseen-to-unseen
  - name: CER
    value: 1.2
    system: proposed (MVF2, Whisper-large-v3)
    testset: VCTK unseen-to-unseen
  - name: SPK-SIM
    value: 0.887
    system: proposed (MVF2, SECS with WavLM Base+)
    testset: VCTK unseen-to-unseen
  - name: UTMOS
    value: 4.05
    system: proposed (MVF2)
    testset: LibriTTS
  - name: CER
    value: 1.1
    system: proposed (MVF2, Whisper-large-v3)
    testset: LibriTTS
  - name: SPK-SIM
    value: 0.880
    system: proposed (MVF2, SECS with WavLM Base+)
    testset: LibriTTS
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/kaneko26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2609.40087"
related_concepts: [voice-conversion, flow-matching, subjective-evaluation]
related_papers: ["2602.18104", "interspeech-2025-1747", "interspeech-2025-1763", "2109.13821", "2509.08379", "interspeech-2025-1779", "2412.04724", "2210.02747", "2010.05646", "2206.04658", "2005.08100", "cstr-vctk-2019", "1904.02882", "2204.02152", "2010.15258", "2212.04356", "2110.13900"]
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
> **Takuhiro Kaneko et al.** (NTT) · [→ Paper](https://www.isca-archive.org/interspeech_2026/kaneko26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2609.40087) · Demo: ✓ · Code: ?
>
> Distills the one-step MeanVoiceFlow voice converter into a student that learns its own lightweight content encoder end to end. This removes the heavy pretrained content encoder that dominated inference cost and cuts the real-time factor by about 8.6x on VCTK.

## Problem

One-step diffusion and flow models have removed most of the sampling cost from zero-shot voice conversion. MeanVoiceFlow ([[2602.18104|MeanVoiceFlow]]) converts in a single mean-flow step and trains from scratch without a pretrained vocoder. It still extracts content embeddings with a fixed, pretrained Conformer-based bottleneck feature extractor. The authors report that this encoder takes about ten times as long as one flow step, so it becomes the main inference bottleneck (§1, §3). The speaker encoder runs only once per target and is not a bottleneck (§3, footnote 2). The closest prior work is FasterVoiceGrad ([[interspeech-2025-1747|FasterVoiceGrad]]). It also trains its own content encoder jointly with the converter, but it uses a diffusion formulation and needs a pretrained neural vocoder for stable adversarial training (§1).

## Method

MeanVoiceFlow2 (MVF2) keeps the MeanVoiceFlow formulation. A mel-spectrogram flow path runs from a partly noised source sample to the target. A U-Net predicts the average velocity over the interval, so conversion takes a single step: the output is the noised source minus the predicted average velocity (§2). The student replaces the fixed pretrained content encoder with a small trainable content encoder (three convolutional layers with 512 channels, GLUs, instance normalization and weight normalization). It trains this encoder jointly with a student average-velocity network. Both are initialized from the frozen teacher (§3, §4.1). Training has three parts:

- **Joint conversion distillation and real-data reconstruction (§3.1).** A distillation loss matches the student's conversion output to the teacher's, using the teacher's own content embeddings. A reconstruction loss asks the student to reproduce the real source mel when it is conditioned on the source speaker. Both losses use the adaptively weighted distance from Mean Flow. The reconstruction term ties the student to real data rather than only to the teacher's outputs.
- **Diffusion-GAN training with sample mixing (§3.2).** A least-squares GAN treats teacher conversions as "real" and student conversions as "fake". For reconstruction, real source mels are the "real" samples. Before the discriminator sees the "fake" sample, it is linearly mixed with the "real" one (logit-normal weight β). Both inputs then receive diffusion noise (weight γ). The discriminator reuses the teacher U-Net architecture without the time inputs and is conditioned on the speaker, the content and γ. The method needs no pretrained vocoder or waveform discriminator.
- **Teacher-guided conditioning augmentation, CondAug (§3.3).** The teacher generates a version of the source utterance with a shuffled speaker. The student content encoder then reads this utterance in place of the real source. The same distillation and reconstruction targets apply, which pushes the content encoder toward speaker-invariant representations.

![Figure 1: Overview of MeanVoiceFlow2. The student jointly learns a computationally efficient content encoder c ϕ and an average velocity network u ϕ through (a) conversion distillation and (b) real-data reconstruction. We further incorporate diffusion-GAN training with sample mixing using a discriminator D ψ to promote realism, and teacher-guided conditioning augmentation based on x aug θ to promote disentanglement.](assets/interspeech-2026-1596/figure-3.png)

The final student loss sums the conversion and reconstruction losses, their CondAug variants and the two adversarial terms, with λ_adv = 1 (§3.3). The model works on 80-bin log-mel spectrograms at 22.05 kHz, and HiFi-GAN V1 ([[2010.05646|HiFi-GAN]]) produces the waveforms. The teacher trains for 500 epochs and the student and discriminator for 250 epochs, with Adam and batch size 32 (§4.1). The paper does not report a parameter count. At inference, only the student content encoder and velocity network run, plus the pretrained speaker encoder, which runs once per target speaker.

## Key Results

The main experiments use VCTK ([[cstr-vctk-2019|VCTK]]) in an unseen-to-unseen zero-shot setup, with 10 speakers and 10 sentences held out. A second check uses LibriTTS ([[1904.02882|LibriTTS]]). Objective metrics are UTMOS, DNSMOS Pro (trained on BVCC), DNSMOS, CER with Whisper-large-v3 and speaker similarity (SECS) with WavLM Base+, computed over 8,100 speaker-sentence pairs (§4.1).

**Ablations (VCTK, no CondAug in Tables 1-2):**
- Both training signals are needed (Table 1). Conversion distillation alone gives CER 1.8 and DNSMOS Pro 2.94. Reconstruction alone gives CER 0.1 but SECS 0.641, which means the model mostly copies the source voice instead of converting it. The joint model reaches UTMOS 4.04, DNSMOS Pro 2.97, CER 1.5 and SECS 0.885.
- Adversarial training helps (Table 2). Compared with no GAN, the full diffusion-GAN with mixing improves DNSMOS Pro (2.79 to 2.97), DNSMOS (3.75 to 3.80), CER (2.2 to 1.5) and SECS (0.882 to 0.885), while UTMOS stays at 4.04. Diffusion noise alone mainly improves CER (1.9 to 1.5). Mixing alone mainly improves DNSMOS Pro (2.87 to 2.90) but lowers UTMOS (4.01 to 3.93). The full variant matches or beats the waveform-discriminator and VPFD alternatives on every metric. Both alternatives need a pretrained vocoder (DNSMOS Pro 2.89 and 2.90, CER 1.8 for both).
- CondAug improves every objective metric, by small amounts (Table 3): UTMOS 4.04 to 4.05, DNSMOS Pro 2.97 to 2.99, DNSMOS 3.80 to 3.81, CER 1.5 to 1.2, SECS 0.885 to 0.887. Aligning the student content features directly to the teacher's with an ℓ1 loss ("Direct Distill") makes CER worse (1.9) and lowers DNSMOS Pro (2.94).

**Comparison with prior systems (VCTK, Table 4).** The listening test had 12 online participants rating 90 speaker-sentence pairs per model, with over 1,500 ratings per test. The paper does not state whether participants were native English speakers.

| System | nMOS | sMOS (1-4) | UTMOS | DNSMOS Pro | DNSMOS | CER | SECS | RTF |
|---|---|---|---|---|---|---|---|---|
| Ground truth | 4.26 ± .09* | 3.64 ± .06* | 4.15 | 2.89 | 3.75 | 0.1 | 0.940 | n/a |
| DiffVC (30 steps) | 3.43 ± .11* | 2.24 ± .10* | 3.76 | 2.64 | 3.75 | 5.4 | 0.880 | 0.19 |
| MeanVoiceFlow (teacher) | 3.76 ± .09* | 2.74 ± .11 | 3.98 | 2.85 | 3.78 | 1.2 | 0.886 | 0.0072 |
| **MeanVoiceFlow2** | **3.93 ± .10** | 2.70 ± .11 | 4.05 | 2.99 | 3.81 | 1.2 | 0.887 | 0.00084 |
| FasterVoiceGrad | 3.72 ± .10* | 2.63 ± .10 | 4.03 | 2.79 | 3.82 | 1.2 | 0.890 | 0.00084 |

An asterisk marks a significant difference from MVF2 (Mann-Whitney U, p < 0.05). MVF2 has the highest nMOS among the converted systems, and its lead over MeanVoiceFlow, FasterVoiceGrad and DiffVC is significant. On speaker similarity, MVF2 scores slightly below its teacher on sMOS (2.70 vs 2.74) and slightly above FasterVoiceGrad (2.63). Neither difference is significant. MVF2 has the highest UTMOS and DNSMOS Pro among the converted systems. FasterVoiceGrad scores slightly higher on DNSMOS (3.82) and SECS (0.890). RTF (on an RTX 4090, covering the conversion flow and content encoder) falls from 0.0072 to 0.00084, about 8.6x (the paper rounds to "approximately 9x"). MVF2 and FasterVoiceGrad share the same RTF, so the speed gain is relative to the teacher, not relative to the earlier distilled diffusion system. The paper's advantage over FasterVoiceGrad is quality (nMOS, DNSMOS Pro) and training without a pretrained vocoder.

**LibriTTS (Table 5, objective only, MVF vs MVF2).** UTMOS rises from 3.93 to 4.05 and DNSMOS Pro from 3.01 to 3.10. DNSMOS (3.70 vs 3.71), CER (1.1 for both) and SECS (0.879 vs 0.880) stay about the same. RTF falls from 0.0089 to 0.0010, about 8.9x. The paper says the UTMOS and DNSMOS Pro gains are significant but does not name the test used for these objective scores (§4.4).

## Novelty Assessment

The contribution is a training recipe, and the inference architecture is mostly inherited. The U-Net velocity network, the mean-flow formulation and the mel plus HiFi-GAN pipeline all come from MeanVoiceFlow. The new content encoder is a small three-layer CNN. Joint optimization of the converter and content encoder was already done in FasterVoiceGrad. The new parts are three: moving that idea to mean flows, a GAN that needs no external modules (diffusion noise plus sample mixing between teacher and student outputs), and CondAug. CondAug uses teacher-generated speaker-swapped speech as content-encoder input instead of feature-level distillation. The ablations support each component, but most gains are small (CondAug changes SECS by 0.002 and CER by 0.3 points). The headline speedup comes from removing the pretrained content encoder rather than from any change to the flow model. The comparison set is limited to the authors' own one-step systems and DiffVC. The paper includes no recent large-scale zero-shot VC system.

## Field Significance

Moderate. The paper shows that, once flow sampling takes a single step, the remaining inference cost in zero-shot VC can lie in the feature extractors. It also shows that this cost can be distilled away while naturalness improves. The adversarial recipe, which needs no pretrained vocoder, gives a self-contained way to recover realism in a distilled one-step mel-domain converter.

## Claims

- **supports:** One-step flow-based voice converters can be distilled into a student with a lightweight jointly trained content encoder, which removes the pretrained content encoder as the inference bottleneck without loss of naturalness.
  > *Evidence:* The student with a three-layer convolutional content encoder reduces RTF from 0.0072 to 0.00084 on VCTK and from 0.0089 to 0.0010 on LibriTTS. On VCTK its nMOS (3.93 vs 3.76) is significantly higher than the teacher's, with equal CER (1.2). *(§4.3, Table 4; §4.4, Table 5)*
- **refines:** Teacher distillation alone does not give a distilled voice converter real-data fidelity, and reconstruction alone collapses into copying the source. Both signals are needed together.
  > *Evidence:* Conversion distillation alone gives CER 1.8 and DNSMOS Pro 2.94. Reconstruction alone gives CER 0.1 but SECS 0.641 (no actual conversion). The joint model reaches CER 1.5, DNSMOS Pro 2.97 and SECS 0.885. *(§4.2, Table 1)*
- **supports:** Adversarial training in the noised spectrogram domain can restore perceptual realism in a distilled one-step speech generator without a pretrained vocoder or waveform discriminator.
  > *Evidence:* Diffusion-GAN with teacher-student sample mixing improves DNSMOS Pro from 2.79 to 2.97 and CER from 2.2 to 1.5 over the non-adversarial student. It matches or beats a waveform discriminator and VPFD, both of which need a pretrained vocoder. *(§4.2, Table 2)*
- **refines:** Data augmentation that feeds the content encoder speaker-swapped speech regularizes the encoder better than aligning its features to a teacher encoder.
  > *Evidence:* CondAug lowers CER from 1.5 to 1.2 and raises SECS from 0.885 to 0.887. An explicit ℓ1 feature-alignment loss to the teacher content representation raises CER to 1.9 and lowers DNSMOS Pro to 2.94. *(§4.2, Table 3)*
- **complicates:** Naturalness gains from distilling a zero-shot voice converter do not carry over to perceived speaker similarity, which stays far below ground truth.
  > *Evidence:* MVF2 sMOS is 2.70 vs 2.74 for its teacher and 2.63 for FasterVoiceGrad, with no significant difference. All three sit well below ground truth at 3.64 on the four-point scale. *(§4.3, Table 4)*

## Limitations and Open Questions

- Every experiment is English-only (VCTK, LibriTTS) and uses a 22.05 kHz mel-spectrogram plus HiFi-GAN V1 pipeline. The paper does not test whether the recipe works with other representations or vocoders.
- The student needs a fully trained teacher with its heavy pretrained content encoder: 500 teacher epochs before 250 student epochs. Training cost therefore goes up even though inference cost goes down.
- Speaker similarity is the weak point for every VC system tested. MVF2 does not improve sMOS over its teacher, and FasterVoiceGrad has a slightly higher SECS.
- The listening test is small (12 participants, 90 pairs per system). The LibriTTS check reports objective metrics for the teacher and student only.
- The comparison includes only DiffVC, the authors' own MeanVoiceFlow and FasterVoiceGrad. The paper includes no comparison with recent flow-matching or large-scale zero-shot VC systems.
- CondAug is meant to improve content-speaker disentanglement. The evidence is indirect (CER and SECS changes), with no direct probe of speaker information in the content representation.
- The paper gives no model sizes or parameter counts and does not mention a code release. Audio samples are available (footnote 1).

## Wiki Connections

- [[voice-conversion|Voice Conversion]] — Proposes a one-step zero-shot VC system that removes the content-encoder bottleneck through joint distillation.
- [[flow-matching|Flow Matching]] — Builds on mean flows (average-velocity flow matching) for single-step mel-spectrogram conversion and distills a mean-flow teacher into a faster student.
- [[subjective-evaluation|Subjective Evaluation]] — Reports nMOS and four-point sMOS listening tests with 12 participants and Mann-Whitney U significance testing against prior VC systems.
- [[2602.18104|MeanVoiceFlow]] — The direct predecessor and teacher model: MVF2 keeps its formulation and architecture, distills it, and replaces its pretrained content encoder.
- [[interspeech-2025-1747|FasterVoiceGrad]] — The closest prior work, which also jointly trains converter and content encoder but uses diffusion and a pretrained vocoder. MVF2 matches its RTF and significantly beats its nMOS.
- [[interspeech-2025-1763|Vocoder-Projected Feature Discriminator]] — Serves as the vocoder-dependent adversarial alternative (VPFD) that the vocoder-free diffusion-GAN matches or exceeds in Table 2.
- [[2109.13821|DiffVC]] — Serves as the multi-step diffusion anchor baseline (30 iterations), which falls well behind on nMOS, CER and RTF.
- [[2010.05646|HiFi-GAN]] — Provides the HiFi-GAN V1 vocoder used to synthesize waveforms from the converted mel-spectrograms.
- [[cstr-vctk-2019|VCTK]] — Serves as the primary training and unseen-to-unseen evaluation dataset.
- [[1904.02882|LibriTTS]] — Serves as the second dataset for the teacher-versus-student robustness check.
- [[2204.02152|UTMOS]] — Serves as one of the three predicted-MOS metrics for perceptual quality.
