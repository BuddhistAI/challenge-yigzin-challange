# Yigzin Challange

Yigzin is OCR in Tibetan. This challenge uses the BDRC Yigzin Benchmark, an open set of 472 hand-transcribed Tibetan page images with Unicode ground truth. The pages cover a wide range of materials: manuscripts, woodblock prints, typewritten pages, and modern digital fonts. They include both Uchen and Ume scripts and their style families, such as Pedri, Gyuyig, Druma, Tsugdri and Danyig. Every page is tagged with its period, rarity and legibility, so you can see where a model does well and where it struggles. Submissions are scored by Character Error Rate (CER), averaged across all pages, after the text is normalized with botok. The transcriptions and metadata are released under CC0, and the benchmark is meant to push Tibetan OCR forward across the full variety of Tibetan writing.

- Category: OCR
- Scorer: Character Error Rate (CER) (`cer`), lower is better
- Scorer parameters: `{"language": "bo"}`
- Scored with buddhist-eval 0.3.2

The Scorer and its parameters are fixed in `challenge.json`. Scorers live in
[buddhist-eval](https://github.com/BuddhistAI/buddhist-eval).

## How to take part

1. Download `data/inputs.jsonl`: one JSON object per line, `{"id", "input"}`. Also download the Media Archive from https://pecha-tool-evaluation.s3.ap-south-1.amazonaws.com/evalai/public/challenges/f8725cd5-8e32-4c92-a6b1-2375fb9379b8/3be37d95adb8424ba9d8e60aa5f3f4b4/media.zip; each Input's `media` field is a path inside it.
2. Produce one prediction per Input id, in the format of
   `data/sample_submission.jsonl` (one `{"id", "prediction"}` object per line,
   exactly the Input ids, no more and no fewer).
3. Submit on the BuddhistAI arena as a Model, Prompt or Skill. Scores and the
   leaderboard are on the arena; this repo holds the public material.

## Layout

```
challenge.json                    the Challenge definition
README.md                         this file, generated from challenge.json
data/inputs.jsonl                 the Inputs: what you run inference on
data/sample_submission.jsonl      the expected Predictions File format
models/, prompts/, skills/        Submissions (filled by the arena)
```

## What is never in this repo

- The Ground Truth. It stays in private storage and is read only by the
  scoring backend.
- Media files. When the Challenge has them, they are in one archive linked
  at `data.media_url` in `challenge.json`.

This repo is written by the BuddhistAI arena's Sync Worker. Sync is one way:
edits made here directly are not read back and may be overwritten.
