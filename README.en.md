[![RU](https://img.shields.io/badge/README-%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-blue)](README.md) [![EN](https://img.shields.io/badge/README-english-blue)](README.en.md)

# Content Radar

A Claude skill that finds the viral Instagram Reels in your niche and shows you the formats nobody
has taken yet.

Viral doesn't mean "a lot of views". A million views is an ordinary day for a 3M-follower account.
200K views on a 5,000-follower account means the video itself did the work — it was watched and
shared by people who had never heard of the author. That's the one worth studying: you can copy an
idea, you can't copy someone's audience.

So every reel is scored against its own account's baseline, not against other accounts. Twice that
account's median is a **winner**, five times is a **breakout**.

```
your niche in one phrase
   ↓  split into axes: tool × domain
account discovery: display-name search, bio search, hashtags
   ↓  ranked by where the axes matched
120–200 candidates → core / adjacent / small-with-breakouts
   ↓  you confirm 10–15 → roster is cached
30 reels per account → each account's median → who cleared it
   ↓  winners transcribed locally
12 × 11 matrix: what the video does × what you see in it
   ↓
open / borrowed / crowded / dead cells
   ↓
3 ideas for the best open cells: hook, frame setup, 3 beats, CTA
```

An **open cell** is one where the row and the column each win on their own but their intersection
is empty. Teardowns perform well in the niche, screen recordings perform well, and nobody does
teardowns as screen recordings. Demand without supply.

Discovery runs once every month or two; the scan and the matrix can run weekly.

## Install

**Claude Code**

```bash
git clone https://github.com/andreyaifactory/content-radar && cp -r content-radar/skills/content-radar ~/.claude/skills/
```

**Claude Projects, web or phone** — upload `skills/content-radar` as a skill in settings. There is
no filesystem there: the skill detects that itself, does the arithmetic in chat using the formulas
in `SKILL.md`, and keeps the roster as a block you paste into the project instructions or memory.

## Data: Apify

1. Sign up at [apify.com](https://apify.com). **No card needed** — the free plan gives $5 of credit a month. Once it runs out, runs are blocked until the cycle resets; nothing is charged.
2. In Claude: Customize → **Connectors** → Browse connectors → find **Apify** → Connect. A browser opens; sign in to Apify and approve access.
3. If it asks for an API token instead: Apify → Settings → [API & Integrations](https://console.apify.com/settings/integrations) → Personal API tokens. Empty? Create a new token.
4. Check it: in a new chat ask "show me the input schema for apify/instagram-reel-scraper". A schema back means the link works.

Cowork uses the same connectors — just enable Apify in the session's tool list.

Actors used: `instagram-search-scraper`, `instagram-profile-scraper`, `instagram-reel-scraper`,
`instagram-hashtag-scraper`.

## Transcripts run on your machine

This is part of the method, not a convenience. Through Apify a transcript costs **$0.048 per
started minute per reel** — 18× the price of the reel itself, turning a $0.95 scan into an $18 one.
Locally the same thing is free:

```bash
brew install yt-dlp ffmpeg && pip install -U openai-whisper
```

`yt-dlp` pulls the reel's audio, Whisper transcribes it. The skill checks for both itself and, if
they're missing, says so in its very first message. The model downloads on first run: `small`
≈ 460 MB and handles most languages well, `base` ≈ 140 MB if disk matters.

```bash
python3 scripts/transcribe.py scored.json --out transcripts.json --model small --lang en
```

Only the text enters the context — no video, no audio, so no tokens burn on media. Results are
cached: re-running the same reels is free and instant. If Instagram won't serve a reel
anonymously, add `--cookies chrome` and yt-dlp will reuse your browser session.

**Only the winners get transcribed.** Not the 360 reels of the scan — the 20–30 that beat the
median. A caption is not a script: a reel with 8 million views can turn out to be one sentence
over a silent demo, and without the transcript the hook teardown is guesswork.

If you can't install tools (phone, browser) the skill offers the Apify route, states the price,
and still only runs it on the winners.

## Run it

Four phrases in plain language:

| You type | What happens |
|---|---|
| `find accounts in the <niche> niche` | discovery runs, you get a ranked candidate list |
| `confirmed: @a, @b, @c` | the roster is cached and reused from then on |
| `run the roster` | scan, median per account, winners, matrix |
| `ideas from the gaps` | 3 ideas for the strongest open cells |

The wording doesn't have to be exact — "what should I post", "break down my niche" and "find the
viral reels" all trigger it.

## How the scoring works

Five decisions carry the accuracy. Most "find viral content" tools break on exactly these.

- **Median, not mean.** One viral video drags the mean up and hides every other win the account had. Implementations built on `mean + 2σ` have their sigma inflated by the very outliers they're hunting — the threshold drifts and half the winners are lost.
- **Noise floor.** Per account it computes `p90 ÷ median`. The same video posted twice can do 2.4M and 202K — anything below that spread is distribution, not content. A winner has to clear both ×2 and the noise floor.
- **Fresh reels don't count.** Anything under 14 days old is dropped: it's still accumulating views, so it drags the median down and under-rates itself in the scoring.
- **Pinned and trial reels are excluded at collection** (`skipPinnedPosts`, `skipTrialReels`). Pinned reels accumulate views for months; trial reels are shown to non-followers first. Either one breaks the baseline.
- **Typicality check.** Every breakout is compared against that same creator's other hits. If it doesn't match them, it's a distribution anomaly rather than a format — copy it and you've copied the exception.

An account is dropped if fewer than 12 reels survive the filters or its median is under 500 views.
The report then says `no data` instead of a loosened threshold.

**Every breakout reel counts on its own.** Twice its account's median makes it a winner, five
times makes it a breakout. One reel on one account is already a find — nothing has to repeat
elsewhere for it to be reported.

The threshold applies only to claims about **empty** cells. A gap says "this format works in the
niche but nobody has taken this cell", and to make that claim an axis needs ≥2 winners or at least
one breakout. Otherwise, on a small sample almost any empty cell looks like an opportunity. Each
gap in the report shows how many winners and accounts back it, so the call stays yours.

Plus `dead` cells: a format the niche tried and failed at looks almost identical to an untouched
one in a report, while pointing to the opposite decision.

## Metrics

Breakout status is scored **on views alone**. Views are the outcome that completion, shares and
saves have already been folded into: a reel hit ×5 its median precisely because people watched it
through and passed it on. Adding those signals to the threshold formula counts the same thing
twice.

To explain *how* a format won, the skill uses fields that come free with every reel: likes ÷ views
(agreement), comments ÷ views (argument), and duration. Shares are only available as a paid add-on
($0.007 per reel) and are fetched in a separate pass over the winners for $0.18, when you need the
"why did it spread" answer. Saves are served to nobody but the account owner — for competitors
that metric doesn't exist at any price.

## Cost

Pay per event: you pay per result, not per minute. FREE-tier prices.

| Event | Price |
|---|---|
| search result | $0.0027 |
| profile | $0.0026 |
| reel | $0.0026 |
| **add-on: transcript** | **$0.048 per started minute per reel** |
| add-on: shares count | $0.007 per reel |
| add-on: video download | $0.02 per started MB |

| Stage | Volume | Cost |
|---|---|---|
| Discovery: 6 search runs | ~220 results | $0.60 |
| Profile pass | ~60 profiles | $0.16 |
| Scan: 12 accounts × 30 reels | 360 reels | $0.95 |
| Transcripts of winners, locally | — | $0 |
| **Total** | | **≈ $1.70** |

The free $5 covers **2–3 full passes a month**. Credits don't roll over.

One add-on breaks that arithmetic: the same scan with Apify transcripts is **$18** — three and a
half monthly tiers in a single run. That's why the add-ons are hard-disabled in the skill.

| Rule | Why |
|---|---|
| Transcripts locally, winners only | $0.048 per minute per reel versus zero |
| Never enable `includeSharesCount` or `includeDownloadedVideo` | 3× and 8× the price of the reel itself |
| Filter by name before the profile pass | search is already paid for; profiles are charged again |
| Always set `resultsLimit` | without it the actor walks the profile's entire history |
| No more than 12–15 accounts in the roster | cost scales linearly, matrix accuracy doesn't |
| Discovery every 1–2 months, roster cached | the top of a niche changes slowly; formats are caught by the scan |
| Dump raw datasets to `research/<date>/` immediately | on the free plan Apify storages live 7 days |

## Layout

```
skills/content-radar/
  SKILL.md                      the method, three steps, thresholds
  references/axes.md            12 content styles × 11 visual styles, rules, gap types
  references/roster-template.md portable roster block
  references/output.md          report format
  scripts/radar.py              median, noise floor, scoring, matrix, gaps
  scripts/transcribe.py         yt-dlp + Whisper: transcripts locally, no credits
```

```bash
python3 scripts/radar.py baseline research/*.json --out scored.json
python3 scripts/transcribe.py scored.json --out transcripts.json --lang en
python3 scripts/radar.py matrix scored.json classify.json --adjacent @a,@b
```

The scripts do deterministic arithmetic only, both stdlib-only. Classification and interpretation
are Claude's job. Without Claude, `radar.py` still gives you the winners table.

## Limits

- Instagram only. Porting to TikTok or Shorts means swapping the collection actor; the maths is unchanged.
- Profile search needs `liveSearch: true` and a **short** query: it matches the display name, not the bio. Without that the results fill up with beginners who stuffed their bio with keywords. A two- or three-word query breaks the channel.
- Popular-reels search (`searchType: popular`) works on Latin script only; for Cyrillic it returns nothing, so the core of a Russian-language niche is built from live profile search.
- Instagram's hashtag feed has been degraded since 2026-12-02: fewer posts, no date ordering, and reels mode mixes in photos and carousels. `keywordSearch: true` is mandatory.
- Auto-discovery filters out the obvious junk, but "is this my niche or the one next door" is a human call. The roster confirmation step is deliberately not automated.
- Discovery finds accounts that put the topic in their display name or bio — most of a niche, but not all of it. If you already know an account it missed, add it to the roster by hand.
- Competitor saves don't exist in any API.
- Long-form and photo posts are out of scope: this is about reels.

## Contact

Instagram: [@andrey.fram](https://instagram.com/andrey.fram)

MIT.
