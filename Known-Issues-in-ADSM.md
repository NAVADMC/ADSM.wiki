Github manages all issues related to the ADSM project. Issues contain tickets related to many aspects of the project, such as technical specifications, decisions, tasks, future feature requests and other items requiring shared documentation for all team members.
The items identified on this page are only those that:
* Have been identified as bugs, meaning failure of expected action or unexpected action and can be reliably repeated and documented.
* Are likely to be encountered by regular users
* Are considered critical

The Development Team works to set priorities on all work with input from our users, within the constraints of limited funding. On some occasions, these issues cannot be resolved as they involve browser functionality that is out of the ADSM Development Team’s control and that will be noted in the known bug documentation. We also realize that our training material is limited at this time, and are working to get more training options in place.

If you have a bug or concern, you are welcome to add an issue.  The Development team needs to know what version you are working in, and the steps needed to reproduce the problem you are having. Please include those details in the issue. We will work on issues according to the level of our funding at a particular time.

# List of Issues

## #810 File Save As causes overwrite of existing files 

Immediate solution is ensure that you are not using the same file name (case matters) when doing a duplicate (Save As) on a file. Currently, the application doesn't check the file system for a file with the same name. ADSM was designed to be compatible with a a cloud server, therefore the application is purposefully independent.  Checking the file system for duplicate names on a larger file server would take an unknown amount of time, and could create an unexpected delay. At this time, the Development team has chosen not to implement this check.

## #908 Sample Scenario not converting Unit ID

Two Sample Scenarios are provided with the application. These scenarios are provided to give users an example of how the program works. When installing the application for the first time, the Unit ID in table ScenarioCreator_unit does not get filled.  The Sample Scenario will run as expected, and create daily outputs within the database.  However, if users toggle on the Supplemental Output Files (Daily_states, Daily_exposures, Daily_events), the files will come out with no value in the ID field. 
 
Imports of Legacy scenarios, and replacement of population file do fill in the Unit ID.  User initiated work cases should not have a problem.

Run the NOU.exe to update the application.


## #903 No data returned in graphs

This problem appears in the Result pages, where a variable should be showing up in a graph.

### Problem Description
When you have a value that returns as Null (empty), usually because you didn't parameterize for that output, you can get a placeholder in the results view.  This is not a problem, just an unexpected results

### Solution

Graphs should appear for all variables that you parameterized.  

## #851 Adding destination in disease spread unexpected behavior 
This problem has been observed after the user has replaced the population with a new population. It happens intermittently.  New production types are loaded, but don’t seem to be available to create a source and destination assignment.  

### Problem Description

This bug happens on Disease Spread, at the bottom of a saved disease spread. The user is able to select a source production type as expected.  When the user attempts to select a destination production type, the appropriate list of options is presented.  When the user actually clicks on one, the whole assignment disappears.

### Work around

After using the Apply button to Save changes, review the input.  It is easy to add in another production type if needed.  Viewing the "Review Disease Spread" seems to put this into a state where there is no problem.  You can also Save and close the application. Reopen and try again. It is difficult to track down exactly when the production types become engaged.  User can also try to assign to a production type in any of the parameters blocks, such as disease progression, zones or controls and Apply the change. 

## #801 Load Population - error message is trimmed

When a user attempts to load a population file with the Excel format, an error message is shown. Recall, accepted formats for population files are .csv and .xml. In Windows 7 ONLY, the error message is trimmed so the user has difficulty accessing the action button. However, the action button will work if clicked, and the message will close. The error message window is not controlled by the ADSM Development Team so we cannot fix this issue. In Windows 10, the full error message is displayed as expected.
 
## #331 Graphing the Probability Density Functions 

The discrete uniform distribution does not graph exactly as expected. The last point appears to drop, and drop off the graph.

## #713 Abort Button not Working
Oh no!  I started 1,000 iterations when I wanted to test a few runs!  If the user starts the simulation and quickly realizes they would like to stop it, the abort button does not work immediately.  This is especially true with a large population that takes 20 or 30 seconds to pull into memory.  Work around by allowing at least one iteration to complete before using the abort button - user will be able to see the count of iterations completed in the results window.  The simulation will then stop and finalize with as many iterations as were completed. Delete results, reset iteration count, apply and start again.