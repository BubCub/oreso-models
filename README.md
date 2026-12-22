# Oreso models

Model files the Oreso app downloads when someone first needs them. Everything runs on the phone.

| Release | Files | Source | Licence |
|---|---|---|---|
| `ocr-2026-12-22` | Text recognition for Latin, Devanagari, Arabic, Cyrillic, Greek, Korean, Tamil, Telugu, Thai, Chinese and Japanese scripts (PP-OCRv5 mobile, ONNX) | [PaddlePaddle on Hugging Face](https://huggingface.co/PaddlePaddle), unchanged | Apache-2.0 (`LICENSE`) |
| `translate-2026-12-22` | Translation between English and 22 Indian languages (IndicTrans2 distilled 200M, int8, repacked) | [AI4Bharat](https://huggingface.co/ai4bharat) | MIT (text in the release) |
| `translate-2026-12-22` | Translation between English and 29 other languages (Firefox translation models, unmodified) | [Mozilla](https://github.com/mozilla/translations) | MPL-2.0 (text in the release) |

Each release has a `SHA256SUMS`.
