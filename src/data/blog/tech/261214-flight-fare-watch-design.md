---
author: Jeff Yang
pubDatetime: 2026-12-16T02:55:43.000Z
title: "Flight fare watch — design blueprint"
tags:
  - flights
  - fares
  - design
  - python
description: "The build blueprint for a one-command fare scanner — nine stages, exact CLI defaults and error strings, the data and output contracts, and the check that keeps the page true to the code."
featured: false
draft: false
---

This page is the build blueprint for `flight-fare-watch`. The blueprint reproduces the current behaviour and does not invite a variant. Every stage, string, unit, ordering rule, and tie-break below comes from `scripts/watch.py`. The source observations in section 5 are the exception: they come from `reference/sources.md`.

**Skill:** [source on GitHub](https://github.com/j3ffyang/ai-thoughts/tree/main/.opencode/skills/flight-fare-watch) · [ClawHub](https://clawhub.ai/j3ffyang/skills/flight-fare-watch)

![Blueprint-style infographic of the flight fare watch pipeline: nine stages from args to exit, four fare sources feeding the scan, the local history store, the three outcomes that never look alike, and the exit codes](../../../assets/images/261214-flight-fare-watch.png)

The rule that governs every decision: a failed read, a filtered date, and a cheap fare must never look alike.

## How to read this page

- **error**: refuse to run. Print `error: <reason>` to stderr, send no query, exit `4`.
- **warn**: continue. Print `warn: <reason>` to stderr, drop the named source.
- Sections follow execution order. Pseudocode blocks are language-neutral.

## Request assumptions

When the request is vague, the agent uses these. They are call-site decisions, not filters: the tool applies whatever flags it is given.

- One adult.
- Economy.
- One-way.
- USD.
- Up to one stop.
- 24 hours of travel; widen the cap only when it is the sole reason a date has no fare.
- A bare date means the nearest future occurrence: "Feb 25" on 16 December 2026 is `2027-02-25`.

## 0. Invariants

Any reimplementation must keep these five.

1. Filters run after the fetch. A hard filter is never pushed to a source; the fetch may ask for a page size or a sort order, and the limits are applied after it.
2. The report labels a failed read as a failed read. It never presents one as an empty market.
3. One comparison uses one currency, one cabin, one passenger count.
4. History is append-only. A dropped offer never enters it.
5. The tool books nothing and schedules nothing.

## 1. Module map

| Path | Role |
| --- | --- |
| `scripts/watch.py` | the whole tool: CLI, adapters, filters, history, report |
| `reference/airlines.json` | airline name to IATA code data, 42 entries |
| `reference/sources.md` | the measurements behind section 5 |
| `scripts/requirements.txt` | `fast-flights`, `typing_extensions` |
| `scripts/requirements-booking.txt` | `playwright` |
| `scripts/check_flight_fare_watch_doc.py` | the doc check from section 14; it sits in the repo's `scripts/`, outside the skill |

## 2. Pipeline

Nine stages run in this order. Each stage consumes the output of the one above it; the offer list is the handoff between scan and filters.

```
args -> validate -> pairs -> scan sources -> filters
     -> history append -> trend -> render -> exit code
```

## 3. Stage contracts

### 3.1 Parse arguments

Read the CLI into one namespace. Apply these defaults.

| Flag | Type | Default | Meaning |
| --- | --- | --- | --- |
| `--from`, `--to` | string | required | IATA airport or city code |
| `--start` | string | required | first allowed departure date, `YYYY-MM-DD` |
| `--days` | int | 3 | departure window width |
| `--trip` | string | one-way | `one-way` or `round-trip` |
| `--return-days` | int | none | return window width |
| `--min-return-days` | int | 1 | earliest gap before the return leg |
| `--airlines` | string | none | preferred airlines, comma separated, code or name |
| `--only-airlines` | flag | off | make `--airlines` a hard filter |
| `--max-stops` | int | 1 | stop cap, `0` nonstop only, `-1` any |
| `--max-duration` | float | 24 | hour cap, `-1` any |
| `--cabin` | string | economy | `economy`, `premium-economy`, `business`, `first` |
| `--pax` | int | 1 | adult passengers |
| `--currency` | string | USD | ISO currency, upper-cased, never converted |
| `--source` | string | google | `google`, `booking`, `duffel`, `travelpayouts`, `auto` |
| `--data-dir` | string | ~/.local/share/flight-watch | history location |
| `--from-city`, `--to-city` | string | none | display labels overriding source city names |
| `--target` | float | none | flag fares at or below this price |
| `--json` | flag | off | machine-readable output |
| `--spacing` | float | 3.0 | seconds between two queries |
| `--retries` | int | 2 | extra tries per failed date |
| `--proxy` | string | none | proxy for the Google adapter |
| `--browser-path` | string | none | Chromium binary for the Booking adapter |
| `--booking-warm` | int | 4000 | milliseconds to warm the Booking session |

### 3.2 Validate

Upper-case and strip `--from` and `--to`. Collect every failure, then stop if the list is not empty. A `--start` that does not parse ends the collection at that point.

| Condition | Message |
| --- | --- |
| a code is not three letters | `error: --from must be a three letter IATA code, got 'XX'` |
| the codes match | `error: --from and --to are the same airport` |
| the start date does not parse | `error: --start must be YYYY-MM-DD, got '...'` |
| the start date is past | `error: --start 2020-01-01 is in the past` |
| days below one | `error: --days must be at least 1` |
| pax below one | `error: --pax must be at least 1` |
| return days below one | `error: --return-days must be at least 1` |
| gap exceeds the return window | `error: --min-return-days is larger than --return-days` |
| stop cap below -1 | `error: --max-stops must be -1, 0, or more` |
| hour cap invalid | `error: --max-duration must be -1 or more than 0 hours` |
| hard airline filter with no airline | `error: --only-airlines needs --airlines` |
| currency not three letters | `error: --currency must be a three letter code, got '...'` |
| unknown source name | `error: unknown --source foo; known: google, duffel, travelpayouts, booking` |
| no source usable | `error: no usable source: travelpayouts, duffel` |
| a named source lacks a prerequisite | `warn: source duffel skipped, set DUFFEL_TOKEN` |

Round-trip with no `--return-days` copies `--days`. Resolve `--airlines` into match tokens, see section 7.

Source selection:

```
names = split(opts.source) ; if names == ["auto"]: names = every adapter that is available
if any name is unknown: error
usable = adapters whose needs are met
if source != "auto": warn for each unavailable named source
if usable is empty: error ; else sources = usable
```

### 3.3 Build pairs

```
departures = start + i, for i in 0 .. days-1
one-way:     one pair (departure, none) per departure
round-trip:  for each departure, for n in 0 .. return-days-1:
                 (departure, departure + min-return-days + n)
```

Queries per run = pairs x sources.

### 3.4 Scan

```
for pair in pairs:
    for source in sources:
        if not first query: sleep(spacing)
        scan = try_scan(source, pair)
```

`try_scan`:

```
attempts = retries + 1
for attempt in 0 .. attempts-1:
    scan = adapter.scan(pair)
    if scan.offers or not scan.error: return scan
    if more attempts: sleep(spacing * (attempt + 1))
return last scan
```

A scan never raises. Missing dependency, missing token, or network failure becomes `Scan.error`.

### 3.5 Filters

Apply section 8 to the flattened offers. Record the number dropped. The kept list feeds history and the report.

### 3.6 Persist

`run_id` is UTC `%Y%m%dT%H%M%SZ`. Open `<data-dir>/runs.jsonl` in append mode and write the run's records:

- when a scan has no offers, write a failed record with `status : failed` and `error`
- otherwise write one record per kept offer with `status : ok`

Create `--data-dir` when it does not exist. Load history before appending, so the current run never enters its own baseline.

### 3.7 Trend

Compute the median per pair from earlier runs, see section 9. The value feeds the `vs median` column only.

### 3.8 Render

Build the text report. Build the JSON payload instead when the user passes `--json`. Ordering rules are in section 12.

### 3.9 Exit

```
if no offer survived the filters:  3
elif any scan had no offers:       2
else:                              0
```

A refusal check returns `4` earlier and skips every stage above.

## 4. Data contract

| `Offer` field | Type | Unit |
| --- | --- | --- |
| `source` | str | adapter name |
| `price` | float or None | whole currency units, tax included |
| `currency` | str | ISO code from the source |
| `airlines` | list of str | IATA codes, upper case |
| `airline_names` | list of str | names as the source gives them |
| `airline_map` | dict | code to name, for the legend |
| `stops` | int or None | stop count |
| `stop_codes` | list of str | connection airports, per direction |
| `duration_min` | int or None | air time, layovers excluded |
| `elapsed_min` | int or None | total time, layovers included, Booking only |
| `depart_date` | str | requested `YYYY-MM-DD` |
| `return_date` | str or None | requested `YYYY-MM-DD` |
| `legs` | list of `Leg` | ordered sectors |
| `bookable` | bool | true only for a live offer |
| `note` | str | source caveat |
| `link` | str | search or booking link, may be empty |
| `origin_city` | str | Latin city name, may be empty |
| `destination_city` | str | Latin city name, may be empty |

| `Leg` field | Type | Unit |
| --- | --- | --- |
| `origin` | str | IATA code |
| `destination` | str | IATA code |
| `depart` | str | local `YYYY-MM-DD HH:MM` |
| `arrive` | str | local `YYYY-MM-DD HH:MM` |
| `carrier` | str | IATA code, may be empty |
| `flight_number` | str | number without the carrier prefix |

| `Scan` field | Type | Meaning |
| --- | --- | --- |
| `depart_date` | str | the pair read |
| `return_date` | str or None | the pair read |
| `source` | str | adapter name |
| `offers` | list of `Offer` | empty on a failed read |
| `error` | str or None | reason when `offers` is empty |

## 5. Source contract

Every adapter fills `offers` or sets `error`. None of them raises.

### Google Flights

```
q = create_query(
      flights=[FlightQuery(date, from, to) per leg],
      trip=trip, seat=cabin, passengers=Passengers(adults=pax), currency=currency)
results = get_flights(q, proxy=proxy)
```

- Never pass `max_stops` into the query. The parser returned `IndexError` on every date of a test when the query carried `max_stops`.
- `price` comes from `Flights.price`.
- `airlines` are names. Map them to codes with the `metadata.airlines` pairs, name to code.
- Legs come from `Flights.flights`: `from_airport.code`, `to_airport.code`, `departure`, `arrival`, `duration` in minutes.
- Air time is the sum of leg durations. Elapsed time stays `None`.
- Failure text: a `FlightsNotFound` or `errorHasStatus` page reads as "no readable result page for this date (near-term layout or blocked)". A missing script block reads as "page returned without a readable result block (retry later)".

### Booking.com

- Endpoint: `https://flights.booking.com/api/flights/`.
- Warm the session first: load `https://www.booking.com/flights/index.en-us.html` in a browser, wait `--booking-warm` milliseconds, then call the API through the same context.
- A cold API call returns `403`. The warm call returns `200` with JSON.
- Parameters: `type` (`ONEWAY` or `ROUNDTRIP`), `cabinClass` (`ECONOMY`, `PREMIUM_ECONOMY`, `BUSINESS`, `FIRST`), `adults`, `depart`, `return`, `from`, `to`, `currency`, `locale=en-us`, `sort=CHEAPEST`.
- Price: `priceBreakdown.total`, proto3 money.
- Legs: `segments[].legs[]`. Air time is the sum of leg `totalTime`. Elapsed time is the sum of segment `totalTime`. Both are seconds.
- Carriers: `legs[].flightInfo.carrierInfo.marketingCarrier`. Names from `carriersData[]`.
- City names: `departureAirport.cityName` and `arrivalAirport.cityName`, kept only when Latin script.
- Link: `https://flights.booking.com/flights/{from}-{to}/` plus the same query string.
- A non-200 answer sets `error` to `booking API HTTP <status>`.
- The API returns its cheapest fifteen offers only.
- The session closes after the last query, even when a query failed.
- Chromium lookup order: `--browser-path`, `BOOKING_CHROMIUM`, `/usr/bin/chromium`, `/usr/bin/chromium-browser`, `/usr/bin/google-chrome-stable`, `/usr/bin/google-chrome`, then the Playwright bundle.

### Duffel

- Endpoint: `https://api.duffel.com/air/offer_requests?return_offers=true`.
- Headers: `Authorization: Bearer $DUFFEL_TOKEN`, `Duffel-Version: v2`.
- Body: `data.slices[]` with `origin`, `destination`, `departure_date`, `data.passengers[]` of type adult, and `data.cabin_class`.
- Price: `offers[].total_amount` with `total_currency`.
- Legs: `slices[].segments[]`, carriers from `marketing_carrier.iata_code`, names from `owner.name`.
- Duration: `segments[].duration` in ISO-8601, for example `PT4H20M`.
- Offers are bookable and carry an expiry.

### Travelpayouts

- Endpoint: `https://api.travelpayouts.com/aviasales/v3/prices_for_dates`.
- Parameters: `origin`, `destination`, `departure_at` as `YYYY-MM`, `return_at`, `one_way`, `currency` in lower case, `sorting=price`, `limit=30`, `token`.
- Keep a row only when `departure_at` starts with the requested date.
- Price: `price`. Stops: `transfers`. Airline: `airline`. Duration unknown.
- Travelpayouts serves cached prices. The tool never marks those offers bookable.

## 6. Normalisation

| Rule | Detail |
| --- | --- |
| proto3 money | `units + nanos / 1e9` |
| Booking time | seconds, divide by 60 for minutes |
| ISO-8601 duration | parse `P{d}D`, `T{h}H`, `{m}M`, missing parts are zero |
| airline codes | upper case, mapped from names by adapter metadata |
| stop codes | arrival airport of each leg except the last, per direction |
| round-trip stops | turnaround never counts as a stop |
| city names | keep only Latin script unless a display flag overrides |
| layover | `elapsed_min - duration_min`, shown when above 59 |

## 7. Airline matching

Resolve each name once, at startup.

```
if token is two letters:                    code = upper(token)
elif token.lower() in aliases:              code = aliases[token.lower()]
else:                                       fragment = token.lower()
```

A code token matches when the offer carries that code. A fragment matches as a substring of the offer names or codes, case-insensitive.

The alias data lives in `reference/airlines.json`, 42 entries, name to code. Examples: `jal` to `JL`, `air china` to `CA`, `united` to `UA`. A missing file leaves the table empty, and fragments still match.

Preference is soft. The report gives the cheapest fare overall and the cheapest fare per named airline, with the premium between them. `--only-airlines` turns the preference into a filter.

## 8. Hard filters

| Filter | Drops an offer when |
| --- | --- |
| `--max-stops 0` | the itinerary has any stop |
| `--max-stops N` | the stop count exceeds N |
| `--max-stops -1` | never |
| `--max-duration H` | elapsed time, or air time when elapsed is unknown, exceeds H hours |
| `--max-duration -1` | never |
| `--only-airlines` | no airline matches a named airline |

Only Booking reports elapsed time. Google reports air time, so the hour cap runs looser there in practice. An offer whose stop count or duration is unknown is kept: the cap only drops a value it can compare.

## 9. Median

```
select earlier records where
    route, trip, cabin, pax, currency match
    max_stops and max_duration match
    depart_date matches, and return_date matches
group by run_id, take each run's cheapest price
if fewer than 3 groups: no baseline
else: median of the group minima
```

`vs median` is `(price / median - 1) * 100`, formatted `+0%`. The current run never joins the baseline.

## 10. Statuses

| Status | Condition | Meaning |
| --- | --- | --- |
| a price | at least one offer survived | a real fare |
| `NOT RETRIEVED` | the source returned no offer | a failed read |
| `FILTERED` | offers arrived and all broke a limit | a limit emptied the date |

`FILTERED` and `NOT RETRIEVED` must never share a label.

## 11. Exit codes

| Code | Condition |
| --- | --- |
| `0` | every scan returned offers, and at least one survived the filters |
| `2` | at least one scan returned no offers, and at least one offer survived |
| `3` | no offer survived the filters |
| `4` | a refusal check failed, or no source is usable |

## 12. Output contract

### Console layout

Columns, in order, with widths.

| Column | Width | Format |
| --- | --- | --- |
| `date` | 12 | left |
| `return` | 12 | left, `-` when one-way |
| `price` | 9 | right, zero decimals |
| `airline` | 16 | left, codes joined by comma, truncated |
| `stops` | 14 | right, `count CODE/CODE` |
| `dur` | 7 | right, `NhMM` air time |
| `lay` | 7 | right, `NhMM`, `-` when unknown |
| `vs median` | 10 | right, percentage or `no baseline` |
| `source` | 13 | left |

Blocks, in this order, each only when its condition holds:

```
header line     route codes, optional city names, trip, cabin, pax, currency
table           one row per pair, pairs sorted by (departure, return)
airlines        code to name, order of first appearance among the best offers
filters removed count and the active limits, when at least one offer was dropped
by source       sorted source names, cheapest per pair, more than one source only
preferred       one line per named airline, premium against the overall cheapest
target          offers at or below --target, sorted by price, first five
book            one link per pair, from an offer that carries one
disclaimer      Prices are indicative until checkout. Bags, seats and card fees are added by the seller.
```

After the report, print the failed list when scans failed. Then print one summary line with the offer count, the query count, and the history path.

### `--json`

| Key | Contents |
| --- | --- |
| `run_id` | UTC run stamp |
| `query` | origin, destination, trip, cabin, pax, currency, sources, pairs |
| `offers` | offer records sorted by departure then price |
| `not_retrieved` | one entry per failed scan with its error |
| `filtered_out` | count of dropped offers |

Output goes to stdout with two-space indent.

### `runs.jsonl`

An offer record holds every `Offer` field plus the derived `signature`, `run_id`, `origin`, `destination`, `trip`, `cabin`, `pax`, `max_stops`, `max_duration`, `status`.

`signature` is a stable identity string built from the source, both dates, the sorted airline codes, the stop count and the first departure time. The tool stores it for external deduplication and never reads it back.

A failed record holds `run_id`, the route, the pair, `source`, the two limits, `currency`, `status : failed`, `error`.

The file is the tool's only memory. It is written after the filters, so a dropped offer never reaches it, and read before the current run is appended, so a run never sets its own baseline. A failed record carries no price, which keeps an outage out of the median; a date where every offer was filtered writes no record at all, so it contributes nothing rather than a zero. Nothing prunes the file: deleting it is the only way to reset the baseline, and the median itself never appears in `--json`.

## 13. Deliberate non-goals

No currency conversion. No booking. No self-scheduling. No price guessing for a failed date.

## 14. Verification

```sh
python3 scripts/check_flight_fare_watch_doc.py
```

That check parses the code. It fails when a flag, field, endpoint, alias, output key, or exit value in this page no longer matches. CI runs it on pushes and pull requests that touch this page, the skill or the checker.

It compares names and values, not behaviour: it can tell that a field exists, not that the stage handling it does the right thing. The behavioural claims here are checked against the code by hand.

btw, i use arch
