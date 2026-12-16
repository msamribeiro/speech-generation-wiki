---
id: "interspeech-2026-1224"
title: "Pitch-Injected Residual Adapter for Tonal Language in Neural Audio Codec"
authors: ["Jie-Shiang Yang", "Ya-Tse Wu", "Chi-Chun Lee"]
organization: "National Tsing Hua University"
venue: Interspeech
venue_type: conference
year: 2026
month: 9
published_date: "2026-09-27"
conference_date: "2026-09-27"
ingested_date: "2026-12-13"
task: [codec]
architecture: [GAN]
conditioning: [prosody-conditioned]
training: [supervised, fine-tuning]
model_size: "1.25M-1.65M trainable adapter params (host codec frozen)"
codec_used: "EnCodec 75Hz 1.50 kbps, DAC 16kHz 1.00 kbps, Mimi 12.5Hz 1.10 kbps, WavTokenizer 75Hz 0.90 kbps, BigCodec 80Hz 1.04 kbps (all frozen)"
datasets_train: ["Taiwan-Tongues-ASR-CE (Hokkien)", "MDCC (Cantonese)", "VIVOS (Vietnamese)"]
datasets_eval: ["Taiwan-Tongues-ASR-CE (Hokkien)", "MDCC (Cantonese)", "VIVOS (Vietnamese)", "LibriSpeech test-clean"]
metrics:
  - name: dTER
    value: 0.171
    system: EnCodec w/ PIRA (pretrained EnCodec 0.267)
    testset: Taiwan-Tongues-ASR-CE (Hokkien)
  - name: dTER
    value: 0.098
    system: EnCodec w/ PIRA (pretrained EnCodec 0.236)
    testset: MDCC (Cantonese)
  - name: dTER
    value: 0.120
    system: EnCodec w/ PIRA (pretrained EnCodec 0.490)
    testset: VIVOS (Vietnamese)
  - name: F0-RMSE
    value: 43.138
    system: EnCodec w/ PIRA, cents (pretrained EnCodec 117.931)
    testset: Taiwan-Tongues-ASR-CE (Hokkien)
  - name: dCER
    value: 0.147
    system: EnCodec w/ PIRA (pretrained 0.236; Full FT 0.032)
    testset: Taiwan-Tongues-ASR-CE (Hokkien)
  - name: dTER relative reduction
    value: "35.7%"
    system: PIRA, macro average over five codecs and three languages
    testset: Taiwan-Tongues-ASR-CE, MDCC, VIVOS
  - name: WER
    value: "dWER 0.013-0.014"
    system: EnCodec w/ PIRA (pretrained 0.013; Full FT 0.068-0.084)
    testset: LibriSpeech test-clean (English)
code_available: true
demo_available: true
url: "https://www.isca-archive.org/interspeech_2026/yang26g_interspeech.html"
related_concepts: [neural-codec]
related_papers: ["2210.13438", "2306.06546", "2410.00037", "2408.16532", "2409.05377", "2107.03312", "2301.02111", "2407.05407", "2601.12205", "2408.17175", "2025.acl-long.654", "2308.16692", "2106.09685", "2510.25566", "interspeech-2025-0347", "interspeech-2025-0464", "2512.13251", "2504.10344", "2212.04356", "2204.02152", "icassp-2015-librispeech"]
field_significance:
  level: "moderate"
  type: [architectural-novelty]
generation:
  schema_version: 2
  date: "2026-12-13"
  runtime: "claude-code"
  provider: "anthropic"
  agent: speech-generation-ingest-agent
  model: "claude-opus-5-5"
  commit: "38f08da"
---

> [!abstract] Interspeech · 2026 · Conference
> **Jie-Shiang Yang et al.** (National Tsing Hua University) · [→ Paper](https://www.isca-archive.org/interspeech_2026/yang26g_interspeech.html) · Demo: ✓ · Code: ✓
>
> PIRA attaches a small removable adapter to a frozen neural audio codec. The adapter injects 4-bit quantized F0 and a voiced/unvoiced flag into the codec latent, which restores lexical tone in Hokkien, Cantonese and Vietnamese at a cost of at most 0.4 kbps of side information.

## Problem

Neural audio codecs are mostly trained on non-tonal speech and tuned with spectral and perceptual losses that barely penalise F0 errors. In tonal languages F0 contour separates words, so codec-induced F0 smoothing, octave errors and voicing confusions become lexical errors. Tone sandhi adds context effects that span several syllables. Fine-tuning the codec on a tonal language is the obvious fix, but it needs data and compute that low-resource languages lack, it causes catastrophic forgetting on other languages, and standard codec losses still carry no explicit pitch signal. Prior pitch-controllable codecs (PitchFlower, PeriodCodec, prosody-adaptable codecs) need full codec retraining, so the authors argue that none of them can serve as a plug-in baseline on a frozen codec.

## Method

The Pitch-Injected Residual Adapter (PIRA) runs alongside a frozen codec at 16 kHz. The frozen encoder and residual vector quantizer produce the quantized latent z_q. In parallel, WORLD Harvest extracts F0 and a voiced/unvoiced (UV) flag at 100 Hz. These are resampled to the codec frame rate. Voiced F0 values are mapped to 4-bit scalar codes (16 log-spaced bins over 50 to 550 Hz). The side information costs (4+1) x frame rate / 1000 kbps, for example 0.38 kbps at 75 Hz.

Two trainable modules process the side information. The Pitch Injector takes the concatenated F0 and UV features through a 1x1 projection (hidden size 256). Six dilated Conv1d layers follow (kernel 3, dilations 1 to 243 in base 3), with residual connections, GELU and summed skip connections. An output projection matches the codec latent dimension D. The receptive field is 729 frames (9.7 s at EnCodec's 75 Hz), chosen to cover multi-syllable sandhi. A Confidence Network of three Conv1d layers reads z_q and the UV flag and outputs a per-frame sigmoid gate α. The corrected latent z' = z_q + α ⊙ R goes to the frozen decoder. The gate is meant to switch injection off for unvoiced frames and checked tones, where glottal closure and duration rather than F0 carry the tone. It has no frame-level supervision.

![Figure 1: System architecture of PIRA. Symbols: x input audio; x̂ reconstructed audio; z_q RVQ-quantized latent; z′ pitch-corrected latent; R pitch residual; α per-frame confidence gate; Φ Pitch Injector; Ψ Confidence Network; D_θ frozen decoder. F0 and UV features are extracted, quantized, and fed into Φ to produce R. Ψ learns per-frame gating α from z_q and UV. The corrected latent z′ = z_q + α ⊙ R is passed to the frozen D_θ.](assets/interspeech-2026-1224/figure-2.png)

Gradients pass through the frozen decoder to the adapter. The loss combines time-domain L1 (weight 0.1), multi-resolution STFT (1.0), mel (1.0) and a CREPE embedding loss (30). The CREPE term is the squared L2 distance between the 256-dim penultimate activations of a frozen CREPE-Tiny on input and output. It supplies a pitch-specific gradient. The authors report the weight is stable across 10 to 50. Only the output projection changes between codecs. The adapter has 1.25M to 1.65M parameters. The five host codecs are EnCodec, DAC (16 kHz), Mimi, WavTokenizer and BigCodec, all GAN-trained codecs (the `architecture` tag refers to them). The adapter's own loss has no adversarial term. Training uses AdamW (lr 1e-3), up to 200 epochs with early stopping, batch 64, one A100.

Data are about 6 hours of training speech per language: Taiwan-Tongues-ASR-CE for Hokkien, MDCC for Cantonese and VIVOS for Vietnamese (8,000 train and 1,000 test utterances each). Utterances are filtered to those with CER 0 on the original audio. Mandarin is excluded on purpose, because it is well represented in codec training data and has no checked tones.

The main new metric is the Tone Error Rate (TER). Tone sequences are extracted from ASR transcripts with taibun (Hokkien), pycantonese (Cantonese) or diacritic parsing (Vietnamese) and compared by Levenshtein distance. The reported dTER is TER(reconstructed) minus TER(original), so lower is better. dCER and dWER are defined the same way. ASR is Whisper-large-v3 for Hokkien and Cantonese and PhoWhisper-large for Vietnamese. Signal-level metrics are F0-RMSE in cents, gross pitch error (GPE) and voicing decision error (VDE).

## Key Results

Across all 15 codec-language pairs in Table 1, PIRA lowers dCER/dWER and dTER, and the authors report p < 0.05 (paired t-test) for each. Averaged over the three languages, the relative dTER reduction is 56.7% on EnCodec, 28.1% on DAC, 24.8% on Mimi, 38.9% on WavTokenizer and 30.0% on BigCodec, for a macro average of 35.7%. These averages reproduce from the Table 1 cells to within rounding. F0-RMSE falls in every pair. GPE falls in every pair except DAC on Hokkien, where it stays at .032. EnCodec gains the most. Its D = 128 latent gives the largest baseline F0 error on Hokkien and Cantonese (F0-RMSE 117.9 cents on Hokkien, cut to 43.1 cents).

| EnCodec 1.50 kbps (Table 1) | Hokkien dTER | Cantonese dTER | Vietnamese dTER | Hokkien F0-RMSE (cents) |
|---|---|---|---|---|
| Pretrained | .267 | .236 | .490 | 117.9 |
| w/ PIRA (1.88 kbps total) | .171 | .098 | .120 | 43.1 |
| Relative dTER reduction | 36.0% | 58.5% | 75.5% | |

For EnCodec, Vietnamese has the largest relative dTER reduction and Hokkien the smallest. The authors link the Hokkien result to sandhi forms that depend on lexical and prosodic context, not only on the acoustic signal.

Table 2 compares adaptation strategies on EnCodec. Full fine-tuning (14.85M parameters) gives the lowest dCER in all three languages (Hokkien .032, Cantonese .077, Vietnamese .087). PIRA alone gives .147, .152 and .182. Fine-tuning recovers much less pitch: on Hokkien, Full FT leaves dTER at .192 and F0-RMSE at 87.1 cents, against .171 and 43.1 for PIRA. Fine-tuning also hurts English: LibriSpeech test-clean dWER rises from .013 to .068-.084 for Full FT and .049-.059 for decoder-only FT. With PIRA it stays at .013-.014, and the adapter can be removed entirely. Full FT training takes 15.6 to 16.7 hours against 2.7 to 3.2 hours for PIRA. PIRA plus decoder fine-tuning has the lowest Hokkien dTER (.166) and cuts Hokkien dCER to .056. It inherits the English loss, however (.043-.050).

UTMOS changes by no more than 0.02 in 14 of 15 configurations. On EnCodec it rises by 0.10 to 0.22 (text only, no table).

The Table 3 ablation is run on EnCodec with Hokkien. Removing the confidence gate raises VDE from .144 to .337 and dTER from .171 to .205. Removing the CREPE loss raises F0-RMSE from 43.1 to 69.7 cents and GPE from .024 to .082. 8-bit F0 improves every metric (dTER .162, F0-RMSE 38.8 cents) but doubles the F0 bitrate from 0.30 to 0.60 kbps.

On an A100 with 5 s audio, the adapter adds 0.92 ms to a 19.89 ms EnCodec pass. WORLD Harvest F0 extraction takes 1,406.66 ms (RTF 0.28) and dominates the cost. With cached F0, the pipeline takes 20.84 ms (RTF 0.004).

## Novelty Assessment

The contribution is architectural. It is a new side module and training objective for frozen codecs: an F0/UV residual injector, a learned per-frame gate and a CREPE embedding loss. Each part has precedent. Adapters come from NLP, dilated convolutions from WaveNet, and F0 conditioning from pitch-controllable codecs. The new element is the target: post-hoc recovery of lexical tone in an unchanged pretrained codec, which the authors state no earlier work addresses. The evaluation is broad for a short paper (five codecs, three languages, a fine-tuning comparison with a forgetting test, and a component ablation). The tone metric is derived from ASR output and is not validated against human tone judgments. There is also no bitrate-matched baseline: PIRA always runs at the host codec's bitrate plus up to 0.4 kbps.

## Field Significance

Moderate. The paper shows that codec tone errors on low-resource tonal languages can be cut substantially by sending a few bits of explicit F0 per frame and training only a small adapter, while the host codec stays frozen and its English behaviour is unchanged. It also shows that fine-tuning with standard codec losses mostly fixes phonetic errors rather than pitch. Without listening tests or a bitrate-matched comparison, it is evidence about where codec pitch information is lost rather than a finished deployment recipe.

## Claims

- **supports:** Neural audio codecs trained mainly on non-tonal speech distort F0 enough to cause lexical tone errors in tonal languages.
  > *Evidence:* Frozen EnCodec, DAC, Mimi, WavTokenizer and BigCodec all add tone errors over the ASR floor on Hokkien, Cantonese and Vietnamese (pretrained dTER .109 to .490). EnCodec reaches 117.9 cents F0-RMSE on Hokkien. *(§3.2, §4.1, Table 1)*
- **supports:** Small amounts of explicit pitch side information injected into a frozen codec latent can restore tonal accuracy without retraining the codec or degrading other languages.
  > *Evidence:* 4-bit F0 plus a UV flag (at most 0.4 kbps) through a 1.25M-1.65M parameter adapter lowers dTER in all 15 codec-language pairs, a macro-averaged 35.7% relative reduction. English LibriSpeech dWER on EnCodec stays at .013-.014. *(§4.1, §4.2, Table 1, Table 2)*
- **complicates:** Fine-tuning a codec on a new language with standard reconstruction losses improves phonetic intelligibility but recovers little pitch fidelity, and it causes forgetting on the original language.
  > *Evidence:* On EnCodec, Full FT gives the lowest dCER in every language (Hokkien .032) but leaves Hokkien F0-RMSE at 87.1 cents versus 43.1 for the adapter. English dWER rises from .013 to .068-.084. *(§4.2, Table 2)*
- **refines:** Pitch-specific training signals are needed for codec F0 recovery, and spectral reconstruction losses alone give too weak a pitch gradient.
  > *Evidence:* Removing the CREPE embedding loss from the adapter raises Hokkien F0-RMSE from 43.1 to 69.7 cents and GPE from .024 to .082, with mel, STFT and L1 losses still in place. *(§4.3, Table 3)*
- **complicates:** Uniform F0 injection harms voicing decisions in tonal languages whose tones are carried partly by glottal closure and duration.
  > *Evidence:* Removing the per-frame confidence gate raises VDE on EnCodec-Hokkien from .144 to .337 and dTER from .171 to .205. *(§2.3, §4.3, Table 3)*

## Limitations and Open Questions

> [!warning] PIRA is not a self-contained codec. The F0/UV side information must be transmitted, so every PIRA result runs at the host bitrate plus 0.06 to 0.40 kbps (0.38 kbps on EnCodec). Baselines are compared at the host bitrate only. The paper does not test whether spending the same bits on the codec itself (more codebooks or a higher-bitrate setting) would recover tone as well.

- There is no listening test. Perceptual quality rests on UTMOS (deltas reported in text only), and the authors list formal perceptual evaluation as future work.
- dTER depends on ASR transcripts and tone-extraction tools for each language. The differential design removes some systematic ASR error, but the metric is not checked against human tone judgments.
- Training data are about 6 hours per language and the method is tested on three languages. Mandarin is excluded by design, so behaviour on high-resource tonal languages and on languages with other tone systems is untested.
- WORLD Harvest F0 extraction (RTF 0.28) dominates runtime. The authors argue that a faster extractor would suffice because the 4-bit bins are about 260 cents wide, but they do not test one. Streaming use and integration with speech language models are left open.
- The fine-tuning comparison and the ablation use only EnCodec, the codec with the largest baseline F0 error on Hokkien and Cantonese, so the size of the gap on stronger codecs is unknown.

## Wiki Connections

- [[neural-codec|Neural Audio Codec]] — Adds a removable pitch-injection adapter to frozen codecs and shows that low-bitrate codecs lose lexical tone in tonal languages.
- [[2210.13438|EnCodec]] — Frozen host codec with the largest baseline F0 error on Hokkien and Cantonese and the largest average PIRA gains; also the base for the fine-tuning comparison and ablations.
- [[2306.06546|DAC (Improved RVQGAN)]] — Frozen multi-codebook host codec (16 kHz variant), where PIRA cuts dTER by 28.1% on average.
- [[2410.00037|Moshi (Mimi codec)]] — The Mimi codec introduced with Moshi is a frozen 12.5 Hz host codec, where PIRA gives its smallest average dTER reduction (24.8%).
- [[2408.16532|WavTokenizer]] — Frozen single-codebook host codec, where PIRA cuts dTER by 38.9% on average.
- [[2409.05377|BigCodec]] — Frozen single-codebook host codec at 1.04 kbps, where PIRA cuts dTER by 30.0% on average.
- [[2601.12205|Do Neural Codecs Generalize?]] — Cited as evidence that codecs are trained mostly on non-tonal languages and that Mandarin is well represented, which motivates the language choice.
- [[2510.25566|PitchFlower]] — Pitch-controllable codec that needs full retraining; the authors cite it as the reason such methods cannot be plug-in baselines.
- [[interspeech-2025-0347|PeriodCodec]] — Another pitch-controllable codec built by retraining, contrasted with PIRA's frozen-codec setting.
