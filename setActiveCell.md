Sets the cell to be active (focused) when the spreadsheet is opened.
```
setActiveCell( workbook, row, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `row` _numeric_
- `column` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
spreadsheet = New spreadsheet();
workbook = spreadsheet.new();
spreadsheet.addColumn( workbook , "1,1" );//add 2 rows
spreadsheet.setActiveCell( workbook, 2, 1 );// set focus on the first cell in the second row when the spreadsheet is opened
```