---
id: "interspeech-2026-0930"
title: "Poly-InstructTTS: Learning In-the-Wild Expressive Speech Synthesis from Open-Ended Instructions"
authors: ["Junhui Zhang", "Qianhui Xu", "Qingxiang Guo", "Dawei Yang", "Ling Miao", "Qiangqiang Wang", "Yang Song"]
organization: "ZuoYeBang Technology"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS]
architecture: [autoregressive-LM, flow-matching]
conditioning: [text-conditioned, instruction-conditioned, emotion-conditioned, prompt-conditioned, speaker-conditioned]
training: [supervised, fine-tuning]
model_size: "GPT initialised from Qwen2.5-0.5B-Instruct; total system size not reported"
codec_used: "CosyVoice 2 speech tokenizer (25 Hz supervised semantic tokens); CosyVoice 3 flow-matching and vocoder"
datasets_train: ["Emilia (GPT pre-training)", "MLS (GPT pre-training)", "In-house 1,000 h film/TV instruction corpus (1.1M utterances, not released)", "In-house 200 h, 10-speaker SFT set"]
datasets_eval: ["InstructTTSEval (base)", "Expanded InstructTTSEval test set (200 samples, released)", "LibriTTS (reference audio only)", "In-house 10-speaker SFT evaluation"]
metrics:
  - name: WER
    value: 4.42
    system: proposed
    testset: "InstructTTSEval (General column of Table 2)"
  - name: WER
    value: 2.09
    system: Qwen3-TTS-12Hz-1.7B-VD
    testset: "InstructTTSEval (General column of Table 2)"
  - name: MOS
    value: 3.88
    system: proposed
    testset: "InstructTTSEval base (N-MOS, naturalness and stability)"
  - name: MOS
    value: 4.28
    system: Gemini-Pro TTS
    testset: "InstructTTSEval base (N-MOS, naturalness and stability)"
  - name: MOS
    value: 3.36
    system: proposed
    testset: "Expanded InstructTTSEval test set (N-MOS)"
  - name: MOS
    value: 4.24
    system: Qwen3-TTS-12Hz-1.7B-VD
    testset: "Expanded InstructTTSEval test set (N-MOS)"
  - name: MOS
    value: 4.02
    system: proposed (instruction-conditioned speaker fine-tuning)
    testset: "10 fine-tuned speakers (N-MOS)"
  - name: MOS
    value: 3.76
    system: proposed (base, FM-stage timbre injection only)
    testset: "10 fine-tuned speakers (N-MOS)"
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/zhang26m_interspeech.html"
url_preprint: "https://arxiv.org/abs/2608.20387"
related_concepts: [instruction-conditioned-tts, autoregressive-codec-tts, emotion-synthesis, speaker-adaptation, subjective-evaluation]
related_papers: ["2601.01459", "2601.15621", "2512.23808", "2402.01912", "2211.12171", "2506.16381", "2412.10117", "2505.17589", "2412.15115", "2407.05361", "2012.03411", "1904.02882", "2406.02430", "2506.21619", "2409.00750", "2312.15821", "iclr-2026-F7GmbfyVg9", "2504.12867", "1412.6980"]
field_significance:
  level: "moderate"
  type: [architectural-novelty, evaluation-contribution]
generation:
  schema_version: 2
  date: "2026-12-12"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-ingest-agent
  model: "claude-opus-5-5"
  commit: "38f08da"
---

> [!abstract] Interspeech · 2026 · Conference
> **Junhui Zhang et al.** (ZuoYeBang Technology) · [→ Paper](https://www.isca-archive.org/interspeech_2026/zhang26m_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2608.20387) · Demo: ✓ · Code: ?
>
> Poly-InstructTTS trains an instruction-following GPT-FM TTS system on 1,000 hours of film and TV speech with LLM-written instructions. Its GPT takes no audio prompt and predicts a few attribute "thinking tokens" before the speech tokens. On InstructTTSEval it has the highest role-play score and the highest instruction-following MOS on the base set, but it does not lead on every metric.

## Problem

Natural-language instruction control of TTS is limited by two things. First, expressive training data is scarce. Open corpora such as LibriTTS and MLS are mostly neutral read speech. Emotion corpora cover a few categories and have no free-text descriptions, and most instruction datasets are built from audiobooks, podcasts or commercial TTS output. Second, GPT-FM zero-shot systems usually feed a prompt audio clip to the GPT. The prompt's style can then conflict with the style that the instruction asks for, which the authors call style leakage. Earlier instruction systems also either keep the audio prompt (FlexiVoice), limit themselves to major emotions (EmoVoice), or convert text to phonemes and lose high-level semantics (TextrolSpeech).

## Method

**Data pipeline (§3.1).** About 2,500 hours of raw film and TV media are cut into clips using subtitle timestamps and Silero VAD. The center-channel audio track is extracted and denoised with Demucs and then ClearerVoice. ElevenLabs' speech-to-text API provides ASR, speaker diarization and paralinguistic tags (for example `<breathing>`, `<whisper>`, `<laughter>`). The ASR output is fuzzy-matched to the subtitles: low-WER segments take the subtitle text, and high-WER segments are dropped. Gemini 2.5 Pro then writes the instructions in three stages: a summary of the video's content, per-sentence attribute labels (gender, accent, emotion, speaking style) using the video and audio, and a free-text instruction per utterance. The result is 1,000 hours and over 1.1M utterances. Section 4.1.1 reports over 200 accents, 800 fine-grained emotions and 400 style variations; the abstract describes this as "1,000+ fine-grained emotions and styles". Human raters judge the instruction–audio match rate above 95%. The raw data cannot be released for copyright reasons, but the LLM prompts are published.

**Model (§3.2).** The system follows the GPT-FM pattern. An autoregressive GPT, initialised from Qwen2.5-0.5B-Instruct, predicts 25 Hz speech tokens from the CosyVoice 2 tokenizer. Speech tokens become mel-spectrograms through the CosyVoice 3 flow-matching (FM) module, and the CosyVoice 3 vocoder produces the waveform. The FM and vocoder are reused from CosyVoice 3 and are not retrained or ablated as a contribution. The GPT receives no audio prompt. Timbre enters only at the FM stage, from a reference clip (randomly chosen LibriTTS utterances at test time). So the GPT handles content and prosody, and the FM handles speaker identity. The GPT is first pre-trained on Emilia and MLS. It is then post-trained on the instruction corpus with sequences of the form `<Instruct> <Text> <Thinking Tokens> <Speech Tokens>`. The thinking tokens are a small set of special tokens for gender, emotion intensity, style and accent. Style and accent labels are kept when they occur "100+ times" in the training corpus (§3.2); §4.1.1 states the threshold as "200+ occurrences". Pitch and emotion category are deliberately left out of the thinking tokens, so the GPT must realise them from the instruction. The authors say the gender token reduces pitch–timbre mismatches in the FM stage. This design contrasts with OV-InstructTTS, which supervises free-form LLM-generated "thinking text". The authors report that this harmed stability in their setting. Training uses 8 A800 GPUs for 30 epochs, and the system runs at an RTF of about 0.06 on one RTX 4090.

![Figure 1: Overview of our proposed Poly-InstructTTS system. (a) illustrates the data pipeline for constructing the instruction dataset. (b) shows the model architecture of the Poly-InstructTTS based on GPT-FM framework.](assets/interspeech-2026-0930/figure-2.png)

**Instruction-conditioned speaker fine-tuning (§3.3).** To give a specific voice instruction control while keeping its persona, a speaker-ID tag is added before the content text. The tag is `<Unknown>` for the film/TV data and a specific ID such as `<spk 01>` for 200 hours from 10 target speakers. At inference, the target ID conditions the GPT.

**Evaluation set (§4.1.2).** The authors add 200 samples to InstructTTSEval, in the same format. The new samples cover accents and dialects, extreme and low-intensity emotions, unusual personas (robotic, meditation, ASMR), spontaneous disfluent speech, and in-the-wild acoustic conditions (telephone, echo). This expanded set is released on the project page.

## Key Results

Table 2 compares the system with three closed APIs (Gemini-Pro TTS, Gemini-Flash TTS, GPT-4o-mini TTS) and seven open systems. Objective instruction following uses InstructTTSEval's LLM-judged scores: APS (acoustic parameters), DSD (descriptive style) and RP (role-play). Twenty native listeners rate I-MOS (instruction following) and N-MOS (naturalness and stability) on a 5-point scale. The 95% confidence intervals are at most ±0.10.

- **Base set.** Poly-InstructTTS has the highest RP of all rows (88.7; Gemini-Flash TTS 80.1) and the highest I-MOS (3.81; Qwen3-TTS-12Hz-1.7B-VD 3.76, Gemini-Flash 3.71). On APS it is second (91.1 vs Gemini-Flash 92.3). Its DSD (79.2) is well below Gemini-Flash (93.8), Gemini-Pro (86.0) and Qwen3-TTS (82.4). Its N-MOS (3.88) is below Gemini-Pro (4.28), Gemini-Flash (4.26), Qwen3-TTS (4.16) and GPT-4o-mini (3.95).
- **Expanded set.** I-MOS is second (3.96 vs Qwen3-TTS 4.12). RP (90.1) is below GPT-4o-mini (91.5). DSD (84.5) is below most baselines, including Gemini-Flash (92.9), Qwen3-TTS (92.5) and MiMo-Audio (91.5). N-MOS (3.36) is low: it is below Qwen3-TTS (4.24), Gemini-Pro (3.95), Gemini-Flash (3.57) and several older open systems, and among the baselines it is above only OV-InstructTTS, MiMo-Audio and PromptStyle.
- **Stability.** WER is 4.42. Qwen3-TTS (2.09), PromptTTS (2.50) and all three APIs (2.75–2.96) are lower. Among the other open instruction systems, OV-InstructTTS (17.47), MiMo-Audio (5.68), VoxInstruct (9.44), Parler-TTS large (15.67) and PromptStyle (11.39) are higher. The authors attribute their WER to noisy in-the-wild data and label noise.
- **Ablations (Table 2).** Without thinking tokens, I-MOS falls on both sets (3.81 → 3.63 base; 3.96 → 3.58 expanded), as do base APS, RP and N-MOS and expanded APS, DSD and RP. Some scores rise without them, however: base DSD (79.2 → 80.7) and expanded N-MOS (3.36 → 3.42). Adding a frozen FlanT5, Instructor or GTR-base instruction encoder lowers I-MOS on both sets. Some objective scores go up, most visibly expanded RP (92.0, 93.5 and 95.0 vs 90.1). The authors conclude that feeding raw instruction text to the GPT is enough.
- **Speaker fine-tuning (Table 3, 10 speakers).** Fine-tuning raises persona match (P-MOS 3.91 vs 3.62) and naturalness (N-MOS 4.02 vs 3.76) but lowers instruction following (I-MOS 3.30 vs 3.60) compared with FM-only timbre injection.

Two comparability caveats apply. The closed APIs and several baselines are evaluated as black boxes with no shared training data. The baseline labels also do not match the reference list exactly: "PromptTTS [14]" points to PromptTTS 2, and "PromptStyle [13]" points to the original PromptTTS paper. PromptStyle itself does not appear in the reference list.

## Novelty Assessment

The architecture is a standard GPT-FM stack (Qwen2.5 backbone, CosyVoice 2 tokens, CosyVoice 3 FM and vocoder). The new parts are the training and inference design: a GPT with no audio prompt, timbre added only at the FM stage, and a compact set of attribute thinking tokens inserted between the instruction/text and the speech tokens. The thinking tokens sit between Qwen3-TTS's undisclosed thinking design and OV-InstructTTS's free-text reasoning. Their ablation gives a clear I-MOS gain and mixed objective effects. The speaker-ID fine-tuning is a simple and useful recipe. The data pipeline (multi-modal LLM annotation with video context) is the most distinctive contribution, but the corpus is not released, so other researchers get the method and prompts rather than the resource. The expanded 200-sample test set is a small, released evaluation addition. The results are competitive rather than dominant: the system leads on base-set RP and I-MOS and trails strong API and Qwen3-TTS systems on naturalness, WER and DSD.

## Field Significance

Moderate — Poly-InstructTTS shows that a 0.5B GPT-FM system trained on LLM-annotated film and TV speech reaches instruction-following scores comparable to commercial TTS APIs, especially on role-play. Its ablations give paper-local evidence that a few discrete attribute tokens help instruction adherence more than frozen external instruction encoders do. It also documents a trade-off: expressive in-the-wild data improves style control at the cost of WER and naturalness.

## Claims

- **supports:** Training on expressive in-the-wild audiovisual speech annotated with LLM-generated instructions improves instruction adherence in TTS, especially for role-play-style directives.
  > *Evidence:* Trained on 1,000 h of film/TV speech with Gemini-written instructions, Poly-InstructTTS has the highest base-set RP (88.7 vs 80.1 for Gemini-Flash TTS) and I-MOS (3.81) among all systems on InstructTTSEval. *(§3.1, §4.2, Table 2)*
- **supports:** Predicting a compact set of discrete attribute tokens before speech tokens improves instruction adherence in autoregressive TTS more than leaving the model to map free-text instructions directly to speech.
  > *Evidence:* Removing the gender/emotion-intensity/style/accent thinking tokens lowers I-MOS from 3.81 to 3.63 (base) and from 3.96 to 3.58 (expanded). Base DSD (79.2 → 80.7) and expanded N-MOS (3.36 → 3.42) rise slightly without them. *(§3.2, §4.3, Table 2)*
- **complicates:** Expressive training data improves style control but weakens intelligibility and naturalness in autoregressive TTS.
  > *Evidence:* Over post-training, APS/DSD/RP improve while WER rises. The final WER (4.42) and expanded-set N-MOS (3.36) are behind Qwen3-TTS (2.09; 4.24) and the Gemini APIs. *(§4.2 "Limitations and trade-offs", Table 2)*
- **complicates:** Frozen pretrained text encoders for instruction text do not reliably improve instruction-following TTS when the language-model backbone reads the instruction directly.
  > *Evidence:* Conditioning the GPT on frozen FlanT5, Instructor or GTR-base representations lowers I-MOS on both test sets. Some LLM-judged scores rise (expanded RP 92.0–95.0 vs 90.1). *(§4.3, Table 2)*
- **complicates:** Speaker-specific fine-tuning of an instruction-following TTS model improves persona fidelity and naturalness at the cost of instruction adherence.
  > *Evidence:* Instruction-conditioned speaker fine-tuning on 10 speakers raises P-MOS (3.91 vs 3.62) and N-MOS (4.02 vs 3.76) but lowers I-MOS (3.30 vs 3.60) compared with FM-only timbre injection. *(§3.3, §4.4, Table 3)*

## Limitations and Open Questions

The training corpus cannot be released because of the copyright of commercial film and TV media. The pipeline also depends on commercial services (ElevenLabs speech-to-text, Gemini 2.5 Pro). Only the LLM prompts and the 200-sample expanded test set are released, and the paper does not say whether code or model weights will be released. Reproducing the main result therefore requires rebuilding a comparable corpus.

- The authors report weaknesses under noise and echo conditions. They attribute these to the FM module, which is reused unchanged from CosyVoice 3.
- More post-training epochs improve APS/DSD/RP but raise WER. The authors hypothesise that extreme emotions and paralinguistic behaviour weaken text–token alignment.
- APS, DSD and RP are InstructTTSEval's LLM-judged scores. The authors themselves note that LLM evaluators struggle with subtle paralinguistic cues. The human ratings come from 20 listeners who are employees of the authors' company (per the acknowledgments).
- Instruction annotations come from one multi-modal LLM. The >95% match rate is reported without the size of the rated sample.
- The expanded test set has 200 samples, so differences of a few points on its LLM-judged metrics may be within noise.
- Timbre still needs a reference clip. Reference-free voice design is left to future work.
- Some citation numbers in the experiments do not match the reference list (see Key Results), so the exact identity of the "PromptTTS" baseline is unclear.

## Wiki Connections

- [[instruction-conditioned-tts|Instruction-Conditioned TTS]] — Builds an instruction-following TTS system from free-text style instructions and adds an expanded InstructTTSEval test set for accents, extreme emotions and spontaneous speech.
- [[autoregressive-codec-tts|Autoregressive Codec TTS]] — Trains a Qwen2.5-initialised GPT to predict CosyVoice 2 speech tokens with no audio prompt, adding attribute thinking tokens before the speech tokens.
- [[emotion-synthesis|Emotion Synthesis]] — Targets fine-grained and extreme emotions from film/TV data, with an emotion-intensity thinking token and expanded-set tests on extreme and low-intensity emotions.
- [[speaker-adaptation|Speaker Adaptation]] — Proposes speaker-ID fine-tuning that transfers instruction control to 10 target speakers, trading instruction adherence for persona fidelity.
- [[subjective-evaluation|Subjective Evaluation]] — Reports I-MOS, N-MOS and P-MOS from 20 native listeners alongside LLM-judged InstructTTSEval scores.
- [[2601.01459|OV-InstructTTS]] — Main design contrast and baseline: Poly-InstructTTS replaces OV-InstructTTS's free-form thinking text with attribute tokens and reports much lower WER (4.42 vs 17.47).
- [[2601.15621|Qwen3-TTS]] — Strongest open baseline (12Hz-1.7B-VD), which leads on WER, expanded-set I-MOS and N-MOS; its undisclosed thinking-token design is the stated inspiration.
- [[2506.16381|InstructTTSEval]] — Supplies the base benchmark and the APS/DSD/RP metrics; the paper adds a 200-sample complementary test set.
- [[2505.17589|CosyVoice 3]] — Supplies the flow-matching module and vocoder used unchanged for timbre injection and waveform generation.
- [[2412.10117|CosyVoice 2]] — Supplies the 25 Hz speech tokenizer whose tokens the GPT predicts.
- [[2512.23808|MiMo-Audio]] — Open baseline (MiMo-Audio-7B-Instruct), which has higher expanded-set DSD but lower RP, I-MOS and N-MOS on both sets.
- [[2402.01912|Parler-TTS]] — Open baseline (Parler-TTS large), which falls well below on all instruction-following scores and has a WER of 15.67.
- [[2407.05361|Emilia]] — Pre-training corpus for the GPT, together with MLS, before instruction post-training.
