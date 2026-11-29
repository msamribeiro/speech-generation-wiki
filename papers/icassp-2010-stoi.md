---
id: "icassp-2010-stoi"
title: "A short-time objective intelligibility measure for time-frequency weighted noisy speech"
authors: ["Cees H. Taal", "Richard C. Hendriks", "Richard Heusdens", "Jesper Jensen"]
organization: "Delft University of Technology / Oticon A/S"
venue: ICASSP
venue_type: conference
year: 2010
month: 3
published_date: "2010-03-14"
ingested_date: "2026-11-29"
corpus_role: evaluation
ingest_tier: 2
task: [evaluation]
architecture: []
conditioning: []
training: []
model_size: "not reported"
datasets_train: []
datasets_eval: [Dantale II]
metrics: [STOI]
code_available: true
demo_available: null
url: "https://doi.org/10.1109/ICASSP.2010.5495701"
url_author_copy: "https://ceestaal.nl/Taal%282010%29.pdf"
related_concepts: [evaluation-metrics]
related_papers: []
field_significance:
  level: "high"
  type: [evaluation-contribution]
generation:
  schema_version: 2
  date: "2026-11-29"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-lightweight-ingest-agent
  model: "claude-opus-5-5"
  commit: "570e743"
---

> [!abstract] ICASSP · 2010 · Conference
> **Cees H. Taal et al.** (Delft University of Technology / Oticon A/S) · [→ Paper](https://doi.org/10.1109/ICASSP.2010.5495701) · [→ Author copy](https://ceestaal.nl/Taal%282010%29.pdf) · Demo: ? · Code: ✓
>
> Introduces STOI, an objective intelligibility measure that compares clean and processed speech through short-time (about 400 ms) correlations of one-third octave band envelopes, and validates it against listening-test intelligibility scores for noisy and time-frequency weighted speech.

> [!info] Citation Stub
> This paper is not a speech generation paper but is cited by the corpus. See Context in Speech Generation below for why it is relevant.

## Context in Speech Generation

STOI is an intrusive measure: it needs a time-aligned clean reference, resamples both signals to 10 kHz, splits them into 15 one-third octave bands of DFT frames, normalizes and clips each processed short-time region (lower SDR bound β = -15 dB, N = 30 frames), and averages the per-region correlation coefficients into a single score *(§2)*. The authors validate it against a listening experiment in which 15 normal-hearing Danish listeners scored ideal-binary-mask and target-binary-mask processed Dantale II sentences in four noise types *(§3)*, where it reached σ = 10.2% and ρ = 0.95 after a logistic mapping, ahead of CSTI, the Dau perceptual model and NSEC *(§5, Fig. 1)*. Because it scores how well a processed waveform preserves the clean signal's band envelopes, it gives codec, vocoder and enhancement work a reference-based intelligibility check on reconstructed speech; it was designed for noise reduction and separation outputs rather than for synthesized speech without a matching reference. A free Matlab implementation is provided *(Abstract)*.

## Wiki Connections

- [[evaluation-metrics|Evaluation Metrics]] — STOI is an objective intelligibility metric validated against human word-recognition scores, used as a reference-based measure of reconstruction quality.
- [[2305.02765|HiFi-Codec]] — reports STOI for codec reconstruction and argues in its Limitations that objective metrics such as PESQ and STOI are insufficient on their own to characterise codec quality.
- [[2506.12537|What Makes a Good Speech Tokenizer for LLM-Centric Speech Generation?]] — finds that coupled tokenizers match decoupled ones on STOI, PESQ and UTMOS reconstruction yet struggle in joint speech LM training, showing the limits of such metrics as a proxy for downstream generation.
- [[2509.09550|NeuCodec (FSQ transmission robustness)]] — uses STOI alongside PESQ to track how FSQ and RVQ codec reconstructions degrade under simulated bit-flip channel errors.
