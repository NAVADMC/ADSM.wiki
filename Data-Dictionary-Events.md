# Daily Events - Supplemental Output File
| Variable        | Description                                                                                    |
|-----------------|------------------------------------------------------------------------------------------------|
| Run             | Number that indicates the run or iteration of the simulation                                   |
| Day             | Day within the iteration                                                                       |
| Type            | Type of event that occurred                                                                    |
| Reason          | Action that caused event                                                                       |
| ID              | Identifier of the unit as provided in the unitID or herdID of the population file              |
| Production Type | Description of the production type of the unit                                                 |
| Size            | Number of animals in the unit                                                                  |
| Lat             | Latitude of the unit                                                                           |
| Lon             | Longitude of the unit                                                                          |
| Zone            | Description of the named zone that the unit was in during event, using user-defined zone names |

## Type Domain in Daily Events
| Variable | Description |
| --- | --- |
| Detection   | Recognition of infected status by simulation                             |
| Vaccination | Vaccination event, cause by a trigger                                    |
| Destruction | Depopulation event, caused by detection or user defined destruction ring |
| Trace fwd   | Contact tracing event, in forward direction                              |
| Trace back  | Contact tracing event, in backwards direction                            |

## Reason Domain in Daily Events
| Variable | Description |
| --- | --- |
| Clin | Clinical exam                                                                          |
| Ring | Unit included in a user-defined radial ring which triggered event noted in Type column |
| Test | Lab testing triggered detection                                                        |

# Find more information about the database
+ [Database Overview](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary---Database-Overview)
+ [Naming](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Naming)
+ [Daily by PT](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Daily-by-PT)
+ [Daily by Zone](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Daily-by-Zone)
+ [Daily by Zone and PT](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Daily-by-Zone-and-PT)
+ [Daily Controls](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Daily-Controls)
+ [Unit Stats](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Unit-Stats)
+ [Overview Supplement](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Overview-Supplement)
+ [Events](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Events)
+ [Exposures](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Exposures)
+ [States](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-States)
+ [GIS day](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Mapping-files-GIS-day)
+ [GIS zone](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Mapping-files-GIS-zone)
+ [Input Parameters](https://github.com/NAVADMC/ADSM/wiki/Data-Dictionary-Input-Parameters)