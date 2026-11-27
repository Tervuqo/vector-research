# Data dictionary

A monthly archive is a UTF-8, gzip-compressed CSV with one row per distinct airport identifier, UTC timestamp and IEM METAR text. Times are observation times, not download times. Blank measurement cells indicate missing or unusable values.

| Column | Definition |
| --- | --- |
| `icao` | Airport ICAO identifier |
| `airport_name` | Current reference airport name |
| `province` | Canadian province/territory code |
| `observed_at_utc` | Observation timestamp in UTC |
| `flight_category` | Derived VFR, MVFR, IFR, LIFR or UNKNOWN |
| `visibility_sm` | Prevailing visibility in statute miles |
| `ceiling_ft_agl` | Lowest reported ceiling in feet above ground level, if known |
| `temperature_c` | Air temperature in degrees Celsius |
| `dewpoint_c` | Dew point in degrees Celsius |
| `wind_dir_deg` | Wind direction in degrees true |
| `wind_kt` | Wind speed in knots |
| `gust_kt` | Wind gust speed in knots |
| `pressure_inhg` | Altimeter setting in inches of mercury |
| `source` | Provider identifier |
| `metar` | Original text field delivered by IEM; provenance may include encoded historical observations |

Daily coverage CSVs contain `date_utc`, `icao`, `report_count`, `hours_with_reports` (distinct UTC hours with reports), and `source_rows_without_metar` (count of provider rows lacking METAR text in the most recent successful query). A zero-report day represents no usable text in the fetched data, and should never be interpreted as VFR or favourable weather.

## Station inventory

`stations.csv` also includes OurAirports size class (`type`), scheduled-service flag (`scheduled`), and the provider’s inventory start and end dates (`archive_begin`, `archive_end`). Blank end dates indicate an open-ended inventory entry. These metadata dates are indicative, and downloaded coverage remains the measure of actual availability.
