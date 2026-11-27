# VECTOR Research — Canadian aviation climatology

An independently maintained, public research dataset of Canadian airport weather observations obtained through the Iowa Environmental Mesonet (IEM). The archive starts in January 2001 and grows as historical partitions are retrieved and recent data are updated. The initial inventory contains 244 airports across all 13 provinces and territories: the 26 National Airports System airports, regional and northern airports, and scheduled-service smaller airports. Records are included where IEM has observations.

## Download data

- [Station inventory](stations.csv) — ICAO identifiers, names and provinces/territories.
- [Monthly data catalog](catalog.csv) — dates, download links, compressed sizes, checksums and coverage files.
- [Annual dataset releases](https://github.com/Tervuqo/vector-research/releases) — download the individual monthly `.csv.gz` assets you need.
- [Methodology](METHODOLOGY.md)
- [Data dictionary](DATA_DICTIONARY.md)

The catalog and coverage files follow UTC calendar years, quarters and months. Each compressed monthly dataset contains timestamps at the original reported resolution. A November 2025 availability test returned 243,898 reports for 232 of the 244 selected airports; coverage differs by month and station. Filter by UTC date, ISO week, hour and airport as needed. There are no duplicate physical archives for daily, weekly or quarterly views.

### Reading a downloaded file in R

```r
reports <- read.csv(gzfile("reports.csv.gz"), stringsAsFactors = FALSE)
head(reports)
```

### Python

```python
import csv, gzip
with gzip.open("reports.csv.gz", "rt", encoding="utf-8", newline="") as f:
    for row in csv.DictReader(f):
        print(row)
        break
```

Use the catalog to identify the actual compressed filename for each month and verify its SHA-256 digest. Report text is preserved as delivered by IEM. Earlier observations may include METAR encodings generated from other weather archives, and station coverage varies over time.

## Sources and attribution

- Iowa Environmental Mesonet, Iowa State University: https://mesonet.agron.iastate.edu/request/download.phtml
- IEM data documentation: https://mesonet.agron.iastate.edu/info/datasets/
- OurAirports airport reference data: https://ourairports.com/data/
- Transport Canada National Airports System: https://tc.canada.ca/en/corporate-services/transparency/corporate-management-reporting/transportation-canada-annual-reports/transportation-canada-2023/air-network

Please cite IEM and VECTOR Research, the catalog revision and the months used. Consult upstream terms for component data. Airport names are contemporary reference labels and may differ from names at the date of an observation. Designed for research and education; current operational flight planning requires authoritative products.

Application: https://vector.tervuqo.com
