Github manages all issues related to the ADSM project. Issues contain tickets related to many aspects of the project, such as technical specifications, decisions, tasks, future feature requests and other items requiring shared documentation for all team members.
The items identified on this page are only those that:
* Have been identified as bugs, meaning failure of expected action or unexpected action and can be reliably repeated and documented.
* Are likely to be encountered by regular users
* Are considered critical

The Development Team works to set priorities on all work with input from our users, within the constraints of limited funding. On some occasions, these issues cannot be resolved as they involve browser functionality that is out of the ADSM Development Team’s control and that will be noted in the known bug documentation. We also realize that our training material is limited at this time, and are working to get more training options in place.

# List of Issues

## #810 File Save As causes overwrite of existing files 

Immediate solution is ensure that you are not using the same file name (case matters) when doing a duplicate (Save As) on a file. Currently, the application doesn't check the file system for a file with the same name. ADSM was designed to be compatible with a a cloud server, therefore the application is purposefully independent.  Checking the file system for duplicate names on a larger file server would take an unknown amount of time, and could create an unexpected delay. At this time, the Development team has chosen not to implement this check.

## #691 Vaccination Rings - 2 fields are filled instead of one field 

This problem is in Vaccination Rings and is observed in all use cases. 

### Problem Description
When you select a production type that is a trigger of the vaccination, it also fills the same production type into the field that is the target of vaccination.  This is an ongoing issue and will be corrected.

### No work around available at this time.

Changing the values at the database level doesn’t resolve.

## #903 No data returned in graphs

This problem appears in the Result pages, where a variable should be showing up in a graph.

### Problem Description
When you have a value that returns as Null (empty), usually because you didn't parameterize for that output, you can get a placeholder in the results view.  This is not a problem, just an unexpected results

### Solution

Graphs should appear for all variables that you parameterized.  

## #807 Summary Report Standard Deviation 
 Calculation of standard deviation from summary file will present slightly different than calculated if done manually.  This is not a bug. The calculation in the Summary file is using a full set of data while the values in the summary report would only be a subset. The values in the Summary report are also rounded.  If users have a concern, it is possible to access the raw data and recalculate.

## #851 Adding destination in disease spread unexpected behavior 
This problem has been observed after the user has replaced the population with a new population.  New production types are loaded, but don’t seem to be available to create a source and destination assignment.  

### Problem Description

This bug happens on Disease Spread, at the bottom of a saved disease spread. The user is able to select a source production type as expected.  When the user attempts to select a destination production type, the appropriate list of options is presented.  When the user actually clicks on one, the whole assignment disappears.

### Work around

Viewing the "Review Disease Spread" seems to put this into a state where there is no problem.  You can also Save and close the application. Reopen and try again. It is difficult to track down exactly when the production types become engaged.  User can also try to assign to a production type in any of the parameters blocks, such as disease progression, zones or controls. 

## #801 Load Population - error message is trimmed

When a user attempts to load a population file with the Excel format, an error message is shown. Recall, accepted formats for population files are .csv and .xml. In Windows 7 ONLY, the error message is trimmed so the user has difficulty accessing the action button. However, the action button will work if clicked, and the message will close. The error message window is not controlled by the ADSM Development Team so we cannot fix this issue. In Windows 10, the full error message is displayed as expected.
 
##  #738 Control Protocol - Trace throws error in validation 

### Resolved in V3.5

Resolution – this error is caused when the incorrect values are provided in the Destruction Reasons order on the main Controls page. In future releases, a priority list will be provided to eliminate the possibility of an incorrect entry.  For production release 3.3.8.6, use the words as provided below:
If you have checked this option, use _**these words**_ in destruction reason order in preferred order
* use_destruction **_Basic_**
* destroy_direct_back_traces       **_Trace back direct_**
* destroy_direct_forward_traces    _**Trace fwd direct**_
* destroy_indirect_back_traces     _**Trace back indirect**_
* destroy_indirect_forward_traces  _**Trace fwd indirect**_
* destruction_is_a_ring_target     _**Ring**_

Here is an example:
Basic, Trace back direct, Trace fwd direct, Ring

This means detected units will have 1st priority, trace back direct will have 2nd priority, trace forward direct will have 3rd priority and finally ring destruction as last priority.

### Problem description
In certain cases, using the destruction of a trace methods, specifically indirect trace forward, indirect trace backwards, and direct trace backward causes a scenario validation error as follows:

** ERROR:../modules/trace_destruction_model.c:287:get_priority: assertion failed: (ptr != NULL) 0 [main] adsm_simulation 1280 cygwin_exception::open_stackdumpfile: Dumping stack trace to adsm_simulation.exe.stackdump

This error can be repeated in simple tests, but appears to have some level of complexity when other variables are turned on, and this functionality will sometimes work without error message and will implement destruction of trace methods. It appears that these methods work when used in combination with a direct trace.  It is unlikely a user would use an indirect trace without implementing a direct trace as well. 

Bug fix implemented in next release.

## #879 Using the user's Unit Identifier - part 1
### Problem Description
When Supplemental outputs are run, the additional text appears in the ID fields in the output file.
### Action
On import, the user-assigned unitID is imported into the user_notes field (table ScenarioCreator_unit). The column name is added into the field, with a resulting value that looks like “HerdID = 1001”.  If additional fields are in the population import, they are added into the user_notes as well. For example, if you had “county” and a value, it would include “county=Erath”.
### Work Around
Use excel or other post processing method to search and replace unwanted text.  A fix in being implemented for next release.

## #331 Graphing the Probability Density Functions 

The discrete uniform distribution does not graph exactly as expected. The last point appears to drop, and drop off the graph.

## #735 Output enhancements - Adq 

### Resolved v3.5

Variables describing adequate exposure were added to outputs, but some portion of those do not seem to be populating in the database results. The variable for exposure and infection are there, so no data is missing that legacy users would expect. Bug fix implemented in next release.

## #713 Abort Button not Working
Oh no!  I started 1,000 iterations when I wanted to test a few runs!  If the user starts the simulation and quickly realizes they would like to stop it, the abort button does not work immediately.  This is especially true with a large population that takes 20 or 30 seconds to pull into memory.  Work around by allowing at least one iteration to complete before using the abort button - user will be able to see the count of iterations completed in the results window.  The simulation will then stop and finalize with as many iterations as were completed. Delete results, reset iteration count, apply and start again.

## #878 Replace population - Untrapped Error - days_in_initial_state set to -1 

### Resolved v3.5

### Problem Description
Scenario is set up and seems to validate correctly.  When scenario is run, it appears to engage, then returns 0 iterations run.
### Solution
A bug fix will be pushed on 7/11/2018. Users can run update from the settings panel.   The update can also be run from the npu.exe in the program directory with the application closed.
### Work Around if needed
Remove the -1 from days_in_initial_state and remove the -1 from days_left_in_state in the population file. Leave these columns null.
