---
id: "interspeech-2026-0887"
title: "Uncovering the Impact of G2P Precision on Korean TTS: A Large-Scale Statistical Validation via a Novel Morphological Engine"
authors: ["Heejo You", "Sungwoo Moon"]
organization: "Hyundai Motor Group"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS]
architecture: [VAE, GAN]
conditioning: [text-conditioned]
training: [supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["KSS"]
datasets_eval: ["KSS (3,000-sentence G2P latency set)", "KSS (925-sentence expert-verified G2P ground-truth set)", "KSS (TTS evaluation sentences, selection not reported)"]
metrics:
  - name: CER
    value: 0.002
    system: proposed (G2P conversion)
    testset: "KSS 925-sentence G2P ground truth (Figure 3B)"
  - name: CER
    value: 0.021
    system: g2pk (G2P conversion)
    testset: "KSS 925-sentence G2P ground truth (Figure 3B)"
  - name: CER
    value: 0.042
    system: proposed (VITS on proposed G2P phonemes, group mean at 500k steps)
    testset: "KSS, Whisper large-v3-turbo transcription (Figure 4A)"
  - name: CER
    value: 0.048
    system: G2PK (VITS on g2pk phonemes, group mean at 500k steps)
    testset: "KSS, Whisper large-v3-turbo transcription (Figure 4A)"
  - name: CER
    value: 0.047
    system: Grapheme (VITS on raw graphemes, group mean at 500k steps)
    testset: "KSS, Whisper large-v3-turbo transcription (Figure 4A)"
  - name: PESQ
    value: 1.119
    system: proposed (VITS on proposed G2P phonemes, group mean at 500k steps)
    testset: "KSS (Figure 5A)"
  - name: PESQ
    value: 1.115
    system: G2PK (VITS on g2pk phonemes, group mean at 500k steps)
    testset: "KSS (Figure 5A)"
  - name: PESQ
    value: 1.118
    system: Grapheme (VITS on raw graphemes, group mean at 500k steps)
    testset: "KSS (Figure 5A)"
code_available: false
demo_available: false
url: "https://www.isca-archive.org/interspeech_2026/you26_interspeech.html"
related_concepts: [gan-vocoder]
related_papers: ["2106.06103", "2212.04356", "icassp-2001-pesq", "1712.05884", "1905.09263", "2006.04558"]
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
  commit: "d093adb"
---

> [!abstract] Interspeech · 2026 · Conference
> **Heejo You et al.** (Hyundai Motor Group) · [→ Paper](https://www.isca-archive.org/interspeech_2026/you26_interspeech.html) · Demo: ✗ · Code: ✗
>
> Introduces a rule-based Korean grapheme-to-phoneme (G2P) engine built on morphological analysis and tests whether front-end accuracy matters downstream by training 96 VITS models (32 per input condition) and comparing them with one-way ANOVA instead of single-seed runs.

## Problem

Phoneme input is the usual choice for end-to-end TTS, but it only helps if the G2P converter is close to error-free; wrong phoneme labels act as label noise that contradicts the audio. Korean phonology depends heavily on morpheme boundaries (liaison, tensification, nasalization, irregular conjugation), and the authors argue that g2pk, the open-source Korean G2P library they describe as a common default, uses its morphological analyzer only superficially, so it is both slow and inaccurate at word boundaries. Neural G2P models such as NN-KoG2P and LLM-based homograph disambiguation are presented as opaque, hard to debug, or too expensive to run as a TTS preprocessor. A second, methodological gap is that TTS comparisons usually rely on single training runs, so random initialization can masquerade as a method effect.

## Method

The engine has three parts.

- **Hierarchical pointer structure.** Text is analysed with the Kiwi morphological analyzer and organized as Sentence, then Eojeol (space-delimited word), then Syllable objects. Each Syllable holds a pointer to its Morpheme object and stores both its original graphemes and its current phonemes, so whether two adjacent syllables share a morpheme or straddle a boundary is an O(1) lookup (Figure 1). This lets boundary-dependent rules distinguish, for example, 겉에 (liaison) from 겉옷 (implosion then liaison).
- **Rule-specific isolated dictionaries.** Exceptions tied to word origin (e.g., Sino-Korean tensification, 'n'-insertion) live in separate dictionaries that are consulted only when the corresponding rule fires, rather than in one global dictionary that could overcorrect. The example given is correcting 발전 (Sino-Korean) while leaving 불장난 (native Korean) untouched.
- **Priority-based recursive re-evaluation.** Rules are scanned in a fixed priority order (foundational rules such as simple assimilation before context-sensitive rules such as complex tensification). Whenever a rule changes a phoneme, scanning stops and restarts from the first syllable of the Eojeol, repeating until no rule applies. This models cascading changes: 앞날 goes through implosion and then nasalization to reach /am.nal/. The authors note this gives the engine O(n^2) cost in text length.

The downstream test treats each trained TTS model as a participant in a group comparison. Three groups of 32 VITS models (Grapheme input, g2pk phonemes, proposed-engine phonemes) are trained on the single-speaker KSS corpus for 500k steps each, without fixed seeds so that initialization and batch order vary. Hyperparameters follow the VITS paper except a learning rate of 1e-4 and batch size 48. Intelligibility is measured as CER from Whisper large-v3-turbo transcriptions (beam size 1) against the input scripts, and audio quality with PESQ and WV-MOS. One representative score is computed per model, models with |z| > 1.96 are removed as outliers (the stated aim is to keep failed runs such as attention collapse from distorting results), and groups are compared with one-way ANOVA and Fisher's LSD post-hoc tests. Model size is not reported.

## Key Results

**G2P speed (§5.1.1, Figure 2).** Over 3,000 KSS sentences, each timed 16 times, the proposed engine averages 3.14 ms per sentence against 14.98 ms for g2pk (paired t-test, t(2999) = 778.117, p < 0.001). The reported times correspond to roughly a 4.8x speedup. The paper states the factor inconsistently: "4.7 times" in the contributions list, "approximately 8.7 times" in §5.1.1, and "8-fold" in §5.2.2 and the conclusion. The fitted lines in Figure 2 (g2pk y = 0.011x + 14.658; proposed y = 0.102x - 0.279, time against text length) show the proposed engine has much lower fixed cost but a steeper slope; the authors estimate the cross-over at 158 characters, which at their figure of 118.6 ms of audio per character is about 18.7 s of speech. The plotted sentences span roughly 10 to 50 characters, so the cross-over is an extrapolation.

**G2P accuracy (§5.1.2, Figure 3).** On 925 KSS sentences whose phoneme labels were verified by three specialists, strict sentence-level accuracy is 85.730% for the proposed engine and 27.243% for g2pk; CER is 0.002 against 0.021. Table 1 shows qualitative cases (liaison, tensing) where g2pk errs, plus one case where the proposed engine errs and g2pk does not. §5.1.3 attributes "the remaining 0.8 % error rate" mainly to homograph ambiguity; the paper does not say which measure this 0.8% refers to, and it matches neither the 14.3% sentence error rate nor the reported CER.

**Downstream TTS (§5.2, Figures 4 and 5).** At 500k steps, mean CER is 0.042 for the proposed-engine group, 0.048 for g2pk and 0.047 for graphemes (ANOVA p = 0.039). In Fisher's LSD the proposed group differs from g2pk (p = 0.022) and from graphemes (p = 0.027); g2pk and graphemes do not differ (the text gives p = 0.960, while the Figure 4B matrix prints 0.937). The CER curve over training (Figure 4C, read from the figure) shows the largest gap early: at 100k steps the proposed group is at 0.087 while the other two groups are at 0.109 and 0.116, converging to within about 0.005 by 200k steps. PESQ (1.115 g2pk, 1.118 grapheme, 1.119 proposed; ANOVA p = 0.265) and WV-MOS (4.041 g2pk, 4.038 grapheme, 4.025 proposed; ANOVA p = 0.123, with a "Base" reference line at 4.227) show no significant group differences. The number of models removed as outliers in each group is not reported.

## Novelty Assessment

The engine itself is an engineering refinement of rule-based Korean G2P: rule-based conversion over a morphological analyzer is what g2pk already does, and the new parts are the tight syllable-to-morpheme pointer coupling, per-rule exception dictionaries, and the restart-on-change rule loop. Its accuracy gain over g2pk is large on the authors' own test set, but there is no comparison against neural Korean G2P (NN-KoG2P) or other g2pk forks. The more distinctive contribution for speech generation is the experimental design: 32 independently seeded VITS models per condition with ANOVA, which turns a front-end comparison into a significance test instead of a single-run anecdote. The downstream effect it finds is modest (about 0.005 to 0.006 absolute CER at convergence), and it holds for one speaker, one corpus and one architecture.

## Field Significance

low: The paper provides a controlled, multi-seed measurement that front-end phoneme accuracy changes ASR-measured intelligibility of a phoneme-input TTS model while leaving automatic quality scores unchanged, and that a noisy G2P gives no measurable intelligibility gain over raw graphemes in that setting. Its scope (one Korean speaker, VITS only, automatic metrics only) and inconsistent reporting of the speedup limit how far the result generalizes beyond Korean front-end engineering.

## Claims

- **supports:** In phoneme-input TTS, the accuracy of the grapheme-to-phoneme front end measurably affects the intelligibility of the trained model, even when automatic quality scores are unaffected.
  > *Evidence:* Across 32 VITS models per condition on KSS, the proposed engine's phonemes give mean CER 0.042 against 0.048 (g2pk) and 0.047 (graphemes) at 500k steps (ANOVA p = 0.039; LSD p = 0.022 and 0.027), while PESQ (p = 0.265) and WV-MOS (p = 0.123) do not differ. *(§5.2.1, §5.2.2, Figure 4, Figure 5)*
- **complicates:** An inaccurate phonemizer can offer no intelligibility benefit over feeding raw graphemes, so phoneme input is not automatically better than character input.
  > *Evidence:* VITS models trained on g2pk phonemes (27.2% sentence-level G2P accuracy) do not differ from grapheme-input models in CER (0.048 vs 0.047; LSD p = 0.960 in text, 0.937 in Figure 4B). *(§5.1.2, §5.2.1, Figure 4)*
- **refines:** The benefit of cleaner phoneme labels is concentrated in early training and shrinks as models converge.
  > *Evidence:* Figure-read CER at 100k steps is 0.087 for the proposed-engine group against 0.109 and 0.116 for the other groups, narrowing to within about 0.005 from 200k steps onward; no per-step significance test is reported. *(§5.2.1, Figure 4C)*
- **supports:** Comparing TTS variants across many independently seeded training runs with group-level statistics isolates method effects from initialization noise that single-run comparisons cannot separate.
  > *Evidence:* The study trains 96 VITS models without fixed seeds, computes one score per model, and applies one-way ANOVA with Fisher's LSD; a CER gap of about 0.005 is resolved as significant, whereas acoustic-quality differences of similar or smaller size are not. *(§4.2.3, §6.2)*

## Limitations and Open Questions

> [!warning] Narrow downstream evidence
> The TTS validation covers one single-speaker Korean corpus (KSS), one architecture (VITS) and automatic metrics only (Whisper CER, PESQ, WV-MOS); there is no listening test, so the claims about naturalness and "output fidelity" rest on automatic scores.

- **Outlier removal.** Models with |z| > 1.96 were dropped before analysis to exclude failed runs, but how many were removed per group is not reported, and excluding failed runs could also remove condition effects (e.g., if one input type collapses more often).
- **Inconsistent speedup.** The speedup is stated as 4.7x, about 8.7x and 8-fold in different sections; the reported mean times (3.14 ms vs 14.98 ms) correspond to about 4.8x. The paper also states a cross-over length (158 characters) extrapolated beyond the 10 to 50 character range shown in Figure 2.
- **Accuracy test set.** The 925-sentence ground truth is drawn from the same KSS corpus and was curated by the authors to include phonological edge cases; there is no external Korean G2P benchmark and no comparison with neural Korean G2P or g2pk forks. The "0.8 % error rate" in §5.1.3 is not tied to any reported measure.
- **PESQ values near the floor.** All groups score about 1.12 PESQ, so this metric likely has little power to detect differences here; the paper does not discuss why the values are this low.
- **Coverage limits.** The authors note that errors in the Kiwi analyzer (neologisms, spacing errors) propagate through the rule cascade, and that semantic homographs (e.g., 밭이랑) are beyond a morphology-based system.
- **Multilingual claim untested.** §6.3 argues the engine would help multilingual TTS with shared phoneme embeddings, but no multilingual experiment is run.

## Wiki Connections

- [[gan-vocoder|GAN Vocoder]]: the 96 downstream models are VITS, whose adversarially trained waveform decoder produces all audio scored for CER, PESQ and WV-MOS.
- [[2106.06103|VITS]]: the TTS architecture trained 96 times as the testbed, using its published hyperparameters with a changed learning rate and batch size.
- [[2212.04356|Whisper]]: Whisper large-v3-turbo transcribes the synthesized speech to compute the intelligibility CER that carries the paper's main downstream result.
- [[icassp-2001-pesq|PESQ]]: one of the two acoustic-quality measures, on which no group difference is found.
- [[1712.05884|Tacotron 2]]: cited as an end-to-end TTS model that learns text-audio alignment, motivating the importance of input representation.
- [[1905.09263|FastSpeech]]: cited alongside Tacotron 2 as an end-to-end TTS model relying on learned alignment.
- [[2006.04558|FastSpeech 2]]: cited as further end-to-end TTS context for phoneme-input modelling.
