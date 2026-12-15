# City of Moreton Bay

| | |
|---|---|
| **Council** | City of Moreton Bay |
| **Website** | <https://www.moretonbay.qld.gov.au> |
| **Open data portal** | <https://datahub.moretonbay.qld.gov.au> |
| **Supported since** | v3.1.1 |
| **Current data source since** | v3.1.1 |
| **Licence** | Not specified (data.gov.au lists the licence as "Not Specified") |
| **Sensors available** | Normal, Recycle |

## Bin collections (normal and recycle)

| | |
|---|---|
| **Dataset** | MBRC Property Waste Collections (hosted feature layer `MBRC_Waste`) |
| **Dataset page** | <https://datahub.moretonbay.qld.gov.au/datasets/moretonbay::mbrc-property-waste-collections> |
| **API endpoint** | `https://services-ap1.arcgis.com/152ojN3Ts9H3cdtl/arcgis/rest/services/MBRC_Waste/FeatureServer/0/query` |
| **Property key stored** | `lot` and `plan_`, stored as `lot/plan` (e.g. `446/SP231818`) |

Example query (one property):

```
https://services-ap1.arcgis.com/152ojN3Ts9H3cdtl/arcgis/rest/services/MBRC_Waste/FeatureServer/0/query?where=lot%3D%27446%27%20AND%20plan_%3D%27SP231818%27&outFields=*&returnGeometry=false&f=json
```

Fields used:

| Field | Example | Used for |
|---|---|---|
| `lot`, `plan_` | `446`, `SP231818` | Stored key and lookup |
| `Suburb` | `NORTH LAKES` | Configuration – suburb list |
| `Road` | `KINGSTON COURT` | Configuration – street list |
| `House_No` | `12` | Configuration – house number list |
| `ADDRESS` | `12 KINGSTON COURT NORTH LAKES` | Rows without an address are excluded |
| `Bin_Day` | `FRIDAY` | Collection day |
| `Recycle_Week` | `WEEK 1` / `WEEK 2` | Recycling week (see below) |

**Recycling week:** Council does not publish which calendar week is `WEEK 1`. The integration anchors `WEEK 1` on **Monday 13 July 2026**. This was derived from Council's bin day lookup and checked on 6 December 2026 against six properties covering both weeks, four collection days and suburban, town and rural areas (see Verification). It will be replaced if Council publishes a reference date.

**Green bin:** garden organics (GO) bins are emptied fortnightly on the general waste day, in the week opposite recycling. Since 2 December 2024 they have been a standard service for residential properties with a land size between 300 and 2,000 m² (residents can opt out). Whether the property has one is set by the *Property has green bin* option.

## Kerbside collection

| | |
|---|---|
| **Status** | Not supported |
| **Reason** | Council discontinued its on-demand kerbside large item collection service in 2022, so there is no schedule to publish. |

## Council-specific notes and limitations

- **No property ID:** Council does not publish a property ID, so the parcel's lot and plan are stored instead.
- **Units:** all units at a street address share the same collections, so only the house number is selected. Lot and plan numbers are internal only – unit numbers and lot numbers usually differ, and units at one address can be on more than one plan.
- **Common property:** body corporate common property rows (`lot` = `CP`) have no address and are excluded.
- **Geometry:** the service returns parcel polygons even when asked not to (`returnGeometry=false` is ignored). The integration uses distinct-value queries for the configuration lists, which never return geometry.
- **No published reference date:** see Recycling week above.

## What can I do to help?

Contact the City of Moreton Bay and ask them to add a **reference date for the recycling week** to the description of their *MBRC Property Waste Collections* dataset – for example, "WEEK 1 is the week starting Monday 13 July 2026". Logan City Council already does this for its dataset. It would remove the need for the integration to rely on a date worked out from Council's bin day lookup.

## Verification

Anchor checked against Council's bin day lookup on 6 December 2026 – recycling and green dates matched for all six properties:

| Address | Day | Week | Recycling | Green |
|---|---|---|---|---|
| 12 Kingston Court, North Lakes | Fri | 1 | 18 Dec | 11 Dec |
| 3546 Mt Mee Road, Dayboro | Wed | 1 | 16 Dec | 9 Dec |
| 3/122 King Street, Caboolture | Thu | 1 | 17 Dec | 10 Dec |
| 24 Faheys Road, Albany Creek | Mon | 2 | 7 Dec | 14 Dec |
| 34 Vievers Street, Caboolture | Tue | 2 | 8 Dec | 15 Dec |
| 217 Dawson Creek Road, Highvale | Wed | 2 | 9 Dec | 16 Dec |

## History

| Version | Change |
|---|---|
| 3.1.1 | City of Moreton Bay supported (bin collections only) |
