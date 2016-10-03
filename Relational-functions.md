# _Rels_ in ADSM

Relationships or relational functions (_rels_) are used in situations where one variable is a function of another.  For example, the probability of observing clinical signs in an infected herd is a function of the time since the herd was infected.  New _rels_ may be entered in ADSM by entering data points or by importing data.

# Creating a new rel
## The Functions Panel
The _rel_ parameter is used throughout the model and can be created in the Functions Panel. If _rels_ have already been created, they are listed when the Function Panel opens. To add a rel, select the + New Relational Function link, and editable rel window will pop open.  _Rels_ require a name, X axis unit, and a set of points.  Users may enter data in the fields provided, or use the Choose File button to select a text file of points. 

## The _rel_ editor window
 Selecting a _rel_ will display a graphical image the data, and all the data fields for the _rel_.  Clicking on the Edit or New button in the _rel_ box will change the rel window to an editable format. Users can Overwrite, Make a Variant (save as) or cancel the action.  Using the Variant automatically assigns a new name to the _rel_.  When the user has finished data entry, the Apply button saves the changes and updates the image.  Note data points are translated into expected order, regardless of data entry order.  Edit also provides the ability to delete data points by clicking the Delete button.

### Naming the _rel_
Every new _rel_ must be assigned a unique name.  Enter the name in the Function name text box. If you are editing an existing _rel_, you may rename it in Edit mode by changing the name entered in the Function name text box.

### Saving the _rel_
Once you have created or edited a _rel_, you need to save it.  Use the **Apply** command in the lower left corner of the _rel_ editor window. If you wish to exit the _rel_ editor window without applying the changes you have made, use the **Cancel** button in the lower center of the _rel_ editor window.
 
### Directly editing point values

The x and y coordinates of each point (displayed in the panel of the _rel_ editor window) may be changed directly by editing the values shown in the panel.  Enter the desired values, and click on the **Apply** button to save your changes.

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

