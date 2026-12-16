---
id: "interspeech-2026-3366"
title: "IN-F5: Adapting an English TTS Foundation Model for Multilingual and Zero-Resource Indian Speech Synthesis"
authors: ["Praveen Srinivasa Varadhan", "Srija Anand", "Siddhartha Soma", "Mitesh M Khapra"]
organization: "AI4Bharat / IIT Madras / Saryps Labs"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS]
architecture: [flow-matching]
conditioning: [text-conditioned, zero-shot, multilingual, prompt-conditioned]
training: [fine-tuning]
model_size: "not reported"
codec_used: "none (100-channel mel spectrogram, 24 kHz)"
datasets_train: ["IndicTTS", "LIMMITS", "Rasa", "Google Crowdsourced TTS", "IndicVoices-R", "IN11 (1417 h, 11 Indian languages, compiled from the above)", "English data from Emilia (EN to EN+IN mixture only)"]
datasets_eval: ["IN11Test-Set (1100 held-out utterances)", "Rasa test set (8 languages)", "30 code-mixed sentences from IndicVoices", "Bhojpuri (simulated zero-resource)", "Tulu (zero-resource)"]
metrics:
  - name: MUSHRA
    value: 73.4
    system: IN-F5 (EN to IN direct fine-tuning), overall
    testset: IN11Test-Set (Table 1; human 77.4)
  - name: MUSHRA
    value: 76.6
    system: IN-F5, naturalness, unseen-speaker voice cloning
    testset: IN11Test-Set (Table 1; human 74.6)
  - name: MUSHRA
    value: 85.8
    system: IN-F5, speaker similarity scale (MUSHRA-S), unseen-speaker voice cloning
    testset: IN11Test-Set (Table 1; human 83.2)
  - name: MUSHRA
    value: 43.2
    system: training from scratch on IN11, overall
    testset: IN11Test-Set (Table 1)
  - name: MUSHRA
    value: 66.2
    system: EN to EN+IN fine-tuning, overall
    testset: IN11Test-Set (Table 1)
  - name: MUSHRA
    value: 76.68
    system: IN-F5, intelligibility scale (MUSHRA-I), code-mixing averaged over all primary languages
    testset: 30 code-mixed sentences (Table 2; human 81.50)
  - name: MUSHRA
    value: 80.5
    system: IN-F5
    testset: Rasa test set, 8 languages (Table 5; human 91.8)
  - name: WER
    value: 19.2
    system: IN-F5 (IndicConformer ASR)
    testset: Rasa test set, 8 languages, % (Table 5; human 18.4)
  - name: SPK-SIM
    value: 97.3
    system: IN-F5 (WavLM cosine similarity, x100)
    testset: Rasa test set, 8 languages (Table 5; human 97.0)
  - name: MUSHRA
    value: 86
    system: IN-F5, mean, simulated zero-resource Bhojpuri
    testset: Bhojpuri (§4.4, Figure 1; human 74)
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/varadhan26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2505.20693"
related_concepts: [multilingual-tts, fine-tuning, flow-matching, zero-shot-tts, subjective-evaluation]
related_papers: ["2025.acl-long.313", "2403.16973", "2407.05361", "2110.13900", "2306.15687", "2112.02418", "2304.09116", "2406.02430", "2409.00750", "2412.10117", "2403.03100", "2402.08093", "2305.09636", "2106.15561"]
field_significance:
  level: "moderate"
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
> **Praveen Srinivasa Varadhan et al.** (AI4Bharat / IIT Madras / Saryps Labs) · [→ Paper](https://www.isca-archive.org/interspeech_2026/varadhan26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2505.20693) · Demo: ? · Code: ?
>
> Fine-tuning an English-pretrained F5-TTS checkpoint directly on 1417 hours of speech in 11 Indian languages works better than training from scratch or than fine-tuning on a mix that keeps English. The resulting model, IN-F5, matches human recordings in MUSHRA for voice cloning and generalises to polyglot, code-mixed, expressive and zero-resource synthesis.

## Problem

English TTS foundation models trained on around 100K hours now reach human-level naturalness, zero-shot voice cloning and expressive prosody. Indian languages have no comparable data or compute. Earlier multilingual and low-resource TTS work (Voicebox, YourTTS, SSL-based, massively multilingual and meta-learning approaches) mostly reports intelligibility and fidelity. It rarely tests emergent abilities such as speaking in another language with a native speaker's voice (polyglot synthesis) or handling code-mixed text. Both matter in a multilingual country like India. The paper asks whether an English foundation model can act as a practical prior for these abilities under strict data and compute budgets. It also asks which adaptation strategy works best. An earlier arXiv version of the same study, by the same four authors, appeared as "Phir Hera Fairy: An English Fairytaler is a Strong Faker of Fluent Speech in Low-Resource Indian Languages".

## Method

The base model is the English [[2025.acl-long.313|F5-TTS]] checkpoint, a non-autoregressive [[flow-matching|flow-matching]] model pretrained on nearly 100K hours. The architecture is unchanged. The text vocabulary grows to 685 raw character tokens covering the scripts of 11 Indian languages (IN11), so no grapheme-to-phoneme front end is needed. The authors justify this with the close spelling-to-sound mapping of Indian scripts. New token embeddings start from randomly sampled embeddings of existing English tokens, which keeps them in the pretrained embedding space and helps fine-tuning stay stable (§2.1).

Three adaptation strategies are compared (§2.2):
- **Φ → IN:** random initialisation, trained on IN11 only.
- **EN → IN:** direct fine-tuning of the English checkpoint on IN11.
- **EN → EN+IN:** fine-tuning on equal amounts of English ([[2407.05361|Emilia]]) and IN11 data.

The IN11 training set totals 1417 hours of Assamese, Bengali, Gujarati, Hindi, Kannada, Malayalam, Marathi, Odia, Punjabi, Tamil and Telugu. It combines studio data (IndicTTS, LIMMITS, Rasa), Google Crowdsourced TTS for speaker diversity, and IndicVoices-R, an ASR corpus restored with speech enhancement, for scale. 1100 held-out utterances, balanced across seen and unseen speakers, gender and age, form the IN11Test-Set (§3.1). The IN11 data is 1.4% of the English pretraining scale (§4.1). Fine-tuning runs up to 150K steps with AdamW (learning rate 5×10⁻⁵, 48K warm-up steps), 30,000 frames per GPU and mixed precision on 32 H100 GPUs. It uses 100-channel mel spectrograms at 24 kHz (§3.2). Model size is not reported.

Two further experiments use the best checkpoint (§2.3, §2.4):
- **Data scaling:** fine-tuning with 1, 10 and 100 hours per language for 150K steps, with all else fixed.
- **Zero-resource synthesis:** Tulu (Kannada script, no prior speech data) and Bhojpuri (Devanagari, with a simulated zero-resource setting). Text comes from translation datasets or existing corpora. IN-F5 synthesises about 1 hour per language with a Rasa Kannada speaker (Tulu) or a Rasa Maithili speaker (Bhojpuri) as the voice prompt. A native speaker checks every sample.

Evaluation uses a MUSHRA variant without a named reference and with detailed rater guidelines, as in [[2304.09116|NaturalSpeech 2]]. The authors add two scales of their own, MUSHRA-S (speaker similarity) and MUSHRA-I (intelligibility). 134 listeners take part, about 12 native speakers per language, each rating at least 30 utterances. Objective metrics are WER from the IndicConformer ASR model and speaker similarity from [[2110.13900|WavLM]] embeddings (§3.3).

## Key Results

**Adaptation strategy (Table 1, MUSHRA).** Direct fine-tuning (EN → IN) scores highest of the three strategies in all nine columns. Its overall score is 73.4, against 66.2 for EN → EN+IN, 43.2 for training from scratch and 77.4 for human recordings. Training from scratch on the same 1417 hours is far behind, which isolates the value of the English prior. The 95% confidence intervals average 2.0 (maximum 3.2), so the 7.2-point gap between the two fine-tuning strategies is well outside them. The paper does not measure English quality after fine-tuning. It argues that the original checkpoint can still serve English.

**Voice cloning (Table 1).** IN-F5 scores above the human recordings for seen speakers (naturalness 78.0 vs 75.9, similarity 86.8 vs 84.6) and for unseen speakers (76.6 vs 74.6, 85.8 vs 83.2). The authors attribute this to cleaner synthetic audio, since listeners may penalise background noise and breath sounds in real recordings. That explanation is a hypothesis, not a tested result.

**Polyglot synthesis (Table 1).** Each language's native-speaker prompts are used to generate speech in the other 10 languages. Against human recordings made in natural environments, IN-F5 is close (naturalness 68.2 vs 70.6, intelligibility 72.3 vs 74.9). Against studio recordings the gap is large (77.6 vs 89.7 naturalness, 83.9 vs 93.0 intelligibility).

**Code-mixing (Table 2, MUSHRA-I).** The average intelligibility is 76.68 against 81.50 for human speech. Results vary by language pair: 85.5 for Hindi mixed with others (human 88.66), 79.53 for Punjabi-Telugu (human 80.09) and 52.5 for Assamese-Telugu (human 72.14). The text also cites 79.8 for Hindi-Bengali and 73.1 for Kannada-Telugu.

**Expressive synthesis (Table 3).** Using Rasa style prompts across 8 languages, IN-F5 scores 82.3 to 85.4 MUSHRA on six styles (happy, sad, anger, surprise, news, book). Human recordings score 91.1 to 93.0, so the model is below human in every style.

**Data scaling (Table 4).** Going from 100 to 10 hours per language costs little: MUSHRA 64.3 to 61.5, seen-speaker similarity 93.1 in both, monoglot WER 32.6% to 31.3% and polyglot WER 30.5% to 31.8%. At 1 hour per language, quality collapses (MUSHRA 33.7, WER 59.4% and 60.4%). Speaker similarity stays above 92 even at 1 hour, which the authors read as speaker modelling carried over from English pretraining. The text also reports that a 10-hour model trained for 150K steps reaches 31.3% monoglot WER, against 40.0% for a 100-hour model trained for 120K steps. That comparison is not in a table, and it mixes data size with step count.

**Prior Indian TTS systems (Table 5, Rasa test set, 8 languages).** IN-F5 has the highest MUSHRA of the four TTS systems: 80.5 ± 1.5, against 73.0 for VoiceCraft, 66.3 for FastSpeech2-HS and 63.8 for FastPitch. Human speech scores 91.8. IN-F5 also has the highest speaker similarity of all rows, 97.3 against 97.0 for human and 95.7 for VoiceCraft. It does not have the lowest WER: FastPitch reaches 18.0% and human speech 18.4%, against 19.2% for IN-F5.

**Zero-resource languages (§4.4, Figure 1).** In simulated zero-resource Bhojpuri, IN-F5 reaches a mean MUSHRA of 86 against 74 for the human recordings. The authors deliberately chose an expressive Maithili prompt speaker, which favours the synthetic samples over a less expressive ground-truth speaker. For Tulu, Figure 1 shows only IN-F5 scores, with no printed values, because no human recordings exist. Neither language's MUSHRA appears as a table value.

## Novelty Assessment

The method is a standard adaptation recipe: vocabulary extension with character tokens, embedding initialisation from existing tokens and full fine-tuning of an existing flow-matching TTS model. None of it is new in structure. The contribution is empirical. The paper runs a controlled comparison of three adaptation strategies on the same data and reports a careful listening-test protocol across 11 languages. It also measures emergent abilities (polyglot synthesis, code-mixing, expressive styles and zero-resource transfer) that low-resource multilingual TTS papers rarely evaluate. The finding that continued English exposure hurts rather than helps comes from one model and one 50/50 mixing ratio. The paper does not test other mixing ratios or measure English retention. The zero-resource "framework" is synthesis with a related-script prompt plus native-speaker checking. No downstream TTS model trained on the validated data is reported.

## Field Significance

Moderate — The paper gives controlled evidence that a 100K-hour English flow-matching TTS model is a strong prior for low-resource multilingual adaptation. With about 1.4% of the pretraining data scale, direct fine-tuning reaches near-human MUSHRA in 11 Indian languages, and training from scratch on the same data cannot. Its main value is empirical: it compares adaptation strategies and evaluates emergent abilities (polyglot, code-mixed, expressive and zero-resource synthesis) in languages that rarely receive this level of listening-test coverage.

## Claims

- **supports:** Initialising from a large English-pretrained TTS model enables high-quality synthesis in low-resource languages that training from scratch on the same data cannot reach.
  > *Evidence:* On 1417 hours of IN11 data, direct fine-tuning of the 100K-hour English F5-TTS checkpoint reaches an overall MUSHRA of 73.4 (human 77.4). The same architecture trained from scratch on the same data reaches 43.2. *(§4.1, Table 1)*
- **contradicts:** Continuing to train on high-resource-language data during multilingual adaptation improves quality in the target low-resource languages.
  > *Evidence:* Fine-tuning on an equal English/IN11 mixture gives an overall MUSHRA of 66.2, against 73.4 for fine-tuning on IN11 alone. The mixture is worse in all nine evaluation columns, including voice-cloning naturalness (69.7 vs 78.0, seen speakers). Only one 50/50 mixing ratio is tested. *(§2.2, §4.1, Table 1)*
- **supports:** A multilingual TTS model adapted from a monolingual foundation model can transfer a speaker's voice across language families and synthesise languages absent from its training data.
  > *Evidence:* With native-speaker prompts used to generate the other 10 languages, polyglot naturalness reaches 68.2 against 70.6 for human recordings in natural environments. Code-mixed intelligibility averages 76.68 against 81.50 for human speech. Simulated zero-resource Bhojpuri, using an unseen Maithili prompt speaker, scores a mean MUSHRA of 86 against 74 for human recordings. *(§4.2, Tables 1–2, §4.4, Figure 1)*
- **complicates:** Listening tests in which synthetic voice-cloning output scores above human recordings may reflect recording artefacts or prompt-speaker choice rather than human parity.
  > *Evidence:* IN-F5 exceeds human recordings in naturalness and similarity for seen and unseen speakers. The authors attribute this to noise, breaths and microphone artefacts in real recordings. Against studio-quality human recordings, IN-F5 is 12 naturalness points behind in polyglot synthesis (77.6 vs 89.7), 6 to 10.5 points behind on every expressive style, and 11.3 points behind on the Rasa test set (80.5 vs 91.8). *(§4.2, Tables 1, 3, 5, §4.4)*
- **refines:** In low-resource TTS adaptation, cutting fine-tuning data per language costs little quality down to about 10 hours, but quality collapses near 1 hour, while speaker similarity stays high throughout.
  > *Evidence:* From 100 to 10 hours per language, MUSHRA goes from 64.3 to 61.5 and monoglot WER from 32.6% to 31.3%. At 1 hour, MUSHRA is 33.7 and WER 59.4%, yet speaker similarity stays at 92.7 (seen) and 93.5 (unseen). *(§4.3, Table 4)*

## Limitations and Open Questions

- The paper does not evaluate English quality after fine-tuning. It also tests only one English/IN11 mixing ratio, so the result against continued English exposure covers a narrow setting.
- No model size, code or demo link is given in the paper. Training uses 32 H100 GPUs, which is a heavy compute budget for a paper framed around constrained settings.
- MUSHRA-S and MUSHRA-I are new rating scales. The paper does not validate them against established similarity or intelligibility measures.
- Scores differ across evaluation setups without explanation. The 100-hour model scores 64.3 MUSHRA in Table 4, while the full model scores 73.4 overall in Table 1. The test conditions behind Table 4 are not specified separately.
- Zero-resource results are limited to listening scores for synthesised speech. The Bhojpuri comparison favours the model by design (expressive prompt speaker against a less expressive ground truth). Tulu has no human reference. No TTS model trained on the validated 1-hour synthetic data is reported.
- The code-mixing test uses 30 hand-curated sentences, and only some language pairs are reported individually.

## Wiki Connections

- [[multilingual-tts|Multilingual TTS]] — One adapted model synthesises 11 Indian languages, plus polyglot, code-mixed and zero-resource output, all evaluated with native-speaker MUSHRA.
- [[fine-tuning|Fine-Tuning]] — The core result compares direct fine-tuning, fine-tuning with English data mixed in, and training from scratch for cross-lingual adaptation of a foundation TTS model.
- [[flow-matching|Flow Matching]] — The adapted model is the flow-matching F5-TTS, fine-tuned end to end with an extended character vocabulary.
- [[zero-shot-tts|Zero-Shot TTS]] — Prompt-based voice cloning of unseen speakers reaches 76.6 naturalness and 85.8 similarity MUSHRA, both above the human recordings.
- [[subjective-evaluation|Subjective Evaluation]] — The paper uses a MUSHRA variant without a named reference, plus two new similarity and intelligibility scales, rated by 134 native-speaker listeners.
- [[2025.acl-long.313|F5-TTS]] — The English-pretrained checkpoint that IN-F5 fine-tunes.
- [[2403.16973|VoiceCraft]] — The strongest prior baseline on the Rasa test set (MUSHRA 73.0 vs 80.5 for IN-F5).
- [[2407.05361|Emilia]] — The English data mixed with IN11 in the EN → EN+IN strategy, which underperforms direct fine-tuning.
- [[2110.13900|WavLM]] — Provides the speaker embeddings for objective speaker-similarity scores.
- [[2304.09116|NaturalSpeech 2]] — The source of the reference-free MUSHRA variant adopted for all listening tests.
- [[2306.15687|Voicebox]] — Cited as prior multilingual work that reaches intelligible low-resource synthesis but does not examine emergent abilities in Indian languages.
- [[2112.02418|YourTTS]] — Cited alongside Voicebox as prior few-minute low-resource adaptation work focused on basic synthesis and intelligibility.
- [[interspeech-2026-2050|Cross-Lingual FastSpeech 2 Speaker Adaptation]] — Later work that uses IN-F5 as a zero-shot teacher to generate synthetic data for a compact FastSpeech 2 model, trading IN-F5's speaker similarity for lower WER and faster inference.
