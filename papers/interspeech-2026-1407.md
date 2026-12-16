---
id: "interspeech-2026-1407"
title: "Not Quite My Tempo: Voice Activity-aware Speech Synthesis for Lip-Synchronous Dubbing"
authors: ["Alejandro Pérez-González-de-Martos", "Florian Lux", "Angelina Elizarova", "Milana Shkhanukova", "Andreas Kellner", "Mattia Antonino Di Gangi"]
organization: "AppTek"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [flow-matching]
conditioning: [text-conditioned, speaker-conditioned, prosody-conditioned]
training: [supervised]
model_size: "not reported (18-layer DiT decoder, d=1024, 8 heads; 8-layer ConvNeXt text encoder)"
codec_used: "modified SoundStream with 32-dim scalar-quantized latents (16 kHz input, 48 kHz output)"
datasets_train: ["LibriTTS-R (English model)", "public and proprietary multilingual data (multilingual model; not specified)"]
datasets_eval: ["mTEDx subset (291 utterances, 7-15 s, Greek/French/Portuguese/Russian sources, synthesized as English translations)"]
metrics:
  - name: MOS
    value: 3.74
    system: "proposed, LibriTTS-R model with VAD (Placement MOS)"
    testset: "mTEDx subjective subset (Table 2)"
  - name: MOS
    value: 3.80
    system: "LibriTTS-R model without VAD (Placement MOS)"
    testset: "mTEDx subjective subset (Table 2)"
  - name: MOS
    value: 3.68
    system: "proposed, LibriTTS-R model with VAD (Prosody MOS)"
    testset: "mTEDx subjective subset (Table 2)"
  - name: MOS
    value: 3.71
    system: "LibriTTS-R model without VAD (Prosody MOS)"
    testset: "mTEDx subjective subset (Table 2)"
  - name: MOS
    value: 3.73
    system: "proposed, multilingual model with VAD (Placement MOS)"
    testset: "mTEDx subjective subset (Table 2)"
  - name: MOS
    value: 3.82
    system: "multilingual model without VAD (Placement MOS)"
    testset: "mTEDx subjective subset (Table 2)"
  - name: MOS
    value: 3.68
    system: "proposed, multilingual model with VAD (Prosody MOS)"
    testset: "mTEDx subjective subset (Table 2)"
  - name: MOS
    value: 3.81
    system: "multilingual model without VAD (Prosody MOS)"
    testset: "mTEDx subjective subset (Table 2)"
  - name: WER
    value: 13.9
    system: "proposed, LibriTTS-R model with VAD (internal proprietary ASR)"
    testset: "mTEDx subset, 291 utterances (Table 3)"
  - name: WER
    value: 8.5
    system: "LibriTTS-R model without VAD (internal proprietary ASR)"
    testset: "mTEDx subset, 291 utterances (Table 3)"
  - name: WER
    value: 8.3
    system: "proposed, multilingual model with VAD (internal proprietary ASR)"
    testset: "mTEDx subset, 291 utterances (Table 3)"
  - name: WER
    value: 6.3
    system: "multilingual model without VAD (internal proprietary ASR)"
    testset: "mTEDx subset, 291 utterances (Table 3)"
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/perezgonzalezdemartos26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2609.26486"
related_concepts: [flow-matching, prosody-control, subjective-evaluation]
related_papers: ["2025.acl-long.313", "2506.13053", "2403.03100", "2305.18802", "1904.02882", "2212.09748", "2210.02747", "2107.03312", "2406.18009", "iclr-2026-uGai5lYHlV", "2309.03199", "2512.05126", "2207.12598"]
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
> **Pérez-González-de-Martos et al.** (AppTek) · [→ Paper](https://www.isca-archive.org/interspeech_2026/perezgonzalezdemartos26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2609.26486) · Demo: ✓ · Code: ?
>
> Conditions a flow-matching TTS model on a frame-level binary voice-activity mask taken from the source-language audio, so that dubbed speech reproduces the source's speech and silence timing without any video input, and makes the condition optional through random masking during training.

## Problem

Lip-synchronous dubbing needs target-language speech whose speech and pause pattern lines up in time with the source clip. Prior dubbing TTS systems (Neural Dubber, DubWise, SyncVoice) get this timing from the video, by encoding lip movements as a conditioning signal. That requires paired audio-video training data and a reliable detector of the active speaking face, which can fail on cartoons, anime, or scenes with several visible speakers. Exact prosody-transfer methods from voice privacy and related areas assume that source and target texts are identical, which is not the case in translation. Isochronous machine translation can produce text of the right length, but the TTS model still has to render that text on the source's timing.

## Method

The base system loosely follows [[2025.acl-long.313|F5-TTS]]: a Diffusion Transformer (DiT) decoder trained with the optimal-transport conditional flow matching objective, generating on a fixed-length canvas. The authors make three changes. Filler-token upsampling is replaced by the average upsampling of [[2506.13053|ZipVoice]], which biases text-to-frame alignment towards the diagonal. Speaker and style come from explicit embeddings instead of an audio prompt for inpainting: a stack of pretrained speaker encoders (the FACodec encoder from [[2403.03100|NaturalSpeech 3]] and ERes2NetV2) plus a Global Style Token (GST) encoder, injected into the DiT blocks with adaptive layer normalization. The GST inputs are augmented during training for robustness to noisy references. The acoustic target is the latent space of a pretrained, modified [[2107.03312|SoundStream]] model with 32-dimensional scalar-quantized latents, which decodes 16 kHz-derived latents to 48 kHz audio.

Phonemes are embedded in 1024 dimensions and contextualized by an 8-layer ConvNeXt encoder. The decoder has 18 DiT layers (d = 1024, 8 attention heads). Training uses a global batch of 128 on four A100 GPUs, a peak learning rate of 7e-5 with 10k warmup steps, decayed to 5e-6 over 800k steps. Conditioning inputs are dropped with probability 0.2 to enable classifier-free guidance. The parameter count is not reported.

The new component is the voice-activity condition. Silero VAD produces a binary speech/non-speech label per acoustic frame. This label is embedded and added to the upsampled encoder output, giving the flow-matching decoder an explicit timing cue. Because source and target share the same canvas length, the mask from the source-language audio transfers directly to the target at inference. The model learns on its own where to place words within voiced regions. During training a random subset of the VAD embeddings is masked, so at inference the condition can be applied fully, partially (for example around speech-silence transitions during post-editing), or not at all. The authors motivate this optionality with a cited study reporting that lip-sync alignment is present in only about 12% of movie dubbing.

![Figure 2: Overview of the proposed architecture with VAD conditioning. During training, VAD labels are randomly masked, enabling optional use of this feature at inference time.](assets/interspeech-2026-1407/figure-4.png)

Two models are trained: an English model on [[2305.18802|LibriTTS-R]] for reproducibility, and a multilingual model on a larger mix of public and proprietary data.

## Key Results

Evaluation uses 291 mTEDx utterances (7 to 15 s, each with at least one pause longer than 500 ms), balanced across Greek, French, Portuguese and Russian sources. The English translations are synthesized with and without the VAD condition, using the source audio as reference. All comparisons are internal ablations of the same model; no lip- or video-conditioned dubbing system is compared.

- **Timing adherence (Table 1).** Silero frame-level VAD accuracy between source and synthesized audio rises from 72.69% to 96.21% for the LibriTTS-R model and from 71.35% to 91.59% for the multilingual model. The no-VAD figures represent chance overlap. Per-language VAD accuracy for the LibriTTS-R model lies between 95.97% and 96.74%, while no-VAD accuracy ranges from 66.95% (Greek) to 81.17% (Russian). The authors attribute the multilingual model's lower accuracy to harder VAD on its training data (hesitations, laughter, yelling, whispering), which is a hypothesis, not a measured result.
- **Robustness to the VAD used for scoring (Figure 3).** The conditioned outputs also score higher under Pyannote and TEN VAD, not only under the Silero VAD used for conditioning. Figure 4 shows silence start and end offsets concentrated near zero with VAD conditioning and spread more widely without it. Both are reported as plots only.
- **Naturalness of pause placement and prosody (Table 2).** 40 native English raters recruited on Prolific gave 5-point Placement MOS (naturalness of pause locations) and Prosody MOS (pacing and intonation). Each rater heard 48 samples (12 of the 25 subjective-set references across four configurations). With VAD, Placement MOS changes from 3.80 to 3.74 (LibriTTS-R model) and from 3.82 to 3.73 (multilingual). Prosody MOS changes from 3.71 to 3.68 and from 3.81 to 3.68. Pairwise Mann-Whitney U tests give p > 0.05 for all pairs. Table 2 reports standard deviations (about 1.0), not confidence intervals. The Table 2 caption states that each score is based on 40 ratings, while the Figure 5 caption gives 3,840 ratings from 40 participants split uniformly across systems and conditions.
- **Intelligibility (Table 3).** WER from an internal proprietary ASR rises with VAD conditioning, from 8.5% to 13.9% for the LibriTTS-R model (+5.4 points) and from 6.3% to 8.3% for the multilingual model (+2.0 points). TTSDS scores move the other way: Intelligibility rises from 76.82 to 80.59 and from 78.90 to 79.72, and Prosody from 85.00 to 86.98 and from 82.96 to 86.32. The authors attribute the WER rise to translations that are not adapted to the source timing.
- **Qualitative failure modes (§4).** When the text is too long for the voiced budget, the model speeds up until a threshold and then omits words. When it is too short, the model slows down and then repeats words. Punctuation close to a VAD silence can cause word reordering so that the pause stays on the VAD boundary. Manually adapting the translation removed these errors in the authors' tests. This section reports no counts.

## Novelty Assessment

The contribution is a new conditioning signal, not a new backbone. The rest of the system combines published components: an F5-TTS-style DiT flow-matching decoder, ZipVoice average upsampling, pretrained speaker encoders, GST, and a SoundStream-family latent space. Conditioning a fixed-canvas flow-matching TTS on a binary voice-activity mask is a simple idea, and it removes the need for video at training and inference. That is a practical change from lip-conditioned dubbing work. Random masking to make the condition optional reuses the familiar condition-dropout pattern. The evaluation shows strong adherence to the mask and no significant drop in rated naturalness. It does not test whether audio-VAD timing gives better perceived lip sync than video-based conditioning, because no video-conditioned system and no audiovisual sync measure are included. The claim of improved timbre, style and accent disentanglement from replacing prompt inpainting with explicit embeddings is stated in §2.1 but not evaluated.

## Field Significance

Moderate — The paper shows that a low-cost audio-only timing signal, a frame-level voice-activity mask, can control the speech and silence structure of fixed-canvas flow-matching TTS with above 90% frame accuracy, with no significant loss in rated pause placement or prosody naturalness. It provides a video-free alternative to lip-conditioned dubbing. It also documents how the model trades content fidelity (omissions, repetitions, reordering) for timing when the translation does not fit the timing budget.

## Claims

- **supports:** A frame-level binary voice-activity mask added to the conditioning of a fixed-length-canvas flow-matching TTS model is sufficient to make the generated speech follow a reference speech and silence pattern closely.
  > *Evidence:* Silero frame-level VAD accuracy against the source audio rises from 72.69% to 96.21% (LibriTTS-R model) and from 71.35% to 91.59% (multilingual model) on 291 mTEDx utterances. The gain holds under Pyannote and TEN VAD as well, and silence-boundary offsets concentrate near zero. *(§3.3, Table 1, Figure 3, Figure 4)*
- **supports:** Imposing externally specified pause timing on TTS output need not significantly degrade the perceived naturalness of pause placement and prosody, because the model can learn to place pauses at linguistically coherent boundaries.
  > *Evidence:* With VAD conditioning, Placement MOS changes from 3.80 to 3.74 and from 3.82 to 3.73, and Prosody MOS from 3.71 to 3.68 and from 3.81 to 3.68, across two models. Pairwise Mann-Whitney U tests give p > 0.05 for all pairs (40 raters, 25-sample pool). *(§3.4, Table 2, Figure 5)*
- **complicates:** When a hard timing constraint does not fit the length of the input text, a timing-conditioned TTS model can keep the timing and sacrifice content, producing omissions, repetitions, and word reordering.
  > *Evidence:* WER rises from 8.5% to 13.9% (LibriTTS-R model) and from 6.3% to 8.3% (multilingual) with VAD conditioning. Constructed examples show that the model speeds up or slows down until a threshold, then omits or repeats words, and reorders text when punctuation falls near a VAD silence. Manually adapting the translation removed these errors. *(§3.5, §4, Table 3)*
- **complicates:** Distribution-based intelligibility scores and ASR word error rate can disagree in direction when a TTS condition changes content fidelity.
  > *Evidence:* VAD conditioning raises WER (8.5% to 13.9%; 6.3% to 8.3%) while TTSDS Intelligibility also rises (76.82 to 80.59; 78.90 to 79.72) for the same outputs. *(§3.5, Table 3)*

## Limitations and Open Questions

> [!warning]
> The evaluation compares the model only with and without its own VAD condition. No lip- or video-conditioned dubbing system is evaluated, and lip sync is never measured on video. The claim that audio-VAD timing is adequate for lip-synchronous dubbing therefore rests on timing agreement with the source audio, not on audiovisual sync.

- Timing comes from voice activity in the source audio, not from lip movement, so mouth shapes within voiced regions are not matched. The authors name articulatory mapping as future work.
- Evaluated output is English only, although the sources span four languages. The multilingual model is trained partly on proprietary data and is not evaluated on non-English output.
- WER uses an internal proprietary ASR, which limits comparison with other work. The WER increase from VAD conditioning is not broken down by translation quality; the attribution to non-isochronous translations rests on the qualitative analysis without counts.
- The subjective test draws on a pool of 25 references. The Table 2 and Figure 5 captions give different rating counts (40 ratings per score versus 3,840 ratings in total), which leaves the exact per-system sample size unclear.
- Speaker similarity is not evaluated, although the system uses reference audio for cross-lingual voice and style transfer. The claimed disentanglement benefit of explicit embeddings is untested.
- Partial masking around speech-silence transitions is described as a post-editing feature but is not evaluated. Only fully on and fully off conditions are reported.
- The paper mentions no code release, and model size is not reported.

## Wiki Connections

- [[flow-matching|Flow Matching]] — The system is a DiT flow-matching TTS model trained with the optimal-transport conditional flow matching objective; the new VAD condition relies on its fixed-length generation canvas.
- [[prosody-control|Prosody Control]] — A binary voice-activity mask gives explicit, optionally maskable control over speech and pause timing independently of the text content.
- [[subjective-evaluation|Subjective Evaluation]] — A 40-rater Prolific test with separate Placement and Prosody MOS scales and Mann-Whitney U significance tests measures the naturalness cost of timing control.
- [[2025.acl-long.313|F5-TTS]] — The base architecture loosely follows F5-TTS, replacing filler-token upsampling and prompt inpainting while keeping the DiT flow-matching decoder.
- [[2506.13053|ZipVoice]] — The model adopts ZipVoice's average upsampling of encoder outputs to strengthen near-diagonal alignment.
- [[2403.03100|NaturalSpeech 3]] — The FACodec speaker encoder from NaturalSpeech 3 is one of the stacked pretrained speaker encoders used for voice conditioning.
- [[2107.03312|SoundStream]] — A pretrained, modified SoundStream model with scalar-quantized latents provides the acoustic latent space and 48 kHz decoder.
- [[2305.18802|LibriTTS-R]] — The reproducible English model is trained on LibriTTS-R.
- [[iclr-2026-uGai5lYHlV|TTSDS2]] — TTSDS Intelligibility and Prosody scores complement ASR WER in the robustness evaluation.
- [[2512.05126|SyncVoice]] — Cited as a video-conditioned dubbing TTS approach that the audio-only VAD condition is positioned against, though it is not evaluated as a baseline.
- [[2309.03199|Matcha-TTS]] — Cited alongside Flow Matching as the source of the optimal-transport conditional flow matching objective used for training.
