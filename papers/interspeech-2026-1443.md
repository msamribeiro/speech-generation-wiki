---
id: "interspeech-2026-1443"
title: "Indigenising Speech Technology: Building a TTS Model for te Reo Māori"
authors: ["Gianna Leoni", "Peter-Lucas Jones", "Tūreiti Keith", "Suzanne Duncan"]
organization: "Te Hiku Media"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [TTS]
architecture: []
conditioning: []
training: [fine-tuning]
model_size: "not reported"
codec_used: "not reported"
datasets_train: ["In-house te reo Māori and New Zealand English studio recordings, male voice talent (approx. 24 h: nearly 11 h Māori, over 13 h English, incl. approx. 30 min of transcribed radio interviews)", "In-house recordings, female voice talent (over 8 h: over 3 h Māori, nearly 5 h English)", "Spanish base data (described in prior work [12], not in this paper)"]
datasets_eval: ["In-house Māori benchmark (90 sentences covering all Māori sounds)", "In-house Māori/English code-switching benchmark (100 sentences from an archival meeting transcript)"]
metrics: []
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/leoni26_interspeech.html"
related_concepts: [fine-tuning]
related_papers: []
field_significance:
  level: "low"
  type: [conceptual-contribution]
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
> **Leoni et al.** (Te Hiku Media) · [→ Paper](https://www.isca-archive.org/interspeech_2026/leoni26_interspeech.html) · Demo: ? · Code: ?
>
> Describes an Indigenous-led process for building a te reo Māori TTS voice, covering voice-talent selection and consent, permission-based text curation, studio recording, specialist quality assurance and a qualitative benchmark review; no quantitative evaluation of the resulting voice is reported.

## Problem

Te reo Māori has no publicly available synthetic voice, and no voice for New Zealand English or for the Māori/English code-switching that is part of everyday speech in Aotearoa. The authors argue that open datasets claiming to include Māori are of poor quality and do not reflect the speaker community, that synthesisers built for other languages produce near-unintelligible Māori (the language has single-phoneme digraphs such as "ng" and "wh" and all words end in a vowel), and that no single fluent speaker had enough recorded material of training quality. They also frame the problem as one of data sovereignty: who gives their voice, under what consent, and how the voice is deployed.

## Method

The paper is a process description rather than a modelling paper. It has five stages.

**Voice-talent selection.** The organisation's senior leadership chose a male staff member with advanced proficiency in te reo Māori, broadcasting experience and genealogical ties to the tribes the organisation represents, who takes part in decisions about how his voice is used. A female voice talent was later chosen on the same criteria (genealogical ties, vocal or broadcasting experience, a trusted relationship), though not from within the organisation (§3).

**Data curation.** Only texts with explicit permission from authors or their families are used, with priority on fiction and non-fiction written by Māori for Māori. Texts are split automatically at punctuation in a spreadsheet, then every sentence is manually reviewed by in-house language specialists, who fix conversion errors (split words, decimal points read as full stops), update orthography, correct macrons and check proper nouns with elders. Sentences are segmented to a suitable length, very short fragments are removed, and each sentence is shown on its own slide for reading; a final specialist review closes the stage (§3.0.1).

**Recording.** About six hours were first recorded in the station's radio studio, plus about 30 minutes of the male talent's earlier studio radio interviews, transcribed with the organisation's Māori ASR. Later recordings for both voices were made in an external studio with a producer who also has tribal ties and Māori proficiency, often over multiple takes. As failure modes appeared in trained models, further sentences were recorded to fill gaps (numbers, acronyms, health contexts). The corpus now holds approximately 24 hours of male recordings (nearly 11 h Māori, over 13 h English) and over 8 hours of female recordings (over 3 h Māori, nearly 5 h English) (§3.0.2).

**Quality assurance.** Specialists listen to every recording against its text and decide whether to approve it, have it re-recorded, fix it (for example a clipped or quiet file), or amend the text to match what was said (§3.0.3).

**Model training.** Training is not described in this paper. The authors refer to their earlier work [12], which they say covered IPA phonemisation, the use of Spanish training data because of its phonetic similarity to Māori (most Māori phonemes are covered, but vowel length and the rolled /r/ differ), fine-tuning on the Māori voice-talent data, and compute (§3.0.4). The model architecture, size and acoustic representation are not reported here.

**Benchmark review.** After each training run, language specialists review the output qualitatively. Two in-house benchmarks were built: 90 Māori sentences covering every sound in the language (including rare sounds found mostly in proper nouns), and 100 bilingual code-switching sentences drawn from an archival transcript of a meeting where a male speaker discusses Māori customs in both languages. A benchmarking report places the target sentence next to audio from the current and the proposed model, and specialists judge vowel and consonant pronunciation, pitch, prosody, intonation, rhythm, clarity and naturalness (§3.0.5).

## Key Results

No quantitative evaluation is reported: there are no MOS, WER, intelligibility or listening-test scores, and no comparison with any other system. Voice quality is judged qualitatively by the organisation's own language specialists, which the authors acknowledge is subjective (§4). The reported outcomes are qualitative. Early models produced connected speech with a robotic, segmented quality, while later models more closely resemble native fluency. Proper nouns remain a failure mode, because no dataset can cover the large number of Māori proper nouns, and numbers and acronyms needed extra recordings (§3.0.5). The conclusion states that the voice "outperforms any other current alternative"; this is the authors' assertion, and no comparison supporting it is shown in the paper (§5).

## Novelty Assessment

The paper's contribution is a documented, community-governed data process for a low-resource Indigenous language: consent-based voice and text sourcing, specialist correction of orthography, iterative gap-filling recordings driven by observed failure modes, and benchmarks designed around the sound inventory and code-switching of the language. No new modelling is presented; training follows the authors' earlier work. The claim that careful curation of less data beats larger, poorly curated data is argued rather than tested, since no ablation or comparison is reported.

## Field Significance

low — The paper documents a replicable, Indigenous-led workflow for collecting, curating and checking TTS data and for building a sound-coverage benchmark and a code-switching benchmark for te reo Māori. It is useful as a process template for other endangered or minority languages, but it offers no measured evidence on how well the resulting voice performs or on whether its data choices matter.

## Claims

- **supports:** For low-resource Indigenous-language TTS, specialist review of training text and recordings is a substantial, ongoing part of the data pipeline, because automatic text conversion introduces orthographic and segmentation errors.
  > *Evidence:* Every automatically split sentence is hand-edited by language specialists to fix words split by typewriter formatting, decimal points read as full stops, missing or misplaced macrons and unverified proper nouns; each recording is then reviewed and approved, re-recorded, fixed or its text amended. *(§3.0.1, §3.0.3)*
- **supports:** Evaluation sets for low-resource-language TTS can be designed around the language's full sound inventory and its real code-switching patterns, rather than taken from general benchmarks.
  > *Evidence:* The team built a 90-sentence Māori benchmark covering every sound in the language, including rare sounds found mostly in proper nouns, and a 100-sentence Māori/English code-switching benchmark from an archival transcript, reviewed for vowel and consonant pronunciation, pitch, prosody, intonation, rhythm, clarity and naturalness. *(§3.0.5)*
- **complicates:** Proper nouns remain a persistent failure mode for low-resource-language TTS, since no curated recording set can cover the language's proper-noun inventory.
  > *Evidence:* Specialists found the model struggled with Māori proper nouns, and numbers and acronyms also needed targeted additional recordings. *(§3.0.2, §3.0.5)*
- **complicates:** Quality claims for low-resource-language TTS that rest only on in-house expert listening, with no scored test or system comparison, cannot be checked independently.
  > *Evidence:* Quality is judged only through qualitative specialist review of current versus proposed model outputs; the authors call their "high-quality" assertion subjective and say a sentence-level scoring scheme is still to be defined, yet the conclusion states the voice outperforms all alternatives without a reported comparison. *(§4, §5)*

## Limitations and Open Questions

> [!warning] No quantitative evaluation or comparison
> The paper reports no objective or scored subjective results and no baseline comparison, so its central claims (high quality, outperforming alternatives, less but better data being sufficient) cannot be checked from the paper itself.

- Model training, architecture and size are not described here; they are deferred to the authors' earlier work [12].
- The recordings and benchmarks are in-house and the paper does not say whether they will be released.
- The authors list data scarcity, the lack of a closely related training language (Spanish was used as a base), and the cost and time of curation, recording and evaluation as limitations, and note that relying on in-house specialists may be hard for others to replicate (§4).
- The current voices carry no emotional nuance, by design, pending work on Māori emotion recognition (§4).
- The voice talents were instructed to use a general Māori accent rather than their regional accent; regional voices are left for future work (§4).
- Open questions the authors raise: who should assess the voice, how community and public feedback should be gathered, and what criteria a per-sentence scoring scheme should use (§4).

## Wiki Connections

- [[fine-tuning|Fine-Tuning]] — The voice is built by fine-tuning a model trained on Spanish data with recordings from Māori voice talent (training described in the authors' earlier work); this paper documents the data curation, recording and quality assurance behind that fine-tuning, without quantitative evaluation.
- [[2025.computel-main.6|Evaluating Indigenous Language Speech Synthesis for Education]] — related corpus page on evaluating TTS for Indigenous languages; not cited by this paper, which assesses its own voice only through qualitative specialist review.
