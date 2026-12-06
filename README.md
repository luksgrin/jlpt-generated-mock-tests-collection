# jlpt-generated-mock-tests-collection

A collection of **JLPT mock papers**: questions as TOML, listening audio
as MP3, one directory per paper under `papers/`.

**Take them in your browser at <https://luksgrin.xyz/jlpt-simulator/>.**
The site reads this repo's `main` branch directly, so a paper merged here
shows up there right away — no rebuild. Papers are generated with
[`jlpt-simulator`](https://github.com/luksgrin/jlpt-simulator)'s
`jlpt-generate` command.

---

## Repository layout

```
jlpt-generated-mock-tests-collection/
├── README.md
└── papers/
    └── <paper-id>/
        ├── paper.toml             # metadata (level, title, source, …)
        ├── vocab.toml             # 言語知識（文字・語彙) — N3/N4/N5 only
        ├── grammar_reading.toml   # 言語知識（文法）・読解 (or combined for N1/N2)
        ├── listening.toml         # 聴解 — scripts, options, audio track names
        ├── review.md              # present if the paper was AI-reviewed
        └── audio/
            └── *.mp3              # one file per track named in listening.toml
```

The directory name (`<paper-id>`) is the paper's canonical id, e.g.
`n3-generated-20261029-164312` — the generator picks it for you.

A full paper with listening is about 3–6 MB. Plain Git handles that fine.

---

## Adding a paper

### 1. Generate it

With a checkout of
[`jlpt-simulator`](https://github.com/luksgrin/jlpt-simulator) and a
Claude or Gemini API key:

```sh
export ANTHROPIC_API_KEY=sk-ant-…          # or GEMINI_API_KEY=…
cargo run --release -p jlpt-generate -- --level N3 --review \
    --out /path/to/jlpt-generated-mock-tests-collection/papers
```

This writes `papers/<paper-id>/` straight into your checkout of this
repo. `--review` has Claude Fable check and fix the paper before the
audio is recorded; `--no-listening` skips the audio. See the simulator's
[README](https://github.com/luksgrin/jlpt-simulator#generating-a-paper)
for details, costs and caveats.

### 2. Submit it

Commit the new directory and open a pull request (fork first if you
don't have write access):

```sh
git checkout -b add-n3-paper
git add papers/n3-generated-…
git commit -m "Add N3 mock"
git push -u origin add-n3-paper
gh pr create --fill
```

Once it's merged, it's on the site.

### Hand-made papers

You can also write a paper by hand. The format is documented in the
simulator's [Data format](https://github.com/luksgrin/jlpt-simulator#data-format)
section. In short:

- `paper.toml`: `id`, `title`, `level` (`N1`–`N5`), `audio_dir = "audio"`.
- `grammar_reading.toml`: `section_name`, `duration_minutes`,
  `default_domain`, and `[[problems]]` blocks with 1-indexed answers.
- `listening.toml`: the same shape, plus `intro_track` / `example_track`
  / per-question `audio_track` names that match files in `audio/`.
- `vocab.toml`: required for N3/N4/N5, omitted for N1/N2.
- `audio/*.mp3`: any MP3 a browser can play.

Every paper should satisfy:

1. Every `answer` is in `1..=options.len()`.
2. Every `audio_track` / `intro_track` / `example_track` has a matching
   `audio/<track>.mp3`.
3. Question `id`s are 1-indexed and continue across each section.

### What may go in

This repo and the site are public. Only add papers you have the right to
share — generated papers or your own work. **Don't add official JLPT
papers** (公式問題集 or past exams) or other copyrighted material.

---

## Calibration caveat

The simulator's scaled scores use item difficulties inferred from each
question's position in the paper, not real calibration data, and an LLM
may not write every item at exactly the intended level. Treat the score
as a self-study indicator, not an official equated score.
