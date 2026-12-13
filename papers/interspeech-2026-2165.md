---
id: "interspeech-2026-2165"
title: "AudioNoisePrints: Model-free audio watermarking using spatial correlation in flow matching TTS"
authors: ["Timothy Tin-Long Tse", "Jian Zhu", "Aidan Pine", "Mengzhe Geng"]
organization: "National Research Council Canada / University of British Columbia"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [flow-matching, diffusion]
conditioning: [text-conditioned, speaker-conditioned, prompt-conditioned]
training: [supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["LibriTTS (synthetic detector training data)", "short-text-labeled-emotion-classification (text prompts for synthetic detector data)"]
datasets_eval: ["LibriTTS", "LJSpeech"]
metrics:
  - name: Accuracy
    value: 0.988
    system: "AudioNoisePrints, cosine similarity, threshold τp = 1.00"
    testset: "F5-TTS outputs (Table 1)"
  - name: Accuracy
    value: 0.986
    system: "AudioNoisePrints, dot product, threshold τp = 1.00"
    testset: "F5-TTS outputs (Table 1)"
  - name: Accuracy
    value: 0.497
    system: "AudioNoisePrints, L1 distance, threshold τp = 1.00"
    testset: "F5-TTS outputs (Table 1)"
  - name: Accuracy
    value: 0.987
    system: "AudioNoisePrints, cosine similarity"
    testset: "F5-TTS outputs, AAC compression (Table 2)"
  - name: Accuracy
    value: 0.9947
    system: "AudioNoisePrints, Detector"
    testset: "F5-TTS outputs, AAC compression (Table 2)"
  - name: Accuracy
    value: 1.0
    system: "AudioSeal (baseline)"
    testset: "F5-TTS outputs, AAC compression (Table 2)"
  - name: Accuracy
    value: 0.504
    system: "AudioNoisePrints, cosine similarity"
    testset: "F5-TTS outputs, echo (Table 2)"
  - name: Accuracy
    value: 0.499
    system: "AudioNoisePrints, Detector"
    testset: "F5-TTS outputs, echo (Table 2)"
  - name: Accuracy
    value: 1.0
    system: "AudioSeal (baseline)"
    testset: "F5-TTS outputs, echo (Table 2)"
  - name: MOS
    value: "not reported"
    system: proposed
    testset: "not reported"
code_available: false
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/tse26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2608.22186"
related_concepts: [flow-matching, diffusion-tts]
related_papers: ["2025.acl-long.313", "2309.03199", "2406.18009", "2025.naacl-long.110", "2507.03887", "2306.00814", "1904.02882", "keithito-ljspeech-2017"]
field_significance:
  level: "moderate"
  type: [engineering-integration, empirical-benchmark]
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
> **Timothy Tin-Long Tse et al.** (National Research Council Canada / University of British Columbia) · [→ Paper](https://www.isca-archive.org/interspeech_2026/tse26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2608.22186) · Demo: ✗ · Code: ✗
>
> Carries the image-domain NoisePrints idea over to speech: a flow-matching or diffusion TTS model is watermarked simply by generating from a secret initial Gaussian noise, and provenance is verified from the correlation between that noise and the generated mel-spectrogram, with no retraining of the TTS model and no post-processing of the audio.

## Problem

Audio watermarking for generated speech falls into two camps (§2.2). Post-hoc watermarkers such as AudioSeal alter the audio after generation, which adds compute and latency, trades audio quality against robustness, and, when the watermarker is open source, invites overwriting attacks. In-model watermarking embeds the mark during generation but usually requires retraining the generative model (the paper cites [[2507.03887|Traceable TTS]] as an example), which is costly and may affect quality. In images, NoisePrints showed that diffusion outputs correlate far more strongly with the noise they were generated from than with any other random noise, which makes the initial noise itself a watermark. Whether this property holds for flow-matching and diffusion speech synthesis models, which generate mel-spectrograms or waveforms rather than VAE image latents, had not been examined (§1).

## Method

AudioNoisePrints treats the initial noise of an iterative sampler as the secret key (§2.1, §3.1). The authors restrict the analysis to Euler ODE sampling, which is the only solver used in all experiments. A watermarked utterance is produced by running an unchanged pretrained model from a designated noise tensor instead of a freshly sampled one, so generation cost and the generation process are unchanged.

Two verification routes are described:

- **Model-free route (§3.1).** A distance d_org = f_dist(x_0, x_L) is computed directly between the designated noise and the generated mel-spectrogram (not in a latent space as in the image version). Instead of NoisePrints' fixed similarity threshold, the method computes an empirical p-value by comparing d_org with the distances between the same audio and N = 500 randomly generated noises; an utterance counts as watermarked when it clears a threshold τp. Cosine similarity, dot product, L1 and L2 are compared as f_dist (§4.2).
- **Detector route (§3.2, §3.3.3).** Because cropping and speed changes misalign the noise and the output (the authors note that the model-free route would otherwise need sliding windows and dynamic time warping), they train an external 4-layer Conv2D ResNet with binary cross-entropy to classify whether a mel-spectrogram was generated from the designated noise x̂_init or from random noise. Training data are synthesized from the TTS model in both conditions, with augmentations including MP3 and AAC compression. To survive cropping, x̂_init is a fixed 100-frame mel-space block tiled periodically to cover any utterance length. The detector adds training cost but leaves the TTS model untouched.

The watermarked systems are the official [[2025.acl-long.313|F5-TTS]] v1 Base checkpoint (a DiT flow-matching model with the [[2306.00814|Vocos]] vocoder) and the [[2309.03199|Matcha-TTS]] VCTK checkpoint (U-Net flow matching with speaker IDs) (§3.3.1). The DiffWave diffusion vocoder (LJSpeech checkpoint) is used only for the correlation analysis (§4.3). The detector is trained on synthetic speech generated from LibriTTS plus text prompts from a short-text emotion-classification dataset (§3.3.2). The baseline is AudioSeal's 16 kHz pretrained checkpoint, which was trained on 4.5k hours of VoxPopuli (§3.3.3). The detector's parameter count is not reported.

## Key Results

**Choice of distance (Table 1, F5-TTS).** As τp rises from 0.80 to 1.00, cosine-similarity accuracy rises from 0.905 to 0.988 and dot-product accuracy from 0.885 to 0.986. L1 (0.392 to 0.497) and L2 (0.405 to 0.497) stay at or below chance. Cosine similarity at τp = 1.00 is the highest cell in the table (0.988, against 0.986 for dot product), so later experiments use cosine similarity (§4.2). The paper does not report the size of the test set.

**Robustness against AudioSeal (Figure 2, Table 2).** The values below are approximate readings from the Figure 2 plots unless a table is cited.
- Under white noise at 10 dB SNR on F5-TTS, cosine similarity and the Detector both read about 0.94, against about 0.61 for AudioSeal. Under pink noise at 10 dB, cosine similarity reads about 0.98 and AudioSeal about 0.74.
- With a high-pass cut-off of 2000 Hz or above, AudioSeal falls to about 0.5. Cosine similarity stays at about 0.94 at 2000 Hz and decreases to about 0.87 at 4000 Hz.
- Under low-pass filtering, the Detector reads about 0.70 at a 500 Hz cut-off and about 0.93 at 1000 Hz. Cosine similarity reads about 0.55 to 0.72 and AudioSeal about 0.5 to 0.7.
- Under speed scaling from 0.9 to 1.1, cosine similarity stays near 1.0, while AudioSeal is near 0.5 at every factor other than 1.0. The authors state that AudioSeal fails with a 1% speed change (§4.1). Figure 2 plots only cosine similarity and AudioSeal for this condition.
- Under cropping to 1 s, cosine similarity reads about 0.92 and AudioSeal about 0.79.
- Under MP3 compression, AudioSeal stays at 1.0, the Detector reads about 0.997 and cosine similarity about 0.97 to 0.99.
- On Matcha-TTS, cosine similarity also beats AudioSeal under low-pass and high-pass filtering. Under noise at 10 dB, AudioSeal and cosine similarity are close, and the pink-noise curves lie above the white-noise curves.
- In Table 2, all three methods are near 1.0 under AAC compression (cosine similarity 0.987, Detector 0.9947, AudioSeal 1.0). Under echo, both AudioNoisePrints routes are at chance (cosine similarity 0.504, Detector 0.499), while AudioSeal holds 1.0. The authors attribute this to AudioSeal being trained with echo augmentation (§4.1).
- Without augmentation, AudioSeal reaches 1.0 and AudioNoisePrints peaks at about 0.97 to 0.98 (§4.1).

**Correlation beyond F5-TTS (Figure 3, §4.3).** For a single utterance from each of DiffWave, Matcha-TTS and F5-TTS, d_org lies far outside the distribution of random-noise distances. Approximate readings are about 0.027 against a spread of ±0.005 for DiffWave, about 1.0 against about 0 for Matcha-TTS, and about 0.063 against ±0.02 for F5-TTS. Over 500 generated utterances each for Matcha-TTS and DiffWave, the empirical p-value is 0.0 in every case.

No perceptual or intelligibility metric (MOS, WER, speaker similarity) is reported for watermarked versus unwatermarked output. The claim that quality is preserved rests on the construction argument that the model is unchanged and the initial noise is still a Gaussian sample. The comparison with AudioSeal is between a post-hoc and an in-generation scheme, which the authors themselves acknowledge may not be fair (§4.1).

## Novelty Assessment

The core verification rule (correlation between the initial noise and the output) comes from NoisePrints in the image domain. The paper's contributions are to carry it over to mel-spectrogram and waveform generators, to replace the fixed threshold with an empirical p-value against 500 random noises, and to add a trained CNN detector with periodic noise tiling to handle cropping. It also shows empirically that the noise-output correlation holds for two architecturally different flow-matching TTS models and a diffusion vocoder. None of these changes the generative model's structure or training. The contribution is an adaptation plus an empirical finding, not a new architecture.

## Field Significance

moderate — The paper demonstrates that provenance watermarking can be added to existing flow-matching and diffusion TTS models at generation time without retraining or post-processing, and that the noise-output correlation needed for this holds for F5-TTS, Matcha-TTS and DiffWave. This opens a training-free alternative to both post-hoc and retrained in-model watermarking for speech. The evidence is thin, however: one table of distances, one table and one figure of augmentations, no quality measurement, a complete failure under echo, and no attack aimed at the scheme itself.

## Claims

- **supports:** Outputs of flow-matching and diffusion speech generators correlate far more strongly with the initial noise they were sampled from than with other random noise, so the sampling noise can act as a verifiable watermark without modifying the model.
  > *Evidence:* For DiffWave, Matcha-TTS and F5-TTS, the cosine similarity between the generated output and its originating noise lies well outside the random-noise distribution. Across 500 utterances each for Matcha-TTS and DiffWave, the empirical p-value is 0.0 in every case. *(§4.3, Figure 3)*
- **refines:** Detecting a noise-derived watermark in mel-spectrograms depends on a scale-invariant similarity; magnitude-sensitive distances lose the signal.
  > *Evidence:* On F5-TTS, cosine similarity reaches 0.905 to 0.988 accuracy and dot product 0.885 to 0.986 across thresholds τp from 0.80 to 1.00, while L1 and L2 stay between 0.392 and 0.497, at or below chance. *(§4.2, Table 1)*
- **supports:** In-generation watermarking of iterative TTS models can be more robust to signal-processing attacks such as filtering, cropping and time-stretching than a post-hoc neural watermarker trained on far more data.
  > *Evidence:* Plot readings for F5-TTS show AudioSeal falling to about 0.5 accuracy at high-pass cut-offs of 2000 Hz or above and at any speed factor other than 1.0, while cosine-similarity detection stays at about 0.87 to 0.95 and near 1.0 respectively. AudioSeal was trained on 4.5k hours of VoxPopuli; the detector was trained only on LibriTTS-derived synthetic data. *(§4.1, Figure 2)*
- **complicates:** Robustness of noise-correlation watermarks depends on the attack, and reverberation-like distortions can erase them completely when they are not covered in training.
  > *Evidence:* Under echo, both the model-free cosine route (0.504) and the trained Detector (0.499) are at chance on F5-TTS, while AudioSeal, which was trained with echo augmentation, stays at 1.0. *(§4.1, Table 2)*
- **complicates:** Training-free watermarks that leave the generator unchanged preserve output quality by construction, but this needs perceptual verification, and the scheme cannot reach the clean-condition accuracy of post-hoc watermarking.
  > *Evidence:* No MOS, WER or speaker-similarity comparison between watermarked and unwatermarked audio is reported. In the clean condition, AudioSeal reaches 1.0 while AudioNoisePrints peaks at about 0.97 to 0.98. *(§4.1, Table 1)*

## Limitations and Open Questions

> [!warning] The scheme is not tested against any attack aimed at it, and echo already defeats it
> Echo drives both detection routes to chance (Table 2). Beyond standard augmentations, no adaptive or removal attack is evaluated. Examples would be re-synthesis through a vocoder or codec, regeneration with fresh noise, or an attacker who learns the tiled 100-frame noise block. This leaves the security of the watermark open.

- **No quality measurement.** The claims of "no quality degradation" and that the quality-versus-robustness trade-off is avoided are argued from construction, not measured with any listening test or objective metric.
- **Key management.** Verification needs the designated noise. The Detector route uses a single tiled noise block per trained detector, and the paper does not discuss how keys are stored, rotated or scoped per user or per utterance. Because the model-free route compares against 500 random noises per utterance, verification cost is not zero, even though generation cost is.
- **Alignment under time changes.** §3.2 says cropping and speed changes would need sliding windows and dynamic time warping for the model-free route. Yet Figure 2 reports the cosine-similarity route near 1.0 under speed scaling, and the paper does not describe the alignment procedure used for that condition.
- **Narrow evaluation.** Robustness is reported mainly for F5-TTS, with a smaller set of conditions for Matcha-TTS. The Detector is not shown for Matcha-TTS, and DiffWave appears only in the correlation analysis. Test-set sizes for Table 1, Table 2 and Figure 2 are not reported, and many numbers are only available as plot points.
- **Scope of applicability.** The method needs control over the sampler's initial noise and was tested only with Euler ODE sampling on open-source models. It does not apply to autoregressive codec TTS, and how other solvers or guidance settings affect the correlation is untested.
- **Detector specificity.** The detector is trained per TTS model and per designated noise, which partly offsets the "model-free" framing.

## Wiki Connections

- [[flow-matching|Flow Matching]] — The paper exploits the correlation between the initial noise and the output in flow-matching samplers (F5-TTS, Matcha-TTS) to watermark speech without retraining.
- [[diffusion-tts|Diffusion TTS]] — The paper shows that the same noise-output correlation holds for the DiffWave diffusion vocoder (p-value 0.0 over 500 utterances), which extends the watermarking argument to diffusion speech generators.
- [[2025.acl-long.313|F5-TTS]] — The main watermarked system: its official v1 Base checkpoint is used for all distance-function and AudioSeal robustness comparisons.
- [[2309.03199|Matcha-TTS]] — The second watermarked TTS model (VCTK checkpoint), used to show that the correlation holds across a different flow-matching architecture and training objective.
- [[2507.03887|Traceable TTS]] — Cited as an in-model watermarking approach that retrains the TTS model; AudioNoisePrints positions itself as avoiding that retraining.
- [[2306.00814|Vocos]] — The vocoder paired with F5-TTS in the watermarked pipeline.
- [[1904.02882|LibriTTS]] — The source data for generating the detector's synthetic training set.
- [[keithito-ljspeech-2017|LJ Speech]] — The dataset behind the DiffWave checkpoint used in the correlation analysis.
