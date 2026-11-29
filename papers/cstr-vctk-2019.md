---
id: "cstr-vctk-2019"
title: "CSTR VCTK Corpus: English Multi-speaker Corpus for CSTR Voice Cloning Toolkit (version 0.92)"
authors: ["Junichi Yamagishi", "Christophe Veaux", "Kirsten MacDonald"]
organization: "University of Edinburgh"
venue: other
venue_type: technical-report
year: 2019
month: 11
published_date: "2019-11-13"
ingested_date: "2026-11-29"
corpus_role: dataset
ingest_tier: 2
task: [TTS]
architecture: []
conditioning: []
training: []
model_size: "not applicable (dataset)"
datasets_train: []
datasets_eval: []
metrics: []
code_available: null
demo_available: null
url: "https://doi.org/10.7488/ds/2645"
related_concepts: []
related_papers: []
field_significance:
  level: "high"
  type: [dataset-contribution]
generation:
  schema_version: 2
  date: "2026-11-29"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-lightweight-ingest-agent
  model: "claude-opus-5-5"
  commit: "570e743"
---

> [!abstract] Dataset · 2019 · Dataset Release
> **Yamagishi et al.** (University of Edinburgh) · [→ Paper](https://doi.org/10.7488/ds/2645) · Demo: ? · Code: ?
>
> Releases read English speech from 110 speakers with various accents, about 400 sentences each, recorded in a hemi-anechoic chamber and distributed at 48 kHz under a CC BY 4.0 licence.

> [!info] Citation Stub
> This paper is not a speech generation paper but is cited by the corpus. See Context in Speech Generation below for why it is relevant.

## Context in Speech Generation

The CSTR VCTK Corpus (version 0.92, released September 2019 by the Centre for Speech Technology Research, University of Edinburgh) contains speech from 110 English speakers with various accents, each reading about 400 sentences: newspaper text from the Herald Glasgow, chosen per speaker by a greedy algorithm that increases contextual and phonetic coverage, plus the rainbow passage and the speech accent archive elicitation paragraph, which are shared across all speakers. All speakers were recorded with the same setup (a DPA 4035 omni-directional microphone and a Sennheiser MKH 800 at 96 kHz, 24 bits) and the recordings were converted to 16 bits, downsampled to 48 kHz and manually end-pointed; the MKH 800 recordings of speakers p280 and p315 had technical issues, and the p315 transcript was lost, so text is provided for 109 speakers. The corpus was designed for speaker-adaptive HMM-based synthesis with average voice models, and its authors describe it as also suitable for DNN-based multi-speaker TTS and neural waveform modeling. Its many speakers with consistent recording conditions make it a training and evaluation resource for multi-speaker TTS, voice conversion and vocoder generalization to unseen speakers; the README also lists derived noisy, reverberant, device-recorded and anti-spoofing (SAS, ASVspoof 2015 and 2019) variants built from it.

## Wiki Connections

- [[2106.06103|VITS]] — trains and evaluates its multi-speaker model on VCTK, with a learned speaker embedding, and reports MOS on a 500-utterance VCTK test split.
- [[2210.15418|FreeVC]] — trains all its one-shot voice conversion systems on VCTK's 107 speakers and uses VCTK targets in its seen-to-seen and unseen-to-seen tests.
- [[2010.05646|HiFi-GAN]] — uses VCTK with nine held-out speakers to test vocoder generalization to unseen speakers.
