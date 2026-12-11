# i7-judge — Quran recitation judge (phonemes + qalqala)

- `i7q.f16w.onnx` (47 MB, fp16 weights): a Conformer student (12 blocks, d=256) trained for the Mushaf Al-Tilawa app.
  Input: 16 kHz mono audio. Outputs per 40 ms frame: `logp` — phoneme log-probabilities (CTC, quran-transcript
  phoneme script) — and `qal` — probability that a qalqala letter is released (from a small qalqala branch).
- `i7_ref.json` (4 MB): per-ayah reference for Hafs (phoneme ids, tajweed class of each phoneme, word index),
  built with obadx/quran-transcript (MIT) and the app's own tajweed rules.
- `i7_ref_warsh.json`, `i7_ref_qalun.json` (4 MB each): the same reference for the Warsh and Qaloun readings, built
  from the app's own Warsh/Qaloun tajweed data (Qaloun's separated madd kept at its shortest valid length, two counts).
- `i7qe.f16w.onnx` (53 MB): the same model (identical `logp` and `qal`) with two more outputs for letter / vowel
  mistakes: `hx` (last block's hidden states) and `hb` (a small error branch: its own copy of the last two blocks).
- `errhead.onnx` (1.4 MB) + `errhead.json`: two per-phoneme mistake heads and their word-level calibration
  (quantile tables, threshold). A word is flagged when its combined score passes the threshold.

The app uses them to judge ghunna, izhar, madd and ayah-end qalqala, to notice a word read in place of another,
and to point at a wrong letter or vowel in a word.

**Licence:** CC BY-NC 4.0 (`LICENSE`).

**How it was made** (knowledge distillation and fine-tuning; no labels or outputs from any closed model):

| Source | Role | Licence |
|---|---|---|
| [obadx/muaalem-annotated-v3](https://huggingface.co/datasets/obadx/muaalem-annotated-v3) | training audio (published recitations) | MIT |
| [obadx Muaalem v3.2](https://huggingface.co/obadx) | teacher: phoneme and qalqala posteriors | MIT |
| [uabbas79/quran-phoneme-w2v-bert](https://huggingface.co/uabbas79) | teacher (agreement filter on learner audio) | MIT |
| [yazinsai/tilawa](https://huggingface.co/yazinsai) | teacher (agreement filter on learner audio) | CC BY 4.0 |
| [tarteel-ai/tlog](https://huggingface.co/datasets/tarteel-ai/tlog) | learner phone recitations (sample) | CC BY 4.0 |
| [MuazAhmad7 Surah al-Ikhlas labelled dataset](https://data.mendeley.com/datasets/sxtmmr6mvk) | learner recitations with expert-marked mistakes | CC BY 4.0 |
| [IqraEval](https://huggingface.co/IqraEval) Iqra_train / Iqra_TTS / Iqra_Extra | recitations with marked mistakes (also the error branch and heads) | CC BY-NC 4.0 |
| [obadx/quran-transcript](https://github.com/obadx/quran-transcript) | phoneme script and reference | MIT |
| recitations recorded through the app by its developer and his son | extra training audio (not published) | — |

With thanks to all their authors.

**Measured (2026-12):** Husary/Hudhaify studio recitation — about 1 % of izhar sites flagged; qalqala at a stop on
QDat learner clips: 90 % of omissions caught, 7 % of proper ones flagged; a word read in place of another: about 3 in 4
caught on a synthetic memorization test; letter / vowel mistakes on QuranMB learner clips: about 1 in 4 mistaken
words caught with about 3 % of correct words flagged. A silent judge does not mean a correct reading.

sha256:
- i7q.f16w.onnx  432b4961c0e9e6bc10c4336a2baa26a73306507abb17ec49a56e6dbb3009063a
- i7_ref.json    80feb8c6eacfcbf6e747df7cf7beb3a58d350a8580c6faaf5b9853451bb9f0c4
- i7qe.f16w.onnx f02a4d02b5bd2e375cd7560ce35bba14f167017fd6300985833d90e419503052
- errhead.onnx   2ae08779cf356875f0590cddda0b7628fd8383cdebc356eb7193bb2ba266beb6
- errhead.json   4f5148efa1909f4fbf645b8ddc15242cbac69d9bb74c94a18d7ba4a1fa125805
