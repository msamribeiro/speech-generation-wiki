---
id: "interspeech-2026-0390"
title: "The Interspeech 2026 Challenge on Transfer of Pragmatic Intent in Speech-to-Speech Translation"
authors: ["Nigel G. Ward", "Marcel de Korte", "Javier Vazquez", "Montserrat G. Molina", "Vanessa Bolado", "Carol Figueroa", "Eliya Nachmani", "John E. Ortega", "Satoshi Nakamura"]
organization: "University of Texas at El Paso / Ben Gurion University / Northeastern University / The Chinese University of Hong Kong, Shenzhen"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [SCA, evaluation]
architecture: []
conditioning: []
training: []
model_size: "not applicable (challenge overview)"
codec_used: "none"
datasets_train: ["Dialogs Reenacted Across Languages (LDC2024S08; 2,893 matched English-Spanish utterance pairs offered to teams and used by the feature-mapping baseline)"]
datasets_eval: ["TOPI test set (re-enacted utterances from 10 unscripted English-Spanish bilingual conversations; 240 En→Es, 199 Es→En)"]
metrics:
  - name: "Pragmatic-fidelity rating (human, 1-5)"
    value: 4.59
    system: "human re-enactment"
    testset: "TOPI Es→En, audio condition, 59 sets x 4 judges (Table 1)"
  - name: "Pragmatic-fidelity rating (human, 1-5)"
    value: 3.46
    system: "CUHK-SZ cascade (Whisper + Qwen2.5-72B-Instruct + OpenAudio-S1-mini)"
    testset: "TOPI Es→En, audio condition, 59 sets x 4 judges (Table 1)"
  - name: "Pragmatic-fidelity rating (human, 1-5)"
    value: 2.98
    system: "Seamless (organiser-added comparison)"
    testset: "TOPI Es→En, audio condition, 59 sets x 4 judges (Table 1)"
  - name: "Segura pragmatic similarity"
    value: 0.727
    system: "CUHK-SZ cascade"
    testset: "TOPI Es→En, audio condition (Table 2)"
  - name: "Segura pragmatic similarity"
    value: 0.7175
    system: "Seamless"
    testset: "TOPI Es→En, audio condition (Table 2)"
  - name: "Segura pragmatic similarity"
    value: 0.8601
    system: "MUC feature mapper (transformer + Marco loss)"
    testset: "TOPI En→Es, feature-mapping condition (Table 3)"
  - name: "Segura pragmatic similarity"
    value: 0.8574
    system: "baseline MLP feature mapper"
    testset: "TOPI En→Es, feature-mapping condition (Table 3)"
  - name: "Segura pragmatic similarity"
    value: 0.8288
    system: "BLCU retrieval feature mapper"
    testset: "TOPI En→Es, feature-mapping condition (Table 3)"
  - name: "Segura pragmatic similarity"
    value: 0.6259
    system: "PAPTAN"
    testset: "TOPI En→Es, feature-mapping condition (Table 3)"
  - name: "Segura pragmatic similarity"
    value: 0.8054
    system: "baseline MLP feature mapper"
    testset: "TOPI Es→En, feature-mapping condition (Table 4)"
  - name: "Segura pragmatic similarity"
    value: 0.5613
    system: "PAPTAN"
    testset: "TOPI Es→En, feature-mapping condition (Table 4)"
  - name: "Correlation with average human rating"
    value: 0.512
    system: "Segura metric"
    testset: "TOPI Es→En, audio condition, 53 ratings (Table 5)"
  - name: "Correlation with average human rating"
    value: 0.258
    system: "Marco prosodic-distance metric"
    testset: "TOPI Es→En, audio condition, 53 ratings (Table 5)"
  - name: "Inter-annotator correlation (pairwise average)"
    value: 0.613
    system: "human judges"
    testset: "TOPI Es→En, audio condition, 53 ratings (Table 5)"
code_available: true
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/ward26_interspeech.html"
related_concepts: [speech-to-speech, subjective-evaluation, evaluation-metrics]
related_papers: ["2312.05187", "2606.03241", "2025.acl-long.817", "2604.17435", "2510.13194", "2511.20974"]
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
  commit: "d093adb"
---

> [!abstract] Interspeech · 2026 · Conference
> **Nigel G. Ward et al.** (University of Texas at El Paso / Ben Gurion University / Northeastern University / The Chinese University of Hong Kong, Shenzhen) · [→ Paper](https://www.isca-archive.org/interspeech_2026/ward26_interspeech.html) · Demo: ✓ · Code: ✓
>
> Runs the first shared task that scores speech-to-speech translation on pragmatic fidelity (whether tone, feeling and intent survive translation), and finds the only submitted audio system about 1.1 points below human re-enactments on a 5-point scale.

## Problem

Speech-to-speech translation (S2ST) evaluation has focused on semantic fidelity and output naturalness, with speaker identity, emotion, latency and emphasis added more recently. The pragmatic layer that conversation depends on (stance, intent, interpersonal goals, mostly carried by prosody) has never been evaluated systematically. The authors argue this is one reason current systems drop it. The TOPI challenge (Transfer of Pragmatic Intent) set out to measure how well current technology transfers pragmatic intent, find which pragmatic functions fail, and test the validity of pragmatics-oriented evaluation methods.

## Method

**Data.** The test set comes from 10 unscripted, unprompted conversations among 5 Spanish-English bilinguals (American English, Northern Mexican Spanish). The participants picked lively stretches and re-enacted selected utterances in the other language, repeating attempts until both agreed the re-enactment matched the original in tone and communicative intent. This yields 240 English-to-Spanish and 199 Spanish-to-English items, 0.4 to 6.0 s long (mean 2.5 s). For training, teams could use 2,893 matched English-Spanish pairs from Dialogs Reenacted Across Languages (LDC2024S08), recorded with the same protocol, studio and speaker demographic; the organisers expected teams to rely mainly on other resources.

**Conditions.** Two conditions drew entries. In C1 (S2ST), input and output are audio. In C2 (feature mapping), input and output are pragmatics-oriented feature vectors derived from HuBERT (103 features for English, 101 for Spanish), so a system maps 103 features to 101 or the reverse. The organisers released a Jupyter notebook baseline for C2: a multi-layer perceptron trained on the matched data. A third condition, mapping between 100-feature prosody descriptions, attracted no teams.

**Subjective protocol.** Four bilingual judges, all current or former students of the University of Texas at El Paso, rated "pragmatic fidelity to the original, in terms of tone, feeling, and intent" on a 1 (no similarity) to 5 (equivalent) scale. They were told to ignore speaker characteristics and semantic content differences. Each set holds one original utterance and three candidates: two system outputs and the human re-enactment, in random order, with a fixed ten-listen sequence. Each judge rated 59 sets (177 ratings). The first six sets were discussed focus-group style and could be re-rated; the rest were rated independently. A closing qualitative phase revisited the first ten sets to discuss judgment factors.

**Automatic metric.** The automatic score is the Segura pragmatic-similarity metric, from the organisers' earlier work: cosine similarity between a subset of average-pooled HuBERT features of the system output and the re-enactment, which serves as the gold reference. It was tuned on a large collection of human pragmatic-similarity judgments that used essentially the same instruction as this protocol. The metric scores both conditions but its values are not comparable across them.

**Entries.** Four university teams submitted officially. CUHK-SZ (C1, Es→En only) is a cascade: Whisper for recognition, Qwen2.5-72B-Instruct for translation, and OpenAudio-S1-mini for synthesis, with the Spanish source speech and recognized Spanish text added as extra synthesizer prompts. MUC (C2, En→Es) replaces the baseline MLP with a transformer and adds a Marco prosodic-distance term to the loss. BLCU (C2, En→Es) retrieves the 70 most similar English training utterances and predicts the similarity-weighted average of their Spanish features. PAPTAN (C2, both directions) combines ideas from Seamless and Hibiki. The organisers added Seamless to C1 as an open-source comparison point.

## Key Results

**Audio condition (Es→En only).** Human ratings (Table 1) put the human re-enactment at 4.59 (SD 0.36), CUHK-SZ at 3.46 (SD 0.63) and [[2312.05187|Seamless]] at 2.98 (SD 0.64). All pairwise differences are significant by matched-pairs t-test (p < 0.01). The system-human gap in Table 1 is 1.13 points; the abstract and conclusions round it to 1.2. CUHK-SZ leads Seamless by 0.48 points but wins only 77% of the sets, and in one set CUHK-SZ was rated above the human re-enactment. The Segura metric (Table 2) also ranks CUHK-SZ (0.727) above Seamless (0.7175), but this difference is not significant.

**Feature condition.** For En→Es (Table 3), MUC scores 0.8601 against the baseline's 0.8574, with BLCU at 0.8288 and PAPTAN at 0.6259. For Es→En (Table 4), the baseline scores 0.8054 and PAPTAN 0.5613. Only one entry beats the baseline, by 0.003, so this condition shows little progress over a simple MLP.

**Evaluation validity (Table 5, Es→En, reported over 53 ratings).** Pairwise human correlation ranges from 0.48 to 0.80, averaging 0.613. The Segura metric correlates 0.512 with the average human rating and the Marco prosodic-distance metric 0.258. The authors read this as a fairly solid human protocol and a metric usable as an initial quality estimate but not as the sole basis for evaluation.

**Qualitative analysis (informal).** On 32 sets, the authors "roughly identified" 107 expressed functions (60 distinct, 3.3 per utterance) and informally grouped them in the spirit of thematic analysis. CUHK-SZ conveyed 30 (28%) and Seamless 26 (24%). Both systems tended toward neutral, read-style speech. Questions and negative assessments transferred relatively well; lexical emphasis, storytelling style and explaining style transferred about half the time; realizations, hesitancy, amusement, grounding new referents and conversational style rarely transferred; positive assessment never did. The conversational speaking style (low-key, soft-spoken, casual) was an unanticipated source of mismatch, and both the shortest utterances (such as "ohhh") and the longest ones caused problems.

Comparisons are fair within a condition, since all systems share the same items and judges. However, the audio ranking rests on one submission and one organiser-added system in one direction.

## Novelty Assessment

The contribution is the evaluation framing and resources, not a system. Scoring S2ST on pragmatic fidelity with a dedicated human protocol and re-enacted conversational references is new relative to S2ST evaluations of meaning, naturalness, speaker, emotion or emphasis. The test data protocol and the Segura metric come from the organisers' earlier work, so the new parts are the challenge design, the human rating protocol, the system results and the metric-validity analysis. The scale is small: four judges, 59 rated sets, one submitted audio system. The authors announce release of the inputs, re-enactments, outputs of two systems and the judges' ratings, but the camera-ready prints the link as "[redacted]".

## Field Significance

Moderate. The paper introduces pragmatic fidelity as an explicit S2ST evaluation target, with a human protocol whose judges agree at about 0.61 on average and an automatic metric that tracks them at about 0.51. Its headline result, that a strong LLM-based cascade transfers well under a third of the pragmatic functions in conversational speech and stays about 1.1 points below human re-enactments, is a useful benchmark point, but it rests on a single submitted audio system in one direction.

## Claims

- **supports:** Current speech-to-speech translation systems lose much of the pragmatic intent of conversational speech, tending toward neutral read-style output.
  > *Evidence:* On Spanish-to-English conversational utterances, human pragmatic-fidelity ratings are 3.46 for an LLM-based cascade and 2.98 for Seamless versus 4.59 for human re-enactments, all differences significant (p < 0.01); in an informal analysis of 32 sets, the two systems conveyed 28% and 24% of the 107 pragmatic functions in the originals. *(§8, Table 1, §8.1)*
- **supports:** Conditioning the synthesis stage of a cascaded speech translation system on the source speech can improve perceived transfer of pragmatic intent over an end-to-end expressive translation system.
  > *Evidence:* The CUHK-SZ cascade (Whisper, Qwen2.5-72B-Instruct, OpenAudio-S1-mini with the Spanish speech and text as extra prompts) is rated 0.48 points above Seamless, but wins only 77% of sets, and the automatic metric difference (0.727 vs. 0.7175) is not significant; there is no ablation of the source-speech prompt. *(§7, §8, Tables 1-2)*
- **supports:** Human listeners can rate pragmatic fidelity of translated speech with moderate agreement under a simple comparative protocol that excludes speaker and semantic differences.
  > *Evidence:* Four bilingual judges rating original/candidate sets on a 1-5 scale reach a mean pairwise correlation of 0.613 (range 0.48 to 0.80), and qualitative discussion attributes disagreement to differing sensitivities rather than real disagreement. *(§4, §10, Table 5)*
- **complicates:** Automatic pragmatic-similarity metrics for translated speech track human judgments only partially, and prosodic-distance metrics track them poorly.
  > *Evidence:* The HuBERT-feature Segura metric correlates 0.512 with average human ratings, below human-human agreement of 0.613, and the Marco prosodic-feature distance correlates 0.258; the Segura metric also fails to separate the two audio systems significantly. *(§8, §10, Tables 2 and 5)*
- **complicates:** Pragmatic-fidelity judgments of translated speech can be driven by conversational factors that may matter little in deployed technology-mediated communication.
  > *Evidence:* Judges' ratings were influenced by discourse markers, hesitation and disfluency, signals of intent to continue, and speaking-style mismatches, which the authors note may be unused, unimportant, or redundant with visual cues in real use. *(§10)*

## Limitations and Open Questions

> [!warning]
> The audio-condition result rests on one submitted system plus Seamless, in the Spanish-to-English direction only, rated by four judges, two of whom helped create the test data and sometimes judged re-enactments of their own utterances.

- The first six sets were discussed focus-group style and judges could change their ratings, so those ratings are not independent.
- Table 5 reports agreement "over 53 ratings", while the protocol section describes 59 sets per judge; the paper does not explain the difference.
- The qualitative function counts come from an informal, rough identification and grouping by the authors, not from an annotated scheme with agreement measures.
- The Segura metric was not designed for S2ST, is not comparable between the audio and feature conditions, and was earlier found to be oversensitive to hesitancy and confidence nuances.
- The feature-mapping condition shows almost no progress over the MLP baseline (best margin 0.003), and only one team entered both directions.
- Participation was low (four academic teams, seven weeks from announcement to deadline), and the release link for data, outputs and ratings is redacted in the camera-ready.
- Which pragmatic criteria matter for real use cases remains open; the authors suggest refining criteria or data selection for future rounds.

## Wiki Connections

- [[speech-to-speech|Speech-to-Speech]] — Evaluates speech-to-speech translation systems on whether pragmatic intent transfers across English and Spanish.
- [[subjective-evaluation|Subjective Evaluation]] — Introduces a human listening protocol for pragmatic fidelity of translated speech, with inter-judge agreement and qualitative analysis.
- [[evaluation-metrics|Evaluation Metrics]] — Measures how well an existing HuBERT-based pragmatic-similarity metric and a prosodic-distance metric correlate with the new human ratings.
- [[2312.05187|Seamless]] — Included by the organisers as the open-source comparison system in the audio condition, rated below the CUHK-SZ cascade and the human re-enactments.
- [[2606.03241|Benchmarking Speech-to-Speech Translation Models]] — Cited among recent efforts to broaden S2ST evaluation, which this challenge extends to pragmatic fidelity.
- [[2510.13194|StressTransfer]] — Cited as work on emphasis transfer, the one pragmatic function that prior S2ST work has studied in depth.
- [[2604.17435|MoVE]] — Cited as work on transferring nonverbal vocalizations and expressiveness in S2ST, adjacent to the pragmatic functions scored here.
- [[2025.acl-long.817|SimulS2S-LLM]] — Cited among S2ST evaluation work covering latency, a dimension this challenge does not score.
- [[2511.20974|RosettaSpeech]] — Cited as an indirect training method for S2ST without parallel speech, the kind of resource teams were expected to use given scarce conversational parallel data.
