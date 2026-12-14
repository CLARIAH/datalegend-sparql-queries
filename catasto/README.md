# The Florentine Catasto of 1427

Nine saved SPARQL queries on `dataLegend/Catasto` on Druid, dataLegend's
triplestore, each in its last version.

The data is deposited in DataverseNL: *The Florentine Catasto of 1427 as
Linked Data (RDF)*, doi:10.34894/9XKDW8. Load `catasto.nq.gz` from there; it also
holds the city population data that `catasto-statistics` uses.

## Queries

Eight queries belong to the data story *The Florentine Catasto of 1427* on
Druid (2020), kept as a PDF snapshot at
https://stories.datalegend.net/#dataLegend--catasto. They were written on
2020-10-12 by a user whose account was later removed; four were revised by
Richard Zijdeman on 2026-12-13 and two by Bram van den Hout on 2026-02-02.

| Query | What | Result rows |
|---|---|---:|
| `catasto-statistics` | Households and inhabitants of Florence in the Catasto, next to Florence's population in 1400 in the Baghdad-to-London data | 1 |
| `catasto-occupation` | The ten households with the highest assets, with the occupation and family name of the head | 10 |
| `catasto-wealth` | Average assets and deductions per region | 24 |
| `rich-coded` | Households with assets over 5,000 ("extremely rich") and others, in and outside the city of Florence | 4 |
| `catasto-poverty` | Households without assets, in cities and villages and in the countryside (Contado) | 2 |
| `catasto-contado` | Number of persons over 22 by age, in Florence and in the countryside (region codes 1 and 6) | 73 |
| `catasto-household-size` | Average assets, deductions and investments by household size, in Florence | 15 |
| `catasto-occupations` | In Florence, the ten occupations with most households with assets over 1,500, with their average assets and household size | 10 |

`householdsize-wealth` (2019) is not part of the story. It is invalid
SPARQL: a variable is both projected and aggregated. In December 2026 Druid
rejected it, so there is no result.

The results in `results/` were returned by Druid on 2026-12-14. Some queries
format numbers as text with thousands separators, so the CSV files hold
values such as `"9,968"`.

## The earlier story

An earlier version of the Catasto story, with its own nine queries, is in
https://github.com/CLARIAH/datalegend-stories, folder `catasto`. None of them
is identical to a query here.
