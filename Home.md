# Council Waste Collection API Patterns

This integration only supports Councils that publish the required data themselves via a supported and documented API.  It focused initially on just the Brisbane City Council (hence the name) but support for other South East Queensland Councils is currently being investigated.

It does not use screen scaping techniques or third party datasets. FYI there is already a HA integration called [hacs_waste_collection_schedule](https://github.com/mampfes/hacs_waste_collection_schedule) that uses these kind of techniques extensively and consequently supports a much larger group of Councils.

## Pattern 1: Open Data (CKAN) - Currently Supported
- **Brisbane City Council:** `data.brisbane.qld.gov.au` (Suburb / Street / House lookup + Zone codes)

## Pattern 2: ArcGIS REST (Supported Public Endpoints) - Support being investigated
- **Logan City Council: ArcGIS Online**
  - API Explorer: `https://data-logancity.opendata.arcgis.com/datasets/logan-city-bin-collection/api`
- **Moreton Bay City Council: ArcGIS Online**
  - API Explorer: `https://datahub.moretonbay.qld.gov.au/datasets/0caa72fd1bcf425988319d363c96883d/api`
- **Sunshine Coast Council: Self-hosted ArcGIS Server**
  - Endpoint: `https://scc.qld.gov.au`
  - Key Fields: `Property_Number`, `Address`, `Locality`, `Streetname`, `CollectionDay`, `Week`, `Service_Type`, `Bin_Type`, `Bin_Size`
  - Secondary Layer (per-property bin quantities): `.../Health/Health_SCRC/MapServer/21`
- **Toowoomba Regional Council: Self-hosted ArcGIS Server**
  - Endpoint: `https://tr.qld.gov.au` (`TRC_WasteServiceDays`)
  - Key Fields: `StreetNo`, `ServiceType` (`'1'` = Domestic, `'2'` = Commercial), `GeneralWaste`, `RecyclingWaste`
  - Native SR: EPSG:7856 (pass `inSR=4326` for WGS84 coordinates)

## Pattern 3: Granicus / Undocumented Web Backend - Will Not Be Supported
- **Gold Coast City Council:** Granicus / OpenCities lookup widget
- **Redland City Council:** Granicus site redirecting to third-party LoopedIn/ImpactApps widget (`https://impactapps.com.au`)
- **Noosa Shire Council:** Noosa's separate [Waste Services mapping page](https://www.google.com/url?sa=i&source=web&rct=j&url=https://www.noosa.qld.gov.au/Environment-and-Waste/Waste-and-Recycling/Bin-collection-days&ved=2ahUKEwijwYXt1bqYAxVzjGMGHe3uI7sQy_kOegYIAggVEAk&opi=89978449&cd&psig=AOvVaw1rAV0nt7zknC_mGnxlPr6b&ust=1796505287123000) renders its interactive map using a hosted ArcGIS Online but the backend/API queries are undocumented

## Pattern 4: No Public API - Closed web lookups or static content only - Will Not Be Supported
- **Ipswich City Council**
- **Scenic Rim Regional Council**
- **Lockyer Valley Regional Council**
- **Somerset Regional Council**
