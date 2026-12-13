# Amsterdam dialect areas

The saved SPARQL query on `rlzijdeman/AmsterdamDialect` on Druid, dataLegend's
triplestore, in its last version (4), by Richard Zijdeman; first saved on 2019-09-26. It
retrieves the 18 dialect areas of Amsterdam with their polygons, for a map
with the name of each dialect, and links the image of the printed map the data
was taken from.

## Files

| File | Contents |
|---|---|
| `queries/Dialect-regions.rq` | The query, with Druid's description and settings as comments at the top. |
| `results/Dialect-regions.csv` | Its result: 18 rows, run on the Druid export of the data on 2026-12-14. |
| `queries.csv` | Address on Druid, number of versions, dates, number of result rows, visualisation, description. |

## Data

The dialect areas (152 statements) are archived on DataverseNL as
doi:10.34894/5YIMWJ (https://doi.org/10.34894/5YIMWJ). Their IRIs,
`https://iisg.amsterdam/taalkaart/dialect/N`, are used by the Amsterdam Time
Machine demonstration data (doi:10.34894/EEC9JQ); see [`../atm-clariah-demo/`](../atm-clariah-demo/).
