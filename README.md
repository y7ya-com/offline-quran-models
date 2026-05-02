# offline-quran models

ggml whisper checkpoints for the offline-quran app. Converted from
[tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran)
(Apache-2.0) via [whisper.cpp v1.8.4](https://github.com/ggml-org/whisper.cpp).

## Releases

See `whisper-base-ar-quran-v1` for fp16 (~148 MB) and q5_1 (~57 MB) bins
plus SHA256SUMS.

## Conversion

`scripts/convert-tarteel.sh` in the app repo. Patches `config.json` max_length
to 448 to align with max_target_positions (whisper.cpp issues #1866 / #2778).
