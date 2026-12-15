# Brisbane City Council

| | |
|---|---|
| **Council** | Brisbane City Council |
| **Website** | <https://www.brisbane.qld.gov.au> |
| **Open data portal** | <https://data.brisbane.qld.gov.au> |
| **Supported since** | 1.20220507.01 (first release) |
| **Current data source since** | v3.0.0 |
| **Licence** | Creative Commons Attribution 4.0 (CC BY 4.0) |
| **Sensors available** | Normal, Recycle, Kerbside |

## Bin collections (normal and recycle)

| | |
|---|---|
| **Dataset** | Waste and recycling — Bin Collection Calendar (`bin-collection-calendar`) |
| **Dataset page** | <https://data.brisbane.qld.gov.au/explore/dataset/bin-collection-calendar/> |
| **API endpoint** | `https://data.brisbane.qld.gov.au/api/explore/v2.1/catalog/datasets/bin-collection-calendar/records` |
| **Property key stored** | `property_id` (Council property ID) |

Example query (one property):

```
https://data.brisbane.qld.gov.au/api/explore/v2.1/catalog/datasets/bin-collection-calendar/records?where=property_id%20%3D%20%221132951%22&limit=1
```

Fields used:

| Field | Example | Used for |
|---|---|---|
| `property_id` | `1132951` | Stored key and lookup |
| `suburb` | `YERONGA` | Configuration – suburb list |
| `street_name` | `AVOCA ST` | Configuration – street list |
| `house_number` | `14` | Configuration – house number list |
| `collection_day` | `TUESDAY` | Collection day |
| `next_yellow_bin` | `2026-12-08` | Recycling week (see below) |

**Recycling week:** `next_yellow_bin` is used as an anchor. A week is a recycling week if it is an even number of weeks from the week of that date. Because the date is only used as an anchor, the sensors stay correct even if the dataset is not refreshed for a while.

**Green bin:** the green bin is optional in Brisbane and is collected in the week opposite recycling. Whether the property has one is set by the *Property has green bin* option.

## Kerbside collection

| | |
|---|---|
| **Status** | Supported |
| **Dataset** | Same dataset as bin collections (`bin-collection-calendar`) |
| **API endpoint** | Same record as bin collections – no extra API call |

Fields used:

| Field | Example | Used for |
|---|---|---|
| `items_out_on_footpath` | `2027-04-24` | Date items can be put out – the kerbside alert is based on this |
| `date_of_collection` | `2027-04-26` | Start of the collection |

## Council-specific notes and limitations

- **Units:** all units at a street address share the same collections, so only the house number is selected. The `property_id` of any unit (or the base property) at that address is stored.
- **`collection_zone` attribute (deprecated):** the Bin Collection Calendar does not include the collection zone, so this attribute has been `null` since v3.0.0. It will be removed in a future release.
- **House number suffixes:** the dataset has a `house_number_suffix` field (e.g. `14A`) that is not currently used.

## What can I do to help?

Nothing is needed – Brisbane City Council publishes everything the integration uses. If your bin days ever look wrong, compare them with Council's own bin day lookup and [report an issue](https://github.com/mark1foley/Brisbane-Bin-Day-Sensor/issues).

## Verification

- 14 Avoca St, Yeronga – red and yellow collected Tuesday 8 December 2026, alerts and next dates confirmed on a live installation (v3.0.2).

## History

| Version | Change |
|---|---|
| 1.20220507.01 | Brisbane City Council supported (first release) |
| 3.0.0 | Changed to the Bin Collection Calendar dataset. Previously used three datasets: `waste-collection-days-collection-days`, `waste-collection-days-collection-weeks` and `kerbside-large-item-collection-schedule` |
