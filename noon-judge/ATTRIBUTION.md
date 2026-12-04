# noon-judge v3 — Quran ikhfa (hidden-nun) judge

`noon_judge6_v3.int8.onnx` (4.8 MB, int8): a small (2.5 M parameters) Conformer model trained for the Mushaf
Al-Tilawa app. Input: 6 s of 16 kHz mono audio (`wav`, shape [1, 96000]). Output: per 40 ms frame, log-probabilities of
5 classes — other, clear nun (ن), hidden nun / ghunna (ں), meem (م), hidden meem (۾). The app judges an ikhfa site
by the clear share ن/(ن+ں) around it (threshold 0.52).

**Licence:** MIT (`LICENSE`).

**How it was made (knowledge distillation; no labels from any closed model):**

| Source | Role | Licence |
|---|---|---|
| [uabbas79/quran-phoneme-w2v-bert](https://huggingface.co/uabbas79) v4.2 | teacher: its frame-level phoneme posteriors were the training targets | MIT |
| [obadx/muaalem-annotated-v3](https://huggingface.co/datasets/obadx/muaalem-annotated-v3) | training audio (published recitations) | MIT |
| recitations recorded through the app's microphone by its developer | extra training audio (not published), labelled by the same teacher | — |

The teacher was itself trained on muaalem-annotated-v3 (MIT), [tarteel-ai/tlog](https://huggingface.co/datasets/tarteel-ai/tlog)
(CC-BY-4.0) and [fawazahmed0/quran-audio](https://huggingface.co/datasets/fawazahmed0/quran-audio) (CC0) — with thanks to
their authors.

**Measured (2026-12):** expert recitation ~1 % of ikhfa sites flagged; QDat learner recordings: about half of the
experts' ikhfa errors caught. It misses a share of short ghunna: a silent judge does not mean a correct reading.

sha256: 301adf2b25fda24dd010c92a2de829c676245e011a15373c80803138a4689e66
