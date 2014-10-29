ADSM is supplied with a sample scenario, which includes an fake population and parameters for a fictitious disease.  To view and run this sample scenario, start the ADSM application, click the Open button, select SampleScenario.sqlite3.  To make a copy of the Sample Scenario under a new name simply change the scenario name in the header.

[[Rename Scenario Screenshot]]  


## The starting population

Once you have opened and renamed the scenario, you will see a map of the population. Each dot represents the location of a particular herd.  Note that nearly all Units in the Population have the inital state of "Susceptible". The Unit listed first is "Latent".  This represents a latent infection in the herd, which will be the source of the simulated outbreak.

![Initial map of herds in the sample scenario](https://raw.githubusercontent.com/NAVADMC/SpreadModel/gh-pages/images/initial_population.png)


## The disease scenario

To review the parameters for this scenario, you may select any one of the headings in the Navigation Panel on the left to skip directly to the section of interest.  The Navigation Panel is sorted in the recommended order that a user would fill out the scenario.  

![Menu items for viewing scenario parameters](https://raw.githubusercontent.com/NAVADMC/SpreadModel/gh-pages/images/navigation_panel.png)


## Launching the simulation

To start the simulation, click "Run Simulation" in the bottom left hand corner. As the simulation runs, the progress bar under "Results Home" will fill in and turn green when complete. The Results Home page will show a zoomable map of your Population followed by some important median statistics that are useful for understanding the typical outcome.  

![Map showing herds position while Simulation is computing](https://raw.githubusercontent.com/NAVADMC/SpreadModel/gh-pages/images/pre_map.png)


## Viewing simulation output

Once all iterations of the simulation is completed, ADSM will computer a new map which shows the distribution of outcomes in all simulations.  Zones coverage is colored from white (1%) up through dark blue (100%).  Unaffected Units are grey squares according to the Unit size.  Affected Units show their distribution of outcomes in three bar graphs: Infected (Red), Vaccinated (Green), and Destroyed (Black).

![Final Population Map](https://raw.githubusercontent.com/NAVADMC/SpreadModel/gh-pages/images/zoomed_population.png)

__Old NAADSM Text__

The Tabular view tab in this window shows the number of herds that were infected, the number of herds that were detected, the number of animals in infected and detected herds, and the numbers of herds and animals destroyed or vaccinated.  Additionally, the Graphical view tab shows two epidemic curves: the “actual” epidemic curve displays the number of units infected on each day of a simulation, while the “apparent” epidemic curve shows the number of infected units that are detected on each day.  

xx screen shot4 Epidemic curves showing the number of infected (“actual”) and detected (“apparent”) herds on each day of a single simulated outbreak.

To see how the numbers of herds in the various disease stages changed over the course of the iteration, select Output windows Daily unit status for 1 iteration.  A graph will be displayed. Several other selections are available on the Output windows menu.  

xx screen shot5 Chart of the number of herds in the various disease stages over the course of an iteration.
