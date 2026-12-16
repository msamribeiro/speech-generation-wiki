---
id: "interspeech-2026-1613"
title: "Emo-BPO: Emotion Bidirectional Preference Optimization for Diffusion-based Emotional TTS"
authors: ["Jiacheng Shi", "Hongfei Du", "Xinyuan Song", "Y. Alicia Hong", "Yanfu Zhang", "Ye Gao"]
organization: "College of William & Mary / Emory University / George Mason University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [diffusion]
conditioning: [text-conditioned, emotion-conditioned]
training: [supervised, fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["ESD (English subset)", "EmoVoiceDB"]
datasets_eval: ["ESD (English subset)", "EmoVoiceDB"]
metrics:
  - name: WER
    value: 3.84
    system: proposed
    testset: "ESD + EmoVoiceDB test splits (Whisper-large-v3)"
  - name: WER
    value: 3.77
    system: CosyVoice 2
    testset: "ESD + EmoVoiceDB test splits (Whisper-large-v3)"
  - name: UTMOS
    value: 4.52
    system: proposed
    testset: "ESD + EmoVoiceDB test splits"
  - name: UTMOS
    value: 4.43
    system: CosyVoice 2
    testset: "ESD + EmoVoiceDB test splits"
  - name: MOS
    value: 3.93
    system: proposed
    testset: "subjective test, 30 participants"
  - name: MOS
    value: 3.61
    system: CosyVoice 2
    testset: "subjective test, 30 participants"
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/shi26d_interspeech.html"
url_preprint: "https://arxiv.org/abs/2610.12958"
related_concepts: [emotion-synthesis, diffusion-tts, rlhf-speech, subjective-evaluation]
related_papers: ["2105.06337", "2509.25416", "2510.05758", "2207.12598", "2504.12867", "2407.05407", "2412.10117", "2105.14762", "2312.15185", "2204.02152", "2312.05187", "2010.05646"]
field_significance:
  level: "low"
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
> **Jiacheng Shi et al.** (College of William & Mary / Emory University / George Mason University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/shi26d_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2610.12958) · Demo: ✓ · Code: ?
>
> Emo-BPO trains two copies of a diffusion TTS decoder on same-text emotional pairs, one toward the target emotion and one toward a competing emotion, and subtracts the competing branch inside classifier-free guidance with a late-step schedule to sharpen emotional expression.

## Problem

Preference-based emotion alignment for TTS (DPO-style pairing, reinforcement learning with emotion rewards, stepwise preference guidance for diffusion) pushes generation toward the target emotion. The authors argue that these methods do not model separation from competing emotions. In diffusion models this leaves the contrastive part of classifier-free guidance (CFG) underused: standard CFG contrasts the conditional prediction against an unconditional one, not against a competing emotional mode. The paper asks whether diffusion emotional TTS benefits from modelling both an emotion-aligned and an emotion-contrastive trajectory.

## Method

The backbone is Grad-TTS operating on 80-bin mel-spectrograms, with a pretrained HiFi-GAN vocoder. The text encoder and duration predictor are frozen; only the diffusion decoder (score network) is fine-tuned from the Grad-TTS pre-training configuration (Adam, learning rate 1e-4, batch size 16, random 2-second mel crops). Model size is not reported.

Training data come from emotion-labelled corpora with repeated texts. For each text, the method pairs an utterance with the target emotion (a1) and one with a different emotion (a2), following the text-matched pairing of Emo-DPO. The ordered tuple (c, a1, a2) defines the emotion-aligned direction and the reversed tuple (c, a2, a1) defines the emotion-contrastive direction. Two separately parameterized diffusion branches are trained from the same pretrained decoder:

- the emotion-aligned (EA) branch minimizes the standard denoising loss on a1 under the target-emotion condition;
- the emotion-contrastive (EC) branch minimizes the same denoising loss on a2 under the alternative-emotion condition.

Both objectives are ordinary epsilon-prediction losses; there is no reward model, no likelihood-ratio preference loss and no extra annotation. The authors keep the branches separate because a single parameterization fitting both directions may give a compromised update.

![Figure 1: Overview of Emo-BPO. Training constructs inverted same-text emotional pairs to jointly learn emotion-aligned (EA) and emotion-contrastive (EC) diffusion branches while partially fine-tuning a pretrained backbone. At inference, EA and EC predictions are combined via contrastive guidance under classifier-free guidance, reinforcing target emotional trajectories and suppressing competing emotional modes.](assets/interspeech-2026-1613/figure-2.png)

At inference the two branches replace the conditional and unconditional terms of CFG: the noise estimate is (1 + ω(t)) times the EA prediction minus ω(t) times the EC prediction. The guidance weight follows a late-step schedule, ω(t) = 1 − t/T, so guidance is weak at high-noise steps and strongest near the end of denoising. The paper does not state which competing emotion is used as the EC condition at inference.

## Key Results

Objective results (Table 1, averaged over three runs) compare Emo-BPO with EmoSpeech, CosyVoice, CosyVoice 2, EmoSphere++ and EmoVoice:

- **Emotion similarity** (emotion2vec-base cosine to reference): Emo-BPO 99.23 vs. 98.59 for EmoVoice and 98.47 for CosyVoice 2, highest of the six systems.
- **Prosody similarity** (AutoPCP): 3.85 vs. 3.78 (CosyVoice 2), highest.
- **WER** (Whisper-large-v3): 3.84, second to CosyVoice 2 at 3.77; EmoSpeech is worst at 7.13.
- **UTMOS**: 4.52 vs. 4.43 (CosyVoice 2), highest.
- **Automatic emotion recognition accuracy**: highest in every emotion column and on the mean (0.87 vs. 0.82 for CosyVoice 2).

Subjective results (Table 2, 30 participants) cover four baselines (CosyVoice v1 is not included). Emo-BPO scores MOS 3.93, Emotion MOS 4.25 and MOS-EC 3.92 (MOS-EC measures consistency between the audio and the emotion-plus-text instruction), against 3.61, 3.93 and 3.75 for CosyVoice 2, the strongest baseline. Human emotion-recognition accuracy is highest on Neutral, Happy, Sad, Surprise and the mean (0.79 vs. 0.68); on Angry, Emo-BPO ties EmoSphere++ at 0.78. In AB preference tests (Figure 2), listeners prefer Emo-BPO over EmoSpeech in 84.9% of comparisons (13.5% EmoSpeech, 1.6% no preference) and over CosyVoice 2 in 72.3% (23.8% CosyVoice 2, 3.9% no preference).

The ablation (Table 3) isolates the method's components on the Grad-TTS backbone. A plainly fine-tuned Grad-TTS reaches Emo SIM 96.68, Prosody SIM 3.42, WER 6.71 and UTMOS 4.18. Removing the contrastive branch gives 97.41 / 3.67 / 4.48 / 4.32, and removing the late-step schedule gives 98.76 / 3.82 / 4.29 / 4.45, against 99.23 / 3.85 / 3.84 / 4.52 for the full method. Figure 3 compares constant, early and late schedules: early scheduling raises F0 variance quickly but degrades prosody and causes a transient WER spike.

The comparison with external systems is not controlled. The baselines differ in backbone, scale and training data, and the paper does not say whether they were retrained on ESD and EmoVoiceDB or run from released checkpoints. No standard deviations or significance tests are reported for either table, and the number of rated samples per system is not reported. The ablation is the cleaner test of the contribution.

## Novelty Assessment

The new element is how the guidance pair is built. Two decoder copies are fine-tuned on reordered same-text emotional pairs, and the copy trained on the competing emotion replaces the unconditional term in CFG, with a late-step guidance schedule. This is a new inference procedure plus a training setup for diffusion emotional TTS. It is less of a preference-optimization objective than the name suggests: each branch is trained with an ordinary conditional denoising loss, so the "preference" lies in the data pairing and in the guidance subtraction, not in a learned likelihood ratio. Contrasting against a competing condition rather than the null condition is close to negative-prompt guidance used elsewhere in diffusion. The method doubles decoder parameters and inference forward passes relative to single-model CFG. The contribution is a modest, well-ablated technique on one small backbone.

## Field Significance

Low — The paper provides ablation evidence that replacing the unconditional CFG term with a decoder fine-tuned on competing-emotion samples, and weighting guidance toward late denoising steps, improves emotion similarity, prosody similarity and WER over plain fine-tuning of the same Grad-TTS decoder. Comparisons with larger external systems are uncontrolled, and the method is tested on a single English backbone.

## Claims

- **supports:** Classifier-free guidance that contrasts the target emotion against a competing emotional mode, rather than against an unconditional prediction, strengthens emotional expression in diffusion TTS.
  > *Evidence:* Removing the emotion-contrastive branch from Emo-BPO lowers emotion2vec similarity from 99.23 to 97.41 and prosody similarity from 3.85 to 3.67, and raises WER from 3.84 to 4.48, on a Grad-TTS decoder fine-tuned on ESD and EmoVoiceDB. *(§4.3, Table 3)*
- **refines:** Guidance strength in diffusion emotional TTS is better applied at late, low-noise denoising steps than at early, high-noise steps.
  > *Evidence:* A late schedule ω(t) = 1 − t/T gives the highest final F0 variance with higher prosody similarity and the lowest WER, while an early schedule raises F0 variance quickly but degrades prosody and produces a transient WER spike; dropping the late schedule raises WER from 3.84 to 4.29. *(§4.3, Figure 3, Table 3)*
- **supports:** Same-text pairs of utterances with different emotion labels give a usable emotion-preference signal without reward models or extra annotation.
  > *Evidence:* Pairs built from ESD and EmoVoiceDB by matching text, with the target emotion as preferred and other emotions as dis-preferred, train both diffusion branches; the full method improves over plain Grad-TTS fine-tuning on all four ablation metrics (Emo SIM 96.68 to 99.23, WER 6.71 to 3.84). *(§3.2.1, §4.1, Table 3)*
- **complicates:** Emotion-focused diffusion TTS can lead autoregressive LLM-based systems on emotional expressiveness while still trailing them on intelligibility.
  > *Evidence:* Emo-BPO has the highest emotion similarity, prosody similarity, UTMOS and recognition accuracy in Table 1, but its WER of 3.84 remains above CosyVoice 2 at 3.77, which the authors attribute to the autoregressive design favouring linguistic fidelity. *(§4.2, Table 1)*

## Limitations and Open Questions

- The general claim that the method plugs into "existing diffusion-based TTS systems" is tested on Grad-TTS only, and only in English (ESD English subset and EmoVoiceDB).
- Baselines differ in architecture, scale and training data, and the paper does not say whether they were retrained or used as released checkpoints. The head-to-head tables therefore mix the effect of the method with that of the system.
- No variance or significance testing is reported for the objective or subjective results; the 30-listener test does not report the number of samples per system.
- The EC condition used at inference (which competing emotion, or how it is chosen) is not specified.
- Two separately parameterized decoders double the decoder memory and the per-step inference cost compared with single-model CFG; runtime is not reported.
- Emotion similarity and prosody similarity are measured against ground-truth references with automatic models (emotion2vec-base, AutoPCP), and the speech emotion classifier used for recognition accuracy is not named.
- Emotion intensity control and generalization to unseen speakers are not evaluated.

## Wiki Connections

- [[rlhf-speech|RLHF for Speech]] — Positions itself as preference optimization for emotional TTS against Emo-DPO, EMORL and EASPO, but needs no reward model: the emotion-aligned and emotion-contrastive branches are trained with plain conditional denoising losses on reordered same-text emotional pairs.
- [[emotion-synthesis|Emotion Synthesis]] — Emo-BPO targets categorical emotional TTS and reports emotion similarity, emotion recognition accuracy and Emotion MOS across five emotions.
- [[diffusion-tts|Diffusion TTS]] — The method modifies classifier-free guidance in a score-based diffusion decoder, using a competing-emotion branch and a late-step guidance schedule.
- [[subjective-evaluation|Subjective Evaluation]] — A 30-listener study reports MOS, Emotion MOS, MOS-EC, human emotion recognition and AB preference tests.
- [[2105.06337|Grad-TTS]] — The backbone; Emo-BPO fine-tunes its diffusion decoder with the text encoder and duration predictor frozen, and fine-tuned Grad-TTS is the ablation baseline.
- [[2509.25416|EASPO]] — Prior work by the same group on stepwise preference guidance for diffusion emotional TTS, which Emo-BPO positions as reinforcing only the target emotion.
- [[2510.05758|EMORL-TTS]] — A reinforcement-learning approach to emotion control in LLM-based TTS, cited as a one-directional preference alignment method.
- [[2207.12598|Classifier-Free Diffusion Guidance]] — Emo-BPO replaces the unconditional term of CFG with an emotion-contrastive branch.
- [[2412.10117|CosyVoice 2]] — The strongest baseline, with the lowest WER in Table 1 and the closest subjective scores in Table 2 and Figure 2.
- [[2504.12867|EmoVoice]] — A baseline and the source of the EmoVoiceDB training corpus.
- [[2105.14762|ESD]] — The English subset of ESD provides training pairs across five emotions and ten speakers.
- [[2312.15185|emotion2vec]] — emotion2vec-base embeddings define the emotion-similarity metric.
