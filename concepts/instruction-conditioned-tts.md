---
slug: instruction-conditioned-tts
aliases: [prompt-conditioned TTS, instruction-following speech synthesis, descriptive style control]
status: emerging
last_reviewed: 2026-12-25
concept: instruction-conditioned-tts
render_type: overview
title: "Instruction-Conditioned Text-to-Speech"
source_digest_date: 2026-12-20
paper_count: 114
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
> Instruction-conditioned TTS turns natural-language requests into controllable speech attributes such as emotion, accent, rate, prosody, and identity. Rich prompting and modular control plans are effective, while local composition, speaker preservation, synthetic supervision, bias, and judge reliability remain uneven.

## Current State

**Does a revision follow the original request?** An automatic critic can help a synthesizer revise a performance. Test whether listeners hear the requested change and whether the system still says the right words in the intended voice ([[2609.24163|Listen, Critique, and Refine]], [[interspeech-2026-1227|A study of rewritten instructions]]).

Natural-language instructions can steer several attributes, while text-only descriptions leave details of timbre and local timing underdetermined ([[2601.01459]], [[2601.10629]]).

**Natural-language instructions can control multiple speech attributes within one synthesis system, including emotion, accent, speaking rate, prosody, and vocal identity.** The evidence is strong. Examples include [[2402.01912|Natural language guidance of high-fidelity text-to-speech with synthetic annotations]], [[2407.05407|CosyVoice: A Scalable Multilingual Zero-shot Text-to-speech Synthesizer based on Supervised Semantic Tokens]]. Control accuracy varies sharply by attribute and instruction abstraction; success on emotion or rate does not imply reliable control of age, timbre, non-verbal events, or local emphasis.

**Instruction fine-tuning can add useful controllability to a pretrained speech generator with substantially less data than full pretraining.** The evidence is strong. Examples include [[2407.05407|CosyVoice: A Scalable Multilingual Zero-shot Text-to-speech Synthesizer based on Supervised Semantic Tokens]], [[2409.03283|FireRedTTS: A Foundation Text-To-Speech Framework for Industry-Level Generative Speech Applications]]. Small-data adaptation is demonstrated for bounded domains or attribute sets; diverse instruction tuning can reduce performance on foundational tasks.

**Diverse, fine-grained instruction supervision generalizes better than narrow templates or single-task instruction corpora.** The evidence is strong. Examples include [[2305.11000|SpeechGPT: Empowering Large Language Models with Intrinsic Cross-Modal Conversational Abilities]], [[2025.acl-long.681|SIFT-50M: A Large-Scale Multilingual Dataset for Speech Instruction Fine-Tuning]]. Instruction diversity is often confounded with dataset scale, source-domain diversity, and filtering quality.

**Automatic labeling, LLM captioning or rewriting, and synthetic-speech pipelines can scale instruction-speech supervision beyond manual annotation.** The evidence is strong. Examples include [[2305.11000|SpeechGPT: Empowering Large Language Models with Intrinsic Cross-Modal Conversational Abilities]], [[2402.01912|Natural language guidance of high-fidelity text-to-speech with synthetic annotations]]. Automatically generated labels inherit classifier, LLM, TTS, and voice-conversion errors; several studies do not isolate scale from annotation quality.

**Explicit intermediate representations can decouple instruction interpretation from speech rendering and make controllability more modular.** The evidence is strong. Examples include [[2305.11000|SpeechGPT: Empowering Large Language Models with Intrinsic Cross-Modal Conversational Abilities]], [[2025.findings-acl.101|Chain-Talker: Chain Understanding and Rendering for Empathetic Conversational Speech Synthesis]]. The best representation is unsettled: free-form descriptions are accessible, while categorical, SSML, and numerical plans are usually more precise.

**Global style embeddings are insufficient for instructions that specify local timing, linguistic position, or independently composable acoustic attributes.** This is emerging within the reviewed graph; representative evidence includes [[2507.00808|Multi-interaction TTS toward professional recording reproduction]], [[2509.26514|BatonVoice: An Operationalist Framework for Enhancing Controllable Speech Synthesis with Linguistic Intelligence from LLMs]]. Evidence comes from different tasks and representation families, so the boundary between embedding limitations and training-data limitations is not yet isolated.

Cross-modal, chained, and iterative guidance can improve adherence to emotion, style, or editing instructions, but stronger guidance can reduce naturalness, intelligibility, or preservation of untargeted content ([[2510.13293|Cross-modal Consistency Guidance]], [[2511.03601|Step-Audio-EditX]], [[2512.09504|DMP-TTS]]). Text descriptions and multimodal identity prompts remove the need for reference audio and support broad creative control ([[2511.18487|InstructAudio]], [[2025.findings-emnlp.1381|UniSpeaker]]), yet their one-to-many ambiguity and demographic priors make exact identity fidelity inherently underconstrained.

## Method Landscape

- **Spoken and written prompts** tell the system what to say and how to say it. Put a quoted instruction in the script to test whether the system reads or executes it.
- **Style embeddings** summarize a description as a reusable control. Compare the same description across voices to see which attributes carry over.
- **Intermediate plans** assign actions such as a pause or a change in pitch to particular words. Inspecting the plan can reveal whether the model misunderstood a request or failed to render it.
- **Reward training** can target changing emotions within a sentence ([[2608.30325|a study of emotion trajectories]]). Check the direction of the change, how strongly listeners hear it and whether the voice stays recognizable.

## Key Trade-offs

- **Instruction-driven style changes can unintentionally alter speaker identity unless style and timbre are explicitly separated or corrected.** Explicit separation improves controllability, but its necessity has not been established across all prompt-conditioned architectures.
- **Open-source instruction-conditioned speech systems lag closed commercial systems most clearly on abstract, compositional, and degree-scaled control.** Commercial systems are opaque and change over time, while evaluations cover different languages and prompt taxonomies.
- **Fine-grained instruction following remains attribute-dependent: models that control emotion or speaking rate may fail on age, timbre, phonemic length, emphasis, or non-verbal vocal events.** Most evidence is diagnostic or complicating rather than a controlled comparison over a shared attribute inventory.
- **Automatic judges can approximate human instruction-adherence ratings, but they do not reliably capture all perceptual alignment, naturalness, or domain-specific failure modes.** Agreement depends on task subjectivity, judge model, prompt design, and whether the target domain resembles the judge's calibration data.
- **Adherence versus fidelity.** Increasing guidance or repeating edits can strengthen the requested attribute while degrading untargeted content, identity, or acoustic quality.

## Open Questions

- Which instruction representation provides the best balance of free-form usability, local temporal precision, and compositional control?
- How can instruction-conditioned systems preserve speaker identity while independently changing style, emotion, and non-verbal events?
- Which automatic evaluation protocol predicts human judgments across abstract prompts, atypical speech, and multilingual settings?
- How much instruction diversity is needed before gains saturate, and can it be separated from raw data scale?
- Can open systems close the commercial-system gap on abstract and degree-scaled control without relying on proprietary data or judge models?
- How should systems express uncertainty when a text-only voice description admits many perceptually plausible realizations?

## Go Deeper

Read [[concepts/instruction-conditioned-tts-in-depth|Instruction-Conditioned Text-to-Speech: In Depth]] for detailed evidence, method relationships, disagreements, implications, and a representative reading path.

## Scope

The review covers 114 distinct papers published through September 30, 2026. Of the 20 claims, 11 have strong support and 7 remain preliminary. 2 remain contested. Evidence spans multiple architectures, datasets, tasks, and evaluation protocols. Contested automatic judging and interpreter–renderer conclusions are retained rather than averaged into broader convergence.

---

_This page is generated from `wiki/_claims/instruction-conditioned-tts.yaml` (digest date: 2026-12-20). For complete structured claims and paper-level provenance, use the source YAML._
