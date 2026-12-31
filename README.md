# Barcelona mosquito nowcast: data

Daily estimates of the activity of the tiger mosquito (*Aedes albopictus*) in Barcelona: for the whole city,
for each of its 73 neighbourhoods and for cells of 400 m, and a few times a year a map at 20 m. This repository
holds every estimate published by the site
[labs.mosquitoalert.com/barcelona-nowcast](https://labs.mosquitoalert.com/barcelona-nowcast/), and is updated
every morning. The site's own code is in
[Mosquito-Alert/barcelona-nowcast](https://github.com/Mosquito-Alert/barcelona-nowcast).

The estimates come from the models of the article *Nowcasting, Hindcasting, and Forecasting Urban Vector
Mosquitoes for Public Health Decision-Making* (Palmer et al., [preprint](https://doi.org/10.64898/2026.12.19.775505)), run every morning on the newest data:
the counts of Internet-connected smart traps, the citizen-science reports of Mosquito Alert, and the ERA5-Land
weather record. Collections from BG-Sentinel traps (2018, and 2020 to 2025) calibrate the expected catch. The
estimates end about six days before the day they are published, as the weather record does. The days after
that, up to the day of publication, are given as provisional estimates, made with the weather of ECMWF's
operational forecast model (IFS) adjusted to ERA5-Land (for the day of publication itself, that morning's
forecast). Each morning's issue replaces the provisional days of the day before, and they never enter the series.

Once a month, a seasonal outlook runs the same models forward on ECMWF's seasonal weather forecast (SEAS5), week
by week for the coming months. The outlooks are experimental: they are not yet ready for operational decisions,
and how well they forecast the season is being checked month by month.

A few times a year, a map at 20 m: at every point of a 20 m grid over the city, the expected catch per trap-day
and the probability of presence, averaged over the year's days up to the map's last day. The years before the site
began (2018 to 2025) were each mapped once, whole.

Hindcasts estimate a season afterwards: every day of it with the models of a later morning, in the same way as the
daily estimates. The current season is hindcast again every week, and the site shows it that way, followed by the
days published since; the days as first published stay in `series_citywide.csv`, for measuring how well the daily
estimates did. The seasons before the site began (2018 to 2025) were each hindcast once. Hindcasts are kept apart from the series
as published.

## The files

Everything is plain CSV, JSON or GeoJSON, except the 20 m maps (GeoTIFF, and a PNG drawn for the site). Dates
are days in Barcelona. In `data/`, values are rounded to four significant digits; the archive keeps them as
published.

| File | What it holds |
|---|---|
| `data/series_citywide.csv` | The citywide estimates of every day as first published: the expected catch per trap-day and the probability of presence, each with its 90% interval (`_q05`, `_q95`), and the day each was published (`issue_date`). |
| `data/series_barris_YYYY.csv` | The same for each neighbourhood (`barri`: the city's two-digit code), one file per year. |
| `data/provisional_citywide.csv` | The provisional days of the newest issue, citywide: the days after the last day of the series, up to the day of publication, with the same columns. Replaced every morning. |
| `data/provisional_barris.csv` | The same for each neighbourhood. |
| `data/hourly_citywide.csv` | The hourly forecast of the newest issue: the expected catch of Aedes albopictus females by one smart trap (an average trap) in each hour of the day of publication and the six days after it, with its 90% interval (`_q05`, `_q95`), from that morning's ECMWF forecast (IFS) adjusted to ERA5-Land. Each row is an hour, given by its start in UTC (`time_utc`) and in Barcelona (`date`, `hour`); `latest.json` gives each day's sunrise, sunset and total. Replaced every morning. |
| `data/season.csv` | The season as each morning's issue saw it: start, end, peak and threshold, by the article's rule. |
| `data/cells_400m_YYYY.csv` | The 400 m cells of a year: the probability of presence with its 90% interval, from the newest fit of that year. |
| `data/geo/barris.geojson` | The neighbourhoods' outlines, from the city's open data (simplified), with their districts. |
| `data/geo/cells_400m.geojson` | The outlines of the 400 m cells (`grid_ID`). |
| `data/runs.csv` | One line for each morning's run: when it started and what it did. |
| `data/latest.json` | The newest issue at a glance, with the thresholds of the activity levels shown on the site (`activity`: a day's citywide expected catch is low below a third of the peak of a typical year, medium from a third to two thirds, high from two thirds), and the count model's cap on the expected catch per trap-day (`count_cap`: in predictions the model holds its predictor within the 1st to 99th percentile of its values at the trap sites, which caps the expected catch; the street-level page draws no cell above it). |
| `data/outlook_citywide.csv` | The newest seasonal outlook, citywide, week by week (each row is the mean of the 7 days ending on its `date`): the expected catch and the probability of presence, with the models' 90% interval (`_q05`, `_q95`) and the range of 90% of the weather scenarios (`_w05`, `_w95`); `days_seas5` counts the days of the week covered by ECMWF's forecast. |
| `data/outlook_typical_year.csv` | The typical year shown with the outlook: for each day, the median expected catch of past seasons, as a mean over 7 days. |
| `data/outlook.json` | The newest outlook at a glance: when it was issued, the forecast it comes from, and the season's start in the outlook, in the typical year and in the last season. |
| `data/hindcast_citywide.csv` | The hindcasts: every day of each year from its newest hindcast, citywide, followed by the days published after that hindcast's last day (`source`: `hindcast` or `issued`), with the columns of `series_citywide.csv`, the as-of date of the models that made the hindcast (`models_as_of`) and the day each published day was issued (`issue_date`). |
| `data/hindcast_season.csv` | The season of each of those years, by the same rule, on that series, with the day its hindcast was made (`made`) and the number of published days that follow it (`issued_days`). |
| `data/map_20m.json` | The newest 20 m map of each year at a glance (`by_year`): its days, its files, the positions and colour scales of its drawings on the site (`drawings`, one per measure), and its means over the 400 m cells (`cells`: the file, the number of cells, and the means over the whole map); `maps` lists every map in the archive. |
| `data/map_20m_cells_YYYY.csv` | The newest 20 m map of the year over the 400 m cells: for each cell (`grid_ID`), the neighbourhood that covers most of it (`barri`), the number of 20 m cells whose centres it holds (`n_cells`), their mean expected catch per trap-day and mean probability of presence over the map's days (`catch_mean`, `presence_mean`), and the expected catch as a multiple of the whole map's (`catch_ratio`). The street-level page draws a cell's season from these: in the models a place differs from the city by a level that holds all year, and the weather is the city's. |
| `archive/as_issued/YYYY/MM/DD/` | Every morning's issue exactly as published, never revised: the new days of the city's and the neighbourhoods' series, the provisional days (`provisional_citywide.csv`, `provisional_barris.csv`), the hourly forecast (`hourly_citywide.csv`, and `hourly_days.csv` with each day's sunrise, sunset and total), the season, the 400 m cells, the run's record (the newest data of each source, the models' summaries, the software) and checksums (`SHA256SUMS`). On a morning when the weather record has not advanced, no day enters the series: that issue holds the provisional days, the hourly forecast, the season, the record and the checksums only. |
| `archive/outlooks/YYYY-MM/` | Every seasonal outlook exactly as issued, never revised: the citywide and neighbourhood tables, each weather scenario's citywide curve and the smart-trap signal under it, the season's start in each scenario, the outlook's record and checksums. |
| `archive/hindcasts/YYYY/YYYY-MM-DD/` | Every hindcast exactly as made, never revised, in a folder named after its year and the as-of date of its models: the citywide days (`hindcast_citywide.csv`), the season, the hindcast's record and checksums. |
| `archive/maps_20m/YYYY-MM-DD/` | Every 20 m map exactly as made, never revised, in a folder named after the last day it covers: `map_20m.tif` (GeoTIFF, EPSG:3035, cells of 20 m; bands: the expected catch per trap-day with its 90% interval, `catch_mean`, `catch_q05`, `catch_q95`, and the probability of presence with its 95% interval, `presence_mean`, `presence_q025`, `presence_q975`, each the mean over the map's days), `map_20m_catch.png` and `map_20m_presence.png` (the two measures as drawn on the site, in Web Mercator), the map's record and checksums. The first map, of 10 December 2026, has the expected catch only. |

Each day's estimate is kept as it was first published: later data do not revise it. That makes it possible to
check the nowcasts against what happened with exactly what was known each morning.

**Expected catch per trap-day**: the number of female tiger mosquitoes that a BG-Sentinel trap would catch in
a day, averaged over the area. **Probability of presence**: the probability, from the Mosquito Alert model,
that tiger mosquitoes are present at a place on that day, averaged over the area. Both are at the level of a
typical year: each year's own level is left out of the estimates, as in the article, because it cannot be known
while the season is in progress.

## Licence

The files are under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
licence (`LICENSE`). The weather behind the estimates is ERA5-Land, from the Copernicus Climate Change Service
(the estimates contain modified Copernicus Climate Change Service information). The weather of the provisional
days is ECMWF's IFS model (ECMWF, CC BY 4.0), from [Open-Meteo](https://open-meteo.com/) (CC BY 4.0). The
seasonal outlooks use ECMWF's seasonal forecast SEAS5, from the Copernicus Climate Change Service. The models
also use the land cover of the Copernicus Urban Atlas, 2018 and 2021 editions (© European Union, Copernicus Land
Monitoring Service, European Environment Agency). The neighbourhoods' outlines are from the city of Barcelona's
open data.

## How to cite

Palmer JRB, Eritja R, Sanpera-Calbet I, Montalvo T, Encarnação J, Michaelakis A, Molina I, Bartumeus F.
Nowcasting, Hindcasting, and Forecasting Urban Vector Mosquitoes for Public Health Decision-Making. Preprint, bioRxiv: [doi:10.64898/2026.12.19.775505](https://doi.org/10.64898/2026.12.19.775505).
Code: [doi:10.5281/zenodo.24609858](https://doi.org/10.5281/zenodo.24609858).
