# L2M Evaluation Setup for SoloSpeech+ASR

## Dataset Parameters

| Parameter | Value | Notes |
|---|---|---|
| **Source corpus** | Libri2Mix | Derived from LibriSpeech via the LibriMix recipe |
| **n_src** | **2** | Each mixture contains exactly two overlapping speakers |
| **Sample rate** | **16 kHz** | Path: `wav16k`; manifest confirms `sample_rate: 16000` |
| **Mode** | **`max`** (mixture), **`min`** (enrollment) | Mixtures come from `wav16k/max/test`; SoloSpeech enrollment WAVs come from `wav16k/min/test` |
| **Type** | **`mix_clean`** | Only clean-overlap mixtures are used (no `mix_both`, no `mix_single`, no noise) |
| **Evaluation split** | `test` | 3000 mixtures (first 3000 sorted `mix_clean/*.wav`) |
| **Number of mixtures** | **3,000** | Confirmed by `manifest.jsonl` and WAV file count |
| **Target trials** | **6,000** | 2 speakers × 3,000 mixtures |

## Local Dataset Structure

```
datasets/l2m/wav16k/max/test/
├── manifest.jsonl       ← 3000 rows, each with mix_clean/s1/s2/textgrid paths
├── mix_clean/           ← 3000 .wav files (the overlapped mixture audio)
├── s1/                  ← 3000 .wav files (clean source, speaker 1)
├── s2/                  ← 3000 .wav files (clean source, speaker 2)
└── textgrid/            ← 3000 .TextGrid files (reference transcripts)
```

### Libri2Mix mixture types available in the source (for context)

The full Libri2Mix `wav16k/max/test` source tree also contains `mix_both/` and
`noise/`, but **only `mix_clean`** is used in this evaluation.

```
Libri2Mix/wav16k/max/test/
├── mix_both/       ❌ exists but not used
├── mix_clean/      ✅ used (3000 files copied locally)
├── noise/          ❌ not used
├── s1/             ✅ clean source speaker 1
└── s2/             ✅ clean source speaker 2
```

---

## SoloSpeech Enrollment Selection (Different from DiCoW)

### DiCoW enrollment (for comparison) — ⚠️ NOT the same as SoloSpeech

DiCoW uses the **mixture-aligned clean source** as enrollment — this is
completely different from SoloSpeech's enrollment:

| Aspect | DiCoW | SoloSpeech |
|---|---|---|
| Which utterance? | **Same** utterance as in the mixture | **Different** utterance by same speaker |
| Source mode | `max/test` (same as mixture) | `min/test` (different) |
| Audio type | Clean isolated source (`s1`/`s2`) | Mixture with a different interferer |
| Enrollment map | `datasets/l2m/wav16k/max/test/manifest.jsonl`
  (via `s1`/`s2` fields) | `datasets/l2m/solospeech_enrollment_map_{streaming,nonstreaming}.csv` |

**Concretely:** For mixture `1089-134686-0000_121-127105-0031` targeting speaker 1089:

- **DiCoW** enrollment = `max/test/s1/1089-134686-0000_121-127105-0031.wav`
  — the *same* utterance `1089-134686-0000`, just isolated cleanly
- **SoloSpeech** enrollment = `min/test/s2/2300-131720-0010_1089-134686-0001.wav`
  — a *different* utterance `1089-134686-0001` of speaker 1089, mixed against a different speaker

### SoloSpeech enrollment

SoloSpeech uses a **different utterance from the same speaker**, never the one
that appears in the mixture. The rule is **`lexicographically_first_alternate_utt`**:

> Among all utterances by that target speaker in the Libri2Mix dataset, pick
> the lexicographically smallest utterance ID that is **not** the utterance
> appearing in the current mixture.

Enrollment WAVs come from the **`wav16k/min/test`** tree (a different mode) and
are themselves **mixture files** — the target speaker's alternate utterance is
mixed against a *different* interferer.

The two enrollment maps are stored at:

```
datasets/l2m/solospeech_enrollment_map_streaming.csv
datasets/l2m/solospeech_enrollment_map_nonstreaming.csv
```

Each has **6001 lines** (header + 6000 target trials: 2 speakers × 3000 mixtures).

### Visual walkthrough

Take one row from the enrollment map:

```
mix_id = "1089-134686-0000_121-127105-0031"
target_speaker_id = 1089
target_side = s1
current_utt_id = "1089-134686-0000"     ← the speaker-1089 utterance IN the mixture
enroll_utt_id  = "1089-134686-0001"     ← a DIFFERENT utterance by speaker 1089
```

#### Step 1 — The mixture to transcribe

```
┌───────────────────────────────────────────────────────────────┐
│          max/test/mix_clean/1089-134686-0000_121-127105-0031  │
│                                                               │
│   ┌──────────────────┐          ┌──────────────────┐          │
│   │  Speaker 1089     │          │  Speaker 121      │          │
│   │  utterance:       │          │  utterance:       │          │
│   │  1089-134686-0000 │  mixed   │  121-127105-0031  │          │
│   │  (side s1)        │ ═══════► │  (side s2)        │          │
│   └──────────────────┘          └──────────────────┘          │
│                                                               │
│   Goal: transcribe only speaker 1089                           │
└───────────────────────────────────────────────────────────────┘
```

#### Step 2 — Finding the enrollment utterance

Speaker 1089 has multiple utterances in Libri2Mix. Sorted lexicographically:

```
1089-134686-0000      ← ❌ this ONE is in the mixture → skip
1089-134686-0001      ← ✅ first alternate → USE THIS AS ENROLLMENT
1089-134686-0002
1089-134686-0003
1089-134686-0004
...
```

#### Step 3 — The enrollment WAV (from min/test)

```
enroll_wav = /home3/adnan/data/TS_ASR/libri2mix/.../
             wav16k/min/test/
             s2/2300-131720-0010_1089-134686-0001.wav
                                                      ▲
                                        different utterance (0001)
                                        of speaker 1089, on side s2
                                        in this min-mode mixture
```

This is itself a **mixture** from the `min/test` set where speaker 1089
(utterance `1089-134686-0001`) is mixed against speaker 2300 (utterance
`131720-0010`). SoloSpeech uses this as a reference to extract a speaker
embedding.

#### Step 4 — Complete picture

```
         MIXTURE TO TRANSCRIBE (max/test)
         ┌──────────────────────────────────────┐
         │  Speaker 1089  │  Speaker 121         │
         │  utt: 0000     │  utt: 0031           │
         └──────┬───────────────────────────────┘
                │
                │  "I need to find speaker 1089's voice"
                │
                ▼
         ENROLLMENT (min/test)
         ┌──────────────────────────────────────┐
         │  Speaker 2300  │  Speaker 1089        │
         │  utt: 0010     │  utt: 0001  ← diff!  │
         └──────────────────────────────────────┘
                │
                │  SoloSpeech extracts embedding of speaker 1089
                │  from this reference mixture, then uses it to
                │  separate speaker 1089 from the target mixture.
                ▼
         SEPARATED SPEAKER 1089 → Whisper ASR
```

### Why this matters

- **DiCoW** enrollment = clean source of the *same* utterance (easier, less realistic)
- **SoloSpeech** enrollment = a *different* utterance, from a *different* mixture,
  in *min* mode (more challenging, more realistic — you don't need the clean
  version of the speech you're transcribing)

This explains why SoloSpeech's WER on L2M is higher (25.87% non-streaming /
26.00% streaming) compared to enrollment-conditioned DiCoW's cpWER of 12.51%
(offline) / 19.22% (online) — the enrollment task is fundamentally harder.

---

## L2M Evaluation Results

All metrics below are on the same 3000-mixture `wav16k/max/test` subset of
Libri2Mix. `cpWER` is the primary apples-to-apples comparison metric since it
handles speaker-label permutation. (Source: root `README.md`.)

| Method | WER | cpWER | tcpWER | DER | Notes |
|---|---:|---:|---:|---:|---|
| Offline DiCoW / DiariZen final reassigned | 18.47 | 14.78 | 14.79 | 6.71 | Full-audio DiCoW-style run with final speaker reassignment. Low-WER baseline. |
| Streaming STNO, corrected | 22.79 | 19.48 | 19.53 | 5.30 | Corrected streaming STNO aggregate. |
| Enrollment-conditioned **offline** DiCoW | 44.15 | **12.51** | 69.15 | 100.00 | Uses mixture-aligned clean source as enrollment (same utterance). Scored with scoring_dicow. tcpWER/DER not reliable. |
| Enrollment-conditioned **online** DiCoW | 42.27 | **19.22** | 72.77 | 100.00 | Same enrollment as above, but chunked online. Compare cpWER only. |
| **SoloSpeech + Whisper, non-streaming** | 25.87 | **25.93** | N/A | N/A | Uses a *different* same-speaker utterance as enrollment (lexicographically first alternate). |
| **SoloSpeech + Whisper, streaming** | 26.00 | **26.03** | N/A | N/A | Same enrollment as non-streaming; chunked processing. |

### Key observations

1. **DiCoW offline** achieves the best cpWER (12.51%) because its enrollment is
   the clean isolated version of the *exact same utterance* being evaluated.
2. **SoloSpeech** (25.9% cpWER) is worse than DiCoW offline (12.51%) but better
   than DiCoW online (19.22%) on WER — however the enrollment tasks are not
   comparable: SoloSpeech uses a harder, more realistic enrollment.
3. The gap between **DiCoW offline** (12.51% cpWER) and **DiCoW online**
   (19.22% cpWER) reflects the cost of chunked processing.
4. **SoloSpeech's streaming vs non-streaming** difference is negligible
   (25.93% vs 26.03% cpWER), suggesting chunking doesn't hurt SoloSpeech much.
