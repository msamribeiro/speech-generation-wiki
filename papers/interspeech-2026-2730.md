---
id: "interspeech-2026-2730"
title: "Not Flat, But Dissociated: Prosodic and Segmental Divergence in Neural TTS"
authors: ["Rong Wang", "Kun Sun", "Harald Baayen"]
organization: "University of Tübingen / Tongji University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS, evaluation]
architecture: []
conditioning: []
training: []
model_size: "not reported"
codec_used: "none"
datasets_train: ["not applicable (analysis of released LJ-TTS synthesis; systems not trained by the authors)"]
datasets_eval: ["LJ-TTS", "LJSpeech"]
metrics:
  - name: "Cohen's d, F0 SD in semitones (pooled TTS vs. human)"
    value: -0.55
    system: pooled TTS (four systems)
    testset: LJ-TTS (13,100 matched utterances)
  - name: "Cohen's d, pitch inflection (direction reversals per voiced frame)"
    value: 0.82
    system: pooled TTS (four systems)
    testset: LJ-TTS (13,100 matched utterances)
  - name: "LASSO human-vs-TTS classification AUC (21 prosodic features, nested 5-fold CV)"
    value: 0.851
    system: pooled TTS (four systems)
    testset: LJ-TTS
  - name: "Vowel triangle area, % of human"
    value: 30
    system: MixerTTS
    testset: LJ-TTS
  - name: "Vowel triangle area, % of human"
    value: 16
    system: Tacotron2-DDC
    testset: LJ-TTS
  - name: "Vowel triangle area, % of human"
    value: 15
    system: Glow-TTS
    testset: LJ-TTS
  - name: "Vowel triangle area, % of human"
    value: 9
    system: FastSpeech2
    testset: LJ-TTS
  - name: "Alveolar locus-equation slope (beta)"
    value: 0.793
    system: human
    testset: LJSpeech
  - name: "Alveolar locus-equation slope (beta)"
    value: 0.870
    system: FastSpeech2
    testset: LJ-TTS
  - name: "Alveolar locus-equation slope (beta)"
    value: 0.827
    system: Glow-TTS
    testset: LJ-TTS
  - name: "Alveolar locus-equation slope (beta)"
    value: 0.841
    system: MixerTTS
    testset: LJ-TTS
  - name: "Alveolar locus-equation slope (beta)"
    value: 0.844
    system: Tacotron2-DDC
    testset: LJ-TTS
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/wang26ea_interspeech.html"
related_concepts: [evaluation-metrics]
related_papers: ["1712.05884", "2006.04558", "2010.05646", "2511.02104", "keithito-ljspeech-2017", "2301.02111", "2304.09116"]
field_significance:
  level: "low"
  type: [empirical-benchmark, evaluation-contribution]
generation:
  schema_version: 2
  date: "2026-12-14"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-ingest-agent
  model: "claude-opus-5-5"
  commit: "ee8f286"
---

> [!abstract] Interspeech · 2026 · Conference
> **Rong Wang et al.** (University of Tübingen / Tongji University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/wang26ea_interspeech.html) · Demo: ? · Code: ?
>
> A corpus-scale acoustic-phonetic analysis of four two-stage neural TTS systems on 13,100 matched LJSpeech utterances. It finds that synthetic pitch is not flat: global F0 variability is compressed while local pitch reversals increase. Timing matches the human reference, vowel spaces shrink to 9-30% of the human area, and alveolar coarticulation weakens. The prosodic and segmental deviations are nearly uncorrelated.

## Problem

Standard TTS evaluation relies on perceptual ratings (MOS) and spectrogram-level distances such as mel-cepstral distortion. These give one global score but do not show at which level of phonetic organisation synthetic speech departs from natural speech. Earlier phonetically informed studies examined pitch or vowel space in isolation. According to the authors, locus equations (a standard measure of consonant-vowel coarticulation) had never been applied to neural TTS, and suprasegmental and segmental organisation had not been evaluated jointly at corpus scale across several architectures. The paper asks whether TTS deviations concentrate at one level of organisation or arise independently across timescales. It poses one research question on F0 dynamics (prosodic) and one on vowel dispersion and coarticulation (segmental).

## Method

The study trains no systems. It analyses the released LJ-TTS dataset (Negroni et al., `violangg/LJ-TTS` on Hugging Face), which pairs all 13,100 LJSpeech utterances (one American English female speaker) with parallel synthesis from eleven TTS systems trained on the same corpus and vocoded with a shared HiFi-GAN. The authors take four of the eleven to cover different architectures: Tacotron2-DDC (autoregressive attention), FastSpeech2 (parallel feed-forward with explicit duration prediction), Glow-TTS (monotonic normalising flow), and MixerTTS (MLP-Mixer backbone). Text, speaker, training data and vocoder are held fixed, so the authors treat the acoustic model as the main source of variation *(§3.1)*.

**Prosodic analysis.** F0 is extracted with Parselmouth/Praat (75-500 Hz, 10 ms hop), and 21 utterance-level features are computed in four groups:

- F0 dynamics: range and SD in semitones, slope, curvature.
- F0 micro-variability: frame-to-frame |ΔF0| statistics, jitter, shimmer and similar measures.
- Contour shape: rising ratio, pitch inflection (direction reversals per voiced frame), monotonic-run ratio.
- Temporal and intensity: voiced ratio, speaking rate, final F0 drop, intensity statistics.

Pooled human-vs-TTS comparisons use Mann-Whitney U with rank-biserial r and Cohen's d. Per-system comparisons use paired Wilcoxon tests on matched clips, with Benjamini-Hochberg correction across the 21 features. Because the features are correlated, an L1-regularised (LASSO) logistic regression with nested 5-fold cross-validation estimates how much discriminative signal they carry jointly *(§3.2)*.

**Segmental analysis.** Montreal Forced Aligner boundaries from the human recordings are transferred to the matched TTS clips by clip ID. A manual audit of 150 pairs found that transfer discrepancies rarely touched the vowel-internal regions where formants are sampled. Vowel-space area is computed as the /i ɑ u/ triangle and as a convex hull over 10 monophthongs, with per-vowel Mann-Whitney tests. Coarticulation is measured in two ways: the within-vowel F2 change (F2 at 80% minus F2 at 20% of vowel duration) by preceding consonant place, and locus equations (F2 at 20% regressed on F2 at 50%) fit separately for labial, alveolar and velar contexts. A lower slope means stronger place-conditioned coarticulation *(§3.3)*.

## Key Results

**Prosody** *(§4.1, Table 1, Figure 1)*:

- Global F0 is compressed in pooled TTS: F0 SD falls from 4.57 to 4.09 st (d = -0.55) and F0 range from 13.9 to 12.6 st (d = -0.31).
- Pitch inflection rises from .226 to .253 (d = +0.82, r = +0.46). This is the largest effect in Table 1 and corresponds to 11.8% more direction reversals per voiced frame.
- None of the three temporal measures differs significantly: voiced ratio p = 0.91, speaking rate p = 0.86, final F0 drop p = 0.14.
- The LASSO classifier separates human from synthetic utterances with AUC = 0.851 ± 0.009. Its largest coefficients are intensity SD (β = +1.79), mean F0 delta (β = -1.60) and F0-delta SD (β = +1.43).

**Vowel space** *(§4.2, Table 2)*:

- All four systems keep only 9-30% of the human triangle area (FastSpeech2 9%, Glow-TTS 15%, Tacotron2-DDC 16%, MixerTTS 30%) and 9-21% of the hull area.
- The per-vowel shifts point toward undershoot. For /i/, F2 is 283-333 Hz lower and F1 67-92 Hz higher. For /ɑ/, F1 is 94-137 Hz lower. For /ɔ/, F2 is 160-196 Hz higher. /u/ shows mixed F2 shifts (-31 to +32 Hz).

**Coarticulation** *(§4.3, Tables 3-4)*:

- After alveolars and velars, human F2 falls within the vowel (-84.8 and -152.9 Hz), but pooled TTS shows small rises (+2.7 and +6.6 Hz), with d = +.22 and +.43.
- All four TTS systems have a higher alveolar locus slope than human speech (0.827-0.870 vs. 0.793 ± .011), and Table 4 marks each of the four as above the human interval (↑).
- Labial and velar slopes are mixed. For example, the MixerTTS and Tacotron2-DDC velar slopes (0.829, 0.838) are lower than the human value (0.914).

**Cross-level relation and per-system notes** *(§5.2-5.3)*:

- Spearman correlations between F0 range and vowel reduction are near zero: ρ = -0.012 for human speech and ρ between -0.031 and +0.028 for the TTS systems. All are non-significant except a small Tacotron2-DDC correlation (p = 0.023).
- In the discussion, the authors report that FastSpeech2 has the smallest prosodic deviations but the most severe vowel collapse. Glow-TTS has the largest pitch-inflection excess (d = +1.50), and Tacotron2-DDC the strongest F0-range compression (d = -0.85). The per-system test tables behind these numbers are not printed in the paper.

There is no listening test, so none of these acoustic deviations is linked to perceived quality in this paper.

## Novelty Assessment

The statistical tools are standard phonetics: Praat F0 features, Mann-Whitney and Wilcoxon tests, LASSO, vowel-space area and locus equations. What is new is applying them jointly and at corpus scale to matched human-TTS pairs, including what the authors describe as the first locus-equation analysis of neural TTS. The main finding is that the prosodic deficit is a cross-timescale pattern, with less global F0 excursion but more local reversals, rather than flatness. It is a useful refinement of the oversmoothing account. However, the findings come from older two-stage mel-spectrogram systems with one speaker and one vocoder. The architecture-level interpretations are offered as provisional and are not tested experimentally.

## Field Significance

low: The paper provides an interpretable acoustic-phonetic diagnostic that locates where synthetic speech departs from natural speech, a complement to MOS. It shows that prosodic and segmental degradation vary independently, so a single naturalness score can hide them. As evidence, it is confirmatory for classical two-stage TTS on read single-speaker English. It does not test current codec-LM, flow-matching or end-to-end systems.

## Claims

- **refines:** The prosodic deficit of neural TTS is better described as weakened coordination across timescales than as flat intonation: global F0 excursion is compressed while local pitch reversals increase.
  > *Evidence:* Pooled over four LJSpeech systems, F0 SD drops (d = -0.55) and F0 range drops (d = -0.31), while pitch inflection, measured as direction reversals per voiced frame, rises (d = +0.82), the largest effect in the table. *(§4.1, Table 1)*
- **complicates:** Global timing measures can match natural speech even when F0 organisation diverges substantially, so rhythm-level agreement is not evidence of prosodic naturalness.
  > *Evidence:* Voiced ratio, speaking rate and final F0 drop show no significant human-TTS difference (p = 0.91, 0.86, 0.14), whereas F0 dynamics and contour features differ at p < 0.001. *(§4.1, Table 1)*
- **supports:** Text-to-spectrogram TTS trained with conventional acoustic objectives systematically centralises vowel targets and weakens place-conditioned coarticulation relative to the training speaker.
  > *Evidence:* The four systems keep only 9-30% of the human vowel-triangle area, with per-vowel shifts consistent with undershoot. After alveolars and velars, human F2 falls within the vowel but TTS F2 rises slightly. All four alveolar locus slopes (0.827-0.870) lie above the human interval (0.793 ± .011). *(§4.2-4.3, Tables 2-4)*
- **supports:** Prosodic and segmental fidelity are separate dimensions of synthesis quality, which single global scores such as MOS or spectral distance conflate.
  > *Evidence:* Spearman correlations between F0 range and vowel-reduction magnitude are near zero for human speech (ρ = -0.012) and for each TTS system (ρ between -0.031 and +0.028). The authors also report that FastSpeech2 has the smallest prosodic deviations but the most severe vowel collapse. *(§5.2-5.3, Table 2)*
- **complicates:** Coarticulation deficits in synthetic speech are not uniform across consonant places, so place-general claims about weakened coarticulation need per-place evidence.
  > *Evidence:* Alveolar locus slopes rise consistently in all four systems. Labial slopes are mixed, and the MixerTTS and Tacotron2-DDC velar slopes (0.829, 0.838) are lower than the human velar slope (0.914). *(§4.3, Table 4)*

## Limitations and Open Questions

> [!warning] Narrow and dated system sample
> All findings come from four two-stage mel-spectrogram systems with a shared HiFi-GAN vocoder, trained on one read-speech English speaker (LJSpeech). The authors leave end-to-end systems (VITS, StyleTTS2) to future work, and the paper does not cover codec language models or flow-matching TTS. Whether the dissociation holds for current zero-shot systems is untested.

- There is no perceptual experiment, so the paper does not show how much each acoustic deviation matters to listeners, or whether the diagnostic tracks MOS.
- Forced-alignment boundaries are transferred from the human recordings to the TTS clips. The authors audited 150 pairs and add three checks, but residual misalignment cannot be fully excluded.
- The per-system effect sizes quoted in the discussion (Glow-TTS d = +1.50, Tacotron2-DDC d = -0.85) are not backed by a printed per-system table.
- The architectural explanations (duration predictor, MSE objective, flow sampling, MLP-Mixer backbone) are described by the authors as provisional and untested under controlled vocoder and training conditions.
- The independence result rests on one pair of summary measures (F0 range vs. vowel reduction). Other prosodic or segmental measures might correlate.

## Wiki Connections

- [[evaluation-metrics|Evaluation Metrics]] — Proposes a corpus-scale acoustic-phonetic diagnostic (cross-timescale F0 features, vowel-space area, locus equations) as an interpretable complement to MOS and mel-cepstral distortion. It is not validated against listener ratings.
- [[1712.05884|Tacotron 2]] — The Tacotron2-DDC variant is one of the four analysed systems; the authors report it has the strongest global F0-range compression.
- [[2006.04558|FastSpeech 2]] — One of the four analysed systems; the authors report it has the smallest prosodic deviations but the most severe vowel-space collapse (9% of the human triangle).
- [[2010.05646|HiFi-GAN]] — The shared vocoder behind all analysed LJ-TTS systems, held fixed so that differences can be attributed to the acoustic models.
- [[keithito-ljspeech-2017|LJ Speech Dataset]] — Provides the human reference recordings and the training corpus of every analysed system.
- [[2511.02104|Toward Objective and Interpretable Prosody Evaluation in TTS]] — The two-tier prosody evaluation framework that this paper extends to corpus scale without manual annotation and to segmental organisation.
- [[2301.02111|VALL-E]] — Cited among systems reporting near-human MOS, the motivation for asking where acoustic-phonetic fidelity still diverges.
- [[2304.09116|NaturalSpeech 2]] — Cited alongside VALL-E as evidence of near-human perceptual scores, which the paper argues hide phonetic deviations.
