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
- **Use our own identifiers.** Airports, airlines and causes get internal IDs. Source codes (IATA, ICAO, DOT ID; BTS, ATFM and IATA cause codes) are stored as properties or linked through mapping edges. European data can then be added later without changing the schema.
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

**References.** [1] eurocontrol.int/our-data · [2] EUROCONTROL, ADRR Terms of Use, April 2025 · [3] eurocontrol.int/Economics/DailyPunctuality-Airports.html · [4] ansperformance.eu/data · [5] ansperformance.eu/about/disclaimer · [6] data-app.eurocontrol.int/api · [7] transtats.bts.gov (Reporting Carrier On-Time Performance; OT_Delay) · [8] bts.gov, *Understanding the Reporting of Causes of Flight Delays and Cancellations*.
