Splits a worksheet into 4 separate panes
```
addSplitPane( workbook, xSplitPosition, ySplitPosition, leftmostColumn, topRow[, activePane ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `xSplitPosition` _numeric_: Specifies the x-axis position of the first quadrant. The x-position value is 1/20th the value of a pixel in the worksheet.
- `ySplitPosition` _numeric_: Specifies the y-axis position of the first quadrant. The y-position value is 1/20th the value of a pixel in the worksheet.
- `leftmostColumn` _numeric_: left column to be visible in the second quadrant
- `topRow` _numeric_: top row to be visible in the third quadrant

## Optional arguments
- `activePane` _string default="UPPER_LEFT"_:  Valid values are "LOWER_LEFT", "LOWER_RIGHT", "UPPER_LEFT", and "UPPER_RIGHT"

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.addSplitPane( workbook,1000,1000,5,5 );
```