Clears the specified cell range of all styles and values.
```
clearCellRange( workbook, startRow, startColumn, endRow, endColumn )
```
## Required arguments
- `workbook` _spreadsheet object_
- `startRow` _numeric_
- `startColumn` _numeric_
- `endRow` _numeric_
- `endColumn` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.clearCellRange( workbook,1,2,1,1 );
```