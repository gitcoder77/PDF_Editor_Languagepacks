# Language packs for PDF Reader & Converter

Text-recognition (OCR) language packs that the PDF Reader & Converter app downloads when a user chooses a language in its settings.

The files are Tesseract trained data, published here **unchanged** from the Tesseract project:

| Release | Source | Commit | Packs |
|---|---|---|---|
| `tessdata-fast-87416418` | [tesseract-ocr/tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast) | `87416418657359cb625c412a48b6e1d6d41c29bd` | 163 |
| `tessdata-best-e12c65a9` | [tesseract-ocr/tessdata_best](https://github.com/tesseract-ocr/tessdata_best) | `e12c65a915945e4c28e237a9b52bc4a8f39a0cec` | 162 |

Script models (the `script/` folder upstream) are renamed `script-<Name>.traineddata`, because release file names can't contain a slash.

## Licence

The trained data is licensed under the Apache License, Version 2.0, by its authors. Each release includes the licence text (`LICENSE.txt`) and a notice naming the source and commit (`NOTICE.txt`).

## Checking a file

Each release has `SHA256SUMS.txt`. The app checks every download against the size and SHA-256 recorded in the app itself, and doesn't use a file that doesn't match.
