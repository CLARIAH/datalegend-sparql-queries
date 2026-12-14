# Amsterdam Time Machine, CLARIAH pilot

Eleven saved SPARQL queries on `ATM-DEMO/ATM-CLARIAH-DEMO` on Druid,
dataLegend's triplestore, each in its last version: the ones that are not
part of the data story on the pilot. They were written between 2020-05-20 and
2020-05-31, nearly all by Richard Zijdeman; `person-hiscam` has a version by
Ivo Zandhuis, and `elitedensity-per-district-1884` versions by Ivo Zandhuis,
Richard Zijdeman, RubenS and a removed user.

They cover the dialect lexicon (entries, a word search, audio samples),
persons from Boudien de Vries's data (*Electoraat en elite*) with address and
HISCAM score,
HISCO and HISCAM codes, HISGIS location points, Adamlink districts, images in
the Amsterdam City Archives image bank linked to a location, and elite density
per district in 1884.

## Queries in the data story

The data story on the pilot, in https://github.com/CLARIAH/datalegend-stories
(folder `clariah-atm`, queries in `clariah-atm/query/`), holds its own copies
of four Druid queries, so they are not repeated here:

| Story file | Druid query | Same as |
|---|---|---|
| `atm-dialect-lexion-top6-occurrence.rq` | `atm-dialect-occurrence` | the last version (1) |
| `atm-dialect-lexion-structure.rq` | `dialect-structure-query` | the last version (2) |
| `elite-density-1884-3d.rq` | `elite-density-per-district-1884-3d` | the last version (2) |
| `elite-density-1884.rq` | `elitedensity-per-district-1884` | version 2 of 9 |

The last version (9) of `elitedensity-per-district-1884` differs from the
story's copy and is kept here.

## Files

| File | Contents |
|---|---|
| `queries/*.rq` | The last version of each query, with Druid's description and settings as comments at the top. |
| `results/*.csv` | The result of 10 queries. |
| `queries.csv` | One row per query: file, address on Druid, title, number of versions, dates, number of result rows, visualisation, description. |

## Results

Druid gave no results in December 2026 (no SPARQL service ran for the
dataset). The results here come from running the queries on the Druid export
of the data, loaded into QLever, on 2026-12-14.

`elitedensity-per-district-1884` gives no result: it selects a variable that
is neither aggregated nor grouped, which Druid's Virtuoso allowed and the
SPARQL standard does not.

## Data

The Amsterdam Time Machine demonstration data (1,837,001 statements in 82
graphs) is archived on DataverseNL as doi:10.34894/EEC9JQ
(https://doi.org/10.34894/EEC9JQ); its README lists the sources.
The dialect areas these queries refer to
(`https://iisg.amsterdam/taalkaart/dialect/N`) are defined in a separate
dataset, doi:10.34894/5YIMWJ; see [`../amsterdam-dialect/`](../amsterdam-dialect/).
