Adjusts the width of the specified column to fit the contents.
```
autoSizeColumn( workbook, column[, useMergedCells ] )
```
## Required arguments
- `workbook` _spreadsheet object_
- `column` _numeric_

## Optional arguments
- `useMergedCells` _boolean default=false_: whether to use the contents of merged cells when calculating the width of the column.

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "a","abracadabraabracadabra" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.autoSizeColumn( workbook,2 );
```