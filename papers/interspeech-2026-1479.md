---
id: "interspeech-2026-1479"
title: "Perceptual and Acoustic Correlates of Racial Identity in Text-to-Speech Voices"
authors: ["Noah Khaloo", "Nicole Holliday", "Sarah Creel"]
organization: "University of California, San Diego / University of California, Berkeley"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS, evaluation]
architecture: []
conditioning: []
training: []
model_size: "not reported"
codec_used: "not reported"
datasets_train: ["not applicable (no TTS system trained)"]
datasets_eval: ["32 EasyPeasy AI TTS voices (8 per platform label: Black/White x Male/Female)", "Rainbow Passage (first six sentences)", "four vowel-targeting sentences (authors' own)"]
metrics: []
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/khaloo26_interspeech.html"
related_concepts: [subjective-evaluation]
related_papers: []
field_significance:
  level: "low"
  type: [empirical-benchmark]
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
> **Khaloo et al.** (University of California, San Diego / University of California, Berkeley) · [→ Paper](https://www.isca-archive.org/interspeech_2026/khaloo26_interspeech.html) · Demo: ? · Code: ?
>
> A listening study with 144 American English listeners shows that people assign a race to commercial TTS voices even when told the voices are synthetic, lean towards hearing them as White, and rate male voices heard as Black lower on several personality traits. An acoustic classifier then identifies the voice-quality features that separate voices heard as Black from voices heard as White.

## Problem

Listeners infer race from human voices, and American English listeners tend to judge voices that sound Black more negatively. Commercial TTS platforms now sell voices labelled by race and accent, but it is unclear whether listeners perceive those labels in fully synthetic speech, whether that perception triggers the same stereotyping, and which acoustic properties of the synthetic signal carry the cue. Prior work on synthetic voices disagrees: some studies report that listeners converge on race labels, others report that Black-sounding synthetic voices are hard to identify and that listeners default to "White".

## Method

The authors take voices from one commercial web TTS platform (EasyPeasy AI), synthesized on 2025-08-20. The platform does not disclose the underlying model or training data, and the authors build or modify no TTS system. Voices from the platform's "African American" accent tab with a Black person's picture count as platform-labelled Black, and voices from the "American" tab with a White person's picture count as platform-labelled White. A small norming study (n=11) agreed 100% with the platform's pictures. After 18 poor-quality voices were removed, 32 voices were sampled at random: eight each of Black Male, Black Female, White Male and White Female. Eight was the number of Black Male voices on the platform.

150 American English listeners were recruited on Prolific. Six did not finish, leaving 144. They were told that the voices were synthetic and heard audio only, normalized to 72 dB.
- **Personality block:** 16 voices, balanced by race and gender, read the first six sentences of the Rainbow Passage. Listeners rated friendliness, professionalism, competence, trustworthiness, pleasantness and funniness on 7-point scales, plus human-likeness.
- **Race block:** the other 16 voices read four sentences that target vowels known to differ between Mainstream American English (MAE) and African American English (AAE). The sentences avoid consonantal AAE features, so only vowel and voice quality can cue race. Listeners chose a race (Asian, Black, Hispanic/Latino, White), with age and region questions as distractors, and rated gender on a 7-point scale. There were 64 trials in total.

Perceptual race labels replace the platform labels. The authors run k-means with three clusters on each voice's percentage of "Black" responses, which gives White (about 0 to 20%), Ambiguous (about 20 to 50%) and Black (about 50 to 100%). Personality ratings are analyzed with per-trait linear mixed-effects models. The fixed effects are perceived race, participant ethnicity and human-likeness, and participant and voice are random intercepts. Female-sounding and male-sounding voices are modelled separately.

For the acoustic analysis, the authors extract VoiceSauce measures at 1-ms frames for each vowel token. The measures come from the Psychoacoustic Model of the Voice: F0, F1 to F4, formant dispersion, Residual H1*, H2*-H4*, H4*-H2kHz*, H2kHz*-H5kHz*, CPP, SHR and energy. Outliers are removed by median absolute deviation, and values are normalized within gender and centered by phonation type. Each vowel is split into onset, midpoint and offset, with a mean and a coefficient of variation per segment. A gradient boosted decision tree (XGBoost in R) then classifies voices heard as Black versus voices heard as White. Hyperparameters are grid-searched with speaker-level five-fold cross-validation, repeated 50 times. The final model uses 50 rounds, depth 4 and η = 0.1.

## Key Results

- **Perceived gender** agreed with the platform labels for 98.6% of male and 93.6% of female voices (§3.1).
- **Perceived race:** the Black cluster spans a wider range of "Black" response rates than the White cluster. The authors read this as more rater variability for Black-sounding voices and a general bias towards rating voices as White. Five of the nine Ambiguous voices were platform-labelled Black Female (§3.1).
- **Personality, female voices:** perceived race did not predict any trait (§3.2).
- **Personality, male voices:** voices heard as Black were rated less pleasant (β = -0.64), professional (β = -1.09), trustworthy (β = -0.53) and competent (β = -0.67), all p < .05. Friendliness and funniness did not differ. Participant ethnicity was not significant in any model (§3.2).
- **Human-likeness** positively predicted every personality trait for both genders (p < .01) (§3.2).
- **Acoustic classifier:** the authors trained it on male voices only, because excluding Ambiguous voices left too few Black Female voices. With 61 features, including one-hot vowel identity and an all-zero negative-control feature, mean test-fold accuracy was 65%. A reduced model using the 15 features with the highest gain reached 66% (§3.3, Figure 2). The paper does not report chance level, class balance, or the number of voices per class, so it is hard to judge the 65% figure.
- **Feature directions (figure readings, Figure 3):** voices heard as Black show lower CPP, H2*-H4* and H2kHz*-H5kHz* and higher F4. The authors call the lower Residual H1* across the whole vowel the most robust effect. Figure 4 shows F1 differences of about 100 Hz for /æ/, /ɛ/ and /i/, and F1 and F2 differences for one diphthong. The authors say these vowel differences match those reported between human MAE and AAE speakers (§3.3, §4).

## Novelty Assessment

The study design follows an earlier voice-assistant study cited as [9], whose method the authors adopt. The new elements are fully synthetic voices from a race-labelled commercial platform, listeners told in advance that the speech is synthetic, and human-likeness added as a predictor. The classifier and feature set are standard sociophonetic tools (VoiceSauce and XGBoost) and are not a methodological contribution. The main value is empirical: a controlled listener measurement of how race-labelled TTS voices are perceived and judged. The voice sample is small, and only one platform is tested.

## Field Significance

low — The paper shows that race cues in commercial TTS voices are perceptible to listeners who know the speech is synthetic. It also shows that those cues can trigger the same trait penalties for male voices that the authors' cited literature reports for human speech. It adds a cautionary social-perception data point to TTS evaluation, and it lists candidate voice-quality correlates (Residual H1*, CPP, high-frequency spectral tilt, F4) for anyone who studies or controls perceived identity in synthetic voices. Because it covers one undisclosed commercial system, 32 voices and a modest classifier, it gives evidence rather than a general account.

## Claims

- **supports:** Listeners attribute a racial identity to synthetic TTS voices even when they know the speech is synthetic, but the attribution is skewed towards the majority category.
  > *Evidence:* k-means on per-voice "Black" response rates yields distinct White, Black and Ambiguous clusters. The Black cluster is wider than the White one, and 5 of 9 Ambiguous voices were platform-labelled Black Female. *(§3.1)*
- **complicates:** Race-marked TTS voices can inherit the social stereotyping listeners apply to human voices, so naturalness-oriented evaluation does not capture all listener-side effects of a synthetic voice.
  > *Evidence:* male voices heard as Black were rated lower on pleasantness (β = -0.64), professionalism (β = -1.09), trustworthiness (β = -0.53) and competence (β = -0.67), all p < .05. Female voices showed no race effect. *(§3.2, Figure 1)*
- **supports:** Perceived human-likeness of a synthetic voice is associated with more positive listener attributions of personality traits.
  > *Evidence:* human-likeness was a significant positive predictor of all six personality ratings for both perceived genders (p < .01). *(§3.2)*
- **refines:** Perceived speaker race in synthetic speech is carried partly by vowel-independent voice-quality features, not only by vowel formants, but these features separate perceived categories only modestly.
  > *Evidence:* a speaker-level cross-validated gradient boosted classifier on VoiceSauce features reached 65% accuracy (66% with the top 15 features). Residual H1*, CPP, H2*-H4*, H2kHz*-H5kHz* and F4 ranked highest by gain, and chance level is not reported. *(§3.3, Figures 2-3)*

## Limitations and Open Questions

- **Single undisclosed platform.** All 32 voices come from one commercial web platform, and the underlying model and training data are not known. The findings describe these voices, not TTS systems in general. No TTS system is built or modified.
- **Small voice sample.** There are eight voices per platform label, and each listener heard each voice in only one block.
- **Platform race labels.** Voices were selected by the platform's accent tab and assigned picture. The analysis then switches to perceptual clusters, so the selected set may not cover the full range of race-marked synthetic voices.
- **Male-only acoustic model.** After Ambiguous voices were excluded, too few Black Female voices remained, so the classifier says nothing about female voices.
- **Uncalibrated classifier accuracy.** The paper reports 65% and 66% without chance level, class sizes or a confidence interval. Feature directions are read from figures without significance tests.
- **No human-voice control.** Comparisons with stereotyping of human voices rely on prior literature, not a matched condition in this study.
- **Listener population.** All listeners are American English speakers, and only the Black/White distinction is analyzed.
- **Manual analysis steps.** Phonation type, used for centering, was judged by the first author from spectrograms. The first author also excluded the 18 poor-quality voices.

## Wiki Connections

- [[subjective-evaluation|Subjective Evaluation]] — Uses a crowdsourced listening test with real listeners to measure perceived race, gender, human-likeness and personality traits of commercial TTS voices, extending listener evaluation beyond naturalness to social perception.
