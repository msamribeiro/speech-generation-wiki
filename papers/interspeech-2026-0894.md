---
id: "interspeech-2026-0894"
title: "Listenability of Synthetic Speech: On the Effect of Linguistic Registers in Text-to-Speech Input"
authors: ["Maja Jønck Hjuler", "Tuyet Katie Nhi Tran", "Laurianne Sitbon"]
organization: "Queensland University of Technology / University Grenoble Alpes"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS, evaluation]
architecture: []
conditioning: []
training: []
model_size: "not reported"
codec_used: "none"
datasets_train: ["not applicable (no model trained)"]
datasets_eval: ["Australian Radio Talkback (ART) Corpus", "Simple English Wikipedia", "English Wikipedia", "gpt-4o-mini generated text"]
metrics:
  - name: AIME (invested mental effort, lower is better)
    value: 62.9
    system: Google TTS, ART transcripts
    testset: 16-stimulus listening test (N=47)
  - name: AIME (invested mental effort, lower is better)
    value: 28.9
    system: Google TTS, Simple English Wikipedia
    testset: 16-stimulus listening test (N=47)
  - name: AIME (invested mental effort, lower is better)
    value: 28.7
    system: Google TTS, English Wikipedia
    testset: 16-stimulus listening test (N=47)
  - name: AIME (invested mental effort, lower is better)
    value: 25.2
    system: Google TTS, gpt-4o-mini text
    testset: 16-stimulus listening test (N=47)
  - name: NASA-TLX (5-item, lower is better)
    value: 46.8
    system: Google TTS, ART transcripts
    testset: 16-stimulus listening test (N=47)
  - name: NASA-TLX (5-item, lower is better)
    value: 16.7
    system: Google TTS, Simple English Wikipedia
    testset: 16-stimulus listening test (N=47)
  - name: NASA-TLX (5-item, lower is better)
    value: 17.8
    system: Google TTS, English Wikipedia
    testset: 16-stimulus listening test (N=47)
  - name: NASA-TLX (5-item, lower is better)
    value: 14.8
    system: Google TTS, gpt-4o-mini text
    testset: 16-stimulus listening test (N=47)
  - name: Cued recall (higher is better)
    value: 78.7
    system: Google TTS, ART transcripts
    testset: 16-stimulus listening test (N=47)
  - name: Cued recall (higher is better)
    value: 82.3
    system: Google TTS, Simple English Wikipedia
    testset: 16-stimulus listening test (N=47)
  - name: Cued recall (higher is better)
    value: 94.3
    system: Google TTS, English Wikipedia
    testset: 16-stimulus listening test (N=47)
  - name: Cued recall (higher is better)
    value: 88.7
    system: Google TTS, gpt-4o-mini text
    testset: 16-stimulus listening test (N=47)
code_available: true
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/hjuler26_interspeech.html"
url_preprint: "https://arxiv.org/abs/2611.40840"
related_concepts: [subjective-evaluation]
related_papers: ["2406.04904"]
field_significance:
  level: "low"
  type: [empirical-benchmark]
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
> **Maja Jønck Hjuler et al.** (Queensland University of Technology / University Grenoble Alpes) · [→ Paper](https://www.isca-archive.org/interspeech_2026/hjuler26_interspeech.html) · [→ Preprint](https://arxiv.org/abs/2611.40840) · Demo: ? · Code: ✓
>
> A 47-listener within-subjects study finds that synthesizing talkback-radio transcripts demands more than twice the listening effort of synthesizing written text, while LLM-generated text is statistically indistinguishable from Wikipedia text in effort and recall.

## Problem

TTS evaluation usually measures naturalness (MOS) or intelligibility (WER), which capture surface-level perceptual quality but not how easily a listener processes and retains the content. Conversational TTS pipelines are increasingly fed by an upstream LLM, which assumes that LLM output is suitable for listening. Prior work on cognitive load of synthetic speech compared synthesizers (output quality), and work on "speech-worthy" LLM output relied on text-side readability metrics, although readability and listenability are distinct. Nobody had linked the linguistic register of the TTS input text, characterized with Biber's Multi-Dimensional Analysis (MDA), to listener effort and comprehension.

## Method

The study is a perceptual experiment, not a new TTS system. Four stimulus types occupy different positions on Biber's register continuum:

- **ART:** transcribed multi-party talkback radio (host and callers) from the Australian Radio Talkback Corpus.
- **WSiE:** Simple English Wikipedia text.
- **WStE:** standard English Wikipedia text (the conclusion names it Wikipedia Standard English; the §3.3 stimulus list in the proceedings PDF only spells out ART, WSiE and GPT).
- **GPT:** gpt-4o-mini responses to the prompt "This is a conversation between people. Be as listenable as possible. What is {topic}", with minimal prompt engineering.

Four topics (University, Hubble Ultra-Deep Field, Mandarin Trees, Cramp) were fixed by randomly selecting four ART samples; Wikipedia and GPT samples were then collected on the same topics, giving 16 stimuli. All were synthesized with Google's free-tier TTS API (the footnote points to the Gemini API speech-generation documentation) using one Australian male voice, with additional Australian female and male voices for the multiple speakers in ART. Pauses were inserted manually in places, mainly in ART, because the synthesizer handled run-on sentences poorly.

The text side was characterized with word count, sentence length, Flesch Reading Ease (FRE), Flesch-Kincaid Grade Level (FKGL) and spaCy dependency depth (Table 2), and with the Multidimensional Analysis Tagger (MAT), which scores six functional dimensions from 67 linguistic features and assigns the closest Biber text type by Euclidean distance to cluster centroids (Table 3, Figure 1).

The listening test ran online in Qualtrics with 47 participants (aged 18 to 50; 63.8% English first language), each hearing all 16 stimuli in randomized type and topic order. After each stimulus they answered a 3-item Amount of Invested Mental Effort (AIME) questionnaire and a 5-item NASA Task Load Index (the physical-demand item removed), both on 1 to 100 sliders, plus three multiple-choice cued recall questions. Each measure was analysed with a one-way repeated-measures ANOVA over stimulus type, Greenhouse-Geisser correction for sphericity violations and Bonferroni-corrected post hoc comparisons.

## Key Results

**Text characteristics (Table 2, Table 3, Figure 1).** WSiE was the most readable written source (FRE 46.7, FKGL 10.0, sentence length 13.1, dependency depth 4.4), WStE the least (FRE 27.2, FKGL 14.4), and GPT fell between (FRE 40.1, FKGL 11.9). ART transcripts had much longer sentences (40.7 words) and no FRE/FKGL (not applicable to transcripts). MAT placed ART highest on Dimension 1 (involved vs. informational; closest types Informational interaction and Involved persuasion) and WStE at the informational extreme (Learned and Scientific exposition); GPT and WSiE overlapped on most dimensions (General narrative exposition).

**Listening effort and recall (Table 4).**

| Measure | ART | WSiE | WStE | GPT | F (GG) |
|---|---|---|---|---|---|
| AIME (lower is better) | 62.9 (25.3) | 28.9 (23.6) | 28.7 (19.9) | 25.2 (17.2) | 43.7, p < 0.001 |
| NASA-TLX (lower is better) | 46.8 (24.0) | 16.7 (16.5) | 17.8 (16.0) | 14.8 (14.3) | 58.6, p < 0.001 |
| Cued recall (higher is better) | 78.7 (30.7) | 82.3 (25.9) | 94.3 (12.7) | 88.7 (21.2) | 3.7, p = 0.019 |

ART produced the highest effort on both instruments and differed significantly from every written source. GPT had the numerically lowest effort on both, but it was not significantly different from WSiE or WStE. For recall, ART was lowest and WStE numerically highest; the only significant pairwise difference was WStE above ART. No significant differences were found among WSiE, WStE and GPT on any measure. AIME and NASA-TLX produced the same pattern, which the authors take as support for their concurrent validity as listening-effort measures.

The comparison is between text sources rendered by one synthesizer and voice, so it says nothing about how TTS systems differ; the content of each condition also differs (see Limitations).

## Novelty Assessment

The contribution is the framing: treating the linguistic register of the TTS input text as an experimental variable for listenability, measured with effort questionnaires and recall rather than MOS or WER, and characterizing the stimuli with Biber's MDA. Every instrument (AIME, NASA-TLX, MAT, readability formulas) and the synthesizer are existing tools, and the scale is small (16 stimuli, 47 listeners). The authors describe it as a preliminary study.

## Field Significance

low — Provides early perceptual evidence that the text fed to a TTS system, not only the synthesizer, shapes listening effort and retention: synthesized spontaneous-speech transcripts were the hardest to process, and minimally prompted LLM text was as listenable as encyclopedia text. It also shows that readability gradients among written texts did not produce measurable listenability differences, which questions the use of text-side readability as a proxy for how speech-ready LLM output is.

## Claims

- **supports:** Synthesizing transcripts of spontaneous multi-party conversation imposes substantially higher listening effort and lower retention than synthesizing written text on the same topics.
  > *Evidence:* Talkback-radio transcripts rendered by the same TTS voice scored AIME 62.9 and NASA-TLX 46.8 against 25.2 to 28.9 and 14.8 to 17.8 for the written sources (all significantly different, p < 0.001), and lowest cued recall (78.7, significantly below Wikipedia Standard English at 94.3). *(§4.3, Table 4)*
- **supports:** Text generated by an LLM with minimal prompting can be as listenable as curated written text when delivered through TTS.
  > *Evidence:* gpt-4o-mini responses were statistically indistinguishable from both Simple and Standard English Wikipedia text on AIME, NASA-TLX and cued recall in a 47-listener within-subjects test. *(§4.3, §5, Table 4)*
- **complicates:** Text-side readability differences do not necessarily translate into listening-effort differences once text is synthesized, so readability metrics are a weak proxy for listenability.
  > *Evidence:* Written sources spanned a readability gradient (FRE 46.7 for Simple English Wikipedia, 40.1 for GPT, 27.2 for Standard English Wikipedia) yet showed no significant differences in effort or recall. *(§4.1, §5, Table 2, Table 4)*
- **refines:** Listening effort and content retention for synthetic speech can dissociate, so effort ratings alone do not characterize listenability.
  > *Evidence:* Standard English Wikipedia text imposed effort comparable to the simpler written sources but gave the highest and least variable recall (94.3, SD 12.7), whereas the conversational transcripts combined the highest effort with the lowest recall. *(§5, Table 4)*
- **supports:** Different subjective workload instruments can converge when measuring listening effort for synthetic speech.
  > *Evidence:* AIME and the 5-item NASA-TLX independently produced the same ordering and the same significance groupings across the four stimulus types. *(§5, Table 4)*

## Limitations and Open Questions

> [!warning] Register is confounded with content
> The four conditions share topics but not semantic content: each source conveys different information, so content may covary with register. The authors name this the most fundamental limitation and suggest rewriting the ART content into written registers to isolate the register effect.

- Small stimulus set (four topics per register) and a one-way ANOVA that does not model topic as a factor, so register effects cannot be separated from topic difficulty.
- A single commercial TTS voice (plus extra voices for multi-speaker ART), so the results may not hold for other synthesizers; ART stimuli also received more manual pause editing and used multiple voices, which differs from the single-voice written conditions.
- Uncontrolled online listening conditions and no control for listeners' prior topic knowledge.
- The ART samples are roughly two to three times longer than the written samples (154.8 vs. 54.8 to 74.5 words), a length difference the analysis does not separate from register.
- Open question: how to shape the linguistic properties of text (for example LLM output) specifically for spoken delivery.

## Wiki Connections

- [[subjective-evaluation|Subjective Evaluation]] — Uses human listeners to measure invested mental effort, task load and cued recall for synthetic speech, an evaluation axis beyond naturalness MOS and intelligibility.
