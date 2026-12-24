# Part 1: Knowledge Model for air traffic delays (use case 4.1)

## 1. Domain and data sources

*All sources accessed 20 December 2026. ATFM = Air Traffic Flow Management: delay imposed before take-off by EUROCONTROL's Network Manager when demand exceeds airport or airspace capacity. It is only a subset of total delay.*

| Source | Content | Format and access | Terms of use |
|---|---|---|---|
| **S1** EUROCONTROL, *Our data* [1] | • Hub page linking to dashboards, the PRU portal (S3) and monthly all-causes delay reports (PDF)<br>• Flight-level all-causes delay data from CODA (EUROCONTROL's Central Office for Delay Analysis): only in a restricted dashboard for aviation professionals<br>• Research archive ADRR: flight-level data, but no delay causes or schedules | Web pages and PDFs. CODA and ADRR need a OneSky account; ADRR also needs vetting. | No data licence stated (to verify). ADRR: research use only, no redistribution [2]. |
| **S2** EUROCONTROL, Daily Punctuality – Airports [3] | • Per airport per day: departure/arrival punctuality (% within 15 min of schedule), average delay against schedule, % of scheduled flights operated<br>• 32 major airports, 2024 onwards<br>• **No causes, no airlines**; airports identified by name only | JSON and XLSX files behind the dashboard. Direct download, no API. | None stated (to verify). |
| **S3** EUROCONTROL/PRU, ansperformance.eu [4] | • Per airport per day: arrival ATFM delay in minutes for each of 16 reason codes (e.g. ATC capacity, staffing, weather), from 2014<br>• Per airport per day: traffic, and pre-departure delay (no causes)<br>• En-route ATFM delay per airspace unit per day<br>• ICAO airport codes | CSV, XLSX, Parquet at stable download URLs. No registration, no API. | Copying allowed with attribution, non-commercial use only, no modification without permission [5]. |
| **S4** EUROCONTROL Data app API [6] | • Beta API: traffic, ATFM delay, punctuality, CO2<br>• Mainly per country per day | JSON REST API. No key needed in the examples; sparse documentation. | None found (to verify). |
| **S5** U.S. BTS, TranStats and data.bts.gov [7, 8] | • *Reporting Carrier On-Time Performance*: **one row per flight**, US domestic flights of large carriers, 1987 onwards<br>• Airline, **tail number**, airports, scheduled and actual times, cancellations<br>• **Delay minutes per cause** (Air Carrier, Weather, NAS, Security, Late Aircraft) for each flight arriving 15+ min late, since 2003; reported by the airlines<br>• September 2026: 570,266 flights, 12 airlines, 353 airports | One ZIP per month (CSV about 260 MB plus a readme). Bulk download, no registration; a Socrata API is also available. About 6–7 weeks lag. | US government work, no copyright (17 U.S.C. §105); cite BTS. |
| **S6** U.S. BTS, Master Coordinate table [9] | • One row per airport per validity period, keyed by DOT AirportID<br>• Name, city, coordinates, time zone (UTC offset)<br>• Needed to convert BTS local times to UTC | CSV download from TranStats (Aviation Support Tables). | US government work, as S5. |

### Summary

- **Europe:** open data is aggregated **per airport (or country) per day**. Causes are given **only for ATFM delay**, and there is no airline or aircraft dimension. Flight-level delay causes exist (collected by CODA) but are **not public**.
- **USA:** **flight-by-flight** data with delay causes, airline and aircraft, **publicly** downloadable.
- **Mismatches between the sources:**
    1. **Level of detail:** individual flights vs airport per day.
    2. **What "delay" means:** delay against the airline schedule, all causes (BTS) vs ATFM delay against the flight plan (EUROCONTROL).
    3. **Cause categories:** 5 BTS causes vs 16 ATFM reason codes vs about 80 IATA delay codes, which do not map one-to-one.
    4. **Airport identifiers:** IATA code and DOT ID vs ICAO code vs plain names.
    5. **Coverage:** US domestic flights from 1987 vs European airports from 2011–2024 onwards.
    6. **Terms of use:** unrestricted (BTS) vs attribution and non-commercial use (EUROCONTROL) vs no redistribution (ADRR).

### Consequences for the Knowledge Model

- **Focus on the USA.** Only BTS gives delay causes per flight. Tail numbers chain an aircraft's successive flights, so a "Late Aircraft" delay can be traced back to the flight where it started. This is the core propagation question, and the main reason to use a graph.
- **Use our own identifiers.** Airports, airlines and causes get internal IDs. Source codes (IATA, ICAO, DOT ID) are stored as properties, and source cause codes are mapped to our own cause categories when loading, keeping the original code. European data can then be added later without changing the schema.
- **Europe needs private data.** Comparable European data (flight-level, with causes) is only available through restricted access: CODA data under an agreement with EUROCONTROL, or an airline's own delay records. Its licence limits would have to be enforced through provenance and access control in the graph.

## 2. Questions

| # | Question | Type |
|---|---|---|
| Q1 | What were the scheduled and actual times, delay minutes and causes of flight AA1234 (ORD→DFW, 12 Sep 2026)? | Lookup |
| Q2 | Which flights did aircraft N123AA fly on 12 Sep 2026, in order, and how late was each? | Lookup |
| Q3 | For a flight with Late Aircraft delay, which earlier flight started the chain, and what was its cause? | Multi-hop |
| Q4 | On a given day, how many delay minutes at airport B can be traced back to delays that started at airport A? | Multi-hop |
| Q5 | Which delays starting at airport A propagated furthest (most later flights, most airports reached, most downstream minutes)? | Multi-hop |
| Q6 | Which cause at hub A (carrier, weather, NAS, security) produces the longest propagation chains on average? | Multi-hop + aggregation |
| Q7 | Through which airlines do delays mainly travel from A to B? | Multi-hop |
| Q8 | Which airports amplify delay (pass on more propagated minutes than they receive), and which absorb it? | Multi-hop + aggregation |
| Q9 | At airport A in Sep 2026, which airline has the highest share of delay minutes from its own (Air Carrier) causes? | Aggregation |
| Q10 | Which routes have the highest average arrival delay, and on which is Late Aircraft the main cause? | Aggregation |
| Q11 | Do delays on morning departures from A propagate further than delays on evening departures? | Temporal + multi-hop |
| Q12 | Does delay carry over to the next day: how many first flights of the day start with Late Aircraft delay? | Temporal |

**Why (or why not) a graph helps, per question type**

- **Lookups (Q1–Q2): no benefit.** The answer is one row, or a few rows, of the BTS table, found by flight number or tail number. Nothing needs to be connected, so a normal table with an index is just as fast and simpler.
- **Multi-hop (Q3–Q8): the main benefit.** The answer is a *chain* of flights flown by the same aircraft, and we do not know in advance how long the chain is (two flights or six).
    - In a graph, every flight is already linked to the aircraft's next flight. The query simply follows these links until the chain ends.
    - In a table, every step means joining the table with itself again. With an unknown number of steps this needs recursive SQL, which is slow and hard to write.
    - The result is a path (flight → flight → airport) that shows *how* the answer was found. A user or an LLM can check it step by step.
- **Aggregations (Q9–Q10): no benefit.** These count, sum or average over many flights, grouped by airline, airport or route. No chains are involved, and tables are built for exactly this. Q6 and Q8 are exceptions: they first follow chains (where the graph helps) and only then sum up.
- **Temporal (Q11–Q12): small benefit.** Time is just a property (date, departure hour) used as a filter, which a table does equally well. The graph helps only when the time filter is combined with following chains: Q11 follows chains from morning vs evening departures, and Q12 follows the link from an aircraft's last flight of one day to its first flight of the next.

## 3. Knowledge Model design

The model is a property graph built around **the flights of one aircraft, linked in order**, because the core questions (Q3–Q8) follow such chains. Scope: BTS on-time data (S5) for one full year (2025), all reporting airlines; the schema does not depend on the period loaded.

### Node types and identifiers

All nodes get **our own internal ID**, built deterministically from the data, so rebuilding the graph gives the same IDs. Source codes are kept only as properties.

| Node | Internal ID (example) | Main properties | From |
|---|---|---|---|
| **Flight** (one non-stop flight, takeoff to landing, on one date) | carrier + flight no. + date + origin AirportID<br>`FL:AA-1234-2026-09-12-13930` | flight number; scheduled and actual departure/arrival (UTC); departure and arrival delay (min); departure hour; cancelled + cancellation cause; diverted | S5 |
| **Aircraft** | tail number<br>`AC:N123AA` | tail number | S5 |
| **Airport** | DOT AirportID<br>`AP:13930` | IATA code, name, city, state, coordinates, time zone | S5, S6 |
| **Airline** | carrier code<br>`AL:AA` | code, name | S5 |
| **DelayCause** | own code<br>`DC:REA` | name, description (5 nodes, see below) | own |
| **Source** | `SRC:bts_ontime_2025_01`, `SRC:rule_propagation_v1` | dataset or rule, publisher, file or method, URL, access date, licence, observed/derived | – |

The Flight ID is unique: in September 2026 none of the 570,266 flights share a key. The origin is part of the key because one flight number can cover several non-stop flights a day (e.g. BWI→ATL→MCO). The Aircraft ID is the tail number alone: US registrations are unique, in September 2026 no tail number appears under two airlines, and the airline is already reached through the flight (OPERATED_BY). The DOT AirportID is used instead of the IATA code because airport codes can change or be reused [9].

### Edge types

| Edge | From → To | Properties | Kind |
|---|---|---|---|
| DEPARTS_FROM / ARRIVES_AT | Flight → Airport | – | observed |
| OPERATED_BY | Flight → Airline | – | observed |
| FLOWN_BY | Flight → Aircraft | – | observed |
| HAS_DELAY | Flight → DelayCause | minutes, source_code, match | observed, mapped |
| NEXT_FLIGHT | Flight → Flight | turnaround (min) | derived |
| PROPAGATED_TO | Flight → Flight | minutes, inbound_delay | derived |

**NEXT_FLIGHT** links each flight to the same aircraft's next flight.

- **Ordering by UTC.** BTS times are local, and the arrival has no date of its own [7], so the flights are ordered in UTC:
    - departure (UTC) = FlightDate + scheduled departure, converted with the origin's time zone (S6), + departure delay;
    - arrival (UTC) = departure (UTC) + actual elapsed time.
- **Consistency check.** A link is only made if the next flight departs from the airport where the previous one landed.
- **No time cap.** Chains run across midnight; Q12 needs this.
- **Excluded flights.** Flights without a tail number (607 in Sep 2026), cancelled flights and diverted flights get no NEXT_FLIGHT, so they end a chain.

**PROPAGATED_TO** is added on a NEXT_FLIGHT A → B when A arrived late **and** B reports Late Aircraft delay (> 0).

- `minutes` = B's Late Aircraft delay **as reported by the airline**.
- `inbound_delay` = A's arrival delay.
- **amplification = minutes − inbound_delay.**
    - Above 0: the airport made the delay worse (missed slot, lost gate, crew limits).
    - Below 0: part of the delay was absorbed during the turnaround.
- Summing the amplification per airport answers Q8.
- Q3 follows PROPAGATED_TO backwards until a flight with no incoming link. That flight's non-reactionary HAS_DELAY edges give the root cause.

### Delay causes

We use **our own 5 cause categories** (DelayCause nodes) instead of the BTS fields, so that European codes (16 ATFM, about 80 IATA) can later be mapped to the same categories without changing the schema. The load script does the mapping; each HAS_DELAY edge keeps the original field (`source_code`) and how well it matches (`match`). Causes are only reported for flights arriving 15+ min late, so a missing edge means "not reported", not "0 minutes".

| BTS delay field / cancellation code | Our DelayCause | Match |
|---|---|---|
| CarrierDelay / A | Carrier `DC:CAR` | exact |
| WeatherDelay / B | Weather `DC:WEA` | BTS narrower: only extreme weather [8] |
| NASDelay / C | Air traffic system `DC:ATS` | BTS broader: also non-extreme weather, airport operations, heavy traffic [8] |
| SecurityDelay / D | Security `DC:SEC` | exact |
| LateAircraftDelay | Reactionary `DC:REA` | exact; explained by PROPAGATED_TO |

### Provenance

Every node and edge carries a `source_id` pointing to a Source node:

- **One Source node per loaded file:** 12 monthly BTS files, plus the Master Coordinate table.
- **Derived elements** also carry `derived_by`, pointing to a rule Source node: `rule_next_flight_v1`, `rule_propagation_v1`, or `rule_cause_mapping_v1` (used on HAS_DELAY).

This separates **facts reported by BTS** from **our own inferences**. An answer (or an LLM, §6) can then cite the file and the rule behind each step, and changing a rule means re-deriving only the edges that carry it. The Source node also holds the licence, which matters if restricted data is added later.

### Design decisions and rejected alternatives

| Decision | Rejected alternative | Why |
|---|---|---|
| Flight is a **node** | Flight as an edge Airport → Airport | An edge links exactly two nodes, and nothing can point to an edge. A flight must link to two airports, an airline, an aircraft, its causes **and the next flight**. As an edge, the Flight → Flight chains behind Q3–Q8 could not exist. |
| PROPAGATED_TO `minutes` = B's reported Late Aircraft delay | min(A's arrival delay, B's Late Aircraft delay) | min() caps the inherited delay at what came in. It hides amplification: a 10 min late arrival can cost a slot and become 30 min, which is exactly what Q8 asks about. The reported value already accounts for turnaround buffer (it is 0 if the delay was absorbed). `inbound_delay` keeps the conservative figure available. |
| Causes mapped in the load script; original code kept on the edge | SourceCode nodes + MAPS_TO edges (SKOS-style mapping) | With BTS only, 5 fields map almost one-to-one, so extra nodes and edges add nothing. The original code and match quality stay on HAS_DELAY, and the table above documents the mapping. If European data (16 ATFM, about 80 IATA codes) is added, mapping nodes become worthwhile. |
| No Route element | ROUTE edge Airport → Airport {flights, avg_delay} | Fully derivable from DEPARTS_FROM/ARRIVES_AT. It only serves an aggregation (Q10), which gains nothing from a graph (§2), and it duplicates data that must be kept in sync. It can be computed on demand. |
| No time cap on chains | Cut chains at midnight or after a gap | Q12 needs chains across midnight. Requiring Late Aircraft delay > 0 already prevents false links after long idle periods. |
| Time and delay minutes as properties | Day/Hour nodes; Delay nodes | Questions filter on time and sum minutes, but never traverse through them. Extra nodes would only add hops. |

**References.** [1] eurocontrol.int/our-data · [2] EUROCONTROL, ADRR Terms of Use, April 2025 · [3] eurocontrol.int/Economics/DailyPunctuality-Airports.html · [4] ansperformance.eu/data · [5] ansperformance.eu/about/disclaimer · [6] data-app.eurocontrol.int/api · [7] transtats.bts.gov (Reporting Carrier On-Time Performance; OT_Delay) · [8] bts.gov, *Understanding the Reporting of Causes of Flight Delays and Cancellations* · [9] transtats.bts.gov, Aviation Support Tables: Master Coordinate (field list).
