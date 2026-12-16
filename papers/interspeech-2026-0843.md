---
id: "interspeech-2026-0843"
title: "SCNet: Enhancing GAN-based Speech Generation with Subband Condition Network and Magnitude-aware Phase Loss"
authors: ["Nan Xu", "Mingxue Yang"]
organization: "Tencent / University of Electronic Science and Technology of China"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
preprint_date: "2026-09-09"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS]
architecture: [GAN]
conditioning: []
training: [supervised]
model_size: "15.86M params"
codec_used: "none"
datasets_train: ["LibriTTS train-clean-100 (24 kHz)", "LibriTTS train-960 (large-scale comparison, Table 3)"]
datasets_eval: ["LibriTTS train-clean-100 held-out 500 utterances (in-domain)", "VCTK 500 utterances (out-of-domain)", "LibriTTS dev-clean and dev-other", "LibriTTS dev 50 utterances via CosyVoice (TTS MOS)"]
metrics:
  - name: PESQ
    value: 4.02
    system: SCNet
    testset: LibriTTS held-out (in-domain)
  - name: PESQ
    value: 3.78
    system: SCNet
    testset: VCTK (out-of-domain)
  - name: F0-RMSE
    value: 20.11
    system: SCNet
    testset: LibriTTS held-out (in-domain)
  - name: F0-RMSE
    value: 24.75
    system: SCNet
    testset: VCTK (out-of-domain)
  - name: MOS
    value: 4.21
    system: SCNet
    testset: LibriTTS held-out (in-domain)
  - name: MOS
    value: 4.14
    system: SCNet
    testset: VCTK (out-of-domain)
  - name: MOS
    value: 4.11
    system: BigVGAN (retrained, same data)
    testset: LibriTTS held-out (in-domain)
  - name: PESQ
    value: 4.007
    system: SCNet (LibriTTS train-960, 2M steps)
    testset: LibriTTS dev-clean and dev-other
  - name: PESQ
    value: 4.027
    system: BigVGAN (reported by BigVGAN paper, 1M steps)
    testset: LibriTTS dev-clean and dev-other
  - name: MOS
    value: 4.09
    system: CosyVoice + SCNet
    testset: LibriTTS dev 50 utterances
code_available: true
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/xu26e_interspeech.html"
url_preprint: "https://arxiv.org/abs/2609.10025"
related_concepts: [gan-vocoder, subjective-evaluation]
related_papers: ["2206.04658", "2306.00814", "2010.05646", "2407.05407", "2512.03486", "1904.02882", "cstr-vctk-2019", "icassp-2001-pesq", "2025.findings-acl.101", "1905.09263", "2025.acl-long.65", "2025.acl-long.313", "2025.acl-long.87", "2025.acl-long.790"]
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
> **Nan Xu et al.** (Tencent / University of Electronic Science and Technology of China) · [→ Paper](https://www.isca-archive.org/interspeech_2026/xu26e_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2609.10025) · Demo: ✗ · Code: ✓
>
> SCNet adds a lightweight subband condition network to an iSTFT-based GAN vocoder, so that a predicted low-frequency (0 to 3 kHz) waveform is re-analysed into spectral priors and injected into the generator's upsampling layers, and pairs it with a phase loss that weights wrapped phase errors by the target magnitude.

## Problem

Mel-spectrogram GAN vocoders, whether they generate the waveform directly (HiFi-GAN, BigVGAN) or predict magnitude and phase for an inverse STFT (iSTFTNet, Vocos), learn the spectral detail as a black box with no intermediate guidance. The authors argue this loses fine-grained spectral information and makes the feature-matching loss unstable or even rising during training. Earlier attempts to supply a prior through a neural source-filter excitation depend on F0 trackers that make voicing and octave errors. Separately, phase losses used for vocoders treat every time-frequency bin equally, although a small phase error in a high-energy bin matters more perceptually than the same error in a quiet bin.

## Method

The backbone is iSTFTNet with Leaky ReLU replaced by Snake activations: a mel-spectrogram (80 bins, 24 kHz audio) passes through two transposed-convolution upsamplers (factors 8 and 8, output channels 256 and 128), each followed by a multi-receptive-field fusion (MRF) block configured as in BigVGAN, and a final convolution predicts magnitude and phase for an inverse STFT with frame length 16 and hop 4.

The condition network (CondNet) reads the same mel-spectrogram with four ConvNeXtV2 blocks (intermediate dimension 768) and predicts the magnitude (as an exponential) and phase (as cosine and sine) of a low-frequency subband, which an inverse STFT with hop 64 turns into a 6 kHz subband waveform. That waveform is re-analysed by two STFTs with hops 4 and 1 so that its frequency representations align with the time resolution of the two backbone upsampling stages; each passes through a small coupling block (a strided convolution plus two dilated convolutions with Snake activations) and is added to the corresponding upsampler output. Both branches are trained jointly, and the subband branch receives its own mel loss (20 mel bins) and phase loss. SCNet has 15.86M parameters (Table 5).

![Figure 2: The overall architecture of the proposed SCNet. In the subfigure (a), the CondNet architecture is shown in the left and ConvNeXtV2 blocks are used to predict the magnitude and phase in a low frequency subband and further generate the subband waveform. Then, two coupling blocks that take the corresponding STFT output as input are utilized for condition integrations. Notably, MRF denotes the Multi-Receptive Field Fusion module. In the subfigure (b), the coupling block is shown. Other than the first convolution layer, the network configurations are the same for different coupling blocks.](assets/interspeech-2026-0843/figure-3.png)

The phase loss takes the wrapped phase error (the smaller of the absolute difference and 2π minus it), scores it as sin²(Δθ/2), which is even and periodic and so immune to wrapping, and multiplies it by the target magnitude M of each bin so that high-energy bins dominate. Training follows BigVGAN's recipe otherwise: MPD and MRD discriminators, least-squares adversarial loss and feature-matching loss on the backbone only, and mel plus phase reconstruction losses on both branches (weights 45 and 45). Models are trained for 1M steps on LibriTTS train-clean-100 on one A100 GPU; ablations use 0.5M steps.

## Key Results

On the small-data setting (LibriTTS train-clean-100, all baselines retrained by the authors with the same configuration, iSTFTNet from an unofficial implementation), SCNet has the best value in every column of Table 2 for both the in-domain LibriTTS test set (500 held-out utterances) and the out-of-domain VCTK set: PESQ 4.02 / 3.78 against BigVGAN's 3.74 / 3.66, M-STFT 0.740 / 0.839 against 0.796 / 0.881, F0-RMSE 20.11 / 24.75 against 27.26 / 30.31 for HiFTNet and 27.70 / 30.49 for Vocos, and MOS 4.21 ± 0.09 / 4.14 ± 0.10 against BigVGAN's 4.11 ± 0.10 / 4.07 ± 0.11 (ground truth 4.59 / 4.51; 20 raters). The MOS confidence intervals of SCNet and BigVGAN overlap, and no significance test is reported.

At larger scale (LibriTTS train-960, dev-clean and dev-other, Table 3), the comparison is less favourable and mixes protocols: the BigVGAN numbers other than pitch are copied from the BigVGAN paper at 1M steps, its pitch value comes from the official 5M-step checkpoint, and SCNet's strongest row is at 2M steps. At 1M steps SCNet (15.86M) beats BigVGAN-base (14.01M) on PESQ (3.881 vs 3.519), M-STFT, periodicity and V/UV F1 but has a worse pitch error (26.031 vs 24.432), and trails the 112.4M BigVGAN (PESQ 4.027). At 2M steps SCNet reaches PESQ 4.007 and M-STFT 0.807, still slightly below BigVGAN's 4.027 and 0.7997, while its periodicity (0.095 vs 0.1018), V/UV F1 (0.9604 vs 0.9598) and pitch (25.533 vs 25.651) are slightly better: competitive with a model about seven times larger, not better.

As the vocoder for CosyVoice acoustic features (50 LibriTTS dev utterances, 20 raters, Table 4), SCNet scores MOS 4.09 ± 0.10, ahead of BigVGAN 4.01 ± 0.08, Vocos 3.91, HiFTNet 3.88, iSTFTNet 3.76 and HiFi-GAN 3.70, again with overlapping intervals against BigVGAN.

On a V100 (Table 5), SCNet synthesises at 145.67x real time: about 3.5 times BigVGAN (41.48) by the table, although the text says about 4 times, and faster than HiFi-GAN (112.81) and HiFTNet (89.50), but slower than iSTFTNet (184.65) and about four times slower than Vocos (609.01). It trains 1M steps in 3.6 days with 15GB memory, against 11.1 days and 72GB for BigVGAN and 2.6 days and 13GB for Vocos.

Ablations at 0.5M steps (Tables 6 to 9) attribute most of the gain to CondNet: removing it drops out-of-domain PESQ from 3.67 to 3.06 and raises out-of-domain pitch error from 27.28 to 40.06. Predicting a full-band rather than subband condition (out-of-domain PESQ 3.54) or injecting the time-domain subband waveform without the STFT re-analysis (3.56) hurts less. Dropping the phase loss, dropping its magnitude weight, or substituting the APNet2 phase loss all land at similar out-of-domain PESQ (3.49, 3.49, 3.51), so the unweighted sin² loss gives no gain over no phase loss at all. Phase-loss weights from 25 to 90 give similar results; weight 60 is marginally better than the chosen 45 on some columns (in-domain PESQ 3.91 vs 3.90, out-of-domain pitch 26.78 vs 27.28). Freezing a CondNet pre-trained for 1M rather than 0.3M steps raises out-of-domain PESQ from 3.34 to 3.69, indicating that subband quality propagates to the output. Figure 5 shows the feature-matching loss decreasing during training only when CondNet is present. All results are single runs without variance estimates.

## Novelty Assessment

The contribution is architectural: an explicit, jointly trained low-band spectral prior injected into an iSTFT GAN generator, plus a magnitude weighting on an anti-wrapping phase loss. Both pieces are modest variations on established ideas (source-filter or harmonic priors in HiFTNet and SiFi-GAN, anti-wrapping phase losses in APNet and APNet2), but replacing an F0-dependent excitation with a learned subband waveform and re-analysing it at the backbone's resolutions is a distinct design, and the ablations isolate each component. The headline gains come from a small-data regime where BigVGAN is known to underperform, so the strong Table 2 margins partly reflect the setting; at 960 hours the method only matches BigVGAN under a mixed comparison. The finding that magnitude weighting is what makes the phase loss useful is the more transferable result.

## Field Significance

Moderate — SCNet provides consistent evidence, over retrained baselines on matched data and on both in-domain and unseen-speaker test sets, that a learned low-frequency spectral prior improves pitch accuracy and spectral fidelity in a light iSTFT GAN vocoder, with released code. The small training set, single runs, overlapping MOS intervals and the mixed-protocol large-data comparison keep it a solid incremental advance rather than a change in how vocoders are built.

## Claims

- **supports:** Supplying a GAN vocoder's generator with an explicitly predicted intermediate spectral prior improves pitch accuracy and spectral fidelity compared with learning the full waveform end to end.
  > *Evidence:* Removing the subband condition network drops out-of-domain PESQ from 3.67 to 3.06 and raises out-of-domain pitch error from 27.28 to 40.06, and the full model beats retrained HiFi-GAN, iSTFTNet, HiFTNet, Vocos and BigVGAN on every objective and MOS column on LibriTTS and VCTK. *(§4.4.1, Table 2; §4.4.5, Table 6)*
- **refines:** A conditioning prior for vocoders is more effective when restricted to the low-frequency band and aligned to the generator's frequency-domain representation than when it covers the full band or is injected in the time domain.
  > *Evidence:* A full-band condition (which needs a hop of 256) lowers out-of-domain PESQ to 3.54 and raises pitch error to 30.11, and injecting the time-domain subband waveform without STFT re-analysis lowers out-of-domain PESQ to 3.56, against 3.67 for the subband, STFT-aligned design; a better-trained frozen subband network (1M vs 0.3M steps) also lifts out-of-domain PESQ from 3.34 to 3.69. *(§4.4.5, Tables 6 and 9)*
- **refines:** Anti-wrapping phase losses improve vocoder output only when phase errors are weighted by spectral magnitude; an unweighted periodic phase loss gives no measurable benefit.
  > *Evidence:* Dropping the magnitude weight gives the same out-of-domain PESQ (3.49) as removing the phase loss entirely, the APNet2 phase loss reaches 3.51, and the magnitude-weighted loss reaches 3.67; without the weight the phase loss does not converge in training curves. *(§4.4.5, Table 7, Figure 6)*
- **complicates:** Vocoder gains measured on small training sets may shrink at scale, because large-capacity vocoders underperform specifically in the low-data regime.
  > *Evidence:* SCNet clearly beats a retrained BigVGAN on train-clean-100 (in-domain PESQ 4.02 vs 3.74), but on LibriTTS train-960 it needs 2M steps to approach BigVGAN's 1M-step reported numbers and stays slightly below on PESQ (4.007 vs 4.027) and M-STFT (0.807 vs 0.7997). *(§4.4.1, Tables 2 and 3)*

## Limitations and Open Questions

The large-data comparison in Table 3 is not like-for-like: BigVGAN's objective scores are taken from its paper at 1M steps, its pitch score from a 5M-step checkpoint, and SCNet's best row is at 2M steps, so the claim of parity with BigVGAN at scale rests on mixed protocols. The main results use only 100 hours of English read speech, where BigVGAN is known to be weak, and all numbers come from single training runs; MOS intervals overlap between SCNet and BigVGAN in Tables 2 and 4 and no significance tests are given. The TTS evaluation uses one acoustic model (CosyVoice) and 50 utterances. The paper's text overstates the speed ratio over BigVGAN (about 4 times claimed, 3.5 times in Table 5), and SCNet is slower than both iSTFTNet and Vocos, as the authors acknowledge. Universality across singing, music and general audio is untested, as the authors state, and whether the low-band prior helps at higher sampling rates or with wider subbands is not explored.

## Wiki Connections

- [[gan-vocoder|GAN Vocoder]] — Proposes an iSTFT-based GAN vocoder with a jointly trained subband spectral prior and a magnitude-weighted anti-wrapping phase loss.
- [[subjective-evaluation|Subjective Evaluation]] — Reports 20-rater MOS for resynthesis on in-domain and unseen-speaker sets and for vocoding CosyVoice outputs, with overlapping intervals against the strongest baseline.
- [[2206.04658|BigVGAN]] — Main baseline and source of the discriminators, MRF configuration and training losses; retrained on small data and compared against its reported large-data numbers.
- [[2306.00814|Vocos]] — iSTFT-based baseline that SCNet beats on quality but trails on synthesis speed by about four times.
- [[2010.05646|HiFi-GAN]] — Direct-waveform baseline whose MRF module the backbone keeps and whose feature-matching loss behaviour motivates the condition network.
- [[2407.05407|CosyVoice]] — Supplies the acoustic features for the TTS listening test in which SCNet serves as the vocoder.
- [[2512.03486|Universal Harmonic Discriminator]] — Earlier GAN-vocoder work by the same first author on improving GAN-based vocoder quality.
- [[1904.02882|LibriTTS]] — Training corpus (train-clean-100 and train-960) and source of the in-domain and dev test sets.
- [[cstr-vctk-2019|CSTR VCTK Corpus]] — Source of the 500-utterance out-of-domain test set with unseen speakers.
- [[icassp-2001-pesq|PESQ]] — Primary objective quality metric, used in its 16 kHz wide-band version.
