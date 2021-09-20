Returns a boolean value: whether the specified row in the active sheet is hidden
```
isRowHidden( workbook, row )
```
## Required arguments
- `workbook` _spreadsheet object_
- `row` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) No.

## Example
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "a","b" ], [ "c","d" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.isRowHidden( workbook, 2 );
```