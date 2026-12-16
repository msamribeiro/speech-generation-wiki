---
id: "interspeech-2026-0747"
title: "Application context in speech synthesis evaluation: A problem and a solution"
authors: ["Fritz Seebauer", "Markus Rothgänger", "Sven Wachsmuth", "Petra Wagner"]
organization: "Bielefeld University"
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
training: []
model_size: "not reported"
codec_used: "SNAC (evaluated system S4, Orpheus, only)"
datasets_train: ["Thorsten-Voice dataset 2022.10 (S1 Tacotron 2 + WaveNet and S2 VITS only; S3 and S4 pre-trained on unknown data)"]
datasets_eval: ["In-person listening study: 80 German native speakers, four interactive application tasks, physical mock apartment (n=40) vs VR digital twin (n=40)"]
metrics: []
code_available: false
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/seebauer26_interspeech.html"
related_concepts: [subjective-evaluation]
related_papers: ["1703.10135", "1609.03499", "2106.06103", "2406.04904", "2212.04356"]
field_significance:
  level: "moderate"
  type: [evaluation-contribution, empirical-benchmark]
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
> **Seebauer et al.** (Bielefeld University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/seebauer26_interspeech.html) · Demo: ✗ · Code: ✗
>
> An in-person listening study in which 80 German listeners rated four TTS systems inside four interactive application tasks. It shows that the application context shifts subjective ratings, and shifts them differently for different systems, and that ratings collected in a virtual reality digital twin of the test apartment are largely equivalent to ratings collected in the physical apartment.

## Problem

Subjective TTS evaluation is still dominated by single-scale absolute category ratings (MOS) of isolated sentences, presented in a "neutral" setting with no specified use case. The implicit justification is that quality is modular: a system's quality could be measured once and carried into any application. Prior work had shown that question framing, stimulus length and surrounding content can change ratings, and that conversational factors can outweigh system differences, but no study had rated the same systems across several applications within one crossed design, and beyond global "appropriateness" judgements. Ecologically valid in-situ testing is also expensive, and whether virtual reality can stand in for real application settings had not been tested for synthetic speech. The paper poses three research questions: do application factors change standard ratings (RQ1), does the change reach quality aspects tied to the synthesis system itself (RQ2), and does VR testing give statistically comparable results to real settings (RQ3).

## Method

**Participants and conditions.** 80 native German speakers were recruited as a convenience sample at the authors' university: 40 in a physical mock apartment built for interaction studies (16 male, 23 female, 1 non-binary) and 40 in a digital twin of that apartment (18 male, 21 female, 1 non-binary). The twin was built in Unreal Engine 5, using the engine's sound propagation and occlusion modelling at positions matching the physical playback devices, and presented through a Meta Quest 3 head-mounted display. In both conditions the participant's voice was captured with a wireless head-mounted microphone. Playback differed: headset audio in VR, loudspeakers in the physical apartment *(§3, §5)*.

**Tasks.** Each participant completed four tasks in the same fixed order: T1, a dialogue learning task (preparing for a fictitious test with the dialogue system's help); T2, a Wizard-of-Oz navigation task (finding 5 hidden objects in an order known only to the agent, guided by pre-recorded prompts); T3, a 5-minute free conversation; and T4, listening to a pre-synthesized short story while stationary. Following a dialogue-system taxonomy, the tasks cover task-oriented, conversational and question-and-answer use *(§3)*.

**Systems.** Four TTS systems were rotated across tasks in a Latin square between participants: S1, Tacotron 2 with a WaveNet vocoder; S2, VITS; S3, Auralis, a commercial variant of XTTS-v2; and S4, Orpheus, an LLM-based TTS system that predicts SNAC codec tokens. S1 and S2 were trained on the Thorsten German dataset; S3 and S4 were pre-trained German models with unknown training data. The authors treat separating voice from architecture as secondary to the study. The interactive tasks used a locally hosted cascade of Whisper ASR, a Gemma LLM and the rotated TTS system, with barge-in and separate conversation-history tracking; mean user-to-system turn transition was 1.07 s *(§3)*.

**Ratings.** After each task, participants rated the system on Overall quality and Listening effort (one item each) and on Naturalness, Pleasantness, Speech melody (Intonation), Audio artefacts (Audio quality), Extraversion and Negative emotion (two items each), all on 100-point visual scales anchored at 20% and 80%. They also completed the short User Experience Questionnaire (UEQ-S), which gives pragmatic and hedonic scores *(§3)*.

**Analysis.** A Bayesian multivariate hierarchical model, fitted with brms (Hamiltonian Monte Carlo), predicts all rating dimensions jointly from sum-coded task, system and their interaction, with participant random effects and a shared residual covariance (LKJ(2) prior on correlations). Priors are weakly informative: intercepts N(50, 20), informed by range-equalizing bias in MOS, and effects N(0, 10), with scales informed by system and listener variation in the BVCC data. A second model replaces task with the VR or physical condition to address RQ3. Convergence diagnostics are reported as R-hat ≤ 1.01, bulk ESS ≥ 1800 and tail ESS > 1400. Equivalence is tested with a Region of Practical Equivalence (ROPE) analysis at two a priori widths: ±5 points (a 10-point band, a minimal meaningful change on a 100-point scale) and ±10 points (a 20-point band, one step of a 5-bin ACR scale) *(§3.1, §4.1)*.

## Key Results

All results are 95% credible intervals (CrIs) or HDIs of posterior differences on the 100-point scales; there are no MOS, WER or similarity numbers.

**Main effects of task (RQ1).** Against the ±10 ROPE, the navigation task T2 was rated higher on Overall quality than T1 (CrI [12.34, 21.33]) and T3 ([10.04, 18.90]), and higher on Listening effort than T4 ([9.921, 19.421]). Under the ±5 ROPE, the text also reports higher T2 ratings on Intonation over T1 ([-16.396, -7.521]) and T3 ([-14.973, -6.073]), and on Naturalness over T1 ([-15.436, -7.817]) and T3 ([-11.863, -4.202]). It also reports a Naturalness difference between T4 and T1 ([-12.172, -4.401]). The printed signs of these ±5 intervals are negative while the text describes T2 as rated higher, so the sign follows the paper's contrast coding, which is not spelled out. Other task differences were inconclusive *(§4.1, Figure 2)*.

**Task-by-system interactions (RQ1 and RQ2).** Eight contrasts have HDIs fully outside the ±10 ROPE (Table 1). They cover Listening effort (T1 - T4 × S3 - S2, [-37.821, -10.692]), Intonation (five contrasts, e.g. T2 - T4 × S3 - S4, [-39.721, -12.948]), Audio quality (T1 - T4 × S3 - S4, [7.913, 32.093], 0.029% ROPE overlap) and Pleasantness (T3 - T1 × S1 - S2, [11.745, 38.382]). Seven of the eight involve S3 (Auralis). The gap between two systems on a dimension can therefore change by well over 10 points depending on the application. The UEQ pragmatic and hedonic scales, and Extraversion in most contrasts, were fully equivalent across tasks for all systems. Naturalness was equivalent in 5 and Negative emotion in 3 of 36 contrasts, but some Naturalness interactions fall fully outside the ±5 ROPE, e.g. T1 - T3 × S4 - S1, [-25.73, -2.81] *(§4.1, Table 1)*.

**VR vs physical setting (RQ3).** Averaged over systems, every dimension's HDI lies fully (100%) within the ±10 ROPE. Within ±5, overlap is 65% for Negative emotion, 89% for Listening effort and 90% for Audio quality, so these three are not established as equivalent at the stricter width *(§4.2, Figure 3)*. Per system, results are less clear. At ±5, only UEQ-Hedonic ([-5.31, 3.90]) and UEQ-Pragmatic ([-6.32, 5.24]) for S4, and Extraversion for S4 ([-5.77, 5.09]) and S2 ([-6.29, 4.54]), are fully equivalent. No per-system difference falls fully outside the equivalence region: overlap is at least 26% (Naturalness, S4), with a median of 75% *(§4.2)*.

**Effect magnitude.** The authors conclude that application effects can exceed 20 points on a 100-point scale. They describe this as larger than the listener-specific variation reported in their earlier participant-factor study *(§5)*.

## Novelty Assessment

The contribution is an experimental design, not a model. Prior context studies varied question wording, stimulus length or content, or compared one dialogue setting with a neutral online test. This study crosses four TTS systems with four interactive applications within subjects, in person, and measures system-specific effects on many rating dimensions at once. The design isolates the task-by-system interaction, which is the quantity that matters for system comparisons. The Bayesian multivariate model with a priori ROPE widths lets the paper claim equivalence as well as difference, which a frequentist significance test would not. The VR digital-twin comparison is, by the authors' account, the first such test for synthetic speech. The systems are not the object of study: two were trained on a single German dataset and two are commercial pre-trained models with unknown data, so voice, data and architecture are confounded across S1 to S4. The findings concern evaluation methodology, not system quality.

## Field Significance

moderate — The paper directly tests the assumption behind context-free TTS listening tests, that a system's rating can be measured once and carried into any application, and finds evidence against it. Gaps between systems on intonation, audio quality, pleasantness and listening effort change by more than 10 points across applications, while UEQ scales and perceived extraversion stay stable. The VR result gives a practical route to application-specific testing at lower cost than building physical environments. The evidence comes from one German-speaking convenience sample, four specific systems and a fixed task order, so it shows that context effects can be large rather than establishing how large they are in general.

## Claims

- **complicates:** Subjective quality ratings of synthetic speech are not independent of the application in which listeners hear it, and the effect of the application differs between systems, so system comparisons made without a specified context can change in size or direction once a use case is fixed.
  > *Evidence:* Eight task-by-system contrasts have 95% HDIs fully outside a ±10-point ROPE on 100-point scales, e.g. the change in the S3 - S2 Listening-effort gap between the learning and story tasks has CrI [-37.821, -10.692], and the S3 - S4 Intonation gap between navigation and story tasks has CrI [-39.721, -12.948]. Seven of the eight contrasts involve the XTTS-v2-based system S3. *(§4.1, Table 1)*
- **refines:** Context sensitivity in TTS ratings depends on the quality dimension: prosody-, signal- and effort-related scales shift with the application in a system-specific way, while broad usability judgements and perceived voice personality stay comparatively stable.
  > *Evidence:* Interactions fully outside the ±10 ROPE occur only for Intonation, Audio quality, Pleasantness and Listening effort. UEQ pragmatic and hedonic scales, and Extraversion in most contrasts, are fully equivalent across tasks. Naturalness is equivalent in 5 of 36 contrasts, but one Naturalness interaction (T1 - T3 × S4 - S1, CrI [-25.73, -2.81]) lies fully outside the ±5 ROPE. *(§4.1, §5, Table 1)*
- **complicates:** The interactive task itself can shift absolute ratings of a synthesis system by a margin comparable to one category on a five-point scale.
  > *Evidence:* Averaged over systems, the Wizard-of-Oz navigation task was rated higher on Overall quality than the learning task (CrI [12.34, 21.33]) and the free-conversation task (CrI [10.04, 18.90]), and higher on Listening effort than the story-listening task (CrI [9.921, 19.421]). Task order was fixed, so these task effects are not separated from order effects. *(§3, §4.1)*
- **supports:** Evaluating synthetic speech inside a virtual-reality replica of an application setting can yield ratings practically equivalent to in-person evaluation in the physical setting, at least at a coarse equivalence margin.
  > *Evidence:* Between 40 VR and 40 physical-apartment participants, the posterior rating differences of all ten dimensions lie 100% within the ±10 ROPE when averaged over systems. Within ±5, overlap drops to 65% (Negative emotion), 89% (Listening effort) and 90% (Audio quality), and per-system differences are mostly inconclusive at ±5, with a minimum overlap of 26% and a median of 75%. *(§4.2, Figure 3)*

## Limitations and Open Questions

> [!warning] Task order was fixed, not counterbalanced
> All participants completed T1 to T4 in the same order, with only the system assignment rotated by Latin square. Task effects, including the higher ratings for the navigation task T2, cannot be separated from order, practice or fatigue effects. The task-by-system interactions are less exposed, because systems were rotated within each task position.

- **Systems confound voice, data and architecture.** S1 and S2 use one German dataset; S3 and S4 are commercial pre-trained models with unknown data and different voices. The study shows that system gaps depend on context, but not which property of a system drives this. The paper treats voice vs architecture as secondary.
- **Sample and language.** One convenience sample of 80 German native speakers at one university, split into two groups of 40 for the VR comparison. Generalization to other languages, listener populations and crowdsourced settings is untested.
- **VR equivalence is conditional.** Equivalence is clear only at ±10 points, which the authors equate with one step of a five-point scale. At ±5, Negative emotion, Listening effort and Audio quality are not established as equivalent, and most per-system contrasts are inconclusive. The authors attribute the Listening-effort and Audio-quality differences to the different playback devices (headset vs loudspeakers). Negative emotion has no explanation.
- **Text inconsistencies.** §4.2 and Figure 3 place every dimension, Negative emotion included, fully within the ±10 ROPE. The Discussion states that all aspects "but Negative emotion" are equivalent at ±10. The signs of the ±5 task contrasts for Intonation and Naturalness are negative although the text describes T2 as rated higher, and the contrast direction is not defined.
- **Overall quality is inconclusive for interactions.** No Overall-quality interaction falls outside the ±10 ROPE, and none is shown to be equivalent either, so the most commonly used scale is left undetermined.
- **No objective or MOS-style anchor.** The study gives no conventional isolated-sentence MOS for the four systems, so it cannot directly compare context-free and in-context rankings.
- **Not released.** No code, data or rating materials are linked.

## Wiki Connections

- [[subjective-evaluation|Subjective Evaluation]] — Provides in-person, in-context human ratings of four TTS systems across four applications, with VR and physical groups, and evidence that application context shifts system gaps on several rating dimensions.
- [[2406.04904|XTTS]] — Evaluated system S3 is Auralis, a commercial variant of XTTS-v2 (pre-trained German model, unknown data); it appears in seven of the eight context-dependent system contrasts.
- [[2106.06103|VITS]] — Evaluated system S2, trained by the authors on the Thorsten German dataset.
- [[1703.10135|Tacotron]] — Cited for evaluated system S1, described in the paper as Tacotron 2 with a WaveNet vocoder trained on the Thorsten German dataset.
- [[1609.03499|WaveNet]] — Vocoder of evaluated system S1.
- [[2212.04356|Whisper]] — Uses Whisper as the ASR front end of the cascaded dialogue system in the interactive tasks.
