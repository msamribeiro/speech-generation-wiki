---
id: "interspeech-2026-0446"
title: "Exploring Active Sampling Strategies for Pairwise Comparisons in Speech Synthesis Evaluation"
authors: ["Cassia Valentini-Botinhao", "Andrea Lorena Aldana Blanco", "Dan Wells", "Aidan Pine", "Korin Richmond"]
organization: "University of Edinburgh / National Research Council Canada"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [evaluation, TTS]
architecture: []
conditioning: []
training: []
model_size: "not applicable (simulation study, no model trained)"
codec_used: "none"
datasets_train: ["not applicable (simulation study, no model trained)"]
datasets_eval: ["Blizzard Challenge 2013 (90 of 100 test utterances)", "Complete-coverage AB listening test (this paper, 54 listeners)", "Complete-coverage BWS listening test (this paper, 57 listeners)"]
metrics:
  - name: Kendall tau
    value: 0.64
    system: SSL-MOS
    testset: rank correlation with AB-test system ranking
  - name: Kendall tau
    value: 0.56
    system: UTMOS
    testset: rank correlation with AB-test system ranking
  - name: Kendall tau
    value: 0.64
    system: SCOREQ
    testset: rank correlation with AB-test system ranking
  - name: Kendall tau
    value: 0.47
    system: TTSDS
    testset: rank correlation with AB-test system ranking
  - name: Kendall tau
    value: 0.73
    system: SSL-MOS
    testset: rank correlation with BWS-test system ranking
  - name: Kendall tau
    value: 0.64
    system: UTMOS
    testset: rank correlation with BWS-test system ranking
  - name: Kendall tau
    value: 0.73
    system: SCOREQ
    testset: rank correlation with BWS-test system ranking
  - name: Kendall tau
    value: 0.56
    system: TTSDS
    testset: rank correlation with BWS-test system ranking
code_available: null
demo_available: null
url: "https://www.isca-archive.org/interspeech_2026/valentinibotinhao26_interspeech.html"
related_concepts: [subjective-evaluation]
related_papers: ["1703.10135", "1609.03499", "2204.02152"]
field_significance:
  level: "moderate"
  type: [evaluation-contribution]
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
> **Valentini-Botinhao et al.** (University of Edinburgh / National Research Council Canada) · [→ Paper](https://www.isca-archive.org/interspeech_2026/valentinibotinhao26_interspeech.html) · Demo: ? · Code: ?
>
> Simulates AB and best-worst scaling (BWS) listening tests from complete-coverage rating banks to compare random, sorting-based (merge-rank) and information-gain (ASAP) pair selection, and finds that BWS with ASAP reaches more significant differences and better system rankings for the same listening time.

## Problem

Preference tests (AB, and BWS where a listener picks the best and worst of four stimuli) give lower-variance ratings than MOS and suffer less from listener scale biases, yet TTS evaluations still default to MOS. The authors attribute this partly to a misconception that a preference test must cover every system pair, which grows quadratically with the number of systems (45 pairs for 10 systems, 190 for 20). Rating models such as TrueSkill or Bradley-Terry can score systems from incomplete coverage, so the open question is which pairs to ask about. Active sampling methods had been tried for AB testing of TTS (a merge-rank sorting method) and, for image and video quality, an information-gain method called ASAP, but not compared for TTS or extended to BWS tests. The authors are also motivated by settings with few available listeners, such as TTS for endangered and Indigenous languages.

## Method

The study is a simulation over real listening-test data. The authors first ran two complete-coverage tests on 10 "systems": natural speech, five Blizzard Challenge 2013 systems (unit selection N and B, HMM-based C, hybrid K and M) and four neural systems from earlier work by Le Maguer et al. (Tacotron or FastPitch acoustic models with WaveNet or Parallel WaveGAN vocoders). The systems were chosen on purpose for their spread: some are known to be very close and others clearly different. Questions used 90 of the 100 Blizzard 2013 test sentences, with six of the rest kept for listener exclusion checks.

- **AB test:** 90 naturalness questions per listener, two per system pair (both orders), with a Latin square rotating utterances across nine test setups.
- **BWS test:** 30 four-system questions per listener; the 210 possible tuples are covered across seven listeners, and feature-based submodular selection balances how often each system and system pair appears.
- **Listeners:** 60 per test, recruited on Prolific (native English speakers living in the US); 54 (AB) and 57 (BWS) remained after exclusions.

These answers form a rating bank. A sampling method requests a pair; the simulator answers it by drawing a random matching question from the bank, with replacement. For BWS, a requested pair is answered by a BWS question that contains both systems, and batch requests use a greedy search for the fewest BWS questions covering all requested pairs. A BWS answer does not always resolve the requested pair, but it adds preferences for other pairs.

Three pair-selection strategies are compared, each over 50 random seeds:

- **Random:** 9 random pairs per iteration for 400 iterations.
- **Merge-rank (MR):** the sequential sorting method of prior work, confidence 0.05, which queries one pair repeatedly until a statistical stopping rule or a cap of m questions. MR1-R uses m = 54 with a random initial ranking. MR1, MR2 and MR3 (m = 54, 108, 216) start from the true final ranking, a best case.
- **ASAP:** the original authors' implementation, with selective information-gain computation and batch mode (9 pairs per iteration, 400 iterations). ASAP picks pairs through a minimum spanning tree weighted by inverse expected information gain.

System scores come from TrueSkill. The two outcome measures are the number of significantly different system pairs (out of 45), from TrueSkill confidence intervals, and Kendall rank correlation with the ranking from all collected answers. To compare test types, the number of questions is converted into estimated test time using the mean question durations: 16.9 s for an AB question and 36.6 s for a BWS question.

## Key Results

All sampling results are reported as curves (Figures 1 to 6) with no tabulated values, so this summary gives only the qualitative ordering stated in the text.

- **Sampling method (§4.4.1, Figures 1 to 4):** ASAP gives the most significant differences and the highest rank correlation for both AB and BWS. MR curves stay below ASAP before convergence, even when MR starts from the correct ranking. For the AB test they reach similar levels once MR converges. The authors attribute this to MR querying one pair heavily before moving on, so the intermediate scores rest on incomplete coverage. MR1-R still converges to a ranking close to the correct one from a random start.
- **Test type (§4.4.2, Figures 5 and 6):** for the same estimated duration, BWS finds more significant differences and a more accurate ranking than AB. The gap between BWS and AB is larger than the gap between ASAP and random sampling.
- **Objective metrics as ranking initialisers (§4.4.1):** Kendall correlations with the AB / BWS rankings are 0.64 / 0.73 for SSL-MOS, 0.56 / 0.64 for UTMOS, 0.64 / 0.73 for SCOREQ, and 0.47 / 0.56 for TTSDS. The authors note that the first three predictors were probably trained on some of these stimuli, so the correlations may be optimistic.

The conclusion adds two statements not backed by an analysis in the paper body. First, it says that sampling from fewer listeners does not substantially change the conclusions. Second, it says that 10 listeners taking a 20-minute BWS test with ASAP (200 minutes) match 40 listeners taking an AB test of similar length (800 minutes). Neither figure is derived in Section 4, so treat both as the authors' summary rather than a measured result.

## Novelty Assessment

None of the components is new. ASAP, merge-rank, TrueSkill and BWS all come from prior work, and the simulate-from-a-bank protocol follows the ASAP paper. The contribution is a controlled comparison of these pair-selection methods on speech synthesis listening data. The extension of active pair selection to BWS questions, with a greedy mapping from requested pairs to four-system questions, is the main methodological addition. The two complete-coverage AB and BWS listening tests on the same 10 systems are also a reusable resource for this kind of simulation. The work builds directly on the authors' earlier comparison of MOS, AB and BWS (Wells et al., Interspeech 2024), which tested whether BWS is valid, and here asks how to make it efficient.

## Field Significance

moderate — The paper gives practical, quantified guidance for designing preference-based TTS listening tests under a fixed listening budget: use BWS instead of AB, and choose pairs by expected information gain instead of at random or by sorting. It also shows that a ranking can be estimated well without covering every system pair. The evidence comes from one simulation on one English bank of mostly 2013-era and early neural systems with a wide quality spread. Results appear as curves only. Whether the advantage holds for close, current systems remains a hypothesis that the authors state but do not test.

## Claims

- **supports:** Preference-based listening tests can recover reliable system rankings for speech synthesis without collecting judgments for every system pair.
  > *Evidence:* In simulations drawn from complete-coverage AB and BWS tests on 10 systems, TrueSkill scores from adaptively chosen subsets of questions approach the full-data ranking. Merge-rank also converges close to the correct ranking from a random start (MR1-R). *(§4.4.1, Figures 2 and 4)*
- **supports:** Information-gain-based active selection of comparison pairs makes preference listening tests more efficient than random or sorting-based pair selection.
  > *Evidence:* ASAP produces more significantly different pairs and higher Kendall correlation with the full-data ranking than random selection and all merge-rank settings, for both AB and BWS questions. This holds even when merge-rank starts from the true ranking. *(§4.4.1, Figures 1 to 4)*
- **supports:** For a fixed listening time, best-worst scaling over several stimuli yields more discriminative speech-synthesis evaluations than pairwise AB judgments.
  > *Evidence:* After converting question counts into duration (16.9 s per AB question, 36.6 s per BWS question), BWS reveals more significant differences and a more accurate ranking than AB. This gain exceeds the gain from ASAP over random sampling. *(§4.4.2, Figures 5 and 6)*
- **complicates:** Automatic MOS predictors and distributional metrics only partly reproduce system rankings from human preference tests, even on legacy systems they may have seen in training.
  > *Evidence:* Kendall correlations with the human rankings range from 0.47 (TTSDS, AB) to 0.73 (SSL-MOS and SCOREQ, BWS). The authors note that SSL-MOS, UTMOS and SCOREQ were most likely trained on part of these stimuli. *(§4.4.1)*

## Limitations and Open Questions

The systems span a wide quality range (natural speech, 2013 unit selection, HMM and hybrid systems, and four early neural systems), chosen deliberately for their spread. It is untested whether ASAP and BWS keep their advantage for close, near-human-parity current systems. The authors expect they will and cite the ASAP authors' "small-range" results on image and video data, but this paper provides no speech evidence for it.

- All findings come from re-sampling one pool of answers with replacement, not from live adaptive tests. Real adaptive tests add listener fatigue, ordering effects and the practical cost of serving dynamically chosen stimuli.
- Results are reported only as curves. The text gives no numeric values for the number of significant pairs or rank correlations at specific budgets.
- The reduced-listener robustness statement and the "10 listeners with BWS and ASAP equal 40 listeners with AB" equivalence appear only in the conclusions, without a supporting analysis in Section 4.
- One language (US English listeners), one dimension (naturalness) and one rating model (TrueSkill). Plackett-Luce or Bradley-Terry scoring of BWS answers is mentioned but not compared.
- The MR1 to MR3 settings start from the true ranking, so their rank-correlation curves are near 1 by construction and are omitted. Only MR1-R shows realistic ranking behaviour.

## Wiki Connections

- [[subjective-evaluation|Subjective Evaluation]] — Compares pair-selection strategies and AB versus best-worst scaling designs for human preference tests of TTS naturalness, using two new complete-coverage listening tests.
- [[1703.10135|Tacotron]] — Tacotron is the acoustic model of two of the four neural systems rated in the listening tests.
- [[1609.03499|WaveNet]] — WaveNet is one of the two vocoders paired with the Tacotron and FastPitch systems in the evaluated system set.
- [[2204.02152|UTMOS]] — UTMOS is one of four objective metrics whose system rankings are compared against the human AB and BWS rankings, with Kendall correlations of 0.56 and 0.64.
