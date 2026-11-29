---
id: "icassp-2001-pesq"
title: "Perceptual evaluation of speech quality (PESQ)-a new method for speech quality assessment of telephone networks and codecs"
authors: ["A.W. Rix", "J.G. Beerends", "M.P. Hollier", "A.P. Hekstra"]
organization: "PsyTechnics / Royal PTT Nederland NV"
venue: ICASSP
venue_type: conference
year: 2001
month: 5
published_date: "2001-05-07"
ingested_date: "2026-11-29"
corpus_role: evaluation
ingest_tier: 2
task: [evaluation]
architecture: []
conditioning: []
training: []
model_size: "not reported"
datasets_train: []
datasets_eval: []
metrics: []
code_available: null
demo_available: null
url: "https://doi.org/10.1109/ICASSP.2001.941023"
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

> [!abstract] ICASSP · 2001 · Conference
> **A.W. Rix et al.** (PsyTechnics / Royal PTT Nederland NV) · [→ Paper](https://doi.org/10.1109/ICASSP.2001.941023) · Demo: ? · Code: ?
>
> Introduces PESQ, an intrusive objective model that compares a degraded speech signal with its clean reference and predicts the subjective mean opinion score (MOS) for telephone networks and speech codecs.

> [!info] Citation Stub
> This paper is not a speech generation paper but is cited by the corpus. See Context in Speech Generation below for why it is relevant.

## Context in Speech Generation

PESQ merges two earlier models (PAMS and PSQM99) into one pipeline. It level-aligns and time-aligns the reference and degraded signals, maps both to a Bark-scale loudness representation, and combines one symmetric and one asymmetric disturbance parameter into a PESQMOS score that normally lies between 1.0 (bad) and 4.5 (no distortion) *(§2)*. It is calibrated against human judgment: over 38 subjective ACR listening-quality tests, its average per-test correlation with MOS ranges from 0.921 to 0.962 by network type, above the PSQM and MNB models it replaces, and correlations on 8 unseen tests range from 0.785 to 0.992 *(§3, Tables 1 and 3)*. Because it needs a clean reference, it gives speech codec and enhancement work a reference-based reconstruction-quality score. The authors scope it to narrowband telephony at or above 4 kbit/s: very low bit-rate vocoders below 4 kbit/s, wideband telephony and music are listed as not yet characterised, and silence substitution inside speech is a known weakness *(§4)*. Those limits matter when PESQ is applied to neural codecs or synthesized speech.

## Wiki Connections

- [[evaluation-metrics]] — PESQ is an intrusive objective quality metric whose MOS predictions are validated against subjective listening tests.
- [[2509.24457|Assessing speech quality metrics for neural codecs]] — benchmarks PESQ against MUSHRA listening scores on neural codec outputs, finding a Pearson correlation of only 0.73 and the widest blind spot of any metric tested in the low-to-medium quality range.
