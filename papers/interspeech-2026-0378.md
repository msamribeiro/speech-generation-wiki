---
id: "interspeech-2026-0378"
title: "Phy-VC: Physics-Informed Voice Conversion for Privacy-Preserving Pathological Speech"
authors: ["Suhita Ghosh", "Yamini Sinha", "Melanie Jouaiti", "Tim Wansiedler", "Kim Hakenberg", "Julian Karcher", "Ingo Siegert", "Sebastian Stober"]
organization: "Otto-von-Guericke University Magdeburg / University of Birmingham"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [VC]
architecture: []
conditioning: [speaker-conditioned]
training: [supervised]
model_size: "not reported"
codec_used: "none"
datasets_train: ["LibriSpeech train-clean-100 (50 speakers, about 15 h)", "ESD (5 speakers, about 8 h, all emotions)"]
datasets_eval: ["ADReSSo (dementia and healthy elderly sources, 273 utterances, 108 speakers)", "SEP-28k + FluencyBank (stuttering sources, 1,613 recordings, 311 speakers)", "ESD + LibriSpeech (2,000 standard-speech sources)", "LibriSpeech, ESD and VCTK Scottish/Welsh (18 anonymisation target speakers)"]
metrics:
  - name: EER
    value: 44.8
    system: Phy-VC
    testset: "All -> SD pooled, ECAPA-TDNN same-target EER %, higher = stronger anonymisation (§4.1, Figure 3)"
  - name: CER
    value: 17.2
    system: Phy-VC
    testset: "Stuttering -> SD pooled, Whisper-medium (§4.1, Figure 3)"
  - name: CER
    value: 10.7
    system: Phy-VC
    testset: "Elderly -> SD pooled, Whisper-medium (§4.1, Figure 3)"
  - name: CER
    value: 15.7
    system: Phy-VC
    testset: "ADReSSo dementia sources (Table 1)"
  - name: CER
    value: 8.0
    system: Phy-VC
    testset: "ADReSSo healthy elderly sources (Table 1)"
  - name: CER
    value: 22.8
    system: Phy-VC
    testset: "Stuttering blocks (Table 1)"
  - name: CER
    value: 2.9
    system: Phy-VC
    testset: "SD -> SD inter-accent (Table 1)"
  - name: CER
    value: 3.1
    system: Phy-VC
    testset: "SD -> SD inter-emotion (Table 1)"
  - name: CER
    value: 5.3
    system: Phy-VC (full)
    testset: "Ablation setting, scenario not stated (Table 2)"
  - name: EER
    value: 44.9
    system: Phy-VC (full)
    testset: "Ablation setting, scenario not stated (Table 2)"
  - name: MOS
    value: 3.5
    system: Phy-VC
    testset: "Crowdsourced naturalness, 187 listeners, 160 conversions (§4.1, Figure 4b)"
  - name: SMOS
    value: 2.1
    system: Phy-VC
    testset: "Crowdsourced similarity to the source speaker, 5-point, lower = stronger anonymisation (§4.1, Figure 4d)"
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/ghosh26_interspeech.html"
related_concepts: [voice-conversion, self-supervised-speech, subjective-evaluation]
related_papers: ["2110.13900", "2010.05646", "2005.08100", "icassp-2015-librispeech", "2105.14762", "cstr-vctk-2019", "2005.07143", "2212.04356"]
field_significance:
  level: "moderate"
  type: [architectural-novelty]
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
> **Suhita Ghosh et al.** (Otto-von-Guericke University Magdeburg / University of Birmingham) · [→ Paper](https://www.isca-archive.org/interspeech_2026/ghosh26_interspeech.html) · Demo: ✓ · Code: ?
>
> Phy-VC replaces the unconstrained spectral envelope of a DDSP voice-conversion anonymiser with a differentiable vocal-tract model (articulatory parameters, tube area function, a learned Webster-equation surrogate for formants), so that pathological speech converted to a healthy target voice keeps its clinical markers and speaker size becomes an explicit control.

## Problem

Clinical speech data (dementia, stuttering, elderly voices) must be anonymised before it can be shared, but the anonymisation must keep the diagnostic cues: dysfluencies, pauses, voice-quality attributes such as dysphonia or strained voice. Voice-conversion anonymisers trained on typical speech generalise poorly to these patterns. The authors attribute the fragility to purely data-driven spectral envelope estimation: VAE-based systems over-smooth irregular events, GAN-based systems can leak target emotion, separate neural vocoders trained on standard speech suppress diagnostic markers, and the authors' own predecessor DDSP-QbE (Interspeech 2024) predicts spectral shaping without physical constraints, which can drift into implausible resonances on syllable repetitions or unstable elderly voices.

## Method

Phy-VC keeps the DDSP-QbE pipeline and adds two changes (§2). In the mapping stage, frozen WavLM features are extracted from the source: layer 6 for phonetic content and layer 12 for emotion or prosody. The phonetic features are k-nearest-neighbour matched (k = 4) onto a pool of about 5 minutes of target-speaker speech, as in kNN-VC. New in Phy-VC, the layer-12 prosodic features are also matched onto a target emotion pool, to stop source identity leaking through the prosody pathway. A Fusion module (separate prosody and phonetic encoders, summed, then a Conformer) predicts F0, harmonic and noise filter coefficients and a voicing mask, together with normalised F0 and loudness inputs. Training is self-reconstruction (source and target are the same speaker); conversion happens at inference by matching to another speaker's pool.

The second change is a physics-informed bottleneck that produces the vocal-tract filter from the mapped phonetic features (§2.1). A Conv1D smoother, self-attention and an MLP with tanh predict eight articulatory trajectories in [-1, 1] following Maeda's model: jaw, tongue-body position and shape, tongue tip, lip aperture, lip protrusion (alpha 0 to 5), larynx height as vocal-tract length (alpha 6) and velopharyngeal port as nasality (alpha 7). Alpha 0 to 5 deform a resting tract area function multiplicatively through fixed, non-learned Gaussian constrictions placed at anatomical positions (Story's parametric framework), and alpha 7 scales a Gaussian nasal channel, giving a two-channel area function. Because solving Webster's horn equation as a Sturm-Liouville eigenproblem is expensive and non-differentiable, a multi-scale CNN surrogate (three Conv1D branches with kernel sizes 3, 7 and 11) maps the area function to five formant frequencies and bandwidths. Alpha 6 then applies an exponential warp to all formants and bandwidths, which is the vocal-tract-length (perceived speaker size) control knob at inference. The formants become a sum of Lorentzian peaks, an all-pole spectral envelope.

![Physics Bottleneck. Panels A-D show articulatory prediction, vocal tract geometry, formant extraction through a differentiable Webster surrogate, and filter construction. The dashed VTL-warp branch shows inference-time controllability of α6: the parameter is always predicted by the model but can be externally adjusted to modify effective vocal tract length and thus perceived speaker size.](assets/interspeech-2026-0378/figure-5.png)

Synthesis (§2.2) is a DDSP subtractive synthesiser with 150 harmonics: a sawtooth excitation driven by phase accumulation with PolyBLEP anti-aliasing, a learned glottal-source filter, then the physics-based tract filter, blended with filtered noise through the voicing mask. On top of the DDSP-QbE multi-resolution spectral and F0 losses, training adds formant and log-bandwidth supervision against Praat tracks (masked to plausible voiced frames), a voicing cross-entropy, "expressiveness floors" that stop articulatory and nasal trajectories collapsing to neutral, and an identity-stability loss that penalises within-utterance variance of alpha 6 (§2.3). All models train only on standard speech: 50 LibriSpeech speakers (about 15 h) and 5 ESD speakers (about 8 h), 350 epochs, about 48 h on one A100 (§3.2, §3.3). Model size is not reported. Conversion is faster than real time.

![Phy-VC overall architecture. Modules 1-4 show the pipeline from source utterance to converted speech. Red shading and arrows indicate components new to Phy-VC over the DDSP-QbE baseline. Prosodic feature mapping (in Module 1) is new over DDSP-QbE. In DDSP-QbE, the source prosodic embeddings (W emo) is directly passed to the Fusion module. Normalised F0 and loudness features are also input to the Fusion module together with prosodic embeddings, following DDSP-QbE, but omitted for clarity, along with intermediate excitation signals.](assets/interspeech-2026-0378/figure-4.png)

## Key Results

Sources are dementia and healthy elderly speakers from ADReSSo, stuttered speech from SEP-28k and FluencyBank, and standard (SD) ESD and LibriSpeech speech; targets are always 18 standard speakers, 6 of them Scottish or Welsh VCTK speakers (§3.2, §3.4). Baselines are Emo-StarGAN, kNN-VC and DDSP-QbE, with DDSP-QbE also given the mapped prosodic features for fairness (§3.1). Two of the three baselines come from the same group. Domain preservation is the agreement between Whister-architecture classifiers (stuttering, dementia, 5-class emotion) on original and converted speech. Prosody is F0 Pearson correlation (PCC), quality a predicted MOS (pMOS) from a pMOS predictor, intelligibility Whisper-medium CER, and anonymisation an ECAPA-TDNN EER in a same-target setting where higher is better and 50% is chance (§3.4).

**Pooled scenarios (§4.1, Figure 3).** The aggregate results appear only as a plot plus text values. On All -> SD, Phy-VC has the strongest value of the four systems on all four utility metrics at an EER of 44.8%. On Elderly -> SD, DDSP-QbE trails Phy-VC on PCC (66.9 vs 70.3) and CER (13.9% vs 10.7%) at comparable EER. On Stuttering -> SD the CER gap widens: 17.2% for Phy-VC, 23.0% for DDSP-QbE, 26.2% for kNN-VC and 32.1% for Emo-StarGAN. One observation: the pooled Stuttering CERs (17.2% and 23.0%) are lower than every stuttering subtype CER in Table 1 (Phy-VC 21.3 to 26.0%, DDSP-QbE 25.3 to 30.0%). The paper does not describe what the pooled set contains beyond the four annotated subtypes, so the pooled set may include material outside them.

**Subtypes (Table 1).** Phy-VC beats DDSP-QbE with non-overlapping confidence intervals on CER for dementia (15.7 ± 0.7% vs 19.6 ± 0.8%), healthy elderly (8.0 ± 0.4% vs 10.9 ± 0.4%) and stuttering blocks (22.8 ± 2.2% vs 28.7 ± 2.4%), on blocks domain preservation (89.1 ± 3.0% vs 77.3 ± 1.7%), and on standard-speech PCC (inter-accent 79.6 vs 75.0, inter-emotion 81.4 vs 79.4). The table is not uniformly in its favour:

- Sound repetition PCC is lower for Phy-VC than DDSP-QbE (62.0 vs 64.8).
- kNN-VC has lower CER than Phy-VC on word repetition (23.0 vs 24.5), sound repetition (25.3 vs 26.0) and interjection (20.0 vs 21.3), and higher pMOS on sound repetition (3.3 vs 3.0). Emo-StarGAN has higher pMOS on interjection (3.2 vs 3.1).
- On inter-emotion, Emo-StarGAN's domain preservation (85.7 ± 3.4) is above Phy-VC's (85.3 ± 2.1). On word repetition, Phy-VC's domain preservation (80.1 ± 5.7) overlaps DDSP-QbE's (75.7 ± 3.7).
- kNN-VC's PCC is low across all scenarios (36.6 to 57.6), and it collapses on blocks (pMOS 1.2).

**Listening tests (§4.1, Figure 4).** DDSP-QbE is the only comparison system, on 160 conversions per model. Four speech-language pathologists rate 12 clinical attributes (Fleiss kappa 0.65). Phy-VC preserves prolongations in 89% of cases vs 68% for DDSP-QbE, dysphonia 79% vs 57% and breathiness 79% vs 64%. DDSP-QbE reduces dysphonia markers in 29% of cases (vs 5%) and adds strained voice in 19% (vs 0%). Both systems preserve roughness in under 10% of cases, but about 40% of the original utterances were themselves too noisy to rate for roughness. 187 crowd listeners give Phy-VC a naturalness MOS of 3.5 vs 3.2, a prosody ABX preference of 59.2% vs 40.8%, and a lower similarity to the source speaker (2.1 vs 2.6, lower meaning stronger anonymisation). The source utterances score a mean MOS of 3.31, so Phy-VC's conversions are rated above the originals; the paper does not discuss this.

**Speaker control (§4.2, Figure 5).** The test covers about 8,500 conversions with vocal-tract-length shifts of alpha 6 from -1.0 to +1.0. Mapping alone gives an ECAPA cosine distance to the source of 0.79. Shifting vocal-tract length alone traces a U-shape from about 0.35 at neutral, which is reconstruction error alone, to about 0.70 at the extremes. Pitch alone gives about 0.43, vocal-tract length plus pitch about 0.65 to 0.79, and all three combined 0.86 to 0.93. All five formants fall monotonically with alpha 6 (R² > 0.99), which the paper notes is linear by construction of the warp. The claim that shifts become perceptible beyond |Δα6| > 0.6 rests on "a preliminary listening study" with no reported details.

**Ablations (Table 2).** The paper does not state which scenario the ablation uses. The full model scores PCC 79.4, pMOS 3.2, CER 5.3% and EER 44.9%. Replacing the physics bottleneck with Praat formants passed through the same Lorentzian filter drops PCC to 55.2, pMOS to 2.5 and raises CER to 10.2%. The authors read this as evidence that the gain comes from the geometric constraint, not from formant filtering per se. Dropping the formant loss raises CER to 18.2% and pMOS falls to 2.4, while PCC stays at 80.2 (the highest PCC in the table). Removing PolyBLEP (PCC 67.3, CER 10.8%), the voicing loss (PCC 70.9) or the mapped emotion embedding (PCC 69.3, EER 43.3%) also hurts. Removing the identity-stability loss lowers EER the most (41.0%) but gives the lowest CER in the table (4.6%). Removing the expressiveness floors also lowers CER (4.8%) and EER (42.0%). EER varies only between 41.0% and 44.9% across all ablations.

## Novelty Assessment

The contribution is architectural: a differentiable articulatory-to-acoustic bottleneck (Maeda-style articulatory parameters, Story-style area function, a learned surrogate for Webster's equation, and a vocal-tract-length warp) inside an existing DDSP voice-conversion system. Each ingredient comes from classical speech-production modelling or the DDSP literature. What is new is chaining them differentiably inside a VC anonymiser and supervising the chain with Praat formants. The bypass ablation is the most informative result: the same filter fed with directly measured formants does much worse, which supports the case for the geometric constraint over formant filtering alone. The target-pool mapping of prosodic features is a smaller, incremental change.

The evaluation is careful for this sub-area: clinical sources unseen in training, bootstrap confidence intervals, expert raters with reported agreement, and a 187-listener crowd study. The comparison set is narrow, though: the subjective study compares only against DDSP-QbE, the authors' own predecessor, and Emo-StarGAN is also theirs. Domain preservation depends on classifiers rather than clinicians, except in the expert study. Whether the eight articulatory parameters behave like real articulators is not tested; the paper validates only alpha 6, and only through a warp that is linear by design.

## Field Significance

Moderate. Phy-VC shows that constraining a voice-conversion synthesiser's spectral envelope with an explicit vocal-tract geometry model makes conversion more robust on dysfluent and elderly speech never seen in training, and turns speaker size into a physically interpretable anonymisation control. It is a solid advance for clinical speech anonymisation. Its evidence is limited by a comparison set dominated by the authors' own systems and by articulatory parameters that remain unvalidated against physiological measurements.

## Claims

- **supports:** Constraining a voice-conversion synthesiser's spectral envelope with a physically parametrised vocal-tract model improves robustness to atypical speech patterns that are absent from training data.
  > *Evidence:* Trained only on standard speech, Phy-VC lowers CER relative to the unconstrained DDSP-QbE on dementia (15.7 vs 19.6%), healthy elderly (8.0 vs 10.9%) and stuttering blocks (22.8 vs 28.7%), all with non-overlapping 95% CIs, and on pooled stuttering (17.2 vs 23.0%). *(§4.1, Table 1, Figure 3)*
- **refines:** The benefit of formant-based spectral shaping comes from forcing formants to emerge from a coherent geometric model, not from using measured formants directly.
  > *Evidence:* Feeding Praat-extracted formants through the same Lorentzian filter, bypassing the articulatory bottleneck, drops PCC from 79.4 to 55.2 and pMOS from 3.2 to 2.5, and raises CER from 5.3% to 10.2%. *(§4.3, Table 2)*
- **supports:** Neural voice-conversion anonymisers can alter clinically relevant voice and fluency markers in both directions, removing existing markers and introducing new ones, which objective intelligibility and quality metrics do not reveal.
  > *Evidence:* In ratings by four speech-language pathologists, DDSP-QbE reduces dysphonia markers in 29% of conversions (vs 5% for Phy-VC) and adds strained voice in 19% (vs 0%); both systems preserve roughness in under 10% of cases. *(§4.1, Figure 4a)*
- **supports:** An explicit vocal-tract-length parameter provides an interpretable axis of speaker identity variation that combines with pitch and target mapping to increase anonymisation.
  > *Evidence:* ECAPA cosine distance to the source rises from about 0.35 at neutral to about 0.70 at the extremes with vocal-tract-length shifts alone, reaches about 0.65 to 0.79 with pitch added, and 0.86 to 0.93 when combined with target mapping (vs 0.79 for mapping alone). *(§4.2, Figure 5)*
- **complicates:** In speaker anonymisation, the training constraints that keep synthesis expressive and identity-stable trade a small amount of intelligibility for stronger anonymisation.
  > *Evidence:* Removing the expressiveness floors lowers CER from 5.3% to 4.8% but EER from 44.9% to 42.0%; removing the identity-stability loss lowers CER to 4.6% but EER to 41.0%. *(§4.3, Table 2)*

## Limitations and Open Questions

The comparison set is narrow and mostly in-house. The subjective study compares only against DDSP-QbE, the authors' own predecessor, and Emo-StarGAN is also from the same group; kNN-VC is the only external baseline, and no recent zero-shot VC systems are tested. The headline pooled results are given only in a figure plus selected text values. The ablation table does not state its evaluation scenario.

The authors acknowledge these limitations themselves (§5):

- The all-pole Lorentzian filter cannot model the spectral zeros of nasal sounds, so alpha 7 produces perceived nasality through formant shifts rather than bandwidth changes.
- The one-dimensional tube simplifies three-dimensional tract geometry and ignores source-filter coupling.
- The articulatory trajectories are inferred from acoustics and not validated against articulography or MRI.
- Independently checking formant positions in the synthesised pathological speech is hard because LPC tracking fails during dysfluencies.

Several open questions follow from the results. The pooled stuttering CERs are lower than every subtype CER, and the paper does not describe what the pooled set contains. EER is lower for elderly sources (40 to 42%) than for standard sources (46 to 47%), which the authors read as age-related cues carrying identity, so anonymisation is weakest where clinical preservation matters most. The crowd MOS of the conversions (3.5) is above that of the source recordings (3.31), so naturalness may partly reward cleaner synthesis over faithful reproduction. Only alpha 6 is analysed for interpretability, and the perceptibility threshold rests on an unreported preliminary study. Some training details are deferred to supplementary material that is not in the proceedings PDF.

## Wiki Connections

- [[voice-conversion|Voice Conversion]] — Phy-VC is a kNN-mapping voice-conversion system used for speaker anonymisation, adding a differentiable vocal-tract bottleneck to a DDSP synthesiser and evaluating conversion of pathological and elderly sources to healthy targets.
- [[self-supervised-speech|Self-Supervised Speech]] — Frozen WavLM layer-6 and layer-12 features drive the nearest-neighbour mapping of both phonetic content and prosody onto the target speaker's pool.
- [[subjective-evaluation|Subjective Evaluation]] — The paper combines an expert clinical-attribute study (four speech-language pathologists, 12 attributes, Fleiss kappa 0.65) with a 187-listener crowd study of naturalness, prosody preference and speaker similarity.
- [[2110.13900|WavLM]] — Phy-VC uses WavLM layers 6 and 12 as the phonetic and prosodic feature spaces for kNN matching.
- [[2005.08100|Conformer]] — A Conformer is the core of the Fusion module that predicts F0, filter coefficients and voicing for the DDSP synthesiser.
- [[2010.05646|HiFi-GAN]] — The paper cites HiFi-GAN as the separate neural vocoder that its DDSP design avoids, and the Emo-StarGAN baseline uses a HiFi-GAN vocoder trained on the same split.
- [[icassp-2015-librispeech|LibriSpeech]] — LibriSpeech train-clean-100 provides 50 of the 55 training speakers and part of the standard-speech sources and anonymisation targets.
- [[2105.14762|ESD]] — ESD provides the emotional training speakers, standard-speech sources, targets and the inter-emotion evaluation condition.
- [[cstr-vctk-2019|CSTR VCTK]] — Scottish and Welsh VCTK speakers serve as six of the 18 anonymisation targets for the cross-accent evaluation.
- [[2005.07143|ECAPA-TDNN]] — ECAPA-TDNN embeddings provide the same-target EER anonymisation metric and the cosine distances in the speaker-control analysis.
- [[2212.04356|Whisper]] — Whisper-medium transcribes converted speech for the CER intelligibility metric.
