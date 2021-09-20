Sets the width of a column.
```
setColumnWidth( workbook, column, width )
```
## Required arguments
- `workbook` _spreadsheet object_
- `column` _numeric_
- `width` _numeric_: desired number of characters wide (normally based on the character `0` in the default font).

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.setColumnWidth( workbook, 1, 50 );
```