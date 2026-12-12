---
id: "interspeech-2026-0878"
title: "End-to-End Model Compression for Personalized Neural Speech Codecs"
authors: ["Inseon Jang", "Minje Kim", "Wootaek Lim", "Seungkwon Beack"]
organization: "Electronics and Telecommunications Research Institute / University of Illinois Urbana-Champaign"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [codec]
architecture: [GAN]
conditioning: []
training: [supervised]
model_size: "3.02M (PDAC-T) or 14.99M (PDAC-S) params per speaker-group specialist; 4 specialists stored, one run at inference; generic DAC-L baseline 74.18M"
codec_used: "DAC (Descript audio codec) RVQ, 16 kHz, re-trained in Small/Tiny configurations at 1 and 2 kbps"
datasets_train: ["LibriSpeech train-clean-100", "MUSAN (free-sound noise, noisy-condition training)"]
datasets_eval: ["LibriSpeech test-clean", "MUSAN (sound-bible noise, noisy-condition test)"]
metrics:
  - name: MUSHRA
    value: "approx. 46 (read from Figure 2; no values printed)"
    system: PDAC-T (3.02M), clean input
    testset: LibriSpeech test-clean, 8 speakers, 1 kbps
  - name: MUSHRA
    value: "approx. 29 (read from Figure 2; no values printed)"
    system: DAC-L (74.18M, generic baseline), clean input
    testset: LibriSpeech test-clean, 8 speakers, 1 kbps
  - name: MUSHRA
    value: "approx. 56 (read from Figure 2; no values printed)"
    system: PDAC-S (14.99M), clean input
    testset: LibriSpeech test-clean, 8 speakers, 1 kbps
  - name: MUSHRA
    value: "approx. 42 (read from Figure 2; no values printed)"
    system: DAC-L (74.18M, generic baseline), clean input
    testset: LibriSpeech test-clean, 8 speakers, 2 kbps
  - name: MUSHRA
    value: "approx. 66 (read from Figure 2; no values printed)"
    system: PDAC-S (14.99M), clean input
    testset: LibriSpeech test-clean, 8 speakers, 2 kbps
  - name: PESQ
    value: "not reported (plotted only in Figure 4)"
    system: PDAC-S, correct vs. misclassified speaker group
    testset: LibriSpeech test-clean
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/jang26_interspeech.html"
related_concepts: [neural-codec, subjective-evaluation]
related_papers: ["2306.06546", "2107.03312", "2210.13438", "2309.07405", "2405.00233", "2409.05377", "2104.00355", "icassp-2015-librispeech", "1510.08484"]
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
> **Inseon Jang et al.** (Electronics and Telecommunications Research Institute / University of Illinois Urbana-Champaign) · [→ Paper](https://www.isca-archive.org/interspeech_2026/jang26_interspeech.html) · Demo: ? · Code: ?
>
> Shrinks an end-to-end neural speech codec by splitting it into small speaker-group specialists: a noise-robust speaker classifier picks one of four compact DAC encoder-quantizer-decoder models per utterance, and in listening tests the 3.02M-parameter specialist rates above the generic 74.18M-parameter DAC.

## Problem

Recent end-to-end neural speech codecs (SoundStream, EnCodec, DAC, BigCodec) have gained quality largely through model capacity, which makes real-time coding on low-power devices hard. Speaker-agnostic compression techniques (gated residual networks, sparse GRUs, linear prediction, low-complexity scalar-quantization codecs) tend to be tied to one architecture or to compress only modestly. The authors' earlier personalized neural speech codec (personalized LPCNet, PLPCNet) showed that training separate models for groups of perceptually similar speakers lets smaller models keep quality, but it personalized only the LPCNet decoder, left the non-neural encoder uncompressed, and was tested only on clean speech.

## Method

The system (personalized DAC, PDAC) turns a mixture of local experts into an exclusive (sparse) version applied on both sides of the channel *(§2.1)*. A speaker encoder, a Siamese network with two 32-unit GRU layers trained contrastively so that noisy utterances of the same speaker map to nearby embeddings, produces a speaker vector from the (possibly noisy) input *(§2.2, §3)*. Speaker groups are formed offline by k-means on these embeddings (C = 4 groups); at test time the sender picks the group whose centroid is nearest in Euclidean distance (Eq. 1), runs only that group's small encoder and quantizer, and transmits the bitstream together with the group index, so the receiver runs the matching decoder *(§2.1)*.

![Figure 1: The overview of the personalized NSC system used in the speech communication scenario.](assets/interspeech-2026-0878/figure-2.png)

Each specialist is a DAC model (convolutional encoder-decoder with residual vector quantization and DAC's adversarial training recipe, re-trained at 16 kHz) in a reduced configuration *(§2.3, Table 1)*. The generic Large configuration has encoder dim 64, latent dim 1024, decoder dim 1536 and 12 codebooks (74.18M parameters); Small uses 36/576/576 with 6 codebooks (14.99M); Tiny uses 16/256/256 with 6 codebooks (3.02M). DAC-L is not personalized, following the authors' prior finding that personalization helps less as capacity grows; DAC-S and DAC-T are personalized into PDAC-S and PDAC-T, each consisting of 4 specialists *(§3)*. Reported model sizes are per specialist: the stored model is four times that size, while inference runs one specialist. Every codec is trained to reconstruct clean speech from noisy input (LibriSpeech train-clean-100 mixed with MUSAN noise at SNR uniformly drawn from -5 to 10 dB), so the codec also denoises *(§2.1, §3)*. Training uses Adam with learning rate 1e-4, batch size 72 *(§3)*.

The complexity and bitrate accounting excludes the speaker classifier (assumed to update only every 1-2 seconds) and the group-index bits (treated as negligible) *(§3)*.

## Key Results

All results are reported as figures; the paper prints no result tables. Values below are approximate readings from Figure 2.

- **Listening test (MUSHRA, 8 expert listeners, 8 gender- and group-balanced test-clean speakers, hidden reference and 3.5 kHz anchor)** *(§3, §4, Figure 2)*: at 1 kbps clean, approx. DAC-L 29, DAC-S 24, PDAC-S 56, DAC-T 17, PDAC-T 46; at 2 kbps clean, approx. DAC-L 42, DAC-S 41, PDAC-S 66, DAC-T 29, PDAC-T 58. Each PDAC rates above the same-size DAC at the same bitrate. The paper reports the gap as larger at 1 kbps; from the figure this is clear for Small (approx. 32 vs. 25 points), while for Tiny the gap reads similar at both bitrates (approx. 29 points).
- **Model compression**: PDAC-S and PDAC-T both rate above the generic DAC-L at both bitrates, which the authors summarize as a 96% model-size reduction (3.02M vs. 74.18M per specialist).
- **Bitrate**: PDAC-T at 1 kbps (approx. 46) rates comparable to or above DAC-L at 2 kbps (approx. 42), the basis for the claimed 50% bitrate reduction.
- **Noisy input** (only DAC-T vs. PDAC-T tested): approx. 24 vs. 48 at 1 kbps and 23 vs. 55 at 2 kbps; the gain is similar to the clean case.
- The paper describes the margins as statistically significant but does not name the test; the figure shows 95% confidence intervals.
- **Speaker-group misclassification** *(§4, Figure 4)*: correctly grouped PDAC-S beats misgrouped PDAC-S on Mel distance, STFT distance, SI-SDR and PESQ at all bitrates, and even misgrouped PDAC-S beats DAC-S below about 3 kbps. The values are plotted only.
- Spectrograms (Figure 3) qualitatively show DAC-S/DAC-T producing spurious harmonics and residual noise at 1 kbps where the personalized models do not.

The comparison is internal: all systems are DAC variants trained by the authors on the same 100-hour data, and no other low-complexity or personalized codec is evaluated.

## Novelty Assessment

The idea of speaker-group personalization for coding comes from the authors' earlier PLPCNet. The new step is applying it end to end: encoder, quantizer and decoder are all specialized, with a group index sent in the bitstream and a noise-robust speaker encoder so grouping works on noisy input. The backbone is unchanged DAC at reduced width; the contribution is the exclusive-mixture deployment scheme and its joint coding-plus-denoising training. It is a modest architectural contribution, evaluated on a small scale.

## Field Significance

low — The paper demonstrates that a set of small speaker-group specialist codecs can match or exceed a single large generic codec of the same family in listening tests, offering one route to codec compression that does not depend on a specific architecture. The evidence is limited to four groups, one read-English corpus, eight listeners and internal DAC baselines, so it is a preliminary data point rather than an established compression method.

## Claims

- **supports:** Specializing small neural speech codecs to clusters of similar speakers can recover perceptual quality lost to model downsizing, letting a compact specialist rival a much larger generic codec.
  > *Evidence:* PDAC-S (14.99M) and PDAC-T (3.02M per specialist, 4 specialists) rate above the 74.18M generic DAC-L in MUSHRA at both 1 and 2 kbps on LibriSpeech test-clean, with PDAC-T at 1 kbps comparable to DAC-L at 2 kbps. *(§4, Figure 2)*
- **refines:** The benefit of speaker-group specialization in neural codecs grows as the bitrate budget shrinks.
  > *Evidence:* The authors report a larger PDAC-over-DAC MUSHRA gap at equal size at 1 kbps than at 2 kbps (clearest for the Small models), and misgrouped PDAC-S still beats DAC-S on Mel/STFT distance, SI-SDR and PESQ only below about 3 kbps. *(§4, Figures 2 and 4)*
- **supports:** A neural speech codec trained to reconstruct clean speech from noisy input can perform coding and noise suppression jointly at low bitrate.
  > *Evidence:* Both DAC-T and PDAC-T trained on LibriSpeech plus MUSAN noise (SNR -5 to 10 dB) suppress unseen sound-bible noise, and PDAC-T keeps a similar advantage over DAC-T as on clean input. *(§3, §4, Figures 2 and 3)*
- **complicates:** Codec personalization by speaker group depends on correct group assignment, so classifier errors directly cost reconstruction quality.
  > *Evidence:* Correctly grouped PDAC-S outperforms misgrouped PDAC-S on all four objective metrics at every bitrate, and above about 3 kbps the misgrouped model loses its advantage over the generic DAC-S. *(§4, Figure 4)*
- **complicates:** Per-specialist parameter counts understate the storage and system cost of mixture-of-experts style codec compression.
  > *Evidence:* Reported sizes count one of the C = 4 specialists; the speaker-classifier compute and the group-index bitrate are excluded from the complexity and bitrate accounting by assumption. *(§3)*

## Limitations and Open Questions

> [!warning] Small, internal evaluation
> All results come from figures with no printed values: a MUSHRA test with 8 listeners and 8 speakers, using one read-English corpus (LibriSpeech train-clean-100) and only DAC variants trained by the authors. The paper calls the gains statistically significant without naming the test, and does not compare against other low-complexity or personalized codecs (for example PLPCNet, the constant-bitrate scalar-quantization codec or BigCodec, all of which are only cited).

- Only C = 4 speaker groups are used; the paper does not study how the number of groups affects quality or how groups generalize beyond LibriSpeech speakers.
- The 96% size reduction is per specialist. Total stored parameters are four times that, and the speaker encoder's compute and the group-index bits are left out of the accounting.
- No latency, FLOP or on-device measurements are reported, although the motivation is low-power real-time deployment.
- Speaker classification operates on whole utterances; the authors list more frequent speaker switching and robustness on short segments as future work.
- The noisy-condition test compares only DAC-T and PDAC-T, so it says nothing about how the large generic codec handles noise.
- Section 2.2 says fine-tuning the classifier together with the experts mitigates misclassification, but the reported results (Figure 4) only compare correct and wrong assignment and do not show such fine-tuning.

## Wiki Connections

- [[neural-codec|Neural Audio Codec]] — Proposes speaker-group specialist versions of an end-to-end RVQ codec to cut per-inference model size at 1 to 2 kbps.
- [[subjective-evaluation|Subjective Evaluation]] — Its main evidence is a MUSHRA test with 8 expert listeners on clean and noisy inputs.
- [[2306.06546|DAC]] — The backbone: PDAC re-trains DAC in reduced Small and Tiny configurations, with the 16 kHz DAC-L as the generic baseline.
- [[2107.03312|SoundStream]] — Cited as an end-to-end convolutional RVQ codec of the kind PDAC compresses.
- [[2210.13438|EnCodec]] — Cited as an end-to-end RVQ codec in the same family as DAC.
- [[2309.07405|FunCodec]] — Cited as a representative end-to-end codec toolkit; not evaluated.
- [[2409.05377|BigCodec]] — Cited as an example of codec quality gains driven by model size (159M parameters), the trend PDAC counters; not compared.
- [[2405.00233|SemantiCodec]] — Cited as a hybrid semantic codec; not compared.
- [[icassp-2015-librispeech|LibriSpeech]] — Supplies the training (train-clean-100), validation and listening-test speakers.
- [[1510.08484|MUSAN]] — Supplies the noise used to train and test the denoising codecs.
