# Daily States - Supplemental Output File
| Variable | Description                                                                       |
|----------|-----------------------------------------------------------------------------------|
| Run      | Number that indicates the run or iteration of the simulation                      |
| Day      | Day within the iteration                                                          |
| ID       | Identifier of the unit as provided in the unitID or herdID of the population file |
| status   | Disease state of the unit                                                         |
| Lat      | Latitude of the unit                                                              |
| Lon      | Longitude of the unit                                                             |

## Status Domain in ADSM
| Variable   | Description    |
|------------|----------------|
| statusCode | definition     |
| B          | Subclinical    |
| C          | Clinical       |
| D          | Destroyed      |
| L          | Latent         |
| N          | Natural immune |
| S          | Susceptible*   |
| V          | Vaccine immune |

*Note that Susceptible are not included in the daily states file to reduce file size.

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