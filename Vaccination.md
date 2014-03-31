# Vaccination
## General Information on the vaccination module

A vaccination campaign may be modeled as a response to disease.  NAADSM will vaccinate units within a specified distance of detected units, in circles or rings around those detected units. A production-type specific parameter determines whether detection of an infected unit of a particular production type will trigger the formation of a vaccination ring and which production types will be vaccinated.  Options also exist for grouping production type into sectors.  The vaccination program can be set to end if detection slows to a user-defined level, and restart if new conditions are met. These options combine to allow flexibility in setting up the vaccination program, but require careful consideration as well.

When a unit is vaccinated, it remains Susceptible for a time while immunity develops, then becomes Vaccine Immune.  In the current version of NAADSM, vaccination is always 100% effective and conveys complete immunity to the vaccinated herd. The length of the immune period is determined for each vaccinated herd by a user-entered stochastic parameter.  After the immune period, the unit reverts to a susceptible state.  If a unit is infected after being vaccinated but before turning Vaccine Immune, the effects of the vaccination are cancelled. Vaccinating a unit that is not Susceptible has no effect on its disease state.

A vaccination program can be triggered a number of different ways (see Section [vaccination triggers] (#Vaccination-triggers)).  Vaccination can be stopped when certain user-specified conditions are met (see section [Ending a Vaccination program](##Ending-a-Vaccination-program)).  And vaccination can be restarted if desired (see section [Vaccination restart] (##Vaccination-restart)).

You must also specify the vaccination capacity, whether vaccination will occur in protective rings or suppressive circles (and to define the area of each), the vaccination priorities (in case the capacity is overwhelmed), and the vaccination setting for each production type (duration of immunity, etc.)

#Vaccination triggers

For all vaccination triggers, the user can create any number of triggers of each type, so that different values will apply to different production types.

Vaccine triggers:
* Disease has been detected in a given number of units of certain production types.  
* The rate of new detections has exceeded a given threshold.  The threshold is specified by a number of units and a number of days, for example, “3 or more units detected within 5 days.”  
* The Estimated Dissemination Rate has exceeded a given threshold.  The threshold is specified by a number of days and a ratio, for example, “initiate a vaccination program if the number of units detected in the last 5 days is 1.5× or more than the number of units detected in the 5 days before that.”  
* Disease has been detected in a given number of production type groups.  The intention of this trigger is to initiate a vaccination program when disease spreads beyond one industry “sector”.  This kind of trigger requires the modeler to divide the production types into groups, and specify in how many groups disease must be detected to trigger a vaccination program.
* A given number of days have elapsed since the first detection.  
* Any unit that has been marked for destruction because it was detected as diseased (that is, an Infected Premise) has been awaiting destruction for a given number of days.  The intention of this trigger is to initiate a vaccination program when destruction resources appear to be overwhelmed.

Any number of these triggers can be created by the user.  If no triggers are created, vaccination will never begin.  If more than one trigger is created, the triggers are considered to have an “or” between them: for example, “initiate a vaccination program once disease has been detected in 10 units or once disease has been detected in 2 production type groups.”  Put another way, the first trigger whose conditions are satisfied will initiate a vaccination program.


##Retrospective vaccination

The default in NAADSM is to vaccinate around units detected the day the vaccination trigger is reached.  Once a vaccination program has been initiated, units within the specified vaccination ring surrounding the most recently detected unit are marked for vaccination.  Vaccination rings also will be created around any unit that is detected on the same simulation day that the vaccination program is initiated, and around units detected on subsequent simulation days. 

Retrospective vaccination refers to vaccination around units where disease was detected prior to the initiation of the vaccination program.  NAADSM will vaccinate retrospectively around any units that were detected prior to the trigger day when retrospective vaccination is set up by the user, and the number of days is specified.
  
##Ending a vaccination program

You can end the vaccination program if a given number of days pass with no more than a given number of new detections, for example, if 10 days pass with no new detections.  When a vaccination program is ended, all units currently on the vaccination waiting list are removed from the list.

When a vaccination program is ended, the various vaccination triggers (see section [Vaccination triggers] (##Vaccination-triggers)) are reset in the following ways:
* The number of detections trigger has its count reset to zero.
* The rate of detections trigger, which retains detection information over the past ‘n’ days, has its count reset to zero.
* The Estimated Dissemination Rate trigger, which divides the number of new detections in the last ‘n’ days (the numerator) by the number of new detections in the ‘n’ days before that (the denominator), has its counts reset to zero.
* The number of production type groups (industry sectors) trigger has its count of groups involved in the outbreak reset to zero.
* The number of days elapsed since the first detection trigger resets and begins listening for the first detection post-ending of the vaccination program.
* The destruction wait time trigger resets and tracks only the wait time of units added to the destruction queue post-ending of the vaccination program.

##Vaccination Restart

After a vaccination program has ended, it may be re-initiated.  The triggers available for re-initiation of vaccination are the same  as those available for initiation (see section [Vaccination triggers] (##Vaccination-triggers)).  When a vaccination program is re-initiated, the vaccination waiting list does not re-add units that were removed from the list when the vaccination program was ended.  This is true even if retrospective vaccination is in effect: the retrospective days go back only to the point at which the vaccination program was ended.

If a vaccination program is re-initated after being ended, a different chart applies to the vaccination capacity.  This enables the modeler to specify a faster ramp-up of resources when a vaccination program is re-initiated.  This second chart is given as the number of units which can be vaccinated per day versus the number of days since the first detection post-ending of the vaccination program.  If there have been no detections post-ending of the vaccination program (e.g., the vaccination program is re-initiated by the destruction wait time trigger, not by any new detection) then the second chart is treated as the number of units which can be vaccinated per day versus the number of days since the re-start of the vaccination program.

This second chart also applies to any subsequent re-starts, if the vaccination program is ended and re-initiated more than once.
