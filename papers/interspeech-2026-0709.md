---
id: "interspeech-2026-0709"
title: "No-Shot Text-to-Speech: Limitations of Zero-Shot TTS and its Evaluation Methods in Representing Queer and Transgender Voices"
authors: ["Juliana Francis", "Robin Netzorg", "Joakim Gustafson", "Éva Székely"]
organization: "KTH Royal Institute of Technology / University of California, Berkeley"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
preprint_date: "2026-11-16"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS, evaluation]
architecture: []
conditioning: [zero-shot, prompt-conditioned]
training: []
model_size: "not applicable (evaluates six existing systems)"
codec_used: "not applicable (evaluates six existing systems)"
datasets_train: ["not applicable (no model trained)"]
datasets_eval: ["MAGES (14 gender-expansive speakers)", "GLOBE (14 US English speakers)", "Harvard sentences"]
metrics:
  - name: MUSHRA
    value: 74.70
    system: F5-TTS (human similarity, 0-100)
    testset: MAGES (GE)
  - name: MUSHRA
    value: 67.80
    system: F5-TTS (human similarity, 0-100)
    testset: GLOBE (N-GE)
  - name: MUSHRA
    value: 72.13
    system: E2 TTS (human similarity, 0-100)
    testset: MAGES (GE)
  - name: MUSHRA
    value: 65.19
    system: E2 TTS (human similarity, 0-100)
    testset: GLOBE (N-GE)
  - name: MUSHRA
    value: 62.57
    system: CosyVoice 2 (human similarity, 0-100)
    testset: MAGES (GE)
  - name: MUSHRA
    value: 56.06
    system: CosyVoice 2 (human similarity, 0-100)
    testset: GLOBE (N-GE)
  - name: MUSHRA
    value: 46.78
    system: Zonos v0.1 (human similarity, 0-100)
    testset: MAGES (GE)
  - name: MUSHRA
    value: 50.07
    system: Zonos v0.1 (human similarity, 0-100)
    testset: GLOBE (N-GE)
  - name: MUSHRA
    value: 42.85
    system: XTTS (human similarity, 0-100)
    testset: MAGES (GE)
  - name: MUSHRA
    value: 55.01
    system: XTTS (human similarity, 0-100)
    testset: GLOBE (N-GE)
  - name: MUSHRA
    value: 39.92
    system: LinaSpeech (human similarity, 0-100)
    testset: MAGES (GE)
  - name: MUSHRA
    value: 58.90
    system: LinaSpeech (human similarity, 0-100)
    testset: GLOBE (N-GE)
  - name: SPK-SIM
    value: 0.754
    system: E2 TTS (ECAPA-TDNN)
    testset: MAGES (GE)
  - name: SPK-SIM
    value: 0.707
    system: E2 TTS (ECAPA-TDNN)
    testset: GLOBE (N-GE)
  - name: SPK-SIM
    value: 0.384
    system: LinaSpeech (ECAPA-TDNN)
    testset: MAGES (GE)
  - name: SPK-SIM
    value: 0.457
    system: LinaSpeech (ECAPA-TDNN)
    testset: GLOBE (N-GE)
  - name: UTMOS
    value: 4.192
    system: F5-TTS
    testset: MAGES (GE)
  - name: UTMOS
    value: 4.284
    system: F5-TTS
    testset: GLOBE (N-GE)
  - name: WER
    value: 0.141
    system: LinaSpeech (Whisper)
    testset: MAGES (GE)
  - name: WER
    value: 0.072
    system: LinaSpeech (Whisper)
    testset: GLOBE (N-GE)
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/francis26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2611.20822"
related_concepts: [zero-shot-tts, subjective-evaluation, evaluation-metrics]
related_papers: ["2412.10117", "2406.18009", "2025.acl-long.313", "2406.04904", "1912.06670", "2005.07143", "2106.04624", "2212.04356", "2204.02152", "2407.05361"]
field_significance:
  level: "moderate"
  type: [empirical-benchmark]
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
> **Francis et al.** (KTH Royal Institute of Technology / University of California, Berkeley) · [→ Paper](https://www.isca-archive.org/interspeech_2026/francis26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2611.20822) · Demo: ? · Code: ?
>
> Tests six zero-shot TTS systems on cloning gender-expansive (GE) versus non-gender-expansive (N-GE) voices with a human similarity test and automatic metrics. It finds that the direction of the group gap depends on the system, and that speaker-similarity models and automatic MOS predictors often disagree with listeners and with each other about which group is served better.

## Problem

Zero-shot TTS clones unseen voices from a few seconds of reference audio, so its fidelity depends on how well the training data covers the space of voices. Voices of transgender, queer and other gender-expansive speakers are close to absent from common corpora (the paper notes near-zero transgender participation reported for Common Voice), and earlier work found that TTS can erase perceived queer characteristics of a voice. The paper asks two questions. First, do human listeners judge zero-shot clones of GE voices as less faithful than clones of N-GE voices? Second, do the automatic tools used to evaluate TTS (speaker-embedding similarity, automatic MOS predictors, ASR WER) reproduce the human judgment or carry their own group-dependent biases?

## Method

The study trains no model. It evaluates six existing zero-shot TTS systems: CosyVoice 2, E2 TTS, F5-TTS and XTTS (chosen as systems trained on large multilingual data), Zonos v0.1 (an open-weight industry model from GitHub) and LinaSpeech (a smaller zero-shot model) *(§2.1)*.

Voices come from two corpora. The GE group is 14 speakers from the Mid-Atlantic Gender Expansive Speech (MAGES) corpus, labelled by self-identification. The N-GE group is 14 speakers from GLOBE, restricted to accents labelled "United States English" and split evenly between "male" and "female" labels. The authors note that GLOBE assigned gender with a classifier for speakers who gave no gender information, so some of these labels are not self-reported. For each speaker, utterances were concatenated into a reference of about 10 s. Each system then synthesized 15 Harvard sentences per speaker. All audio was normalized to 16 kHz and -20 dB *(§2.1)*.

The human evaluation used a MUSHRA-like similarity test with 16 participants. For each trial, a participant heard a 3-4 s clip of the target speaker and rated one sample from each of the six systems for similarity on a 0-100 scale. The test covered 8 speakers (4 per group) with 3 trials each, giving 24 trials and 144 ratings per participant *(§2.2)*.

Three families of automatic metrics were computed on all samples *(§2.3)*:

- **Speaker similarity:** cosine similarity between reference and synthesized embeddings from ECAPA-TDNN, TitaNet-L and ReDimNet-M.
- **Automatic MOS (AMOS):** UTMOS and a fine-tuned wav2vec 2.0 MOS predictor following Cooper et al. (2022).
- **WER:** Whisper transcripts scored against the input sentences.

The intraclass correlation coefficient (ICC) measures how consistently the three similarity models agree, and separately how consistently the two AMOS models agree, within each group. Group differences are reported as t statistics and Cohen's d. In Tables 1, 2 and 4, a negative t or d means the GE value is higher.

## Key Results

**Human similarity (Table 1).** The direction of the gap depends on the system:

- **Rated more similar for GE voices:** F5-TTS (74.70 GE vs 67.80 N-GE, d = -.31, p < .005), E2 TTS (72.13 vs 65.19, d = -.28, p < .005) and CosyVoice 2 (62.57 vs 56.06, d = -.23, p < .05).
- **Rated less similar for GE voices:** XTTS (42.85 vs 55.01, d = .42, p < .001) and LinaSpeech (39.92 vs 58.90, d = .70, p < .001).
- **No significant difference:** Zonos (46.78 vs 50.07, t = 1.11).

The effects are larger where GE voices are worse (LinaSpeech d = .70, XTTS d = .42) than where they are better (|d| at most .31). F5-TTS has the highest human similarity in both groups, and E2 TTS is second in both.

**Speaker similarity (Table 2).** The three embedding models do not always agree on the direction of the gap:

- **LinaSpeech:** significantly lower for GE on all three models, with d = .676 (ECAPA-TDNN), 1.019 (TitaNet-L) and .922 (ReDimNet-M). It also has the lowest similarity of the six systems on every model in both groups (for example ECAPA-TDNN .384 GE, .457 N-GE).
- **E2 TTS:** significantly higher for GE on all three.
- **F5-TTS and CosyVoice 2:** significantly higher for GE on ECAPA-TDNN and ReDimNet-M, with no difference on TitaNet-L.
- **XTTS:** a significant difference only on ReDimNet-M, small and in the GE-better direction (d = -.192, p < .05). Listeners judged XTTS clearly worse for GE voices, so this metric points the opposite way.
- **Zonos:** the three models conflict. ECAPA-TDNN favours GE (.644 vs .624, p < .005), TitaNet-L favours N-GE (.680 vs .698, p < .005) and ReDimNet-M finds no significant difference.

Agreement between the similarity models (ICC) is higher for GE than N-GE for every system except XTTS (.282 GE vs .397 N-GE).

**Automatic MOS (Table 3).** The two AMOS models disagree with each other:

- **UTMOS** predicts significantly higher scores for N-GE voices for all six systems, with d from .251 to .398 (for example F5-TTS 4.192 GE vs 4.284 N-GE).
- **The fine-tuned wav2vec 2.0 predictor** finds significant differences only for CosyVoice 2 (4.691 vs 4.586, p < .001) and LinaSpeech (4.484 vs 4.415, p < .05), and both are in the GE-better direction.

ICC between the two AMOS models is higher for GE than N-GE for all six systems, but stays low for F5-TTS (.237/.125) and CosyVoice 2 (.261/.244).

**WER (Table 4).** Only LinaSpeech shows a significant WER gap: .141 for GE vs .072 for N-GE (t = -3.600, p < .001). The text reports F5-TTS as near-significant at p = .051, with higher WER for GE (.038 vs .022). E2 TTS is printed as t = -2.167 (.040 vs .021) with no significance marker.

The comparisons hold the synthesis setup fixed across systems (same references, sentences and normalization). However, the two groups come from different corpora, which limits what can be attributed to speaker group (see Limitations).

## Novelty Assessment

The contribution is an empirical audit, not a method. The paper does three things that are new. It tests zero-shot TTS cloning fidelity on self-identified gender-expansive speakers. It pairs a human similarity test with three speaker-embedding models and two MOS predictors on the same samples. And it uses that pairing to show that the automatic tools can reverse or erase the gap that listeners hear. The individual tools and systems are all existing ones.

The authors offer an explanation for the system differences: XTTS and LinaSpeech, the two systems that did worse for GE voices, were trained on read speech, while F5-TTS and E2 TTS were trained on Emilia's in-the-wild spontaneous speech. This is their hypothesis. The paper does not test it, and no training-data information is given for the other two systems. The section on data scarcity and the risks of building large queer speech datasets (consent, privacy, "Nothing about us without us") is a position, not an experimental result.

## Field Significance

moderate — The paper provides a human-grounded check showing that group-level fairness conclusions about zero-shot TTS depend on the system being tested and, more sharply, on the automatic metric chosen. The same system can look better, worse or unchanged for gender-expansive voices depending on the speaker-embedding model, and UTMOS shows an N-GE preference for every system that listeners did not show. Its scale is small (14 speakers per group, 4 per group in the listening test, 16 listeners), and the group contrast is confounded with corpus. That makes it a cautionary data point about evaluation pipelines more than a definitive measure of bias.

## Claims

- **complicates:** Performance gaps in zero-shot voice cloning for underrepresented speaker groups are not a uniform degradation; their direction and size depend on the system.
  > *Evidence:* Listeners rated clones of gender-expansive voices significantly more similar than non-gender-expansive ones for F5-TTS, E2 TTS and CosyVoice 2, and significantly less similar for XTTS and LinaSpeech. Effects were larger in the GE-worse direction (d = .70 and .42 vs at most .31). *(§3.1, Table 1)*
- **complicates:** Speaker-embedding similarity models can disagree with each other, and with listeners, on the direction of a speaker-group gap in cloning fidelity.
  > *Evidence:* For Zonos, ECAPA-TDNN favoured GE voices, TitaNet-L favoured N-GE voices and ReDimNet-M found no difference. For XTTS, listeners rated GE clones clearly worse, while ReDimNet-M showed a small GE advantage and the other two models showed no difference. *(§3.2, Table 2; §3.1, Table 1)*
- **complicates:** Automatic MOS predictors can carry group-level score offsets that do not match human judgments and differ between predictors.
  > *Evidence:* UTMOS predicted significantly higher scores for N-GE voices for all six systems. The fine-tuned wav2vec 2.0 predictor found differences only for CosyVoice 2 and LinaSpeech, in the GE-better direction. Listeners favoured GE voices for three systems. *(§3.3, Table 3; §4)*
- **refines:** Speaker-group disparities in zero-shot TTS appear mainly in perceived speaker similarity, not in ASR-measured intelligibility.
  > *Evidence:* Five of six systems show significant human-similarity gaps, but only LinaSpeech shows a significant WER gap (.141 GE vs .072 N-GE). F5-TTS is reported as near-significant at p = .051. *(§3.4, Table 4; Table 1)*

## Limitations and Open Questions

> [!warning] Group contrast confounded with corpus
> GE voices come only from MAGES and N-GE voices only from GLOBE, so recording conditions, speaking material and corpus-level differences cannot be separated from speaker group. The paper attributes the differences to speaker group and to the systems' training data. Part of the N-GE group's gender labels are also classifier-assigned, not self-reported.

- **Small samples.** Each group has 14 speakers, and the listening test uses only 4 per group with 16 participants. The paper explains this by the scarcity of datasets with self-identified GE speakers (one suitable corpus was found).
- **Similarity is the only human measure.** The listening test rates speaker similarity only. Naturalness and intelligibility are judged only by automatic tools, so whether the UTMOS gap reflects a real perceived quality difference is not tested.
- **Untested explanations.** The read-speech versus spontaneous-speech explanation for system differences is not tested. The suggestion that higher automatic-metric agreement for GE voices reflects queer characteristics being "removed" (making those speakers cluster together) is left to future work.
- **Missing reporting details.** No code, listening-test materials or synthesized samples are mentioned. The number of samples behind each t test is not stated in the tables.
- **Open question:** whether a larger, consent-based GE corpus recorded under matched conditions would reproduce the direction of these gaps. The authors argue such a corpus must be built with the communities involved because of misuse and privacy risks.

## Wiki Connections

- [[zero-shot-tts|Zero-Shot TTS]] — Audits prompt-based voice cloning of unseen speakers across gender-expansive and non-gender-expansive groups, finding system-dependent gaps in perceived similarity.
- [[subjective-evaluation|Subjective Evaluation]] — Uses a 16-listener MUSHRA-like speaker-similarity test as the reference against which automatic metrics are judged.
- [[evaluation-metrics|Evaluation Metrics]] — Shows that speaker-embedding similarity and automatic MOS predictors disagree with listeners and with each other on speaker-group gaps; no new metric is proposed.
- [[2025.acl-long.313|F5-TTS]] — One of the six evaluated systems: highest human similarity in both groups, rated significantly more similar for GE voices.
- [[2406.18009|E2 TTS]] — Evaluated system that is better for GE voices on human ratings and on all three speaker-embedding models.
- [[2412.10117|CosyVoice 2]] — Evaluated system rated more similar for GE voices; the wav2vec 2.0 MOS predictor also favours its GE outputs.
- [[2406.04904|XTTS]] — Evaluated system that listeners rate clearly worse for GE voices, a gap the speaker-embedding models mostly miss.
- [[2204.02152|UTMOS]] — Automatic MOS predictor used for evaluation, which scores N-GE voices higher for all six systems.
- [[2005.07143|ECAPA-TDNN]] — One of three speaker-embedding models used for similarity; it gives the opposite direction from TitaNet-L for Zonos.
- [[2212.04356|Whisper]] — ASR system used to compute WER on all synthesized samples.
- [[2407.05361|Emilia]] — In-the-wild training corpus of F5-TTS and E2 TTS, which the authors suggest as a reason for their better handling of GE voices.
