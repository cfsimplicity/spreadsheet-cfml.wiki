Sets the format of the specified column to hidden.
```
hideColumn( workbook, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `column` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "a","b" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.hideColumn( workbook,2 );
```