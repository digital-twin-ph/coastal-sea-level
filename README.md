# Tide gauges

An index of the tide gauges of coastal countries, for sea level rise: which stations exist, how long and how complete
their records are, the trend the archive computes where it computes one, and how fast the land under the gauge moves
where that is measured. Curated, with provenance stated.

**An index, not the records.** The two archives that hold long records, PSMSL (monthly and annual means) and UHSLC
(hourly and daily), state no licence that allows copying their records into a public repository, so this repository
holds none of them. Each station links to its record at the archive, to be fetched from there. (Decided 2026-11-19.)

## What each country holds

```
<ISO3>/
  stations.csv      one row per station: the archive's own ID and name, span, completeness, trend, land movement
  provenance.json   where each column came from, when it was read, the files' checksums, the licences
  README.md         what the records can and cannot show, station by station where it matters
```

## The columns of stations.csv

| Column | What it is |
| --- | --- |
| `psmsl_id`, `name`, `psmsl_list` | PSMSL's station ID and name as it prints them, and its list: `rlr` (a fixed datum, fit for trends) or `metric` (never to be used for trends, PSMSL says) |
| `latitude`, `longitude` | PSMSL's coordinates of the gauge |
| `first_year`, `last_year`, `span_years`, `completeness_pct` | the record's span and how complete it is, from PSMSL's station list |
| `psmsl_qc_flag` | `yes` where PSMSL flags the station for a quality problem |
| `psmsl_trend_mm_per_yr`, `psmsl_trend_uncertainty_mm_per_yr`, `psmsl_trend_first_year`, `psmsl_trend_last_year` | PSMSL's long-term relative trend and its window. Empty where PSMSL computes none: it needs an RLR record of 30 years or more with 70% of annual means present, and leaves out flagged stations |
| `uhslc_fast_delivery`, `uhslc_research_quality` | UHSLC's station number in each of its two sets, where it holds the station |
| `nearest_gnss`, `nearest_gnss_km`, `gnss_up_mm_per_yr`, `gnss_up_uncertainty_mm_per_yr`, `gnss_years` | the nearest GNSS station in SONEL's ULR7a solution within 15 km, and the land's vertical velocity there (positive is up) |
| `psmsl_page` | the station's page at PSMSL, where its record is |

## Read before using a trend

- **A tide gauge measures the sea against the land it stands on.** Where the land sinks, the gauge shows more rise
  than the sea's own. PSMSL's trends carry no correction for it, and PSMSL says they are not for planning or policy.
- **A GNSS station near a gauge is not the gauge.** Ground can sink at very different rates a few kilometres apart,
  and a short GNSS record gives a rate for its own years only.
- **Cite the archives.** PSMSL: Holgate et al. (2013), *Journal of Coastal Research* 29(3), 493–504,
  doi:10.2112/JCOASTRES-D-12-00175.1, and "Permanent Service for Mean Sea Level (PSMSL), 2026, Tide Gauge Data,
  Retrieved <date> from http://www.psmsl.org/data/obtaining/", the date being PSMSL's "Extracted from Database" date.
  UHSLC: Caldwell, P. C., M. A. Merrifield, P. R. Thompson (2015), Sea level measured by tide gauges from global
  oceans — the Joint Archive for Sea Level holdings (NCEI Accession 0019568), Version 5.5, NOAA NCEI,
  doi:10.7289/V5V40S7W. SONEL ULR7a (CC BY 4.0): acknowledge the SONEL Data Centre, doi:10.26166/sonel_ulr7a, and cite
  Gravelle et al. (2023), *Earth System Science Data* 15, 497–509, doi:10.5194/essd-15-497-2023.

## Reviewed every six months

Each country is reviewed at least every six months: a station added or ended, a record extended, a trend recomputed
(PSMSL recomputes yearly), a new GNSS solution, or changed terms. `provenance.json` records `reviewed.last` and
`reviewed.next_due`; `REVIEWS.md` what each review found, "no change" included.

## Status

| Done | Country | Stations |
| --- | --- | --- |
| 2026-11-19 | Philippines | 35 at PSMSL; 4 with a PSMSL trend; 9 at UHSLC; 1 GNSS station within 15 km of a gauge |
| 2026-11-20 | Nigeria | 6 at PSMSL, none after 1996; no PSMSL trend; Lagos at UHSLC to 2009; no GNSS station in ULR7a |

The research behind this repository, the archives' terms and twelve countries' records:
https://github.com/digital-twin-ph/fieldwork/blob/main/docs/research/tide-gauges-2026-11-19.md
