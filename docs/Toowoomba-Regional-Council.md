# Toowoomba Regional Council

| | |
|---|---|
| **Council** | Toowoomba Regional Council |
| **Website** | <https://www.tr.qld.gov.au> |
| **Open data portal** | Council ArcGIS Server – <https://maps.tr.qld.gov.au/arcgis/rest/services/External> |
| **Supported since** | v3.2.0 |
| **Current data source since** | v3.2.0 |
| **Licence** | Not confirmed |
| **Sensors available** | Normal, Recycle |

## Bin collections (normal and recycle)

| | |
|---|---|
| **Dataset** | TRC Waste Service Days (layer 1 of the *TRC Bin Days Proposed* map service) – the data behind Council's waste collection day search |
| **Dataset page** | <https://maps.tr.qld.gov.au/arcgis/rest/services/External/External_Community_BinDaysProposed/MapServer/1> |
| **API endpoint** | `https://maps.tr.qld.gov.au/arcgis/rest/services/External/External_Community_BinDaysProposed/MapServer/1/query` |
| **Property key stored** | `LP` (lot and plan, e.g. `RP34897/26`) |

Example query (one property):

```
https://maps.tr.qld.gov.au/arcgis/rest/services/External/External_Community_BinDaysProposed/MapServer/1/query?where=LP%3D%27RP34897%2F26%27&outFields=Suburb,ADDRESS,LP,Garbage,RecycleBin,WeekDescription,CurrentWeekText&returnGeometry=false&f=json
```

Fields used:

| Field | Example | Used for |
|---|---|---|
| `LP` | `RP34897/26` | Stored key and lookup |
| `Suburb` | `CENTENARY HEIGHTS` | Configuration – suburb list |
| `ADDRESS` | `6 Ruth Street` | Configuration – street and house number lists (split into `6` and `Ruth Street`) |
| `Garbage` | `4` | Collection day: `1` = Monday … `5` = Friday |
| `RecycleBin` | `1` / `2` | Recycling week (see below) |
| `CurrentWeekText` | `14 December to 18 December` | Not used – shows the current collection week |
| `WeekDescription` | `Recycle` / `Greenwaste` | Not used – shows what the property puts out in the current week |

**Recycling week:** Council's data shows the current week and what each property puts out in it. For the week 14–18 December 2026 it showed `Recycle` for `RecycleBin` 1 and `Greenwaste` for `RecycleBin` 2, so the integration anchors **Week 1 on Monday 14 December 2026**.

**Green bin:** collected in the week opposite recycling. Whether the property has one is set by the *Property has green bin* option.

## Kerbside collection

| | |
|---|---|
| **Status** | Not supported |
| **Reason** | No scheduled kerbside large item collection service could be found on Council's website. |

## Council-specific notes and limitations

- **Street and house number in one field:** `ADDRESS` holds both (`6 Ruth Street`). The integration splits it at the first space, so house ranges such as `522-544 West Street` show as `522-544`. Addresses that don't start with a number (e.g. `Lot 2 …`) can't be selected.
- **Units:** all units at a street address share the same collections, so only the house number is selected.
- **Rows without an address:** some parcels have a blank suburb and address. They are excluded.
- **"Proposed" in the service name:** despite the name, this service matches Council's live waste collection day search (see Verification). If Council republishes it under another name, the integration will need updating.

## What can I do to help?

Contact Toowoomba Regional Council and ask them to **publish their waste collection data as documented open data** – with a description of what each field means. The data the integration uses is only available through Council's mapping service under a name that includes "Proposed", with no description, so it could change without notice.

## Verification

- 6 Ruth Street, Centenary Heights (Thursday, Week 1) – Council's waste collection day search on 15 December 2026 showed *General & Recycle, Thursday 17/12/2026*, matching the integration.

## History

| Version | Change |
|---|---|
| 3.2.0 | Toowoomba Regional Council supported (bin collections only) |
