# Hollywood Gin Scorer

A single-file scorecard for two-handed Hollywood gin rummy. No build step, no
dependencies, no network calls — one `index.html` that runs anywhere.

**Live:** https://scmaurer.github.io/gin-rummy-scorer/

## What it does

- **Hollywood scoring** — three games at once. A player's first win scores in
  Game 1, the second in Games 1–2, the third and every one after in all three.
- **T-charts** — each game keeps the familiar two-column running tally, with
  Player 1 in red and Player 2 in blue.
- **Rolling** — start a fresh Hollywood mid-session at the same stakes, double,
  or triple. Every later hand feeds all live sets at once, each on its own
  column progression.
- **Money that ties out** — each game shows its own line-by-line breakdown, so
  the total can always be traced back to the chart above it.
- **Autosave** — the match is written to browser storage after every change and
  comes back on its own if the page is closed, refreshed, or the phone sleeps.

## Settlement

Each game settles on its own when someone reaches the target (150 by default):

```
$/game  +  (box difference × $/box)  +  (point difference × $/point)
```

multiplied by the roll's stake multiplier, and doubled again if the loser
finished on zero and skunks are enabled.

The header carries two figures: **settled**, counting closed games only, and
**including open**, which adds every live game valued as it currently stands.
A live game only carries the skunk double once the leader is past 99, so an
early blank doesn't inflate the running count.

## Keeping records

The match is stored as its settings plus an event list, so a saved file is a few
KB and replays into the exact board — every T-chart and dollar figure, not just
a final number.

- **Backup File** downloads that record as JSON.
- **Restore File** loads one back, on any device.

Browser storage is per-browser and a cache clear wipes it, so take a backup at
the end of a session you care about. On iOS, storage for a site you haven't
opened in a while can be evicted — adding the page to your Home Screen makes it
considerably stickier.

## Running it

Open `index.html` in any browser. That's the whole install.
