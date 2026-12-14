# Admission registers of The Hague

Two saved SPARQL queries on `dataLegend/Admissies-DH` on Druid, dataLegend's
triplestore, each in its last version, written in December 2019 and January
2020.

The data is deposited in DataverseNL: *Admission registers of The Hague,
1750-1776: migrants as Linked Data (RDF)*, doi:10.34894/YACEFO. Load
`admissies-den-haag.nq.gz` from there; it also holds the HISCO data and mint
authorities these queries combine with the registers.

## Queries

| Query | What |
|---|---|
| `hisclass-count` | Male migrants by HISCLASS, through their HSN occupational titles |
| `migrants-by-hist-region` | Map of migrants by the mint authority whose territory holds their place of origin |

## Neither runs as saved

In December 2026 Druid rejected both:

- `hisclass-count` projects `?hisclass` without grouping by it, which the
  Virtuoso triplestore Druid once ran on allowed and the SPARQL standard does
  not; adding `GROUP BY ?hisclass` repairs it;
- `migrants-by-hist-region` uses Virtuoso functions (`bif:log`,
  `bif:st_intersects`), which other SPARQL stores do not have; the spatial test
  can be written with GeoSPARQL (`geof:sfIntersects`) in a store that
  supports it.

They are kept as they were, without results.

The sibling dataset, the admission registers of Haarlem, has its queries in
[`../admissies-haarlem/`](../admissies-haarlem/).
