---
id: "interspeech-2026-pine26_interspeech"
title: "Two Lessons Learned from the SGILE project: Efficient Building and Evaluation of TTS Voices"
authors: ["Aidan Pine", "Korin Richmond"]
organization: "National Research Council Canada / University of Edinburgh"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-14"
task: [TTS, evaluation]
architecture: []
conditioning: []
training: []
model_size: "not reported"
codec_used: "not reported"
datasets_train: ["not reported"]
datasets_eval: ["not reported"]
metrics: []
code_available: true
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/pine26_interspeech.html"
related_concepts: [subjective-evaluation]
related_papers: ["interspeech-2026-0446"]
field_significance:
  level: "low"
  type: [engineering-integration]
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
> **Aidan Pine et al.** (National Research Council Canada / University of Edinburgh) · [→ Paper](https://www.isca-archive.org/interspeech_2026/pine26_interspeech.html) · Demo: ? · Code: ✓
>
> A two-page Show & Tell that packages two outcomes of the SGILE (Speech Generation for Indigenous Language Education) project, the open-source EveryVoice TTS toolkit for low-resource voices and Best-Worst Scaling (BWS) listening tests, into one interactive web app where visitors rate EveryVoice samples blind and then see their own and other users' preferences.

## Problem

Over 99% of the world's roughly 7,100 languages are under-resourced for speech technology, with little text and speech data available. Recent progress in neural TTS depends on large models and abundant data, so it does not transfer easily to these languages. Under-resourced settings also limit evaluation, because few listeners are available, which makes the usual MOS test costly relative to the information it yields. The SGILE project (2022 to 2026) set out to build TTS for teaching Indigenous languages under these constraints. This demo aims to show the speech community what it learned about building voices efficiently and evaluating them efficiently.

## Method

The paper describes a demonstration, not a new model. It brings together two existing SGILE contributions.

**EveryVoice TTS toolkit.** EveryVoice is an open-source toolkit (released on GitHub) designed to build voices with modest compute and data. It includes a wizard that lets non-expert users create a voice for their own language. The paper does not describe the toolkit's model architecture, training objective, or model size; those details are in the project's earlier publications.

**Efficient listening-test design.** SGILE compared evaluation paradigms beyond MOS, including community workshops and the forced-choice formats AB and Best-Worst Scaling (BWS). The paper cites the companion studies for the finding that these formats can be more efficient and robust than MOS. It does not reproduce that evidence.

**The web app.** The demo is set up as an informal listening test rather than a static sample page. Users pick a language. Each BWS panel plays four audio stimuli, and the user marks the best one and the worst one. The paper's efficiency argument: those two judgements on four samples give five pairwise ratings, while an AB test would need 10 sample listens and 5 selections for the same number of ratings. The samples come from EveryVoice voices trained on different amounts of speech data, in several languages, so visitors can hear how quality changes with data size. After rating, a results screen shows which voices the user heard and how they ranked them, next to summary ratings from all users across all languages in the demo. Users can also try AB and BWS questions to compare the two formats themselves. At the demo session, the web app runs on devices with headphones and can also be opened on visitors' own devices through a QR code.

## Key Results

The paper reports no quantitative results. It is a Show & Tell description and contains no tables, metrics, or listener statistics. Its only quantitative statement is a counting argument about the BWS design: one four-stimulus best/worst judgement gives five pairwise ratings, while AB needs 10 sample listens and 5 selections for the same number (§3). The authors say that the demo voice samples show good voices can often be trained from scratch with only a few hours of speech (§2). The paper does not quantify this, and it does not list the data amounts or languages behind the samples. The claims that BWS and AB are more efficient and robust than MOS come from companion work cited by the paper (Wells et al., Interspeech 2024; Valentini-Botinhao et al., submitted to Computer Speech & Language; and [[interspeech-2026-0446|Active Sampling for Pairwise Comparisons]]), not from this paper.

## Novelty Assessment

The new element is the format: a public listening test with gamified feedback that doubles as an outreach demo for both the toolkit and the BWS paradigm. EveryVoice, the BWS method, and the evidence for BWS efficiency all come from earlier SGILE work. Showing a visitor's own ratings next to the crowd's, across languages, is a small engineering and outreach contribution. It is not a methodological advance.

## Field Significance

low — The paper is mainly an outreach and infrastructure artefact. It makes low-resource TTS tooling and the BWS listening-test paradigm easy for conference visitors to try, which can encourage forced-choice evaluation where listeners are scarce. It adds no new evidence about either voice-building efficiency or evaluation efficiency.

## Claims

- **supports:** Best-Worst Scaling over small sets of stimuli gets more pairwise preference information per listening effort than one-pair-at-a-time AB testing, which matters most when few listeners are available.
  > *Evidence:* In the demo's BWS panels, choosing the best and worst of four stimuli gives five pairwise ratings. The same five ratings would take 10 sample listens and 5 selections in an equivalent AB setup. The robustness claims are attributed to the companion studies [2, 5, 6]. *(§3; §1)*
- **supports:** Neural TTS voices for under-resourced languages can be trained from scratch on a few hours of speech with a toolkit designed for modest compute and data, which challenges the assumption that tens to thousands of hours are required.
  > *Evidence:* The demo plays EveryVoice voices trained on different amounts of data across several languages. The authors say these samples show good voices are often possible with only a few hours of speech. The paper reports this qualitatively, with no metrics or data amounts. *(§2; §1)*
- **complicates:** In under-resourced language settings, the number of available listeners limits system evaluation as well as data, so standard MOS testing becomes a costly default.
  > *Evidence:* The paper names listener effort as typically highly constrained in under-resourced settings. It says SGILE therefore looked beyond MOS, to community workshops and to the forced-choice AB and BWS formats. *(§1)*

## Limitations and Open Questions

> [!warning] No quantitative evidence
> As a two-page Show & Tell, the paper reports no metrics, listener counts, or data amounts. Its claims about voice quality from a few hours of data, and about BWS efficiency and robustness, depend on cited companion work or on qualitative demo samples.

- The paper does not name the languages, the training data amounts per voice, or the EveryVoice model configuration used for the demo voices.
- Ratings collected through the web app come from conference visitors in an informal setting, and the paper presents them as a demonstration rather than as evaluation data.
- The five-pairs-from-four-stimuli argument counts ratings. It does not account for how much more effort a four-way judgement takes per panel than a single AB choice.
- The follow-on "Own Your Voice" project, which deploys EveryVoice in cloud environments that preserve data ownership, is described as ongoing, with no results.

## Wiki Connections

- [[subjective-evaluation|Subjective Evaluation]] — Demonstrates Best-Worst Scaling as a listening-test design that needs less listener effort than MOS or AB testing, built into an interactive web app.
- [[interspeech-2026-0446|Active Sampling for Pairwise Comparisons]] — A companion SGILE study on making pairwise-comparison evaluation of speech synthesis efficient, cited as evidence behind the demo's evaluation design.
