# Sotto Evaluation Dataset

Public 30-clip evaluation set used for the Sotto v0.1.2 local speech-to-text benchmarks.

## Contents

| Path | Description |
| :--- | :--- |
| `golden_clips.jsonl` | 30-clip manifest with reference transcripts, error notes, audio parameters, and SHA-256 hashes |
| `clips/*.wav` | 30 single-channel 16 kHz 16-bit PCM WAV clips (24.9 MB, 816.52 s total) |
| `reports/*.json` | Raw `sotto-eval` benchmark outputs for the recorded runs |
| `LICENSE-MIT`, `LICENSE-APACHE` | Dual license for the dataset |

## Reproduce the benchmark

Requires the [Sotto](https://github.com/criticalstrike18/sotto) repo and its local model artifacts (`parakeet-tdt-0.6b-v2`, FP16, `TensorRT-RTX`).

```bash
# From the Sotto repo root. desktop/evals/ is gitignored.
git clone https://github.com/criticalstrike18/sotto-evals.git desktop/evals

cargo run --manifest-path desktop/Cargo.toml --release --bin sotto-eval -- \
  --dataset=desktop/evals/golden_clips.jsonl --trim-between
```

The benchmark numbers in the Sotto README (`34.08x–35.14x` RTFx, `3.65%` raw-strict WER, `2.52%` CER) were measured on an NVIDIA RTX 3050 Laptop GPU (4 GB VRAM) running Windows 11 with Sotto v0.1.2.

## Provenance and scope

- All 30 clips are original English dictation by the Sotto author, recorded through Sotto's `headset_always_on` capture mode while discussing development and testing the app.
- Each line in `golden_clips.jsonl` includes `id`, `wav_relpath`, `sha256`, `duration_ms`, `kind`, `target_app`, pre-AGC audio levels, `baseline_raw`/`baseline_clean` (model output), `reference_raw`/`reference_clean` (human-checked reference), and `error_notes`.
- Every WAV is 16 kHz mono PCM with only `fmt ` and `data` chunks; the SHA-256 in the manifest matches the file on disk.
- This repository contains only the 30 curated evaluation clips and benchmark reports. Telemetry logs, local paths, and the other development recordings from the private telemetry archive are **not** included.

## Licensing

Released under the same dual license as Sotto: **MIT OR Apache-2.0**. See `LICENSE-MIT` and `LICENSE-APACHE`.
