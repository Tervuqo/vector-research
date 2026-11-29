# Methodology

## Sampling and archive provenance

We query IEM's ASOS/AWOS archive for selected Canadian ICAO identifiers and a bounded UTC date interval, requesting types 3 and 4 (routine and special reports). Collection uses IEM's available historical records. Missing hours, missing report text, station changes, historical source changes and delayed ingestion can affect comparability. IEM describes its archive as an as-is collection with limited quality control; some METAR text can be generated from historical measurements. Neither the number of records nor the percentage of classified reports guarantees complete temporal coverage.

## Archive structure

A calendar month is the physical partition. Annual releases contain the monthly compressed CSV assets. The Git catalog records their SHA-256 checksums and links, and station/day coverage enables assessment of missingness. UTC timestamp fields support calendar year, quarter, month, ISO week, day and hour queries. The archive is intended to retain observations at their published temporal resolution, including special observations; hourly aggregation, if desired for a study, should be performed explicitly.

## Flight categories

Derived flight categories use available prevailing visibility and the lowest reported broken, overcast or vertical visibility ceiling (feet above ground level). LIFR: ceiling below 500 ft or visibility below 1 statute mile. IFR: ceiling below 1,000 ft or visibility below 3 statute miles. MVFR: ceiling at or below 3,000 ft or visibility at or below 5 statute miles. VFR: ceiling above 3,000 ft or no ceiling under a known sky condition, and visibility above 5 statute miles. Missing measurements can make classification indeterminate. Classifications are research categories based on observations, not operational flight clearance or legal weather minima.

Special observations cluster around changing weather. A percentage of reports in a category is not necessarily the percentage of time spent in that category. For inter-airport or long-term comparisons, choose a consistent hourly sampling method, disclose missing coverage and calculate denominators from comparable usable observations. Avoid assuming that no report implies clear skies.

## Reproducibility

Record the catalog commit and compressed file SHA-256 for every analysis. Calendar months undergoing collection or late-report reconciliation can receive revisions. The collector keeps earlier digest-named releases when publishing a revision. Some revisions removed under the earlier retention policy are available only from saved copies. Keep an independent copy of the data used for a published study. Always read the catalog for current published coverage. Historical observations should remain attributed to IEM and its contributing providers.

## Airport climate explorer

The `climate/v1/` directory contains the airport inventory, available years, and one JSON file per UTC calendar year. Each month identifies its source release by SHA-256 and the final included UTC date. An airport entry gives its first and last archived timestamps, the number of distinct archived reports, reported temperature extrema in °C, and report counts in each flight category. Temperature extrema use available finite measurements as archived and can include reporting errors. An airport absent from a published month contributed zero archived reports. A missing month has no published summary.

The explorer calculates each grouped percentage from that airport’s classified reports in the selected period. VFR and MVFR form one group, IFR and LIFR the other. Unknown reports count toward the total archived and are excluded from the percentage denominator. If no reports were classifiable, both percentages are unavailable. These are shares of reports, which include special observations during changing conditions. Reports from nearby airports are never included in an airport’s historical totals.
