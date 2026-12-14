# From Baghdad to London

Two saved SPARQL queries on `dataLegend/Baghdad-to-London` on Druid,
dataLegend's triplestore, each in its last version. Both were made on
2020-02-25; the last version of each is by a user whose account was later
removed.

The data is deposited in DataverseNL: *From Baghdad to London: city
populations in Europe, the Middle East and North Africa, 700-2000, as Linked
Data (RDF)*, doi:10.34894/RPIQIR. Load `baghdad-to-london.nq.gz` from there.

## Queries

| Query | What | Result rows |
|---|---|---:|
| `cities-map-1600.rq` | Map of the European cities with more than 5 (thousand) inhabitants in 1600, from Eltjo Buringh's figures (`siem`) | 588 |
| `cities-map-1650.rq` | The same for 1650, cities with more than 10 (thousand) inhabitants | 256 |

## Known issue: `bif:log`

Both queries colour the map points with `bif:log`, a function of the Virtuoso
triplestore. Druid's later TriplyDB no longer knew it: in December 2026 both
queries failed there with "Unknown function bif#log", and other SPARQL stores
do not have it either.

So each query is kept twice:

- `queries/<name>.rq`: the query as saved on Druid;
- `queries/<name>-portable.rq`: the same query without the colour line (and
  without `?wktColor`), which runs on any SPARQL store.

`results/<name>.csv` is the result of the portable version, run with rdflib
on the deposited data on 2026-12-14, sorted by population. On the same day the
portable version gave the same cities and populations on Druid.
