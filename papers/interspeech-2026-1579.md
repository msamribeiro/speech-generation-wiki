---
id: "interspeech-2026-1579"
title: "Phonetically Grounded Vowel Space Metrics for Evaluating Synthetic Speech During TTS Model Training"
authors: ["Pasindu Udawatta", "Jesin James", "Sally Akevai Nicholas", "B. T. Balamurali", "C. I. Watson"]
organization: "University of Auckland"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS, evaluation]
architecture: [transformer-enc-dec]
conditioning: [text-conditioned]
training: [supervised, fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["LJ Speech (General American English, base model)", "NZE corpus of Watson and Marchi (fine-tuning)", "Indian English TTS Audio Files (General Indian English, fine-tuning)"]
datasets_eval: ["Synthesised NZE word lists and carrier sentences (in-house)", "Synthesised GIE word lists and carrier sentences (in-house)"]
metrics:
  - name: "Pearson r, Vowel Space Overlap vs mean accent similarity"
    value: 0.72
    system: "Tacotron 2 fine-tuned to NZE (8 checkpoints)"
    testset: "NZE perception test (p = 0.04)"
  - name: "Pearson r, Vowel Space Overlap vs mean accent similarity"
    value: 0.79
    system: "Tacotron 2 fine-tuned to GIE (8 checkpoints)"
    testset: "GIE perception test (p = 0.02)"
  - name: "Pearson r, Procrustes Normalised Disparity vs mean accent similarity"
    value: -0.79
    system: "Tacotron 2 fine-tuned to NZE (8 checkpoints)"
    testset: "NZE perception test (p = 0.02)"
  - name: "Pearson r, Procrustes Normalised Disparity vs mean accent similarity"
    value: -0.79
    system: "Tacotron 2 fine-tuned to GIE (8 checkpoints)"
    testset: "GIE perception test (p = 0.02)"
  - name: "Mean accent similarity (1-5)"
    value: 3.7609
    system: "Tacotron 2 fine-tuned to GIE, step 24000"
    testset: "GIE perception test"
  - name: "Mean accent similarity (1-5)"
    value: 2.5000
    system: "Tacotron 2 fine-tuned to NZE, steps 3000 and 16000 (tie)"
    testset: "NZE perception test"
code_available: true
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/udawatta26_interspeech.html"
related_concepts: [evaluation-metrics, subjective-evaluation]
related_papers: ["2026.lrec-1.375", "interspeech-2025-2283", "1712.05884", "keithito-ljspeech-2017"]
field_significance:
  level: "low"
  type: [evaluation-contribution]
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
> **Pasindu Udawatta et al.** (University of Auckland) · [→ Paper](https://www.isca-archive.org/interspeech_2026/udawatta26_interspeech.html) · Demo: ✗ · Code: ✓
>
> Turns the qualitative observation that a TTS model's vowel space drifts towards a target accent during fine-tuning into two numeric checkpoint metrics, Vowel Space Overlap and Procrustes Normalised Disparity, and shows that both correlate with listener-rated accent similarity across training steps for New Zealand English and General Indian English.

## Problem

Subjective listening tests are the usual way to judge synthetic speech, but they are too slow and costly to run at every checkpoint. Training is therefore monitored with loss curves, which say nothing linguistic and need not follow perceptual changes in pronunciation or accent. Earlier work from the same group and others plotted the vowel space of synthetic speech at training checkpoints and saw it move visually towards the target accent during fine-tuning, but that evidence stayed qualitative: no number summarised the match, and no one tested whether the match tracks what listeners hear (§1). Existing accent-similarity metrics were validated on one accent only and applied only after training (§1).

## Method

Both metrics compare the synthesised and ground-truth vowel space at a training step t, where a vowel space is the polygon of corner vowels in the (F2, F1) plane (§2).

- **Vowel Space Overlap** is the area of the intersection of the synthesised and ground-truth polygons. The intersection is found with Sutherland-Hodgman polygon clipping and its area with the shoelace formula (§2.1). It ranges from 0 (no overlap) up to the area of the ground-truth polygon (complete overlap), so it is an absolute area rather than a normalised score (§3.2).
- **Procrustes Normalised Disparity** centres both point sets, scales each to unit Frobenius norm, finds the optimal orthogonal rotation (orthogonal Procrustes, solved with `scipy.linalg.orthogonal_procrustes`), maps the synthesised shape onto the ground truth with a fitted scale, and reports the residual sum of squares divided by the ground-truth variance (§2.2, §3.2). It is 0 for an exact shape match and grows with mismatch, and it ignores position, orientation and scale, on the argument that vowel spaces shift and scale across speakers while their relative shape defines the accent (§2.2).

The test bed is a Tacotron 2 model trained for 376,000 steps on LJ Speech (General American English, 13,100 clips, about 24 hours, female speaker), then fine-tuned separately for 28,000 steps on New Zealand English (NZE: 831 clips, about 1 hour, female) and General Indian English (GIE: 1,095 clips, about 10 hours, male), with learning rate 0.001 in both cases (§3.1). Eight checkpoints per accent were evaluated: 0, 1k, 3k, 7k, 10k, 16k, 20k and 28k steps for NZE, and the same with 24k instead of 20k for GIE (§3.2). At each checkpoint the model synthesised 25 word lists containing the 11 monophthongs of each accent (Table 1). WebMAUS supplied phone boundaries and Parselmouth (Praat) supplied formants at each vowel's temporal midpoint, averaged over occurrences into one (F1, F2) point per vowel (§3.2). The metrics use only the three corner vowels of each accent: FLEECE, THOUGHT and START for NZE, and FLEECE, GOOSE and PALM for GIE (§3.2).

Two online perception tests measured accent similarity at the same checkpoints (§3.3). Listeners rated each sample on independent 5-point sliders for similarity to the target accent, General American English and two distractor accents. The NZE test used nine monophthongs in "Say the word ... again" (144 stimuli, 23 participants who had lived in New Zealand for over a year). The GIE test used six monophthongs in "Now say ... and ... again" (48 stimuli, 23 participants, 20 of whom had lived in India for over two years). Mean accent similarity (MAS) per checkpoint is the average target-accent rating, and Pearson correlation between each metric and MAS is computed across the eight checkpoints of each accent (§3.4).

## Key Results

The metrics and listener ratings agree on the best checkpoint in both accents (§4, Table 2):

| Accent | Step | Overlap | Procrustes | MAS |
|---|---|---|---|---|
| NZE | 0 | 1.4644 | 0.2027 | 2.0556 |
| NZE | 3,000 | 5.9867 (highest) | 0.0002 (lowest) | 2.5000 (tied highest with step 16,000) |
| NZE | 16,000 | 3.9862 | 0.0405 | 2.5000 |
| NZE | 28,000 | 4.1752 | 0.0132 | 2.4583 |
| GIE | 0 | 2.3343 | 0.1063 | 1.1594 |
| GIE | 24,000 | 6.5546 (highest) | 0.0033 (lowest) | 3.7609 (highest) |
| GIE | 28,000 | 6.2040 | 0.0048 | 3.6957 |

- **NZE learns early, then drifts.** Both metrics improve sharply by step 3,000 and then move away from their optimum: Overlap falls to 3.1432 and Procrustes rises to 0.0645 at step 20,000, which is also the lowest MAS after step 1,000 (2.3623). MAS itself stays in a narrow band (2.36 to 2.50) from step 3,000 onward and never passes the midpoint of the 5-point scale, so the NZE model is never rated as clearly NZE-like (Table 2).
- **GIE learns gradually.** Overlap rises from 2.3343 to a peak of 6.5546 at step 24,000 and Procrustes falls from 0.1063 to 0.0033, while MAS climbs from 1.1594 to 3.7609 (Table 2).
- **Correlations.** Overlap correlates positively with MAS (r = 0.72, p = 0.04 for NZE; r = 0.79, p = 0.02 for GIE). Procrustes correlates negatively, as expected for a disparity measure where lower is better (r = -0.79, p = 0.02 for both accents) (Table 3). Each correlation rests on eight checkpoint points.
- **The metrics miss the largest perceptual jump.** For GIE, MAS rises from 1.1594 to 2.9638 between steps 0 and 1,000, while Overlap slightly worsens (2.3343 to 2.1599) and Procrustes slightly worsens (0.1063 to 0.1117) (Table 2). The paper does not discuss this step.

There is no baseline: the paper does not compare the metrics with loss curves, other objective measures such as vowel space area, or an accent classifier, so it shows that the metrics track perception but not that they track it better than alternatives.

## Novelty Assessment

The mathematical tools are standard: polygon intersection area and normalised Procrustes disparity come from computational geometry and statistical shape analysis, and vowel-space overlap had earlier been proposed as a post-training naturalness measure without perceptual validation (§1). The new step is applying both to synthetic speech at training checkpoints and validating them against listener accent-similarity ratings in two accents, which turns the group's earlier visual analysis (TTSVowelViz and related work) into reproducible numbers. The contribution is an evaluation method with a small validation study, not a new model or training method.

## Field Significance

Low: the paper provides a cheap, interpretable and phonetically motivated checkpoint signal for accent adaptation and a first perceptual validation of it, with code released. The evidence is thin, though: one older architecture, one speaker per accent, three corner vowels per metric, and correlations over eight points per accent. It is best read as a proof of concept that vowel-space geometry can stand in for accent perception during fine-tuning, not yet as a validated general-purpose metric.

## Claims

- **supports:** The geometry of a TTS model's corner-vowel space, compared with the target accent's vowel space, tracks how listeners perceive accent similarity across fine-tuning checkpoints.
  > *Evidence:* Across eight Tacotron 2 checkpoints per accent, Vowel Space Overlap correlates with mean accent similarity at r = 0.72 (NZE) and r = 0.79 (GIE), and Procrustes Normalised Disparity at r = -0.79 for both, all with p < 0.05. *(§4, Table 3)*
- **supports:** Phonetically grounded objective metrics can identify the perceptually best checkpoint during accent fine-tuning, complementing loss-based monitoring.
  > *Evidence:* Both metrics reach their optimum at step 3,000 for NZE and step 24,000 for GIE; GIE mean accent similarity is highest at step 24,000 and NZE similarity ties for highest at step 3,000 (with step 16,000), while training ran to 28,000 steps in both cases. *(§4, Table 2)*
- **refines:** Accent adaptation under fine-tuning is not monotonic, and the best checkpoint can come far earlier than the loss-based stopping point, depending on the target accent.
  > *Evidence:* For NZE both metrics peak at step 3,000 and then degrade (Overlap 5.9867 to 3.1432 at step 20,000), whereas for GIE they improve gradually to step 24,000; the 28,000-step stopping point was set from loss curves. *(§3.1, §4, Table 2)*
- **complicates:** Checkpoint-level correlations between an objective metric and listener ratings can be significant while the metric misses individual large perceptual changes, so a handful of checkpoints is weak evidence of metric validity.
  > *Evidence:* For GIE, mean accent similarity jumps from 1.1594 to 2.9638 between steps 0 and 1,000 while Overlap and Procrustes both slightly worsen; each reported correlation rests on eight checkpoints of a single speaker per accent. *(§3.2, Table 2, Table 3)*

## Limitations and Open Questions

> [!warning] Small validation base
> Each correlation is computed over eight checkpoints from one Tacotron 2 model and one fine-tuning speaker per accent, with three corner vowels defining each vowel-space polygon. With n = 8, r = 0.72 is close to the threshold for p < 0.05, and the result has not been shown for other architectures, speakers or accents.

- **No comparison with alternatives.** The paper argues that loss curves fail to reflect perception but reports no loss curves or competing objective metrics, so relative usefulness is untested.
- **Uneven fine-tuning setups.** The NZE and GIE runs differ in data size (about 1 hour vs about 10 hours), speaker sex relative to the female base model (female vs male), GPU and wall-clock time (§3.1), and the two perception tests use different carrier sentences, vowel sets and stimulus counts (§3.3), so cross-accent comparisons of learning speed are confounded.
- **Narrow NZE perceptual range.** NZE mean accent similarity spans only 2.06 to 2.50 on a 5-point scale (Table 2); the correlation describes small differences within a model that never sounds clearly NZE.
- **Ground-truth definition.** The paper cites phonetic references for the corner vowels ([33] for NZE, [34] for GIE) but does not state explicitly whether the ground-truth vowel space is measured from the fine-tuning speaker's recordings or taken from reference data (§3.2).
- **Formant extraction on synthetic speech.** The pipeline relies on WebMAUS alignment and Praat formant tracking with default settings on early-checkpoint synthetic speech, and the paper does not assess alignment or formant errors.
- **Scope acknowledged by the authors.** Consonants and coarticulation are not studied; the authors suggest using the metrics for early stopping or as loss terms in future work (§5).
- **Overlap is not normalised.** Overlap is an absolute area bounded by the ground-truth area (§3.2), so its values are not comparable across accents or speakers.

## Wiki Connections

- [[evaluation-metrics|Evaluation Metrics]] — Introduces two vowel-space geometry metrics for checkpoint-level evaluation and validates them against human accent-similarity ratings.
- [[subjective-evaluation|Subjective Evaluation]] — Runs two online accent-similarity listening tests (23 listeners each) with 5-point sliders across training checkpoints, used as the reference for metric validation.
- [[2026.lrec-1.375|TTSVowelViz]] — The group's earlier tool for visualising TTS training through vowel spaces; this paper cites it among the qualitative work it quantifies and follows its per-vowel formant averaging procedure.
- [[interspeech-2025-2283|Pairwise Evaluation of Accent Similarity in Speech Synthesis]] — Cited as prior accent-similarity metrics that the authors describe as validated on one accent only and applied after training.
- [[1712.05884|Tacotron 2]] — The TTS model trained and fine-tuned as the test bed for the metrics.
- [[keithito-ljspeech-2017|LJ Speech]] — The General American English dataset used to train the base model before accent fine-tuning.
