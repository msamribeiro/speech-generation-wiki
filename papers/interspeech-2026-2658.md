---
id: "interspeech-2026-2658"
title: "High-Quality Speech Synthesis for Under-Resourced Ethiopian Languages"
authors: ["Rahel Mekonen Tamiru", "Solomon Teferra Abate", "Martha Yifiru Tachbelie", "Abel Mulat Alemu", "Samuel Rahimeto Kebede", "Rosa Tsegaye Aga"]
organization: "Ethiopian Artificial Intelligence Institute / Addis Ababa University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS]
architecture: [transformer-enc-dec]
conditioning: [text-conditioned, speaker-conditioned]
training: [fine-tuning]
model_size: "not reported"
codec_used: "none"
datasets_train: ["Amharic studio TTS corpus (100 h, 2 speakers, plus 13 h targeted homograph/gemination set; new)", "Afan Oromo studio TTS corpus (100 h, 2 speakers; new)"]
datasets_eval: ["250 synthesized utterances per language (Amharic, Afan Oromo), listening test"]
metrics:
  - name: MOS
    value: 4.65
    system: proposed (Amharic, overall average, 95% CI [4.60, 4.70])
    testset: Amharic listening test, 250 utterances
  - name: MOS
    value: 4.62
    system: proposed (Amharic, naturalness, 95% CI [4.53, 4.71])
    testset: Amharic listening test, 250 utterances
  - name: MOS
    value: 4.68
    system: proposed (Amharic, intelligibility, 95% CI [4.60, 4.76])
    testset: Amharic listening test, 250 utterances
  - name: MOS
    value: 4.65
    system: proposed (Amharic, pronunciation, 95% CI [4.56, 4.73])
    testset: Amharic listening test, 250 utterances
  - name: MOS
    value: 4.43
    system: proposed (Afan Oromo, overall average, 95% CI [4.37, 4.49])
    testset: Afan Oromo listening test, 250 utterances
  - name: MOS
    value: 4.58
    system: proposed (Afan Oromo, naturalness, 95% CI [4.49, 4.67])
    testset: Afan Oromo listening test, 250 utterances
  - name: MOS
    value: 4.72
    system: proposed (Afan Oromo, intelligibility, 95% CI [4.64, 4.80])
    testset: Afan Oromo listening test, 250 utterances
  - name: MOS
    value: 3.98
    system: proposed (Afan Oromo, pronunciation, 95% CI [3.84, 4.12])
    testset: Afan Oromo listening test, 250 utterances
  - name: MOS
    value: 4.12
    system: proposed (Amharic, overall, before adding the 13 h targeted set)
    testset: Amharic listening test (text, §4.2)
code_available: false
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/tamiru26_interspeech.html"
related_concepts: [transformer-enc-dec-tts, fine-tuning, subjective-evaluation]
related_papers: []
field_significance:
  level: "low"
  type: [dataset-contribution]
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
> **Tamiru et al.** (Ethiopian Artificial Intelligence Institute / Addis Ababa University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/tamiru26_interspeech.html) · Demo: ✗ · Code: ✗
>
> Records 100 hours of studio-quality, two-speaker TTS speech each for Amharic and Afan Oromo (also written Afaan Oromo), adds a 13-hour Amharic set targeting gemination and homographs, and fine-tunes SpeechT5 on each language, reporting listener MOS of 4.65 (Amharic) and 4.43 (Afan Oromo).

## Problem

Amharic and Afan Oromo are widely spoken in Ethiopia but have little speech synthesis support. Earlier TTS attempts for both languages used concatenative, formant or HMM-based statistical synthesis trained on small, domain-limited data, and most existing Ethiopian speech corpora were collected for ASR rather than synthesis. The authors state that, to their knowledge, no studio-quality, TTS-specific corpus existed for any Ethiopian language. Amharic adds language-specific difficulties: gemination is not marked in the Ge'ez (Fidel) script, and homographs (the paper's example is "Gena", which can mean "Christmas", "still early" or "there is more") take different pronunciations depending on context.

## Method

The main contribution is data. Sentences were drawn from books, news, school materials and conversational text, cleaned, and recorded in a studio by two speakers per language (one male, one female) at 16 kHz, 16-bit mono. The Amharic set has 82,865 utterances (100 h) and the Afan Oromo set 78,013 utterances (100 h). For Amharic, a further 13 h of sentences built around homographs, geminated words and context-dependent pronunciations was recorded under the same conditions, bringing Amharic training data to 113 h (§2.2, §2.3). Text normalization spells out numbers, dates, abbreviations and symbols in words (the SpeechT5 tokenizer does not support digits), and Amharic text is transliterated from Ge'ez script to a standardized Latin representation so the stock SpeechT5 tokenizer can be used for both languages.

The model is SpeechT5, a Transformer encoder-decoder: tokenized text passes through a text encoder pre-net, the encoder-decoder generates an 80-dimensional log Mel-spectrogram through a speech decoder pre-net, a post-net refines it, and a neural vocoder (not named in the paper) produces the 16 kHz waveform. Training starts from a SpeechT5 base checkpoint pre-trained on speech-text data and already fine-tuned for TTS on English LibriTTS, then fine-tuned on the new data with Adam (learning rate 1e-5), mixed precision and gradient accumulation; sequences longer than 200 tokens are dropped. The objective is MSE on spectrogram predictions. Per-utterance 512-dimensional x-vector speaker embeddings condition the decoder, and at inference the embedding is chosen by target training speaker. The paper refers to the Amharic and Afan Oromo "systems" and "models" in the plural and reports results per language, so each language appears to have its own fine-tuned model; it does not describe a single model shared across languages. Model size is not reported.

## Key Results

Objective results are validation losses only (§4.1). For Afan Oromo, going from 50 h to 100 h of training data lowered validation MSE from 0.3996 to 0.3662. For Amharic, it fell from 0.3915 (50 h) to 0.3710 (100 h), and to 0.3675 after adding the 13 h targeted set. No WER, CER, speaker similarity or other objective synthesis metric is reported.

The subjective test (§4.2, Table 1) used ten expert native speakers rating 250 synthesized utterances per language on 5-point scales for naturalness, intelligibility and pronunciation, with 95% confidence intervals:

| Dimension | Amharic | Afan Oromo |
|---|---|---|
| Naturalness | 4.62 [4.53, 4.71] | 4.58 [4.49, 4.67] |
| Intelligibility | 4.68 [4.60, 4.76] | 4.72 [4.64, 4.80] |
| Pronunciation | 4.65 [4.56, 4.73] | 3.98 [3.84, 4.12] |
| Overall average | 4.65 [4.60, 4.70] | 4.43 [4.37, 4.49] |

Pronunciation is the weakest dimension for Afan Oromo, at 3.98, below its naturalness and intelligibility scores. For Amharic, the text reports that adding the 13 h targeted set raised overall MOS from 4.12 to 4.65; the 4.12 condition is not shown in Table 1 and no confidence interval is given for it.

No baseline system was trained or rated in this study. The Discussion compares with MOS ranges reported by earlier Amharic (2.8 to 4.0) and Afan Oromo (around 3.0 to 4.3) systems and cites MMS figures for both languages, but these numbers come from other papers with different test sets and listeners, so the comparison is not controlled.

## Novelty Assessment

The model is unchanged SpeechT5 with x-vector speaker conditioning, fine-tuned per language; there is no architectural or training-method contribution. The contribution is the 200 h studio TTS corpus for two under-resourced languages, plus the targeted Amharic homograph and gemination recordings and the evidence that this small, phenomenon-focused set improves listener ratings. The data finding is plausible but weakly evidenced: one before/after comparison without a confidence interval or per-dimension breakdown, and a validation-loss reduction of 0.0035 from the targeted set.

## Field Significance

Low — The paper's main value is a new studio-quality, TTS-specific corpus for Amharic and Afan Oromo; the authors say it will be released subject to institutional policy approval, and no access link is given. The modelling is an off-the-shelf SpeechT5 fine-tune, and the single-system MOS results give only narrow evidence about how targeted pronunciation data helps low-resource TTS.

## Claims

- **supports:** Adding a small amount of training speech that deliberately covers a language's hard pronunciation phenomena (gemination, homographs) can improve perceived pronunciation and overall quality of low-resource TTS beyond what generic data provides.
  > *Evidence:* Adding a 13 h Amharic set built around homographs, geminated words and context-dependent pronunciations raised overall MOS from 4.12 to 4.65 and lowered validation loss from 0.3710 to 0.3675; the 4.12 condition has no reported confidence interval or per-dimension scores. *(§2.3, §4.1, §4.2)*
- **supports:** A Transformer encoder-decoder TTS model pre-trained on English can be fine-tuned to a new low-resource language with a non-Latin script by romanizing the text and reusing the original tokenizer, yielding high listener ratings.
  > *Evidence:* Amharic text was transliterated from Ge'ez to Latin and both languages used the stock SpeechT5 tokenizer on a checkpoint fine-tuned on English LibriTTS; overall MOS was 4.65 for Amharic and 4.43 for Afan Oromo from ten native-speaker raters. *(§2.3, §3, Table 1)*
- **complicates:** In low-resource TTS, high naturalness and intelligibility ratings can hide a clear pronunciation-accuracy deficit, so pronunciation should be rated as its own dimension.
  > *Evidence:* The Afan Oromo system scored 4.58 naturalness and 4.72 intelligibility but 3.98 pronunciation, with non-overlapping 95% confidence intervals between pronunciation and the other two dimensions. *(§4.2, Table 1)*
- **refines:** Increasing in-domain studio data from tens to around a hundred hours per language still gives measurable generalization gains for single-language fine-tuning of a pretrained TTS model.
  > *Evidence:* Doubling training data from 50 h to 100 h reduced validation MSE from 0.3996 to 0.3662 for Afan Oromo and from 0.3915 to 0.3710 for Amharic; no listener or intelligibility metric was reported for the 50 h models. *(§4.1)*

## Limitations and Open Questions

> [!warning] No baseline system is evaluated
> The study rates only its own systems. Comparisons with earlier Amharic and Afan Oromo TTS and with MMS rely on MOS values reported in other papers, with different test sets and listeners, so the claimed improvement over prior systems is not established by a controlled comparison.

- The evaluation has no objective synthesis metrics (no WER/CER from an ASR model, no speaker similarity); the only objective numbers are validation losses.
- The 4.12 to 4.65 Amharic gain from the targeted set is reported in prose only, without confidence intervals, per-dimension scores, or a statement that the same utterances and raters were used.
- Each language has two speakers, so "multi-speaker" synthesis is limited to the training voices selected by x-vector; generalization to unseen speakers is not tested.
- The neural vocoder is not named, and model size and training duration are not reported.
- At inference the system assumes standardized input text; automatic homograph disambiguation (a linguistic front end) is left for future work, so the pronunciation gains depend on input text in which the intended reading is already resolved.
- Afan Oromo pronunciation (3.98) lags its other scores, and the paper does not analyse which errors remain or record a targeted set for this language.
- Corpus release is promised only "subject to institutional policy approval"; code, samples and model weights are not mentioned.

## Wiki Connections

- [[transformer-enc-dec-tts|Transformer Encoder-Decoder TTS]] — Fine-tunes the SpeechT5 Transformer encoder-decoder, with x-vector speaker conditioning, for Amharic and Afan Oromo.
- [[fine-tuning|Fine-Tuning]] — Adapts a SpeechT5 checkpoint already fine-tuned on English LibriTTS to two new languages, with romanized Amharic text and the original tokenizer.
- [[subjective-evaluation|Subjective Evaluation]] — Reports MOS from ten expert native-speaker raters on 250 utterances per language, broken down into naturalness, intelligibility and pronunciation, with 95% confidence intervals.
