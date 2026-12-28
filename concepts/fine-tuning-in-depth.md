---
concept: fine-tuning
render_type: in-depth
title: "Fine-Tuning Foundation Models for Speech Generation: In Depth"
source_digest_date: 2026-12-20
paper_count: 21
generation:
  schema_version: 2
  date: "2026-12-25"
  stage: render
  mode: full
  runtime: codex
  provider: openai
  agent: speech-generation-render-agent
  model: "gpt-5"
  commit: "320cbc5"
---

For the concise view, see [[concepts/fine-tuning|Fine-Tuning Foundation Models for Speech Generation]]. This page compares language, voice, task and domain adaptation. The underlying evidence is in `wiki/_claims/fine-tuning.yaml`.

## Findings at a Glance

- Adapter-based tuning can improve target-language and target-speaker behavior while preserving more of a pretrained lightweight TTS model than full fine-tuning, but the result has been demonstrated in only one GAN-based system.
- Fine-tuning strategy and pretraining coverage are coupled: adaptation deteriorates sharply when the target-language pretraining set lacks speaker diversity.
- Adapter placement matters because the acoustic model and vocoder influence different, overlapping aspects of pronunciation, identity, and waveform realization.
- Updating more modules does not guarantee a better overall adaptation: increased speaker similarity can coincide with worse accent nativeness.
- Parameter count alone does not explain adaptation quality; where capacity is inserted and what the frozen backbone already represents are equally important.
- The current evidence cannot separate target-language speaker diversity from total data volume, recording variability, or language coverage.
- Automatic naturalness, similarity, and pronunciation proxies are useful diagnostics but do not replace listening tests for the proposed adapted voices.
- Training examples need to match the final task in length, format and speaker conditions.
- A model can learn a new role while losing some general conversational skills.

## Scope

The review covers 21 distinct papers published through September 30, 2026. Seven of the twelve claims have strong support. The other five remain preliminary. They cover multilingual synthesis, synthetic supervision, listener preferences, spoken dialogue and assistive voice conversion. The early [[2508.18006|adapter study]] compares module placement within a single lightweight GAN model. Later studies vary architecture, language coverage and listener protocols, which limits direct numerical comparison.

## Research Landscape

Three decisions shape the comparisons below. Which weights can change? Where does the model represent the desired skill? What did pretraining already teach it?

The first axis is **update scope**. Full fine-tuning changes every model parameter and offers the greatest nominal capacity, but it can overwrite representations that support the original speakers or languages. Parameter-efficient fine-tuning freezes most of the model and inserts a smaller trainable path. In the represented system, bottleneck adapters are placed throughout the acoustic model and convolutional adapters throughout the vocoder. This limits the number of parameters changed and constrains how far adaptation can move the backbone.

The second axis is **module placement**. Acoustic-model updates can affect phoneme processing, alignment, duration, pitch, and latent acoustic prediction. Vocoder updates operate closer to the waveform and may alter timbre and signal realization. The study's ablations imply that these modules do not divide speaker and language information cleanly. Instead, placement changes the operating point among identity, pronunciation, and naturalness.

The third axis is **pretraining support**. Fine-tuning does not create a capability from nothing. A frozen or partially frozen system can only reuse structure available in its backbone, and the quality of that structure depends on the speakers and languages seen during pretraining. The choice of data matters here. In this experiment, an efficient update cannot compensate fully for inadequate target-language coverage.

This comparison of update strategies should not be confused with the broader [[concepts/speaker-adaptation|Speaker Adaptation]] literature. That concept contains evidence for LoRA, speaker vectors, prompting, continuous generators, and other personalization routes. Those results motivate comparison targets, but they are not direct evidence in this adapter comparison.

## What the Research Shows

### Adapters versus full updating

**Current assessment:** Adapter-based fine-tuning can preserve existing TTS capability while improving target-speaker and target-language adaptation relative to full fine-tuning, but the claim remains emerging and architecture-specific.

The represented experiment compares a frozen lightweight backbone with trainable adapters against full-model updating. In its language-adaptation setting, the adapter configuration reports better automatic naturalness, signal quality, and speaker similarity than full fine-tuning. The result supports the basic retention argument: constraining an update can reduce catastrophic forgetting and prevent the model from over-specializing to limited adaptation data ([[2508.18006|Unseen Speaker and Language Adaptation with Adapters]]).

That interpretation is stronger than simply observing that fewer parameters work. The adapter system adds roughly ten percent of the backbone's parameter count, but parameter efficiency is not itself proof of retention. The useful evidence is comparative: the constrained update preserves a better balance of measured capabilities under this experiment. Full fine-tuning has more capacity, yet that capacity can be harmful when data is narrow and previously useful representations are overwritten.

The result does not establish an architecture-independent preference. The backbone is small, GAN-based, and proprietary. Larger codec language models, flow-matching systems, diffusion generators, and transformer acoustic models distribute language and speaker information differently. They also use different forms of parameter-efficient tuning, including LoRA, prefix or prompt tuning, partial unfreezing, and task-specific projection layers. A matched replication would need the same adaptation data, optimization budget, checkpoint-selection rule, and perceptual evaluation across update strategies.

**What would change confidence:** independent studies reproducing the adapter advantage on unrelated generator families, especially with human evaluation and matched trainable-parameter or compute budgets.

### Placement determines the adaptation target

**Current assessment:** Which modules receive adapters can be as important as whether adapters are used, because module placement changes the balance among identity, pronunciation, and acoustic quality.

The paper compares acoustic-model and vocoder placements. Vocoder-only adaptation provides the most balanced result in one speaker-transfer direction, while adapting both the acoustic model and vocoder increases speaker similarity but substantially worsens the pronunciation-related proxy. Reducing the number of vocoder adapter blocks also degrades reported performance. Together, these ablations show that adapter capacity is not interchangeable across a speech pipeline ([[2508.18006|Unseen Speaker and Language Adaptation with Adapters]]).

The safest interpretation is functional rather than anatomical. It would be too strong to conclude that language-independent speaker identity universally resides in the vocoder. The experiment shows that, in this backbone, waveform-side adaptation has an outsized effect on the measured balance. The acoustic model still contributes to speaker similarity, and updating it can pull pronunciation or accent toward the limited adaptation distribution. Other architectures may place identity in codec prompts, speaker encoders, flow conditioning, residual streams, or multiple layers.

This result has a practical consequence for ablation design. Comparing “adapter tuning” with “full fine-tuning” is incomplete unless the study reports placement, density, capacity, and which non-adapter parameters remain trainable. Two configurations with the same trainable-parameter count can act on very different functions.

**What would change confidence:** layer- and component-level interventions across several backbones, with direct measurements of identity, pronunciation, prosody, and retained base-language behavior.

### Speaker diversity supports transfer

**Current assessment:** Cross-lingual adaptation depends strongly on target-language pretraining coverage, and speaker diversity is a plausible driver, but the current experiment does not isolate diversity from data volume.

When target-language pretraining is reduced from a multi-speaker corpus to one speaker, the represented system degrades severely across its reported measures. The result supports a familiar transfer principle: a backbone trained on varied speakers is more likely to learn language structure that can be recombined with a new identity. A single-speaker target-language model can entangle pronunciation, voice, channel, and prosody so tightly that a later adapter has little reusable structure ([[2508.18006|Unseen Speaker and Language Adaptation with Adapters]]).

The cluster remains emerging because the ablation changes more than one variable. A multi-speaker corpus typically also changes total hours, phonetic coverage, recording conditions, expressive range, and annotation diversity. The evidence therefore establishes that the richer pretraining condition matters; it does not quantify how much improvement comes uniquely from the number of speakers.

This distinction matters for resource allocation. If total hours dominate, a project might prefer deeper recordings from fewer speakers. If identity diversity is causal, collecting more speakers at fixed hours could be better. If phonetic or channel variation drives the gain, speaker count may merely be a proxy. A controlled factorial study is required before turning “more speakers” into a universal recipe.

**What would change confidence:** experiments holding language, total hours, recording quality, transcript coverage, and model capacity constant while varying speaker count and demographic or acoustic diversity.

### Metrics bound the conclusion

**Current assessment:** The study's automatic metrics support within-experiment comparison, but they do not establish perceptual superiority of adapter-tuned voices.

The evaluation combines predicted naturalness, signal-quality measures, speaker-embedding similarity, and a phoneme-substitution proxy for accent nativeness. The pronunciation proxy is externally compared with historical human rankings, which makes it more informative than an unvalidated heuristic. Even so, the proposed adapted systems are not evaluated with a dedicated MOS, MUSHRA, similarity, or accent listening test.

Each automatic measure observes a restricted projection. A speaker encoder can reward similarity in its embedding space while missing identity traits or expressive suitability. A predicted MOS model can respond to signal cleanliness without matching listeners' naturalness preferences. A phoneme-based accent proxy captures substitutions but may not reflect rhythm, intonation, or socially perceived accent. The apparent trade-off between identity and accent is therefore meaningful as a diagnostic result, but its perceptual size remains uncertain.

This limitation does not invalidate the adapter comparison. It narrows it. The evidence supports a promising measured balance under one protocol and motivates a listening study; it does not justify claiming that users would prefer the adapter system in every condition.

**What would change confidence:** preregistered listening tests that separately assess naturalness, identity, accent nativeness, intelligibility, and retention on the original languages and speakers.

### Fine-tuning cannot replace pretraining

**Current assessment:** Parameter-efficient tuning is a mechanism for redirecting existing capability, not a substitute for representative pretraining.

The two adapter findings reinforce each other. Adapters reduce destructive updates, but freezing a backbone also limits what can be repaired. When target-language speaker coverage is inadequate, the system lacks a sufficiently reusable representation for an adapter to recombine. Increasing adapter capacity may then improve fit to the adaptation sample while worsening retention or pronunciation.

This interaction explains why fine-tuning results should report both the update method and the source checkpoint. An apparently strong adapter can benefit from broad multilingual, multi-speaker pretraining; an apparently weak adapter may be constrained by a narrow backbone. Without matched pretraining, comparisons among fine-tuning methods confound the quality of the starting representation with the update rule.

The represented study provides one concrete example of this boundary rather than a complete theory. Its value lies in connecting adapter choice to the data distribution that made adaptation possible.

## Where Findings Disagree

The early adapter study and the later low-rank experiments used different voices and training data. Their results leave the following questions open.

### Is the adapter advantage general?

The experiment favors adapters on most reported dimensions, but full fine-tuning performs better on one pronunciation-related measure. This is not evidence that either method is universally superior. It shows different operating points under limited data. Full updating may become preferable with more adaptation data, stronger regularization, rehearsal, or a backbone whose target capability is genuinely absent.

### Where is speaker identity represented?

Vocoder adapters have an outsized effect in this GAN pipeline, but adapting the acoustic model also changes similarity and accent. The evidence supports distributed, module-sensitive identity information rather than a clean universal division between linguistic and speaker components.

### Is speaker diversity the causal factor?

The richer multi-speaker pretraining condition wins decisively, but speaker count is confounded with corpus volume and variability. The claim is therefore phrased as a strong dependency on coverage with speaker diversity as a leading explanation, not as a settled scaling law.

### Do automatic gains reflect listener preference?

The metrics provide reproducible diagnostics and consistent within-study comparisons. They cannot determine whether listeners perceive the same ordering or accept the identity–accent trade-off. This is an evaluation boundary, not a contradiction in the numeric results.

## How the Field Is Changing

### What survives a change of task?

A low-rank adapter changes a small set of weights while leaving the base model fixed. In [[2606.26618|the Khmer and Korean study]], the researchers mixed about four hours of Khmer with Korean speech. Updating 1.51% of the parameters raised the Khmer listener score from 3.85 to 4.23. The largest gain was in prosody. This result depends on the base model and the particular language mix.

Data preparation changes the task the model learns. In [[interspeech-2026-1227|the instruction rewriting study]], reviewers saw meaning drift in 40.4% of unrestricted rewrites. Preserving roles, sentence patterns and required attributes cut that rate to 15.4%. A fluent paraphrase can still turn a request to speak into a description of the requested action.

### Choosing the scope of an update

Start with the error the user hears. A misplaced sound may need a different text representation. A voice that drifts after a minute may need longer examples. Updating more parameters can hide the difference between those problems. The following comparisons separate the data, the training schedule and the test conditions.

### Pronunciation and context length

[[interspeech-2026-2055|The Korean adaptation experiment]] used 12.75 hours of KSS recordings. Switching from letters to phonemes reduced character error from 4.74% to 3.74%. Marking how a nasal sound changes at the end of a syllable brought it down to 3.30%. This comparison keeps the backbone fixed. A change to the input explains part of what could otherwise look like a model capacity problem.

Length creates another mismatch. [[2610.00658|Balalaika-Longform]] compared training on short and long examples. At about 1,200 words, several systems made far fewer errors after training on long passages. Include failed attempts in the denominator. A checkpoint that finishes only the easiest examples can look unusually strong if the evaluator drops every incomplete recording.

### Synthetic supervision and competing objectives

A teacher can supply many performances of the same words. [[interspeech-2026-2018|CraftTTS]] generated alternatives with stress and tempo labels, then selected examples for training. Check a sample of the pairs before fitting the model. If the supposedly better option also changes the words, the learner receives an ambiguous instruction.

[[interspeech-2026-3366|IN-F5]] adapted a pretrained English model to eleven Indian languages. Transfer depends on the coverage of the target sounds and the transcripts used for adaptation. With [[2609.34461|CharDuplex]], the team evaluated whether a character stayed recognizable across a conversation. Record performance on ordinary answers alongside the desired persona. A gain in role consistency may conceal a weaker answer to a factual question.

### When the source voice needs a separate treatment

Applying a general voice conversion system to electrolaryngeal speech can make recognition harder. In [[interspeech-2026-1942|the electrolarynx study]], all three systems increased recognition errors relative to the original input. Consider a separate restoration stage before adapting the voice. Test the stages independently so that a convincing new timbre does not mask a lost consonant. A preclinical result leaves the benefit for a particular patient uncertain.

### What should an adaptation test retain?

The early [[2508.18006|adapter comparison]] focused on the placement of trainable weights. Language transfer, long-form synthesis and role-playing add another decision. Which examples should the model still handle after tuning? A team adapting a narrator can keep a short passage in the source language, an unfamiliar speaker and a long recording in the validation set.

[[2606.26618|The Khmer and Korean experiments]] included listener ratings as well as model losses. Listen to the same words at several adapter sizes. Ask whether the model preserves the speaker on another sentence and whether listeners still understand rare names. A loss curve alone can miss the setting that listeners prefer.

## Implications

- **Treat the source checkpoint as part of the method.** Report its speakers, languages, hours, and recording diversity alongside the fine-tuning algorithm.
- **Ablate placement, not only parameter count.** Acoustic, speaker, codec, and waveform modules may change different capabilities even under equal budgets.
- **Validate retention explicitly.** Evaluate original speakers, languages, naturalness, and pronunciation after adaptation rather than reporting only target-task gains.
- **Measure several perceptual dimensions.** Identity, accent, intelligibility, naturalness, and style can move in different directions.
- **Match optimization budgets.** Adapter and full-tuning comparisons should control updates, compute, checkpoint selection, and regularization as well as trainable parameters.
- **Separate speaker diversity from corpus size.** Controlled sampling is necessary before recommending speaker count as the main collection target.
- **Avoid architecture-wide conclusions from module behavior.** A vocoder result in a GAN system may not transfer to codec, flow, diffusion, or token-based generators.

## Representative Reading Path

1. **Start with adapter placement.** Read [[2508.18006|Unseen Speaker and Language Adaptation for Lightweight Text-To-Speech with Adapters]] for the adapter-versus-full-tuning comparison, placement ablations, pretraining-coverage result, and evaluation limitations.
2. **Place the result in the broader personalization landscape.** Continue to [[concepts/speaker-adaptation|Speaker Adaptation]] to compare adapters with prompting, LoRA, speaker vectors, full speaker-specific tuning, and continuous-generator adaptation. Those papers provide context, not replication of this graph's claims.
3. **Examine the language-transfer boundary.** Read [[concepts/multilingual-tts|Multilingual Text-to-Speech]] for broader evidence on data coverage, pronunciation, speaker identity, and cross-lingual transfer.
4. **Audit the evaluation assumptions.** Use [[concepts/evaluation-metrics|Evaluation Metrics]] and [[concepts/subjective-evaluation|Subjective Evaluation]] to understand why predicted MOS, embedding similarity, and pronunciation proxies cannot alone settle the perceptual ranking.
5. **Test a change in language.** Compare [[2606.26618|Khmer and Korean adaptation]] with [[interspeech-2026-3366|IN-F5]] to see how prior language exposure changes the tuning problem.

## Structured Source

This page selects the decision-relevant conclusions and limitations for human readability. The complete claim graph, source sections, paper roles, caveats, open questions, and reassessment triggers are available in [`wiki/_claims/fine-tuning.yaml`](../_claims/fine-tuning.yaml).

---

_This page is generated from `wiki/_claims/fine-tuning.yaml` (digest date: 2026-12-20)._
