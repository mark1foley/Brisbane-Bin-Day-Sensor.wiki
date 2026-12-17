# Tweed Shire Council

| | |
|---|---|
| **Council** | Tweed Shire Council (NSW) |
| **Website** | <https://www.tweed.nsw.gov.au> |
| **Open data portal** | <https://data-tweed.opendata.arcgis.com> |
| **Supported since** | Not supported (assessed December 2026) |
| **Current data source since** | n/a |
| **Licence** | Creative Commons Attribution 4.0 (CC BY 4.0) |
| **Sensors available** | None |

## Bin collections (normal and recycle)

| | |
|---|---|
| **Status** | Not supported |
| **Reason** | Council publishes waste collection data on its open data hub, but it was last updated in December 2018. Newer estates are missing entirely, and schedules for older streets can't be confirmed as current. |

Council publishes two waste collection datasets. Both meet the integration's requirements apart from being out of date.

### 1. Waste Collection - Parcel Based (preferred)

| | |
|---|---|
| **Service** | `https://services1.arcgis.com/KURAxOhGWn5RdCPg/arcgis/rest/services/Waste_Collection__Parcel_Based_OD/FeatureServer/0` |
| **Records** | 33,160 parcels |
| **Published / data updated** | 20 September 2018 / 11 December 2018 |

Useful fields:

| Field | Example | Notes |
|---|---|---|
| `LOT_SECTION_PLAN` | `49//851286` | Property key (lot / section / plan) |
| `ADDRESS` | `6 Warne Place POTTSVILLE 2489` | House number, street, suburb and postcode in one field |
| `STREET_NAME` | `Warne Place` | Mixed case |
| `SERVICE_DAY` | `Mon  Week 2` | Collection day **and** week in one field (note the double space) |
| `RED_FREQUENCY` | `Fortnightly` | Red (landfill) bin frequency – suggests some properties have a weekly red bin |
| `GREEN_WASTE` | `Compulsory` | Organics service |
| `COLLECTION_COMB` | `Single Unit Dwelling serviced` | Service type |
| `Timestamp` | `20180723` | Date of the data |

Example query:

```
https://services1.arcgis.com/KURAxOhGWn5RdCPg/arcgis/rest/services/Waste_Collection__Parcel_Based_OD/FeatureServer/0/query?where=STREET_NAME%20%3D%20'WARNE%20PLACE'&outFields=*&returnGeometry=false&f=json
```

### 2. Waste Collection - Street Based

| | |
|---|---|
| **Service** | `https://services1.arcgis.com/KURAxOhGWn5RdCPg/arcgis/rest/services/Waste_Collection_Street/FeatureServer/0` |
| **Records** | 1,784 streets |
| **Published / data updated** | 11 December 2018 / 11 December 2018 |

Useful fields:

| Field | Example | Notes |
|---|---|---|
| `Suburb`, `Street_Name` | `POTTSVILLE`, `WARNE PLACE` | Upper case |
| `Collection_Day` | `MONDAY` | |
| `Recycle_Week` | `WEEK 2` | Yellow bin fortnight |
| `New_Green_Waste` | `WEEK 1` | Always opposite `Recycle_Week` – most likely the **red** bin fortnight, despite the name (green is weekly) |
| `Recycle_Day` | `MONDAY` | Separate field for the recycling day |
| `Timestamp` | `20180723` | Date of the data |

Each street has exactly one schedule: the number of distinct suburb/street combinations (1,784) equals the number of distinct suburb/street/schedule combinations (1,784).

Example query:

```
https://services1.arcgis.com/KURAxOhGWn5RdCPg/arcgis/rest/services/Waste_Collection_Street/FeatureServer/0/query?where=Suburb%20%3D%20'POTTSVILLE'%20AND%20Street_Name%20%3D%20'WARNE%20PLACE'&outFields=*&returnGeometry=false&f=json
```

### Why the data can't be used

- **Last updated December 2018:** both datasets show *Data Updated: 11 December 2018*, and every record has the timestamp `20180723`. Only the descriptions have been edited since (January 2026).
- **Council's own system is more up to date than its open data:** for example, Council's bin collection day lookup has Murraya Way, Cudgen (red bin next collected Tuesday 22 December 2026), but the street isn't in the open data – although it has had completed houses for years (17 Murraya Way, a 4-bedroom house, was sold in March 2017).
- **Schedules may have changed:** Council has started a new 10-year waste collection contract since 2018, so collection days and weeks for older streets may no longer match.

## Kerbside collection

| | |
|---|---|
| **Status** | Not supported |
| **Reason** | Tweed's bulky goods collection is booked on call, not scheduled, so there is no schedule to publish. |

## Council-specific notes and limitations

These would apply if the data is updated:

- **Different bin system:** Tweed uses a three-bin system with a **weekly green (organics)** bin, and **yellow (recycling)** and **red (landfill)** bins collected fortnightly in alternate weeks. The South East Queensland Councils supported so far have a weekly red bin with yellow and green alternating, and the integration's sensors are built around that. Supporting Tweed would need the integration to know which bins go out each week for each Council (green + yellow one week, green + red the next), and the *Property has green bin* option wouldn't apply.
- **Weekly red bins:** `RED_FREQUENCY` suggests some properties (probably units or businesses) have a weekly red bin, which the integration would need to handle per property.
- **Address parsing:** the parcel dataset has no separate suburb or house number field, so they would be split out of `ADDRESS`. `SERVICE_DAY` would also be split into the day and the week.
- **Recycling week reference:** Council doesn't publish which calendar week is Week 1. It would need to be checked against Council's bin day lookup.
- **Street-level option:** if the street dataset were used instead, the integration would need a setup option without the house number (everyone on the street has the same schedule). The parcel dataset avoids this.

## What can I do to help?

Contact Tweed Shire Council's GIS team (gis@tweed.nsw.gov.au, as listed on the open data hub) and ask them to **update the *Waste Collection - Parcel Based* and *Waste Collection - Street Based* datasets and keep them up to date**. Everything else is already in place – the datasets, licence and structure all meet the integration's needs. Mentioning a street that's in Council's bin day lookup but missing from the open data, such as Murraya Way in Cudgen, helps show what's needed. It's also worth noting that the dataset descriptions were updated in January 2026, but the data itself is from December 2018. It would also help to ask them to state which calendar week is Week 1 in the dataset descriptions.

## Verification

Assessed 17 December 2026:

- Street dataset – Warne Place, Pottsville: Monday, recycling Week 2, `New_Green_Waste` Week 1. Osprey Place, Kingscliff: Monday, recycling Week 1, `New_Green_Waste` Week 2.
- Parcel dataset – 6 Warne Place, Pottsville: `Mon  Week 2`, matching the street dataset.
- Distinct street count (1,784) equals distinct street/schedule count (1,784) – one schedule per street.
- Murraya Way, Cudgen – in Council's bin collection day lookup (16 Murraya Way: red bin Tuesday 22 December 2026) but not in the street dataset.

## History

| Date | Change |
|---|---|
| December 2026 | Assessed – not supported (data last updated December 2018) |
