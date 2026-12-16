---
id: "interspeech-2026-2584"
title: "Turning Speech Language Models into Multilingual Listeners"
authors: ["Tolúlọpẹ́ Ògúnrẹ̀mí", "Dan Jurafsky", "Christopher D. Manning", "Ahnmet Üstün", "Martijn Bartelds"]
organization: "Stanford University / Cohere Labs"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [SCA]
architecture: [autoregressive-LM]
conditioning: [multilingual]
training: [supervised, fine-tuning]
model_size: "not reported (Qwen2.5-Omni size not stated; LoRA rank 32; from-scratch SALMONN-style models use Aya Expanse 8B as the LLM)"
codec_used: "none"
datasets_train: ["MULTISPEECHQA (VoiceAssistant-400K translated and synthesized into 22 languages)", "Common Voice (stage-1 ASR, 20 h per language)", "Bud500", "ivrit.ai", "Multilingual and Code-Switching ASR Challenge for low-resource Indian languages (monolingual portions)", "Zeroth-Korean", "CoVoST 2 (AST ablation)"]
datasets_eval: ["MULTISPEECH-BENCH SQA (200 human-corrected pairs per language, 23 languages)", "Common Voice (ASR)", "CoVoST 2 (AST, X to En)"]
metrics:
  - name: WER
    value: 50.4
    system: "Qwen2.5-Omni + MULTISPEECHQA LoRA (average over 23 languages; CER for zh, ja)"
    testset: "MULTISPEECH-BENCH ASR (Common Voice), Table 3"
  - name: WER
    value: 49.7
    system: "Qwen2.5-Omni (not finetuned)"
    testset: "MULTISPEECH-BENCH ASR (Common Voice), Table 3"
  - name: WER
    value: 17.8
    system: "Whisper Large v3 + Aya Expanse 8B cascade"
    testset: "MULTISPEECH-BENCH ASR (Common Voice), Table 3"
  - name: BLEU
    value: 21.0
    system: "Qwen2.5-Omni + MULTISPEECHQA LoRA (average over ar, id, ja, tr, zh)"
    testset: "CoVoST 2 X to En, Table 3"
  - name: BLEU
    value: 22.7
    system: "Qwen2.5-Omni (not finetuned)"
    testset: "CoVoST 2 X to En, Table 3"
  - name: win rate
    value: 60.6
    system: "Qwen2.5-Omni + MULTISPEECHQA LoRA vs Qwen2.5-Omni (28.0% losses)"
    testset: "MULTISPEECH-BENCH SQA, LLM judge, Figure 6"
  - name: win rate
    value: 34.2
    system: "Qwen2.5-Omni + MULTISPEECHQA LoRA vs Whisper + Aya cascade (59.8% cascade wins)"
    testset: "MULTISPEECH-BENCH SQA, LLM judge, Figure 6"
  - name: MOS
    value: 3.0
    system: "MULTISPEECHQA synthetic questions (naturalness, 5-point scale, average over rated languages)"
    testset: "20 pairs per language, at least two native-speaker raters, §3.2"
code_available: true
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/ogunremi26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2609.33204"
related_concepts: [spoken-language-model, fine-tuning, subjective-evaluation, evaluation-metrics]
related_papers: ["2504.08528", "2212.04356", "2305.11000", "2407.10759", "2409.06666", "2310.13289", "2503.01743", "2402.07729", "1912.06670", "2007.10310", "2410.17196", "2507.06261", "2303.08774", "2503.20215", "2205.12446", "2408.16725", "2312.05187", "2406.04904", "2106.09685"]
field_significance:
  level: "moderate"
  type: [dataset-contribution, evaluation-contribution]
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
> **Ògúnrẹ̀mí et al.** (Stanford University / Cohere Labs) · [→ Paper](https://www.isca-archive.org/interspeech_2026/ogunremi26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2609.33204) · Demo: ? · Code: ✓
>
> Builds MULTISPEECHQA, a 9,200-hour, 10.8M-pair spoken question-answering instruction set in 23 languages made by machine-translating and speech-synthesizing an English voice-assistant corpus, and shows that LoRA finetuning Qwen2.5-Omni on it improves multilingual spoken QA while leaving ASR and speech translation roughly unchanged.

## Problem

Open-weight speech LMs that answer spoken questions are trained mostly on English and a handful of high-resource languages, and the open models examined here (SALMONN, Qwen2-Audio, Qwen2.5-Omni, Phi-4-Multimodal) cover at most about eight input languages. The bottleneck is data: multilingual speech instruction-tuning corpora are scarce, and existing multilingual speech resources (FLEURS, ML-SUPERB 2.0) target ASR and translation rather than open-ended spoken question answering (SQA). Existing SLM benchmarks evaluate complex instruction following in English only.

## Method

**Dataset construction (§3).** The source is the English VoiceAssistant-400K (VA 400K) set: 470,054 instruction-completion pairs per language drawn from Trivia, QA Assistant, Alpaca GPT-4, Identity and Anthropic HH-RLHF data (Table 1). Text pairs are translated into the 22 other languages supported by the Aya Expanse 8B LLM with SeamlessM4T v2 Large, which beat NLLB in preliminary tests. Only the questions are synthesized. Table 2 assigns XTTS to most languages, using voice cloning from short LibriVox clips to give 37 voices across the dataset, and falls back to language-specific MMS TTS (Greek, Hebrew) or SeamlessM4T (Farsi, Romanian, Ukrainian, Vietnamese) where XTTS has no coverage. The result is roughly 10.8M (text question, speech question, text answer) triples, 9,200 hours in total.

**Quality checks (§3.2, §3.3).** Native speakers rate 20 sampled pairs per language for speech naturalness and for how much content they understood, on 5-point scales, with at least two raters per language (no Czech ratings were obtained). For the benchmark, 200 test-split SQA pairs per language are sent to language experts on Prolific to review and correct the translations.

**MULTISPEECH-BENCH (§3.3, §4).** Three tasks across 23 languages: speech-only SQA (no text prompt), ASR on Common Voice, and X-to-English AST on CoVoST 2 for overlapping languages. SQA is scored by pairwise preference against a cascade baseline (Whisper Large v3 transcription fed to Aya Expanse 8B), with Command A as the LLM judge and GPT-4o as a calibration judge. ASR uses WER (CER for Chinese and Japanese); AST uses BLEU and chrF.

**Finetuning (§5).** Qwen2.5-Omni, the strongest open model in the baseline evaluation, receives LoRA finetuning (rank 32, all linear modules in every transformer layer) for roughly three epochs of MULTISPEECHQA.

**Data-mixture study (§6).** Four SALMONN-style models are trained from scratch with a Whisper encoder, a window-level Q-Former using an mBERT text encoder, and Aya Expanse 8B as the LLM. Stage 1 aligns speech and text with 20 hours of ASR data per language (Common Voice, topped up with Bud500, ivrit.ai, the Indian-language Multilingual and Code-Switching ASR Challenge data and Zeroth-Korean where needed). Stage 2 trains speech-only SQA on 2,070,000 MULTISPEECHQA samples split equally across 23 languages, with the HH-RLHF subset cut to 1,000 examples. The four variants cross 23 vs ten languages with and without CoVoST 2 AST data at 20% of the mixture (hyperparameters in Table 4).

## Key Results

**Synthetic speech quality (Table 2).** Naturalness ranges from 1.8 (Romanian, SeamlessM4T) to 4.0 (Polish, XTTS) and averages 3.0. Content understanding ranges from 2.4 (Hebrew, MMS) to 4.9 (Spanish, XTTS) and averages 4.1. XTTS languages average 3.3 naturalness and 4.2 understanding, against 2.25 and 3.3 for MMS and 2.5 and 3.9 for SeamlessM4T. Japanese (2.9) and Vietnamese (2.8) have the lowest understanding scores among XTTS and SeamlessM4T languages respectively. On the benchmark subset, 72% of machine translations needed human edits, from 43% (Turkish) to 86% (Chinese).

**Baseline evaluation (Figures 3 and 4).** Against the Whisper + Aya cascade, the open-weight speech LMs mostly lose. With the Command A judge, the cascade wins 93.3% against Qwen2-Audio, 91.7% against Phi-4-MM and 85.7% against Qwen2.5-Omni, which wins 12.6%. The commercial models win against the cascade, except Gemini 2.5 Flash Lite: GPT-Audio 70.4% vs 28.5%, Gemini 2.5 Pro 69.8% vs 29.5%, Gemini 2.5 Flash 60.1% vs 38.5%, and Flash Lite 28.5% vs 69.5%. The GPT-4o judge gives the same ordering (for example GPT-Audio 69.6%, Qwen2.5-Omni 13.2%). Human preference checks on eight languages agree with Command A 75.6% of the time for Qwen2.5-Omni (κ = 0.186) and 52.4% for GPT-Audio (κ = 0.185). The authors attribute the low κ to a high baseline agreement probability (footnote 2).

**ASR and AST (Table 3).** The cascade has the lowest average ASR error (17.8) of the five systems. Average error is 82.8 for Qwen2-Audio, 98.7 for Phi-4-MM and 49.7 for Qwen2.5-Omni. Qwen2-Audio and Phi-4-MM exceed 100% WER on many languages (Phi-4-MM reaches 447.8 on Hebrew). On AST, Qwen2.5-Omni has the highest average BLEU (22.7, cascade 21.0) and chrF (46.6, cascade 37.8).

**MULTISPEECHQA finetuning (§5.1, Figures 5 and 6).** The LoRA-finetuned Qwen2.5-Omni wins 60.6% of pairwise comparisons against the original model and loses 28.0%. Against the cascade it wins 34.2% and loses 59.8%. That is more than the 12.6% the unfinetuned model reaches with the Command A judge in Figure 3, but the cascade still wins most comparisons, and the Figure 6 caption does not name the judge. The per-language breakdown is uneven. The finetuned model wins most clearly in Polish (85.5% vs 7.5%), Italian (86.0% vs 13.5%) and Romanian (84.0% vs 11.9%). In Czech, Greek, Farsi, Hebrew and Hindi the original model wins more often than the finetuned one, and Greek, Farsi and Hebrew have tie rates of 46 to 51%. Average ASR error moves from 49.7 to 50.4 and average BLEU from 22.7 to 21.0. Averages hide large per-language swings: Japanese CER falls from 75.9 to 31.3 and Romanian WER from 89.3 to 74.6, while Vietnamese WER rises from 50.9 to 169.3.

**Data-mixture study (§6.2, Figure 7).** The 23-language ALL+AST model beats the ten-language TEN+AST model 56.7% to 19.7% (23.7% ties), which the authors read as no capacity dilution at 23 languages. ALL+AST beats ALL 46.8% to 34.1% (19.1% ties). The authors conclude that adding AST data does not give a consistent improvement.

## Novelty Assessment

The contribution is a data and benchmark resource. Translating and synthesizing English instruction data into other languages follows the Phi-4-Multimodal recipe that the paper cites, and the system components (SeamlessM4T v2, XTTS, MMS, LoRA on Qwen2.5-Omni, a SALMONN recipe) are all off-the-shelf. What is new is the scale and language coverage (23 typologically diverse languages, 9,200 hours), the human-corrected 200-pair-per-language SQA benchmark, the per-language listening scores for the synthetic speech, and a controlled from-scratch study of language count and AST data. The evaluation has clear limits. All SQA results come from LLM-judge pairwise preferences, human-judge agreement is low for the commercial model, and the evidence that finetuning helps rests on one model with one LoRA configuration.

## Field Significance

Moderate — The paper provides an open multilingual instruction corpus and benchmark for speech-input LMs and shows that synthetic, machine-translated speech is enough to improve spoken QA in many languages with little change in average ASR error or AST BLEU. It also gives evidence that a cascade of strong ASR and a multilingual LLM still beats open speech LMs on multilingual spoken QA, even after finetuning.

## Claims

- **supports:** Synthetic instruction data built by machine translation and TTS can improve multilingual spoken question answering in speech LMs without real recorded speech in the target languages.
  > *Evidence:* LoRA finetuning Qwen2.5-Omni on MULTISPEECHQA (translated VA 400K questions synthesized with XTTS, MMS or SeamlessM4T) wins 60.6% vs 28.0% against the unfinetuned model under an LLM judge across 23 languages. *(§5.1, Figure 6)*
- **complicates:** Gains from synthetic multilingual instruction data are uneven across languages and track the quality of the TTS and translation used to build it.
  > *Evidence:* Rated naturalness ranges from 1.8 to 4.0 and is lowest for the MMS and SeamlessM4T fallback languages. After finetuning, the original model still wins more often in Czech, Greek, Farsi, Hebrew and Hindi, and Vietnamese ASR WER rises from 50.9 to 169.3. *(§3.2, Table 2; §5.1, Figure 5, Table 3)*
- **supports:** Cascades of a strong multilingual ASR model and a multilingual text LLM outperform open-weight end-to-end speech LMs on multilingual spoken question answering and ASR.
  > *Evidence:* The Whisper Large v3 + Aya Expanse 8B cascade wins 85.7% to 93.3% of SQA comparisons against Qwen2-Audio, Phi-4-MM and Qwen2.5-Omni, still wins 59.8% against the MULTISPEECHQA-finetuned Qwen2.5-Omni, and has an average ASR error of 17.8 against 49.7 to 98.7 for the speech LMs. Commercial models other than Gemini 2.5 Flash Lite beat the cascade. *(§4.4, Figures 3, 4 and 6, Table 3)*
- **refines:** Instruction-tuning a speech LM on spoken QA can add question-answering ability while leaving average recognition and translation performance roughly unchanged.
  > *Evidence:* After MULTISPEECHQA finetuning, Qwen2.5-Omni's average ASR error moves from 49.7 to 50.4 and average AST BLEU from 22.7 to 21.0, despite large per-language swings in both directions. *(§5.1, Table 3)*
- **complicates:** LLM-as-a-judge preference scores for multilingual spoken QA agree only modestly with native-speaker judgments, especially when the compared systems are close in quality.
  > *Evidence:* On eight languages with three native-speaker annotations per pair, agreement with the Command A judge is 75.6% (κ = 0.186) for Qwen2.5-Omni vs the cascade and 52.4% (κ = 0.185) for GPT-Audio vs the cascade. *(§4.5)*

## Limitations and Open Questions

> [!warning] All SQA results (baseline comparisons, finetuning gains, data-mixture ablations) are LLM-judge pairwise win rates. Human validation covers eight languages and two systems, with κ below 0.19 (the authors attribute the low κ to high chance agreement from skewed quality between the compared systems; raw agreement is 75.6% and 52.4%), and the judge for the Figure 6 finetuning comparison is not named.

- Every question is synthetic speech in a cloned or single-speaker TTS voice, translated from one English source (VA 400K). Benchmark questions come from the same pipeline, so the SQA gains may not transfer to natural, spontaneous multilingual speech. Real speech appears only in the ASR and AST tasks.
- Translation quality is a known weakness: 72% of benchmark translations needed human correction, and the training split was not corrected (§3.3, §Limitations).
- The listening test uses 20 pairs per language with at least two raters. Czech has no ratings, and English, which was not synthesized for this work, is not rated.
- Finetuning is tested on one model with one LoRA configuration. The from-scratch study compares ten and 23 languages only with AST data in both arms, and the AST ablation covers one mixture ratio (20%).
- The benchmark measures win rates against a single cascade reference. That gives no absolute quality scale and makes results depend on the strength of Whisper + Aya in each language.

## Wiki Connections

- [[spoken-language-model|Spoken Language Model]] — The paper builds training data and a benchmark for LLMs that consume external spoken questions, and finetunes and trains such models in 23 languages.
- [[fine-tuning|Fine-Tuning]] — LoRA adaptation of a pretrained omni model on MULTISPEECHQA is the evaluated intervention, with gains on spoken QA and roughly unchanged ASR and AST.
- [[subjective-evaluation|Subjective Evaluation]] — Native-speaker raters score the dataset's synthetic speech for naturalness and comprehensibility per language, and native speakers validate the LLM judge's pairwise preferences.
- [[evaluation-metrics|Evaluation Metrics]] — MULTISPEECH-BENCH introduces a multilingual pairwise LLM-judge protocol for spoken QA and reports its agreement with human judgments.
- [[2503.20215|Qwen2.5-Omni]] — The strongest open-weight baseline and the model the paper finetunes with LoRA on MULTISPEECHQA.
- [[2407.10759|Qwen2-Audio]] — An open-weight baseline that loses most SQA comparisons to the cascade and has high ASR error outside its training languages.
- [[2503.01743|Phi-4-Multimodal]] — An open-weight baseline whose translate-and-synthesize data recipe the paper extends to 23 languages.
- [[2212.04356|Whisper]] — Supplies the ASR front end of the cascade baseline and the speech encoder of the from-scratch SALMONN-style models.
- [[2310.13289|SALMONN]] — Its architecture and two-stage training recipe are reused for the from-scratch data-mixture study.
- [[2406.04904|XTTS]] — The main TTS engine used, with voice cloning, to synthesize the spoken questions for most languages.
- [[2408.16725|Mini-Omni]] — The source of the English VoiceAssistant-400K data that MULTISPEECHQA translates and resynthesizes.
- [[2312.05187|Seamless]] — SeamlessM4T v2 Large translates every instruction-completion pair and synthesizes speech for four languages XTTS does not cover.
