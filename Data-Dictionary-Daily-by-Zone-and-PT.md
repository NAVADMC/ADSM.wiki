| Variable           | ShortDescription                  | LongDescription                                                                              |
|--------------------|-----------------------------------|----------------------------------------------------------------------------------------------|
| id                 | Identifier                        | Unique identifier of the record                                                              |
| iteration          | Run                               | Number that indicates the run or iteration of the simulation                                 |
| day                | Day within the iteration          | Day of record                                                                                |
| last_day           | Last Day Flag                     | Boolean value indicating if this record is the last day of the iteration (1=True, 0 = False) |
| zone_id            | Zone Identifier                   | Unique identifer of the zone, links to ScenarioCreator_Zone.id                               |
| unitsInZone        | Units in Zone                     | On each day, the number of units in the zone                                                 |
| unitDaysInZone     | Unit days in zone                 | On each day, the number of non-destroyed farms in the zone is added to this count            |
| animalDaysInZone   | Animal days in zone               | On each day, the number of living animals in the zone is added to this count                 |
| production_type_id | Identifier of the production type | Numeric identifier of the production type, links to ScenarioCreator_ProductionType.id        |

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