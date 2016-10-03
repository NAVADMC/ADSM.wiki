# _Rels_ in NAADSM

Relationships or relational functions (_rels_) are used in situations where one variable is a function of another.  For example, the probability of observing clinical signs in an infected herd is a function of the time since the herd was infected.  New _rels_ may be entered in ADSM by entering adta points or by importing data.

# Navigating the _rel_ windows
## The _rel_ selection box
The _rel_ parameter is used throughout the model and is associated with a selection box like the one shown in xxss1.  The selection box shows a list of _rels_ defined for that parameter in the scenario, and provides buttons for creating, editing, and removing _rels_.

To navigate to the example shown in xxss1, select the Sample Scenario and pull down the menu of Scenario parameters.  Select **Detection** and then **Production type settings for detection**. The Detection form will open, with two  _rel_ selection boxes on display.
  
xxss1.  Selection box for relational functions. Use the drop-down box to select a _rel_ that has already been defined.  Click **Edit** to alter an existing _rel_, or **New** to define a new _rel_.  

Use the drop-down box to select a _rel_ that has already been defined.  Click **Edit**… to alter an existing _rel_, or **New** to define a new _rel_.  Note that a description of the selected _rel_ is displayed below the drop-down box.

## The _rel_ editor window
 Clicking on either the **Edit** or **New** button in the _rel_ selection box will bring up a _rel_ editor window. 
 
xxss2 The _rel_ editor window, showing a previously created relational function.  The type and parameters for the selected _rel_ are shown on the left.  A graphical preview of the _rel_ is shown on the right.  The name of the _rel_ is shown in the upper right corner.

### Naming the _rel_
Every new _rel_ must be assigned a unique name.  Enter the name in the Function name text box in the upper right corner of the _rel_ editor window (xxss2).  If you are editing an existing _rel_, you may rename it by changing the name entered in the Function name text box.

### Saving the _rel_
Once you have created or edited a _rel_, you need to save it.  Use the **Save** command in the lower right corner of the _rel_ editor window, or click the xxss3save button in the toolbar. If you wish to exit the _rel_ editor window without applying the changes you have made, use the **Cancel** button in the lower right corner of the _rel_ editor window, or click the xxss4cancel button in the toolbar.
 
### Saving, copying, or printing _rel_ images
The graphical image of any _rel_ may be saved to a file, copied to the clipboard, or printed.
Images are saved in the Windows metafile (*.wmf) format.  To save a _rel_ image, use the menu command **File** **Save chart image** in the _rel_ editor window and enter a valid file name.  Alternatively, you may use the   xxss5savetofile  button.

To copy a _rel_ image to the clipboard, use the menu command **Edit**   **Copy chart image to clipboard** or use the xxss6copytoclipboard button.  The copied image is suitable for pasting into Microsoft Word, PowerPoint, and other applications.

To print a _rel_ image, use the menu command **File**  **Print chart image** and select a printer.  Alternatively, you may use the xxss7print button to print the image directly to the currently selected system printer.
 
### Copying and pasting _rels_ between applications

If you are creating or modifying several NAADSM parameters, you may find yourself re-entering the same values to create identical _rels_ in several places.  It is more convenient to copy and paste _rels_ from one function to another. To copy a _rel_ for use elsewhere, use the **Edit** **Copy** menu command from the _rel_ editor window.  To paste a _rel_ from the clipboard into the _rel_ editor window, use the **Edit** **Paste** menu command.

### Using _rels_ across multiple applications

_rels_ can be copied and pasted not only from one parameter to another within NAADSM, but also to different applications.  If you have several instances of NAADSM running at the same time, you can copy and paste _rels_ from one scenario to another. You can also copy and paste _rels_ between different programs that support NAADSM-style _rel_ functions.

## Creating a new  _rel_

To create a new _rel_ in NAADSM, select New from the _rels_ selection screen.  Three points are created automatically (xxss8new).  You can alter the shape by moving or deleting existing points, or by adding new points.  
 
 
Xxss8new.  A new relational function.  Three points are created by default.  The values of these points may be changed directly in the left panel.  Points may be added, removed, or dragged to new positions in the right panel.  The newly created function is unnamed and a unique name should be assigned when saving.

### Adding a new point

Move your pointer to a location on the chart where you would like an additional point.  Right-click, then select **Add point**.

Alternatively, right-click on the table on the left side of the _rel_ editor window, and select **Insert row**.  A new row will be added to the table, and you can edit the x and y values to set the desired location of the new point.

Depending on exactly where you are in the points table when you right-click, you may see one of two possible context menus.  If you select a row, the entire row will be highlighted, and you will see the context menu shown below (xxss9editmenu).  This menu will let you insert or remove rows.

If a cell in the table is activated for editing (i.e., only a single cell is highlighted), then a different context menu is shown, which will let you copy and paste cell values (xxss10editmenu).  

Xxss9editmenu

Xxss10editmenu

### Moving an existing point

Left click on the point you wish to move.  While holding the mouse button down, drag the point to its new position.

### Changing the x axis

To increase the maximum value of the x axis, click on the rightmost point of your distribution, and drag it towards the right.  When you release the mouse button, the x axis will be rescaled.  To decrease the maximum value of the x axis, click on the rightmost point of your distribution and drag it to the left.  The same techniques can be used to alter the minimum value visible on the x axis. The x axis can be altered with more precision by directly editing the point values, as described below.

### Deleting an existing point

Right-click on the point to be deleted and select **Remove point**. Or right-click on the appropriate row in the table on the left side of the _rel_ editor window and select **Delete row**.

### Directly editing point values

The x and y coordinates of each point (displayed in the left panel of the _rel_ editor window) may be changed directly by editing the values shown in the left panel.  Enter the desired values, and click on the OK button to apply your changes.

## Importing a _rel_ function

If you have defined values for your relational function in another application such as a spreadsheet or statistical package, you may import the point values directly into the _rel_ editor window.  Data should consist of two columns (x and y values) and be in a comma-separated (*.csv) file.  Values along the x axis should be in units appropriate for the _rel_ .  Data can be imported from a file or from the clipboard.  Figure 6 11 shows sample data suitable for importing into the _rel_ editor window.  More details about the proper file format for this and other files used by NAADSM is given in xx Appendix B files.

To import points from a file, use the menu command **File** **Import from file**…  **Import relational function** in the _rel_ editor window.  To import points from the clipboard, use the menu command **Edit** **Import from clipboard** ** Import relational function**.  Assign a name to your new _rel_ in the Function name text box in upper right corner of the _rel_ editor window.  Save the new _rel_ using either the Save button in the lower right corner of the _rel_ editor window or use the **save ** button on the tool bar.

                   x,    y
                   0,    10
                   20,   20
                   50,   40
                   80,   75
                   100,  95
                   120, 100

A properly formatted *.csv file for importing a relational function.
Note that the first row is a header row, which identifies the x and y columns.  (Columns shown here are evenly spaced to make them easier to read: uniform spacing is not required in the file to be imported.)



## Exporting a relational function

You can export the points of a _rel_ to a file or to the clipboard for pasting into another application. To export, use the **File** **Export points to file**… menu command, and enter the name of a comma-delimited (*.csv) file to save.  To export (copy) points to the clipboard, use the **Edit** **Copy points to clipboard** menu command.

# For advanced users: Manipulating _rel_ parameters in plain text
_Rels_ are copied to the Microsoft Windows clipboard in plain-text format.  You can see this if you copy a _rel_ from NAADSM and paste it into a plain-text editor like the Notepad utility included with Microsoft Windows.  If you carefully edit this plain-text representation, you can copy and paste it back into NAADSM.  This feature may be particularly useful if you use another script or application to produce your _rels_: writing a script or program that produces _rels_ for NAADSM can be accomplished just by following the format of the plain-text representation of NAADSM _rels_.

Rels in ADSM
Relationships or relational functions (rels) are used in situations where one variable is a function of another. For example, the probability of observing clinical signs in an infected herd is a function of the time since the herd was infected. New rels may be entered in ADSM by entering adta points or by importing data.
Creating a new rel
The Functions Panel
The rel parameter is used throughout the model can be created in the Functions panel.
 
 
 
If rels have already been created, they are listed when the Function Panel opens. To add a rel, select the + New Relational Function link, and editable rel window will pop open.  Rels require a name, X axis unit, and a set of points.  Users may enter data in the fields provided, or use the Choose File button to select a text file of points. 
The rel editor window
Selecting a rel will display a graphical image the data, and all the data fields for the rel.  Clicking on the Edit or New button in the rel box will change the rel window to an editable format. Users can Overwrite, Make a Variant (save as) or cancel the action.  Using the Variant automatically assigns a new name to the rel.  When the user has finished data entry, the Apply button saves the changes and updates the image.  Note data points are translated into expected order, regardless of data entry order.  Edit also provides the ability to delete data points.
Naming the rel 
Every new rel must be assigned a unique name. Enter the name in the Function Name text box. If you are editing an existing rel, you may rename it in Edit mode by changing the name entered in the Function name text box.
Saving the rel 
Once you have created or edited a rel, you need to save it. Use the Apply command in the lower left corner of the rel editor window. If you wish to exit the rel editor window without applying the changes you have made, use the Cancel button in the lower center of the rel editor window.  
# Importing a rel function
If you have defined values for your relational function in another application such as a spreadsheet or statistical package, you may import the point values directly into the rel editor window. Data should consist of two columns (x and y values) and be in a comma-separated (*.csv) file. Values along the x axis should be in units appropriate for the rel . Data can be imported from a file or from the clipboard. Figure 6 11 shows sample data suitable for importing into the rel editor window. To import points from a file, use the Choose File in the rel editor window. 
               x,    y
               0,    10
               20,   20
               50,   40
               80,   75
               100,  95
               120, 100
A properly formatted *.csv file for importing a relational function. Note that the first row is a header row, which identifies the x and y columns. (Columns shown here are evenly spaced to make them easier to read: uniform spacing is not required in the file to be imported.)


