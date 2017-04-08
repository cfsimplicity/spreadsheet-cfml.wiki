Set the height of a row in points.
```
setRowHeight( workbook, row, height )
```
## Required arguments
- `workbook` _spreadsheet object_
- `row` _numeric_
- `height` _numeric_: in points.

## Example
```
data = QueryNew( "First,Last", "VarChar,VarChar", [ [ "Susi","Sorglos" ], [ "Frumpo","McNugget" ] ] );
spreadsheet = New spreadsheet();
workbook = spreadsheet.workbookFromQuery( data );
spreadsheet.setRowHeight( workbook, 1, 30 );
```