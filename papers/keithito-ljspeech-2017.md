---
id: "keithito-ljspeech-2017"
title: "The LJ Speech Dataset"
authors: ["Keith Ito", "Linda Johnson"]
organization: "Independent Researcher"
venue: other
venue_type: technical-report
year: 2017
month: 1
published_date: "2017-01-01"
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
code_available: true
demo_available: false
url: "https://keithito.com/LJ-Speech-Dataset/"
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

> [!abstract] Dataset · 2017 · Dataset Release
> **Keith Ito et al.** (Independent Researcher) · [→ Paper](https://keithito.com/LJ-Speech-Dataset/) · Demo: ✗ · Code: ✓
>
> Releases a public domain, single-speaker English corpus of 13,100 transcribed audio clips (about 24 hours) of one reader, Linda Johnson, reading non-fiction books, aligned and annotated for speech synthesis.

> [!info] Citation Stub
> This paper is not a speech generation paper but is cited by the corpus. See Context in Speech Generation below for why it is relevant.

## Context in Speech Generation

LJ Speech is a single-speaker English corpus of 13,100 clips (total duration 23:55:17, 1.11 to 10.10 seconds per clip, mean 6.57 seconds) taken from LibriVox recordings, made in 2016-17, of a single reader reading passages from seven non-fiction books published between 1884 and 1964. The audio is single-channel 16-bit PCM WAV at 22050 Hz, and each clip comes with both a raw transcription and a normalized transcription in which numbers, ordinals and monetary units are written out as words. Clips were segmented automatically at silences and matched to the text manually, with a QA pass. The page also warns that the source recordings were 128 kbps MP3, so the clips may carry encoding artifacts. Version 1.1 removed 30 unannotated files from the initial 1.0 release. Because everything is in the public domain, with one consistent speaker and recording setup, the corpus gives single-speaker TTS acoustic models and neural vocoders a common, unrestricted training and evaluation resource, and the page links example Tacotron training code.

## Wiki Connections

- [[2106.06103|VITS]] — trains and evaluates its single-speaker end-to-end TTS model on LJ Speech, reporting results on a 500-utterance test split.
- [[2309.03199|Matcha-TTS]] — trains on LJ Speech and runs its listening test and objective comparisons on LJ Speech test utterances.
- [[2006.04558|FastSpeech 2]] — uses LJ Speech as both its training corpus and its evaluation set.
- [[2010.05646|HiFi-GAN]] — trains and evaluates its GAN vocoder on LJ Speech alongside VCTK.
