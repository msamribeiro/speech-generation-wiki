---
id: "interspeech-2026-3075"
title: "Should Robots Sound more like Machines than like Humans? User Expectations Affect the Perception of Prosody in TTS Voices"
authors: ["Ha Eun Shim", "Paige Tuttösí", "Olivia Yung", "Ivan Fong", "Sara Ng", "Angelica Lim", "Yue Wang", "H. Henny Yeung"]
organization: "Simon Fraser University / University of Massachusetts Amherst"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS, evaluation]
architecture: [flow-matching]
conditioning: [text-conditioned]
training: [fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["Single-speaker prosodic-contrast recordings by a female native English speaker (fine-tuning data from the authors' prior work)"]
datasets_eval: ["40 custom sentences: 'Direct Address' and 'List' comma-contrast pairs plus tense/lax vowel fillers"]
metrics: []
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/shim26_interspeech.html"
related_concepts: [subjective-evaluation]
related_papers: ["2309.03199", "interspeech-2025-2159", "2025.conll-1.9", "2506.23367"]
field_significance:
  level: "low"
  type: [empirical-benchmark]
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
> **Ha Eun Shim et al.** (Simon Fraser University / University of Massachusetts Amherst) · [→ Paper](https://www.isca-archive.org/interspeech_2026/shim26_interspeech.html) · Demo: ? · Code: ?
>
> A preregistered listener study with 160 participants showing that making a TTS robot voice sound more machine-like, a voice-quality change unrelated to prosodic boundary cues, improved listeners' detection of comma boundaries in syntactically ambiguous sentences, while flattening pitch did not change comprehension.

## Problem

Work on TTS voices for social robots usually treats prosodic features (pitch variation, intonation) and indexical features (voice quality, timbre, perceived identity) as matters of user experience, measured with questionnaires such as MOS-X or Godspeed, and treats intelligibility as a separate question measured by transcription accuracy. Prosody, however, carries meaning in syntactically ambiguous sentences: "She has to pull Bart" and "She has to pull, Bart" contain the same words and differ only in the prosodic boundary that a comma marks. The authors ask whether pitch variation and machine-like voice quality in a TTS voice change how listeners resolve such comma-dependent ambiguities, and whether questionnaire ratings track those comprehension effects.

## Method

**Stimuli.** Two sentence types taken from earlier studies, "Direct Address" (DA, e.g. "She has to pull, Bart.") and "List" (e.g. "The mom drove her kids, Eugene, and Adele."), each occur in With Comma and Without Comma pairs that share the same words. Filler pairs follow the same frames but contrast a tense and a lax vowel ("heat" vs "hit"; "dock" vs "duck") and use the With Comma prosody. Six experimental pairs and four filler pairs per sentence type give 40 unique sentences per participant (§2.1, Table 1).

**Voice conditions.** All stimuli were synthesized with a Matcha-TTS model (a conditional flow-matching acoustic model) fine-tuned in the authors' earlier work on recordings by a female native English speaker reading sentences that contrast the target prosodic forms, so that the model marks comma-related boundaries. The fine-tuned model's output is the **Human-like Affective** voice. The other three conditions are signal-level edits of that output in Praat Vocal Toolkit: **Monotonic** voices use "Change pitch median and variation" set to 40% (described as a forty percent reduction in pitch height and variation); **Machine-like** voices use a "Delay" effect of 0.02 s with an amplitude of 0.5 Pa to give a robotic voice quality; **Machine-like Monotonic** applies both. Pause durations and pitch contours that cue the boundary are therefore identical across the Human-like and Machine-like voices (§2.2, §4).

**Procedure.** In a roughly 30-minute online session each participant heard a single voice condition (between-subjects). In a "robot training" task, a robot avatar spoke a sentence while the participant saw a target and a non-target picture; the participant judged whether the avatar's utterance matched the target picture (button press) and then repeated or corrected the sentence aloud. Written text was never shown (§2.3.1, Figure 1). Afterwards participants answered two AI-familiarity questions and six 0 to 10 ratings: four MOS-X2 items (Intelligible, Natural, Prosodic, Sociable) and two Godspeed perceived-intelligence items (Competent, Intelligent) (§2.3.2, Table 2).

**Participants and analysis.** 160 native English speakers from the United States or Canada were recruited on Prolific (aged 19 to 30, mean 25.34, SD 3.18; 91 female, 68 male, one undisclosed), 40 per voice condition; the sample size follows a G*Power estimate of n = 154 for 95% power based on a prior pitch-degradation study (§2.4). The primary task analysis was preregistered. Match/mismatch responses were modelled with a mixed-effects logistic regression on Picture Match, Voice Condition (three contrasts: affective vs monotonic, human-like vs machine-like, and congruent vs incongruent pairings of intonation and voice quality), Comma, and all interactions, evaluated with Type III likelihood-ratio tests. Questionnaire ratings were modelled with a cumulative link model on AI familiarity, Voice Condition, Question Item and the Voice Condition × Question Item interaction (§3).

## Key Results

**Robot training task (Table 3, robot training panel).** The omnibus model gives a strong effect of Picture Match (χ² = 318.13, p < .001), Comma (χ² = 225.8, p < .001) and Picture Match × Comma (χ² = 458.47, p < .001). Voice Condition alone (χ² = 7.57, p = .056) and Voice Condition × Comma (χ² = 7.68, p = .053) are marginal, Picture Match × Voice Condition is not significant (χ² = 4.97, p = .17), and the three-way Picture Match × Voice Condition × Comma interaction is significant (χ² = 9.93, p = .019). Contrast analysis of this interaction shows that Human-like voices differed from Machine-like voices (β = -0.51, SE = 0.22, z = -2.29, p = .022), and Incongruent from Congruent voices to a smaller degree (β = 0.44, SE = 0.22, z = 1.99, p = .046) (§3.1).

Read with Figure 2, listeners were usually correct on Without Comma sentences and much less accurate on With Comma sentences: they often failed to hear the comma boundary. The authors report that Machine-like voices yielded higher accuracy in the With Comma condition, whereas the affective vs monotonic pitch contrast did not change comprehension. Figure 2 plots model estimates with 95% confidence intervals but prints no numeric values; the authors note near-ceiling performance in the Without Comma condition (§3.1, §4, Figure 2).

**Questionnaire (Table 3, questionnaire panel).** AI familiarity predicted more positive ratings (χ² = 88.02, p < .001) and the six items differed in mean rating (χ² = 210.35, p < .001), but neither Voice Condition (χ² = 6.24, p = .10) nor Voice Condition × Question Item (χ² = 14.03, p = .52) was significant. In uncorrected post-hoc comparisons (Figure 3), affective voices were rated as more natural than monotonic voices (p < .01), and human-like voices were marginally rated as more intelligent than machine-like voices (p = .064). No per-condition mean ratings are printed (§3.2, Figure 3).

The combined picture is a dissociation: the pitch manipulation moved the naturalness rating but not comprehension, while the voice-quality manipulation moved comprehension of comma boundaries but not the questionnaire ratings (only a marginal drop in perceived intelligence).

## Novelty Assessment

No new TTS model or metric is proposed; the stimuli come from the authors' previously fine-tuned Matcha-TTS and two standard Praat edits, and the sentence types come from earlier work. The contribution is an empirical finding: an indexical change that leaves the boundary cues untouched (a machine-like delay effect) altered listeners' parsing of prosodic boundaries, which the authors interpret as an expectation effect about what a robotic voice is "trying" to say. Pairing a picture-matching comprehension measure of prosodic disambiguation with standard MOS-X2/Godspeed ratings in one preregistered between-subjects design is a modest methodological step; the paradigm itself (picture matching with spoken corrections in a robot-training framing) is used as an instrument rather than proposed as a reusable benchmark.

## Field Significance

low — The paper is a perception study with one fine-tuned TTS voice, one speaker and four signal-processed variants, and it provides a cautionary data point for TTS evaluation: listener comprehension of prosodic structure can depend on voice-quality cues that are acoustically unrelated to the structure, and questionnaire ratings of the same voices did not reflect that comprehension difference. It refines how intelligibility of expressive or robotic TTS voices can be measured beyond word-level transcription, but its effects are moderate in size and come from a narrow stimulus set.

## Claims

- **complicates:** Questionnaire-based quality ratings of synthetic voices can diverge from listeners' comprehension of the prosodic structure those voices convey, so naturalness or intelligibility ratings do not substitute for task-based tests of prosodic disambiguation.
  > *Evidence:* Reducing pitch variation by 40% raised no comprehension difference but lowered the naturalness rating (post-hoc p < .01), while a machine-like voice-quality edit changed comma-boundary comprehension (Human-like vs Machine-like contrast in the three-way interaction, β = -0.51, p = .022) with no significant Voice Condition effect on the six MOS-X2/Godspeed ratings (χ² = 6.24, p = .10). *(§3.1, §3.2, Table 3, Figure 3)*
- **supports:** Listeners' interpretation of prosodic boundaries in synthetic speech is shaped by expectations triggered by the voice's perceived identity, not only by the acoustic boundary cues themselves.
  > *Evidence:* Machine-like voices, created with a Praat delay effect that left pause duration and pitch contours identical to the human-like voices, yielded higher accuracy on With Comma sentences; the authors attribute this to listeners assuming robotic voices intend the boundary or listening more carefully. *(§3.1, §4, Figure 2)*
- **complicates:** Even TTS voices fine-tuned to mark comma-related prosodic boundaries leave many such boundaries undetected by listeners, so word-level intelligibility can overstate how well synthetic speech conveys sentence structure.
  > *Evidence:* With a Matcha-TTS voice fine-tuned on recordings contrasting the target prosodic forms, listeners were mostly correct on Without Comma sentences but frequently judged With Comma utterances as lacking the boundary (Picture Match × Comma, χ² = 458.47, p < .001). *(§2.2, §3.1, Table 3, Figure 2)*
- **complicates:** Global pitch variation, though perceived as more natural, did not by itself improve listeners' recovery of comma-marked syntactic structure from synthetic speech.
  > *Evidence:* The affective vs monotonic contrast (40% reduction in pitch median and variation) had no reported effect on picture-matching accuracy, while affective voices were rated more natural. *(§3.1, §3.2, §4, Figure 3)*

## Limitations and Open Questions

The design is between-subjects with 40 listeners per voice, chosen so that each participant keeps a consistent expectation of one avatar; the authors note that TTS voice work usually uses within-subjects comparisons and plan multi-avatar designs (§4). All four voices derive from one fine-tuned Matcha-TTS model and one female speaker, and the manipulations are post-hoc Praat edits (a 40% pitch-variation reduction and a 0.02 s delay effect), so the results speak to these specific signal changes rather than to machine-like or monotonic voices in general. Affective speech was operationalized as pitch variation only, leaving out intensity and duration (§1.2).

The mechanism is unresolved: the authors cannot separate an expectation bias (robotic voices are assumed to intend the boundary) from increased listening effort toward a "less intelligent" voice, and they call for listening-effort measures (§4). Near-ceiling accuracy in the Without Comma condition limits what can be concluded there. The questionnaire analysis departs from the preregistered plan (§3), the post-hoc comparisons are uncorrected, and several voice effects in the omnibus model are only marginal (p = .053 to .064). The stimulus set is small (six experimental pairs per sentence type) and restricted to young native English listeners in North America. Participants' spoken corrections were recorded but are not analysed in this paper.

## Wiki Connections

- [[subjective-evaluation|Subjective Evaluation]] — Pairs a human picture-matching comprehension task with MOS-X2 and Godspeed ratings from 160 listeners and shows the two measures dissociate for the same TTS voices.
- [[2309.03199|Matcha-TTS]] — The flow-matching TTS model, fine-tuned for comma-related prosodic contrasts, that synthesized all stimuli; its output is the Human-like Affective condition.
- [[interspeech-2025-2159|Generating Consistent Prosodic Patterns from Open-Source TTS Systems]] — The authors' earlier work that fine-tuned Matcha-TTS to produce the DA and List comma contrasts and supplied the stimulus types used here.
- [[2025.conll-1.9|Linguistic Analysis of Intonational Phrasing in TTS]] — Cited as evidence that TTS systems still struggle with the prosodic phrasing cues listeners use to resolve sentence structure, which motivates the study.
- [[2506.23367|You Sound a Little Tense]] — Related work by overlapping authors on tense/lax vowel duration in clear TTS, the basis of the tense/lax filler items.
