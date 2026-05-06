# Target-Speaker ASR Evaluation Methods

This repo documents the target-speaker ASR experiments run across Libri2Mix and AMI, including method code paths, dataset paths, scoring paths, output artifacts, and the current comparison tables. It also contains local copies of the transcript hypotheses, references, summaries, and debug outputs from the completed runs under `artifacts/`.

## Repositories

| Component | Path | Notes |
|---|---|---|
| Target Speaker DiCoW | `/home3/adnan/DICOW/Target_Speaker_DiCoW` | Main working repo for DiCoW, online DiCoW, L2M scripts, AMI online DiCoW, and SoloSpeech wrappers. |
| DiariZen | `/home3/adnan/repos/DiariZen` | Used for AMI target STNO and offline DiariZen target-speaker runs. |
| SoloSpeech | `/home3/adnan/repos2/SoloSpeech` | Used as target-speaker separation front-end with Whisper ASR. |
| scoring_dicow | `/home3/adnan/DICOW/scoring_dicow` | Used for corrected L2M enrollment-conditioned DiCoW scoring against TextGrid references. |

## Dataset Details

| Dataset | Evaluated Split / Subset | Mixed Audio Path | Reference Path | Enrollment Path | Sample Rate | Audios Evaluated | Speakers / Target Trials |
|---|---|---|---|---|---:|---:|---:|
| Libri2Mix | `wav16k/max/test`, first 3000 sorted mixtures | `/home3/adnan/data/TS_ASR/libri2mix/LibriMix/downloaded_data/Libri2Mix/wav16k/max/test/mix_clean` | `/home3/adnan/DICOW/mt-asr-data-prep/testset_tse/l2m/textgrid` | `s1`: `/home3/adnan/data/TS_ASR/libri2mix/LibriMix/downloaded_data/Libri2Mix/wav16k/max/test/s1`; `s2`: `/home3/adnan/data/TS_ASR/libri2mix/LibriMix/downloaded_data/Libri2Mix/wav16k/max/test/s2` | 16000 Hz | 3000 scored mixtures | 6000 target trials, 2 speakers per mixture |
| AMI target-speaker subset | 7 mixed files / 9 target enrollments | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_transcription` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio` | 16000 Hz | 7 mixed files | 9 target-speaker cases |

### AMI Target Cases

The AMI subset used the same 9 target-speaker cases from the DiariZen target STNO run:

| Target | Mixed Audio | Enrollment Audio |
|---|---|---|
| `EN2002a_B` | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio/EN2002a/EN2002a.Array1-01.wav` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio/EN2002a/EN2002a_B_enroll.wav` |
| `EN2002b_B` | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio/EN2002b/EN2002b.Array1-01.wav` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio/EN2002b/EN2002b_B_enroll.wav` |
| `EN2002d_C` | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio/EN2002d/EN2002d.Array1-01.wav` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio/EN2002d/EN2002d_C_enroll.wav` |
| `ES2004a_C` | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio/ES2004a/ES2004a.Array1-01.wav` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio/ES2004a/ES2004a_C_enroll.wav` |
| `ES2004a_D` | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio/ES2004a/ES2004a.Array1-01.wav` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio/ES2004a/ES2004a_D_enroll.wav` |
| `ES2004b_A` | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio/ES2004b/ES2004b.Array1-01.wav` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio/ES2004b/ES2004b_A_enroll.wav` |
| `ES2004b_C` | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio/ES2004b/ES2004b.Array1-01.wav` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio/ES2004b/ES2004b_C_enroll.wav` |
| `ES2004c_C` | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio/ES2004c/ES2004c.Array1-01.wav` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio/ES2004c/ES2004c_C_enroll.wav` |
| `ES2004d_D` | `/home3/adnan/repos/DiariZen/AMI_dataset/Mixed_audio/ES2004d/ES2004d.Array1-01.wav` | `/home3/adnan/repos/DiariZen/AMI_dataset/Target_speaker_audio/ES2004d/ES2004d_D_enroll.wav` |

## Method Inventory

| Method | Code / Script Path | Description |
|---|---|---|
| Offline DiCoW / DiariZen final reassigned | `/home3/adnan/DICOW/Target_Speaker_DiCoW` | Full-audio DiCoW-style run with final speaker reassignment/permutation scoring. This is the low-WER L2M baseline. |
| Streaming STNO leaky | `/home3/adnan/repos/DiariZen/diarizen/ami_target_stno_eval.py`; L2M artifacts under Target Speaker DiCoW output | Uses target STNO masks with offline/leaky access to diarization or target information, then ASR. |
| Streaming STNO no-leak | `/home3/adnan/repos/DiariZen/diarizen/ami_target_stno_eval.py` | Non-leaky streaming STNO AMI variant. |
| Enrollment-conditioned offline DiCoW | `/home3/adnan/DICOW/Target_Speaker_DiCoW/evaluate_libri2mix_dicow_online.py`; `/home3/adnan/DICOW/Target_Speaker_DiCoW/run_ami_target_dicow_offline.py` | Runs full-audio target enrollment-conditioned DiCoW once per target speaker. |
| Enrollment-conditioned online DiCoW | `/home3/adnan/DICOW/Target_Speaker_DiCoW/online_target_dicow.py`; `/home3/adnan/DICOW/Target_Speaker_DiCoW/evaluate_libri2mix_dicow_online.py`; `/home3/adnan/DICOW/Target_Speaker_DiCoW/run_ami_target_dicow_online.py` | Simulated online chunked DiCoW using Silero VAD chunking and per-chunk target-speaker acceptance. |
| SoloSpeech + Whisper | `/home3/adnan/DICOW/Target_Speaker_DiCoW/run_ami_solospeech_whisper_medium.py`; L2M SoloSpeech scripts under `/home3/adnan/DICOW/Target_Speaker_DiCoW/output/libri2mix_solospeech_whisper` | Uses SoloSpeech target separation and Whisper ASR. AMI used Whisper medium. |

## Output Artifacts

| Dataset | Method | Output Directory | Main Files |
|---|---|---|---|
| L2M | Offline DiCoW / DiariZen final reassigned | `artifacts/l2m/offline_dicow_final_reassigned` | `run_summary.json`, `hypothesis_multi_reassigned.jsonl`, `speaker_assignment_debug.json`, `cpwer_average.norm.json`, `tcpwer_average.norm.json`, `der_summary.json` |
| L2M | Streaming STNO leaky | `artifacts/l2m/streaming_stno_leaky` | `aggregate_summary.json`, `comparison_table.json`, `comparison_table.md`, `streaming_corrected/l2m/run_summary.json` |
| L2M | Enrollment-conditioned offline DiCoW | `artifacts/l2m/enrollment_conditioned_dicow_max/offline` | `offline_predictions.csv`, `run_summary.json`, `manifest_mix_clean.txt`, `threshold_sweep.json` |
| L2M | Enrollment-conditioned online DiCoW | `artifacts/l2m/enrollment_conditioned_dicow_max/online` | `online_predictions.csv`, `run_summary.json`, `chunk_debug.jsonl`, `manifest_mix_clean.txt`, `threshold_sweep.json` |
| L2M | Enrollment-conditioned DiCoW scoring | `artifacts/l2m/enrollment_conditioned_dicow_max` | `scoring_wer_comparison.json`, `scoring_dicow_offline/metric_summary_normalized.json`, `scoring_dicow_online/metric_summary_normalized.json` |
| L2M | SoloSpeech + Whisper | `artifacts/l2m/solospeech_whisper_meeteval_norm` | `summary.json` |
| AMI | Offline DiariZen target STNO | `artifacts/ami/diarizen_target_stno_20260413_163650/offline_diarizen` | `summary.json`, `per_target_metrics.csv`, `hypothesis_multi.jsonl`, `reference_multi.jsonl` |
| AMI | Streaming STNO leaky | `artifacts/ami/diarizen_target_stno_20260413_163650/streaming_leaky_stno` | `summary.json`, `per_target_metrics.csv`, `hypothesis_multi.jsonl`, `reference_multi.jsonl` |
| AMI | Streaming STNO no-leak | `artifacts/ami/diarizen_target_stno_20260413_163650/streaming_no_leak_stno` | `summary.json`, `per_target_metrics.csv`, `hypothesis_multi.jsonl`, `reference_multi.jsonl` |
| AMI | Offline DiCoW enrollment-conditioned | `artifacts/ami/offline_dicow_enrollment_conditioned_same9` | `run_summary.json`, `offline_predictions.csv`, `hypothesis_multi.jsonl` |
| AMI | Online DiCoW enrollment-conditioned | `artifacts/ami/online_dicow_same9_thr035` | `run_summary.json`, `online_predictions.csv`, `chunk_debug.jsonl` |
| AMI | SoloSpeech + Whisper medium | `artifacts/ami/solospeech_whisper_medium_same9` | `run_summary.json`, `predictions.csv`, `targets/*.json` |

Original source directories are preserved in the path names and in the copied manifests where available. The local `artifacts/` copies are intended to make this repo self-contained for comparing transcripts and metrics without re-reading the original experiment output directories.

## L2M Comparison

Metrics are normalized. For L2M, `cpWER` is the main apples-to-apples speaker-permuted metric when speaker labels may differ.

| Method | WER | cpWER | tcpWER | DER | Notes |
|---|---:|---:|---:|---:|---|
| Offline DiCoW / DiariZen final reassigned | 18.47 | 14.78 | 14.79 | 6.71 | Old low-WER max/test run with final speaker reassignment. |
| Streaming STNO leaky, corrected | 22.79 | 19.48 | 19.53 | 5.30 | Corrected streaming STNO aggregate. |
| Enrollment-conditioned offline DiCoW | 44.15 | 12.51 | 69.15 | 100.00 | Scored with `scoring_dicow`; tcpWER/DER are not reliable because timestamped target segments are not preserved. |
| Enrollment-conditioned online DiCoW | 42.27 | 19.22 | 72.77 | 100.00 | Scored with `scoring_dicow`; compare cpWER, not tcpWER/DER. |
| SoloSpeech + Whisper, non-streaming | 25.87 | 25.93 | N/A | N/A | From meeteval-normalized SoloSpeech summary. |
| SoloSpeech + Whisper, streaming | 26.00 | 26.03 | N/A | N/A | From meeteval-normalized SoloSpeech summary. |

## AMI Comparison

AMI here is the 7 mixed file / 9 target-speaker subset. These are single-target WER evaluations, so cpWER is not reported.

| Method | Micro WER | Macro WER | Micro tcpWER | Macro tcpWER | Notes |
|---|---:|---:|---:|---:|---|
| Offline DiariZen target STNO | 31.48 | 33.01 | 32.95 | 34.64 | Full/offline target STNO baseline. |
| Offline DiCoW enrollment-conditioned | 31.22 | 32.69 | N/A | N/A | Full-audio enrollment-conditioned DiCoW, 9/9 targets completed. |
| Streaming STNO leaky | 34.78 | 36.17 | 36.24 | 37.81 | Leaky streaming STNO; uses target masks then ASR. |
| Streaming STNO no-leak | 114.69 | 118.74 | 128.68 | 131.34 | Non-leaky AMI streaming STNO variant. |
| Online DiCoW enrollment-conditioned | 43.24 | 45.22 | N/A | N/A | Threshold `0.35`, 9/9 targets completed. |
| SoloSpeech + Whisper medium | 144.48 | 158.45 | N/A | N/A | Completed 9/9 targets; also reported micro CER 124.41 and macro CER 138.30. |

## Scoring Notes

- L2M enrollment-conditioned offline/online max runs were scored using `/home3/adnan/DICOW/scoring_dicow`.
- The corrected L2M enrollment-conditioned runs used max/test audio and max/test enrollments, avoiding the previous min/max mismatch.
- For L2M online DiCoW, `tcpWER` and `DER` are not meaningful because the chunked target-enrollment output does not preserve reliable target timestamps. Use `cpWER` for comparison.
- AMI 7/9 target-speaker runs are scored as target-specific WER/macro-WER. cpWER is not used because each scored item has a single intended target speaker rather than a multi-speaker transcript requiring permutation.
- Micro WER aggregates all target words before computing WER, so longer files dominate. Macro WER averages per-target WER, so each target case has equal weight.
