---
id: "interspeech-2026-1069"
title: "Learning to Rescale: On-the-Fly Sequence Length Adaptation in Non-Autoregressive Speech Synthesis"
authors: ["Jiawei Jin", "Ren Wang", "Zhiyu Cui", "Shun Lei", "Yixuan Zhou", "Zhiyong Wu"]
organization: "Tsinghua University / Ant Group"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-12"
task: [TTS]
architecture: [diffusion]
conditioning: [text-conditioned, zero-shot, prompt-conditioned, multilingual]
training: [supervised, fine-tuning]
model_size: "not reported (Elastic Semantic DLM: 16-layer Transformer, hidden size 1536, 16 heads)"
codec_used: "MaskGCT semantic and acoustic tokens (frame rate not reported)"
datasets_train: ["Emilia-large (English and Chinese subsets, 100k hours)", "in-house highly expressive single-speaker dataset (fine-tuning for AB test)"]
datasets_eval: ["seed-test-zh", "seed-test-en"]
metrics:
  - name: WER
    value: 2.387
    system: proposed (Ours-Normal)
    testset: seed-test-zh
  - name: WER
    value: 3.534
    system: proposed (Ours-Normal)
    testset: seed-test-en
  - name: WER
    value: 2.582
    system: proposed (Ours-Fix, fixed 4 s initial length)
    testset: seed-test-zh
  - name: WER
    value: 4.349
    system: proposed (Ours-Fix, fixed 4.5 s initial length)
    testset: seed-test-en
  - name: WER
    value: 2.330
    system: MaskGCT-Normal
    testset: seed-test-zh
  - name: WER
    value: 3.936
    system: MaskGCT-Normal
    testset: seed-test-en
  - name: WER
    value: 4.182
    system: MaskGCT-Fix
    testset: seed-test-zh
  - name: WER
    value: 13.341
    system: MaskGCT-Fix
    testset: seed-test-en
  - name: MOS
    value: 4.20
    system: proposed (Ours-Normal, N-MOS)
    testset: seed-test-zh
  - name: MOS
    value: 4.44
    system: proposed (Ours-Normal, N-MOS)
    testset: seed-test-en
  - name: MOS
    value: 3.84
    system: MaskGCT-Normal (N-MOS)
    testset: seed-test-zh
  - name: MOS
    value: 3.96
    system: MaskGCT-Normal (N-MOS)
    testset: seed-test-en
  - name: SPK-SIM
    value: 0.772
    system: proposed (Ours-Normal)
    testset: seed-test-zh
  - name: SPK-SIM
    value: 0.715
    system: proposed (Ours-Normal)
    testset: seed-test-en
code_available: null
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/jin26b_interspeech.html"
related_concepts: [diffusion-tts, zero-shot-tts, multilingual-tts, subjective-evaluation]
related_papers: ["2409.00750", "2406.18009", "2025.acl-long.313", "2406.02430", "2407.05361", "2110.13900", "interspeech-2017-1386", "1703.10135", "1712.05884", "2105.06337", "2401.07333", "2403.16973", "2304.09116", "2403.03100", "1905.09263", "2106.06103", "interspeech-2025-2815"]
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
  commit: "38f08da"
---

> [!abstract] Interspeech · 2026 · Conference
> **Jiawei Jin et al.** (Tsinghua University / Ant Group) · [→ Paper](https://www.isca-archive.org/interspeech_2026/jin26b_interspeech.html) · Demo: ✓ · Code: ?
>
> ElasticDLM lets a masked diffusion language model for text-to-semantic TTS grow or shrink its own output sequence during decoding, through learned [EXPAND] and [DELETE] tokens, so synthesis no longer depends on an accurate up-front duration prediction.

## Problem

Fixed-length non-autoregressive TTS models such as E2 TTS, F5-TTS and MaskGCT avoid phoneme-level duration targets by letting masked generation distribute phoneme durations inside a total sequence length, but they still need that total length to be predicted before generation starts. The authors identify two consequences: an inaccurate global duration produces unnatural speaking rate and fragmented prosody, and the model cannot revise the length as the semantic and acoustic content takes shape. Variable-length diffusion language models from text generation (DreamOn and related work) insert and delete single tokens, which the authors argue transfers poorly to speech: one phoneme spans several semantic tokens and speech token sequences are redundant, so single-token edits give a weak learning signal, and long speech sequences make large length changes hard to fit into a limited number of denoising steps.

## Method

The system is a two-stage cascade of masked diffusion language models (discrete masked generation, the authors' "Diffusion Language Model"). The new component is the Elastic Semantic DLM, which maps phonemes plus a timbre prompt (semantic tokens of the reference speech) to semantic tokens. The acoustic stage (acoustic DLM, acoustic decoder and vocoder) is reused from MaskGCT without modification. The Elastic Semantic DLM uses MaskGCT's 16-layer text-to-semantic Transformer (hidden size 1536, 16 attention heads) and is initialised from MaskGCT's pre-trained Transformer weights; total parameter count is not reported.

![Figure 1: Overall architecture of the proposed method (a) and design details of the Differentiated Length-Scaling Training Scheme (b).](assets/interspeech-2026-1069/figure-2.png)

Two functional tokens extend the vocabulary: [EXPAND], which is replaced by n new mask tokens, and [DELETE], which removes a position. The Differentiated Length-Scaling Training Scheme (DLTS) builds training targets for them. After standard content masking at diffusion step t, each non-overlapping block of n consecutive masked tokens is merged into a single position with probability p, which the model must learn to undo with [EXPAND]; separately, k [DELETE] tokens are appended to the end of the sequence, with k drawn uniformly from 1 to ⌊α(t)·L⌋ so that larger length corrections are trained at noisier steps. All functional tokens are then re-masked, and the model predicts the clean scaled sequence conditioned on phonemes and the timbre prompt. The loss adds to the masked negative log-likelihood a length term, weighted by λ, that penalises the absolute difference between the ground-truth length change and the expected length change implied by the predicted [EXPAND] and [DELETE] probabilities, (n−1)·p(EXPAND) − p(DELETE) per position. In training, the expand and delete operations are each applied with probability 0.5, with block size n = 5 (which the authors relate to average phoneme duration).

Hierarchical Confidence-Guided Inference (HCGI) replaces the standard sine-schedule unmasking, which the authors argue commits too few tokens early and forces disruptive length changes late. At each step, any position whose [EXPAND] or [DELETE] probability exceeds τ = 0.8 is executed immediately; content tokens are drawn by top-k sampling (k = 20, temperature annealed from 1.5 to 0) from logits with the functional tokens masked out; the lowest-confidence tokens are re-masked according to a sine schedule applied to the current length; and the sequence length and mask are recomputed before the next step. Inference uses 50 steps. Training used 100k hours of English and Chinese Emilia-large on 24 A100 GPUs (AdamW, learning rate 1e-4, 32K warmup steps).

## Key Results

Evaluation is zero-shot on seed-test-zh and seed-test-en with MaskGCT as the main baseline in three settings: Normal (its own duration model), Fix (a fixed initial length of 4 s for Chinese and 4.5 s for English, simulating a poor duration estimate) and GT (oracle ground-truth length). Metrics are WER, Len-L1 (L1 distance between generated and ground-truth length, in seconds), WavLM-based speaker similarity, and N-MOS for naturalness (prosody and speech rate) from 15 professional listeners on 10 random samples per test set (Table 1).

- **Length accuracy.** Ours-Normal has the lowest Len-L1 of all rows on both sets: 0.7091 s (zh) and 0.5283 s (en), against 0.8555 s and 0.5429 s for MaskGCT-Normal. GT has no Len-L1 by construction.
- **Naturalness.** On seed-test-en, Ours-Normal has the highest N-MOS in the table (4.44 ± 0.12, against 4.27 for MaskGCT-GT and 3.96 for MaskGCT-Normal). On seed-test-zh, Ours-Normal (4.20 ± 0.13) is above MaskGCT-Normal (3.84 ± 0.18) but slightly below MaskGCT-GT (4.23 ± 0.13), and within the confidence interval of Ours-Fix (4.17 ± 0.15). The authors' statement that the model achieves the best N-MOS on both test sets therefore holds for English only.
- **Intelligibility and similarity.** WER is close to MaskGCT: on Chinese it is slightly higher (2.387% against 2.330% Normal and 2.286% GT); on English it is lower (3.534% against 3.936% and 3.833%). Speaker similarity is essentially unchanged across all systems (0.769 to 0.773 zh, 0.715 to 0.718 en).
- **Robustness to a wrong initial length.** Under Fix, MaskGCT degrades to 4.182% WER (zh) and 13.341% (en), while Ours-Fix reaches 2.582% and 4.349%. ElasticDLM is not fully length-invariant, though: its English WER rises from 3.534% (Normal) to 4.349% (Fix), and Len-L1 rises from 0.5283 s to 0.6956 s.
- **Initial-length sweep (seed-test-zh, Table 2).** Across initial lengths of 1 to 16 s, ElasticDLM stays between 2.447% and 3.477% WER. MaskGCT collapses at both ends (94.13% at 1 s, 107.764% at 16 s), and E2 TTS and F5-TTS fail at 1 s (95.91%, 73.82%) and degrade at 16 s (23.631%, 19.734%). In the mid range the continuous-feature models remain competitive: F5-TTS is better than ElasticDLM at 7 s (1.804% against 2.576%), ties it at 4 s (2.586% against 2.582%), and E2 TTS is close at 7 s (2.873%). The authors say English results are similar, but these are not shown.
- **Ablations (Fix setting, Table 1).** Removing the length loss raises Chinese Len-L1 from 0.8752 s to 1.1129 s and WER from 2.582% to 2.798%. Removing HCGI is the larger drop: WER 4.005% (zh) and 5.652% (en), N-MOS 3.47 and 3.05.
- **Block size (Figure 2, figure reading).** WER on seed-test-zh follows a U-shape over n = 2 to 9, from 2.579% at n = 2 down to a minimum of 2.387% at n = 5 and back up to 2.591% at n = 9; the whole range spans about 0.2 points.
- **Expressive speech (Figure 3, figure reading).** After fine-tuning both systems on an unnamed, highly expressive single-speaker dataset, 15 listeners preferred ElasticDLM over MaskGCT in all four styles: Fearful 63.1% vs 16.9%, Sad 64.6% vs 24.6%, Coquettish 56.9% vs 27.7%, Excited 52.3% vs 35.4% (remainder no preference). No significance test is reported.

The headline comparison is fair in that both systems share MaskGCT's acoustic stage and the semantic model starts from MaskGCT weights, but ElasticDLM is additionally trained on 100k hours of Emilia-large, so part of the difference may come from that further training rather than the length mechanism alone.

## Novelty Assessment

The novelty is a new training objective and inference procedure on an unchanged architecture: the network is MaskGCT's text-to-semantic Transformer, and the contribution is the functional-token vocabulary, the block-wise merge/delete noising tied to the diffusion step, the expected-length loss, and the confidence-gated execution of length edits during decoding. Variable-length masked diffusion with insertion and deletion comes from text generation (DreamOn and related work); the speech-specific parts are block-level rather than single-token expansion and the step-coupled schedule. The empirical case for the mechanism is clearest in the length-robustness experiments (Table 2 and the Fix setting). Under a normal duration predictor, quality gains over MaskGCT are modest and mixed: WER is slightly worse on Chinese and better on English, and similarity is unchanged.

## Field Significance

Moderate. The paper shows that a discrete masked-generation TTS model can learn to correct its own output length during decoding, which makes intelligibility nearly independent of the initial length guess across a 1 to 16 s range, where fixed-length masked and flow-matching baselines fail at the extremes. It provides a concrete alternative to treating total-duration prediction as a separate prerequisite for non-autoregressive TTS, though at normal operating lengths its quality is close to the baseline it builds on.

## Claims

- **supports:** Fixed-length non-autoregressive TTS is highly sensitive to the accuracy of the predicted total duration, and intelligibility collapses when the initial length is far from the true one.
  > *Evidence:* With the initial length fixed instead of predicted, MaskGCT's WER rises from 2.330% to 4.182% (zh) and from 3.936% to 13.341% (en); in a 1 to 16 s sweep, MaskGCT, E2 TTS and F5-TTS reach 94.13%, 95.91% and 73.82% WER at 1 s and 107.764%, 23.631% and 19.734% at 16 s. *(§3.2.1, §3.2.3, Tables 1 and 2)*
- **supports:** Letting a masked generative TTS model insert and delete positions during iterative decoding can remove the need for an accurate up-front duration prediction without degrading intelligibility or speaker similarity.
  > *Evidence:* ElasticDLM, with learned [EXPAND]/[DELETE] tokens, keeps seed-test-zh WER between 2.447% and 3.477% for initial lengths of 1 to 16 s, and its Normal-setting WER (2.387% zh, 3.534% en) and similarity (0.772, 0.715) are close to MaskGCT with ground-truth length (2.286%, 3.833%; 0.769, 0.716). *(§3.2.1, §3.2.3, Tables 1 and 2)*
- **refines:** For variable-length speech generation, length edits need to be learned and executed at block granularity and committed early in decoding, because speech tokens are redundant and many correspond to one phoneme.
  > *Evidence:* Removing confidence-gated early execution of length edits (HCGI) raises Fix-setting WER from 2.582% to 4.005% (zh) and from 4.349% to 5.652% (en) and lowers N-MOS to 3.47 and 3.05; WER over merge block size n is U-shaped with a minimum at n = 5 (2.387%) against 2.579% at n = 2. *(§3.2.2, §3.2.4, Table 1, Figure 2)*
- **supports:** Adaptive output length improves perceived naturalness of speaking rate and prosody relative to an external duration predictor, especially for highly expressive speech.
  > *Evidence:* N-MOS rises from 3.84 to 4.20 (zh) and 3.96 to 4.44 (en) over MaskGCT-Normal, and listeners preferred ElasticDLM over a fine-tuned MaskGCT in all four emotional styles of an expressive single-speaker set (52.3% to 64.6% preference). *(§3.2.1, §3.2.5, Table 1, Figure 3)*
- **complicates:** Learned length adaptation reduces but does not remove dependence on the initial length estimate.
  > *Evidence:* ElasticDLM's English WER rises from 3.534% to 4.349% and Len-L1 from 0.5283 s to 0.6956 s when moving from predicted to fixed initial length, and F5-TTS still has lower WER at a 7 s initial length (1.804% against 2.576%). *(§3.2.1, §3.2.3, Tables 1 and 2)*

## Limitations and Open Questions

Only the semantic stage is new; the acoustic DLM, decoder and vocoder are MaskGCT's, so the method's effect on acoustic-stage errors is not studied. Table 1 compares only against MaskGCT; E2 TTS and F5-TTS appear only in the WER-only length sweep, without similarity, Len-L1 or N-MOS, and the authors attribute the continuous models' better mid-range WER to stronger pre-trained foundations without testing that. ElasticDLM is further trained on 100k hours of Emilia-large on top of MaskGCT weights, and there is no MaskGCT baseline with matched additional training, so the length mechanism's contribution is not fully isolated from the extra training. The subjective evidence is small: N-MOS uses 10 samples per test set, and the expressive AB test uses an unnamed single-speaker dataset with no significance test. The English length sweep is described as similar but not reported. HCGI is claimed to add negligible latency, but no real-time factor or timing numbers are reported, and the inference cost of sequences that change length between steps is not measured. Code release is not mentioned.

## Wiki Connections

- [[diffusion-tts|Diffusion TTS]] — Adds variable-length decoding to discrete masked-diffusion text-to-semantic TTS through learned expand and delete tokens.
- [[zero-shot-tts|Zero-Shot TTS]] — Evaluated on zero-shot voice cloning from timbre prompts on seed-test-zh and seed-test-en, with speaker similarity on par with MaskGCT.
- [[multilingual-tts|Multilingual TTS]] — Trained on English and Chinese Emilia-large and evaluated on both languages, with gains that differ by language (WER better on English, slightly worse on Chinese).
- [[subjective-evaluation|Subjective Evaluation]] — Reports N-MOS from 15 professional listeners and an AB preference test across four emotional styles.
- [[2409.00750|MaskGCT]] — The direct base: ElasticDLM reuses MaskGCT's text-to-semantic Transformer weights and its acoustic stage, and uses MaskGCT in three duration settings as the main baseline.
- [[2406.18009|E2 TTS]] — Fixed-length non-autoregressive baseline in the initial-length sweep; fails at 1 s and degrades at 16 s.
- [[2025.acl-long.313|F5-TTS]] — Fixed-length flow-matching baseline in the initial-length sweep; better than ElasticDLM at 7 s but fails at the 1 s and 16 s extremes.
- [[2406.02430|Seed-TTS]] — Source of the seed-test-zh and seed-test-en evaluation sets.
- [[2407.05361|Emilia]] — Training data: 100k hours from the English and Chinese subsets of Emilia-large.
- [[2110.13900|WavLM]] — Used to compute the speaker similarity metric.
- [[interspeech-2017-1386|Montreal Forced Aligner]] — Cited as a source of phoneme-level duration targets that variable-length generation aims to avoid.
- [[1905.09263|FastSpeech]] — Cited as an example of the explicit duration modelling approach that ElasticDLM moves away from.
