# _Rels_ in NAADSM

Relationships or relational functions (_rels_) are used in situations where one variable is a function of another.  For example, the probability of detecting an infectious herd is a function of time since that herd itself was infected.  New _rels_ may be entered in NAADSM by using the data entry screens to create your own shapes or by importing data.

# Navigating the _rel_ windows
## The _rel_ selection box
The _rel_ parameter is used throughout the model and is associated with a selection box like the one shown in xxss1.  The selection box shows a list of pdfs defined for that parameter in the scenario, and provides buttons for creating, editing, and removing pdfs.

To navigate to the example shown in xxss1, select the Sample Scenario and pull down the list of Scenario parameters.  Select **Disease**, **Disease Options**. Select either option for Within-Unit prevalence. The Disease form will open, with a number of pdf selection boxes on display.
 
xxss1.  Selection box for probability density functions. Use the drop-down box to select a pdf that has already been defined.  Click **Edit** to alter an existing pdf, or **New** to define a new pdf.  

Use the drop-down box to select a pdf that has already been defined.  Click **Edit**… to alter an existing pdf, or **New** to define a new pdf.  Note that a description of the selected pdf is displayed below the drop-down box.

## The pdf editor window
 Clicking on either the **Edit** or **New** button in the pdf selection box will bring up a pdf editor window. 

xxss2 The pdf editor window.  The type and parameters for the selected pdf are shown on the left.  A graphical preview of the pdf is shown on the right.  The name of the pdf is shown in the upper right corner.

### Naming the pdf
Every new pdf must be assigned a unique name.  Enter the name in the Function name text box in the upper right corner of the pdf editor window (xxss2).  If you are editing an existing pdf, you may rename it by changing the name entered in the Function name text box.

### Saving the pdf
Once you have created or edited a pdf, you need to save it.  Use the **Save** command in the lower right corner of the pdf editor window, or click the xxss3save button in the toolbar. If you wish to exit the pdf editor window without applying the changes you have made, use the **Cancel** button in the lower right corner of the pdf editor window, or click the xxss4cancel button in the toolbar.
 
### Saving, copying, or printing pdf images
The graphical image of any pdf may be saved to a file, copied to the clipboard, or printed.
Images are saved in the Windows metafile (*.wmf) format.  To save a pdf image, use the menu command **File** **Save chart image** in the pdf editor window and enter a valid file name.  Alternatively, you may use the   xxss5savetofile  button.

To copy a pdf image to the clipboard, use the menu command **Edit**  **Copy chart image to clipboard** or use the xxss6copytoclipboard button.  The copied image is suitable for pasting into Microsoft Word, PowerPoint, and other applications.

To print a pdf image, use the menu command **File** **Print chart image** and select a printer.  Alternatively, you may use the xxss7print button to print the image directly to the currently selected system printer.
 
### Copying and pasting pdfs between applications

If you are creating or modifying several NAADSM parameters, you may find yourself re-entering the same values to create identical pdfs in several places.  It is more convenient to copy and paste pdfs from one function to another. To copy a pdf for use elsewhere, use the **Edit** **Copy** menu command from the pdf editor window.  To paste a pdf from the clipboard into the pdf editor window, use the **Edit** **Paste** menu command.

NAADSM uses pdfs to represent many parameters, which often have different units.  For example, disease state durations are given in units of days, while distances over which contacts occur are given in units of kilometers.

If you attempt to copy a pdf from a parameter that uses one unit and paste it to a parameter that uses a different unit, you will see a warning message (xxss8).

xxss8warningcopy.  Warning: Mismatched units

The values of the pdf on the clipboard will not be changed, but the units will be changed to those expected by the parameter to which you are pasting the pdf. It is up to you to ensure that the values are provided in the proper units.  NAADSM does not, for example, automatically convert from miles to kilometers, and cannot possibly convert from kilometers to days.

### Using pdfs across multiple applications

Pdfs can be copied and pasted not only from one parameter to another within NAADSM, but also to different applications.  If you have several instances of NAADSM running at the same time, you can copy and paste pdfs from one scenario to another. You can also copy and paste pdfs between different programs that support NAADSM-style pdf functions. 
