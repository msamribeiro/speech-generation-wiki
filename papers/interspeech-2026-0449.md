---
id: "interspeech-2026-0449"
title: "TDScore: Learning Synthetic Speech Quality Predictors from TTS Training Dynamics without Human annotation"
authors: ["Natacha Miniconi", "Meysam Shamsi", "Anthony Larcher"]
organization: "Le Mans Université"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [evaluation, TTS]
architecture: []
conditioning: []
training: [supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["Blizzard Challenge 2023 French audiobook corpus (NEB, ~51 h, single female speaker; used to train the data-generating TTS systems)", "Synthetic checkpoint corpora from FastSpeech 2, FastPitch and F5-TTS (~12k-13k generated utterances per system, plus natural references)"]
datasets_eval: ["Held-out synthetic checkpoint test split (Table 1)", "VoiceMOS Challenge 2023 Blizzard French track (BC)", "BVCC (test set)", "SOMOS (validation set)"]
metrics:
  - name: SRCC
    value: 0.90
    system: "TDScore-F5-Ite (iteration recovery)"
    testset: "Held-out synthetic test split, utterance-level (Table 2)"
  - name: SRCC
    value: 0.74
    system: "TDScore-F5-Ite"
    testset: "BC (VoiceMOS 2023 French), system-level (Table 2)"
  - name: SRCC
    value: 0.54
    system: "TDScore-F5-Ite"
    testset: "BC (VoiceMOS 2023 French), utterance-level (Table 2)"
  - name: SRCC
    value: 0.73
    system: "TDScore-F5-Ite"
    testset: "BVCC, system-level (Table 2)"
  - name: SRCC
    value: 0.66
    system: "TDScore-F5-Ite"
    testset: "BVCC, utterance-level (Table 2)"
  - name: SRCC
    value: 0.38
    system: "TDScore-F5-Ite"
    testset: "SOMOS, system-level (Table 2)"
  - name: SRCC
    value: 0.22
    system: "TDScore-F5-Ite"
    testset: "SOMOS, utterance-level (Table 2)"
  - name: SRCC
    value: -0.64
    system: "TDScore-F5-Loss (negative sign expected)"
    testset: "BVCC, system-level (Table 2)"
code_available: false
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/miniconi26_interspeech.html"
related_concepts: [evaluation-metrics, self-supervised-speech]
related_papers: ["2006.04558", "2025.acl-long.313", "2204.02152", "2006.11239"]
field_significance:
  level: "moderate"
  type: [evaluation-contribution]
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
> **Natacha Miniconi et al.** (Le Mans Université) · [→ Paper](https://www.isca-archive.org/interspeech_2026/miniconi26_interspeech.html) · Demo: ✗ · Code: ✗
>
> Trains a synthetic speech quality predictor with no human ratings at all, using the training iteration (or training loss) of the TTS checkpoint that produced each utterance as a pseudo-label, and shows that the iteration-trained version correlates with human MOS on French and English benchmarks.

## Problem

Automatic quality predictors for synthetic speech (MOSNet, LDNet, SSL-based MOS predictors) replace costly listening tests, but they are themselves trained on large sets of human MOS ratings, generalize poorly to unseen languages, speakers and synthesis paradigms, and inherit the resolution limits of human perception. Earlier label-free alternatives use indirect proxies: uncertainty statistics from self-supervised speech models, distances between SSL-layer representations of synthetic and natural speech, or the scores of a deepfake detector. The paper asks whether a quality predictor can instead be supervised by a signal that TTS development produces for free: the observation that a TTS model's output gets audibly better as training progresses, until it saturates.

## Method

The TDScore (Training-Dynamics Score) pipeline has four steps (§3, Figure 1). First, three TTS systems with different modeling paradigms are trained from scratch with standard configurations on the Blizzard Challenge 2023 French audiobook corpus (NEB hub task: about 51 hours from one female speaker, 22.05 kHz, 63,943 training utterances): FastSpeech 2 (FS), FastPitch (FP) and F5-TTS (F5) (§4.1-4.2). Checkpoints are saved every 10^4 iterations, and each checkpoint synthesizes utterances drawn from a fixed utterance set. Second, every synthesized utterance is labelled with training-derived metadata: the checkpoint iteration k and the training loss at that checkpoint (the losses differ by system: multi-component regression losses for FS and FP, a flow-matching objective for F5).

Third, saturated checkpoints are discarded, because the predictor is trained as a quality comparator and utterances of similar quality carrying different labels would confuse it. For each checkpoint, a sample of 100 utterances is scored with an ensemble of objective quality measures (the paper does not name them; a footnote points to the JSALT 2025 `tts4all_eval` repository), and only checkpoints up to the last one satisfying an early-stopping condition on the average score are kept (§3.3, §4.3). Retained data per system is F5 500 utterances x 26 checkpoints, FP 300 x 40 and FS 400 x 30, about 12k to 13k generated utterances per system split into train and test, plus 3,000 natural utterances per system labelled as the best condition (loss 0, iteration k_i + 100k) (Table 1).

Fourth, a predictor with the SSL-MOS architecture (an SSL-based MOS predictor, following an existing implementation) is trained from audio to output either the normalized iteration index (TDScore-TTS-Ite) or the z-scored training loss (TDScore-TTS-Loss), using a pairwise ranking objective (binary cross-entropy over score differences) rather than absolute regression (§4.4). This gives six configurations (three data-generating systems x two label types), each trained with five seeds. TDScore-MOS, the same architecture trained on BVCC human MOS, serves as a supervised reference. The size of the SSL backbone is not reported.

Evaluation reports Spearman rank correlation (SRCC) at system and utterance level against human MOS on the VoiceMOS Challenge 2023 Blizzard French track (BC, matching the training language), on BVCC (English, test systems from 2008 to 2020) and on SOMOS (English neural TTS, validation set), plus recovery of iteration or loss on the held-out synthetic split (§4.5). Iteration predictions should correlate positively with MOS and loss predictions negatively, so loss-variant magnitudes are the relevant comparison (§5).

## Key Results

All numbers are SRCC from Table 2 (mean ± 95% CI over five seeds for TDScore models; baselines copied from prior work).

- **Recovering training progress (held-out synthetic split, utterance level):** iteration is recovered well by all three predictors: TDScore-F5-Ite 0.90, FP-Ite 0.84, FS-Ite 0.79. Loss is recovered less consistently: F5-Loss 0.60, FP-Loss 0.61, FS-Loss 0.79 (the best loss variant, tying FS-Ite) (§5.1).
- **In-domain French (BC):** TDScore-F5-Ite reaches 0.74 system / 0.54 utterance level. Every label-free baseline is reported on BC only at system level, except the DeepFake proxy: DeepFake proxy 0.60 / 0.50, layer-wise SSL proxy 0.70, uncertainty-based proxy 0.25 (zero-shot) and 0.70 (with domain-adaptive SSL). F5-Ite's 0.74 also exceeds both BVCC-trained supervised models at system level (SSL-MOS 0.65, TDScore-MOS 0.66), and its 0.54 exceeds TDScore-MOS's 0.40 at utterance level. FP-Ite (0.54 / 0.37) and FS-Ite (0.46 ± 0.13 / 0.29) are weaker, with FS-Ite carrying a wide confidence interval. Among loss variants, FP-Loss gives the largest magnitude (-0.58 / -0.40); FS-Loss has the wrong sign (0.14 / 0.05) and is not significant (§5.2).
- **Out-of-domain English (BVCC):** supervised models, trained on BVCC itself, lead (SSL-MOS 0.94 / 0.86, TDScore-MOS 0.88 / 0.83). TDScore-F5-Ite reaches 0.73 / 0.66, against 0.34 / 0.34 for the DeepFake proxy (+0.39 at system level). FS-Ite gives 0.53 / 0.38 and FP-Ite 0.41 / 0.37. Loss variants correlate negatively as expected, with F5-Loss at -0.64 / -0.63 and FS-Loss at -0.57 / -0.51, but FP-Loss is weak at system level (-0.09, not significant) (§5.3).
- **Out-of-domain English neural TTS (SOMOS):** SSL-MOS 0.80 / 0.23 and TDScore-MOS 0.73 / 0.44. TDScore-F5-Ite reaches only 0.38 / 0.22 and F5-Loss -0.34 / -0.14; both FP variants are near zero (about -0.04 at both levels) and FS-Ite gives 0.23 / 0.13. No label-free baseline is reported on SOMOS (§5.3).

The comparisons with proxy baselines are indirect: those numbers come from the original papers with their own setups, and no proxy has a SOMOS result. The comparison with supervised predictors is also asymmetric, since they are trained on BVCC, which makes BVCC in-domain for them.

## Novelty Assessment

The new element is the supervision source: synthetic utterances from successive TTS checkpoints, labelled with the checkpoint's iteration or loss, replace human MOS as training targets for an existing predictor architecture (SSL-MOS) trained with an existing pairwise ranking objective. That the output quality of intermediate checkpoints improves during training is a known observation; turning it into a self-generated, annotation-free training set for a quality predictor is, as far as the paper reports, new. The contribution is a training-data and labelling recipe for evaluation, not a new model. The evidence is limited: each predictor is trained on outputs of one TTS system and one French speaker, the checkpoint-selection step relies on an unnamed ensemble of objective measures, and the strong results come from one data-generating system (F5-TTS), while the FastPitch- and FastSpeech 2-derived predictors are much weaker out of domain. The authors' explanations for why iteration labels beat loss labels (oscillating losses, F5-TTS's smoother perceptual progression across training) are hypotheses that the paper does not test.

## Field Significance

Moderate — The paper demonstrates that the training trajectory of a single TTS run can supervise a quality predictor that ranks systems from other languages and eras with human MOS, without any listener annotation, and that it beats earlier label-free proxies on the French in-domain benchmark and on BVCC. The result is bounded by its dependence on one well-behaved data-generating system, a full checkpointed TTS training run per predictor, and a weak showing on modern English neural TTS (SOMOS), so it is best read as a promising label-free supervision signal rather than a replacement for MOS-trained predictors.

## Claims

- **supports:** The order of a TTS model's training checkpoints carries enough perceptual information to serve as a pseudo-label for learning synthetic speech quality, with no human ratings.
  > *Evidence:* A predictor trained only on iteration labels of F5-TTS checkpoint outputs recovers held-out iteration at 0.90 utterance-level SRCC and correlates with human MOS at 0.74 / 0.54 (system / utterance) on the French VoiceMOS 2023 Blizzard track and 0.73 / 0.66 on English BVCC, above the DeepFake proxy (0.60 / 0.50 and 0.34 / 0.34). *(§5.1-5.3, Table 2)*
- **refines:** Checkpoint iteration is a more reliable annotation-free quality signal than the training loss value.
  > *Evidence:* Loss is recovered less consistently than iteration on held-out synthetic data (0.60 and 0.61 for F5 and FP against 0.90 and 0.84 for iteration); FS-Loss correlates with BC MOS in the wrong direction (0.14 / 0.05, not significant) and FP-Loss is near zero on BVCC at system level (-0.09) and on SOMOS. *(§5.1-5.3, Table 2, §6)*
- **complicates:** Quality predictors trained on self-generated degradations depend heavily on how smoothly the generating TTS system improves during training.
  > *Evidence:* Iteration predictors trained on FastPitch and FastSpeech 2 checkpoints reach only 0.41 and 0.53 system-level SRCC on BVCC, against 0.73 for the F5-TTS-trained one, and the FastPitch variants are near zero on SOMOS (about -0.04); the authors attribute F5-TTS's advantage to its more progressive quality improvement during training. *(§5.3, Table 2, §6)*
- **complicates:** Label-free quality predictors still trail MOS-supervised ones on modern neural TTS benchmarks outside their training domain.
  > *Evidence:* On SOMOS the best label-free variant (TDScore-F5-Ite) reaches 0.38 / 0.22, against 0.80 / 0.23 for SSL-MOS and 0.73 / 0.44 for the same architecture trained on BVCC MOS; on BVCC the gap is 0.73 / 0.66 against 0.88 / 0.83 for the MOS-trained TDScore. *(§5.3, Table 2)*

## Limitations and Open Questions

- Building the best predictor requires a full TTS training run from scratch with saved checkpoints, followed by synthesis at every retained checkpoint, which is a large cost compared with reusing an existing MOS dataset.
- Each predictor sees one TTS system trained on one French female speaker; the authors propose but do not test a unified predictor trained jointly on several TTS architectures (§6).
- The checkpoint-selection step depends on an ensemble of objective quality measures that the paper does not name in its text, which makes the training data hard to reproduce from the paper alone; the paper's results also hinge on that cutoff, with no ablation of it.
- Proxy baselines are copied from prior work under different setups, are mostly reported at system level on BC only, and none is reported on SOMOS, so the label-free comparison is partial.
- Performance on SOMOS, the benchmark closest to current neural TTS, is weak, and BVCC (on which the supervised references are trained) mixes systems from 2008 to 2020.
- The explanations for iteration labels outperforming loss labels and for F5-TTS outperforming the other generators are hypotheses, not tested (§6).
- No code release for TDScore is stated; the only link in the paper is the objective-measure repository used for checkpoint selection.

## Wiki Connections

- [[evaluation-metrics|Evaluation Metrics]] — Introduces an automatic synthetic-speech quality predictor trained without human ratings and validates it against human MOS on three benchmarks.
- [[self-supervised-speech|Self-Supervised Speech]] — The predictor uses the SSL-MOS architecture, built on a self-supervised speech model, as its backbone.
- [[2025.acl-long.313|F5-TTS]] — Trained from scratch on French audiobook data; its checkpoint outputs produce the strongest TDScore predictor.
- [[2006.04558|FastSpeech 2]] — One of the three data-generating TTS systems trained from scratch; its iteration- and loss-labelled outputs give weaker predictors than F5-TTS's.
- [[2204.02152|UTMOS]] — Cited as an example of the MOS-supervised quality predictors whose dependence on human annotation TDScore aims to remove.
