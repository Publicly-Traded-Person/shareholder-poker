# Publishing a game (the runbook)

Ratchet status: pass 1 (one command + narrative + Mike's go). Each pass
removes a named manual step; see the plan and spec section 6.

**Running the suite writes to `site/`, so commit the regeneration before you
test.** `bun test tools` is not read-only: one of its checks
(`tools/site.test.ts`, "the generated paths clean") re-runs
`bun tools/render.ts` for real, in place, to prove the committed standings
page, games index, calendar file, player pages, and Hope Coin page are
exactly what the generator produces. That check refuses to run at all while
any of those five paths is uncommitted - it names the dirty path in its
failure message - because it cannot tell your fresh regeneration apart from
a hand-edit it would otherwise silently overwrite.

This refusal is not a rare misfire. You will hit it every single time you
follow this runbook's own step 5, because that step's own instruction is
"re-run `bun tools/render.ts`," which is exactly what leaves those five
paths dirty. Expect it, and work in this order:

1. Regenerate (`bun tools/render.ts`, as step 5 says).
2. Commit the generated pages (the five paths above, or the whole diff).
3. Run `bun test tools` on a clean tree.
4. Review the diff.

The same refusal fires for the reason it exists: an uncommitted hand-edit to
any of the five paths trips it too, on purpose, so it never silently
overwrites work you meant to keep. Either way the fix is the same - commit
or stash the dirty path, then run `bun test tools` again.

## Game night + day after

1. Export the PokerNow log CSV. It is PRIVATE; it never enters this repo.

   **Big game (10+ players)? There is more than one log.** PokerNow splits a
   multi-table tournament into one game per table, each with its own game
   ID and its own log, and merges them into the final table partway through.
   The final-table log only contains the hands played at that table, so
   anyone who busted on the other table has zero hands in it, and the
   chip-conservation check will not add up. Learned 2026-09-08: 14 players,
   two tables, five players missing from the first export.

   To find every table: open the tournament overview (the "TOURNAMENT
   OVERVIEW" link on any table page, URL `pokernow.com/mtt/<slug>`), then
   its **AUDIT LOG** tab. Filter by "Table Creation". Each line reads
   `Table number N (ID: "<game id>") created with the players: ...`. Open
   `pokernow.com/games/<game id>` for each and export its log the same way.
   The audit log also records every seat move and late entry, which is the
   authoritative record of who sat where.

   Any registered tournament player can export any table's log, including
   a table they never sat at (verified 2026-09-08: Mike, seated at Table 1
   all night, exported Table 2 from its game URL). The table page shows a
   JOIN button rather than a seat, which looks like a wall and is not;
   LOG / LEDGER still works. Do it the same night, before the logs age out.
2. Write `results.json` (the judged part): `[{handle, finish, payout, rebuys, trophies}]`.
3. Run: `bun tools/publish-game.ts <log1.csv> [log2.csv ...] --date YYYY-MM-DD --results results.json`
   - One path per table. An ordinary game is one log; a multi-table game
     (step 1) is every table's log, in any order. The tool reads them as
     one timeline by timestamp: hands are counted across every table, and
     chip conservation is checked at the final table's last hand, where
     every chip in play has ended up.
   - Halts on chip-conservation mismatch, an unknown handle (in
     `results.json` or in a log), a trophy id in `results.json` that is not
     one of the ids in `tools/lib/trophies.ts`, or a `results.json` whose
     set of players differs from everyone seen at any table. That last
     check is what catches a player who busted on a non-final table and
     was left out: conservation alone cannot see them, because their entry
     can hide inside a rebuy count on someone else's row. Fix the input,
     never the check.
4. Write the narrative page `site/games/<date>/index.html` (copy an existing
   game page shell). Dignity rule; no em dashes; no collections/owed content.
   Then inject the chip race into it (the shell carries CHIP-RACE markers;
   the chart lives ON the game page, and old chip-race.html URLs redirect
   via `site/_redirects`):

   ```
   bun tools/chip-race.ts <log1.csv> [log2.csv ...] --date YYYY-MM-DD --start 5000 --inject site/games/<date>/index.html
   ```

   Pass the same logs as step 3 (the publish tool's NEXT line prints this
   command with them filled in). The chart's x axis is wall-clock time in
   Pacific, never hand number, so a multi-table game draws every player on
   one clock: a dashed line marks the moment the tables merged, a line
   that reaches zero is a bust, a jump back up is a rebuy, and a player
   moved between tables to balance them just continues. Past seven players
   the lines reuse the seven house colors with a dashed stroke, and the
   legend swatch carries the same dash.
   The height axis is a square-root scale with labelled gridlines at the
   starting stack and each doubling of it, so a runaway chip leader does not
   flatten everyone else against the floor (November 2026: twelve players and
   an 81,000 peak made the linear chart unreadable). Players are ordered by
   finish: the champion takes the first house color, the top three are drawn
   bold and named at their peaks, the rest of the field is thinner, and the
   legend runs in finishing order. Pointing at or tabbing to a legend name
   picks out that one line. A game page injected before 2026-11-11 keeps its
   old chart until it is re-injected from its logs.
   The tool halts if the markers are missing (copy the newest game page to
   get them) and overwrites everything between them, so never hand-edit
   inside the marker pair.
   The shell includes the head chrome (favicon link, meta description from
   the stat line, and the og:title/og:description/og:image/og:url/og:type
   plus twitter:card link-unfurl block so a shared game link previews
   correctly), the lens pills under the h1 (Story · Results · Chip race
   · Standings, plus "The cards" once the month's set page exists), the
   `stat stat-strip` fact line, `id="story"`/`id="results"` anchors, and
   `ledger ledger--notes` on the results table. Copy the newest game page
   to get all of it.

   Home page: refresh the three news one-liners ("Last game", "The cards",
   "The coin"), and the bounty notices if a bounty was settled or the Coin
   moved. The numbers under them fill themselves from games.json at runtime
   (site/home-facts.js); never type numbers into the home page. Once the
   month's set is minted, also swap the hero card fan (three PNGs from the
   new set), the champion band, whose heading names the month ("November's champion"; it read "The foil is in play" until 2026-11-11, which Mike retired as a bad title) with its champion card, story and "See the
   full set" link) and the closing "New players welcome" line; all four are
   hand-typed and no test catches them going stale (missed in September,
   #62, and again in October).
5. Update `nextGame` in `site/data/games.json`, then re-run
   `bun tools/render.ts`: the season page's next-game card, its upcoming
   projections, and `site/next-game.ics` all derive from `nextGame`, and the
   pre-merge drift check fails if the regeneration is skipped.
   Writing a fresh `nextGame` also drops last month's `table` links, which
   is correct: those PokerNow and Zoom URLs belong to the game just played.

## Game-night links (the "Take your seat" band)

On game day the home page shows "The table is open tonight." with a lime
**Take your seat on Poker Now** button and a **Join the Zoom** button. It
comes from `nextGame.table` in `site/data/games.json`:

```json
"nextGame": {
  "date": "2026-12-08",
  "time": "7:00pm PT",
  "table": {
    "pokernow": "https://www.pokernow.com/mtt/...",
    "zoom": "https://...zoom.us/..."
  }
}
```

- Add `table` as soon as the PokerNow link exists (usually the day before,
  when Beau posts it). A PR on its own, merged on Mike's go like any
  visitor-facing change. Leave out either key if that link is not known yet;
  the band shows whichever exists.
- The band shows itself **only on game day in Pacific time, noon to 3am**,
  then hides itself. Nobody has to take it down. `site/rsvp.js`
  (`showGameNight`) owns the window.
- While it shows, "Take your seat" is the page's one lime button and the
  RSVP button turns white. The static HTML keeps both links as
  `btn-secondary` so the one-lime-button test still holds.
- Only `https://` links are used; anything else leaves the band hidden.
- The links are public (the repo is public and so is the day-of Substack
  post), so put nothing there that the Substack post would not carry.
6. Review the full diff. Get Mike's explicit go. Push. Cloudflare deploys.
7. Board: comment results on the month's game issue, close it, open next
   month's issue, add to project #1.

## Hope Coin handoff (same commit as the game that moved it)

When the Coin changes hands at a game, append one stop to `hopeCoin.history`
(top of `site/data/games.json`) in the same commit as that game's own
publish. A handoff touches three things. `validateCoinHistory`
(`tools/lib/hope-coin.ts`, wired into `tools/data.test.ts`) is the chain
validator that catches a half-done handoff — a stop with no `to` that is
not actually the last one, a summary that disagrees with the last stop,
stops out of order, or a stop whose `to` does not match the next stop's
`from`. It only checks; it does not write anything for you, so still do
all three by hand and then run `bun test tools` before you commit:

- Append a new stop to `hopeCoin.history` with the new stop's `holder` (the
  slug it moved to), the new stop's `from` (the date it moved, YYYY-MM-DD),
  the new stop's `how` (one plain sentence: what happened, nothing more),
  and, when it is known, the new stop's `place`.
- Set the previous stop's `to` to that same date. The previous stop is
  whichever stop was last in `hopeCoin.history` before this one; it is the
  only field on it that still needed closing.
- Update the two summary fields at the very top of the file to match the
  new last stop: `hopeCoin.holder` becomes the new stop's `holder`, and
  `hopeCoin.since` becomes the new stop's `from`.

Do all three in the same edit. `bun test tools` now checks the chain end to
end (that the summary agrees with the last stop, that every earlier stop's
`to` is filled, that stops run oldest to newest with no gap between one
stop's `to` and the next stop's `from`), so leaving a piece out fails the
suite instead of quietly publishing a Coin page that tells two different
stories. Read the failure message; it names the stop and the fields that
disagree.

### Prepending a remembered pre-spine stop

Everything above is the APPEND case: a new stop becomes the new last stop,
closing off whichever stop used to be last. Recovering an earlier stop Mike
now remembers - a hop the Coin made before the earliest stop already on
file - is the opposite edit. Following the append bullets above for it
would build a broken chain (there is no "previous stop" to close; the
remembered stop comes before everything already in the array), so do this
instead:

- Insert the new stop at the FRONT of `hopeCoin.history` (index 0), not the
  end.
- Set the new stop's `to` to whatever date was, until this edit, the first
  stop's `from`. That is the one date that keeps the chain unbroken: the
  remembered stop now hands off, with no gap and no overlap, to the stop
  that used to be first.
- Leave the new stop's `from` off entirely when Mike does not remember the
  exact date the Coin arrived there. Only the first stop in the array may
  omit `from`, and after this edit the new stop IS the first one.
- Write a date as `YYYY-MM-DD`, or as `YYYY-MM` when the record knows the
  handoff only to the month (most of the 2021 to 2023 stops are like this).
  Never fill in a day to make it look complete; the page prints month and
  year either way, and the suite rejects any other shape.
- If the remembered holder has never appeared in `hopeCoin.history` or on
  any game's roster, add them to `players` (top of `games.json`) so the
  page has a name to show, not a bare slug. A holder with no games of their
  own is a legitimate roster entry; they never get a page under
  `site/player/` (that only happens on a slug's first game result), but the
  Hope Coin page still names whoever it says held the Coin.
- The two summary fields at the top of the file, `hopeCoin.holder` and
  `hopeCoin.since`, do NOT change for a prepend. They describe who holds
  the Coin right now, and a stop about its distant past never touches that.

Run `bun test tools` after a prepend the same as after an append.
`validateCoinHistory` is what catches a mistake either way - it does not
have a separate "prepend mode," it just checks the whole array's shape, so
a broken prepend fails the exact same rules a broken append would.

### If the Coin's history ever has a gap at its start again

As of 2026-09-05 `hopeCoin.history` runs from the Coin's first home to the
current holder, twelve stops, from Beau's own chain of custody. Should a
stop ever be removed pending a correction, so the array no longer reaches
back to the beginning, set `hopeCoin.historyPending` (top of `games.json`,
beside `holder` and `since`) to `true` until the chain is whole again.
While it is set, the Hope Coin page prints one extra sentence under "The
journey" heading, above the route, saying the journey shown is only what
the record can currently date. `tools/render.ts`'s `renderHopeCoin` is what prints
that sentence; it is never typed onto the page by hand, the same reason
`recordQualifier`'s "record starts with..." line on standings and the games
index links the archive page instead of a hardcoded string (see "Known
open items" in `CLAUDE.md`) - a typed sentence would keep announcing an
unfinished journey on the day it actually finishes.

When a prepend finally reaches back to the Coin's true first stop - the one
with no earlier stop still missing - remove `hopeCoin.historyPending`
entirely in that same commit. Delete the field; do not set it to `false`.
An absent field is the one state nothing has to guess about, the same
reason the record line on standings and the games index never names a
season by hand - it always points at the archive instead, so nobody has to
remember to update it as seasons come and go. Removing it early, before the
history actually reaches back to the beginning, would silently tell
visitors the Coin's journey is complete when it is not; forgetting to
remove it once the history really is finished would keep the page
apologizing for a gap that no longer exists.

## The Hope Coin page

The coin's own photograph lives as two files under
`site/hope-coin/assets/`: `coin.png` (900 by 900, the hero image at the top
of the page, cropped to the coin's own rim with a circular alpha mask so it
sits on the page as a disc, not a square photo with the background still
showing at the corners) and `coin-og.png` (1200 by 630, that same coin
centered on a felt canvas - the `og:image` every share of `/hope-coin/`
unfurls with, no matter who currently holds the Coin). Both were made once
from Mike's own photograph of the coin with ImageMagick (`magick` on Mike's
machine): crop to the rim, mask the crop with a circle so everything
outside it turns transparent, resize to 900 square for `coin.png`; then,
for `coin-og.png`, place that same circular crop, resized smaller, at the
center of a 1200 by 630 felt canvas.

The original photograph itself is not a repo input: it is never copied into
the tree, the same privacy line this runbook already draws around anything
that did not start life as game data (RSVP rows, raw PokerNow logs). Redoing
either asset needs that photograph pulled from wherever Mike keeps it,
never from this repo.

Everything else on the page - the miles, the route lines, and the charts
describing the Coin's own life - derives from `hopeCoin.history` (see
"Hope Coin handoff" above), the one source of truth the journey list
already reads. A new stop, a corrected mile figure, or any other change to
the Coin's own life is a `games.json` edit followed by `bun tools/render.ts`;
neither `coin.png` nor `coin-og.png` needs touching for that, because
neither one changes with the data - they are the coin's own portrait, not a
chart of it.

## Cards (per set, still manual by design)

Card copy is judgment; it does not automate. Render per
`munger/ccg/launch-aug-2026/ASSETS.md`, add `site/cards/<YYYY-MM>/`.

### The copy budget, and the check that enforces it

**Run `node munger/ccg/check-clip.mjs <sheet.html>` before rendering a set, and
again after any copy edit.** It exits non-zero and names the card when any
field is cut off. Do not render past a failure.

This is a gate because the failure is silent. Set 3 (minted 2026-09-08)
shipped with two counters clamped mid-sentence, cards 1 and 3; card 1 read
`"...he bets"` plus an ellipsis, with `"without it."` deleted. A clamped card
looks finished. Josh Berezin caught it reading his own card three days later,
not anyone reviewing the set; it was fixed on 2026-09-20.

The budget each field holds, at the pinned render settings, **on the Set 3
sheet (`seven-deuce-cards.html`) and whatever is copied from it.** The Set 1
and Set 2 sheets still clamp the counter at 2 lines / ~90 characters; their
shipped copy fits, and they are frozen, so edit them only with the gate.

| field | holds | notes |
|---|---|---|
| `.counter p` | ~135 chars (3 lines at 12.5px) | 2 lines / ~90 on the Set 1 and Set 2 sheets |
| `.sig` | ~120 chars (2 lines at 13.5px) | the longest shipped is 113 - little room |
| `.arch` | 2 lines | short type lines only |
| `.name` | the handle, one line | overflows sideways, not down |

Character counts are a guide for writing; the check is the authority, because
where a line breaks depends on the glyphs. **If copy must grow past its budget,
raise that field's `-webkit-line-clamp` and its `min-height` together.** Those
`min-height`s are the only thing holding every card in a set to the same
height, so raising the clamp alone grows the long cards and leaves the set
ragged.

### Re-rendering a set that already shipped

⚠️ **The committed sheet renders `Portrait · TK` placeholders. The live cards
carry real portraits.** Approved panels are attached at render time by the
throwaway-sheet patch in `munger/ccg/stage-candidates.sh`, which is never
committed back into the sheet. A plain re-render of a shipped set therefore
strips every consented self-portrait off it, and the result looks plausible.

When re-rendering a set that is already live, **carry the art over rather than
re-deriving it**: crop each card's art window straight out of the live PNG and
attach that as the panel. Three of Set 3's nine panels were re-tinted onto a
different metal's ramp, and a crop cannot get that wrong where a fresh tint
can. Verify before committing - art-region RMSE against the live file should
land at 0.001 or below on a portrait card. A placeholder card measures about
0.003 on any re-render, which is this Chrome's gradient noise and the floor for
"unchanged".

Building the set page: copy the NEWEST set page (`site/cards/2026-07/` today)
into the new directory and swap its content. Five of its choices are
deliberate design rules, not accidents of the July page, so keep them:

- **Captions are one unboxed line** under each card: a drawn gem SVG plus
  "Rarity · First L. · Title". Never a white caption box, never emoji, and
  never a surname. The card art itself carries name, handle, and rank; the
  caption exists only because the painted text is small at phone sizes.
- **`card-frame--holo` goes on the foil card only.** The pointer-tilt effect
  is exclusive by design: a champion's foil means something because nothing
  else moves. Every other card is plain `card-frame shimmer`-free.
- **There is no pack-rip section.** The July GIF was cut on purpose (it read
  as a broken image); its replacement is a filed follow-up
  (shareholder-poker#11). Do not resurrect it from the July launch assets.
- **Head chrome comes with the copy:** favicon link, meta description, and
  the og:/twitter unfurl block with the new set's own og:title and og:url.
  Update the set plate line (cards · minted date · hands) and the footer's
  "game these cards came from" link to the new game.
- **Keep the `/card-zoom.js` script tag** (it sits next to `/holo.js` at the
  bottom of the page). It is what lets a visitor select any card and see it
  big (Mike, 2026-09-04); it needs no markup of its own, it works off the
  `.card-frame` images already on the page. `bun test tools` fails a set page
  that shows card frames without loading it, so a copy that dropped the tag
  cannot merge.

Order matters: create `site/cards/<YYYY-MM>/index.html` BEFORE adding
`cardSet` to `games.json`, because the data suite fails on a `cardSet` whose
page directory does not exist yet.

When the set page ships, add `"cardSet": "YYYY-MM"` to that game's object in
`site/data/games.json` (after `"pot"`), add the set to the gallery rows in
`site/cards/index.html`, and re-run `bun tools/render.ts` so the games index
links it. The gallery rows read newest first, with the unminted row for the
NEXT game at the very top (Mike, 2026-09-04): put the new set's row directly
under that unminted row, above the previous newest set, then roll the
unminted row forward to the next game (its date in the copy, and the "RSVP
for <date>" button label, which stays an outlined `btn-secondary`: lime is
for felt bands only). `bun test tools` pins that order. The data suite checks the referenced page exists. In the same
change, refresh the home page's "The cards" tile (`site/index.html`) so it
names the set that just shipped instead of the one still in production; it
is hand-typed copy, not runtime-filled, so nothing else will catch it going
stale.

### Card fields on every result

Minting a set also touches two things on the `games.json` side that the
steps above do not cover, because they live on the game's data, not on the
set page itself. Do these in the same commit as the set page:

- The game itself gets `cardSetName`: the set's own display name, exactly
  as it reads on the set page, for example "The Founder's Table". Add it
  beside `cardSet` (same game object). The "card cross-check" describe
  block in `tools/site.test.ts` (Task 5) checks the pair over every game in
  the real data: a game carrying `cardSet` with no `cardSetName` now fails
  the suite, so a skipped `cardSetName` is caught before it merges.
- Every result in that game gets a `card` block with three fields: `metal`
  (one of `foil`, `sapphire`, `copper`, `pewter`, which the pages name
  Foil, Rare, Uncommon, Common), `file` (the filename under
  `site/cards/<cardSet>/assets/`, nothing more), and `title` (the caption
  title exactly as it reads under that card on the set page, never a
  paraphrase).

A set that ships with some results carrying a `card` block and others
missing it is a half-done state. The same card cross-check (Task 5) catches
it: it fails whenever an asset under `assets/` is claimed by no result, or
by more than one, so an incomplete fill is caught before it merges. Finish
all of them yourself, before the commit that ships the set page.

## Player bio (optional, one paragraph)

A player's `bio` (their entry in the `players` array, top of `games.json`)
is one paragraph in Charlie's own words, written for the public to read on
that player's page. It follows the same dignity rule as everything else in
`site/`, and it is never lifted from the vault's private notes; write it
fresh for this page, even if a private note already says something similar.

Leave `bio` absent when there is nothing ready to publish yet. The page
simply renders with no analysis block in that case; an absent `bio` is a
complete, valid state, not a placeholder waiting to be filled.

## Adding a trophy

A new trophy is one entry in `tools/lib/trophies.ts`: an id, a name, an
earn line, a look, and, for anything derived from the record rather than
judged by a human at the table, a rule. That file is the single place a
trophy gets added; read its own header comment before adding one. Do not
copy its list of ids into this runbook: a copied list is a second list that
goes stale the moment the real one changes, and Charlie should always be
reading the one true list, not a snapshot of it.

After adding an entry, run the suite (`bun test tools`). It rejects a
malformed entry, such as a missing field or a rule left off a trophy that
needs one, before it can reach a page.

Two entries carry an audience, and a new one may too. A trophy with
`only` set to a player's slug appears on that player's page and nobody
else's; one with `except` set appears on every page but that player's. The
Cain and Abel bounty is the reason both exist: "knock out Gene" is hidden
from Gene, and its reverse, Abel's Triumph, is shown to Gene alone. An entry
never carries both (the suite rejects that), and an entry with neither is
shown to everyone. At publish time, `publish-game` halts if `results.json`
records an `only` trophy on any player but its own, the same way it halts on
an unknown id: fix the row, never the check.

Chip and a Chair is earned again every game a player appears in, so its
count on a player page is their nights at the table ("x3" after three).
Nothing records it; it is derived from the results like Champion is.

## Adding an archived game

`/archive/` (#39) holds every game the club played before the record on
`/games/` begins in July 2026: 2020's PokerStars seasons, 2025, and early
2026. When old notes turn up a game from before then, it goes into
`site/data/archive.json`, never into `games.json` - that file is only for
games on the spine, and an archive game will always be too early to belong
there.

Find the right season block in `site/data/archive.json` (or start a new
one, if the notes cover a season the file does not have yet - see
`tools/lib/archive.ts`'s own header comment for the season shape) and add
one entry to its `games` list. Every field but `date` is optional; leave a
field absent, rather than guessing, whenever the notes genuinely do not say:

- `date` - required, `YYYY-MM-DD`, unique across the whole file, and
  strictly before the record's own first game.
- `entrants` - a number, only when the notes recorded a turnout count.
  Leaving it absent prints "Entrants not recorded" on the page; it is
  never a good idea to write in a guessed number just to fill the field.
- podium - up to three finishers, each a `name`, an optional `handle`
  (the name the notes actually used, if different), and a `slug` only when
  that player also has a result on the record - that is what turns their
  name into a link to their own player page. An empty podium is a real,
  valid shape for a night with no result recorded at all.
  (podium is written here without backticks on purpose: the docs suite
  forbids a backticked trophy-registry id, and podium is one.)
- `bounties` - any of the five recognized kinds the notes recorded (see
  `tools/lib/archive.ts`'s `BOUNTY_NAMES` for the full list and their
  wording), same `name`/`handle`/`slug` shape as a podium entry, plus
  `kind`. An empty list is fine when the notes recorded none.
- `note` - one line, only when the game needs an explanation a bare
  podium cannot carry (a chop, a missing result).

Once the entry is added, run `bun tools/render.ts`. It checks the new entry
against the real record before writing anything - an unknown slug, a date
that lands on or after the record's own first game, a duplicate date, and
several other faults all halt the run with a message naming the offending
game, so a mistyped entry cannot reach the page. Fix what it names and run
it again. Once it succeeds, review the diff to `site/archive/index.html`
(and to `site/standings/index.html` and `site/games/index.html`, whose "This
record starts with..." line links to the archive) the same way any other
generated-page change gets reviewed, then run `bun test tools` before
committing.

## The weekly puzzle

Once a week between games, one real showdown hand from the last game becomes
a playable puzzle at `/wwyhd/`. Charlie writes one small data file; every
page is generated from it. The design is in
`docs/superpowers/specs/2026-09-20-what-would-you-have-done-design.md`, and
the steps below are the whole job.

**One-time, before the first puzzle ever merges.** Apply the schema so the
results table exists:

```
npx wrangler d1 execute poker-rsvp-db --remote --file site/schema.sql
```

(and the `--local` twin for rehearsal:
`npx wrangler d1 execute poker-rsvp-db --local --file site/schema.sql`). This
is the same command the consent tables already use above, and it is
idempotent: `schema.sql` is all `CREATE TABLE IF NOT EXISTS`, so running it
again on a database that already has the table changes nothing. Skip this
step every week after the first.

1. **Pick the hand.** From the last game's PokerNow log, take a hand that
   reached showdown and had a real decision in it; prefer one already
   written up in the recap. The seat player has to be someone who showed
   down, because their cards are the only ones that are real and that is
   what the disclosure below promises.
2. **Write the hand file**, at `site/data/wwyhd/<YYYY-MM-DD>-<n>.json`, one
   per puzzle, committed by PR like everything else. Every number that came
   from the log is copied from the log, never typed from memory: stacks,
   blinds, dealer, the real action list, the board, the cards that showed
   down. Then add the parts the log cannot give you:
   - `real.endStacks`, each player's stack at the START of the next hand,
     read off that next hand's `Player stacks:` line in the log. This is the
     number the check in step 3 replays against, so get it from the log and
     nowhere else.
   - a holding for every player who folded before showdown (`shown: false`),
     chosen to fit the line that player actually took
   - the rest of the runout, if the real hand ended before the river
   - the `title`, `setup` and `result` lines. Dignity rule, no em dashes,
     First name plus last initial beside the handle, same as any page.
     **The `title` and `setup` are shown BEFORE the hand is played**, in
     the page heading, the browser tab, every link preview (Discord, email)
     and the puzzle index, so they may name only what the visitor can see
     at the start: their own cards, their seat, the stacks, the action to
     them. Never an opponent's holding, the board, or how it ended. The
     first puzzle went out as "Seven-deuce against the aces" and the title
     gave the hand away (Mike, 2026-09-22); it is now "Seven-deuce in the
     cutoff". Everything the hand is about belongs in `result`, which only
     the reveal shows. **This is enforced:** step 3's check refuses a
     `title` or `setup` that names a rank the visitor cannot see (in an
     opponent's holding or on the board, and not in the visitor's own
     cards) or an outcome word ("flush", "set", "rivered", ...). It is a
     word list, so it can miss a clever spoiler and may one day refuse an
     innocent line: reword the line, never loosen the list for one file
     (`noSpoiler` in `tools/lib/wwyhd.ts`).
   - `opens`, and normally NO `closes`. A puzzle with no `closes` ranks
     forever, like an arcade high score: every visitor's first go counts
     whenever they play, and a tie goes to whoever got there first (Mike,
     2026-09-22). Add `closes` only for a puzzle that should stop ranking
     on purpose; when present it is the only source of truth for that, and
     nothing infers it from the next puzzle's `opens`.
   - `shareImage`, optional but normal: the picture a shared link unfurls
     with. Crop the live page's sit-down table (the seat's two cards up,
     nobody else's, no board) once it deploys, commit it as
     `site/wwyhd/assets/<id>-table.png`, and set `"shareImage":
     "<id>-table.png"`. A bare filename only; the check refuses a path or a
     URL. Without it the page previews with the foil card from the game the
     hand came from, which is acceptable but says nothing about the hand.
     `site/wwyhd/assets/` is the one hand-made folder under `site/wwyhd/`
     (the drift check skips it, as it does `site/hope-coin/assets/`), and
     the same crop is "the table image" step 9 emails.
3. **Check the file:**

   ```
   bun tools/wwyhd-check.ts site/data/wwyhd/<YYYY-MM-DD>-<n>.json
   ```

   It validates the file against `games.json` (an unknown handle halts, same
   as publish-game) and then replays `real.actions` through the same engine
   the browser runs, asserting the stacks it lands on are exactly
   `real.endStacks`. Exit 0 prints `ok <id>` per file, in the order given.
   Exit 1 names the first file that failed and why, on stderr, and stops
   there. Exit 2 means you named no file at all. A replay failure means the
   FILE is wrong, not the engine: reread the log, fix the input, never the
   check. Run it from the repo root; it reads `site/data/games.json`
   relative to the working directory.
4. **Render the pages:**

   ```
   bun tools/render.ts
   ```

   It writes `site/wwyhd/index.html` (the index: the current puzzle at the
   top, past ones below with their leaderboard winner) and one
   `site/wwyhd/<id>/index.html` per hand file. Everything under
   `site/wwyhd/` is generated and is never hand-edited, except
   `site/wwyhd/assets/` (share images, step 2). The player-facing
   code one level up, `site/wwyhd.js` and the `site/wwyhd-*.js` modules, is
   hand-written and is not touched by the renderer.
5. **Commit the generated pages** before testing, for the reason at the top
   of this runbook: the drift check re-runs the renderer for real and
   refuses while any generated path is dirty.
6. **Run the suite:**

   ```
   bun test tools
   ```

   It runs the same validation and the same replay over every committed hand
   file, so a wrong file cannot merge even if step 3 was skipped.
7. **PR.** Mike reads the title, the setup line and the result line. Merge
   on Mike's go, same as anything visitor-facing. Every push to `main`
   deploys.
8. **Play it on the live site before anyone is told.** Once it deploys,
   Mike plays the puzzle at `poker.kmikeym.com/wwyhd/<id>/` end to end, on a
   phone if he can, and reads `/wwyhd/` too. The first puzzle's spoiler
   title, unreadable caption and missing showdown pause were all found this
   way, after the tests were green (2026-09-22). His go on the email comes
   from this step, not from the PR.
9. **Email the poker list**: one line, the table image, the link. Mike
   sends, same shape as the portrait email, and it is also how the players
   in the hand find out their hand is this week's puzzle. The puzzle is
   deliberately not in the site's shared nav; the link travels by email and
   from `/wwyhd/`.

**The disclosure, verbatim.** The renderer puts this sentence on the page,
in the display voice:

> This is a simulation. The cards shown at showdown are the real ones. Everything else was filled in with what we judged likely.

It is on every puzzle page, the index included, not only on the reveal,
because a visitor can land anywhere. Past the visitor's first move away from
the real line the hand is a simulation and the page has to say so before
they play, not after. The reveal marks each authored holding and an authored
runout the same way, one by one.

**What ranks.** A visitor's first attempt is the one that ranks. Replays are
allowed and recorded and they do not rank, because the hand is deterministic
and a replay is a search for the ceiling rather than a second try at the same
puzzle. The page says so once, before the deal. Puzzles normally have no
`closes` date and rank forever. When a file does carry one, a result
submitted after it is recorded and does not rank, and the puzzle stays
playable.

## Portrait consent (per set, Tier 2b)

Card portraits ship only with the player's yes, given on a private page that
shows their actual card. Charlie stages the images; the tool does the rest.

### The pages and the email: one job each (Mike's standard, 2026-09-20)

This is the format. It was set by Mike on 2026-09-20 after a player who had
been emailed three times said of the old page: "I can't preview it or see
it. It's just kind of an idea and it's asking me to upload an image." It
binds whoever runs the next set, Charlie or Nova, and the tests enforce the
parts a test can reach. **The measure is decisions, not words**: every
sentence a player must weigh before acting, and every button, is load.

**Three pages, one job each.** The player sees exactly one of these:

| page | when | what is on it, and nothing else |
|---|---|---|
| ask | nothing staged | *That is your card from the &lt;Month&gt; set.* / *You can now upload a photo!* / their real card / *Your card has no art!* / *Select "Choose File" and upload an image. Some people use a photo, but it can be anything!* / the file control (zoom + drag composer appears once a file is chosen; button **Use this image**) |
| pick | crops staged | *Pick the one you like!* / the card / Crop A, Crop B / **Use this one** |
| done | approved | *Your image is in!* / their real card with the panel drawn in / *Your card will be updated soon.* |

The copy above is Mike's, verbatim (For Review, 2026-09-20). **Do not
rewrite it, tidy it, or add to it.** A change to any line goes to Mike as a
`.txt` in `~/Desktop/For Review/` first, then into
`functions/portrait/[token].js` AND `tools/portrait-lib.test.ts` together.

**What is not on any page, on purpose:**

- No decline button, anywhere. Not uploading is the no. A `declined` row in
  D1 renders as the ask.
- No stats line, no "on every card of yours from here on" sentence, no fine
  print, no privacy sentence. The standing rule and the device-privacy
  promise are still true and still enforced by code; they live in this
  runbook and in the email, not on the page.
- No "change your mind" section, no re-approve, no upload on any page but
  the ask. A player who wants a change tells Mike.
- Nothing is lime. Lime is the RSVP CTA only.

**The done page shows the full card.** After an upload the server holds only
the 620x236 panel, so the page draws it into the player's card in their
browser at the slot recorded in `games.json`. That is why minting a set has
one more step (below) and why the data suite fails a card without one.

**The email that carries the link is the same shape.** Mike sends it, in his
words. It shows the card and says one thing:

> Made you a poker card. Want your face on it? [the card image, inline]
> [the link]

Inline the card PNG (`/cards/<set>/assets/<file>`, public once the set page
is live); a plain-text Gmail draft turns the link into a google.com redirect
string, so send HTML with a real anchor. Do not describe the card, list what
we will not do with the photo, or explain the mechanics. Page 1 does the
rest. Charlie drafts unsent; Mike decides and sends (the standing division).

**Minting a set, the extra step.** After rendering the cards, from munger's
`ccg/`: `node measure-art.mjs <sheet.html>` prints one `[x, y, w, h]` per
card in sheet order (= card number). Put each into that result's
`card.art` in `games.json`. `bun test tools` refuses a card block without
it. Run `node check-clip.mjs <sheet.html>` first, as § Cards says.

### One-time setup (first set only)

Before the first set ever ships, run these commands from this repo's
root. The migration bullet below is the exception to "first set only": run
it against an already-deployed database too, since a database whose first
set shipped before this feature does not retroactively gain the column.

- Create the private bucket: `npx wrangler r2 bucket create poker-portraits`
  (running this again just reports the bucket already exists; harmless, but
  not silent)
- Apply the consent tables: `npx wrangler d1 execute poker-rsvp-db --remote --file site/schema.sql`
  (and the `--local` twin for rehearsal: `npx wrangler d1 execute poker-rsvp-db --local --file site/schema.sql`)
  This one is idempotent (`schema.sql` uses `IF NOT EXISTS`), so rerunning it
  later never breaks anything.
- Add the metal column to an already-deployed database (a database created
  from `schema.sql` fresh, after 2026-08-27, already has it and does not need
  this): `npx wrangler d1 execute poker-rsvp-db --remote --command "ALTER TABLE portrait_asks ADD COLUMN metal TEXT"`
  (and the `--local` twin: `npx wrangler d1 execute poker-rsvp-db --local --command "ALTER TABLE portrait_asks ADD COLUMN metal TEXT"`).
  Run this once per database. Running it again is harmless, it just errors
  with "duplicate column name", which you can ignore. This MUST run before
  deploying any version of the site that reads the `metal` column (the
  consent page's SELECT does, starting with this feature) - deploying first
  would 500 every existing portrait link.

### Every set

1. In munger, run `ccg/stage-candidates.sh` (Charlie's side). It produces
   `candidates/` with a `manifest.json` and `<handle>/<variant>.png` whole-card
   renders. Source photos never leave munger's gitignored `photos-raw/`. The
   manifest now also carries a `metal` per player (foil, sapphire, copper, or
   pewter, matching that player's card rarity); staging halts on a manifest
   entry missing it or naming anything else, same as an unknown handle - fix
   the input, never the check.
2. From this repo's root:
   `bun tools/portrait-asks.ts <path-to-candidates>`
   It validates the manifest against `games.json` handles (unknown handle
   halts, same as publish-game: fix the input, never the check), uploads the
   PNGs to the private `poker-portraits` R2 bucket, writes one ask per player
   into D1, and prints one link per player.
3. Hand the printed links to Mike. Sending them is HIS call and is held
   separately from any merge (they soft-reveal the set to the people on it).
   While `"portraitUploads": true` in `site/data/games.json` (the default
   from here on), a player can also skip the staged crops entirely and use
   their own photo instead: their browser dithers and composes it into the
   card art panel on their own device, and only that finished panel - never
   the original photo - is sent back to us. Using the picture on the page
   IS the approval; there is no separate confirm step for a self-upload.
   Either kind of yes is standing: it puts the image on every card of that
   player's from then on (see "Standing portraits" below).
3b. UPLOAD-ONLY ASKS, for a player nobody has a photo of (added 2026-09-01):
   `bun tools/portrait-asks.ts --stage-upload-only handle=metal[,handle=metal...] --set YYYY-MM`
   mints an ask with NO staged crops. The player's consent page then offers
   only the self-upload path: their own photo, dithered in their own browser,
   upload is approval, same as any self-upload. Metals are the four rarity
   names (foil, sapphire, copper, pewter), matching that player's card on the
   published set page; the page needs the metal to duotone the panel. Unknown
   handles halt, same as everywhere. Nothing goes to R2 at staging time.
   These asks age, answer, revoke, pull, and prune exactly like crop asks.
   Note that while uploads are flagged off, an unanswered upload-only page
   has nothing actionable on it (it says so neutrally); flip the flag before
   sending these links.
4. Check answers any time: `bun tools/portrait-asks.ts --status --set YYYY-MM`.
   (If it prints `retrying once`, see "When a wrangler call fails" below.)
   No admin page exists on purpose. A self-upload shows the same as any other
   approval, as `approved (self)`.
5. If a player asks in person to take their photo down:
   `bun tools/portrait-asks.ts --revoke <handle> --set YYYY-MM`
   That appends a declined row. It never deletes history: the ledger keeps
   the fact that consent was once given, and the latest row wins.
6. Before rendering any card whose status reads `approved (self)`, pull that
   player's panel down out of R2:
   `bun tools/portrait-asks.ts --pull <handle> --set YYYY-MM`
   That writes `<handle>-self.png` in the current directory (or wherever
   `--out <path>` says); use it as that player's art in the render, in place
   of a staged crop. A staged crop needs no pull, it already sits on disk
   under `candidates/`. `--pull` refuses (halts, never guesses) unless the
   latest answer for that handle/set is `approved`/`self` - nothing to fetch
   for a decline, a not-yet-answered ask, or an approved staged crop.
   Pull runs before prune (next step) on purpose: once the print render has
   the pixels it needs, deleting a kept panel is a choice, not an accident.
7. Asks die on their own 60 days after staging (the link 404s). After a set
   is settled, `bun tools/portrait-asks.ts --prune` deletes the now
   unreachable candidate PNGs of expired asks from the bucket, so faces
   without a yes do not sit in storage forever. It deliberately spares one
   thing: an expired ask whose latest answer is `approved`/`self` keeps that
   self panel instead of deleting it, because a self-upload lives nowhere
   but R2 (a staged crop also sits on disk in `candidates/`, so losing the R2
   copy of a crop only costs a re-upload, not the only copy of consented
   art). Prune prints each kept panel on its own line, for example:
   `kept: asks/2026-08/genet/self.png (approved self panel; pull it for the
   print render, then delete it deliberately with wrangler if you are done
   with it)`
   If you are genuinely done with a kept panel after the print render ships,
   delete it yourself with `npx wrangler r2 object delete
   poker-portraits/<key> --remote`. The explicit `--remote` matters here the
   same as it does on every other r2 command in this runbook: without it the
   command can silently hit local dev state instead of the real bucket, and
   this is a deliberate one-off delete you want to land for real. Prune will
   never do it for you.

Rehearsal: add `--local` to any command to run against `wrangler pages dev`
state instead of production. Nothing in this flow touches git: candidate
images live only in R2, answers live only in D1.

### Standing portraits (every approved image, Mike's rule 2026-09-09)

Once a player has approved an image, it is their card art in every set from
then on. No fresh ask per set, no per-card scope. This replaced the earlier
rule (a yes covered that image on that card only), and the consent page
says so before the player answers, so a yes given from 2026-09-09 on is
informed. Mike extended the four earlier approvals (bg, spladow, webvee,
nickmershon) by direction the same day; kmikeym's was standing already.

The mechanics, for every set:

- The finished panels live in munger at `ccg/portraits-approved/`, one
  file per player, with a README row saying where each came from (they
  also stay in R2; prune spares approved self panels on its own). A panel
  lands there the first time it ships on a public card, never before.
- At render time, attach every standing panel whose player is on the set
  to their card, the same way a staged crop is attached. Never stage a new
  ask for a player who has a panel; they have answered.
- Match the metal. A panel is a duotone from the shared ink (#101216) to
  one rarity tint, and the player's rarity moves set to set. If this set's
  metal differs from the panel's, re-tint before rendering: recover each
  pixel's position along the old ramp and re-emit it on the new one (no
  source photo needed; the Set 3 render did this for bg and spladow).
  Never ship a mismatched panel.
- A player who asks for their photo to come down: `--revoke` (step 5
  above), remove their file and row from munger, and re-render their card
  as the monogram. The revoke is the record; the ledger keeps the history.

### Turning uploads off

Self-upload is a standing feature, not a per-set toggle, but Mike can shut it
off at any time by signal. Flip `"portraitUploads"` to `false` in
`site/data/games.json`, PR that one-line change, and merge (every push to
`main` deploys). Consent already given does not evaporate: existing
`approved (self)` answers keep serving on their page and keep printing
exactly as before. The flip only stops new uploads - the upload block simply
stops rendering on every consent page from the next deploy on, flag-off and
no-ask/expired render the identical 404 on the endpoint itself.

## RSVP preflight + who has not RSVP'd (emails, Tier 2)

The roster table is seeded by hand from a gitignored file (emails never
enter git), so nothing in the repo can see whether the seed ever ran. It
sat empty for the site's first two weeks with every page rendering fine
(issue #26). The preflight makes that state loud:

```bash
bun tools/rsvp-status.ts             # roster rows + RSVP count for nextGame
bun tools/rsvp-status.ts --missing   # who on the roster has not RSVP'd yet
bun tools/rsvp-status.ts --who Gam   # who RSVP'd under a typed name: email + roster handle
```

`--who` answers "who is this?" when an RSVP shows a typed name instead of a
handle (the email matched no roster row). It prints the email, so run it
where the scrollback is yours. If the person is a regular, add them to the
roster with the seed procedure and they will show as their handle from the
next submit.

Run the counts line at the start of RSVP week (T-7) and before the
individual-outreach pass (T-4). `roster: 0 rows` means STOP and seed first;
the player list and seed procedure live in `K5M/Charlie/Poker/Poker
Roster.md`. `--missing` refuses to answer while the roster is empty, on
purpose: an empty result from an empty roster would be indistinguishable
from "everyone has RSVP'd."

Both verbs print to stdout only. `--missing` prints emails; that is the
allowed direction (stdout, never a file in this repo), but clear your
scrollback if you are screen-sharing.

## When a wrangler call fails

Both `portrait-asks.ts` and `rsvp-status.ts` talk to D1 and R2 through one
shared wrapper (`tools/lib/wrangler.ts`, issue #34). It applies two rules,
so you can read a failure without guessing:

- **wrangler printed an error**: the tool stops on the first try and shows
  wrangler's own message. That is a real problem (bad SQL, expired login,
  wrong binding). Fix it; do not just rerun.
- **wrangler exited nonzero with nothing on stderr**: this was seen three
  times on 2026-09-01 and 02 and cleared on rerun every time. The wrapper
  now retries that one call once by itself, printing
  `wrangler exited N with no output; retrying once` on stderr. You do not
  need to rerun by hand. If the retry also fails, the message says
  `failed twice` and shows both attempts' exit codes and output tails; that
  is worth debugging.

The retry wraps a single wrangler call, never a whole verb, so a staging
batch is never replayed (a replay could mint duplicate tokens).

## Reminder export (emails, Tier 2)

`wrangler d1 execute poker-rsvp-db --command "SELECT email FROM rsvps WHERE game='YYYY-MM-DD'"`
prints to stdout. Never redirect into a file inside this repo.
