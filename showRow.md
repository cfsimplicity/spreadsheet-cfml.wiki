Shows the specified row in the currently active sheet if hidden
```
showRow( workbook, row)
```
## Required arguments
- `workbook` _spreadsheet object_
- `row` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "a","b" ], [ "c","d" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.hideRow( workbook, 2 ); //hide it
spreadsheet.showRow( workbook, 2 ); //show it again
```