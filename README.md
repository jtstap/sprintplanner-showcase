# Sprintplanner

**A personal train planner for the Netherlands that shows the tight transfers official planners leave out, and is honest about the risk.**

| | |
| --- | --- |
| **What** | A route planner for Dutch trains. It shows transfers that are below the official NS minimum but can be made with a short sprint. For each transfer it shows the margin, how certain that margin is, and what it costs you if you miss it. |
| **My role** | Product owner and designer. I defined the problem, wrote the build plan and specs, made the design and architecture decisions (logged in a register of 109 decisions), set the test strategy and checked the results. The code was written by an AI coding agent (Claude Code) working from those specs. |
| **Stack** | Python 3.12, Starlette, Docker, GitHub Actions. Open timetable data (GTFS from OVapi, NS IFF) and the official NS API. |
| **Result so far** | Compared with the official NS planner on 40 trips. With NS transfer rules it gives the same arrival as NS 40 out of 40 times. With my own transfer rules it finds 8 faster trips, 2 to 19 minutes faster. |
| **Quality** | 192 automated tests, linting and a licence check on every push, and a review round on every block of work. |
| **Status** | December 2026. The planning core works on the real Dutch timetable. Live re-planning during a trip and the full mobile app are designed but not built yet. |

The source code is in a private repository. This page describes the product, the results and the design decisions behind it.

<table>
  <tr>
    <td align="center"><img src="images/results.png" width="260" alt="Results"><br>Results</td>
    <td align="center"><img src="images/detail.png" width="260" alt="Trip detail"><br>Trip detail</td>
    <td align="center"><img src="images/live.png" width="260" alt="Live"><br>Live</td>
  </tr>
</table>

*Design mockups of the planned app screens. All times, train numbers and margins are fictional. The web app that runs today is a basic version.*

---

## The problem

The NS app and 9292 let you *add* extra transfer time, but never take any away. Their transfer norms are built for the average traveller. So transfers that a fit traveller who knows the station can easily make disappear from the results. A transfer across the same platform with 90 seconds to spare is a good example: the planner suggests the train fifteen minutes later instead.

Research by the Dutch passenger organisation Rover found that travellers would rather see an uncertain connection *with a warning* than not see it at all. Sprintplanner takes that idea one step further. It shows transfers below the official norm, as long as a short sprint can make them, and says plainly how tight each one is.

**Example (fictional times).** You arrive at Den Haag HS on platform 5. A train to Utrecht leaves 90 seconds later from platform 6, on the other side of the same platform. The NS planner advises the train a quarter of an hour later. Sprintplanner shows both. The tight option says: *across the platform, 60 s margin, miss it and you arrive 15 minutes later*.

## Results so far

**Compared with the NS planner.** I planned 40 departure times on my regular routes with both planners (Delft to Utrecht and Delft to Hoorn, both directions, timetable of 19 November 2026):

- **32 of 40:** same arrival as NS.
- **8 of 40:** an earlier arrival, between **2 and 19 minutes**. Each of these uses a transfer below the NS minimum. Example: Delft to Hoorn via Schiphol is 18 to 19 minutes faster in the evening.
- **With NS transfer norms switched on:** 40 of 40 have the same arrival, departure time and number of transfers as NS. This shows the routing itself is correct, and that the differences come only from the transfer model, which is the point of the app.

**Other measurements.**

- **Memory:** the app uses about 75 MB with the full national timetable loaded. Converting a new timetable peaks at about 80 to 120 MB. Both fit the 512 MB home server the app is designed for.
- **Speed:** a plan query takes under 0.35 seconds on my PC.
- **Real trip:** I timed one transfer at Amsterdam Sloterdijk on a real trip: 102 s walking briskly. The model allowed 150 s ± 60 s, so it was cautious there.

**Caveats.** Walking times at Schiphol and Amsterdam Sloterdijk are still estimates. The app labels them as estimates. Measuring them is part of the next phase.

---

## Status

**Works today**

- Imports the national timetable (GTFS from OVapi, plus NS IFF data for transfer times and through trains). Each new timetable is checked before the app switches to it, with a fallback to the last good version.
- Route search on the real timetable:
  - "depart at" and "arrive by"
  - per platform and per number of trains
  - with earlier options if you can leave a bit sooner
- A transfer model that uses NS station transfer times with a sprint factor, plus my own measured limits for stations I know (for example "anything at Rotterdam Centraal within 45 s").
- For every transfer: the margin, a label (**Comfortable**, **Tight** or **Sprint**) and whether the margin is certain. For every journey: the cost of missing the tight transfer. The journey without a sprint is always in the list.
- A JSON API, a debug page, and a basic mobile web app with test push notifications.
- Self-monitoring: a watchdog, a memory guard, a sleep mode, a daily self-test, and external health checks with an e-mail alert.
- Runs in Docker on my PC.

**Next**

- Running on a Synology NAS at home, reached privately over Tailscale, and a phone test of the web app.
- Showing transfers that are up to a minute too short, labelled "you probably won't make this".
- A transfer model per pair of platforms, using station layouts from OpenStreetMap (phase 2).
- Real-time delays and platform changes, live re-planning during a trip, and the full mobile app (phases 3 to 6).
- Disruption handling (designed, see decision 11).

---

## How it's built

| | |
| --- | --- |
| **Data** | Dutch national timetable (GTFS via OVapi, plus NS IFF data for transfer times and through trains). The NS API for the comparison, and later for real-time data and disruptions. Open data and official APIs only, no scraping. |
| **Routing** | Connection Scan Algorithm, per platform and per number of trains, with a forward search ("depart at") and a backward search ("arrive by"). |
| **Backend** | Python 3.12 and Starlette, with the timetable in memory. Six runtime dependencies, each one justified against the memory budget. |
| **Frontend** | Mobile web app (PWA) in plain HTML and JavaScript with no build step, and Web Push notifications. |
| **Running** | Docker. Today on my PC; next on a Synology NAS at home (512 MB), reached over Tailscale. Healthchecks.io for external monitoring. |
| **CI** | GitHub Actions: tests, linting and a licence check on every push, and a multi-architecture image build (amd64 for the PC, arm64 for the NAS). |

**Architecture in short.** A separate convert job downloads the timetable, checks it, and writes an immutable version to disk. The app loads that version into memory as one snapshot. It is one Python process with no database server. The code is layered, and each layer only calls the layers below it: data import, model, routing, API, and system monitoring. The routing core has no network access, no files and no clock; the current time is a parameter. That makes every situation replayable as a test.

## How quality is ensured

- **192 automated tests**, all with no network access and no real clock, on small hand-made timetables. They include daylight-saving dates, boundary values such as the minimum time gain, and timetable conversion.
- **Every push runs:** linting, formatting checks, the tests, and a check that no dependency has a GPL or AGPL licence.
- **Every block of work gets two reviews:**
  - an independent critical review of the full diff, with up to four rounds on the hardest block
  - a check against the build plan and its "done when" criteria
- **A bug gets a failing test first**, then the fix.
- **External checks:** the comparison with the official NS planner, and transfer times I measure on real trips.

Bugs found this way include:

- International night trains (Nightjet, Eurostar) offered for domestic trips, which isn't allowed. Found in review.
- A train leaving exactly at the requested time was missing from the results. Found on real data.
- A station was named after a bus stop. Found on real data.

## One incident, and what changed

On 25 November 2026 I wanted to plan a trip and couldn't, because four things went wrong at once:

- An older app image crashed on a newer settings file.
- The timetable had expired.
- A timezone bug broke the download.
- The open-data provider had renamed its operator codes overnight. The new timetable therefore had no NS trains in it, and the app accepted it anyway.

The fix was more than four patches:

- A bad setting now falls back to its default instead of stopping the app.
- Operators are selected by route type instead of by code.
- Every new timetable is validated before the app switches to it: trip counts, required operators, and a comparison with the previous version per operator.
- A failed conversion stays visible ("red") until it is resolved, and the app falls back to the last good timetable.

The fix went through four review rounds and got new tests.

---

## Design decisions

Each decision below was a trade-off, so for each one I note what I chose and what I gave up. Decisions marked *(designed, not built yet)* are fully designed but not yet in the code.

### 1. Show tight transfers, but never without a safety net
A tight transfer is never shown on its own. It always comes with its margin, how certain that margin is, and the **cost of missing it** (when you arrive instead). The journey without a sprint is always in the list too.
*Trade-off:* the results are busier than in a planner that gives one best answer. I accepted that, because hiding the choice is exactly the problem this app exists to solve.

### 2. A personal transfer model, moving to one per pair of platforms
Transfer time depends on *which* platforms are involved and on *your* walking speed, not on a fixed time per station. Today the model uses the NS transfer time per station with a sprint factor, plus my own measured limits where I have them (for example, "anything at Rotterdam Centraal within 45 s"). Every walking time records where it came from: *my correction*, *estimated* or, from phase 2, *OpenStreetMap*. *(The model per pair of platforms is designed, not built yet.)*
*Trade-off:* more data to maintain. That's why walking times will be correctable in the app, straight from the transfer they apply to.

### 3. Honest labels instead of false precision
A margin gets a word and a colour: **Comfortable** (≥ 2 min), **Tight** (30 s to 2 min) or **Sprint** (< 30 s), based on its lower bound. Each margin is marked certain or uncertain. In the app design, an uncertain margin is shown as a range ("20–80 s") with a dashed border, and a transfer that is probably too short says so ("You probably won't make this"). *(Those last two are designed, not built yet.)*
*Principle:* the app is never more precise than its data.

### 4. The search uses expected times; uncertainty only goes into the labels
If the search itself were pessimistic, tight transfers would vanish from the results, which is exactly what the official planners do. So the search runs on expected times. The uncertainty only affects the label, the certainty flag and, later, the "unknown" state during a trip.
*Trade-off:* the result list can include options that turn out impossible. They are always marked, and the fallback is always visible.

### 5. A delay is a range, not a number *(designed, not built yet)*
A real-time delay is a forecast. For a transfer only one direction is dangerous: your own train getting *later*, or the connecting train *making up time* and leaving earlier than forecast. So each real-time time gets a band on its dangerous side only, and the band shrinks as the moment gets closer.
*Trade-off:* the app will say "unknown" more often during delays. That's correct, and better than a confident wrong answer.

### 6. Fewer transfers unless an extra one is really worth it
An extra transfer only appears if it saves at least **2 minutes** (adjustable). Below that, the simpler journey wins. When two journeys arrive at the same time, the one that leaves latest wins.

### 7. Silence is not good news *(designed, not built yet)*
Before every transfer, the app sends a confirmation notification. If it doesn't arrive, I know to look myself. When the app can't tell whether I caught a train, it asks ("Did you catch IC …?") and shows both outcomes side by side, instead of guessing.

### 8. Designed for the platform: the next step comes first *(designed, not built yet)*
On the platform you don't want the whole plan, you want the next step. The live screen puts that step in one high-contrast card: station, countdown, platforms in large type, the type of transfer and the margin. It has 64 px buttons within thumb reach, and a light theme for reading in sunlight.

### 9. Per-trip choices versus defaults, and two levels of settings *(designed, not built yet)*
Maximum transfers and *Both / Fast / Safe* can be changed for **one trip** on the planning screen, without touching the defaults. A bar shows when a trip deviates from them. The settings screen only shows what I actually change. All fine-tuning (margins, whistle margin per operator, search limits) lives on a separate *Advanced* screen.

### 10. Built to run on a 512 MB home server
The app is one Python process with everything in memory and no separate database server. It runs in Docker, and a sleep mode stops it computing when nobody is using it. A new timetable is loaded as a new, immutable snapshot and swapped in at once, so a search never sees half-updated data; real-time updates will work the same way. The routing core has no network access, no files and no clock: the current time is a parameter, which makes every situation replayable as a test.
*Trade-off:* each piece of data has to fit a strict memory budget, so each new data source has to justify its place.

### 11. Disruptions as a core feature, not an extra *(designed, not built yet)*
Disruptions are when tight transfers matter most: everyone runs for the same replacement train. The design covers cancellations, large delays, platform changes, a full blockage between two stations, and planned engineering works. When sources disagree, the app shows both versions with a warning. NS recovery-time estimates are shown, but never treated as fact.

### 12. Reuse proven designs, and credit them
Where an open-source project had already solved part of the problem well, such as streaming timetable import, I adopted the *design* and credited the project, rather than reinventing it. Licences are checked: no GPL code, and each adopted idea is listed with its source.

---

## My role

- **Product and UX:** the problem definition, the concept, the flow and all screens, the labels, the settings structure and the wish list.
- **Architecture and rules:** the layering, the transfer model, how uncertainty is handled, the memory budget, and the test strategy, including the comparison with the NS planner.
- **Directing an AI developer:**
  - writing the build plan and specs
  - splitting the work into blocks with clear "done when" criteria
  - setting up the review and CI gates
  - reviewing results against the plan
  - deciding the trade-offs, all written down in a decision register with the question, the options, the choice, the reason and who decided. Of the 109 decisions I made 106, about 40 of them choosing between options the AI proposed; for 3 the source is unclear
- **Field testing:** measuring real transfers on my own trips and comparing them with what the model predicted.

---

© 2026 Jelle Stap. All rights reserved. NS is a trademark of Nederlandse Spoorwegen; Sprintplanner is an independent project and not affiliated with NS.
