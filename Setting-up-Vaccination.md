# Setting up Vaccination

A series of up to seven windows is used to set vaccination parameters.   Options selected as you go along determine future options, so not all the menu options shown below will be available in all scenarios. 

Xxss1
 

Global vaccination options allows you to determine whether vaccination will be used, whether retrospective vaccination will occur, and for how many days prior to the initiation of the vaccination program retrospective vaccination will occur.  

If **Use vaccination for disease control in some or all production types** is checked, vaccination will be modeled.  Otherwise, vaccination will not be modeled, and all remaining vaccination options will be disabled.

Retrospective vaccination in NAADSAM is vaccination around units detected prior to the vaccination trigger being reached. When a vaccination trigger is reached and vaccination begins, the default activity in NAADSM is to vaccinate around newly detected units of the production types indicated by the user.  If you want vaccination to occur around **previously** detected units, enter the number of days prior to the trigger date where detection should trigger a vaccination area.

Xxss2
 

If vaccination will be used, triggers must be selected and vaccination capacity must be set.  
Multiple triggers are available (see [Vaccination concepts - Vaccination triggers]   (https://github.com/NAVADMC/SpreadModel/wiki/Vaccination-program-overview#vaccination-triggers)).  Follow the prompts to enter the necessary parameters for different triggers.  Multiple triggers can be set up, allowing both multiple kinds of triggers and different triggers or values for different production types. 

Vaccination capacity is a relational function describing the number of units that can be vaccinated per day. The relational function allows you to  account for changes in capacity over time as the outbreak unfolds. See ([Relational functions in NAADSM] (https://github.com/NAVADMC/SpreadModel/wiki/Relational-functions#rels-in-NAADSM)) for details on how to enter and edit relational functions.  

Xxss3
 

Once triggers are set, you must define the shape and size of the vaccination area.  Circles and rings are the available options.  Follow prompts to define the area size by production types.  

Whether vaccination will begin at the inside border and proceed to the outer edge or vice – versa will be determined when Vaccination priorities are set.  

Xxss4
 

Setting vaccination priorities allows you to direct vaccination to begin at the inside border and proceed to the outer edge (inside-out) or vice – versa (outside-in), rather than having vaccination occur randomly within the designated areas.  It also tells NAADSM which units to vaccinate first if the vaccination capacity is overwhelmed.  Click on each of the primary options for additional description.  A window at the bottom of the page fully describes the highest priority units, based on the primary and seconday priorities.  

Xxss5


Production type settings allow you to describe the vaccination immune period for each production type.  When a unit is vaccinated, it remains Susceptible for a time while immunity develops, then becomes Vaccine Immune.  In the current version of NAADSM, vaccination is always 100 percent effective and conveys complete immunity to the vaccinated herd. After the immune period, the unit reverts to a susceptible state.  If a unit is infected after being vaccinated but before turning Vaccine Immune, the effects of the vaccination are cancelled. Vaccinating a unit that is not Susceptible has no effect on its disease state.

Vaccine immune period is a pdf, like those used to describe the Disease states.  See ([Probability Density Functions] (https://github.com/NAVADMC/SpreadModel/wiki/Probability-density-functions#Navigating-the-pdf-windows)) for details on how to enter and edit pdf functions.  

Delay in immunity specifies how long the unit will remain susceptible before becoming completely immune.

Minimum time between vaccinations is used when a previously vaccinated unit falls into an area designated for vaccination.  This will happen when another neighbor is detected and a new circle or ring is created.  If the minimum time is zero days, all units in the new circle would be vaccinated, regardless of previous vaccinations. Entering  a number of days here allows you to adjust the time to prevent wasted effort and vaccine.  

You may also designed vaccination of infected units, if, for example, destruction will not be used in this scenario.  

Xxss6
 
Vaccination may be stopped if desired, when a user-entered number of days passes with no more than a designated number of detections. There is no production type designation for vaccination stops.

If vaccination is restarted after stopping, the vaccination stop identified here will continue to be in effect.  Therefore, vaccination may stop and restart multiple times during a simulation.

Xxss7

If a vaccination stop is designated, vaccination restart triggers may be added.  Options available to restart vaccination are the same as the initial start triggers.  As with initial start of the vaccine program, multiple triggers may be selected. 

A new vaccination capacity relational function is required.  This allows the user to allow for a possible increased capacity for a vaccine restart.  See ([Relational functions in NAADSM] (https://github.com/NAVADMC/SpreadModel/wiki/Relational-functions#rels-in-NAADSM)) for details on how to enter and edit relational functions.  

Xxss8
 
