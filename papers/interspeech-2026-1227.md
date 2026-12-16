---
id: "interspeech-2026-1227"
title: "Stabilizing Instruction Supervision for Instruct-TTS via Controllable Diversification and Drift Filtering"
authors: ["Yizhong Geng", "Kecan Mao", "Qifei Li", "Cong Wang", "Yingming Gao", "Ruimin Wang", "Chunfeng Wang", "Hao Li", "Ya Li"]
organization: "Beijing University of Posts and Telecommunications / Li Auto"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: [autoregressive-LM, flow-matching, hybrid]
conditioning: [text-conditioned, instruction-conditioned]
training: [supervised, fine-tuning]
model_size: "0.5B params (CosyVoice 2.0-0.5B backbone)"
codec_used: "not reported (speech tokenizer inherited from CosyVoice 2)"
datasets_train: ["In-house Chinese speech collection (~90 h, 12k clips, 8 accent and 10 speaker-style categories)", "Pitch/speed/volume-perturbed variants of the same clips (17 per clip)"]
datasets_eval: ["InstructTTSEval (Chinese split)"]
metrics:
  - name: Instruction-following accuracy (Gemini-judged, avg of APS/DSD/RP, %)
    value: 56.4
    system: proposed (Full Recipe)
    testset: InstructTTSEval (Chinese)
  - name: Instruction-following accuracy (Gemini-judged, avg of APS/DSD/RP, %)
    value: 51.0
    system: Naive SFT (CosyVoice 2 on unfiltered rewrites)
    testset: InstructTTSEval (Chinese)
  - name: Instruction-following accuracy (Gemini-judged, avg of APS/DSD/RP, %)
    value: 34.5
    system: Base CosyVoice 2 (no SFT)
    testset: InstructTTSEval (Chinese)
  - name: Instruction-following accuracy (Gemini-judged, avg of APS/DSD/RP, %)
    value: 47.5
    system: VoxInstruct
    testset: InstructTTSEval (Chinese)
  - name: CER
    value: 17.7
    system: proposed (Full Recipe)
    testset: InstructTTSEval (Chinese)
  - name: CER
    value: 19.2
    system: Naive SFT
    testset: InstructTTSEval (Chinese)
  - name: CER
    value: 22.5
    system: VoxInstruct
    testset: InstructTTSEval (Chinese)
  - name: MOS
    value: 4.16
    system: proposed (Full Recipe), NMOS
    testset: InstructTTSEval (Chinese), 20 utterances
  - name: MOS
    value: 3.46
    system: Naive SFT, NMOS
    testset: InstructTTSEval (Chinese), 20 utterances
  - name: MOS
    value: 3.18
    system: VoxInstruct, NMOS
    testset: InstructTTSEval (Chinese), 20 utterances
  - name: Controllability MOS (CMOS, 1-5)
    value: 4.16
    system: proposed (Full Recipe)
    testset: InstructTTSEval (Chinese), 20 utterances
  - name: Controllability MOS (CMOS, 1-5)
    value: 3.22
    system: Naive SFT
    testset: InstructTTSEval (Chinese), 20 utterances
  - name: Instruction drift rate (%)
    value: 15.4
    system: constrained rewriting (vs 40.4 unconstrained)
    testset: 800 manually annotated LLM-expanded instructions
code_available: false
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/geng26b_interspeech.html"
url_preprint: "https://arxiv.org/abs/2609.08204"
related_concepts: [instruction-conditioned-tts, fine-tuning, prosody-control, subjective-evaluation]
related_papers: ["2412.10117", "2506.16381", "2501.12948", "2410.21276", "2507.06261", "2211.12171", "2402.01912", "2605.27383", "2006.04558", "2511.08496"]
field_significance:
  level: "moderate"
  type: [engineering-integration]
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
> **Geng et al.** (Beijing University of Posts and Telecommunications / Li Auto) · [→ Paper](https://www.isca-archive.org/interspeech_2026/geng26b_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2609.08204) · Demo: ✓ · Code: ✗
>
> Shows that LLM-rewritten training instructions for instruction-conditioned TTS frequently drift away from the labels they are meant to express, and proposes a data recipe (constrained rewriting, LLM drift filtering, and perturbation-grounded pitch/speed/volume prompts) that raises instruction-following accuracy when fine-tuning CosyVoice 2 on Chinese data.

## Problem

Instruction-conditioned TTS needs large amounts of paired (natural-language instruction, speech) data, which is rarely collected directly. The common workaround, which the authors call the label-to-instruction pipeline, turns structured style labels (accent, emotion, gender, speaking style) into free-form instructions with templates or LLM rewriting. The paper argues that this pipeline has two coupled weaknesses: the generated instructions are homogeneous in phrasing and viewpoint, so they cover real user wording poorly, and LLM rewrites suffer semantic drift, silently changing what the instruction asks for. The authors group these under the name "instruction supervision instability" and treat it as a data-quality problem rather than a model limitation. Prior instruction-TTS work (PromptTTS, PromptTTS 2, InstructTTS, VoxInstruct, Parler-TTS) focused on architectures and objectives and took the instruction data as given.

## Method

The contribution is a data pipeline; the TTS model is an unchanged CosyVoice 2.0-0.5B (an autoregressive text-to-token LM followed by a flow-matching decoder) fine-tuned with standard supervised fine-tuning (AdamW, lr 2e-5, batch 16, 3 epochs, cosine schedule, 500-step warmup). The pipeline has three mechanisms.

**Drift taxonomy.** The authors define three drift categories for LLM-rewritten instructions: instruction-to-execution drift (the rewrite becomes the line to be spoken in the target style instead of a description of how to speak), role-assumption drift (the rewrite speaks in character instead of issuing a control instruction), and entity/label drift (the rewrite changes or drops a seed attribute such as emotion or accent). They hand-annotate 800 rewrites (400 per condition) to measure drift rates.

**Controllable instruction diversification.** For each set of seed attributes, an LLM generator (DeepSeek-R1, chosen over GPT-4o and QwQ-32B in a comparison the main text places in supplementary material) rewrites the labels under three hard constraints: a persona (speaker viewpoint), a syntactic pattern (surface form), and attribute slots that must all appear in the output. Enumerating 6 personas by 4 patterns yields up to 24 candidates per seed.

**Drift filtering.** A verifier from a different model family (GPT-4o) receives the seed specification and a candidate, and returns a drift/no-drift decision, a drift category and a confidence score. Candidates below a confidence threshold (≤ 5/10) are discarded, and borderline cases are re-queried several times with self-consistency voting, keeping a candidate only on a majority "no-drift" vote. About 61% of candidates survive.

**Attribute-aligned supervision.** Each training clip is also perturbed in pitch (±1/2/3 semitones), speed (×0.8/0.9/1.1/1.2/1.3) and volume (±3/6/9 dB), giving 17 variants per clip, and each variant is paired with a templated natural-language attribute prompt. This grounds low-level prosody control in signal manipulations rather than in LLM-written text.

The training corpus is an in-house Chinese collection of about 90 h (12k clips under 30 s) spanning eight accent and ten speaker-style categories with structured annotations.

## Key Results

Evaluation uses the Chinese split of [[2506.16381|InstructTTSEval]] and its three tasks, APS, DSD and RP (named Acoustic-Parameter Specification, Descriptive-Style Directive and Role-Play in the benchmark; the paper expands them as "Attribute-controlled Pronunciation and Style", "Dialogue Scene Description" and "Role-Playing"). Accuracy is judged by Gemini 3 Pro listening to the audio together with the instruction. Twenty native Mandarin listeners rate 20 utterances per setting for naturalness (NMOS) and controllability (CMOS, an absolute 1-5 controllability score here, not a comparative MOS).

| System (Table 1) | APS | DSD | RP | Avg. acc. | CER ↓ | NMOS | CMOS |
|---|---|---|---|---|---|---|---|
| VoxInstruct (official checkpoint) | 47.5 | 52.3 | 42.6 | 47.5 | 22.5 | 3.18 | 3.12 |
| CosyVoice 2, no SFT | 20.2 | 45.5 | 37.7 | 34.5 | 35.0 | 3.30 | 3.17 |
| Naive SFT (unfiltered rewrites) | 45.2 | 62.2 | 45.5 | 51.0 | 19.2 | 3.46 | 3.22 |
| Full Recipe | 49.5 | 65.4 | 54.4 | 56.4 | 17.7 | 4.16 | 4.16 |

The Full Recipe has the highest accuracy on every task, the lowest CER and the highest human scores among the four systems. The human-score jump is much larger than the accuracy gain: NMOS rises from 3.46 to 4.16 (+0.70) and CMOS from 3.22 to 4.16 (+0.94) over Naive SFT, while average accuracy rises by 5.4 points. VoxInstruct is the only external baseline; it beats the un-tuned CosyVoice 2 on accuracy and CER but has the lowest NMOS and CMOS.

**Drift prevalence (Table 2).** Unconstrained rewriting drifts in 40.4% of instructions (instruction-to-execution 18.3%, role-assumption 12.7%, entity/label 9.4%); constrained rewriting lowers this to 15.4% (7.1 / 4.5 / 3.8). A post-filtering drift of roughly 5% is reported from a human audit that the main text places in supplementary material, not reviewed here.

**Ablation (Table 3).** Removing drift filtering gives the largest drop in average accuracy (56.4 to 48.9, CER 19.8), removing controllable diversification gives 51.8, and removing attribute-aligned supervision gives 53.1, with APS falling from 49.5 to 42.7. The authors state that the filtering ablation uses a larger training set and that a size-matched control is in the supplementary material, not reviewed here.

**Per-attribute APS accuracy (Table 4).** Against the un-tuned base, the Full Recipe gains 32.1 (pitch), 31.9 (speed), 31.8 (volume) and 21.4 (emotion) points. Against Naive SFT it is higher on pitch (56.7 vs 50.1), speed (58.2 vs 52.4) and volume (40.5 vs 28.3) but lower on emotion (42.6 vs 50.0), which the paper acknowledges. The base model's volume accuracy (8.7%) is the lowest of the four attributes.

**Filtering strategy (Table 5, DSD only).** No filtering gives 57.3% at 100% retention; confidence thresholding alone 63.8% at 72.3%; voting alone 63.5% at 68.1%; the combined scoring-and-voting 65.4% at 61.5%. Stricter filtering trades data volume for fidelity.

## Novelty Assessment

The contribution is a data-centric engineering recipe. Its three ingredients have clear precedents: constrained and persona-driven LLM instruction generation (Self-Instruct, Evol-Instruct), LLM-as-judge filtering with self-consistency voting, and signal-level pitch/speed/volume perturbation for data augmentation. What is new is applying them to instruction-TTS supervision and, above all, the drift taxonomy with a hand-annotated estimate of how often LLM rewrites corrupt TTS instructions. That measurement is the most reusable part of the paper. The model and the training objective are unchanged. The evidence is narrow: one backbone, one language, one benchmark split, an LLM judge for the main accuracy metric, and a single external baseline run from its official checkpoint rather than retrained on the same data.

## Field Significance

Moderate — The paper gives concrete, hand-annotated evidence that LLM-generated instructions for instruction-conditioned TTS frequently misstate the intended control, and that cleaning and grounding this supervision improves instruction following without any change to the model. It is a useful data point for anyone building instruction-TTS training sets from labelled corpora, though its gains are shown only on Chinese with a single backbone.

## Claims

- **supports:** Free-form LLM rewriting of structured style labels into natural-language instructions introduces semantic drift often enough to corrupt instruction-TTS training data.
  > *Evidence:* Of 400 hand-annotated unconstrained rewrites, 40.4% drift (instruction-to-execution 18.3%, role-assumption 12.7%, entity/label 9.4%); constraining persona, syntactic pattern and required attribute slots lowers total drift to 15.4%. *(§4.2, Table 2)*
- **supports:** Filtering drifted instructions out of synthetic instruction-TTS training data improves instruction following more than adding unfiltered data does.
  > *Evidence:* Removing the LLM drift-filtering stage from the full recipe lowers average InstructTTSEval (Chinese) accuracy from 56.4% to 48.9% despite a larger training set, the largest drop of the three ablations; on DSD, combined confidence-threshold and voting filtering reaches 65.4% vs 57.3% unfiltered while keeping 61.5% of the data. *(§4.3, Table 3; §4.5, Table 5)*
- **supports:** Pairing signal-level pitch, speed and volume perturbations with templated text prompts strengthens low-level prosody control in instruction-conditioned TTS.
  > *Evidence:* Removing attribute-aligned supervision drops APS accuracy from 49.5% to 42.7%; the full recipe beats naive fine-tuning on pitch (56.7 vs 50.1), speed (58.2 vs 52.4) and volume (40.5 vs 28.3) accuracy. *(§4.3, Table 3; §4.4, Table 4)*
- **complicates:** Rebalancing instruction-TTS training data toward low-level acoustic attributes can reduce accuracy on high-level attributes such as emotion.
  > *Evidence:* Naive fine-tuning on unfiltered rewrites scores higher on APS emotion accuracy than the full recipe (50.0 vs 42.6), the only attribute where the full recipe is behind. *(§4.4, Table 4)*
- **complicates:** LLM-judged instruction-following accuracy and human ratings of instruction-conditioned TTS can differ widely in effect size.
  > *Evidence:* Over naive fine-tuning, the full recipe gains 5.4 points of Gemini-judged average accuracy (51.0 to 56.4) but 0.70 NMOS and 0.94 controllability MOS on a 1-5 scale, from 20 listeners rating 20 utterances per setting. *(§4.3, Table 1)*

## Limitations and Open Questions

The evidence base is narrow. All results are on the Chinese split of InstructTTSEval with one backbone (CosyVoice 2.0-0.5B) and an in-house corpus of about 90 h; whether drift rates and gains carry over to English, other backbones or larger data is untested. The main accuracy metric is an LLM judge (Gemini 3 Pro), and the human study is small (20 utterances per setting). VoxInstruct is the only external baseline and is run from its official checkpoint, so it is not trained on the same data.

Several supporting results are deferred to supplementary material not reviewed here: the roughly 5% post-filtering drift estimate, the size-matched control for the filtering ablation, judge-stability analysis and the generator comparison. The paper's "monotonic" link between drift rate and accuracy rests on three operating points (Naive SFT at an estimated 40% drift, 51.0%; the recipe without filtering at the constrained rate of 15.4%, 48.9%; the full recipe at about 5%, 56.4%), so accuracy does not fall monotonically with drift across these points, and the second and third differ in more than drift rate. Attribute-aligned supervision covers only pitch, speed and volume, and emotion accuracy falls relative to naive fine-tuning. The paper releases audio samples but does not state that code, prompts or data will be released.

## Wiki Connections

- [[instruction-conditioned-tts|Instruction-Conditioned TTS]] — Provides a data recipe and drift taxonomy for building natural-language instruction supervision for instruction-conditioned TTS, evaluated on InstructTTSEval.
- [[fine-tuning|Fine-Tuning]] — The contribution is a supervised fine-tuning recipe for CosyVoice 2: naive fine-tuning on unfiltered LLM rewrites is compared with the full recipe and with ablations that remove each data stage.
- [[prosody-control|Prosody Control]] — Grounds pitch, speed and volume control in perturbation-paired text prompts and evaluates each attribute separately on APS.
- [[subjective-evaluation|Subjective Evaluation]] — Reports naturalness and controllability MOS from 20 native Mandarin listeners alongside the LLM-judged accuracy.
- [[2412.10117|CosyVoice 2]] — The backbone fine-tuned in every internal setting; the model itself is unchanged.
- [[2506.16381|InstructTTSEval]] — The evaluation benchmark (Chinese split, APS/DSD/RP tasks, Gemini judge).
- [[2501.12948|DeepSeek-R1]] — Used as the instruction generator for constrained diversification.
- [[2410.21276|GPT-4o System Card]] — GPT-4o serves as the drift verifier, chosen from a different model family than the generator.
- [[2507.06261|Gemini 2.5]] — Cited for the Gemini judge (the paper uses Gemini 3 Pro to score instruction following).
- [[2211.12171|PromptTTS]] — Cited as an early text-description-controlled TTS system and an example of the label-to-instruction pipeline this paper scrutinizes.
- [[2402.01912|Parler-TTS]] — Cited as scaling natural-language guidance with synthetic annotations, the kind of upstream instruction data this paper treats as a quality bottleneck.
- [[2605.27383|Bridging the Stability-Expressivity Gap]] — Earlier work by the first author, cited for the observation that naive fine-tuning on such data can underperform a no-fine-tuning baseline.
