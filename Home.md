# OSV Scatter Plot

### Presentation

This is a scatter plot automatically generated from the input inside an Excel spreadsheet with OSV data. It allows dynamic selection of the plotted coordinates and includes sliders to hide/show the x-y axes' ranges and a regression line to fit the data. The user can also click on any point to show a list with all the data associated to it inside the spreadsheet.
___
### Excel Input

The repository includes a dummy excel file (USC.xlsx) to serve as input layout model. The first line is a header with the data labels. The code will read the following lines, each of them corresponding to a ship, and store the data inside the `allShips` object. Data labels associated with columns which contain numerical values can be shown on the scatter plot, either on the vertical or horizontal axis.

The provided layout is highly customizable, however some details should be paid attention to:

1. OSV data is stored on the `OSV_Register` sheet.

2. Column S (`IMO_No`) should be filled for every valid line on the .xlsx file. The code will stop reading the spreadsheet when that column is empty.

3. There should be a `Subtype` header somewhere on the first line, as the entries on that column will define the data labels on the scatter plot.

Note: if you updated the spreadsheet and want to refresh the scatter plot accordingly, give a hard refresh on your browser tab to reload it with empty cache.
___
### Object Structures

The code uses different object structures to handle the OSV data for different purposes. The object `allShips` stores all the data parsed from the Excel spreadsheet. It is the spreadsheet's mirror inside the code and the ships inside it follow the same order as the spreadsheet's lines.

The objects `plotcordx` and `plotcordy` are filled only with the point coordinates on the current scatter plot. They are written with some pre-processing to avoid including ships which do not contain the necessary data and to match the plot coordinates to the standard C3 template, including separate them per `Subtype`.

Finally, `position_plot` stores a mapping between the order of the plot coordinates and their associated data inside `allShips` (and therefore inside the spreadsheet). It is used to fetch the data list related to a given point when the user clicks on it.
___
### Filter Sliders

Two sliders are configured as filters for the plotted x and y axes' ranges. This filtering requires a new data pre-processing to remove subtypes and coordinates which have been hidden due to the new plot range, which in turn requires an update to the mapping stored in `position_plot`.
___
### Regression Line

A simple linear regression is plotted to fit the numerical data. The line is updated when the data is filtered to a certain range with the sliders, but it is not updated when a certain OSV subtype is hidden or shown (as described [here](https://github.com/icarofonseca/ShipLab/issues/1)).
___
### Credited Libraries

C3.js: http://c3js.org/.

jQuery: https://jquery.com/.

Sheet JS: http://sheetjs.com/.