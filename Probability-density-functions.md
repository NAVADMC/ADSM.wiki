# Probability Density Function White Paper

The ADSM team has prepared a detailed explanation of all the types of Probability Density Functions (PDFs) used in ADSM.  

[Download Probability Density Functions.docx](https://github.com/NAVADMC/ADSM/raw/gh-pages/Probability%20Density%20Functions.docx)

Naming of PDF parameters is inconsistent between reference guides.
* The XML parameter file format used by NAADSM adopted its naming from the [GNU Scientific Library](http://www.gnu.org/software/gsl/manual/gsl-ref.html#Random-Number-Distributions).
* The database fields in NAADSM/ADSM adopted their naming from _Risk Analysis: A Quantitative Guide_, 2nd edition, by Vose.
* The graphical displays in ADSM use the functions from [SciPy](http://docs.scipy.org/doc/scipy/reference/stats.html).

The table below shows how the parameter names match up. In some cases, transformations are required.
* When there is an expression in the “ADSM Database” column, the expression assumes we are taking the parameters from NAADSM XML and placing them into the database.
* When there is an expression in the “SciPy” column, the expression assumes we are taking the parameters from the ADSM database and creating a SciPy object. SciPy uses a mix of positional and named arguments.

PDF Type | NAADSM XML | ADSM Database | SciPy
---|---|---|---
Bernoulli | <ul><li>p</li></ul> | <ul><li>p</li></ul> | scipy.stats.bernoulli(<br> p<br>) |
Beta | <ul><li>alpha</li><li>beta</li><li>location</li><li>scale</li></ul> | <ul><li>alpha</li><li>alpha2</li><li>min</li><li>max</li></ul> | scipy.stats.beta(<br> alpha,<br> alpha2,<br> loc=min,<br> scale=max-min<br>)
Beta-pert | <ul><li>min</li><li>mode</li><li>max</li></ul> | <ul><li>min</li><li>mode</li><li>max</li></ul> | 		d = (min + 4\*mode + max)/6<br><br>alpha = 6\*((d - min)/(max - min))<br><br>beta = 6\*((max - d)/(max - min))<br><br>scipy.stats.beta(<br> alpha,<br> beta,<br> loc=min,<br> scale=max-min<br>) |
Binomial | <ul><li>n</li><li>p</li></ul> | <ul><li>s</li><li>p</li></ul> | scipy.stats.binom(<br> s,<br> p<br>) |
Discrete Uniform | <ul><li>min</li><li>max</li></ul> | <ul><li>min</li><li>max</li></ul> | scipy.stats.randint(<br> min,<br> max<br>) |
Exponential | <ul><li>mean</li></ul> | <ul><li>mean</li></ul> | scipy.stats.expon(<br> scale=mean<br>) |
Fixed Value | no parameter name | <ul><li>mode</li></ul> | Not offered in SciPy? Use a narrow uniform instead
Gamma | <ul><li>alpha</li><li>beta</li></ul> | <ul><li>alpha</li><li>beta</li></ul> | scipy.stats.gamma(<br> alpha,<br> scale=beta,<br> loc=0<br>) |
Gaussian | <ul><li>mean</li><li>stddev</li></ul> | <ul><li>mean</li><li>std_dev</li></ul> | scipy.stats.norm(<br> loc=mean,<br> scale=std_dev<br>) | 
Histogram | | |
Hypergeometric | <ul><li>d</li><li>m</li><li>n</li></ul> | <ul><li>d</li><li>m</li><li>n</li></ul> | scipy.stats.hypergeom(<br> m,<br> d,<br> n<br>) |
Inverse Gaussian | <ul><li>mu</li><li>lambda</li></ul> | <ul><li>mean</li><li>shape</li></ul> | Shape/lambda parameter not supported in SciPy? |
Logistic | <ul><li>location</li><li>scale</li></ul> | <ul><li>location</li><li>scale</li></ul> | scipy.stats.logistic(<br> loc=location,<br> scale=scale<br>) |
Log-logistic | <ul><li>location</li><li>scale</li><li>shape</li></ul> | <ul><li>location</li><li>scale</li><li>shape</li></ul> | scipy.stats.fisk(<br> shape,<br> loc=location,<br> scale=scale<br>) |
Lognormal | <ul><li>zeta</li><li>sigma</li></ul> | <ul><li>mean = exp( zeta + sigma<sup>2</sup>/2 )</li><li>std_dev = sqrt(exp( 2*zeta + sigma<sup>2</sup> ) * (exp(sigma<sup>2</sup>) - 1))</li></ul> | zeta = ln(mean²/sqrt(std_dev²+mean²))<br><br>sigma = sqrt(ln((std_dev²+mean²)/mean²))<br><br>scipy.stats.lognorm(<br> sigma,<br> scale=exp(zeta)<br>) |
Negative Binomial | <ul><li>s</li><li>p</li></ul> | <ul><li>s</li><li>p</li></ul> | scipy.stats.nbinom(<br> s,<br> p<br>) |
Pareto | <ul><li>theta</li><li>a</li></ul> | <ul><li>theta</li><li>a</li></ul> | scipy.stats.pareto(<br> theta,<br> scale=a<br>) |
Pearson V | <ul><li>alpha</li><li>beta</li></ul> | <ul><li>alpha</li><li>beta</li></ul> | scipy.stats.invgamma(<br> alpha,<br> scale=beta<br>) |
Piecewise | | |
Poisson | <ul><li>mean</li></ul> | <ul><li>mean</li></ul> | scipy.stats.poisson(<br> mean<br>) |
Triangular | <ul><li>a</li><li>c</li><li>b</li></ul> | <ul><li>min</li><li>mode</li><li>max</li></ul> | scipy.stats.triang(<br> (mode-min)/(max-min),<br> loc=min,<br> scale=max-min<br>) |
Uniform | <ul><li>a</li><li>b</li></ul> | <ul><li>min</li><li>max</li></ul> | scipy.stats.uniform(<br> loc=min,<br> scale=max-min<br>) |
Weibull | <ul><li>alpha</li><li>beta</li></ul> | <ul><li>alpha</li><li>beta</li></ul> | scipy.stats.weibull_min(<br> alpha,<br> scale=beta<br>) |

### The following is user documentation from the legacy NAADSM application that still needs to be updated:

# pdfs in NAADSM

Probability density functions (pdfs) are distributions of values representative of the natural range of possible values for some parameter.  Values are drawn stochastically from these distributions as a simulation runs.  New pdfs may be entered in NAADSM by providing parameters for known theoretical distributions, by importing data, or by using the provided tools to create your own shapes.

# Navigating the pdf windows
## The pdf selection box
The pdf parameter is used throughout the model and is associated with a selection box like the one shown in xxss1.  The selection box shows a list of pdfs defined for that parameter in the scenario, and provides buttons for creating, editing, and removing pdfs.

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

# Creating and editing pdfs based on theoretical distributions

The drop-down on the left side of the Function type window shows the pdf distributions available for use. Once a distribution is selected, the parameters required to define it are displayed and can be entered in the parameters box.  The right side of the window graphically depicts the selected pdf once the parameters have been entered and a green check button pushed.  If inappropriate values are entered, an error message is displayed.  The user must address the error in order to save the changes to the pdf.  A name must be assigned to each pdf, shown in the upper right corner.  Save the pdf using the **File** **Save** option or the ss3Save button at the bottom right.

xxss2 again

In order to edit a previously created pdf, highlight the pdf in the pdf selection box (ss1) and select **edit**.  Change values in fields on the left and save the results.  The graphical display will change once the green checkmark has been. Save the changes using the **File** **Save** option or the ss3Save button at the bottom right.

xxss1 again

# Creating and editing piecewise pdfs

One of the pdfs available is the piecewise pdf.  A piecewise pdf can reflect nearly any shape that the user wishes.  Piecewise distributions are assembled from a series of x,y points as shown in ss9piecewise.  Specifying a few points will produce a rather coarse piecewise pdf, while specifying many points can produce a piecewise pdf that is smooth and can approximate a pdf based on a theoretical distribution.  The only restrictions for these points are that each x value must be greater than the previous x value, and that the start and end points have y values of 0.
 
xxss9piecewise A piecewise pdf.
The x and y values of each individual point are shown in the left panel.  A graphical preview is shown on the right.

## Creating a piecewise pdf

To create a piecewise pdf in NAADSM, select Piecewise from the list of function types.  Three points are created automatically (ss9piecewise).  You can alter the shape by moving or deleting existing points, or by adding new points.  NAADSM will standardize the pdf so that the area under the curve is always 1.  If you are editing an existing piecewise pdf, Piecewise (general) will already be selected, and the defined points will be displayed.
 
xxss10piecewise.  A new piecewise pdf.  Three points are created by default.  The values of these points may be changed directly in the left panel.  Points may be added, removed, or dragged to new positions in the right panel.  The newly created function is unnamed and a unique name should be assigned when saving.

### Adding a new point

Move your pointer to a location on the chart where you would like an additional point.  Right-click, then select **Add point**.

Alternatively, right-click on the table on the left side of the pdf editor window, and select **Insert row**.  A new row will be added to the table, and you can edit the x and y values to set the desired location of the new point.

Depending on exactly where you are in the points table when you right-click, you may see one of two possible context menus.  If you select a row, the entire row will be highlighted, and you will see the context menu shown below (xxss11editmenu).  This menu will let you insert or remove rows.

If a cell in the table is activated for editing (i.e., only a single cell is highlighted), then a different context menu is shown, which will let you copy and paste cell values (xxss12editmenu).  

xxss11editmenu

xxss12editmenu

### Moving an existing point

Left click on the point you wish to move.  While holding the mouse button down, drag the point to its new position.

### Changing the x axis

To increase the maximum value of the x axis, click on the rightmost point of your distribution, and drag it towards the right.  When you release the mouse button, the x axis will be rescaled.  To decrease the maximum value of the x axis, click on the rightmost point of your distribution and drag it to the left.  The same techniques can be used to alter the minimum value visible on the x axis. The x axis can be altered with more precision by directly editing the point values, as described below.

### Deleting an existing point

Right-click on the point to be deleted and select **Remove point**. Or right-click on the appropriate row in the table on the left side of the pdf editor window and select **Delete row**.

### Directly editing point values

The x and y coordinates of each point (displayed in the left panel of the pdf editor window) may be changed directly by editing the values shown in the left panel.  Enter the desired values, and click on the OK button to apply your changes.

## Importing a piecewise pdf

If you have defined values for your piecewise pdf in another application such as a spreadsheet or statistical package, you may import the point values directly into the pdf editor window.  Data should consist of two columns (x and y values) and be in a comma-separated (*.csv) file.  Values along the x axis should be in units appropriate for the pdf (for example, the x axis should be in days for a pdf describing the length of the latent period).  Values along the y axis should be in units of probability density such that the area under the curve of the entire function equals 1.  NAADSM will adjust y axis values as needed to ensure that the area under the curve equals 1.  Data can be imported from a file or from the clipboard.  Figure 6 11 shows sample data suitable for importing into the pdf editor window.  More details about the proper file format for this and other files used by NAADSM is given in xx Appendix B files.

               x,     y
               0,     0
               0.5,   0.012198
               1.19,  0.052892
               2.16,  0.178874
               2.72,  0.349649
               3,     0.406341
               3.56,  0.353648
               4.28,  0.186973
               5.48,  0.052892
               6.59,  0.012198
               10,    0

Figure 6 11.  A properly formatted *.csv file for importing a piecewise pdf. Note that the first row is a header row, which identifies the x and y columns.  (Columns shown here are evenly spaced to make them easier to read: uniform spacing is not required for the file to be imported.)

To import points from a file, use the menu command **File** **Import from file**…  **Import piecewise pdf** in the pdf editor window.  To import points from the clipboard, use the menu command **Edit** **Import from clipboard** **Import piecewise pdf**.  Assign a name to your new pdf in the Function name text box in upper right corner of the pdf editor window.  Save the new pdf using either the Save button in the lower right corner of the pdf editor window or use the **save **button on the tool bar.

## Exporting a piecewise pdf

You can export the points of a piecewise pdf to a file or to the clipboard for pasting into another application. To export, use the **File** **Export points to file**… menu command, and enter the name of a comma-delimited (*.csv) file to save.  To export (copy) points to the clipboard, use the **Edit** **Copy points to clipboard** menu command.

# Creating and editing histogram pdfs

A histogram pdf is a second type of commonly used empirical pdf.  As the name implies, a histogram of the data values of interest is used to define a probability density function.  The left panel of xxss13histo shows a simple histogram generated from a hypothetical dataset of 35 values.  Each histogram bin is defined by its starting and ending cut-off points, and the number of values that fall between those cut-off points.  The histogram shows that two data points were between the cut-off values of 0 and 1 (i.e., in the first histogram bin), three data points were between the cut-off 1 and 2 (in the second bin), six data points were between the cut-off values 2 and 3 (the third histogram bin), and so on.

The right panel of xxss13histo shows the same histogram rescaled to give a probability density function.  Recall that the area under a pdf is always equal to 1.  The densities shown on the right are simply calculated by dividing the count for each histogram bin by the number of data points represented.  The first bin then represents 2/35 = 5.71% of the total area, the second bin represents 3/35 = 8.57% of the total area, the third bin represents 6/35 = 17.14% of the total area, and so on, to give a total of 100%.  When values are generated from this distribution, there is a 5.71% chance that the value will be between 0 and 1, an 8.57% chance that the value will be between 1 and 2, and so on.

xxss13histo1 and xxss13histo2.  A histogram and a histogram pdf.

The pdf is generated by rescaling the frequencies (the counts of data points in each bin) to densities.
xxss13histo shows this histogram pdf in the NAADSM pdf editor window.  Note the values in the table on the left side of the window.  The first bin has its starting cut-off value at 0.  The ending cut-off for the first bin is the starting cut-off for the second bin, or 1 in this case.  The count of data points in first bin is 2.  Every other bin is defined in the same way.

xxss14histo.  A histogram pdf in NAADSM.

Bin ranges (starting and ending cut-off points) and counts are specified as described in the text.
Also note the last row in the table, which has a starting cut-off point of 13.  No ending cut-off point is specified, but it is not really needed: the count for this last bin is 0, i.e., there are no data points with values greater than 13.  NAADSM always assumes that the last value in the Bin column is the last cut-off point (the maximum possible value), and the last value in the Count column is always assumed to be 0 (i.e., there can be no values higher than the maximum possible value).

From the information shown in the table in xxss14histo, which includes the starting and ending cut-off points for each histogram bin and the count of values in each histogram bin, NAADSM automatically generates a histogram pdf.

## Creating and editing histogram pdfs

To create a histogram pdf, select Histogram from the list of function types.  A histogram with two bins is created by default.  You can alter the number of bins by right-clicking on the table, and selecting either **Insert row** or **Delete row** from the context menu (xxss11editmenu).  Edit the bin ranges (by changing values in the Bin column) and counts by changing values in the Count column), and click **OK** to view the pdf.  If you are editing an existing histogram pdf, Histogram will already be selected, and the values will be displayed.

xxss11editmenu

## Importing a histogram pdf

If you have defined bin ranges and counts for your histograms pdf in another application (for example, in a spreadsheet or a statistical package), you  can import the point values directly into the pdf editor window.  Data should consist of two columns, labeled x (for the bin cut-off values) and y (for bin counts), and should be in a comma-separated (*.csv) file.  Values along the x axis should be in units appropriate for the pdf (for example, the x axis should be in days for a pdf describing the length of the latent period).  Counts (y values) may be in any appropriate scale, for example, whole-number counts or proportions.  NAADSM will calculate the histogram pdf so that the area under the curve equals 1.  Data can be imported from a file or from the clipboard.  

Two properly formatted *.csv files for importing histogram pdfs are shown below.  These two sets of values will produce identical histogram pdfs. Although the y values differ, each set has the same relative scale.  The first row is always a header row, which identifies the x and y columns.  Columns shown here are evenly spaced to make them easier to read: uniform spacing is not required for the file to be imported. More details about the proper file format for this and other files used by NAADSM are given in xxAppendix B.


            x,   y
            0,   2
            1,   3
            2,   6
            3,   4
            4,   4
            5,   2
            6,   4
            7,   2
            8,   2
            9,   2
            10,  2
            11,  1
            12,  1
            13,  0
	         x,   y
         0,   0.117647059
         1,   0.176470588
         2,   0.352941176
         3,   0.235294118
         4,   0.235294118
         5,   0.117647059
         6,   0.235294118
         7,   0.117647059
         8,   0.117647059
         9,   0.117647059
         10,  0.117647059
         11,  0.058823529
         12,  0.058823529
         13,  0


## Exporting a histogram pdf

You may want to export the bin ranges and proportions of a histogram pdf for use in a spreadsheet or statistical package.  To export to a file, use the **FileExport points to file**… menu command, and enter the name of a comma-delimited (*.csv) file to save.  To export (copy) points to the clipboard, use the **Edit  Copy points to clipboard **menu command.


# For advanced users: Manipulating pdf parameters in plain text
Pdfs are copied to the Microsoft Windows clipboard in plain-text format.  You can see this if you copy a pdf from NAADSM and paste it into a plain-text editor like the Notepad utility included with Microsoft Windows.  If you carefully edit this plain-text representation, you can copy and paste it back into NAADSM.  This feature may be particularly useful if you use another script or application to produce your pdfs: writing a script or program that produces pdfs for NAADSM can be accomplished just by following the format of the plain-text representation of NAADSM pdfs.