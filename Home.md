# OSV Scatter Plot

### Presentation

This is a scatter plot automatically generated from the input inside an Excel spreadsheet with OSV data. It allows dynamic selection of the plotted coordinates and includes sliders to hide/show the x-y axes' ranges and a regression line to fit the data. The user can also click on the data points to show a list with all the data associated with it inside the spreadsheet.
___
### Excel Input

The repository includes a dummy excel file (USC.xlsx) to serve as input layout model. The first line is a header with the data labels. The code will read the following lines, each of them corresponding to a ship, and store the data in an object (allShips). Data labels associated with columns which contain numerical values can be shown on the scatter plot, either on the vertical or horizontal axis.

The provided layout is highly customizable, however some details should be paid attention to:

1. Column S (IMO_No) should be filled for every valid line on the .xlsx file. The code will stop reading the spreadsheet when that column is empty.

2. There should be a "Subtype" header somewhere on the first line, as that column will define the data labels on the scatter plot.
___
### Object Structure

blablabla
___
### Filter Sliders

blablabla
___
### Regression Line

A simple linear regression is plotted to fit the numerical data. The line is updated when the data is filtered to a certain range with the sliders, but it is still not being properly updated when a certain OSV subtype is hidden or shown (as described [here](https://github.com/icarofonseca/ShipLab/issues/1)).
___
### Credited Libraries

C3.js: http://c3js.org/.

jQuery Simple Slider: http://loopj.com/jquery-simple-slider/.

Sheet JS: http://sheetjs.com/.