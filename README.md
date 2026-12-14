# SPARQL queries on dataLegend Linked Data

Saved SPARQL queries on datasets that were served on Druid, dataLegend's
triplestore at druid.datalegend.net, from the early CLARIAH work of dataLegend
(CLARIAH WP4) that did not belong to the International Institute of Social
History (IISG). That TriplyDB instance ended on 2026-12-31, when Druid moved
to LDMax. The queries were exported before then, and are kept here with the
results they gave in December 2026.

Queries on IISG datasets are in https://github.com/knaw-iisg/sparql-queries.
Queries that belong to a data story are kept with that story, in the
`datalegend-<name>` repositories of the CLARIAH organisation or in
https://github.com/CLARIAH/datalegend-stories. The older collection
https://github.com/CLARIAH/wp4-queries is left as it is.

## Folders

One folder per dataset:

| Folder | Dataset on Druid | Queries |
|---|---|---:|
| [`admissies-den-haag/`](admissies-den-haag/) | dataLegend/Admissies-DH | 2 |
| [`admissies-haarlem/`](admissies-haarlem/) | dataLegend/Admissies-Haarlem | 8 |
| [`amsterdam-dialect/`](amsterdam-dialect/) | rlzijdeman/AmsterdamDialect | 1 |
| [`atm-clariah-demo/`](atm-clariah-demo/) | ATM-DEMO/ATM-CLARIAH-DEMO | 11 |
| [`baghdad-to-london/`](baghdad-to-london/) | dataLegend/Baghdad-to-London | 2 |
| [`catasto/`](catasto/) | dataLegend/Catasto | 9 |
| [`microheights/`](microheights/) | dataLegend/microHeights | 53 |

Each folder holds:

- `queries/*.rq`: the last version of each query, with Druid's description and
  settings as comments at the top;
- `results/*.csv`: the result of each query, December 2026;
- `queries.csv`: one row per query, with its old address on Druid, number of
  versions, dates, number of result rows and visualisation;
- `README.md`: what the queries do, where the data is, and known issues.

Only public queries on public datasets are included.

## Running a query

Load the data from the DataverseNL deposit named in the folder's README into
any SPARQL store (for example QLever) and run the `.rq` file there.

## Licence

CC BY-SA 4.0, as the archived Druid data. See `LICENSE`.
