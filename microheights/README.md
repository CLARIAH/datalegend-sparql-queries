# microHeights: individual data on human stature

Fifty-three public saved SPARQL queries on `dataLegend/microHeights` on Druid,
dataLegend's triplestore, each in its last version, by seven accounts.

The data is deposited in DataverseNL: *microHeights: individual data on human
stature, 17th-20th century, as Linked Data (RDF)*, doi:10.34894/30YIVZ. Load
`microheights.nq.gz` from there; it also holds the copies of Clio-Infra, CShapes
and HISCO data that some queries combine with the height samples.

## Queries

`queries.csv` lists every query with its account, its old address on Druid,
Druid's description where it had one, the data story it was used in, and the
number of result rows. The queries are kept as they were saved; none was
changed.

| Account | Queries | Used in |
|---|---:|---|
| dataLegend | 12 | Examples and checks on the data, including its provenance per sample |
| JettenL | 10 | The data story *The Great Divergence* (2021) |
| RaaijmakersW | 11 | Queries named `Datastory-…` and `Grafiek-1` (2021), in no public data story |
| RubenS | 7 | Examples, including one for a Python course |
| segerinkj | 6 | The data story *A long-term exploratory analysis of male stature and occupation in microHeights, 1720-1910* (2021), also published as a copy under VDucatteeuw |
| GordijnF | 4 | Three in the data story *Ontwikkeling van lichaamslengte in 19e-eeuws Portugal per beroepsgroep* (2021) |
| VriesS | 3 | 2021, in no public data story |

The stories of segerinkj, VDucatteeuw and GordijnF are kept as PDF snapshots
at https://stories.datalegend.net. *The Great Divergence* is not: by
December 2026 only one of its ten queries still returned a result.

## Results

The results in `results/` were returned by Druid on 2026-12-15: 17 queries.
`coded-occupations` and `DS-Q-1` have a LIMIT in the query (1,000 and 100
rows).

The other 36 have no result:

- 26 were rejected by Druid. Most project a variable that is neither
  grouped nor aggregated; others use Virtuoso functions (`bif:`), an
  undeclared prefix, or bind a variable twice. Eleven of them were saved for
  a Virtuoso service on Druid, which no longer existed in December 2026; the
  other 15 for Druid's own query engine.
- 7 timed out on Druid (after about a minute).
- 3 ran but returned no rows.

The column `note` in `queries.csv` gives the reason per query.

## Related

The public queries of the other datasets are in this repository; the
Clio-Infra queries are in https://github.com/knaw-iisg/sparql-queries.
