NAADSM is supplied with a sample scenario, which includes an artificial herd population and parameters for a fictitious disease.  To view and run this sample scenario, start the NAADSM  application, go to the File menu, choose New scenario…, select Sample scenario, and select a folder in which to save the new scenario when prompted.

The starting population
Once you have created and saved the scenario, you will see a map of herds, with latitude and longitude coordinates, on your screen (Figure 5 1).  Each dot represents the location of a particular herd.  Note that nearly all dots on the map are black: these indicate herds that are susceptible to disease.  In the center of the map you will see a single yellow dot.  This represents a latent infected herd, which will be the source of infection for the simulated outbreak.
setting up and viewing an initial population
 
 

Figure 1  Initial map of herds in the sample scenario.


The disease scenario
To review the parameters for this scenario, go to the Scenario parameters menu and choose Start setup.  NAADSM parameters are specified with a series of “wizard” screens.  By clicking on the Next > button on any of these screens, you may review these parameters in sequence.  Alternatively, you may select one of the other items from uppermost section of the Scenario parameters menu to skip directly to the parameters of interest.  Click the Finish button on any wizard screen when you are done reviewing the model parameters.  

Figure 2  Menu items for viewing scenario parameters.

Launching the simulation
To start the simulation, go to the Run menu, and select one of the options. NAADSM will now run the simulation.  On the map, the dots representing herds will change colors to indicate their disease states. Clicking on the Status button on the map will change the legend to show official disease status.  At the bottom of your screen, a counter tracks the iteration number, and the day of the outbreak.  If you want to stop the iteration prematurely, click on the Stop button in the lower right corner of your screen.  NAADSM will finish the current simulation “day” and then stop.
options available for launching a simulation.

Figure 5  Map showing herds and their disease states for an iteration in progress.

Viewing simulation output
After the simulation stops (either on its own or as a result of using the Stop button), go to the Output windows menu and choose <Summary of 1 iteration>.  The Tabular view tab in this window shows the number of herds that were infected, the number of herds that were detected, the number of animals in infected and detected herds, and the numbers of herds and animals destroyed or vaccinated.  Additionally, the Graphical view tab shows two epidemic curves: the “actual” epidemic curve displays the number of units infected on each day of a simulation, while the “apparent” epidemic curve shows the number of infected units that are detected on each day.  

Figure 4  Epidemic curves showing the number of infected (“actual”) and detected (“apparent”) herds on each day of a single simulated outbreak.

To see how the numbers of herds in the various disease stages changed over the course of the iteration, select Output windows  Daily unit status for 1 iteration.  A graph similar to the one shown in Figure 5 5 will be displayed.  

Several other selections are available on the Output windows menu.  

Figure 5 Chart of the number of herds in the various disease stages over the course of an iteration.


