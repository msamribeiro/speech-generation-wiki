---
id: "interspeech-2026-0919"
title: "Scalable Direction-Following TTS via Voice Impression-Guided Pseudo Triplet Construction"
authors: ["Kenichi Fujita", "Yusuke Ijima"]
organization: "NTT"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS]
architecture: [flow-matching, transformer-enc-dec, GAN]
conditioning: [text-conditioned, prompt-conditioned, instruction-conditioned]
training: [supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["in-house Japanese speech, 1,600 speakers (pseudo triplets, 350,617 triplets / 127.6 h)", "in-house voice-actor direction recordings (2 actors, 8.9 h, 6,899 pairs)", "in-house Japanese multi-speaker speech, 27,000 h (backbone TTS)"]
datasets_eval: ["in-house voice-actor recordings (2 seen speakers)", "HiFi-CAPTAIN test set (2 unseen speakers)"]
metrics:
  - name: UTMOS
    value: 2.96
    system: proposed (Full)
    testset: "seen speakers (UTMOSv2), Table 1"
  - name: UTMOS
    value: 2.97
    system: proposed (Full)
    testset: "unseen speakers (UTMOSv2), Table 1"
  - name: SMOS
    value: 3.35
    system: proposed (Full)
    testset: "seen speakers, pre-mod vs post-mod, Table 2"
  - name: SMOS
    value: 3.22
    system: proposed (Full)
    testset: "unseen speakers, pre-mod vs post-mod, Table 2"
  - name: SMOS
    value: 2.67
    system: Recorded-only refiner
    testset: "seen speakers, Table 2"
  - name: SMOS
    value: 3.54
    system: Pseudo-all refiner
    testset: "seen speakers, Table 2"
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/fujita26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2609.02623"
related_concepts: [instruction-conditioned-tts, flow-matching, subjective-evaluation]
related_papers: ["interspeech-2025-1192", "2509.15626", "2507.00808", "2006.04558", "2106.07447", "2010.05646", "2106.04624", "2005.07143", "2409.09305", "2509.24570", "2601.01459", "iclr-2026-F7GmbfyVg9", "2025.acl-long.346", "2306.15687", "2025.acl-long.313", "2105.14762", "interspeech-2025-0989"]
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
  commit: "38f08da"
---

> [!abstract] Interspeech · 2026 · Conference
> **Kenichi Fujita et al.** (NTT) · [→ Paper](https://www.isca-archive.org/interspeech_2026/fujita26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2609.02623) · Demo: ✓ · Code: ✗
>
> Defines direction-following TTS, where a system re-reads a fixed script so that the new take reflects a natural-language performance direction relative to a reference take. It trains a flow-matching style refiner for this task on pseudo (pre-mod, direction, post-mod) triplets built with an impression-controllable TTS model and an LLM.

## Problem

In a recording session, a director asks a voice actor to change the previous take ("softer", "more hesitant"). The instruction is relative to that take, and the actor's identity and the script stay fixed. Text-prompted and instruction-conditioned TTS systems describe an absolute target style, so they do not model this relative change. Training such a system needs triplets: a pre-modification utterance, a direction, and a post-modification utterance of the same script by the same speaker. Large zero-shot TTS corpora contain one reading per script. Multi-reading corpora such as emotional speech sets are small and carry no direction text. The paper addresses this data gap and the model needed to learn a relative, speaker-preserving change.

## Method

The system has two parts: a pipeline that builds pseudo training triplets, and a refiner that learns direction-conditioned changes in a speech-embedding space.

**Pseudo-triplet construction (§2, §4.1.1).** An impression-controllable zero-shot TTS model from the authors' earlier work acts as a proxy performer. For each script and reference utterance, it synthesizes a pre-mod utterance without impression control and a post-mod utterance with control. Control uses a 13-dimensional voice impression vector of antonym axes rated on a 7-point scale: 11 previously validated axes (for example high-low pitched, calm-restless, slow-fast) plus two new axes, fluent-hesitant and emotional-neutral. Each pair modulates three randomly chosen, weakly correlated axes (pairwise correlation below 0.7) by -2 to +2. From 1,600 in-house Japanese speakers this yields 160,000 pairs. A filter keeps pairs with ECAPA-TDNN cosine similarity between 0.80 and 0.95 and a speaking-rate ratio between 0.85 and 1.15. The upper similarity bound drops near-identical pairs, and 74,619 pairs remain. A fixed impression estimator (RMSE 0.40 on 5,481 held-out utterances from 49 speakers) scores both utterances. An LLM (Qwen3-Next-80B-A3B-Instruct), prompted as a voice director, writes up to five directions per pair from the pre/post impression vectors and their difference. The directions can be compositional ("maintaining a restrained tone with subtle hesitation") rather than one axis label each. After text filtering, the set holds 350,617 pseudo triplets (127.6 h of unique speech), split into 346,488 for training and 4,129 for validation from 30 held-out speakers.

![Figure 2: Overview of pseudo data generation.](assets/interspeech-2026-0919/figure-3.png)

**Recorded triplets (§4.1.2).** Two professional voice actors (one male, one female) re-read scripts following LLM-prepared directions, following the multi-interaction TTS recording protocol. This gives 8.9 h (6,899 utterance pairs). The direction text is augmented with Easy/Medium/Hard rephrasing templates translated into Japanese.

**Direction-conditioned style refiner (§3, §4.2).** The backbone TTS model stays frozen. It is a FastSpeech 2-style non-autoregressive model with a frozen HuBERT-based speech encoder, trained adversarially (GAN) on 27,000 h of in-house Japanese speech, with a HiFi-GAN V1 waveform generator. The refiner works on the speech embedding (after the style token layer) of the pre-mod utterance. The target is the additive shift Δ = e_post − e_pre. The authors argue that deterministic regression would collapse the many plausible shifts for a direction to a conservative mean. They therefore use rectified flow matching: a velocity field v(x_t, t, e_pre, e_dir) is trained toward Δ − x_0 on the linear path x_t = (1 − t)x_0 + tΔ. Auxiliary losses encourage matching direction and magnitude between the predicted and target shifts. The direction text is encoded by ModernBERT-Ja-310M followed by LayerNorm, an LSTM and attention. The pre-mod embedding and time step enter through linear layers and FiLM. At inference, the sampled shift is added to e_pre and the frozen TTS model resynthesizes the script. Training uses Adam (learning rate 0.01, batch size 32) for up to 1M steps, and the checkpoint with the lowest validation loss is kept. Six refiners are trained: Recorded only, Pseudo-all, Full (pseudo plus recorded), and Pseudo-200/400/800 (speaker-diversity subsets of 43,131, 86,643 and 175,091 triplets). Parameter count is not reported.

![Figure 1: Overview of refinement with direction and actual and pseudo training data.](assets/interspeech-2026-0919/figure-2.png)

## Key Results

Evaluation uses four speakers, one male and one female per group. Two are seen speakers from the voice-actor recordings. Two are unseen speakers from the HiFi-CAPTAIN test set, never used to train the refiner, impression estimator or backbone. Pre-mod utterances are synthesized by the frozen backbone from 100 recorded sources per speaker (300 utterances). They are crossed with a fixed set of 50 directions written by GPT-5.2, a different LLM from the one that built the pseudo data. This gives 15,000 outputs per speaker. There is no external instruction-TTS or speech-editing baseline. All comparisons are between training-data conditions of the same refiner.

**Speaker similarity, objective (§5.1, Figure 3).** ECAPA-TDNN similarity between pre-mod and post-mod output is averaged per direction and shown as box plots. Real recorded pairs give a reference range with 5th/95th percentiles of 0.57 and 0.89. For unseen speakers, the Recorded refiner shows large variance and often falls below 0.57. The pseudo conditions are more stable, and more speaker diversity reduces extreme drift. Full is more stable than Recorded. The figure is read qualitatively; no summary numbers are given.

**Naturalness (Table 1).** UTMOSv2 barely moves across conditions: 2.94 to 2.96 for seen speakers and 2.95 to 3.00 for unseen, against 2.95 / 2.97 for the synthesized pre-mod utterances. The text separately gives 2.67 (seen) and 2.97 (unseen) for the source recorded utterances, which are the real recordings rather than the synthesized pre-mod inputs.

**LLM-judged direction alignment (Table 1).** An LLM rates (1 to 5) how well the estimated impression change matches the direction. Two sanity checks support it: real recorded pairs score 3.12 ± 0.03, while semantically opposite or unrelated directions drop to 1.87 and 1.91. For seen speakers, Full (3.79) and Recorded (3.78) are tied, ahead of the pseudo conditions (3.64 to 3.67). For unseen speakers, Recorded (3.37) is ahead of Full (3.24), and the pseudo conditions sit at 3.12 to 3.19. So "Full is comparable to Recorded" holds for seen speakers but not for unseen speakers. Pseudo-data scale does not raise alignment: Pseudo-all (3.12 unseen) is not above Pseudo-200 (3.17).

**Subjective evaluation (Table 2).** Crowdsourced tests (258 and 208 participants, at least ten ratings per sample) cover Full, Recorded and Pseudo-all on 60 triplets per speaker.

| Condition | Seen SMOS | Seen AlignMOS | Unseen SMOS | Unseen AlignMOS |
|---|---|---|---|---|
| Full | 3.35 ± 0.08 | 3.22 ± 0.07 | 3.22 ± 0.07 | 3.32 ± 0.07 |
| Recorded | 2.67 ± 0.08 | 3.50 ± 0.07 | 2.63 ± 0.08 | 3.48 ± 0.07 |
| Pseudo-all | 3.54 ± 0.08 | 3.08 ± 0.07 | 3.24 ± 0.07 | 3.18 ± 0.07 |

Recorded has the highest AlignMOS in both groups, but SMOS falls to about 2.6 to 2.7. Pseudo-all has the highest seen SMOS. For unseen speakers, Pseudo-all and Full are tied on SMOS (3.24 vs 3.22, overlapping intervals). Full sits between the two on every column. The authors describe it as the best trade-off, not the best score on any single measure. They attribute Pseudo-all's higher similarity to smaller changes. The training data supports this: recorded pairs change mean lnF0 by 0.14 ± 0.15, against 0.05 ± 0.08 for pseudo pairs, and change the SD of lnF0 by 0.057 ± 0.063 against 0.024 ± 0.041 (§5.2).

## Novelty Assessment

The new parts are the task framing and the data recipe. Direction-following TTS treats a style instruction as a relative transformation of an existing take, unlike the absolute description used by prompt-based TTS. The pseudo-triplet pipeline turns an impression-controllable TTS model into a data generator. It writes directions from estimated impression differences, so the LLM describes a change between two utterances rather than labelling one utterance. The refiner is a small flow-matching model over an embedding shift on a frozen backbone. Modelling a relative shift with flow matching instead of regression is a sensible design choice, but the paper offers no regression ablation to show the gain. Every component (FastSpeech 2-style backbone, impression control, impression estimator, ModernBERT, rectified flow) is reused from earlier work, much of it the authors' own. Evaluation compares only data conditions of one refiner, with no external instruction-TTS or speech-editing baseline. All data are in-house Japanese speech, and the alignment metric is partly circular (see Limitations).

## Field Significance

Moderate — The paper frames style instruction as a relative edit of an existing take, which matches how directors work. It shows that synthetic triplets from a controllable TTS model can train a refiner that keeps speaker identity, while a small set of real actor recordings adds expressive range. Its clearest finding is the trade-off: pseudo data gives stability with conservative changes, recorded data gives stronger changes with speaker drift, and mixing them falls in between.

## Claims

- **supports:** Synthetic paired data from a controllable TTS model can train instruction-following style modification that preserves speaker identity without recorded paired performances.
  > *Evidence:* A refiner trained only on 350,617 pseudo triplets (Pseudo-all) reaches SMOS 3.54 (seen) and 3.24 (unseen), against 2.67 / 2.63 for the refiner trained only on 8.9 h of real actor pairs. Its ECAPA-TDNN similarity also stays inside the recorded-pair reference range more often. *(§5.1, Figure 3; §5.2, Table 2)*
- **complicates:** Pseudo training data synthesized by a controllable TTS model has a smaller prosodic range than real acted performances, so models trained on it make conservative style changes.
  > *Evidence:* Pseudo pairs change mean lnF0 by 0.05 ± 0.08 and the SD of lnF0 by 0.024 ± 0.041, against 0.14 ± 0.15 and 0.057 ± 0.063 for recorded pairs. Pseudo-all has the lowest AlignMOS in both speaker groups (3.08 / 3.18). *(§5.2, Table 2)*
- **refines:** In instruction-driven style modification, the strength of the change trades off against speaker-identity preservation, and the mix of training data sets where a model sits on that trade-off.
  > *Evidence:* Recorded data gives the highest AlignMOS (3.50 / 3.48) but the lowest SMOS (2.67 / 2.63). Pseudo-all reverses this. Full (pseudo plus recorded) is in the middle on every subjective column (SMOS 3.35 / 3.22, AlignMOS 3.22 / 3.32). *(§5.2, Table 2)*
- **complicates:** Gains from mixing synthetic and real paired data for style editing can fail to carry over to speakers outside the real recordings.
  > *Evidence:* On LLM-judged alignment, Full ties Recorded for the two seen voice-actor speakers (3.79 vs 3.78) but trails it for the two unseen HiFi-CAPTAIN speakers (3.24 vs 3.37). Adding more pseudo speakers (200 to 1,600) does not raise unseen alignment (3.17 vs 3.12). *(§5.1, Table 1)*
- **complicates:** Automatic instruction-alignment scores built from attribute estimators are only a partial proxy for human judgments of whether a speech change follows an instruction.
  > *Evidence:* The LLM alignment score uses the same impression estimator that built the pseudo data, and the authors call it a diagnostic proxy. It separates matched from opposite or unrelated directions (3.12 vs 1.87 / 1.91). However, for seen speakers it ranks Full (3.79) level with Recorded (3.78), while human AlignMOS puts Recorded clearly ahead (3.50 vs 3.22). *(§5.1, Table 1; §5.2, Table 2)*

## Limitations and Open Questions

The evaluation is narrow: four speakers (two seen, two unseen), one language (Japanese), in-house training data, and no released code or data. The refiner is trained and tested only on one frozen FastSpeech 2-style backbone with impression control from the same group. It is not shown that the refiner, or the pseudo-data recipe, transfers to other TTS architectures. There is no external baseline from instruction-conditioned TTS or speech style editing, so absolute performance against the field is unknown.

- The LLM-judged alignment metric shares the impression estimator with pseudo-data construction. This biases it toward changes that the estimator can see, and its seen-speaker ranking disagrees with human AlignMOS.
- Pseudo data changes F0 less than real performances do. The pseudo-trained refiner therefore makes conservative edits, and the recipe does not yet produce actor-like expressive range.
- Pre-mod inputs at test time are synthesized by the backbone itself, not natural recordings. How well the method edits real human takes is not tested.
- There is no ablation of flow matching against deterministic regression of the embedding shift, or of the auxiliary direction and magnitude losses.
- Recorded data comes from only two voice actors, which may explain Recorded's speaker drift on unseen speakers.

## Wiki Connections

- [[instruction-conditioned-tts|Instruction-Conditioned TTS]] — Adds a relative variant of instruction conditioning, where a natural-language direction describes a change from a reference take rather than an absolute target style.
- [[flow-matching|Flow Matching]] — Uses rectified flow matching in a speech-embedding space to model the many plausible style shifts for one direction instead of regressing to their mean.
- [[subjective-evaluation|Subjective Evaluation]] — Runs a crowdsourced AlignMOS test of how well a pre-to-post change matches a direction, alongside pairwise SMOS for identity preservation.
- [[interspeech-2025-1192|Voice Impression Control in Zero-Shot TTS]] — Earlier work by the same authors; its impression-controllable TTS and impression estimator generate and label the pseudo pairs here.
- [[2509.15626|LibriTTS-VI]] — Cited with the voice impression control method used to synthesize pre-mod and post-mod pairs.
- [[2507.00808|Multi-interaction TTS]] — Same group; its direction-driven re-reading protocol is used to record the voice-actor triplets and motivates the task.
- [[2006.04558|FastSpeech 2]] — Basis of the frozen backbone TTS model that the refiner steers.
- [[2106.07447|HuBERT]] — Basis of the frozen speech encoder whose embedding space the refiner edits.
- [[2509.24570|ISSE]] — Instruction-guided speech style editing, cited as prior prompt-based control; this paper contrasts it with relative direction-following.
- [[2601.01459|OV-InstructTTS]] — Open-vocabulary instruct TTS, cited as an absolute style-conditioning approach; this paper contrasts it with its relative task.
- [[2409.09305|UTMOSv2 (T05 VoiceMOS system)]] — Provides the UTMOSv2 naturalness predictor used in the objective evaluation.
