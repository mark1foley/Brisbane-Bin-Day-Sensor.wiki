# Sunshine Coast Council

| | |
|---|---|
| **Council** | Sunshine Coast Council |
| **Website** | <https://www.sunshinecoast.qld.gov.au> |
| **Open data portal** | <https://data.sunshinecoast.qld.gov.au> |
| **Supported since** | Not supported (assessed December 2026) |
| **Current data source since** | n/a |
| **Licence** | Not confirmed |
| **Sensors available** | None |

## Bin collections (normal and recycle)

| | |
|---|---|
| **Status** | Not supported |
| **Reason** | Council publishes the general waste collection day for each property, but not which fortnight the recycling and garden organics bins are collected. The integration needs both. |

Two Council services were assessed:

### 1. Bin Collection Days (`DomesticBinCollectionDays_SCRC`)

| | |
|---|---|
| **Service** | `https://geopublic.scc.qld.gov.au/arcgis/rest/services/Health/DomesticBinCollectionDays_SCRC/MapServer/0` (also published at `gislegacy.scc.qld.gov.au`) |
| **Description** | "Bulk bin and domestic Bin collection data of the Sunshine Coast" |
| **Contains** | One row per **general waste** bin service, with the property and collection day |
| **Missing** | Recycling and garden organics services, and therefore their collection week |

Useful fields:

| Field | Example | Notes |
|---|---|---|
| `LOTPLAN` | `14RP181766` | Lot and plan |
| `Property_Number` | `36148` | Council property number |
| `Address`, `Streetname`, `Locality` | `6`, `Crescent Rd`, `EUMUNDI` | Mixed case street names |
| `Service_Type` | `D240`, `D140`, `D140I` | General waste bin services only |
| `CollectionDay` | `Monday` | General waste day |
| `Round`, `RoundDesc` | `17`, `RCC2407 Monday` | General waste collection round |
| `Week` | `0` | **0 for every row in the layer** – general waste is weekly |

The layer has a `Week` field that appears designed for fortnightly services, but only weekly general waste services are published, so it is always `0`.

Example query (fast – no geometry):

```
https://geopublic.scc.qld.gov.au/arcgis/rest/services/Health/DomesticBinCollectionDays_SCRC/MapServer/0/query?where=Locality%3D'EUMUNDI'%20AND%20Streetname%20LIKE%20'Crescent%25'&outFields=Address,Streetname,Service_Type,Week,Round,RoundDesc,CollectionDay&returnGeometry=false&f=json
```

Distinct `Week` values across the whole layer – returns only `0`:

```
https://geopublic.scc.qld.gov.au/arcgis/rest/services/Health/DomesticBinCollectionDays_SCRC/MapServer/0/query?where=1%3D1&outFields=Week&returnDistinctValues=true&returnGeometry=false&f=json
```

### 2. Waste services register (`Health_SCRC`)

| | |
|---|---|
| **Service** | `https://geopublic.scc.qld.gov.au/arcgis/rest/services/Health/Health_SCRC/MapServer` |
| **Contains** | Layers for general, recycle and garden services (kerbside, on-property, bulk, commercial, and "All Waste Services"). Each row is a bin service on a property – type, quantity, start date and charges |
| **Missing** | Collection day, week or round – no layer in the service has them |

Example – recycling service for one property (layer 12, *Recycle - Kerbside Domestic Bin Services*):

| Field | Example | Notes |
|---|---|---|
| `land_no`, `property_no` | `515290`, `14713` | Property identifiers |
| `service_type` | `R240` | 240 L domestic recycle bin |
| `service_qty` | `0.5` | Half a collection per week – fortnightly |
| `start_date` | 22 March 2002 | When the service started |
| `service_amount`, `service_qty_before/after` | | Rating and billing details |

This confirms a property **has** a fortnightly recycling service, but not **which** fortnight.

### Council website

Council's [bin collection days](https://www.sunshinecoast.qld.gov.au/living-and-community/waste-and-recycling/bin-collection-days) lookup does show recycling and garden organics dates (for example Crescent Rd, Eumundi: recycling 7 and 21 December 2026, garden organics 14 and 28 December 2026). It gets them from an internal website API (`/__server__/api/v1/streets/...`) that is not documented or published as open data, so it is not used.

## Kerbside collection

| | |
|---|---|
| **Status** | Not assessed |
| **Reason** | Bin collections are not supported, so kerbside data was not assessed. |

## Council-specific notes and limitations

- **What would make it supportable:** publish the recycling and garden organics bin services in the Bin Collection Days layer (`DomesticBinCollectionDays_SCRC`). The existing `Week` field could then show which fortnight each is collected – the layer already has everything else the integration needs.
- **Query performance:** queries with `returnGeometry=false` and a filter on the correct case (street names are mixed case, e.g. `Crescent Rd`) return instantly. Queries that return geometry are very large (about 850 KB for one suburb), and the ArcGIS query page's builder upper-cases values, so its queries match nothing and can run for many minutes.

## What can I do to help?

Contact Sunshine Coast Council and ask them to **add recycling and garden organics collections to their existing *Bin Collection Days* data** – including which week (1 or 2) each is collected. The data already has a field for the week; only the general waste (weekly) collections are currently included. With that one change, Sunshine Coast could be supported.

## Verification

Assessed 15 December 2026:

- Crescent Rd, Eumundi – 40 services returned, all general waste (`D240`, `D140`, `D140I`), Monday, round 17, `Week` 0.
- Whole layer – distinct `Week` values: `0` only.
- `Health_SCRC` – all waste layers checked; none has a collection day, week or round.

## History

| Date | Change |
|---|---|
| December 2026 | Assessed – not supported (recycle week not published) |
