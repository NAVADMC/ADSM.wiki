| Output Variable Name | Descriptive Name | Type | Total | By Production Type | By Cause/Reason | By Zone |
| :------------------- |:----------------:|:----:|:-----:| :-----------------:| :-------------: | :-----: |
| tsdUSusc             |TRANSITION_STATE_DAILY_UNIT_SUSCEPTIBLE| int | x | x |   |   |
| tsdULat              |TRANSITION_STATE_DAILY_UNIT_LATENT| int | x | x |   |   |
| tsdUSubc             |TRANSITION_STATE_DAILY_UNIT_SUBCLINICAL| int | x | x |   |   |
| tsdUClin             |TRANSITION_STATE_DAILY_UNIT_CLINICAL| int | x | x |   |   |
| tsdUNImm             |TRANSITION_STATE_DAILY_UNIT_NAT_IMMUNE| int | x | x |   |   |
| tsdUVImm             |TRANSITION_STATE_DAILY_UNIT_VAC_IMMUNE| int | x | x |   |   |
| tsdUDest             |TRANSITION_STATE_DAILY_UNIT_DESTROYED| int | x | x |   |   |
| tsdASusc             |TRANSITION_STATE_DAILY_ANIMAL_SUSCEPTIBLE| int | x | x |   |   |
| tsdALat              |TRANSITION_STATE_DAILY_ANIMAL_LATENT| int | x | x |   |   |
| tsdASubc             |TRANSITION_STATE_DAILY_ANIMAL_SUSCEPTIBLE| int | x | x |   |   |
| tsdAClin             |TRANSITION_STATE_DAILY_ANIMAL_CLINICAL| int | x | x |   |   |
| tsdANImm             |TRANSITION_STATE_DAILY_ANIMAL_NAT_IMMUNE| int | x | x |   |   |
| tsdAVImm             |TRANSITION_STATE_DAILY_ANIMAL_VAC_IMMUNE| int | x | x |   |   |
| tsdADest             |TRANSITION_STATE_DAILY_ANIMAL_DESTROYED| int | x | x |   |   |
| diseaseDuration      |  | int | x |   |   |   |
| expnU                |EXPOSED_NEW_UNIT_X  | int | x | x | x |   |
| expcU                |EXPOSED_CUM_UNIT_X| int | x | x | x |   |
| expnA                |EXPOSED_NEW_ANIMAL_X| int | x | x | x |   |
| expcA                |EXPOSED_CUM_ANIMAL_X| int | x | x | x |   |
| adqnU                |NOT_IN_ACCESS_IN_THIS_FORM| int | x |   |   |   |
| adqcU                |NOT_IN_ACCESS_IN_THIS_FORM| int | x |   |   |   |
| infnU                |INFECTION_NEW_UNIT_X| int | x | x | x |   |
| infcU                |INFECTION_CUM_UNIT_X| int | x | x | x |   |
| infnA                |INFECTION_NEW_UNIT_X| int | x | x | x |   |
| infcA                |INFECTION_NEW_UNIT_X| int | x | x | x |   |
| detOccurred          |NOT_IN_ACCESS_IN_THIS_FORM| int | x |   |   |   |
| firstDetection       |FIRST_DETECTION| int | x | x | x |   |
| lastDetection        |LAST_DETECTION| int | x | x | x |   |
| detnU                |NOT_IN_ACCESS_IN_THIS_FORM| int | x | x | x |   |
| detcU                |DETECT_CUM_UNIT_X| int | x | x | x |   |
| detnA                |NOT_IN_ACCESS_IN_THIS_FORM| int | x | x | x |   |
| detcA                |DETECT_CUM_ANIMAL_X| int | x | x | x |   |
| zoneArea             |  | float |   |   |   | x |
| maxZoneArea          |  | float |   |   |   | x |
| maxZoneAreaDay       |  | int |   |   |   | x |
| zonePerimeter        |  | float |   |   |   | x |
| maxZonePerimeter     |  | float |   |   |   | x |
| maxZonePerimeterDay  |  | int |   |   |   | x |
| unitsInZone          |  | int |   | x |   | x |
| unitDaysInZone       |  | int |   | x |   | x |
| animalDaysInZone     |  | int |   | x |   | x |
| trnUp                |  | int | x | x | x |   |
| trnU                 |  | int | x | x | x |   |
| trcUp                |  | int | x | x | x |   |
| trcU                 |  | int | x | x | x |   |
| trnAp                |  | int | x | x | x |   |
| trnA                 |  | int | x | x | x |   |
| trcAp                |  | int | x | x | x |   |
| trcA                 |  | int | x | x | x |   |
| exmnU                |  | int | x | x | x |   |
| exmcU                |  | int | x | x | x |   |
| exmnA                |  | int | x | x | x |   |
| exmcA                |  | int | x | x | x |   |
| tstcU                |  | int | x | x | x |   |
| tstcA                |  | int | x | x | x |   |
| tstcUTruePos         |  | int | x | x |   |   |
| tstcUTrueNeg         |  | int | x | x |   |   |
| tstcUFalsePos        |  | int | x | x |   |   |
| tstcUFalseNeg        |  | int | x | x |   |   |
| costSurveillance     |  | float | x |   |   |   |
| vaccOccurred         |  | int | x |   |   |   |
| firstVaccination     |  | int | x | x | x |   |
| vacwU                |  | int | x | x |   |   |
| vacnU                |  | int | x | x | x |   |
| vaccU                |  | int | x | x | x |   |
| vacwUMax             |  | int | x |   |   |   |
| vacwUMaxDay          |  | int | x |   |   |   |
| vacwUDaysInQueue     |  | int | x |   |   |   |
| vacwUTimeAvg         |  | float | x |   |   |   |
| vacwUTimeMax         |  | int | x |   |   |   |
| vacwA                |  | float | x | x |   |   |
| vacnA                |  | int | x | x | x |   |
| vaccA                |  | int | x | x | x |   |
| vacwAMax             |  | float | x |   |   |   |
| vacwAMaxDay          |  | int | x |   |   |   |
| vacwADaysInQueue     |  | float | x |   |   |   |
| vaccSetup            |  | float | x |   |   |   |
| vaccVaccination      |  | float | x |   |   |   |
| vaccSubtotal         |  | float | x |   |   |   |
| destrOccurred        |  | int | x |   |   |   |
| firstDestruction     |  | int | x | x | x |   |
| deswU                |  | int | x | x |   |   |
| desnU                |  | int | x | x | x |   |
| descU                |  | int | x | x | x |   |
| deswUMax             |  | int | x |   |   |   |
| deswUMaxDay          |  | int | x |   |   |   |
| deswUDaysInQueue     |  | int | x |   |   |   |
| deswUTimeAvg         |  | float | x |   |   |   |
| deswUTimeMax         |  | int | x |   |   |   |
| deswA                |  | int | x | x |   |   |
| desnA                |  | int | x | x | x |   |
| descA                |  | int | x | x | x |   |
| deswAMax             |  | int | x |   |   |   |
| deswAMaxDay          |  | int | x |   |   |   |
| deswADaysInQueue     |  | int | x |   |   |   |
| destrAppraisal       |  | float | x |   |   |   |
| destrEuthanasia      |  | float | x |   |   |   |
| destrIndemnification |  | float | x |   |   |   |
| destrDisposal        |  | float | x |   |   |   |
| destrCleaning        |  | float | x |   |   |   |
| destrSubtotal        |  | float | x |   |   |   |
| outbreakDuration     |  | int | x |   |   |   |
| costsTotal           |  | float | x |   |   |   |
