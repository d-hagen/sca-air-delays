# Use case 4.1 Air traffic delays: analysis of the data sources

*SCA Assignment 2, Part 1, step 1 (§3.1.1). All sources accessed 20 December 2026.*

For each source listed in §4.1: what it contains, its format, how it can be accessed, and its terms of use. Items we could not confirm are marked **(to verify)**.

---

## S1. EUROCONTROL, "Our data"

<https://www.eurocontrol.int/our-data>

- **Content:** a hub page, not a dataset. It links to EUROCONTROL's daily dashboards (traffic, ATFM delay, punctuality), the Aviation Intelligence Portal (S3), monthly *All-causes delay to air transport in Europe* reports (PDF), forecasts and other publications. The flight-by-flight all-causes delay data that the Central Office for Delay Analysis (CODA) collects is shown only in a dashboard limited to people "professionally engaged in air traffic flow management and aircraft operations".
- **Format:** web pages and PDF reports.
- **Access:** public web pages. The CODA dashboard and the Aviation Data Repository for Research (ADRR) need a OneSky Online account. ADRR also needs vetting.
- **Terms of use:** the page states no data licence, and the site terms cover only privacy and cookies **(to verify)**. ADRR is restricted: R&D only, no redistribution, no public display, no commercial use. It also has no delay causes or schedules.

## S2. EUROCONTROL, Daily Punctuality – Airports

<https://www.eurocontrol.int/Economics/DailyPunctuality-Airports.html>

- **Content:** per airport per day: departure and arrival punctuality (% within 15 min of schedule), average departure and arrival delay against schedule, and the share of scheduled flights actually operated. Our download covered **32 major European airports, 1 Jan 2024 – 19 Dec 2026**, updated daily. **No delay causes, no airline breakdown.** Airports are identified **by name only**.
- **Format:** an interactive dashboard, backed by a JSON file (`pun_apt_data.json`) and an Excel download (`Airports_Punctuality.xlsx`).
- **Access:** direct HTTP download. No registration, no API.
- **Terms of use:** none stated on the page **(to verify)**. Assume EUROCONTROL's usual terms: attribution, non-commercial use.

## S3. EUROCONTROL / PRU, ANS performance dashboard (ansperformance.eu)

<https://ansperformance.eu/data/>

- **Content:** datasets from EUROCONTROL's Performance Review Unit (PRU). The delay-relevant ones are:
    - airport arrival ATFM delay per **airport per day** (from 2014), in minutes per ATFM reason code (16 codes, e.g. C ATC capacity, S ATC staffing, W weather, G aerodrome capacity);
    - en-route ATFM delay per air navigation service provider or airspace unit per day (from 2011);
    - pre-departure delay per airport per day (all causes, no breakdown);
    - airport traffic (daily IFR arrivals and departures).

    Airports are identified by **4-letter ICAO code**. The ATFM data covers only delay imposed by air traffic flow management, **not all delay**. There is no airline or flight detail.

- **Format:** CSV (older years as `.csv.bz2`), Excel, Parquet for some series. Example: `apt_dly_2025.csv.bz2` has 101,129 airport-day rows.
- **Access:** direct file download at stable URLs (e.g. `eurocontrol.int/performance/data/download/csv/apt_dly_<YYYY>.csv.bz2`). No registration, no API.
- **Terms of use:** a custom EUROCONTROL notice. Data "may be copied in whole or in part, provided that EUROCONTROL is mentioned as the source and it is not used for commercial purposes", and "may not be modified without prior written permission".

## S4. EUROCONTROL Data app and API

<https://data-app.eurocontrol.int/api>

- **Content:** a **beta** REST API (v5.0.0) behind the EUROCONTROL mobile app. It provides traffic, ATFM delay, punctuality and CO2 figures, mainly **per country per day**, plus week-to-date and year-to-date values. There are also Airport and AircraftOperator resources, which are not documented. Example: Italy, 27 Mar 2026: 5,586 flights, 397 ATFM delay minutes, 77% arrival punctuality.
- **Format:** JSON.
- **Access:** REST calls following countries → sync (one per date) → data endpoints. The documented examples use no API key. No rate limits are documented.
- **Terms of use:** none found **(to verify)**.

## S5. U.S. Bureau of Transportation Statistics (BTS)

<https://www.transtats.bts.gov/> · <https://data.bts.gov/>

- **Content:** *Reporting Carrier On-Time Performance (1987–present)*: **one row per flight**, covering domestic flights of US carriers with at least 0.5% of domestic scheduled passenger revenue. It has 110 columns, including:
    - date, airline, flight number, **tail number**;
    - origin and destination (IATA code and DOT airport ID);
    - scheduled and actual times, taxi times, delays;
    - cancellations and diversions;
    - **delay minutes per cause** for every flight arriving 15+ minutes late, in 5 causes: Air Carrier, Weather, NAS (National Aviation System), Security, Late-Arriving Aircraft. Causes collected since June 2003.

    The September 2026 file has 570,266 flights, 12 airlines, 353 airports and 5,704 aircraft. Causes are reported by the airlines themselves. BTS also publishes monthly totals ("Airline On-Time Statistics and Delay Causes").

- **Format:** one ZIP per month containing a CSV (about 260 MB) and a `readme.html` that documents the columns.
- **Access:** bulk download without registration (`transtats.bts.gov/PREZIP/On_Time_Reporting_Carrier_On_Time_Performance_1987_present_<YYYY>_<M>.zip`), or a web form to pick fields. data.bts.gov is an open data catalogue with an API (Socrata SODA). Whether it hosts the flight-level table is **(to verify)**. New months appear about 6–7 weeks after month end.
- **Terms of use:** a US federal government work, not subject to US copyright (17 U.S.C. §105). Cite BTS as the source. We found no explicit BTS licence page **(to verify)**.

---

## Summary

| | Europe (S1–S4) | USA (S5) |
|---|---|---|
| Level of detail | **Airport per day** (or country per day); no individual flights | **Individual flights** |
| Delay causes | Open data has causes **only for ATFM delay**, as daily totals; all-causes delays have no causes | 5 causes, in minutes, **per delayed flight** |
| Airline / aircraft | No | Yes (airline, tail number) |
| Publicly available | Yes, the aggregates. Flight-level cause data (CODA) is **not public** | Yes, free bulk download |

**Mismatches between the sources:**

1. **Level of detail:** individual flights (US) vs airport per day or country per day (Europe).
2. **What "delay" means:** BTS measures arrival against the airline schedule, from any cause. EUROCONTROL's open data mostly measures ATFM delay, a small subset caused by air traffic flow restrictions. The punctuality figures have no causes.
3. **Cause categories:** BTS uses 5 causes. EUROCONTROL uses 16 ATFM reason codes, and CODA uses about 80 IATA delay codes. They do not map one-to-one. Weather, for example, is split across three BTS categories.
4. **Airport identifiers:** IATA code and DOT airport ID (BTS), ICAO code (S3), and plain names (S2).
5. **Coverage:** US domestic flights of large airlines from 1987, vs 32 European airports from 2024 (S2) or all European airports from 2011–2016 onwards (S3).
6. **Terms of use:** BTS is unrestricted. EUROCONTROL requires attribution, no commercial use and no modification. ADRR forbids redistribution.

## Conclusion for the Knowledge Model

- **Focus on the USA.** Only BTS gives delay causes per flight in open data. Its tail numbers let us chain an aircraft's successive flights, so delay propagation (Late-Arriving Aircraft) can be followed back to the flight where it started. That is the core of the use case, and the main reason to use a graph.
- **Use our own identifiers.** Airports, airlines and delay causes get internal IDs. Source codes (IATA, ICAO, DOT ID; BTS causes, ATFM codes, IATA delay codes) are stored as properties or linked through explicit mapping edges. The model then needs no schema change if European data is added later.
- **Europe needs private data.** Comparable European data (flight-level, with causes) exists, but only in restricted datasets: CODA data via an agreement with EUROCONTROL, or an airline's own delay-coded records. Such data would come with licence limits (no redistribution, restricted purpose), and the model would have to enforce them through provenance and access control.

---

### References

- EUROCONTROL, Our data: <https://www.eurocontrol.int/our-data>
- EUROCONTROL, All-causes delay dashboard and ADRR: <https://www.eurocontrol.int/dashboard/all-causes-delay-analysis-interactive-dashboard>, <https://www.eurocontrol.int/dashboard/aviation-data-research>
- EUROCONTROL, ADRR Terms of Use (April 2025): <https://www.eurocontrol.int/sites/default/files/2025-04/eurocontol-aviation-data-repository-research-terms-of-use.pdf>
- EUROCONTROL, Daily Punctuality – Airports: <https://www.eurocontrol.int/Economics/DailyPunctuality-Airports.html>
- EUROCONTROL/PRU, data and copyright notice: <https://ansperformance.eu/data/>, <https://ansperformance.eu/about/disclaimer/>
- EUROCONTROL/PRU, IATA delay codes: <https://ansperformance.eu/definition/iata-delay-codes/>
- EUROCONTROL Data app API: <https://data-app.eurocontrol.int/api>
- BTS, Reporting Carrier On-Time Performance field list: <https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FGJ>
- BTS, Airline On-Time Statistics and Delay Causes: <https://www.transtats.bts.gov/OT_Delay/OT_DelayCause1.asp>
- BTS, Understanding the reporting of causes of flight delays: <https://www.bts.gov/topics/airlines-and-airports/understanding-reporting-causes-flight-delays-and-cancellations>
- BTS, On-Time Performance (reporting-carrier threshold): <https://www.transtats.bts.gov/ONTIME/>
- 17 U.S.C. §105: <https://www.law.cornell.edu/uscode/text/17/105>
