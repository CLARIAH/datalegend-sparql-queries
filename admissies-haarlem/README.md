# Admission registers of Haarlem

Eight saved SPARQL queries on `dataLegend/Admissies-Haarlem` on Druid,
dataLegend's triplestore, each in its last version. They were written in
March and April 2019; Druid records versions by RubenS and by users whose
accounts were later removed.

The data is deposited in DataverseNL: *Admission registers of Haarlem,
1714-1776: a sample of migrants as Linked Data (RDF)*, doi:10.34894/RU382G. Load
`admissies-haarlem.nq.gz` from there; it also holds the HISCO data, city
populations and mint authorities these queries combine with the registers.

## Queries

| Query | What |
|---|---|
| `migrantcountbysex` | The 20 places of origin with most male migrants, with the numbers of male and female migrants |
| `malehisclasscount` | Male migrants by HISCLASS, through their HSN occupational titles |
| `origincountwithtooltip` | Map of places of origin by number of migrants |
| `comparedistances` | The recorded distance to Haarlem next to the distance computed from the coordinates of the place of origin |
| `originassharepop` | Map of places of origin within 5 km of a city with more than 5 (thousand) inhabitants in 1750 in Buringh's city data, coloured by migrants per inhabitant |
| `originassharepopulation` | Migrants as a share of the population of their town of origin |
| `migrantsbymintregion` | Migrants by the mint authority whose territory (around 1750) holds their place of origin |
| `migrants-by-mint-region-workaround` | The same, as a map |

## None of them runs as saved

In December 2026 Druid rejected all eight:

- five use functions of the Virtuoso triplestore Druid once ran on (`bif:log`,
  `bif:st_point`, `bif:st_distance`, `bif:st_within`, `bif:st_intersects`),
  which other SPARQL stores do not have;
- three project a variable that is neither grouped nor aggregated, which
  Virtuoso allowed and the SPARQL standard does not.

They are kept as they were, without results. Most can be repaired: group by
the projected variables, and replace the `bif:` spatial functions with
GeoSPARQL functions (`geof:sfWithin`, `geof:sfIntersects`, `geof:distance`)
in a store that supports them.
