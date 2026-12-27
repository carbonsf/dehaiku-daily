# De-Haiku-ifier Daily Pipeline

Static puzzle pipeline for the De-Haiku-ifier iOS game. Puzzles are generated locally via Claude API, reviewed editorially through a local web UI, and served as static JSON from this repo.

## iOS App Integration

```
GET https://raw.githubusercontent.com/carbonsf/dehaiku-daily/main/puzzles/{YYYY}/{MM}/{DD}.json

Example: /puzzles/2026/05/31.json
404 = no puzzle for that date (not yet generated or doesn't exist)
```

Response shape:
```json
{
  "date": "2026-05-31",
  "haiku": "line one\nline two\nline three",
  "words": ["answer1", "answer2", "answer3", "answer4"],
  "decoys": ["d1", "d2", "d3", "d4", "d5", "d6", "d7", "d8"],
  "theme": "zen garden"
}
```

App logic:
- Request today's date only — never future dates
- `words` (4) + `decoys` (8) = 12 total — shuffle before display
- Player guesses which 4 words the haiku encodes
- Haiku never contains the answer words (enforced at generation)
- `theme` is metadata only (display optional)
- `\n` separates haiku lines (always exactly 3)

## How it works

1. **Generate** — `scripts/generate.py` creates 8 candidate puzzles per day using the Claude API
2. **Review** — `scripts/review.py` launches a local web UI to browse candidates and pick winners
3. **Push** — Approved puzzles are committed and pushed to GitHub from the review UI
4. **Serve** — iOS app fetches from the URL above

## Quick start

```bash
# One-time setup
pip install anthropic
export ANTHROPIC_API_KEY="sk-ant-..."   # add to ~/.zshrc for persistence
# or put it in a gitignored .env at the repo root (works for the review UI
# regardless of which terminal started it):
#   echo 'ANTHROPIC_API_KEY=sk-ant-...' > .env

# Generate candidates for the next 7 days (today included if it's blank)
python3 scripts/generate.py

# Open the review interface
python3 scripts/review.py
```

## Repo structure

```
puzzles/              <- approved, live puzzles (app reads from here)
  2026/05/31.json
candidates/           <- generated options awaiting review (gitignored)
  2026-05-31/
    1.json ... 8.json
config/
  words.json          <- dictionary (5k+ words, same as iOS app ships)
  themes.json         <- theme rotation schedule
  banned-words.json   <- FIFO list to prevent haiku first-word repetition
scripts/
  generate.py         <- puzzle generation (Claude API)
  review.py           <- local web review server
  purge.py            <- unapprove/delete future puzzles
```

## Puzzle JSON format

```json
{
  "date": "2026-05-31",
  "haiku": "Bamboo shadows bend\nacross the stone where we sat\nrain fills both our cups",
  "words": ["bamboo", "stone", "sat", "rain"],
  "decoys": ["wind", "moon", "silk", "drift", "temple", "cloud", "pine", "ash"],
  "theme": "zen garden"
}
```

Players see all 12 words (4 answers + 8 decoys) and the haiku, then guess which 4 words the haiku encodes. The haiku must **never** contain the answer words or their stems.

---

## Scripts

### `generate.py` — Create candidates

```bash
# Default: 8 candidates/day for a 7-day window.
# Starts at TODAY if today has no approved puzzle, else tomorrow.
# Approved days inside the window are skipped.
python3 scripts/generate.py

# Override themes (cycles across days — all 8 candidates per day share one theme)
python3 scripts/generate.py --themes "winter wonderland,cozy cabin,holiday feast"

# Specific dates (one, or several comma-separated)
python3 scripts/generate.py --day 2026-06-15
python3 scripts/generate.py --day 2026-06-15,2026-06-20

# N open days (approved days are skipped and don't count), optionally from a start date
python3 scripts/generate.py --count 14
python3 scripts/generate.py --start 2026-12-01 --count 5

# See exactly which days and themes a run would produce, without calling the API
python3 scripts/generate.py --count 5 --themes "winter,cozy cabin" --dry-run

# Pick the generation recipe (see "Versions" below; case-insensitive, default POLISHED)
python3 scripts/generate.py --version hybrid

# A day's 8 candidates run in parallel by default; go one at a time if you're rate-limited
python3 scripts/generate.py --workers 1

# Seed words mixed into the 12-word pool (may land as answers or decoys)
python3 scripts/generate.py --seeds "tree,gift,snow"

# Regenerate even if candidates already exist
python3 scripts/generate.py --day 2026-06-01 --force

# Combine flags
python3 scripts/generate.py --day 2026-12-25 --themes "christmas" --seeds "tree,gift,snow" --force
```

**How generation works:**
1. Draw 12 random words from `config/words.json` (+ any user seeds) — words are NOT themed
2. Randomly split: 4 answer words, 8 decoys
3. Generate a haiku encoding the 4 answers — theme applied HERE (sets mood/setting only)
4. Leak check: if any answer word or its stem appears in the haiku, retry with feedback. The 8 decoys get the same check — the generator never sees them, but a decoy printed in the haiku reads as a clue, so the draft is rejected and the retry is told which words to avoid (rare: 2 of 179 approved puzzles had one)
5. Truncation guard: verify the haiku isn't cut off
6. **Line structure** — targets one defect only: a phrase that spills over a line break and stops a word or two into the next line, leaving a bolted-on tail (`silence in the tobacco / sack; we lose, he sighs`). **Punctuation is not the defect.** The poems that work are punctuated sentences (dash after line one, comma after line two, period to land). An earlier version banned commas and capped dashes; it rejected 87% of hand-approved puzzles and flattened the output into three bare noun phrases. Don't widen these rules without re-measuring against `puzzles/`.
   - *Layer 1 — deterministic, free:* reject a line that runs on with no closing punctuation and either ends on a function word (`the`, `of`, `like`…) or stops within two words of the next line. Rejects ~4% of approved puzzles, all of which have the defect.
   - *Layer 2 — Sonnet craft probe:* judges line integrity only (no knowledge of the hidden words) — catches split phrases and stitched last lines a regex can't see. Rejects ~15% of approved puzzles (6 of 40, Sonnet 5.6).
   - Runs before the gate so a structurally dead haiku never costs an Opus gate call
   - *Post-processing:* once a haiku clears both layers, any comma that closes a line is removed from the published text — the line break is already the pause. The model may still write them (they give the poem its grammar); mid-line commas, dashes, periods and question marks are kept. This must run after the checks, which read line-end punctuation.
7. **Gate** (matches production): two solver probes check the puzzle against the full 12-word pool:
   - *Obvious probe* (sonnet, casual skim) — if it gets 4/4, puzzle is too easy → regenerate
   - *Trace probe* (opus, careful solve) — any answer it can't find is unfair → regenerate
   - Up to 4 gate retries with craft-preserving feedback per word pool, 6 pools max (24 total tries)
   - Zero-trace (unfindable word) = hard fail, always rejected
   - Too-obvious = soft fail — tracks the best fair candidate; ships immediately on a full pass, falls back to fair-but-obvious if all 24 tries are obvious
8. All 8 candidates for a day run **in parallel** (`--workers`, default 8), each with a distinct angle cue for diversity
9. First words are kept distinct: after the batch lands, any candidates that open with the same word are regenerated together in a second parallel round with those words banned (up to 3 rounds). Every progress line is prefixed `[n]` so the review UI can show each candidate's own bar.

**Environment variables:**
- `ANTHROPIC_API_KEY` — required (env var, or `ANTHROPIC_API_KEY=...` in `.env` at the repo root). The env var wins if both exist, so a stale `export` in `~/.zshrc` will shadow a fresh `.env`. The key is checked once at startup with a free call; a rejected key fails fast and names which source it came from.
- `ANTHROPIC_MODEL` — override the generator/trace model (default: `claude-opus-5-6`). To go back to the previous model for a run: `ANTHROPIC_MODEL=claude-opus-5-5`
- `ANTHROPIC_CASUAL_MODEL` — override the obvious-probe model (default: `claude-sonnet-5`; Sonnet 5.6 solves too well and rejects most good puzzles)
- `ANTHROPIC_SONNET_MODEL` — override the craft-probe model (default: `claude-sonnet-5-6`)
- `ANTHROPIC_EFFORT` — how hard Opus thinks: `high` (default), `xhigh`, or `max`. Opus 5.6 always thinks, so this is the only quality dial. Don't drop below `high` — this is a batch job with nobody waiting, and a weak haiku just burns gate retries and fresh word pools.

### `review.py` — Pick winners

```bash
python3 scripts/review.py
# Opens http://localhost:8000
```

The review UI provides:
- **Day pills** — navigate between dates; green = approved
- **8 candidate cards** per day with haiku, answers, and decoys. The word pool on every card (approved one included) starts collapsed so you can solve from the haiku first; opening it shows the 12 words A–Z, unmarked, and **Show answers** reveals the answer/decoy split. Closing the pool hides the answers again.
- **Pick button** — approve a candidate (auto-advances to next day)
- **Unapprove button** — undo an approval to re-pick
- **Regenerate bar** — re-roll all candidates with optional theme override and seed words. Runs `generate.py` as a subprocess (always the current version on disk) and shows a live panel: one bar per candidate, the current stage (drawing words, writing, rewriting and why, solver probes), the generator's output feed, elapsed time, and a Stop button. Cards appear in the grid as each candidate passes the gate.
- **Commit & Push** — stage and push all approved puzzles to GitHub
- **＋ Create dailies** (the + after the date pills) — generate any number of days without the terminal. Every `generate.py` option is there: next N open days / N days from a start date / specific dates, include-approved, themes (cycle across days; empty = rotation), seed words, recipe, and how many candidates run at once. A live **preview** shows each day, its theme, and whether it's new, replaces unreviewed candidates, or is skipped; it's computed by `generate.py --dry-run`, and the run is pinned to the previewed dates, so what you see is what runs. During the run, queued days show as dashed pills, the active day pulses, and the live panel adds a day strip and a running total; the view follows along until you click a pill. Options are remembered between sessions.

### `purge.py` — Unapprove / delete

```bash
# List all approved future dates
python3 scripts/purge.py

# Unapprove one date (keeps candidates so you can re-pick)
python3 scripts/purge.py 2026-06-05

# Unapprove everything from a date forward
python3 scripts/purge.py 2026-06-05 --all-after

# Full nuke — also delete the candidates
python3 scripts/purge.py 2026-06-05 --purge

# Nuke everything from a date forward
python3 scripts/purge.py 2026-06-05 --all-after --purge
```

---

## Typical weekly workflow

```bash
# 1. Generate next week's candidates
python3 scripts/generate.py

# 2. Open review UI, pick the best candidate for each day
python3 scripts/review.py

# 3. Click "Commit & Push" in the UI when done
#    (or manually: git add puzzles/ config/ && git commit && git push)
```

## Versions

`--version` (CLI), the dropdown in the review UI's regenerate bar, or the recipe cards in the + panel pick one of four recipes. The first three differ in exactly four places; the model, effort, word pool, leak check, syllables, craft probe and gate are shared. LANDED (below the table) changes how the poem is built. Each candidate records which recipe made it (`"version"` in the JSON, shown as a badge on its card), so you can A/B them day by day.

| | CHOPPED | POLISHED (default) | HYBRID |
|---|---|---|---|
| Prompt bullet | "Use NO commas, no tacked-on tail" | "punctuate like a sentence; breaks at line ends" | CHOPPED's |
| Structure check | bans commas, max one cut, no break in last line, function-word line ends | only a phrase that spills over a line break and stops a word or two into the next line | POLISHED's |
| Retry feedback | restates the prohibitions | "keep the voice, wit and punctuation" | POLISHED's, minus "punctuation" |
| Line-end commas | published as written | stripped from the page | stripped |
| Rejects of hand-approved puzzles | ~87% | ~4% | ~4% |
| Feel | bare, terse, imagistic; retries often | punctuated sentence with a turn; witty landings | CHOPPED's voice at the prompt, POLISHED's economy at the gate |

CHOPPED and POLISHED are the recipes exactly as they shipped (commits `eb38079` and `8a42b06`); the implementations are kept verbatim in `generate.py` and selected by a table (`VERSION_SPEC`), which is also where you'd compose a new mix.

### LANDED

Aimed at one failure the other three share: the poem decays toward its end into word salad ("catgut brow lifts from foam", "worms ogle grinders").

**Why it happens.** The model writes left to right, spends line one on the theme, and packs whatever words are left into the last five syllables. The cheapest way to pack is a coined label ("chrome fish", "throat's bell") with no grammar joining it to anything. The gate's rewrite loop makes it worse: told a word is unfindable, the model bolts it onto the end.

**What LANDED does instead.** It changes the build order rather than adding rules about the surface. The model thinks before it answers, so it can follow an order:

1. Find one moment where all four words are naturally present, and say it as a single sentence of prose first.
2. Settle the last line before the others: where that sentence lands, carrying at most one of the four words.
3. Write the two lines that lead to it. Hide each word in what is *happening*, never in a coined label.

When the gate asks for a rewrite, a rider points the fix at the scene ("change what happens") instead of the words. LANDED otherwise uses POLISHED's structure check, feedback and comma strip, gets more room to think (`max_tokens` 8000), and trusts the API's stop reason over the last-word-length truncation guess, which misreads plain short endings like "the penned dogs howl too".

**How it was tested (Nov 2026).** No API key was available, so generation ran through stand-in agents on the pipeline's model (`claude-opus-5-5`) with the pipeline's exact prompts; two blind judges scored shuffled, unlabeled poems 1-5 and agreed closely (r = 0.9). The stand-in reproduces the problem: its CHOPPED and POLISHED drafts scored the same as real on-disk output. These are first drafts, not full gated runs, and the samples are small.

| | Last-line quality (1-5) | Flagged as word salad |
|---|---|---|
| CHOPPED, first draft (n=15) | 3.0 | 8 / 15 |
| POLISHED, first draft (n=15) | 2.2 | 11 / 15 |
| **LANDED, first draft (n=20)** | **3.5** | **4 / 20** |
| CHOPPED, after a gate rewrite (n=6) | 2.1 | 4 / 6 |
| **LANDED, after a gate rewrite (n=6)** | **3.3** | 2 / 6 |

A held-out run on ten untouched word pools replicated the direction with a smaller effect (endings +0.55; better on 6, tied on 2, worse on 2). Solver stand-ins found LANDED puzzles no easier and no harder than the others. It is not a cure: some quartets have no shared scene, and every recipe fails on those.

**Tried and dropped: a random sentence shape per call.** Drawing a shape each time ("one sentence through all three lines", "end on a question"…) scored *lower* than the same recipe without it (endings 3.3 vs 3.9, worse on 5 of 10 paired sets) and caused more mid-phrase line breaks. One more constraint costs more than the variety buys. It is off by default; `LANDED_SHAPE=1` turns it on.

## Theme rotation

Themes cycle through `config/themes.json`:
```json
["nature", "urban life", "seasons", "emotions", "food & drink", "travel", "nostalgia"]
```

Default: each day maps to a theme by `(day_of_year % len(themes))`. Override with `--themes` on the CLI or the theme field in the review UI's regenerate bar.

## Banned words

`config/banned-words.json` tracks a FIFO list of haiku first-words (max 50) to prevent repetitive openings. Updated automatically when you approve a puzzle. During generation, first words are also tracked per-batch so all 8 candidates start differently.
