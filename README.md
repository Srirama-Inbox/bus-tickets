# bus-tickets: Bus Ticket Finder Agent

Compare real bus fares across Indian booking sites (redBus, AbhiBus, ixigo, MakeMyTrip, Paytm, APSRTC, TGSRTC) and book the cheapest bus on the official site.

## How it works

| Step | What happens |
|---|---|
| 1. Trip | The traveller enters From, To, travel date and passengers |
| 2. Search | The agent opens each real booking site; redBus opens with route and date already filled in |
| 3. Compare | The traveller enters the cheapest fare seen on each site; the agent highlights the cheapest bus with enough seats, the total and the saving |
| 4. Book | One click opens the winning site to choose a seat and pay securely |

## Files

| File | Purpose |
|---|---|
| index.html | The Bus Ticket Finder app (open it, or use the GitHub Pages link) |
| fare_comparison_hyderabad_visakhapatnam.md | Real fare snapshot: redBus vs AbhiBus tables and the final comparison |

## Sample result (Hyderabad to Visakhapatnam, 14 Dec 2026, checked 13 Dec 2026)

| Category | redBus | AbhiBus | Cheapest |
|---|---|---|---|
| Cheapest bus overall | Rs 419 (FlixBus) | Rs 372 (FlixBus) | AbhiBus |
| IntrCity SmartBus | about Rs 573 | Rs 523 | AbhiBus |
| APSRTC | Rs 1,041 | Rs 1,041 | Same |
| TGSRTC | Rs 1,039 | Rs 1,272 | redBus |

Fares change by the minute; always re-check on the site before booking.

## Design decisions

**Real fares only.** No made-up data; prices come from each site's live search results.

**Human in control.** The agent recommends; the traveller books and pays on the official site.

**No sensitive data.** The page stores nothing, sends nothing and never asks for bank details.

**Why prices are not read automatically.** Browsers block one site from reading another site's pages, and booking sites' terms do not allow automated collection. A production version would use the platforms' partner APIs.

## Roadmap

Partner API integration for automatic fares, fare alerts for a route and date, and a seat-availability check before booking.
