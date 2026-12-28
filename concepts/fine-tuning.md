---
slug: fine-tuning
concept: fine-tuning
render_type: overview
title: "Fine-Tuning Foundation Models for Speech Generation"
aliases: [speech model adaptation, parameter-efficient fine-tuning, TTS adapters, PEFT for speech generation]
status: emerging
last_reviewed: 2026-12-25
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

> [!abstract]
> Fine-tuning adapts a pretrained speech generator to a new speaker, language, style, or domain
> without repeating pretraining. A small update can change pronunciation, style or identity.
> Test the new skill and the abilities that users already rely on.

## Current State

**What survives a change of task?** Fine-tuning can improve a target language with only a few hours of recordings. Check what happens to the original voices, pronunciation and conversational behavior before choosing a checkpoint ([[2606.26618|the Khmer and Korean study]]).

**Adapter tuning may preserve prior TTS capability better than updating the full model.** An early
adapter study adds about 200K trainable adapter parameters to a frozen 2M-parameter GAN-TTS
backbone. In its English–Spanish tests, adapters improve most reported quality and speaker metrics
over full fine-tuning ([[2508.18006|Unseen Speaker and Language Adaptation with Adapters]]). The
claim remains emerging because it covers one proprietary backbone, two languages, and automatic
evaluation without independent replication.

**Adapter placement changes what transfers.** Vocoder-only adapters give the best balance in one
speaker-adaptation direction. Adding acoustic-model adapters improves speaker similarity but harms
accent nativeness. Different modules appear to control overlapping parts of identity,
pronunciation, and acoustic rendering. We do not yet know whether this pattern transfers to codec
language models, diffusion, flow matching, or larger transformers.

**Pretraining coverage can matter as much as the tuning method.** Performance drops sharply when
target-language pretraining falls from several speakers to one. This result points to speaker
diversity as an important condition for cross-lingual adaptation. However, the experiment did not
vary speaker diversity independently from total data volume
([[2508.18006|Unseen Speaker and Language Adaptation with Adapters]]).

**The evidence does not support a general adapter-versus-full-fine-tuning ranking.** The placement comparison comes from a single lightweight GAN pipeline. It is relevant to on-device and resource-constrained synthesis, but cannot determine whether adapters outperform LoRA, prompt tuning, partial unfreezing, or full fine-tuning across model scales and adaptation targets.

## Method Landscape

Adapter placement, training data and the feedback signal each affect the result.

- **Low-rank adapters** can specialize an existing model for a language without changing most of its weights. In [[2606.26618|the Khmer study]], listeners preferred a different configuration from the one suggested by validation loss.
- **Full or staged updates** help when the input differs sharply from the original training material. Check the original task after each stage. A model trained for a distinctive role still needs to answer general questions ([[2609.34461|CharDuplex]]).
- **Filtered synthetic examples** can expand the available prompts. When [[interspeech-2026-1227|researchers checked instruction rewrites]], limits on wording and roles helped preserve what the user asked for.
- **Preference training** can help a model learn where to stress a word or change pace. Compare the edited passage against an untouched passage from the same speaker ([[interspeech-2026-2018|CraftTTS]]).

## Key Trade-offs

- **Adaptation capacity versus retention.** Full tuning can express larger changes; adapters restrict the update and may preserve pretrained capability more reliably.
- **Speaker similarity versus accent nativeness.** Updating more components improves identity in one experiment but worsens pronunciation-related behavior.
- **Parameter efficiency versus architectural coverage.** Small adapters reduce trainable parameters, but their best placement may be backbone-specific.
- **Tuning method versus pretraining coverage.** A strong adaptation procedure cannot fully compensate for inadequate target-language speaker diversity.
- **Objective convenience versus perceptual validity.** A lower validation loss can disagree with listener ratings. Compare both before picking an adapter.

## Open Questions

- Do adapters retain their advantage over full fine-tuning under matched budgets on codec, flow-matching, diffusion, and transformer speech generators?
- How much longer should a model train on dialogue before it starts to lose general question-answering ability?
- How should adapter capacity and placement scale with backbone size and adaptation-data volume?
- What happens when speaker diversity is varied while total target-language hours, recording quality, and model capacity remain fixed?
- Can human listening tests confirm the reported balance among naturalness, identity, accent, and retained base capability?

## Go Deeper

Read [[concepts/fine-tuning-in-depth|Fine-Tuning Foundation Models for Speech Generation: In Depth]] for the experimental interpretation, evidence boundaries, design implications, and the criteria needed to strengthen these emerging conclusions. The closely related [[concepts/speaker-adaptation|Speaker Adaptation]] and [[concepts/multilingual-tts|Multilingual Text-to-Speech]] pages cover broader evidence that should not be mistaken for direct replication of the fine-tuning claims.

## Scope

The review covers 21 distinct papers published through September 30, 2026. Seven of the twelve claims have strong support. The other five remain preliminary. The studies span language transfer, voice adaptation, expressive control and spoken dialogue. Few compare all update strategies on the same recordings.

---

_This page is generated from `wiki/_claims/fine-tuning.yaml` (digest date: 2026-12-20). For complete structured claims and paper-level provenance, use the source YAML._
