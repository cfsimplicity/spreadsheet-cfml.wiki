Deletes **data** from a row, but not the row itself.
```
deleteRow( workbook, row )
```
## Required arguments
- `workbook` _spreadsheet object_
- `row` _numeric_

## Example
```
data = QueryNew( "First,Last","VarChar,VarChar",[ [ "Susi","Sorglos" ],[ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadSheet.deleteRow( workbook,1 );
```