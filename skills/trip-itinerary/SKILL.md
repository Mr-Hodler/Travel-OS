---
name: trip-itinerary
description: >-
  Build the single Travel page for a trip in the Notion Travels & City database, with flights, transfers,
  accommodation, events and a day-by-day table taken from the real bookings in email and calendar, never
  reconstructed from memory. One trip is one page even when it crosses several cities or several countries.
  Produces the red DA RISOLVERE callout that names every agenda conflict, missing code and unbooked leg
  while there is still time to fix it. Use when the user says "fai l'itinerario", "pagina viaggio per",
  "organizza il viaggio a", "metti i dati di volo e hotel", "prepara la pagina del viaggio",
  "build the itinerary", "trip page for", "put the flight and hotel data in", or hands over a booking
  confirmation and expects a page out of it.
---

# Trip Itinerary

The operational skill of Travel OS. It turns what is already sitting in four mailboxes and a calendar into one Travel page that answers, for any hour of the trip, where he is supposed to be and what he is missing. Its value is not the pretty table. It is the red callout at the top that says the 14:00 call falls while he is at 10.000 metres and the lockbox code never arrived.

## When to use
- "Fai la pagina per Helsinki + Varsavia."
- A flight or hotel confirmation lands and the trip has no page yet.
- The trip exists as a page but new bookings have arrived and the day-by-day table is stale.

Not for: writing or refreshing the Nation and City pages behind the trip, which is `nation-city-pages`. Not for the final sweep 48 hours out, which is `pre-departure-check`.

## Mandatory reading, before writing anything

- `knowledge/notion-travel-db.md`: the three data sources, the exact property names, the relation order, the naming conventions.
- `knowledge/page-standard.md`: the output contract, **the density budget and the form rules in `How to write a line`**, the style rules, the verification pass.
- `knowledge/research-standard.md`: what must be checked live, and the rule that trip data comes from the inbox and not from the web.
- `knowledge/drive-convention.md`: the Drive folder behind every trip, its canonical names, what belongs in Drive and what belongs on the page.
- `references/inbox-harvest.md`: the query patterns per account and the subagent brief for oversized results.
- `references/page-skeleton.md`: the simplified section list, the table columns, the row colours.

Then `notion-fetch` the Travel template (`1da87313-332c-808c-9e0b-df99c23f031e`). The ids in the knowledge file save a search, they do not replace reading the template.

## One trip, one page

A trip that touches Helsinki and Warsaw is one Travel page with two `Nations` relations, two `City` relations, and one day-by-day table that runs straight through the border. Splitting by city has been done once and was wrong: it duplicates the flight, hides the transfer between the two legs, and makes the conflict callout impossible because no single page sees the whole week.

Relations resolve one way. The Nation pages exist before the City pages, and both exist before the trip, or the relations have to be patched by hand afterwards.

## Data collection

Everything factual comes from the inbox and the calendar. Nothing is reconstructed from the conversation, and nothing is rounded: a PNR, a lockbox code, a departure time and a price are either exact or useless.

1. **Spark, all four accounts.** `search` with a `newer_than:` filter over the window that contains the booking traffic, then `emails` with `from:` for the senders that are already known to matter: Navan, Trip.com, Airbnb, Booking, the airline itself, the event organiser. Run per account. A confirmation sitting in the account nobody thinks of is the usual cause of a missing leg.
2. **Gmail**, for the account it covers, whenever a Spark result is truncated to the preheader. Spark returns enough to tell you the email exists; Gmail returns the body with the code in it.
3. **Every calendar, not one.** `list_calendars` first, then read each of them over the trip dates plus a day either side: the private one, the company ones, the routine or focus calendar, any calendar shared with him. Meetings, side events, and the recurring commitments that nobody thinks of as travel-relevant until they collide with a flight.
   - **A work calendar shared as free/busy only still produces conflicts.** The event has no title, but it has a start, an end and the organiser's time zone. A busy block is a commitment: convert it to the local time of the place he will be, and if it lands in a flight, a transfer or the middle of the night it goes in the callout.
   - **Recurring home commitments** (training, lessons, a weekly call, a standing dinner) are listed once on the page as `assente` with the dates, so he can cancel them in one go.
   - **An event whose nature the calendar does not say**, a bare first name, a word, is not guessed: the page says what time it falls at locally and asks whether it is a call or an appointment in person.
4. **The trip's Drive folder**, under `05_Viaggi`, named `YYYY.MM_Destinazione`. It is a source on the same footing as the inbox, not a backup of it. The booking PDFs are filed there by leg and by stay: flight itineraries and receipts under `Transport/`, hotel receipts and check-in vouchers under `Stay/`, plus the `Itinerario e Costi` spreadsheet at the folder root when the trip has one. Read them whenever the email is not enough, which is the usual case for a booking made on Trip.com or forwarded by somebody else: the PDF carries the terminal, the room type, the check-in window and the cancellation terms that the confirmation email summarises away. Where the folder and the inbox disagree, the document wins and the discrepancy goes in the callout.
5. **Fill `Drive link`** on the Travel page with that folder, the folder itself and not one file inside it. A page built from documents that does not say where they are sends the next reader back to the inbox. Leaving it empty is a defect `travel-db-audit` will report.

**A trip that has no Drive folder yet gets one**, created before the page is written, named `YYYY.MM_Destinazione` with `YYYY.MM` the start month, with `Transport/` and `Stay/` inside it and a numbered subfolder per leg and per stay. The canonical names, and the reason each one was chosen over the variant it replaces, are in `knowledge/drive-convention.md`. File the confirmations found in the inbox into it as they are read, then link it. Passports, visas and ID scans go in `ID & Visa/<Person>/` in Drive and never into the Notion page.

**When a search result is too large.** Spark searches over a wide window can exceed the token limit and get written to a file instead of returned. Do not read that file into the main context: it will fill it with hundreds of irrelevant messages and the page will be written with no room left to think. Delegate it to a subagent with an explicit extraction brief, naming the fields wanted back and the format, so what returns is a compact table of bookings and not raw mail. `references/inbox-harvest.md` carries the brief to hand over.

## Page structure

Reproduce the template. For a trip that is not complex, the simplified shape in `references/page-skeleton.md` applies: flights and transfers, accommodation, one single chronological table holding every fixed commitment, the day-by-day block G1 to Gn, the free day if there is one, per-city logistics, the checklist. One table for the whole trip, not one per city.

Travel rows, meaning flights and transfers, get a green row background. Days that are fully committed by work get a blue one. The colours are the fastest read on the page: green is when he is moving, blue is when he is not free.

## Density and form

The same complaint that produced the density budget applies to a trip page, and harder: this page is read
standing in an airport. **The caps and the form rules are in `knowledge/page-standard.md`, sections
`Density budget` and `How to write a line`**, and the ones that bind here are:

- **One numbered section: 4,500 characters. One table cell: 300. One block of prose: 3 consecutive lines,
  then it becomes a table or a list.** A Travel page has no body cap of its own because its length is set
  by the number of days, but a day that needs more than a row and a note is a day that is hiding a
  decision nobody has made yet.
- **A table beats a paragraph** whenever there are more than two comparable entries. On this page that is
  almost always: legs, stays, transfers, meetings, costs. Prose is for the callout and nothing else.
- **One line, one fact.** A PNR, a time, a platform, a code, a price. No sentence explaining why the
  transfer is tight: if it is tight, it goes in the `DA RISOLVERE` callout as a line with a deadline.
- **Bold on the search key**, so the time, the code, the gate, the address. The reader is scanning for one
  string, not reading.
- **The link goes on the name** of the airline, the hotel, the venue. Never on `clicca qui`.
- **No datum in two places.** A flight time written in the flights table and again in the day-by-day is
  two times that will disagree after the first schedule change. The day-by-day names the leg and stops.
- **Compressing is not cutting.** Every code, time, price, address and `da verificare` survives. Losing a
  lockbox code to brevity is the one failure on this page that cannot be recovered on the day.

## The DA RISOLVERE callout

A red callout at the very top of the page, before section 1. This is the part of the page that is worth the most, and it has to be hunted for rather than waited for. Nothing arrives labelled as a problem.

Look for, at minimum:

- **Agenda conflicts.** A call scheduled while he is in the air, a meeting that starts before the transfer from the airport can plausibly end, two commitments in two cities on the same afternoon.
- **Missing data.** A lockbox or door code that was promised and never sent, an address with no street number, a transfer that nobody booked, a return leg that does not exist, an event ticket that was never confirmed.
- **Awkward limits.** No checked baggage on a week-long trip, a fare with no changes allowed, a card that will not work at the destination, a hotel with no early check-in on a morning arrival.
- **Deadlines that close before departure.** The last day of free cancellation on every booking, the online check-in windows, the entry form that opens 72 hours out, the restaurant or activity that books up. Each one as a line with its date.
- **Inconsistencies.** What he told somebody in an email against what the ticket says. If he wrote "arrivo lunedì sera" and the ticket lands Tuesday 01:20, both parties are wrong and somebody is waiting at the airport on the wrong day.

Each entry is one line: what is wrong, and the one action that closes it. An item with no action is an observation, and observations go elsewhere in the page.

## Arithmetic and sanity checks

Run these before the page is called finished. Each one has failed in real life.

- **Sum the costs**, and split them into what the employer pays and what he pays. A total that mixes the two is useless to both. State the exchange rate and its date where a conversion is involved.
- **Check the flight times against the time zones.** A departure and an arrival that imply a two hour flight on a route that takes five means the arrival is in local time and the duration in the page is wrong.
- **Check the check-out time against the flight time.** This is the classic failure: a 06:40 flight and an 11:00 check-out means either the last night is wasted or the last night was never booked. Say which.
- Check that every day between the first arrival and the last departure has a bed assigned to it. A gap of one night is a booking nobody made.

## Daily suggestions that survive contact with the day

He works remotely and trains every day. That means the realistic unit is a two hour slot, not a free day. One suggestion per day, placed in a slot that actually exists, near where he is already going to be. A day that work has taken entirely stays empty of tourism: writing three museums into it is a page that will be ignored, and a page that is ignored once stops being read.

The free day, if the trip has one, is the only place a half-day plan belongs.

## Work, time zones and the typical day

He works during the trip, so the page has to say when, in the time of the place he is in. Whenever the trip changes time zone, or he has said he will work while away, the page carries a `Fuso orario e giornata tipo` block under the chronological table:

- **The offsets, in one line:** local against home, and against the time zone of the people he calls most. An offset that changes during the trip because of daylight saving says so with the date.
- **The typical day as a table**, columns `Locale`, `Casa` and, when relevant, the counterpart's time, with the blocks: training, focused work while home is asleep, work overlapping home office hours, free time, the window for late calls. The daily work target is the one he stated; if he has not stated one, ask.
- **Every work commitment converted.** A slot at 18:00 home time is written with its local time beside it. One that falls between 23:00 and 06:00 local is flagged, with one concrete alternative to propose to the organiser, never a vague "spostala".
- **Activity days keep the total.** A day with a half-day excursion shows where the hours of work moved, early morning or evening, so the total still holds or the page says that day is shorter.

## Prima di partire

A checklist is not a packing list. The `Prima di partire` list is the to-do that has to be closed before the first leg, each item with a **deadline date**, and it is derived from the bookings, not from a generic template. At minimum:

| Area | What to check | Deadline from |
| --- | --- | --- |
| Entry | visa, ETA or electronic arrival card, and the window in which it can be filed; passport validity against the destination rule | the official immigration source |
| Flights | online check-in window per leg, seats, baggage allowance against the length of the trip | each airline |
| Bookings | the last day of free cancellation, and the refund policy, of every stay, activity and camp | each confirmation |
| Reservations | restaurants, activities and shows that book up, with their lead time | the venue |
| Money | the card that will be used works there and is the one saved in the apps that charge it | his accounts |
| Driving | international licence and insurance cover, only if he will drive | the national authority |
| Work | out of office, a second time zone in the calendar, the slots to move with the alternative proposed | the calendar pass above |
| Home | the recurring commitments marked `assente` cancelled | the calendar pass above |
| Gear | what the trip needs that is not obvious: adapter, training kit, documents copies | the activities booked |

Every item whose deadline falls within seven days goes in the DA RISOLVERE callout as well.

## When the trip changes or is cancelled

A dropped leg or a cancelled trip is a procedure, not a deletion.

1. **List every booking** with its cancellation deadline and refund policy as the confirmation states it, and what has already been paid.
2. **Refund or credit requests are drafted in the mail client and never sent without a yes.** Where the terms exclude refunds, the draft asks for a refund or, failing that, a credit for a future date: it costs nothing to ask.
3. **`travel-scheduler` removes the trip's tasks.** Pre-departure runs that fire against a trip that no longer exists are noise at best.
4. **Calendar blocks for the dropped part are removed only with a yes**, and the ones left behind are listed.
5. **The Travel page is not deleted.** A grey callout at the very top states the date it was cancelled and what is still pending, for example a refund; dates and bookings stay as history, and what holds for the next visit belongs on the City page.

## Output style

- The page is written in Italian. This skill is in English, the output is not.
- **No em dashes and no en dashes anywhere in the page.** Commas, full stops, colons. Standing rule, no exceptions.
- Correct accents: è, più, città, già, perché, martedì, attività. 24 hour times throughout.
- Prices in local currency with the CHF conversion and the rate stated.
- Real links only. A URL that cannot be found is written as a name without a link, never invented.
- A figure that cannot be verified is written `da verificare`, not guessed.

## Verification pass

Re-fetch the page and check it against `knowledge/page-standard.md`: no residual placeholder, no empty cell, no generic row, no template instruction block left behind, every section present and numbered as in the template. Then check the two things specific to this skill: the DA RISOLVERE callout is present and every entry in it names an action, and the day-by-day table has a row for every day from G1 to Gn with no gap. Then the three added in 1.7: every calendar the account sees was read, work slots included; when the trip changes time zone the `Fuso orario e giornata tipo` block is there with every work commitment converted; the `Prima di partire` list has a deadline on every item.

## Handoff

The finished page is what `pre-departure-check` reads 48 hours before departure. Leave the open items in the callout rather than deleting them: that list is the input to the next skill, and a page that hides what is unresolved makes the pre-departure check start from nothing.
