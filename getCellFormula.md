Returns the formula for a cell as a string, or all formulas for the active sheet as an array of structs.
```
getCellFormula( workbook, row, column )
```
or
```
getCellFormula( workbook )
```
## Required arguments
- `workbook` _spreadsheet object_

## Optional arguments
- `row` _numeric_: required if `column` is specified.
- `column` _numeric_required if `row` is specified.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes but ends the chain.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.addColumn( workbook,"1,1" );
spreadsheet.setCellFormula( workbook,"SUM(A1:A2)",3,1 );
theFormula = spreadsheet.getCellFormula( workbook,3,1 );
// return all formulas in a sheet
allFormulas = spreadsheet.getCellFormula( workbook );
```
The array of all formulas will contain a struct for each formula with the following keys:
- `formula`
- `row` (number)
- `column` (number)