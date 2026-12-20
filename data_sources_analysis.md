# Data sources for use case 4.1: Air traffic delays

*All sources accessed 20 December 2026. ATFM = Air Traffic Flow Management: delay imposed before take-off by EUROCONTROL's Network Manager when demand exceeds airport or airspace capacity. It is only a subset of total delay.*

| Source | Content | Format and access | Terms of use |
|---|---|---|---|
| **S1** EUROCONTROL, *Our data* [1] | • Hub page linking to dashboards, the PRU portal (S3) and monthly all-causes delay reports (PDF)<br>• Flight-level all-causes delay data from CODA (EUROCONTROL's Central Office for Delay Analysis): only in a restricted dashboard for aviation professionals<br>• Research archive ADRR: flight-level data, but no delay causes or schedules | Web pages and PDFs. CODA and ADRR need a OneSky account; ADRR also needs vetting. | No data licence stated (to verify). ADRR: research use only, no redistribution [2]. |
| **S2** EUROCONTROL, Daily Punctuality – Airports [3] | • Per airport per day: departure/arrival punctuality (% within 15 min of schedule), average delay against schedule, % of scheduled flights operated<br>• 32 major airports, 2024 onwards<br>• **No causes, no airlines**; airports identified by name only | JSON and XLSX files behind the dashboard. Direct download, no API. | None stated (to verify). |
| **S3** EUROCONTROL/PRU, ansperformance.eu [4] | • Per airport per day: arrival ATFM delay in minutes for each of 16 reason codes (e.g. ATC capacity, staffing, weather), from 2014<br>• Per airport per day: traffic, and pre-departure delay (no causes)<br>• En-route ATFM delay per airspace unit per day<br>• ICAO airport codes | CSV, XLSX, Parquet at stable download URLs. No registration, no API. | Copying allowed with attribution, non-commercial use only, no modification without permission [5]. |
| **S4** EUROCONTROL Data app API [6] | • Beta API: traffic, ATFM delay, punctuality, CO2<br>• Mainly per country per day | JSON REST API. No key needed in the examples; sparse documentation. | None found (to verify). |
| **S5** U.S. BTS, TranStats and data.bts.gov [7, 8] | • *Reporting Carrier On-Time Performance*: **one row per flight**, US domestic flights of large carriers, 1987 onwards<br>• Airline, **tail number**, airports, scheduled and actual times, cancellations<br>• **Delay minutes per cause** (Air Carrier, Weather, NAS, Security, Late Aircraft) for each flight arriving 15+ min late, since 2003; reported by the airlines<br>• September 2026: 570,266 flights, 12 airlines, 353 airports | One ZIP per month (CSV about 260 MB plus a readme). Bulk download, no registration; a Socrata API is also available. About 6–7 weeks lag. | US government work, no copyright (17 U.S.C. §105); cite BTS. |

## Summary

- **Europe:** open data is aggregated **per airport (or country) per day**. Causes are given **only for ATFM delay**, and there is no airline or aircraft dimension. Flight-level delay causes exist (collected by CODA) but are **not public**.
- **USA:** **flight-by-flight** data with delay causes, airline and aircraft, **publicly** downloadable.
- **Mismatches between the sources:**
    1. **Level of detail:** individual flights vs airport per day.
    2. **What "delay" means:** delay against the airline schedule, all causes (BTS) vs ATFM delay against the flight plan (EUROCONTROL).
    3. **Cause categories:** 5 BTS causes vs 16 ATFM reason codes vs about 80 IATA delay codes, which do not map one-to-one.
    4. **Airport identifiers:** IATA code and DOT ID vs ICAO code vs plain names.
    5. **Coverage:** US domestic flights from 1987 vs European airports from 2011–2024 onwards.
    6. **Terms of use:** unrestricted (BTS) vs attribution and non-commercial use (EUROCONTROL) vs no redistribution (ADRR).

## Consequences for the Knowledge Model

- **Focus on the USA.** Only BTS gives delay causes per flight. Tail numbers chain an aircraft's successive flights, so a "Late Aircraft" delay can be traced back to the flight where it started. This is the core propagation question, and the main reason to use a graph.
- **Use our own identifiers.** Airports, airlines and causes get internal IDs. Source codes (IATA, ICAO, DOT ID; BTS, ATFM and IATA cause codes) are stored as properties or linked through mapping edges. European data can then be added later without changing the schema.
- **Europe needs private data.** Comparable European data (flight-level, with causes) is only available through restricted access: CODA data under an agreement with EUROCONTROL, or an airline's own delay records. Its licence limits would have to be enforced through provenance and access control in the graph.

**References.** [1] eurocontrol.int/our-data · [2] EUROCONTROL, ADRR Terms of Use, April 2025 · [3] eurocontrol.int/Economics/DailyPunctuality-Airports.html · [4] ansperformance.eu/data · [5] ansperformance.eu/about/disclaimer · [6] data-app.eurocontrol.int/api · [7] transtats.bts.gov (Reporting Carrier On-Time Performance; OT_Delay) · [8] bts.gov, *Understanding the Reporting of Causes of Flight Delays and Cancellations*.
