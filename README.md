# Forecast Adventure

A one-page family calendar and adventure forecast. Each day has a tile showing who's around, an activity suggestion, the weather and any court bookings. Flip a tile to see whether that day suits skydiving, kiteboarding, climbing or tennis.

**Live page:** https://kylesaltersanders-oss.github.io/forecast-adventure/

## How the page is laid out

- **Today comes first.** The first tile is always today in Sydney time, with the next days after it. Past days are folded under "Earlier days".
- **On a phone,** tiles stack in one column above the at-a-glance list. The next seven days show first, with a button for the rest.
- **On a tablet or a phone on its side,** tiles sit in as many columns as fit.
- **On a computer,** tiles run seven across, starting from today's weekday.

Below the tiles are activity options, court bookings, sport-by-sport forecasts, climbing suggestions, and the rules behind the go, maybe and no lights.

## Where the information comes from

| What | Source | Updates |
| --- | --- | --- |
| Weather | [MET Norway](https://api.met.no/), fetched by your browser | Each time the page loads |
| Court bookings | `courts.json` | When that file is changed |
| Calendar, activities and climbs | Built into `index.html` | When that file is changed |
| Activity picks and added climbs | Your own browser's storage | Straight away, on that device only |

The forecast gives average wind, not gusts. Check conditions locally before you go.

## Files

- `index.html`: the whole page, including its styles, scripts and calendar data. There is no build step.
- `courts.json`: court bookings, as a list of `date`, `time`, `court`, `kind`, `who` and `group`.

## Run it locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly also works, but may show the older court bookings built into the page.

## Privacy

This repository and its page are public. Anyone can read everything in them, including the calendar data. The page asks search engines not to index it, but that doesn't make it private.

Weather data from MET Norway, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
