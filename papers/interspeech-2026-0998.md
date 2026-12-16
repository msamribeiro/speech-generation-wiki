---
id: "interspeech-2026-0998"
title: "PolyBench: Benchmarking LLM-based TTS Systems for Chinese Polyphone Disambiguation"
authors: ["Chunhui Lu", "Rui Zhou", "Feifan Chen", "Liming Song", "YoonChoon Hwang", "Junkwang Oh", "Gunu Jho"]
organization: "Samsung Electronics / Samsung R&D Institute China-Beijing"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS, evaluation]
architecture: []
conditioning: []
training: []
model_size: "not applicable (benchmark)"
codec_used: "not applicable (benchmark)"
datasets_train: ["not applicable (benchmark)"]
datasets_eval: ["PolyBench Main (6,016 sentences)", "PolyBench DictWords (2,137 words)", "PolyBench ALLinONE (494 sentences)"]
metrics:
  - name: Poly-PyAcc
    value: 82.02
    system: FireRedTTS-2
    testset: PolyBench Main (All)
  - name: Poly-PyAcc
    value: 86.01
    system: FireRedTTS-2
    testset: PolyBench Main (Common)
  - name: CER
    value: 1.08
    system: FireRedTTS-2
    testset: PolyBench Main
  - name: Poly-CharAcc
    value: 92.67
    system: FireRedTTS-2
    testset: PolyBench Main
  - name: Poly-PyAcc
    value: 79.10
    system: G2PW (G2P baseline)
    testset: PolyBench Main (All)
  - name: Poly-PyAcc
    value: 72.69
    system: G2PW (G2P baseline)
    testset: PolyBench Main (Surname)
  - name: Poly-PyAcc
    value: 85.58
    system: FireRedTTS-2
    testset: PolyBench DictWords
  - name: Poly-PyAcc
    value: 69.66
    system: FireRedTTS-2
    testset: PolyBench ALLinONE (202/494 sentences fully correct)
  - name: Model Labeling Accuracy
    value: 93.06
    system: Qwen3-Omni-Instruct (automatic labeler)
    testset: ALLinONE synthesized by Qwen3-Omni (1,138 polyphone instances)
code_available: true
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/lu26_interspeech.html"
related_concepts: [evaluation-metrics]
related_papers: ["2509.02020", "2506.21619", "2512.14291", "2601.15621", "2509.17765", "2412.10117", "2505.17589", "2509.24650", "2503.01710", "2502.04128", "2503.20215", "2502.11946", "2508.19205", "2025.acl-long.313", "2502.17239", "2511.15848", "2512.23808", "2412.19437", "2501.12948"]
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
  commit: "38f08da"
---

> [!abstract] Interspeech · 2026 · Conference
> **Chunhui Lu et al.** (Samsung Electronics / Samsung R&D Institute China-Beijing) · [→ Paper](https://www.isca-archive.org/interspeech_2026/lu26_interspeech.html) · Demo: ✗ · Code: ✓
>
> PolyBench is a three-part Mandarin test suite for polyphone disambiguation in LLM-based TTS. It scores pronunciation at the Pinyin level from the synthesized audio, using an audio language model as the automatic labeler. With it, the authors benchmark 17 open-source LLM-TTS systems and 3 G2P modules.

## Problem

Conventional TTS front-ends convert Chinese text to Pinyin with an explicit grapheme-to-phoneme (G2P) module, so polyphone disambiguation can be scored directly on that module's output. LLM-based TTS systems read raw text tokens and resolve pronunciation implicitly, so there is no intermediate output to score. The usual intelligibility proxy, ASR-based CER, cannot see the error: an ASR system can transcribe the right character even when it was spoken with the wrong reading. Existing Chinese polyphone datasets (CPP, MCP, CVTE-poly) have several problems. CPP has annotation errors and many characters with only one pronunciation, MCP covers only 114 characters, and CVTE-poly reuses the CPP test set. None of them was built to evaluate speech output (§1, §2.1).

## Method

The project repository releases the three test sets and the sentence-generation prompts (§3); no evaluation or labeling code is described as released.

**Main test set (§3.1).** The authors take polyphonic characters and words from the 7th edition of the Contemporary Chinese Dictionary, restricted to the 3,500 Level-I characters of the Table of General Standard Chinese Characters. Rule-based filtering then removes three kinds of entry:
- 7 interjections, whose reading shifts with emotion and tone sandhi;
- variant, non-standard or archaic senses, plus cases where several readings share one meaning;
- 56 characters left with a single valid reading.

This leaves 494 polyphonic characters and 88 polyphonic words. DeepSeek-V3.1 writes context sentences for every reading and meaning, tagged by dictionary marking: Common, Surname, Dialectal (the dictionary's 〈方〉 marking, not dialect speech), Colloquial and Literary. Native Mandarin speakers then check every sentence for unambiguous context, naturalness, Pinyin correctness and category. The result is 6,016 sentences: 5,244 Common, 216 Surname, 205 Dialectal, 100 Colloquial and 251 Literary (Table 2 header).

**Supplementary sets (§3.2).**
- **DictWords** tests lexical context. It contains dictionary compound words with the target characters, minus the 111 characters that have only one common reading across those words. For each (character, reading) pair it keeps the five most frequent words by BCC corpus counts, excluding words already in the main set: 2,137 words covering 375 characters.
- **ALLinONE** stresses multiple polyphones in one context. For each of the 494 characters, DeepSeek-R1 writes one sentence that contains all of that character's readings, and the sentences are checked by hand: 494 sentences with 1,138 polyphone instances.

**Automatic pronunciation labeling (§3.3).** Each system produces about 6 hours of audio across the three sets, which is too much to label by hand. To choose an automatic labeler, the authors hand-annotate the actual pronunciation of every polyphone in ALLinONE audio synthesized by one evaluated system (Qwen3-Omni, per the Table 1 caption). They then compare six candidate labelers against that annotation:
- phoneme-output ASR: Kaldi with a pre-trained Mandarin model, and MMSpeech;
- audio language models prompted to transcribe the speech into Pinyin as actually pronounced: Baichuan-Audio, StepAudio-R1.1, MiMo-Audio and Qwen3-Omni-Instruct.

Qwen3-Omni-Instruct is chosen as the labeler.

**Metrics (§4.2).** All three metrics come from Qwen3-Omni-Instruct transcripts of the synthesized audio:
- **CER** against the reference text;
- **Poly-CharAcc**, the share of polyphonic characters transcribed as the right character;
- **Poly-PyAcc**, the primary metric: the share of polyphonic characters whose initial, final and tone all match the reference.

G2P modules are scored on Poly-PyAcc only, from their Pinyin output. McNemar's test compares each column's best system with every other system (§4.3).

## Key Results

**Labeler validation (Table 1).** On the 1,138 ALLinONE instances, Qwen3-Omni-Instruct agrees with the human labels 93.06% of the time. The other labelers score lower: MiMo-Audio 83.74%, Kaldi 81.55%, StepAudio-R1.1 75.31%, MMSpeech 73.02% and Baichuan-Audio 52.64%. Human labeling puts the TTS system's pronunciation accuracy at 67.75%. The two automatic estimates closest to it come from Kaldi (66.78%) and Qwen3-Omni-Instruct (66.34%), but Qwen3-Omni-Instruct agrees with the human labels far more often. Figure 2 shows that it also makes fewer Pinyin and tone errors than Kaldi.

**Main set (Table 2).** FireRedTTS-2 leads the overall columns:
- Poly-PyAcc of 82.02% (All) and 86.01% (Common), significantly ahead of every other system on both;
- the lowest CER (1.08);
- the highest Poly-CharAcc (92.67), which Index-TTS 2 (92.61) and Qwen3-TTS (92.40) do not significantly differ from.

Next on All Poly-PyAcc come Index-TTS 2 (80.83), GLM-TTS (80.32) and Qwen3-Omni-Instruct (80.18). The lowest LLM-TTS system is Chatterbox at 68.06%. Across the 17 LLM-TTS systems, Poly-CharAcc spans 88.72 to 92.67 (under 4 points), while Poly-PyAcc spans 68.06 to 82.02. In every LLM-TTS row, Poly-CharAcc is at least 10 points above Poly-PyAcc (§4.3.1).

**G2P comparison.** Among the G2P baselines, G2PW reaches 79.10% overall, below nine of the LLM-TTS systems. It has the highest Surname score of any system (72.69). There, Index-TTS 2 (70.51), G2PM (72.22) and the F5-TTS G2P module (68.06) are not significantly different from it, and all other LLM-TTS systems are significantly lower. G2PW also has the highest Literary score (67.91), and every other system is significantly lower; the best LLM-TTS system there is CosyVoice3 at 60.00. The authors sum this up as G2PW outperforming all TTS systems except Index-TTS 2 in these two categories.

**Category bests.** The best system differs by category:
- Dialectal: Qwen2.5-Omni, 43.91;
- Colloquial: CosyVoice3, 51.69.

Most systems are not significantly different from the best in either column. Dialectal is the hardest category, with scores of 30.87 to 43.91 for LLM-TTS systems.

**Supplementary sets.** On DictWords, FireRedTTS-2 scores 85.58, significantly ahead of every other system; Index-TTS 2 is next at 84.20. The text gives a 23.3% gap between FireRedTTS-2 and Chatterbox. Chatterbox's cell is 63.05, which is 22.53 points below FireRedTTS-2. The lowest LLM-TTS score is OuteTTS at 62.36, and the F5-TTS G2P module scores 62.27.

On ALLinONE, FireRedTTS-2 reaches 69.66% Poly-PyAcc and gets every polyphone right in 202 of 494 sentences. Index-TTS 2 (68.51%, 194 sentences) is not significantly different. The F5-TTS G2P module gets no sentence fully correct (46.09%).

## Novelty Assessment

The new element is the evaluation methodology. Polyphone accuracy is scored from the synthesized audio at the Pinyin level, using an audio language model labeler whose choice is backed by a human-labeled comparison. The test sets come from a standard dictionary pipeline (dictionary extraction, LLM sentence generation, native-speaker verification), and the category split follows the dictionary's own markings. This makes PolyBench more systematic than the earlier G2P datasets, but it is not a conceptual departure from them. The benchmark sweep (17 LLM-TTS systems, 3 G2P modules, McNemar significance testing) is broad for a Mandarin front-end question. No model is proposed.

## Field Significance

moderate — PolyBench provides a reusable, statistically tested measure of a Mandarin pronunciation failure that CER-based intelligibility scores do not capture. It shows that the strongest open LLM-TTS systems still mispronounce about one in five polyphones, and that a dedicated G2P model remains stronger on surname and literary readings. Its scope is Mandarin only. The labeling pipeline also depends on one audio language model, which is itself among the evaluated systems.

## Claims

- **supports:** Character-level intelligibility metrics substantially overstate pronunciation correctness for Mandarin polyphones, because recognition can recover the right character from a wrong reading.
  > *Evidence:* Across 17 LLM-TTS systems, Poly-CharAcc spans 88.72 to 92.67, while Pinyin-level Poly-PyAcc spans 68.06 to 82.02. Every system's Poly-PyAcc is at least 10 points below its Poly-CharAcc. *(§4.3.1, Table 2)*
- **complicates:** End-to-end LLM-based TTS does not yet match dedicated G2P modules on rare pronunciation categories, even when it leads on common usage.
  > *Evidence:* The best LLM-TTS system beats G2PW overall (82.02 vs 79.10 Poly-PyAcc) and on Common (86.01 vs 82.18). G2PW leads Literary (67.91; every other system significantly lower) and Surname (72.69; Index-TTS 2 at 70.51 is the only LLM-TTS system not significantly lower). *(§4.3.1, Table 2)*
- **supports:** Audio language models prompted for phonetic transcription can approximate human pronunciation labels well enough for large-scale TTS pronunciation scoring.
  > *Evidence:* Qwen3-Omni-Instruct agrees with human labels on 93.06% of 1,138 polyphone instances, above Kaldi (81.55) and four other labelers. Its TTS accuracy estimate (66.34%) is close to the human-labeled value (67.75%). *(§3.3, Table 1, Figure 2)*
- **complicates:** Audio language models vary widely as phonetic labelers, so using one as an evaluator requires validation against human labels.
  > *Evidence:* Labeling accuracy ranges from 52.64% (Baichuan-Audio) to 93.06% (Qwen3-Omni-Instruct). The resulting estimates of the same system's pronunciation accuracy range from 37.78% to 66.34%, against a human-labeled 67.75%. *(§3.3, Table 1)*
- **supports:** Resolving several readings of the same polyphonic character within one sentence remains difficult for current LLM-based TTS.
  > *Evidence:* On ALLinONE, the best system reaches 69.66% Poly-PyAcc and gets all readings right in only 202 of 494 sentences. *(§4.3.2, Table 2)*

## Limitations and Open Questions

> [!warning] Circular labeler
> One audio language model (Qwen3-Omni-Instruct) is the labeler for every metric, and it is also one of the 17 evaluated TTS systems. The labeler was validated only on ALLinONE audio synthesized by Qwen3-Omni itself (Table 1). The paper does not test how well labeling accuracy carries over to other systems' voices and error patterns. It acknowledges that labeling errors can move LLM-TTS scores in either direction (§4.3.1), and it does not report a labeling-error margin per system.

- **Mandarin only.** The benchmark covers only the 3,500 Level-I characters. The authors plan to extend coverage and to reduce tone errors in labeling (§5).
- **Generated sentences.** The test sentences were generated by DeepSeek models from dictionary entries. They were human-verified, but they may still differ in distribution from naturally occurring text.
- **Small categories.** The Colloquial (100) and Dialectal (205) categories are small, so most systems cannot be separated from the best system in those columns. "Dialectal" means dictionary-marked dialectal readings, not dialect speech synthesis.
- **Not a full-quality test.** There is no listening test of the TTS outputs beyond the single-system labeling check. Naturalness and speaker similarity are not measured.
- **G2P comparison.** The authors themselves caution that comparing G2P modules (scored from text output) with LLM-TTS systems (scored from audio through the labeler) may not be fully fair (§4.3.1).

## Wiki Connections

- [[evaluation-metrics|Evaluation Metrics]] — Introduces Poly-PyAcc, a Pinyin-level pronunciation metric computed by an audio language model labeler that was validated against human annotation.
- [[2509.02020|FireRedTTS-2]] — The top system on most PolyBench columns (82.02% main Poly-PyAcc, 85.58 DictWords, 202/494 ALLinONE sentences fully correct).
- [[2506.21619|IndexTTS2]] — The runner-up overall, and the only LLM-TTS system not significantly behind G2PW on surname readings.
- [[2509.17765|Qwen3-Omni]] — Serves as the automatic Pinyin labeler and CER transcriber, and is also evaluated as a TTS system (80.18% main Poly-PyAcc).
- [[2505.17589|CosyVoice 3]] — Evaluated system; best on the Colloquial category (51.69) and the strongest LLM-TTS system on Literary (60.00).
- [[2503.20215|Qwen2.5-Omni]] — Evaluated system; best on the Dialectal category (43.91).
- [[2025.acl-long.313|F5-TTS]] — Its G2P module is one of the three G2P baselines, and it scores lowest on ALLinONE (0 sentences fully correct).
- [[2512.23808|MiMo-Audio]] — A candidate labeler that reached 83.74% labeling accuracy, behind Qwen3-Omni-Instruct.
- [[2601.15621|Qwen3-TTS]] — Evaluated system whose Poly-CharAcc (92.40) is not significantly below the best.
