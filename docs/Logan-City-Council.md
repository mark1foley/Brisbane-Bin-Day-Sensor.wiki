# Logan City Council

| | |
|---|---|
| **Council** | Logan City Council |
| **Website** | <https://www.logan.qld.gov.au> |
| **Open data portal** | <https://data-logancity.opendata.arcgis.com> |
| **Supported since** | v3.1.1 |
| **Current data source since** | v3.1.1 |
| **Licence** | The hub lists CC BY 3.0 AU in its metadata but shows the licence as "Custom License" |
| **Sensors available** | Normal, Recycle |

## Bin collections (normal and recycle)

| | |
|---|---|
| **Dataset** | Logan City Bin Collection (hosted feature layer, published since March 2017) |
| **Dataset page** | <https://data-logancity.opendata.arcgis.com/datasets/logan-city-bin-collection> |
| **API endpoint** | `https://services5.arcgis.com/ZUCWDRj8F77Xo351/arcgis/rest/services/Logan_City_Bin_Collection/FeatureServer/0/query` |
| **Property key stored** | `Property_Key` (Council property ID) |

Example query (one property):

```
https://services5.arcgis.com/ZUCWDRj8F77Xo351/arcgis/rest/services/Logan_City_Bin_Collection/FeatureServer/0/query?where=Property_Key%3D%27189677%27&outFields=*&returnGeometry=false&f=json
```

Fields used:

| Field | Example | Used for |
|---|---|---|
| `Property_Key` | `189677` | Stored key and lookup |
| `Suburb` | `SPRINGWOOD` | Configuration – suburb list |
| `Street` | `GRENVILLE STREET` | Configuration – street list |
| `Start_House_Number` | `13` | Configuration – house number list |
| `Collection_Day` | `TUE` | Collection day |
| `Recycling_Week` | `Week 1` / `Week 2` | Recycling week (see below) |

**Recycling week:** the dataset description states: *"Week 1 coincides with the week starting Sunday 10/7/2016 and Week 2 coincides with the week starting Sunday 03/07/2016."* Logan weeks run Sunday to Saturday, while the integration works in Monday-to-Sunday weeks, so the integration anchors Week 1 on **Monday 11 July 2016**, the first collection day of Council's Week 1. Collections are Monday to Friday.

**Green bin:** the green bin is optional in Logan and is collected in the fortnight opposite recycling. Whether the property has one is set by the *Property has green bin* option. The dataset's `Green_Waste_Week` field is not used.

## Kerbside collection

| | |
|---|---|
| **Status** | Not supported |
| **Reason** | Council publishes its kerbside clean-up schedule only as a CSV file (*Logan City Council Kerbside Cleanup Schedule*, ArcGIS item `17ae783777574d33bbf992c08fc24be0`), not through a query API. The integration only uses data Council publishes through a documented API. |

## Council-specific notes and limitations

- **Units:** all units at a street address share the same collections, so only the house number is selected. The `Property_Key` of any record at that address is stored.
- **House number ranges:** a few records cover a range of house numbers (`Start_House_Number` to `End_House_Number`). Only the start number is shown in the house number list.
- **Commercial properties:** the dataset includes Council-serviced commercial properties as well as domestic ones.
- **Update frequency:** the dataset description says it is updated quarterly.

## What can I do to help?

Contact Logan City Council and ask them to publish the **kerbside clean-up schedule** through their open data hub as a data service, the same way they publish the bin collection data – not only as a downloadable file. That would allow a kerbside sensor to be added for Logan.

## Verification

- 13 Grenville St, Springwood (Tuesday, Week 1) – integration dates match Council's MyLogan lookup on 8 December 2026: green Tuesday 8 December, recycling Tuesday 15 December.

## History

| Version | Change |
|---|---|
| 3.1.1 | Logan City Council supported (bin collections only) |
