# Brisbane Bin Day Sensor

A Home Assistant integration that tells you when to put your bins out. For each property you add, it creates sensors that turn on before collection day and show which bins are due – general waste every week, plus recycling or garden waste in alternate weeks. Where the Council publishes it, an optional sensor also reminds you about kerbside large item collections.

Installation, configuration and the full list of sensor attributes are in the [README](https://github.com/mark1foley/Brisbane-Bin-Day-Sensor#readme).

## How it works

The integration only uses information that **Councils publish themselves** as open data. It doesn't copy information from Council websites or use third-party apps. That way it keeps working when websites change, and the information always comes straight from the Council.

The catch is that it can only support Councils that publish the right information. If yours doesn't yet, see [What can I do to help?](#what-can-i-do-to-help) below.

If you need a Council that isn't supported here, the [Waste Collection Schedule](https://github.com/mampfes/hacs_waste_collection_schedule) integration takes a different approach and covers many more Councils.

## Supported Councils

| Council                    | Bin sensors | Kerbside sensor | Supported since      | Details                                                 |
| -------------------------- | ----------- | --------------- | -------------------- | ------------------------------------------------------- |
| Brisbane City Council      | ✓          | ✓              | First release (2022) | [Brisbane City Council](Brisbane-City-Council)           |
| Logan City Council         | ✓          | –              | v3.1.1               | [Logan City Council](Logan-City-Council)                 |
| City of Moreton Bay        | ✓          | –              | v3.1.1               | [City of Moreton Bay](City-of-Moreton-Bay)               |
| Toowoomba Regional Council | ✓          | –              | v3.2.1               | [Toowoomba Regional Council](Toowoomba-Regional-Council) |

Each Council's page explains where the information comes from, anything to be aware of for that Council, and how you can help improve its support.

## Councils not yet supported

These South East Queensland Councils have been looked at but don't yet publish the information the integration needs.

| Council                                         | What's missing                                                                                                                           | What can I do to help?                                                                                                           |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| [Sunshine Coast Council](Sunshine-Coast-Council) | Recycling and garden organics weeks aren't included in Council's published data – only general waste ([details](Sunshine-Coast-Council)) | Contact the Council and ask them to add recycling and garden organics collections to their existing *Bin Collection Days* data |
| Gold Coast City Council                         | Bin days are only available through the lookup on Council's website                                                                      | Contact the Council and request that they publish waste collection data                                                          |
| Redland City Council                            | Bin days are only available through a third-party app                                                                                    | Contact the Council and request that they publish waste collection data                                                          |
| Noosa Shire Council                             | Bin days are shown on Council's online map, but the information isn't published as open data                                             | Contact the Council and request that they publish waste collection data                                                          |
| Ipswich City Council                            | Bin days are only available through Council's website                                                                                    | Contact the Council and request that they publish waste collection data                                                          |
| Scenic Rim Regional Council                     | Bin days are only available through Council's website                                                                                    | Contact the Council and request that they publish waste collection data                                                          |
| Lockyer Valley Regional Council                 | Bin days are only available through Council's website                                                                                    | Contact the Council and request that they publish waste collection data                                                          |
| Somerset Regional Council                       | Bin days are only available through Council's website                                                                                    | Contact the Council and request that they publish waste collection data                                                          |

Councils outside South East Queensland are welcome too, as long as they publish the information below.

## What a Council needs to publish

For a Council to be added, it needs to publish the following itself – on its open data website or mapping service – free to use and without needing to log in.

**For every property:**

1. **The address** – suburb, street and house number, so you can find your property.
2. **A property reference** – a Council property number, or the lot and plan.
3. **The collection day** – the day of the week the bins are collected.
4. **The recycling week** – which fortnight the recycling bin is collected. This can be a week number (1 or 2) with a published reference date (for example "Week 1 is the week starting 13 July 2026"), or the next recycling collection date.

**Optional:**

5. **Kerbside collection dates** – if the Council runs a scheduled kerbside large item collection, when it is for each suburb or area.

**And it needs to be:**

- **Published by the Council** – not only available through a third-party app.
- **Described** – a short description of what the information is and what each part means, so it can be used correctly.
- **Kept in the same place** – if the web address changes, the integration stops working until it's updated.

A bin day lookup on a Council website isn't enough on its own. The information behind it has to be published as open data.

## What can I do to help?

The most useful thing you can do is ask your Council. Councils take requests from residents seriously, especially when neighbouring Councils already publish this information.

You could send something like:

> I use a home automation system that reminds me when to put my bins out. It works with Councils that publish their waste collection information as open data – Brisbane, Logan, Moreton Bay and Toowoomba already do.
>
> Could Council please publish, as open data, the collection day and recycling week for each residential property (with the address and a property reference such as the lot and plan)?
>
> A list of exactly what's needed is here: https://github.com/mark1foley/Brisbane-Bin-Day-Sensor/wiki#what-a-council-needs-to-publish

Each Council's page also has its own *What can I do to help?* section with the specific change that Council would need to make.

If your Council publishes the information and it isn't supported yet, [open an issue](https://github.com/mark1foley/Brisbane-Bin-Day-Sensor/issues) with a link to it.

## Reporting a problem

If your bin days look wrong, compare them with your Council's own bin day lookup first. If they differ, follow the steps in [Reporting an Issue](https://github.com/mark1foley/Brisbane-Bin-Day-Sensor#reporting-an-issue) in the README.
