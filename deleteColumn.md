Deletes the **data** from a column (without deleting the column itself).
```
deleteColumn( workbook, column )
```
## Required arguments
- `workbook` _spreadsheet object_
- `column` _numeric_

[Chainable?](https://github.com/cfsimplicity/spreadsheet-cfml/wiki/Chaining) Yes.

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadSheet.deleteColumn( workbook,1 );
```