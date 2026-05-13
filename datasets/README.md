# Evaluation Datasets

This directory contains physical copies of the exact evaluation subsets used by
the target-speaker ASR experiments documented in the root README.

## Libri2Mix / L2M

- Local path: `datasets/l2m/wav16k/max/test`
- Source audio root: `/home3/adnan/data/TS_ASR/libri2mix/LibriMix/downloaded_data/Libri2Mix/wav16k/max/test`
- Source TextGrid root: `/home3/adnan/DICOW/mt-asr-data-prep/testset_tse/l2m/textgrid`
- Selection rule: first 3000 sorted `mix_clean/*.wav` files, excluding the extra `resampled.wav`
- Expected local files:
  - `mix_clean/*.wav`: 3000 mixed audios
  - `s1/*.wav`: 3000 speaker-one enrollment/source audios
  - `s2/*.wav`: 3000 speaker-two enrollment/source audios
  - `textgrid/*.TextGrid`: 3000 references
  - `manifest.jsonl`: 3000 rows

Each `manifest.jsonl` row has `session_id`, `sample_rate`, `mix_clean`, `s1`,
`s2`, and `textgrid` fields. Paths are relative to the repo root.

### L2M Enrollment Selection

The L2M runs used two different enrollment conventions:

- Enrollment-conditioned DiCoW used the mixture-aligned clean source as the
  enrollment audio: `s1/<mix_id>.wav` for `target_side=s1` and `s2/<mix_id>.wav`
  for `target_side=s2`. This is the mapping captured by
  `datasets/l2m/wav16k/max/test/manifest.jsonl`.
- SoloSpeech + Whisper used a different clean utterance from the same target
  speaker. The copied maps are:
  - `datasets/l2m/solospeech_enrollment_map_streaming.csv`
  - `datasets/l2m/solospeech_enrollment_map_nonstreaming.csv`

The SoloSpeech maps have 6000 target-trial rows with `mix_id`,
`target_speaker_id`, `target_side`, `current_utt_id`, `enroll_utt_id`,
`enroll_wav`, and `selection_rule`. The observed `selection_rule` is
`lexicographically_first_alternate_utt`: for each target speaker, choose the
lexicographically first utterance by that speaker that is not the utterance in
the evaluated mixture. These alternate enrollment WAV paths point to the source
Libri2Mix `wav16k/min/test` tree used by the SoloSpeech runs.

## AMI Target-Speaker Subset

- Local path: `datasets/ami/target_speaker_subset`
- Source root: `/home3/adnan/repos/DiariZen/AMI_dataset`
- Expected local files:
  - `mixed_audio/<meeting>/<meeting>.Array1-01.wav`: 7 mixed audios
  - `target_speaker_audio/<meeting>/<target>_enroll.wav`: 9 target enrollments
  - `target_speaker_transcription/<meeting>/<meeting>_transcription.TextGrid`: 7 references
  - `manifest.jsonl`: 9 rows

Evaluated target cases:

| Target | Meeting | Speaker |
|---|---|---|
| `EN2002a_B` | `EN2002a` | `B` |
| `EN2002b_B` | `EN2002b` | `B` |
| `EN2002d_C` | `EN2002d` | `C` |
| `ES2004a_C` | `ES2004a` | `C` |
| `ES2004a_D` | `ES2004a` | `D` |
| `ES2004b_A` | `ES2004b` | `A` |
| `ES2004b_C` | `ES2004b` | `C` |
| `ES2004c_C` | `ES2004c` | `C` |
| `ES2004d_D` | `ES2004d` | `D` |

Each `manifest.jsonl` row has `target_id`, `meeting_id`, `speaker`,
`sample_rate`, `mixed_audio`, `enrollment_audio`, and `reference_textgrid`
fields. Paths are relative to the repo root.

## Regeneration

Run from the repo root:

```bash
python3 scripts/materialize_evaluation_datasets.py
```

The script validates all required source files before copying each dataset and
regenerates both manifests deterministically. Use `--overwrite` to refresh
already-copied files. The copied datasets are approximately 2.7 GB on disk.
